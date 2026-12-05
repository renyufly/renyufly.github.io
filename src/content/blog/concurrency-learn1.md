---
title: "并发编程-学习"
description: ''
date: "2026-12-03"
updatedDate: "2026-12-03"
language: zh-CN
tags:
  - 并发编程
  - 面试八股
categories:
  - 并发编程
  - 面试八股
comments: false
---

# 并发编程-学习

Start writing here.

> 01 · 并发编程基础
>
> 并发与并行、进程、线程、协程、同步与异步、阻塞与非阻塞
>02 · 并发问题的产生
> 
>共享资源、临界区、竞态条件、数据竞争、线程安全
>
> [ ] 
> 03 · 并发编程三大特性
>
> 原子性、可见性、有序性
>
> [ ] 
>04 · CPU 与内存模型
>
> CPU Cache、缓存一致性、MESI、指令重排、内存屏障、Happens-Before
> 
>[ ] 
> 05 · 锁与互斥机制
>
> 互斥锁、自旋锁、读写锁、可重入锁、公平锁、乐观锁、悲观锁
>
>[ ] 
> 06 · 原子操作与无锁编程
> 
>CAS、原子变量、ABA 问题、内存序、Lock-Free、Wait-Free
> 
>[ ] 
> 07 · 线程同步与通信
>
>条件变量、信号量、Channel、Barrier、Latch、线程局部存储
> 
> [ ] 
>08 · 并发安全问题
> 
>死锁、活锁、饥饿、优先级反转、死锁检测与预防
> 
>[ ] 
>09 · 线程与协程调度
> 
> 用户态与内核态、上下文切换、M:N 调度、GMP、虚拟线程
>
> [ ] 
>10 · 线程池与任务调度
> 
>任务队列、线程池参数、拒绝策略、Future、工作窃取
>
> [ ] 
> 11 · 并发数据结构
>
> 阻塞队列、并发哈希表、无锁队列、Copy-On-Write
>
> [ ] 
>12 · 常见并发编程模型
>
> 生产者消费者、读者写者、Worker Pool、Fork-Join、Actor、CSP
> 
>[ ] 
> 13 · 异步与 I/O 并发
>
> 事件循环、I/O 多路复用、Reactor、Proactor、异步任务
>
>
> [ ] 
> 14 · 高性能并发优化
>
> ★★☆
>
> 锁竞争、锁粒度、伪共享、Cache Line、NUMA、背压、Amdahl 定律
>
>
> [ ] 
> 15 · 并发工程实践
>
> ★★☆
>
> 超时、取消、资源释放、优雅关闭、并发测试、Race Detector、性能分析
>
>
> [ ] 
> 16 · 综合面试与手撕代码
>
> ★★★
>
> 交替打印、阻塞队列、线程池、并发限流、并发任务处理



并发编程（Concurrent Programming）是一种组织程序的方式，使多个任务能够在重叠的时间段内推进。

并发编程主要用于：

- 提高系统**吞吐量（Throughput）**。
- 提高 CPU 和 I/O **资源利用率**。
- 提高程序响应能力（Responsiveness）。
- 利用多核 CPU 提升计算性能。

但并发并不一定能够提高性能，因为任务调度、上下文切换、锁竞争等也会带来额外开销。

## 理论

**并发（Concurrency）：** 多个任务在同一时间段内推进，不要求在同一时刻执行。 强调任务的组织与调度

**并行（Parallelism）：** 多个任务在**同一时刻实际执行**。 强调同时执行。

> **多核 CPU 既可以实现并发，也可以实现并行；**  （拥有多个 CPU 核心，不代表程序一定能够利用多个核心。）
>
> **单核 CPU 在传统的单硬件线程模型下，只能实现多个软件线程的并发，不能实现它们的真正并行。**
>
> 现代 CPU 即使只有一个物理核心，也可能支持：一个物理核心也可能具备一定的并行执行能力。
>
> | 技术          | 并行方式                               |
> | ------------- | -------------------------------------- |
> | 超标量架构    | 同时执行多条指令                       |
> | 指令流水线    | 重叠执行不同指令的不同阶段             |
> | SIMD          | 一条指令同时处理多个数据               |
> | SMT（超线程） | 一个物理核心同时推进多个硬件线程的指令 |



**进程（Process）**

进程是程序的一次运行实例，是操作系统进行资源分配和隔离的基本单位之一。

