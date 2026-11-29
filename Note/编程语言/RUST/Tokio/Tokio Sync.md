---
updated: 2026-11-28 02:29
created: 2026-11-16 19:44
tags:
---
# 介绍
**Tokio**中的`tokio::sync`模块，为**异步任务**提供**通信和同步机制**。
# 使用方式
## mpsc
**mpsc**(Multi-Producer Single-Consumer, 多生产者单消费者)是一种允许多个**发送者**向同一个**接收者**发送消息的通道。和标准库的[[Rust Channel|mpsc]]思想相同。其按通道是否有界分为**有界通道**和**无界通道**。

### 有界通道
**有界通道**(Bounded Channel)具有固定容量。当通道已满时，**发送者**需要**异步等待**。

使用`mpsc::channel`创建**有界通道**。
```rust
// 传递一个缓冲区大小，返回一个元组 (Sender<T>, Receiver<T>)
let (tx, mut rx) = tokio::sync::mpsc::channel::<i32>(10);
```

**发送者**(Sender)使用`send`方法**异步发送消息**，**接收者**(Receiver)使用`recv`方法**异步接收消息**。
```rust
#[tokio::main]
async fn main() {
    let (tx, mut rx) = tokio::sync::mpsc::channel::<i32>(10);
    tokio::spawn(async move {
	    // send 方法返回 Result<(), SendError<T>>
        tx.send(100).await.unwrap();
        tx.send(200).await.unwrap();
    });
    
    // recv 方法返回一个 Option<T> 类型
    while let Some(value) = rx.recv().await {
        println!("{value}");
    }
}
```

除此之外**发送者**还可以`try_send`方法来尝试立即发送消息，**接收者**使用`try_recv`来尝试立即接收消息。两个方法**不会异步等待**，当操作无法完成时会返回对应的**错误**。

使用**发送者**(Sender)的`clone`方法创建多个**发送者**。
```rust
let tx2 = tx.clone();
tokio::spawn(async move {
	tx.send(1).await.unwrap();
	tx2.send(2).await.unwrap();
})
```

### 无界通道
**无界通道**(Unbounded Channel)没有预先设置的容量限制，**发送消息**不需要异步等待，但是**接收消息**仍然需要**异步等待**。

使用`unbounded_channel`函数创建**无界通道**。其余的使用方式和**无界通道**相同。
```rust
// 返回的是 UnboundedSender<T> 和 UnboundedReceiver<T>
let (tx, mut rx) = tokio::sync::mpsc::unbounded_channel::<i32>();
```

**无界通道**的**发送者**发送消息**不需要**异步等待。
```rust
tx.send(1).unwrap();
// 接收者接收消息仍需异步等待
let res = rx.recv().await.unwrap()
```

## oneshot
**oneshot**是**Tokio**中的**单次消息传递通道**，只允许一个**发送者**向一个接收者接收一次消息。

使用`oneshot::channel`函数创建**oneshot通道**。
```rust
let (tx, rx) = tokio::sync::oneshot::channel::<i32>();
```

**oneshot**是单次通道没有缓冲区不可用的情况，`send`方法**不需要异步等待**。此外**接收者**直接使用`await`异步等待，而不需要调用`recv`方法。
```rust
// 发送消息会消耗 Sender 的所有权，再次发送消息会报错
tx.send(1).unwrap();
// 接收者接收消息仍需异步等待, 该方法返回一个 Result<T, RecvError>
let res = rx.await.unwrap()
```

**oneshot**会在发送消息时**接收者**已被销毁或**接收者**等待消息时**发送者**还没发送消息却被销毁了时返回错误。

## broadcast
**broadcast**是**Tokio**中的多生产者多消费者(Multi-Producer Multi-Consumer)通道。**发送者**发送一条消息，同一通道上的**接收者**都可以接收到消息。

使用`broadcast::channel`函数创建**广播通道**。
```rust
// 传入缓冲区大小
let (tx, mut rx) = tokio::sync::broadcast::channel::<i32>(10);
```

> [!NOTE]
> **broadcast**的缓冲区和[[Tokio Sync#mpsc|mpsc]]的缓冲区不同，**broadcast**的缓存区满后继续发送消息会**覆盖**最早发送的消息。
> 
> 另外Tokio会将传入的缓冲区容量向上取整到2的幂。

**broadcast**的**发送者**不需要异步发送消息，但**接收者**仍需要**异步接收消息**。
```rust
// 会返回发送时已订阅的接收者个数
tx.send(1).unwrap();
let res = rx.recv().await.unwrap();
```

**broadcast**中的**Receiver**没有实现**Clone Trait**，不能直接使用`clone`方法克隆出另外的**接收者**，需要使用`subscribe`和`resubscribe`方法创建新的**接收者**。
```rust
// 使用 subscribe 从发送者处创建新的接收者
let rx2 = tx.subscribe();
// 使用 resubscribe 从已有的接收者处创建新的接收者
let rx3 = rx.resubscribe();
// 创建新的发送者仍可以使用 clone 方法
let tx2 = tx.clone();
```

> [!NOTE]
> 新创建的**接收者**只能接收到**订阅之后**发送的消息。


# 相关
[mpcs文档](https://docs.rs/tokio/latest/tokio/sync/mpsc/index.html)
[oneshot文档](https://docs.rs/tokio/latest/tokio/sync/oneshot/index.html)