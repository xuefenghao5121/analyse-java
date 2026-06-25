# Java 技术分析 / Java Technical Analysis

OpenJDK 和 Java 生态系统的技术分析仓库。

Technical analysis repository for OpenJDK and Java ecosystem.

## 分析 / Analyses

### JEP 491: Synchronize Virtual Threads without Pinning

**中文版本 / Chinese Version:** [JEP-491-Analysis-CN.md](JEP-491-Analysis-CN.md)

**English Version:** [JEP-491-Analysis-EN.md](JEP-491-Analysis-EN.md)

#### 概述 / Overview

JEP 491 是 Java 24 中的重要更新，解决了虚拟线程中使用 `synchronized` 时的固定（pinning）问题。

JEP 491 is a significant update in Java 24 that addresses the pinning issue when using `synchronized` with virtual threads.

#### 核心变化 / Key Changes

- 引入轻量级同步机制 / Introduced lightweight synchronization mechanism
- 所有 CPU 架构的修改 / Modifications for all CPU architectures
- 虚拟线程可安全使用 synchronized / Virtual threads can safely use synchronized
- 不再推荐替换为 ReentrantLock / No longer recommend replacing with ReentrantLock

#### 技术细节 / Technical Details

- LockStack 机制 / LockStack mechanism
- Lock ID 替代 Thread 指针 / Lock ID instead of Thread pointer
- Continuation Freeze/Thaw 支持 / Continuation Freeze/Thaw support
- 246 个文件修改，+5,540 行净增长 / 246 files changed, +5,540 net lines

#### 相关资源 / Resources

- [JEP 491 Official](https://openjdk.org/jeps/491)
- [OpenJDK Commit 78b8015](https://github.com/openjdk/jdk/commit/78b80150e009745b8f28d36c3836f18ad0ca921f)
- [Java 24 - Thread Pinning Revisited](https://mikemybytes.com/2025/04/09/java24-thread-pinning-revisited/)

## 贡献 / Contributing

欢迎提交问题和拉取请求。

Issues and pull requests are welcome.

## 许可证 / License

MIT License