每个进程通常拥有独立的虚拟地址空间，以及相应的文件描述符、资源和安全上下文。

- 进程之间通常不能直接访问对方的普通内存，需要通过 IPC（Inter-Process Communication）进行通信。

**线程（Thread）**

线程是操作系统进行 CPU 调度的基本执行单位（内核线程）。

同一进程内的多个线程共享进程资源，但各自拥有执行上下文。

- 线程共享内存，所以线程之间通信比较方便，但也会产生数据竞争、线程安全等问题。
- 线程栈是逻辑上各自使用的，并不是其他线程绝对无法访问。如果一个线程将栈上变量的地址传给其他线程，其他线程仍然可能访问它。

**协程（Coroutine）**

协程是一种可以挂起和恢复执行的程序执行单元，通常**由语言运行时或用户态调度**机制管理。

与传统内核线程相比，协程通常具有更低的创建和切换开销。

> 协程机制存在很大区别：
>
> | 语言    | 执行机制        | 特点                                 |
> | ------- | --------------- | ------------------------------------ |
> | C++     | `std::thread`   | 通常对应**操作系统线程**             |
> | C++20   | Coroutine       | 提供挂起、恢复机制，不自带通用调度器 |
> | Go      | **Goroutine**   | Go Runtime 管理，支持 M:N 调度       |
> | Java    | Platform Thread | 通常对应**操作系统线程**             |
> | Java 21 | Virtual Thread  | JVM 管理的**轻量级线程**             |



**创建并发任务**

- **并发执行的相对顺序通常是不确定的**

```cpp
#include <thread>
#include <syncstream>
void task(std::string name) {
    for (int i = 0; i < 3; i++) {
        std::osyncstream(std::cout) << name << ": " << i << '\n';
        // std::osyncstream：C++20 提供的同步输出机制，避免多个任务的输出内容相互穿插
    }
}
int main() {
    std::thread t1(task, "A"); // std::thread：创建线程并开始执行任务
    std::thread t2(task, "B");

    t1.join();  // join()：等待对应线程执行结束
    t2.join();
    std::cout << "Finished\n";
}
// Golang
func task(name string, wg *sync.WaitGroup) {
    defer wg.Done()   // Done()：任务完成，计数减一
    for i := 0; i < 3; i++ {
        fmt.Printf("%s: %d\n", name, i)
    }
}
func main() {
    var wg sync.WaitGroup  // sync.WaitGroup：用于等待一组任务完成
    wg.Add(2)   // Add(2)：设置需要等待的任务数量

    go task("A", &wg)   // go：启动一个 Goroutine
    go task("B", &wg)

    wg.Wait()   // Wait()：阻塞等待计数归零
    fmt.Println("Finished")
}
// Java
public class Main {
    static void task(String name) {
        for (int i = 0; i < 3; i++) {
            System.out.println(name + ": " + i);
        }
    }
    public static void main(String[] args)
            throws InterruptedException {
        Thread t1 = new Thread(() -> task("A"));   // Thread：创建线程对象
        Thread t2 = new Thread(() -> task("B"));
        t1.start();  // start()：启动新线程
        t2.start();

        t1.join();   // join()：等待线程执行结束
        t2.join();
        System.out.println("Finished");
    }
}
```



**同步调用 ** Synchronous：调用者通过当前调用获得结果，调用完成后再继续依赖该结果的操作。

**异步调用**   Asynchronous ：调用者**发起任务后**，可以**在任务完成前继续执行其他操作**，之后通过 Future、回调、事件等机制获取结果。

- **异步任务不意味着整个程序永远不会阻塞。** 发起任务可以是异步的，获取任务结果时仍然可以阻塞。

```cpp
#include <future>
int main() {
    auto future = std::async(  // std::async 发起异步任务
        std::launch::async,
        []() {
            return 21 * 2;
        } 
    );  // std::future 保存未来可获得的结果
    std::cout << "Do other work\n";

    int result = future.get(); // 如果结果还未准备好，get() 会阻塞等待
    std::cout << result << '\n';
}
// Go
func main() {
    result := make(chan int, 1)
    go func() {
        result <- 21 * 2
    }() // Goroutine 执行计算任务，通过 Channel 传递结果
    fmt.Println("Do other work")

    value := <-result  // 如果 Channel 中还没有数据，接收操作会等待
    fmt.Println(value)
}
// Java
import java.util.concurrent.CompletableFuture;
public class Main {
    public static void main(String[] args) {
        CompletableFuture<Integer> future =
            CompletableFuture.supplyAsync(
                () -> 21 * 2
            );  // CompletableFuture 表示异步计算结果
        System.out.println("Do other work");

        int result = future.join();  // join() 在结果尚未准备好时等待任务完成

        System.out.println(result);
    }
}
```

