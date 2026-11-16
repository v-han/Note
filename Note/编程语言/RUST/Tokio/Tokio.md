---
created: 2026-11-12 21:50
updated: 2026-11-13 02:12
tags:
---
# 介绍
**Tokio**是**Rust**语言的一个[[Rust异步运行时|异步运行时]]。
# 使用方式
在[[Cargo.toml|Cargo]]项目中添加**Tokio**依赖。
```toml
# features 里可选安装的组件，"full" 表示安装全部
tokio = { version = "1", features = ["full"] }
```

为代码添加[[Tokio Runtime|异步运行时]]。
# 相关
[Tokio文档](https://docs.rs/tokio/latest/tokio/#a-tour-of-tokio)