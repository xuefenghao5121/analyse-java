# JEP 491: Synchronize Virtual Threads without Pinning - Technical Analysis

> Commit: [78b8015](https://github.com/openjdk/jdk/commit/78b80150e009745b8f28d36c3836f18ad0ca921f)
>
> Title: 8338383: Implement JEP 491: Synchronize Virtual Threads without Pinning
>
> Authors: Patricio Chilano Mateo, Alan Bateman, Andrew Haley, Fei Yang, Coleen Phillimore, Richard Reingruber, Martin Doerr
>
> Status: Merged into OpenJDK main-line (Target: Java 24)

---

## Table of Contents

- [Background Issue](#background-issue)
- [Core Changes](#core-changes)
- [Technical Implementation](#technical-implementation)
- [File Change Statistics](#file-change-statistics)
- [Impact and Significance](#impact-and-significance)

---

## Background Issue

### JDK 21 Limitations

When virtual threads execute `synchronized` blocks or methods in JDK 21, they become **pinned** to the underlying carrier (platform) thread. This leads to the following problems:

```java
// Problem example in JDK 21
synchronized (lock) {  // Virtual thread pinned here
    // Carrier thread cannot execute other virtual threads
    // Limits scalability
    block();  // Can cause carrier thread pool exhaustion
}
```

**Consequences of pinning:**
- Carrier thread is monopolized while the virtual thread executes the synchronized block
- Limits virtual thread scalability (cannot fully achieve million-scale concurrency)
- Can lead to deadlocks (when carrier thread pool is exhausted)
- Forces developers to use `ReentrantLock` instead of `synchronized`

---

## Core Changes

### 1. Lightweight Synchronization Mechanism

New core files:

| File | Purpose |
|------|---------|
| `lightweightSynchronizer.cpp/hpp` | Lightweight synchronizer implementation |
| `lockStack.hpp/inline.hpp` | Per-virtual-thread lock stack |
| `threadIdentifier.cpp/hpp` | Thread identifier (replaces thread pointer) |

### 2. Modifications for All CPU Architectures

Affects **7 CPU architectures**: **aarch64, arm, ppc, riscv, s390, x86, zero**

Key modifications for each architecture:

#### 2.1 Continuation Freeze/Thaw Support

```cpp
// continuationFreezeThaw_*.inline.hpp
// New: prepare_freeze_interpreted_top_frame()
inline void FreezeBase::prepare_freeze_interpreted_top_frame(frame& f) {
    assert(f.interpreter_frame_last_sp() == nullptr, "should be null for top frame");
    f.interpreter_frame_set_last_sp(f.unextended_sp());
}

// New: push_cleanup_continuation()
inline intptr_t* ThawBase::push_cleanup_continuation() {
    frame enterSpecial = new_entry_frame();
    intptr_t* sp = enterSpecial.sp();
    sp[-1] = (intptr_t)ContinuationEntry::cleanup_pc();
    sp[-2] = (intptr_t)enterSpecial.fp();
    return sp;
}
```

#### 2.2 Preemptive Mounting Support

```cpp
// continuationHelper_*.inline.hpp
static inline void patch_return_pc_with_preempt_stub(frame& f) {
    if (f.is_runtime_frame()) {
        // Patch return address to preempt cleanup stub
        caller_sp[-1] = (intptr_t)StubRoutines::cont_preempt_stub();
    } else {
        // Set alternate return address for preemption
        thread->set_preempt_alternate_return(
            StubRoutines::cont_preempt_stub());
    }
}
```

#### 2.3 Lock ID Instead of Thread Pointer

```cpp
// c2_MacroAssembler_*.cpp
// Old way: cmpxchg(tmp, zr, rthread, ...)
// New way:
ldr(rscratch2, Address(rthread, JavaThread::lock_id_offset()));
cmpxchg(tmp, zr, rscratch2, Assembler::xword, ...);
```

**Key change:**
- No longer uses `JavaThread*` as monitor owner
- Changed to using `int32_t lock_id` to identify lock ownership
- Eliminates the requirement to pin the thread while holding synchronized

#### 2.4 Monitor Counter Adjustment

```cpp
// c1_MacroAssembler_*.cpp
bind(done);
inc_held_monitor_count(rscratch1);  // New way

// Old way removed:
// increment(Address(rthread, JavaThread::held_monitor_count_offset()));
```

### 3. Java Layer Changes

#### 3.1 VirtualThread.java

Added lightweight lock stack management:
```java
class VirtualThread {
    // Lightweight lock stack - stores currently held lightweight locks
    // Supports safe mount/unmount while inside synchronized blocks
}
```

#### 3.2 Object.java - wait/notify Semantics

```java
// Object.java changes
// Adapt to new lightweight synchronization mechanism
// Ensures wait() works correctly in virtual threads
```

#### 3.3 New Java Classes

| Class | Purpose |
|-------|---------|
| `PinnedThreadPrinter` | Diagnostic tool - prints pinned thread information |
| `InternalLock` | Internal lock abstraction |
| `ReferencedKeyMap` | Weak reference key map |
| `ReferencedKeySet` | Weak reference key set |
| `Continuation.YieldContinuation` | Yield continuation |

### 4. Monitoring and Diagnostics Enhancements

#### JFR Events

```java
// New JFR event
class VirtualThreadPinnedEvent {
    // Records why a virtual thread was pinned
    // Helps diagnose thread pinning issues
}
```

#### HSDB (HotSpot Serviceability Debugger)

Updated `ObjectMonitor.java` and `Threads.java` to display new lock states.

### 5. Comprehensive Test Coverage

Added **246 test files**, covering:

#### 5.1 Virtual Thread + Synchronized Tests

```java
// test/jdk/java/lang/Thread/virtual/
- MonitorEnterExit.java        // Monitor enter/exit
- MonitorWaitNotify.java        // wait/notify behavior
- LockingMode.java              // Lock mode verification
- MiscMonitorTests.java         // Various monitor scenarios
```

#### 5.2 Stress Tests

```java
// stress/
- LotsOfContendedMonitorEnter.java    // Many contended locks
- LotsOfUncontendedMonitorEnter.java  // Many uncontended locks
- Skynet100kWithMonitors.java         // Skynet benchmark + monitors
- GetStackTraceALotWithTimedWait.java // Stack trace + wait
```

#### 5.3 JNI Tests

```java
// runtime/vthread/JNIMonitor/JNIMonitor.java
// Tests JNI monitor operations compatibility with virtual threads
```

#### 5.4 JVMTI Tests

```java
// serviceability/jvmti/vthread/
- VThreadMonitorTest.cpp      // JVMTI monitor events
- StopThreadTest.java         // Stop virtual thread test
- SuspendResume1/2.java       // Suspend/resume tests
```

---

## Technical Implementation

### LockStack Mechanism

```cpp
// Pseudocode - Lightweight lock stack structure
class LockStack {
    oop _stack[MAX_DEPTH];      // Object reference stack
    int _top;                    // Stack top pointer

    // Fast push lock
    void push(oop obj) {
        _stack[_top++] = obj;
    }

    // Fast pop lock
    oop pop() {
        return _stack[--_top];
    }
}
```

**How it works:**
1. Each virtual thread maintains a lightweight lock stack
2. When entering synchronized, attempt to push the object onto the lock stack
3. When exiting synchronized, pop from the lock stack
4. If stack depth exceeds limit or inflated lock is encountered, fall back to heavyweight mechanism

### Lightweight vs Heavyweight Locking

```
Lightweight Path (Virtual Thread):
┌─────────────┐
│ monitorenter│
└──────┬──────┘
       │
       ▼
┌─────────────┐    ┌──────────┐
│ LockStack   │───▶│ Success:  │
│  push(obj)  │    │   Exit    │
└──────┬──────┘    └──────────┘
       │
       │ Fail
       ▼
┌─────────────┐
│ Inflate to  │
│  Heavyweight│
│   Monitor   │
└─────────────┘

Heavyweight Path:
┌─────────────┐
│ObjectMonitor│
│  (OS-level) │
└─────────────┘
```

### Compiler Generated Code Changes

#### C1 (Client Compiler)

```java
// Old monitorenter sequence (JDK 21)
// - Virtual thread pinned at this point

// New monitorenter sequence (JEP 491)
// - Attempt lightweight lock stack operation
// - Only pin when necessary
```

#### C2 (Server Compiler)

```cpp
// fast_lock_lightweight optimization
// - Inline lock stack operations
// - Reduce pinning scenarios
```

---

## File Change Statistics

### Overall Statistics

| Metric | Value |
|--------|-------|
| Files changed | **246** |
| Lines added | **+8,283** |
| Lines removed | **-2,743** |
| Net growth | **+5,540** |

### Distribution by Module

| Module | File Count |
|--------|------------|
| HotSpot CPU-specific code | 60+ |
| HotSpot shared code | 40+ |
| Java class libraries | 20+ |
| Test code | 100+ |
| Documentation/Build | 20+ |

### Key New Files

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

## Impact and Significance

### 1. Changed Development Guidance

**Before JDK 24 (Old Advice):**
> Avoid using `synchronized` in virtual threads, use `ReentrantLock` instead

**After JEP 491 (New Advice):**
> `synchronized` is safe to use with virtual threads, no need to replace with `ReentrantLock`

### 2. Backward Compatibility

- ✅ Existing code benefits without modification
- ✅ `synchronized` semantics remain unchanged
- ✅ Memory model guarantees unchanged
- ✅ Automatic performance improvement (in virtual threads)

### 3. Performance Improvements

```
JDK 21:
synchronized → Pinning → Carrier thread blocked → Reduced scalability

JEP 491:
synchronized → Lightweight lock → Unmountable → Scalability maintained
```

### 4. Applicable Scenarios

```
✅ Recommended using synchronized:
- Simple mutual exclusion scenarios
- Existing codebase migration
- Combined with wait/notify

⚠️ Still be careful:
- Unconventional lock usage (e.g., I/O while holding lock)
- Mixed with other concurrency primitives
```

### 5. Target Versions

- **JDK 24**: Formal release (standard feature)
- **JDK 23**: Preview version
- **JDK 21/22**: Not supported (still uses old mechanism)

---

## Related Resources

### Official Documentation

- [JEP 491: Synchronize Virtual Threads without Pinning](https://openjdk.org/jeps/491)
- [OpenJDK Commit 78b8015](https://github.com/openjdk/jdk/commit/78b80150e009745b8f28d36c3836f18ad0ca921f)

### Technical Articles

- [Java 24 - Thread Pinning Revisited](https://mikemybytes.com/2025/04/09/java24-thread-pinning-revisited/)
- [JDK 24's Major Improvement: Virtual Threads Without Pinning](https://www.danvega.dev/blog/jdk-24-virtual-threads-without-pinning)
- [InfoQ: Java Evolves to Tackle Pinning](https://www.infoq.com/news/2024/11/java-evolves-tackle-pinning/)
- [Medium: JEP Translated - Virtual Threads No Longer Pin](https://medium.com/all-things-software/jep-translated-virtual-threads-no-longer-pin-dcf28cda9b19)

### Related JEPs

- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444) - Introduced virtual threads in JDK 21
- [JEP 443: Structured Concurrency](https://openjdk.org/jeps/443) - Structured concurrency preview

---

## Summary

JEP 491 is an important milestone in virtual thread evolution:

| Aspect | JDK 21 | JDK 24+ (JEP 491) |
|--------|--------|-------------------|
| synchronized behavior | Pins virtual threads | Lightweight, unmountable |
| Scalability | Limited | Fully scalable |
| ReentrantLock recommended | Yes | No (both work) |
| Code migration | Needs consideration | No changes needed |

**Core Value:** Eliminates the performance penalty of using `synchronized` with virtual threads, allowing developers to choose between code style and performance without compromise.

---

*Document generated: 2025-01*
*Analysis based on OpenJDK commit 78b8015*