**阻塞（Blocking）：** 如果**资源尚未准备好**，**调用者暂停执行**，直到满足继续执行的条件。

**非阻塞（Non-blocking）：** 如果资源尚未准备好，操作立即返回，**调用者可以继续执行其他逻辑**。

- 阻塞不等于 CPU 一直空转。一个线程因为 I/O 阻塞时，操作系统通常可以调度其他线程执行。
- 协程阻塞也不一定意味着底层内核线程阻塞。

| 模型 I/O           | 行为                                                   |
| ------------------ | ------------------------------------------------------ |
| 同步阻塞           | 发起读取，等待数据准备好并完成读取                     |
| 同步非阻塞         | 尝试读取，未就绪立即返回，调用者之后重试               |
| 异步提交、阻塞等待 | 发起异步任务，之后通过 `get()` 等待结果                |
| 异步非阻塞         | 发起任务，**继续工作**，之后**通过通知等机制处理结果** |

| 对比维度       | CPU 密集型  CPU-Bound   | I/O 密集型  I/O-Bound        |
| -------------- | ----------------------- | ---------------------------- |
| 主要瓶颈       | **CPU 计算**能力        | I/O 等待时间                 |
| 常见任务       | 压缩、加密、图像处理    | **网络请求**、**数据库查询** |
| 优化方向       | **多核并行**、算法优化  | **异步 I/O**、**提高并发**度 |
| 并发数量       | 通常接近可用 CPU 核心数 | 可以高于 CPU 核心数          |
| 并发过多的影响 | 调度开销、缓存竞争      | 内存占用、连接耗尽等         |



并发本身并不一定产生错误。如果多个任务完全独立，不访问彼此的可变状态，那么通常不需要额外的同步机制。

真正的问题在于：**多个执行单元访问共享的可变资源，而访问之间缺乏正确的协调。**

共享资源（Shared Resource）是指能够被多个执行单元共同访问的资源。

例如：

- 全局变量、静态变量。
- 堆上的共享对象。
- 哈希表、队列、链表。
- 文件、数据库记录。
- 网络连接。
- 共享内存。

例如，多个线程同时读取一个已经安全初始化、之后不再修改的对象，通常不需要加锁。

| 线程 A | 线程 B         | 是否可能产生数据竞争 |
| ------ | -------------- | -------------------- |
| 读取 x | 读取 x         | 否                   |
| 读取 x | 写入 x         | 是                   |
| 写入 x | 读取 x         | 是                   |
| 写入 x | 写入 x         | 是                   |
| 写入 x | 写入独立变量 y | 通常不会             |



**并发安全问题不需要多核 CPU，也不需要两个线程在物理上同时执行。只要执行过程可能发生交错，就可能产生问题。**

- 测试没有发现错误，不代表并发错误一定不存在。

**临界资源（Critical Resource）**：需要按照一定访问规则进行保护的共享资源。在经典互斥问题中，通常指同一时刻只允许一个执行单元访问的资源。

**临界区（Critical Section）**：指访问共享资源、需要进行并发保护的那一段代码。

```c++
int count = 0;   // 当多个线程需要修改 count 时，就需要保护对它的访问
void task() {
    // 非临界区
    int value = 10;
    /* 临界区开始 */
    count += value;
    /* 临界区结束 */
    // 非临界区
    value *= 2;
}
```

- 同一个共享资源可能在多个函数中被访问，因此临界区不一定只存在于某一个函数中。

  保护共享资源时，需要保证所有相关访问都遵守同一套同步规则。

**临界区问题的经典要求**  ：

| 要求     | 英文             | 含义                                                 |
| -------- | ---------------- | ---------------------------------------------------- |
| 互斥性   | Mutual Exclusion | **同一时刻最多一个执行单元进入**相互冲突的临界区     |
| 前进性   | Progress         | 临界区空闲且有人请求进入时，**不能无限推迟进入决策** |
| 有限等待 | Bounded Waiting  | 请求进入后，其他执行单元抢先进入的**次数应存在上界** |

