---
updated: 2026-12-06 18:36
created: 2026-11-14 01:45
tags:
---
# 介绍
**Tokio**的**任务调度器**(Scheduler)用于驱动**异步任务**。
# 使用方式
## spawn
使用`tokio::spawn`将一个**Future**提交给**Tokio**运行时创建一个独立调度的任务。
```rust
async fn fun_task() {
	tokio::time::sleep(std::time::Duration::from_secs(3)).await;
	println!("Task");
}

#[tokio::main]
async fn main() {
	// tokio::spawn 的返回结果是 JoinHandle
    let task = tokio::spawn(fun_task());
    task.await.unwrap();
}
```

## join!
或使用`tokio::join!`宏来并发轮询驱动多个**Future**，并等待所有**Future**完成并将结果放入一个元组返回。在**Future**执行中发生了错误仍会继续执行，但发生**Panic**会直接跳出。
```rust
async fn fun_task_a() -> i32{
	tokio::time::sleep(std::time::Duration::from_secs(3)).await;
	1
}

async fn fun_task_b() -> i32{
	tokio::time::sleep(std::time::Duration::from_secs(3)).await;
	2
}

#[tokio::main]
async fn main() {
	// 返回结果类型是元组
	let (a, b) = tokio::join!(fun_task_a(), fun_task_b());
}
```

> [!NOTE]
> 若希望只要一个发生错误就立即返回可以使用`try_join!`宏。

## select!
使用`tokio::select!`宏会并发轮询驱动多个**Future**直到其中一个**Future**完成且输出匹配分支模式，宏会执行对应的代码分支并停止轮询其他未完成的**Future**。直接传入且由宏拥有的**Future**会被丢弃。
```rust
#[tokio::main]
async fn main() {
    tokio::select! {
        res = fun_task_a() => {
            println!("Task A completed with {}", res);
        },
        res = fun_task_b() => {
            println!("Task B completed with {}", res);
        }
    }
}
```
# 相关
[spawn](https://docs.rs/tokio/latest/tokio/task/fn.spawn.html)
[join!](https://docs.rs/tokio/latest/tokio/macro.join.html)、[try_join!](https://docs.rs/tokio/latest/tokio/macro.try_join.html)
[select!](https://docs.rs/tokio/latest/tokio/macro.select.html)