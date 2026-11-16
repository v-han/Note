---
updated: 2026-11-15 01:39
created: 2026-11-14 01:45
tags:
---
# 介绍
**Tokio**的**任务调度器**(Scheduler)用于驱动**异步任务**。
# 使用方式
使用`tokio::spawn`创建一个**异步任务**，其接受一个**Future**参数。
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

或使用`tokio::join!`宏来驱动**Future**并发执行，直到所有**Future**执行完毕。即使发生异常也会等待所有的**Future**完成后再返回。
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
> 若希望只要一个发生异常或panic就立即返回可以使用`try_join!`宏。会将发生错误传播出来，若无异常则会用`ok`包裹结果的元组。

使用`tokio::select!`宏会等待多个**Future**直到其中一个**Future**完成并执行对应的代码分支，其他未完成的**Futute**会被丢弃。
```rust
#[tokio::main]
async fn main() {
    tokio::select! {
        res = fun_task_a() => {
            println!("Task A compley with {}", res);
        },
        res = fun_task_b() => {
            println!("Task B compley with {}", res);
        }
    }
}
```
# 相关