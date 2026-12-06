---
created: 2026-11-12 21:50
updated: 2026-12-06 18:34
tags:
---
# 介绍
**Tokio**是**Rust**语言的一个[[Rust异步运行时|异步运行时]]。
# 使用方式
在[[Cargo.toml|Cargo]]的`[dependencies]`中添加Tokio。
```toml
# features 用于选择编译时启用的功能。
# full 启用 Tokio 常用的稳定功能，test-util 和不稳定功能需要单独配置
tokio = { version = "1", features = ["full"] }
```

为代码添加[[Tokio Runtime|异步运行时]]。
# 模块
tokio主要有以下模块：[[Tokio Time|time]]、[[Tokio Runtime|runtime]]、[[Tokio Sync|sync]]
# 相关
[Tokio文档](https://docs.rs/tokio/latest/tokio/#a-tour-of-tokio)