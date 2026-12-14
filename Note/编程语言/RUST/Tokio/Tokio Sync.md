---
updated: 2026-12-11 02:37
created: 2026-11-16 19:44
tags:
---
# 介绍
**Tokio**中的`tokio::sync`模块，为**异步任务**提供**通信和同步机制**。
# 使用方式
## mpsc
**mpsc**是Tokio中的**多生产者单消费者**(Multi-Producer Single-Consumer)通道，允许多个**发送者**向同一个**接收者**发送消息的通道。和标准库的[[Rust Channel|mpsc]]思想相同。其按通道是否有界分为**有界通道**和**无界通道**。

### 有界通道
**有界通道**(Bounded Channel)具有固定容量。当通道已满时，**发送者**需要**异步等待**(也有尝试发送方式不需要等待)。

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

使用`unbounded_channel`函数创建**无界通道**。其余的使用方式和**有界通道**相同。
```rust
// 返回的是 UnboundedSender<T> 和 UnboundedReceiver<T>
let (tx, mut rx) = tokio::sync::mpsc::unbounded_channel::<i32>();
```

**无界通道**的**发送者**发送消息**不需要**异步等待。
```rust
tx.send(1).unwrap();
// 接收者接收消息仍需异步等待
let res = rx.recv().await.unwrap();
```

> [!NOTE]
> **无界通道**的缓冲区没有容量限制，但接收不及时积压消息会占用内存。

## oneshot
**oneshot**是**Tokio**中的**单次消息传递通道**，只允许一个**发送者**向一个**接收者**发送一次消息。

使用`oneshot::channel`函数创建**oneshot通道**。
```rust
let (tx, rx) = tokio::sync::oneshot::channel::<i32>();
```

**oneshot**是单次通道没有缓冲区不可用的情况，`send`方法**不需要异步等待**。此外**接收者**直接使用`await`异步等待，而不需要调用`recv`方法。
```rust
// 发送消息会消耗 Sender 的所有权，再次发送消息会报错
tx.send(1).unwrap();
// 接收者接收消息仍需异步等待, 返回一个 Result<T, RecvError>
let res = rx.await.unwrap();
```

**oneshot**会在发送消息时**接收者**已被销毁或**接收者**等待消息时**发送者**还没发送消息却被销毁了时返回错误。

## broadcast
**broadcast**是**Tokio**中的**多生产者多消费者**(Multi-Producer Multi-Consumer)通道。**发送者**发送一条消息，同一通道上的**接收者**都可以接收到消息。

使用`broadcast::channel`函数创建**广播通道**。
```rust
// 传入缓冲区大小
let (tx, mut rx) = tokio::sync::broadcast::channel::<i32>(10);
```

> [!NOTE]
> **broadcast**的缓冲区和[[Tokio Sync#mpsc|mpsc]]的缓冲区不同，**broadcast**的缓冲区满后继续发送消息会**覆盖**最早发送的消息。
> 
> **Tokio**会将传入的缓冲区容量向上取整到2的幂。

**broadcast**的**发送者**不需要异步发送消息，但**接收者**仍需要**异步接收消息**。
```rust
// 调用 send 方法会返回发送时已订阅的接收者个数
tx.send(1).unwrap();
let res = rx.recv().await.unwrap();
```

> [!NOTE]
> **接收者**在调用`recv`方法可能会抛出**RecvError**错误枚举类下的**Closed**(通道关闭且消息读完)和**Lagged**(丢失消息)。后者会返回丢失的消息(未收到且被覆盖的消息)个数，并将读取位置移动到剩下消息中**最旧**的那条。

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

## watch
**watch**是**Tokio**中的**状态监听通道**，用于在多个**异步任务**中**共享最新状态**与通知**接收者**状态**发生变化**。

使用`watch::channel`函数创建**监听通道**。
```rust
// 传入的参数为状态初始值
let (tx, mut rx) = watch::channel::<i32>(0);
```

**发送者**使用`send`方法**更新**通道中的值，`send`方法**不需要异步等待**。
```rust
tx.send(100).unwrap();
// 第二次发送会覆盖第一次发送的值
tx.send(200).unwrap();

// 更新通道中的值，并将旧值返回
let old = tx.send_replace(300);
```

**接收者**使用`changed`方法等待状态的变化，或使用`borrow`方法获取当前值的引用。
```rust
// 异步等待通道中状态的变化，发送相同的值也会发生状态的变化
// 有未读更新时返回 Ok(())，通道已关闭且没有未读更新时才返回 Err。
rx.changed().await.unwrap();

// 返回通道中的的引用
let res = rx.borrow();
```

**接收者**可以使用`has_changed`方法来检测通道的状态是否发生变化。当接收方使用过`changed`(等待完成并成功返回)或`borrow_and_update`方法会更新通道状态为**已接收**。
```rust
// 不需要异步等待，返回 Ok(true) 或 Ok(false) 或通道关闭等的错误
rx.has_changed();

// 在使用 borrow 时并不会更新通道的状态。
let res = rx.borrow_and_update();
```

> [!NOTE]
> 在通道关闭后若还有未读更新，`changed`仍会等待成功，但`has_changed`会返回错误。

> [!NOTE]
> 接收的状态只对于当前**接收者**，当前**接收者**更新状态并不会影响其他没接收的**接收者**状态。

若**发送者**持续更新通道中的值，而**接收者**未能及时读取，可能会错失中间发送的消息。**watch通道**只会保留最新的值而不会保持历史消息，无法像**broadcast通道**用`Lagged`告知错过多少条消息。
```rust
#[tokio::main]
async fn main() {
    let (tx, mut rx) = tokio::sync::watch::channel(0);
    tx.send(100).unwrap();
    tx.send(200).unwrap();
    drop(tx);

    while rx.changed().await.is_ok() {
        let value = *rx.borrow_and_update();
        println!("{value}");
    }
}
```


## Mutex
**Mutex**(Mutual Exclusion)是**Tokio**中用于保护共享数据的异步同步原语，保证同一时刻只有一个任务能够获取锁并访问其保护的数据。

与[[Rust Mutex|标准库]]中的`std::sync::Mutex`相比，`tokio::sync::Mutex`的不会阻塞线程而是使当前**异步任务**进行异步等待。

使用`Mutex::new`方法创建一个未加锁的**互斥锁**。
```rust
// 传入共享数据的初始值
let mutex = tokio::sync::Mutex::new(0);
```

使用`lock`方法异步获取**互斥锁**。其返回值为`MutexGuard`，实现了**Deref**和**DerefMut Trait**，可以直接解引用。
```rust
// 异步等待获取互斥锁，只有这个 guard 被销毁时下一位等待的获取异步锁
let mut guard = mutex.lock().await;

*guard += 1;
```

> [!NOTE]
> 尽管当前**异步任务**让出了执行权，只要`MutexGuard`没有被销毁，下一位请求互斥锁的仍要等待。
> 
> 因此对于简单的共享数据修改且不需要跨`.await`持有锁时可以直接使用**标准库**中的**Mutex**。

使用lock_owned方法获取
# 相关
[mpsc文档](https://docs.rs/tokio/latest/tokio/sync/mpsc/index.html)
[oneshot文档](https://docs.rs/tokio/latest/tokio/sync/oneshot/index.html)
[broadcast文档](https://docs.rs/tokio/latest/tokio/sync/broadcast/index.html)
[watch文档](https://docs.rs/tokio/latest/tokio/sync/watch/index.html)
[Mutex文档](https://docs.rs/tokio/latest/tokio/sync/struct.Mutex.html)