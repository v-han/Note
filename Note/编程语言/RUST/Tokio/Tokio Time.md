---
updated: 2026-12-06 18:50
created: 2026-11-15 18:34
tags:
---
# 介绍
**Tokio**中的`tokio::time`模块，为**异步操作**提供时间相关的功能。
# 使用方式
## sleep
使用`sleep`函数能够使当前**异步任务**等待指定时间而不阻塞。其返回一个实现**Future Trait**的**Sleep**类型。
```rust
tokio::time::sleep(std::time::Duration::from_secs(3)).await;
```

使用`sleep_until`函数让当前**异步任务**等待直到指定的时间点。
```rust
// 当前时间加上 3 秒，实现和上面相同的功能
let deadline = tokio::time::Instant::now() + tokio::time::Duration::from_secs(3);
// sleep_until 函数只接受 tokio 中的 Instant 类型
// 可使用 from_std 将标准库中的 Instant 转换类型
tokio::time::sleep_until(deadline).await;
```

> [!NOTE]
> `tokio::time::Duration`是`std::time::Duration`的重导出可以直接使用；
> 而`tokio::time::Instant`和`std::time::Instant`是不同的类型。

## timeout
使用`timeout`函数为**异步任务**设置超时时间。
```rust
async fn fun_task() -> i32{
    tokio::time::sleep(std::time::Duration::from_secs(3)).await;
    2
}

#[tokio::main]
async fn main() {
	// 接受一个 Duration 和 Future
    let result = tokio::time::timeout(
        tokio::time::Duration::from_secs(2),
        fun_task()
    ).await;
    // 返回值以 Result 包裹，若超时则返回 Err(Elapsed()) 错误
}
```

此外还可以使用`timeout_at`函数来设置超时时间点，与上面的`sleep_until`一样使用**Instant**代替**Duration**。
```rust
let result = tokio::time::timeout_at(
        tokio::time::Instant::now() + tokio::time::Duration::from_secs(2),
        fun_task()
        ).await;
```

> [!NOTE]
> 若**Future**一直执行同步操作不让出执行权，可能会超过规定时间而超时检查来不及生效。

## interval
使用`interval`函数为**异步任务**创建周期定时器，第一次`tick().await`调用会立即执行。
```rust
#[tokio::main]
async fn main() {
    let mut timer = tokio::time::interval(tokio::time::Duration::from_secs(2));
  
    loop {
        timer.tick().await;
        println!("Tick");
    }
}
```

使用`interval_at`函数可以将第一次`tick`安排在指定的开始时间`start`上。
```rust
use tokio::time::{interval_at, Duration, Instant};
// 传入开始时刻和周期
let mut timer = interval_at(
		Instant::now() + Duration::from_secs(2),
		Duration::from_secs(2)
		);
```

> [!NOTE]
> 与`sleep`直接休眠一段时间不同，`interval`的一个周期包含了执行**异步任务**的时间。
> 此外可以为`interval`设置[[Tokio MissedTickBehavior|MissedTickBehavior]]来修改代码执行时间超过周期的行为。
# 相关
[官方文档](https://docs.rs/tokio/latest/tokio/time/)
