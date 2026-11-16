---
updated: 2026-11-16 01:24
created: 2026-11-15 18:34
tags:
---
# 介绍
**Tokio**中的`tokio::time`模块，为**异步操作**提供时间相关的功能。
# 使用方式
使用`sleep`函数能够使当前**异步任务**等待指定时间而不阻塞。其返回一个实现**Future Trait**的**Sleep**类型。
```rust
tokio::time::sleep(std::time::Duration::from_secs(3)).await;
```

使用`sleep_until`函数让当前**异步任务**等待直到指定的时间点。
```rust
// 当前时间加上 3 秒，实现和上面相同的功能
let deadline = tokio::time::Instant::now() + tokio::time::Duration::from_secs(3);
// sleep_until 函数只接受 tokio 中的 Instant 类型，可使用 from_std 转换类型
tokio::time::sleep_until(deadline).await;
```


# 相关