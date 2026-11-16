---
created: 2026-11-13 02:12
updated: 2026-11-15 18:34
tags:
---
# 介绍
**Rust**的[[Rust Future|Future]]只描述了如何完成一项**异步**任务，需要**Runtime**负责驱动**Future**的执行。

Tokio的Runtime主要包含以下部分：[[Tokio Scheduler|任务调度器]]、I/O驱动器(I/O Driver)、[[Tokio Time|计时器]]。
# 相关
[[Rust异步运行时]]