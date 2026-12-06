---
created: 2026-11-16 16:17
updated: 2026-12-06 18:51
tags:
---
# 介绍
使用`Interval::set_missed_tick_behavior`设置错过节拍后，**计时器**怎样安排后续节拍。例如执行超时和调度超时使错过一个`tick`。

该函数的参数为一个**MissedTickBehavior**枚举类，其有三个取值：**Burst**、**Delay**和**Skip**。
# 使用方式
当**Interval**错过原定节拍时，可以用下面三种策略安排后续节拍。

## Burst(默认)
在**Burst**模式下，当`interval`错过一个或多个**Tick**时，后续调用`tick`时会尽可能快的完成以赶上原来的周期节拍。
```
Expected ticks: |     1     |     2     |     3     |     4     |     5     |     6     |
Actual ticks:   | work -----|          delay          | work | work | work -| work -----|
```

> [!NOTE]
> **Burst**模式**不会**干扰**异步任务**的执行，只会压缩调用`tick`时的等待时间。

## Delay
在**Delay**模式下，`interval`在错过一个或多个**Tick**时，下一次调用`tick`时会**立即执行**并以**当前时间为基准**重新规划后续周期节拍。
```
Expected ticks: |     1     |     2     |     3     |     4     |     5     |     6     |
Actual ticks:   | work -----|          delay          | work -----| work -----| work -----|
```

## Skip
在**Skip**模式下，`interval`在错过一个或多个**Tick**时，下一次调用`tick`时会**立即执行**并跳过错过的**Tick**且**不进行补偿**。
```
Expected ticks: |     1     |     2     |     3     |     4     |     5     |     6     |
Actual ticks:   | work -----|          delay          | work ---| work -----| work -----|
```
# 相关
[官方文档](https://docs.rs/tokio/latest/tokio/time/enum.MissedTickBehavior.html)