# JEP 491: 虚拟线程同步无固定 - 技术分析

> Commit: [78b8015](https://github.com/openjdk/jdk/commit/78b80150e009745b8f28d36c3836f18ad0ca921f)
>
> 标题: 8338383: Implement JEP 491: Synchronize Virtual Threads without Pinning
>
> 作者: Patricio Chilano Mateo, Alan Bateman, Andrew Haley, Fei Yang, Coleen Phillimore, Richard Reingruber, Martin Doerr
>
> 状态: 已合并到 OpenJDK main-line (目标 Java 24)

---

## 目录

- [背景问题](#背景问题)
- [核心变化](#核心变化)
- [技术实现](#技术实现)
- [文件变更统计](#文件变更统计)
- [影响与意义](#影响与意义)

---

## 背景问题

### JDK 21 的限制

当虚拟线程在 JDK 21 中执行 `synchronized` 块或方法时，它会被**固定（pin）**到底层载体线程。这导致了以下问题：

```java
// JDK 21 中的问题示例
synchronized (lock) {  // 虚拟线程在此被固定
    // 载体线程无法执行其他虚拟线程
    // 限制了可扩展性
    block();  // 可能导致载体线程池耗尽
}
```

**固定带来的后果：**
- 载体线程在虚拟线程执行 synchronized 块期间被独占
- 限制了虚拟线程的可扩展性（无法充分百万级并发）
- 可能导致死锁（当载体线程池耗尽时）
- 迫使开发者使用 `ReentrantLock` 替代 `synchronized`

---

## 核心变化

### 1. 引入轻量级同步机制 (Lightweight Synchronization)

新增核心文件：

| 文件 | 作用 |
|------|------|
| `lightweightSynchronizer.cpp/hpp` | 轻量级同步器实现 |
| `lockStack.hpp/inline.hpp` | 每个虚拟线程的锁栈 |
| `threadIdentifier.cpp/hpp` | 线程标识符（替代线程指针） |

### 2. 所有 CPU 架构的修改

涉及 7 个 CPU 架构：**aarch64, arm, ppc, riscv, s390, x86, zero**

每个架构的关键修改：

#### 2.1 Continuation Freeze/Thaw 支持

```cpp
// continuationFreezeThaw_*.inline.hpp
// 新增: prepare_freeze_interpreted_top_frame()
inline void FreezeBase::prepare_freeze_interpreted_top_frame(frame& f) {
    assert(f.interpreter_frame_last_sp() == nullptr, "should be null for top frame");
    f.interpreter_frame_set_last_sp(f.unextended_sp());
}

// 新增: push_cleanup_continuation()
inline intptr_t* ThawBase::push_cleanup_continuation() {
    frame enterSpecial = new_entry_frame();
    intptr_t* sp = enterSpecial.sp();
    sp[-1] = (intptr_t)ContinuationEntry::cleanup_pc();
    sp[-2] = (intptr_t)enterSpecial.fp();
    return sp;
}
```

#### 2.2 抢占式挂起支持

```cpp
// continuationHelper_*.inline.hpp
static inline void patch_return_pc_with_preempt_stub(frame& f) {
    if (f.is_runtime_frame()) {
        // 修补返回地址到抢占清理 stub
        caller_sp[-1] = (intptr_t)StubRoutines::cont_preempt_stub();
    } else {
        // 设置抢占时的备用返回地址
        thread->set_preempt_alternate_return(
            StubRoutines::cont_preempt_stub());
    }
}
```

#### 2.3 Lock ID 替代 Thread 指针

```cpp
// c2_MacroAssembler_*.cpp
// 旧方式: cmpxchg(tmp, zr, rthread, ...)
// 新方式:
ldr(rscratch2, Address(rthread, JavaThread::lock_id_offset()));
cmpxchg(tmp, zr, rscratch2, Assembler::xword, ...);
```

**关键变化：**
- 不再使用 `JavaThread*` 作为 monitor owner
- 改用 `int32_t lock_id` 标识锁所有权
- 避免了持有 synchronized 时必须固定线程的问题

#### 2.4 监视器计数器调整

```cpp
// c1_MacroAssembler_*.cpp
bind(done);
inc_held_monitor_count(rscratch1);  // 新方式

// 旧方式已移除:
// increment(Address(rthread, JavaThread::held_monitor_count_offset()));
```

### 3. Java 层面的变化

#### 3.1 VirtualThread.java

新增轻量级锁栈管理：
```java
class VirtualThread {
    // 轻量级锁栈 - 存储当前持有的轻量级锁
    // 支持在 synchronized 块中被安全地挂载/卸载
}
```

#### 3.2 Object.java - wait/notify 语义变更

```java
// Object.java 变更
// 适配新的轻量级同步机制
// 确保 wait() 在虚拟线程中正确工作
```

#### 3.3 新增 Java 类

| 类 | 作用 |
|------|------|
| `PinnedThreadPrinter` | 诊断工具 - 打印固定线程信息 |
| `InternalLock` | 内部锁抽象 |
| `ReferencedKeyMap` | 弱引用键映射表 |
| `ReferencedKeySet` | 弱引用键集合 |
| `Continuation.YieldContinuation` | 产出的延续 |

### 4. 监控与诊断增强

#### JFR 事件

```java
// 新增 JFR 事件
class VirtualThreadPinnedEvent {
    // 记录虚拟线程被固定的原因
    // 帮助诊断线程固定问题
}
```

#### HSDB (HotSpot Serviceability Debugger)

更新 `ObjectMonitor.java` 和 `Threads.java` 以显示新的锁状态。

### 5. 全面的测试覆盖

新增 **246 个测试文件**，覆盖：

#### 5.1 虚拟线程 + Synchronized 测试

```java
// test/jdk/java/lang/Thread/virtual/
- MonitorEnterExit.java        // monitor 进入/退出
- MonitorWaitNotify.java        // wait/notify 行为
- LockingMode.java              // 锁模式验证
- MiscMonitorTests.java         // 各种 monitor 场景
```

#### 5.2 压力测试

```java
// stress/
- LotsOfContendedMonitorEnter.java    // 大量竞争锁
- LotsOfUncontendedMonitorEnter.java  // 大量无竞争锁
- Skynet100kWithMonitors.java         // Skynet 基准 + monitor
- GetStackTraceALotWithTimedWait.java // 堆栈跟踪 + wait
```

#### 5.3 JNI 测试

```java
// runtime/vthread/JNIMonitor/JNIMonitor.java
// 测试 JNI 中的 monitor 操作与虚拟线程的兼容性
```

#### 5.4 JVMTI 测试

```java
// serviceability/jvmti/vthread/
- VThreadMonitorTest.cpp      // JVMTI 监视器事件
- StopThreadTest.java         // 停止虚拟线程测试
- SuspendResume1/2.java       // 挂起/恢复测试
```

---

## 技术实现

### LockStack 机制

```cpp
// 伪代码 - 轻量级锁栈结构
class LockStack {
    oop _stack[MAX_DEPTH];      // 对象引用栈
    int _top;                    // 栈顶指针

    // 快速推送锁
    void push(oop obj) {
        _stack[_top++] = obj;
    }

    // 快速弹出锁
    oop pop() {
        return _stack[--_top];
    }
}
```

**工作原理：**
1. 虚拟线程维护一个轻量级锁栈
2. 进入 synchronized 时，尝试将对象压入锁栈
3. 退出 synchronized 时，从锁栈弹出
4. 如果栈深度超过限制或遇到膨胀锁，则回退到重量级机制

### Lightweight vs Heavyweight Locking

```
轻量级路径 (虚拟线程):
┌─────────────┐
│ monitorenter│
└──────┬──────┘
       │
       ▼
┌─────────────┐    ┌──────────┐
│ LockStack   │───▶│ 成功: 退出│
│  push(obj)  │    └──────────┘
└──────┬──────┘
       │ 失败
       ▼
┌─────────────┐
│ 膨胀到重量级 │
│   Monitor   │
└─────────────┘

重量级路径:
┌─────────────┐
│ObjectMonitor│
│  (OS 级别)  │
└─────────────┘
```

### 编译器生成代码变更

#### C1 (Client Compiler)

```java
// 旧的 monitorenter 序列 (JDK 21)
// - 虚拟线程在此时被固定

// 新的 monitorenter 序列 (JEP 491)
// - 尝试轻量级锁栈操作
// - 仅在必要时才固定
```

#### C2 (Server Compiler)

```cpp
// fast_lock_lightweight 优化
// - 内联锁栈操作
// - 减少固定场景
```

---

## 文件变更统计

### 总体统计

| 指标 | 数值 |
|------|------|
| 修改文件数 | **246** |
| 新增行数 | **+8,283** |
| 删除行数 | **-2,743** |
| 净增长 | **+5,540** |

### 按模块分布

| 模块 | 文件数 |
|------|--------|
| HotSpot CPU 特定代码 | 60+ |
| HotSpot 共享代码 | 40+ |
| Java 类库 | 20+ |
| 测试代码 | 100+ |
| 文档/构建 | 20+ |

### 关键新增文件

```
src/hotspot/share/runtime/
├── lightweightSynchronizer.cpp
├── lightweightSynchronizer.hpp
├── lockStack.hpp
└── lockStack.inline.hpp

src/java.base/share/classes/java/lang/
├── PinnedThreadPrinter.java
└── jdk/internal/misc/InternalLock.java

src/java.base/share/classes/jdk/internal/util/
├── ReferencedKeyMap.java
└── ReferencedKeySet.java
```

---

## 影响与意义

### 1. 开发建议改变

**JDK 21 之前（旧建议）：**
> 避免在虚拟线程中使用 `synchronized`，改用 `ReentrantLock`

**JEP 491 之后（新建议）：**
> `synchronized` 与虚拟线程可以安全使用，无需替换为 `ReentrantLock`

### 2. 向后兼容性

- ✅ 现有代码无需修改即可受益
- ✅ `synchronized` 语义保持不变
- ✅ 内存模型保证不变
- ✅ 性能自动提升（在虚拟线程中）

### 3. 性能提升

```
JDK 21:
synchronized → 固定 → 载体线程阻塞 → 可扩展性降低

JEP 491:
synchronized → 轻量级锁 → 可卸载 → 可扩展性保持
```

### 4. 适用场景

```
✅ 推荐使用 synchronized:
- 简单的互斥锁场景
- 现有代码库迁移
- 与 wait/notify 配合

⚠️ 仍需注意:
- 非常规锁使用（如持有锁时执行 I/O）
- 与其他并发原语混合使用
```

### 5. 目标版本

- **JDK 24**: 正式发布（标准特性）
- **JDK 23**: 预览版本
- **JDK 21/22**: 不支持（仍使用旧机制）

---

## 相关资源

### 官方文档

- [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
- [OpenJDK Commit 78b8015](https://github.com/openjdk/jdk/commit/78b80150e009745b8f28d36c3836f18ad0ca921f)

### 技术文章

- [Java 24 - Thread Pinning Revisited](https://mikemybytes.com/2025/04/09/java24-thread-pinning-revisited/)
- [JDK 24's Major Improvement: Virtual Threads Without Pinning](https://www.danvega.dev/blog/jdk-24-virtual-threads-without-pinning)
- [InfoQ: Java Evolves to Tackle Pinning](https://www.infoq.com/news/2024/11/java-evolves-tackle-pinning/)
- [Medium: JEP Translated - Virtual Threads No Longer Pin](https://medium.com/all-things-software/jep-translated-virtual-threads-no-longer-pin-dcf28cda9b19)

### 相关 JEP

- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444) - JDK 21 引入虚拟线程
- [JEP 443: Structured Concurrency](https://openjdk.org/jeps/443) - 结构化并发预览

---

## 总结

JEP 491 是虚拟线程演进的重要里程碑：

| 方面 | JDK 21 | JDK 24+ (JEP 491) |
|------|--------|-------------------|
| synchronized 行为 | 固定虚拟线程 | 轻量级，可卸载 |
| 可扩展性 | 受限 | 完全可扩展 |
| ReentrantLock 推荐 | 是 | 否（两者均可） |
| 代码迁移 | 需要考虑 | 无需修改 |

**核心价值：** 消除了虚拟线程使用 `synchronized` 的性能惩罚，让开发者无需在代码风格和性能之间做选择。

---

*文档生成时间: 2025-01*
*分析基于 OpenJDK commit 78b8015*