- 有限等待主要用于防止饥饿问题。这是经典临界区问题的理论要求。

**竞态条件（Race Condition）**：程序的**正确性依赖**于多个操作之间**不可控的执行时序**。

- 单个操作具有原子性，不代表多个操作组合起来也具有原子性。

**数据竞争（Data Race）**：语言的内存模型是否保证一个操作与另一个操作之间存在必要的执行和可见性顺序。

以 C++、Java 等语言的常见内存模型为例，当满足以下条件时，就可能构成数据竞争：

- 不同线程访问同一个内存位置。
- 两次访问相互冲突，即至少有一次是写入。
- 访问并非全部受到适当的原子操作保护。
- 冲突访问之间没有 Happens-Before 关系。



**线程安全（Thread Safety）**：如果一段代码、一个函数或者一个对象能够在**多个线程并发访问**时，仍然**满足其正确性约定**，那么它就是线程安全的。

> 线程安全不意味着每次执行的结果必须完全相同。例如，线程安全队列中多个生产者提交任务的先后顺序可以是不确定的。

通常需要考虑：

- 数据不会被错误修改。
- 不变量（Invariant）不会被破坏。
- 执行结果符合程序定义的语义。
- 共享状态能够被正确地访问和观察。

**实现线程安全的方法：**

| 思想     |                        |
| -------- | ---------------------- |
| 避免共享 | 线程局部变量, 线程封闭 |
| 避免修改 | 不可变对象, 只读数据   |
| 互斥访问 | Mutex, synchronized    |
| 原子操作 | Atomic, CAS            |
| 消息传递 | Channel, Actor         |

- 不一定所有并发问题都需要使用锁。可以尝试 减少共享可变状态。



### **互斥锁（Mutex）**

互斥（Mutual Exclusion）是指在**同一时刻**，**只允许一个执行单元进入**相互冲突的临界区。

```
lock()
访问共享资源
unlock()
```

- 当线程 A 已经持有锁时，线程 B 尝试获取同一把锁，需要等待或采用其他获取策略。

```cpp
#include <thread>
#include <mutex>
int count = 0;
std::mutex mtx;  // std::mutex 是互斥锁

void task() {
    for (int i = 0; i < 100000; i++) {
        std::lock_guard<std::mutex> lock(mtx); // std::lock_guard 在构造时获取锁，在析构时自动释放锁  [RAII（Resource Acquisition Is Initialization）思想]
        count++;
    }  // // 离开作用域，自动释放锁 [即使临界区内抛出异常，在正常的异常栈展开过程中也会自动释放锁]
}

// Go
var count int
var mu sync.Mutex

func task(wg *sync.WaitGroup) {
    defer wg.Done()
    for i := 0; i < 100000; i++ {
        mu.Lock()
        count++
        // 不能随意在循环中直接使用 defer mu.Unlock(). 
        // 因为 defer 在函数返回时执行，而不是在每次循环结束时执行。
        mu.Unlock()
    }
}
/* 通过 defer 保证函数退出时释放锁 */
func increment() {
    mu.Lock()
    defer mu.Unlock()

    count++
}
// Java
public class Main {
    static int count = 0;
    static final Object lock = new Object();
    static void task() {
        for (int i = 0; i < 100000; i++) {
            synchronized (lock) {  // synchronized 是语言层面提供的同步机制
                count++;
            }
        }
    }
}
/* 可以使用 ReentrantLock  */
static final ReentrantLock lock = new ReentrantLock();
static void increment() {
    lock.lock();
	// 使用显式锁时，通常需要通过 try-finally 保证锁能够被正确释放
    try {
        count++;
    } finally {
        lock.unlock();
    }
}
```

| 功能                 | C++          | Go           | Java                             |
| -------------------- | ------------ | ------------ | -------------------------------- |
| 互斥锁               | `std::mutex` | `sync.Mutex` | `synchronized` / `ReentrantLock` |
| 获取锁               | `lock()`     | `Lock()`     | `lock()`                         |
| 释放锁               | `unlock()`   | `Unlock()`   | `unlock()`                       |
| 自动释放方式         | RAII         | defer        | synchronized / finally           |
| 默认互斥锁是否可重入 | 否           | 否           | 是                               |
