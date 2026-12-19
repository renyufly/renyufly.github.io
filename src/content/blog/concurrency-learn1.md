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

> 02 · 并发问题的产生
>
> 竞态条件、数据竞争
>
> [ ] 
>03 · 并发编程三大特性
>
> 原子性、可见性、有序性
> 
>[ ] 
> 04 · CPU 与内存模型
>
> CPU Cache、缓存一致性、MESI、指令重排、内存屏障、Happens-Before
>
>[ ] 
> 05 · 锁与互斥机制
> 
>互斥锁、自旋锁、读写锁、可重入锁、公平锁、乐观锁、悲观锁
> 
>[ ] 
> 06 · 原子操作与无锁编程
>
>CAS、原子变量、ABA 问题、内存序、Lock-Free、Wait-Free
> 
> [ ] 
>07 · 线程同步与通信
> 
>条件变量、信号量、Channel、Barrier、Latch、线程局部存储
> 
>[ ] 
>08 · 并发安全问题
> 
> 死锁、活锁、饥饿、优先级反转、死锁检测与预防
>
> [ ] 
>09 · 线程与协程调度
> 
>用户态与内核态、上下文切换、M:N 调度、GMP、虚拟线程
>
> [ ] 
> 10 · 线程池与任务调度
>
> 任务队列、线程池参数、拒绝策略、Future、工作窃取
>
> [ ] 
>11 · 并发数据结构
>
> 阻塞队列、并发哈希表、无锁队列、Copy-On-Write
> 
>[ ] 
> 12 · 常见并发编程模型
>
> 生产者消费者、读者写者、Worker Pool、Fork-Join、Actor、CSP
>
>[ ] 
> 13 · 异步与 I/O 并发
> 
>事件循环、I/O 多路复用、Reactor、Proactor、异步任务
> 
>
> [ ] 
>14 · 高性能并发优化
>
> ★★☆
> 
>锁竞争、锁粒度、伪共享、Cache Line、NUMA、背压、Amdahl 定律
> 
>
> [ ] 
>15 · 并发工程实践
>
> ★★☆
> 
>超时、取消、资源释放、优雅关闭、并发测试、Race Detector、性能分析
> 
>
> [ ] 
>16 · 综合面试与手撕代码
>
> ★★★
> 
>交替打印、阻塞队列、线程池、并发限流、并发任务处理



并发编程（Concurrent Programming）是一种组织程序的方式，使多个任务能够在重叠的时间段内推进。

并发编程主要用于：

- 提高系统**吞吐量（Throughput）**。
- 提高 CPU 和 I/O **资源利用率**。
- 提高程序响应能力（Responsiveness）。
- 利用多核 CPU 提升计算性能。

但并发并不一定能够提高性能，因为任务调度、上下文切换、锁竞争等也会带来额外开销。

## 基本理论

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

**共享资源（Shared Resource）**是指能够被多个执行单元共同访问的资源。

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

**临界资源（Critical Resource）**：需要按照一定访问规则**进行保护的共享资源**。在经典互斥问题中，通常指同一时刻只允许一个执行单元访问的资源。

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



**数据竞争（Data Race）**：当满足以下条件时，就可能构成数据竞争：

- 不同线程访问同一个内存位置。
- 至少有一个访问是写操作，且至少一个冲突访问不是原子访问。
- 冲突访问之间没有 Happens-Before 关系。

> 即使消除了所有 Data Race，程序仍然可能存在 Race Condition。

```cpp
int count = 0;
// 线程 A
count++;
// 线程 B
count++;
```

**竞态条件（Race Condition）**：当程序的**正确性依赖**于多个操作之间**不可控的执行时序**，就可能存在竞态条件。

> 更广泛的程序正确性概念

- 单个操作具有原子性，不代表多个操作组合起来也具有原子性。

  ```sh
  # Check-Then-Act（先检查后执行）
  检查余额是否足够     ← 原子读取
          ↓
      存在竞争窗口
          ↓
  扣除账户余额         ← 原子扣减
  ```

| 对比维度               | Data Race                    | Race Condition       |
| ---------------------- | ---------------------------- | -------------------- |
| 中文                   | 数据竞争                     | 竞态条件             |
| 所属层次               | 内存模型层面                 | 程序逻辑层面         |
| 关注重点               | 内存访问是否合法             | 程序执行结果是否正确 |
| 必须访问同一内存位置   | 是                           | 否                   |
| 必须存在写操作         | 是                           | 否                   |
| 必须存在非原子冲突访问 | 是（按常见定义）             | 否                   |
| 原子变量能否解决       | 可以消除对应变量上的数据竞争 | 不一定               |
| 是否有严格定义         | 有，取决于语言内存模型       | 更广泛的正确性概念   |
| 自动检测难度           | 相对较低                     | 通常较高             |
| 典型例子               | 普通变量并发自增             | 原子余额先检查后扣款 |

> - **Data Race：不安全地访问共享内存。**
> - **Race Condition：即使每一步操作都是安全的，组合起来仍然可能出错。**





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

### **原子操作（Atomic Operation）**

原子操作是指从相关并发观察者的角度看，**一个操作作为不可分割的整体发生**，不会暴露部分完成的中间状态。

- 执行过程中可能被操作系统中断，但对外表现为不可分割的操作

- 把原子操作绑定到“原子变量（原子类型）”上，本质上是为了把并发约束交给类型系统和编译器来兜底。

- 当看到一个变量声明为 `std::atomic<int>`时，能明白：

  它是多线程共享状态，修改它要小心；

  不能把它拆成“先读、再改、再写”这种非原子操作（例如误以为 if (flag == 0) flag = 1 是线程安全）。

```c++
#include <thread>
#include <atomic>
std::atomic<int> count{0};

void task() {
    for (int i = 0; i < 100000; i++) {
        count.fetch_add(1);
    }
}

int main() {
    std::thread t1(task);
    std::thread t2(task);

    t1.join();
    t2.join();

    std::cout << count.load() << '\n';
}
/*   Go   */
import (
    "sync/atomic"
)

var count atomic.Int64

func task(wg *sync.WaitGroup) {
    defer wg.Done()

    for i := 0; i < 100000; i++ {
        count.Add(1)
    }
}

func main() {
    var wg sync.WaitGroup

    wg.Add(2)

    go task(&wg)
    go task(&wg)

    wg.Wait()

    fmt.Println(count.Load())
}
/*  Java  */
import java.util.concurrent.atomic.AtomicInteger;
public class Main {

    static final AtomicInteger count = new AtomicInteger(0);

    static void task() {
        for (int i = 0; i < 100000; i++) {
            count.incrementAndGet();
        }
    }

    public static void main(String[] args)
            throws InterruptedException {

        Thread t1 = new Thread(Main::task);
        Thread t2 = new Thread(Main::task);

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println(count.get());
    }
}
```

- 大量线程频繁修改同一个原子变量，仍然会产生严重的缓存一致性开销。

| 对比         | 原子操作                 | 互斥锁                     |
| ------------ | ------------------------ | -------------------------- |
| 保护对象     | 通常是单个原子变量的操作 | 可以保护复杂代码和多个变量 |
| 使用复杂度   | 简单计数时较低           | 复杂业务逻辑时较低         |
| 是否可能阻塞 | 取决于具体实现           | 可能                       |
| 性能         | 简单操作通常较好         | 取决于锁竞争程度           |
| 常见场景     | 计数器、状态标志         | 容器、复杂业务逻辑         |

### **避免共享可变状态**

可以让每个线程拥有自己的计数器，等所有任务结束后再合并结果。

```go
package main

import "fmt"

func task(result chan<- int) {
    local := 0

    for i := 0; i < 100000; i++ {
        local++
    }

    result <- local
}

func main() {
    result := make(chan int, 2)

    go task(result)
    go task(result)

    a := <-result
    b := <-result

    fmt.Println(a + b)
}
```

这种设计思想广泛应用于：

- MapReduce。
- 并行计算。
- 分片计数器。
- 高性能数据处理。
- 分布式训练中的局部计算与结果归约（Reduction）。
- AI Infra 中的并行任务处理。



**可重入性（Reentrancy）**：如果一个函数在尚未执行结束时被中断，**再次进入该函数执行**，仍然能够**保证正确性**，那么这个函数就是可重入的。



**可重入锁（Reentrant Lock）**：允许同一个线程重复获取自己已经持有的锁，并**通过持有次数进行管理**。

```
线程 A 获取锁：持有次数 = 1
线程 A 再次获取：持有次数 = 2
线程 A 释放锁：持有次数 = 1
线程 A 再次释放：持有次数 = 0
其他线程现在可以获取锁
```

| 语言 | 不可重入锁    | 可重入锁                        |
| ---- | ------------- | ------------------------------- |
| C++  | `std::mutex`  | `std::recursive_mutex`          |
| Go   | `sync.Mutex`  | 标准库没有直接提供              |
| Java | `StampedLock` | `synchronized`、`ReentrantLock` |



**线程封闭（Thread Confinement）**：将某个**可变对象限制在单个线程或执行单元中使用**，避免其他执行单元同时访问它。

- 既然不存在冲突访问，就不需要为这些访问额外加锁。

常见方式包括：

| 方式           | 含义                                           |
| -------------- | ---------------------------------------------- |
| 栈封闭         | 对象仅在当前调用或线程内部使用，不向外共享     |
| Thread Local   | 每个线程拥有独立的变量实例                     |
| 所有权转移     | 将对象交给另一个执行单元后，原执行单元不再访问 |
| 单线程事件循环 | 由一个线程统一管理和修改状态                   |



## 并发编程三大特性

三个特性是：

- **原子性（Atomicity）**：一个操作能否作为不可分割的整体执行。
- **可见性（Visibility）**：一个线程修改共享变量后，其他线程能否正确观察到修改。
- **有序性（Ordering）**：多个操作之间是否具有正确的执行和观察顺序。



原子性是指一个操作从相关并发观察者的角度看，是**不可分割的整体**，不会暴露部分完成的中间状态。

```C++
count++;   // 并不是天然的原子操作  // RMW（Read-Modify-Write，读改写操作）
/*
读取 count
    ↓
计算 count + 1
    ↓
写回 count
*/
```

常见的非原子复合操作包括：

| 操作                | 逻辑组成         |
| ------------------- | ---------------- |
| `count++`           | 读取、加法、写回 |
| `count += 10`       | 读取、加法、写回 |
| `flag = !flag`      | 读取、取反、写回 |
| `balance -= amount` | 读取、减法、写回 |
| `if (x > 0) x--`    | 检查、修改       |
| 检查 Map 后插入     | 查询、判断、插入 |

- **原子变量不等于原子操作组合**：读取和写入分别具有原子性，但是组合起来不具有原子性。

| 语言 | 错误写法                      | 正确写法                  |
| ---- | ----------------------------- | ------------------------- |
| C++  | `count.store(count.load()+1)` | `count.fetch_add(1)`      |
| Go   | `count.Store(count.Load()+1)` | `count.Add(1)`            |
| Java | `count.set(count.get()+1)`    | `count.incrementAndGet()` |



可见性是指一个线程对共享变量的修改，能够按照内存模型规定的同步关系被其他线程观察到。

```sh
初始状态：running = true

// 线程 A：
    running = false

# 如果没有正确的同步机制，线程 B 可能无法按照预期观察到 running 的变化
// 线程 B：
    while (running):
        继续执行任务
```

| 机制     | C++                | Go                | Java                   |
| -------- | ------------------ | ----------------- | ---------------------- |
| 原子变量 | `std::atomic`      | `sync/atomic`     | `AtomicBoolean` 等     |
| 互斥锁   | `std::mutex`       | `sync.Mutex`      | `synchronized`         |
| volatile | 不提供线程同步保证 | 无此关键字        | 提供可见性和有序性保证 |
| 消息传递 | 自行封装队列等     | Channel           | BlockingQueue 等       |
| 任务取消 | `std::stop_token`  | `context.Context` | Thread Interrupt 等    |



有序性是指程序中的操作之间具有正确性所要求的顺序关系。

- 编写的代码顺序，不一定完全等于机器实际执行指令的顺序.
- **As-if-serial 原则**：在满足语言规定的可观察行为的前提下，编译器和处理器可以进行优化和重排序。



**内存屏障（Memory Barrier）**：一类用于约束内存操作顺序的机制，使相关操作满足所要求的可观察顺序。

| 类型       | 主要约束           |
| ---------- | ------------------ |
| LoadLoad   | 前面的读与后面的读 |
| LoadStore  | 前面的读与后面的写 |
| StoreStore | 前面的写与后面的写 |
| StoreLoad  | 前面的写与后面的读 |



**安全发布（Safe Publication）**：一个线程初始化完成的对象，通过正确的同步机制交给其他线程使用，使其他线程能够观察到符合要求的初始化状态。

```
线程 A：
    创建对象
    初始化对象
    发布对象引用

线程 B：
    获取对象引用
    使用对象
```

**双重检查锁（Double-Checked Locking）**：

> 在确保整个程序只创建一个实例（懒加载）的前提下，把**加锁的开销**降到最低。

- 第一次检查用于避免对象已经创建后，每次访问仍然获取锁。
- 第二次检查用于防止多个线程先后获得锁时重复创建对象。

```java
public class Singleton {

    private static volatile Singleton instance;

    private Singleton() {}

    public static Singleton getInstance() {

        if (instance == null) {

            synchronized (Singleton.class) {

                if (instance == null) {
                    instance = new Singleton();
                }
            }
        }

        return instance;
    }
}
```



**Mutex 能同时保证三大特性**

| 特性   | Mutex 如何保证                                             |
| ------ | ---------------------------------------------------------- |
| 原子性 | 通过互斥，使临界区相对于遵守同一锁协议的访问表现为不可分割 |
| 可见性 | 通过释放锁和后续获取锁建立同步关系                         |
| 有序性 | 对临界区相关操作提供必要的内存顺序约束                     |



| 需求           | C++                        | Go               | Java                      |
| -------------- | -------------------------- | ---------------- | ------------------------- |
| 请求计数器     | atomic                     | atomic           | AtomicInteger / LongAdder |
| 简单状态标志   | atomic bool                | atomic.Bool      | volatile boolean          |
| 多变量共同更新 | mutex                      | Mutex            | synchronized              |
| 任务取消       | stop_token                 | Context          | Interrupt                 |
| 生产者消费者   | mutex + condition_variable | Channel          | BlockingQueue             |
| 一次性初始化   | call_once / static         | Once             | 静态初始化                |
| 发布共享数据   | Release / Acquire          | Atomic / Channel | volatile / 锁             |
| 等待任务完成   | join                       | WaitGroup        | join / Future             |



## CPU&内存模型

| 存储层级        | 典型容量             | 典型访问延迟                |
| --------------- | -------------------- | --------------------------- |
| Register 寄存器 | 很小                 | 约 1 个周期或更低的有效延迟 |
| L1 Cache        | 数十 KB / 核         | 约 1 ns                     |
| L2 Cache        | 数百 KB 至数 MB / 核 | 约 3～10 ns                 |
| L3 Cache        | 数 MB 至数百 MB      | 约 10～50 ns                |
| RAM             | GB～TB               | 约 60～150 ns               |
| NVMe SSD        | GB～TB               | 约 10～100 μs 或更高        |
| HDD             | TB                   | 约 5～15 ms                 |

通常从L3 开始都是多核心共享。

缓存一致性问题：如果多个 CPU 核心都缓存了同一个共享变量，其中一个核心修改了这个变量，其他核心如何知道。

- **时间局部性 Temporal Locality**：如果一个数据刚刚被访问，那么它在不久之后很可能再次被访问。
- **空间局部性 Spatial Locality**：如果一个内存地址被访问，那么其附近的内存地址很可能也会被访问。

**Cache Line 是 CPU Cache 与内存系统之间进行缓存管理、数据传输和一致性维护的基本单位。**

- 现代主流 x86-64 CPU 的缓存行通常为 64 Bytes，其他架构也可能使用不同大小。

  假设一个 int 占用 4 Bytes，那么一个 64 Bytes 的缓存行可以容纳 16 个连续且适当对齐的 int。

- 缓存填充通常以整条缓存行为单位。



**CPU Cache 的写入策略**：

1.**Write Through（写直达）**：每次修改 Cache 时，同时向下一级存储传播写入

2.**Write Back（写回）**：CPU 修改 Cache 中的数据，并将对应缓存行标记为 Dirty（脏）。

通常在缓存行被替换或发生其他需要写回的事件时，才将数据写回下一级存储。



**Cache Coherence（缓存一致性）**：关注的是**同一个内存位置**。

- **Write Propagation（写传播）**：一个核心对某个内存位置的写入，应当能够传播到其他相关核心，使其他核心不会无限期地使用过期副本。

- **Write Serialization（写入串行化）**：对于同一个内存位置的写入，各核心应当遵守一致的写入顺序。

一致性维护方式：

| 机制                 | 原理                               |
| -------------------- | ---------------------------------- |
| **Write Invalidate** | 写入前使其他核心对应缓存副本失效   |
| Write Update         | 写入时向其他缓存传播新数据         |
| Snooping             | 通过监听一致性互连上的请求维护状态 |
| Directory-Based      | 通过目录记录缓存行的持有者及状态   |



**MESI 缓存一致性协议**：





**False Sharing（伪共享）**：两个线程访问的是不同变量，逻辑上不存在共享数据竞争，但是这两个变量恰好位于同一条缓存行中。

由于缓存一致性协议以缓存行为单位维护一致性，当两个核心频繁修改各自的变量时，整条缓存行会在两个核心之间不断转移写权限。

- 伪共享主要是**性能问题**

解决思路：将不同线程频繁写入的变量放到不同的缓存行中。

常用方法包括 Cache Line Padding（缓存行填充）、Alignment（内存对齐）和线程本地数据。



**Store Buffer（写缓冲区）**： CPU 内部用于暂存尚未完成向缓存或一致性系统提交的写操作的硬件结构。

**Invalidate Queue（失效队列）**：缓存一致性系统需要处理来自其他核心的缓存行失效请求。

如果核心必须立即完成所有失效请求的处理，才能响应一致性消息，就可能增加其他核心等待写权限的时间。

使用 Invalidate Queue 来缓冲失效相关操作。



CPU 经典五级流水线：

| 阶段 | 含义                     |
| ---- | ------------------------ |
| IF   | Instruction Fetch，取指  |
| ID   | Instruction Decode，译码 |
| EX   | Execute，执行            |
| MEM  | Memory Access，访存      |
| WB   | Write Back，写回寄存器   |

Out-of-Order Execution（OoO，乱序执行）：允许 CPU 在满足相关依赖和架构语义的前提下，优先执行已经准备好的指令。

| 保证乱序正确性的机制  | 作用                         |
| --------------------- | ---------------------------- |
| Register Renaming     | 寄存器重命名，消除部分假依赖 |
| Reservation Station   | 等待操作数和执行资源准备完成 |
| Reorder Buffer（ROB） | 管理指令完成及退休顺序       |
| Branch Prediction     | 分支预测                     |
| Speculative Execution | 推测执行                     |
| Load/Store Queue      | 管理内存读写指令及依赖关系   |



- **Cache Coherence（缓存一致性）**：同一个内存位置的多个缓存副本如何保持一致。
- Memory Consistency(内存一致性)：不同内存操作之间允许具有怎样的观察顺序。

| 对比     | Cache Coherence  | Memory Consistency  |
| -------- | ---------------- | ------------------- |
| 关注范围 | 同一内存位置     | 多个内存操作        |
| 主要问题 | 数据副本如何协调 | 操作顺序如何观察    |
| 典型机制 | MESI、MOESI      | TSO、SC、弱内存模型 |

**Sequential Consistency（顺序一致性，SC）**：所有线程的执行结果，就像它们的操作按照某个全局顺序依次执行，并且这个全局顺序保持每个线程内部的程序顺序。

- 并行执行的结果必须能够解释为某个满足条件的串行交错顺序。

| 重排序类型    | SC     | x86 TSO (Total Store Order) | ARM 弱内存模型 |
| ------------- | ------ | --------------------------- | -------------- |
| Load → Load   | 不允许 | 通常不允许                  | 可以允许       |
| Load → Store  | 不允许 | 通常不允许                  | 可以允许       |
| Store → Store | 不允许 | 通常不允许                  | 可以允许       |
| Store → Load  | 不允许 | 可以允许                    | 可以允许       |



**Memory Barrier（内存屏障）**：

保证：先完成数据准备、再发布准备完成的标志

| 屏障       | 约束               |
| ---------- | ------------------ |
| LoadLoad   | 前面的读与后面的读 |
| LoadStore  | 前面的读与后面的写 |
| StoreStore | 前面的写与后面的写 |
| StoreLoad  | 前面的写与后面的读 |



```
应用程序
共享变量、线程、协程、锁、原子操作
语言内存模型
C++


Go


Java JMM



定义程序允许观察到的行为和同步保证
编译器 / Runtime / JIT
选择适当的机器指令、原子操作和屏障
硬件内存模型
x86 TSO


ARM


RISC-V




CPU 微架构
MESI、Cache、Store Buffer、乱序执行
```



## **锁与互斥机制**

**锁 (Lock) 并不是直接锁住变量、内存地址或者某段代码，而是通过一个共享的同步对象，约束线程访问共享资源的行为。**

- 如果某个线程不遵守加锁规则，直接访问共享资源，锁并不能自动阻止它。

  同样，如果两个线程使用不同的锁来保护同一个变量，也无法实现正确的互斥。

```mermaid
flowchart TD
    A["Thread A"]
    B["Thread B"]
    C["Thread C"]
    
    M["<b>Mutex</b><br/>A 持有，B/C 等待"]
    CS["<b>Critical Section</b><br/>共享资源 count++"]

    A --> M
    B --> M
    C --> M
    M --> CS
```

**锁的三个核心功能:**

| 功能   | 解释                                                         |
| ------ | ------------------------------------------------------------ |
| 互斥性 | 同一时刻只允许一个线程持有互斥锁                             |
| 可见性 | 前一个线程释放锁前的相关修改，对随后成功获取同一把锁的线程可见 |
| 有序性 | 通过内存序约束，保证跨线程同步所要求的执行顺序               |

- 锁不仅是一个互斥工具，也是一个**内存同步工具**。



| 锁的不同维度分类 |          |            |
| ---------------- | -------- | ---------- |
| 等待方式         | 阻塞锁   | 自旋锁     |
| 访问权限         | 独占锁   | 共享锁     |
| 重复获取         | 可重入锁 | 不可重入锁 |
| 获取顺序         | 公平锁   | 非公平锁   |
| 冲突处理策略     | 悲观锁   | 乐观锁     |

- Java 的 `ReentrantLock` 可以同时具有以下特征：独占、可重入、悲观、可配置公平性，并且在竞争时能够挂起等待线程。

### 原子读改写操作

CAS、Test-And-Set 和 Atomic Exchange 都是**原子读改写操作（Atomic Read-Modify-Write，简称 RMW）**

共同特点是：将读取内存、判断或修改数据、写回内存作为一个不可分割的原子操作执行。

区别在于：**如何决定是否修改数据，以及返回什么结果。**



**CAS，即 Compare-And-Swap**（比较并交换），也常称为 Compare-And-Exchange：

```
CAS(V, A, B)
```

| 参数 | 含义                    |
| ---- | ----------------------- |
| V    | 目标内存地址            |
| A    | Expected，预期值        |
| B    | Desired，希望写入的新值 |

**虚假失败（Spurious Failure）**：即使实际值等于预期值，CAS 仍然可能返回失败。

CAS 虽然不需要传统互斥锁，但仍然存在以下问题：

| 问题           | 原因                                          |
| -------------- | --------------------------------------------- |
| ABA 问题       | 无法仅凭当前值判断数据是否曾经发生变化        |
| 自旋开销       | 高竞争时可能反复执行失败的 CAS                |
| 饥饿问题       | 某个线程可能长期竞争失败                      |
| 缓存行竞争     | 多核频繁修改同一内存位置                      |
| 多变量更新困难 | 单次 CAS 通常只能原子更新一个受支持的内存对象 |



**Test-And-Set（测试并设置）**：一种经典的原子操作，主要用于操作 boolean 标志位。

它完成两个动作：

1. 读取目标位置的旧值。
2. 将目标位置设置为 `true`（或者 1）。

整个过程具有原子性，并返回旧值。

- **Test-And-Set 不需要比较预期值，它会无条件地将目标设置为 true**

**优化：TTAS（Test-And-Test-And-Set）**

TTAS 的思想是先进行普通的原子读取，发现锁空闲后才执行原子读改写操作。



**Atomic Exchange（原子交换）**：将目标内存中的值无条件替换为一个新值，并返回旧值。











### **Mutex 互斥锁**

Mutex（Mutual Exclusion）用于保证同一时刻只有一个执行者进入临界区。

它最基本的状态：

```
state = 0：未加锁
state = 1：已加锁
```

获取锁时，线程尝试将状态从 `0` 原子地修改为 `1`。

释放锁时，将状态恢复为 `0`，必要时唤醒等待者。



**锁本身不会产生数据竞争：**锁本身必须依赖更底层的原子操作，例如：

- CAS（Compare-And-Swap）
- Atomic Exchange
- Test-And-Set
- LL/SC（Load-Linked / Store-Conditional）



锁的使用：

```cpp
#include <thread>
#include <mutex>

int count = 0;
std::mutex mtx;

void worker() {
    for (int i = 0; i < 100000; ++i) {
        // 没有手动调用 `lock()` 和 `unlock()`
        // 即使发生异常或者提前 return，也能正常释放锁
        std::lock_guard<std::mutex> lock(mtx);
        ++count;
    }
}

int main() {
    std::thread t1(worker);
    std::thread t2(worker);

    t1.join();
    t2.join();

    std::cout << count << '\n';
}
```

> 这是 C++ 中的 RAII 思想：
>
> - 对象构造 → 获取锁
> - 对象析构 → 释放锁

C++ 常用锁管理工具：

| 工具             | 用途                             |
| ---------------- | -------------------------------- |
| std::lock_guard  | 简单的作用域锁                   |
| std::unique_lock | 支持延迟加锁、提前解锁、条件变量 |
| std::scoped_lock | 可以安全地协调获取多把锁         |
| std::shared_lock | 管理共享读锁                     |

```go
var count int
var mu sync.Mutex

func main() {
    var wg sync.WaitGroup

    worker := func() {
        defer wg.Done()

        for i := 0; i < 100000; i++ {
            mu.Lock()
            count++
            mu.Unlock()
        }
    }

    wg.Add(2)

    go worker()
    go worker()

    wg.Wait()
    fmt.Println(count)
}

func increment() {
    // 使用 `defer` 保证函数退出时释放锁
    mu.Lock()
    defer mu.Unlock()

    count++
}
```

- 注意，`defer` 是在函数返回时执行，而不是在当前循环结束时执行。

  因此不能随意将 `defer mu.Unlock()` 放入一个需要反复获取同一把锁的循环中。

```Java
public class Main {
    private static int count = 0;
    private static final Object LOCK = new Object();

    static void worker() {
        for (int i = 0; i < 100000; i++) {
            synchronized (LOCK) {
                count++;
            }
        }
    }

    public static void main(String[] args)
            throws InterruptedException {

        Thread t1 = new Thread(Main::worker);
        Thread t2 = new Thread(Main::worker);

        t1.start();
        t2.start();

        t1.join();
        t2.join();

        System.out.println(count);
    }
}
```

- Java 也提供显式锁 `ReentrantLock`：

```java
import java.util.concurrent.locks.ReentrantLock;

ReentrantLock lock = new ReentrantLock();

lock.lock();

try {
    count++;
} finally {
    // 使用显式锁时，应当通过 `finally` 确保释放锁
    lock.unlock();
}
```



| 特性         | C++        | Go         | Java                   |
| ------------ | ---------- | ---------- | ---------------------- |
| 常用互斥锁   | std::mutex | sync.Mutex | synchronized           |
| 显式获取     | lock()     | Lock()     | lock()                 |
| 显式释放     | unlock()   | Unlock()   | unlock()               |
| 自动释放方式 | RAII       | defer      | synchronized / finally |
| 尝试获取     | try_lock() | TryLock()  | tryLock()              |
| 默认可重入   | 否         | 否         | 是（上述 Java 锁）     |



### **Spinlock 自旋锁**

普通阻塞式互斥锁在获取失败时，可以让线程进入等待状态。

而自旋锁在获取失败时，不立即挂起线程，而是**不断尝试获取锁**。—— **Busy Waiting（忙等待）**

```java
while (获取锁失败) {
    继续尝试
}
```



线程挂起和唤醒可能涉及调度、上下文切换、内核操作等开销。

假设锁只需要等待极短的时间：“等待锁释放的成本 < 挂起和唤醒线程的成本”

那么自旋等待可能更划算。

但是如果临界区执行时间很长，自旋会持续浪费 CPU。

| 特性            | 阻塞式 Mutex     | Spinlock         |
| --------------- | ---------------- | ---------------- |
| 获取失败        | 可能挂起         | 持续尝试         |
| 等待时 CPU 消耗 | 较低             | 较高             |
| 调度开销        | 可能存在         | 通常避免主动挂起 |
| 临界区很短      | 可能不如自旋     | 适合             |
| 临界区很长      | 适合             | 不适合           |
| 单核环境        | 通常更合适       | 通常收益很低     |
| 多核环境        | 适合             | 特定场景适合     |
| 临界区包含 I/O  | 可以使用但应谨慎 | 不适合           |



```cpp
#include <atomic>

class SpinLock {
private:
    std::atomic_flag flag = ATOMIC_FLAG_INIT;

public:
    void lock() {
        while (flag.test_and_set(
            std::memory_order_acquire)) {
            // 获取锁时建立 Acquire 语义，约束后续临界区中的内存访问
            // Busy waiting
        }
    }

    void unlock() {
        // 释放锁时建立 Release 语义，保证之前的相关操作能够通过锁同步传递给下一位持有者
        flag.clear(std::memory_order_release);
    }
};
```



```go
import "sync/atomic"

type SpinLock struct {
    state atomic.Int32
}

func (s *SpinLock) Lock() {
    // 原子操作提供顺序一致性语义（Sequential Consistency）
    for !s.state.CompareAndSwap(0, 1) {
        // Busy waiting
    }
}

func (s *SpinLock) Unlock() {
    s.state.Store(0)
}
```

- 实际项目中通常应优先使用 `sync.Mutex`，而不是自己实现自旋锁。

```java
import java.util.concurrent.atomic.AtomicBoolean;

class SpinLock {
    private final AtomicBoolean locked =
        new AtomicBoolean(false);

    public void lock() {
        while (!locked.compareAndSet(false, true)) {
            // 向 JVM 提供自旋提示
            Thread.onSpinWait();
        }
    }

    public void unlock() {
        locked.set(false);
    }
}
```

**自旋锁为什么在高竞争下性能很差**

假设有 8 个线程同时竞争同一把锁。

一个线程持有锁，其他 7 个线程不断尝试 CAS。

不仅会消耗 CPU，还会产生大量针对锁变量所在 Cache Line 的一致性流量。

频繁的原子读改写可能导致 Cache Line 的独占所有权在不同核心之间转移，产生 Cache Line Bouncing（缓存行乒乓）。

- 常见优化包括 TTAS（先读后尝试原子修改）、CPU Pause 指令、指数退避以及队列自旋锁（如 MCS Lock）。



### **自适应自旋锁**

现代锁实现通常不会简单地在阻塞和自旋之间二选一。而是采用混合策略：

这样可以兼顾低竞争时的性能和高竞争时的 CPU 利用率。

```mermaid
flowchart TD
    A[尝试获取锁] --> B{获取成功?}
    B -->|是| F[进入临界区]
    B -->|否| C[有限次数自旋]
    C --> D{获取成功?}
    D -->|是| F
    D -->|否| E[挂起等待]
    E --> G[被唤醒]
    G --> A
```



### **读写锁（Read-Write Lock）**

普通 Mutex 不区分读操作和写操作。

> 假设有一个共享的哈希表，100 个线程需要读取数据，只有一个线程偶尔修改数据。
>
> 如果使用 Mutex，那么即使两个线程都只进行读取，也不能同时进入临界区。

实际上，只要没有线程修改数据，多个线程通常可以安全地同时读取。因此引入了读写锁。

读写锁将锁分为两种：

- Read Lock（读锁、共享锁）：允许多个线程同时持有。
- Write Lock（写锁、**独占锁**）：只允许一个线程持有，并且**排斥所有读锁**。



```
readerCount = 当前[持有读锁]的线程数量
writerActive = 是否存在[写锁持有者]
waitingWriters = 正在等待的[写线程]数量
```

获取读锁：

```
检查是否存在[写线程持有锁]
检查当前读写优先策略
如果允许读取：
    readerCount++
否则：
    等待
```

获取写锁：

```
检查 readerCount 是否为 0
检查 writerActive 是否为 false
如果满足条件：
    writerActive = true
否则：
    等待
```



读写锁需要解决问题：当已经存在读线程，而新的读线程和写线程同时到达时，应该**优先允许谁获取锁**？

| 策略     | 原理                               | 缺点                                   |
| -------- | ---------------------------------- | -------------------------------------- |
| 读者优先 | 优先允许新的读线程进入             | **写线程可能饥饿 (Writer Starvation)** |
| 写者优先 | 有写线程等待时，阻止新的读线程进入 | 读线程可能长时间等待                   |
| 公平策略 | 尽量**按照等待顺序**分配锁         | 调度和协调成本可能更高                 |



C++17 引入了 `std::shared_mutex`。

- C++ 标准没有为 `std::shared_mutex` 规定统一的读者优先或写者优先策略，具体取决于实现

```CPP
#include <shared_mutex>
#include <mutex>

class SharedData {
private:
    int data = 0;
    std::shared_mutex mtx;

public:
    int read() {
        // 获取共享读锁
        std::shared_lock lock(mtx);
        return data;
    }

    void write(int value) {
        // 获取独占写锁
        std::unique_lock lock(mtx);
        data = value;
    }
};
```



```GO
import "sync"

type SharedData struct {
    data int
    mu   sync.RWMutex // 在有写线程等待获取锁时，会阻止后续新的读锁获取
}

func (s *SharedData) Read() int {
    s.mu.RLock()
    defer s.mu.RUnlock()

    return s.data
}

func (s *SharedData) Write(value int) {
    s.mu.Lock()
    defer s.mu.Unlock()

    s.data = value
}
```



```JAVA
import java.util.concurrent.locks.ReentrantReadWriteLock;

class SharedData {
    private int data = 0;
	// 支持可重入和可选的公平模式，并且支持写锁降级为读锁，但不支持直接将读锁升级为写锁
    private final ReentrantReadWriteLock rw = new ReentrantReadWriteLock();

    public int read() {
        rw.readLock().lock();

        try {
            return data;
        } finally {
            rw.readLock().unlock();
        }
    }

    public void write(int value) {
        rw.writeLock().lock();

        try {
            data = value;
        } finally {
            rw.writeLock().unlock();
        }
    }
}
```

**读写锁不一定比 Mutex 快。**读写锁需要维护更多状态，例如读者数量、写者状态以及等待队列。

即使多个线程能够同时读取数据，它们仍然可能需要原子地修改读者计数，产生 Cache Line 竞争。

- **读写锁适合读多写少、读临界区具有一定执行成本的场景**



### **可重入锁（Reentrant Lock）**

可重入锁也叫递归锁（Recursive Lock）。它允许同一个锁持有线程**再次获取同一把锁**，而**不会阻塞自己**。



可重入锁通常需要额外记录两个信息：

```
owner：当前持有锁的线程 ID
holdCount：当前线程获取锁的次数
```



```cpp
#include <mutex>

std::recursive_mutex mtx; // 同一个线程可以重复获取 `recursive_mutex`

void B() {
    std::lock_guard lock(mtx);
    // Business logic
}

void A() {
    std::lock_guard lock(mtx);
    B();
}
```



Go 的 `sync.Mutex` 不可重入。(不提供标准可重入锁)

```go
var mu sync.Mutex

func A() {
    mu.Lock()
    defer mu.Unlock()

    B()
}

func B() {
    mu.Lock() // 无法继续
    defer mu.Unlock()
}
```

- Go 的 **Mutex 不绑定特定 goroutine 所有者**，甚至允许一个 goroutine 加锁，另一个 goroutine 解锁（前提是程序正确协调）。

通常更推荐重构函数：

```go
func A() {
    mu.Lock()
    defer mu.Unlock()

    bLocked()
}

func B() {
    mu.Lock()
    defer mu.Unlock()

    bLocked()
}

// 调用者必须已经持有锁
func bLocked() {
    // Business logic
}
```

**Java：天然支持可重入**

```java
class Service {
    public synchronized void A() {
        B();
    }

    public synchronized void B() {
        // Business logic
    }
}
```

两个实例方法都使用同一个 `this` 对象作为锁。同一个线程在 A 中获取锁之后，可以在 B 中再次获取该锁。

Java 的 `ReentrantLock` 同样支持可重入。



| 锁                       | 是否可重入 |
| ------------------------ | ---------- |
| C++ std::mutex           | 否         |
| C++ std::recursive_mutex | 是         |
| Go sync.Mutex            | 否         |
| Go sync.RWMutex          | 否         |
| Java synchronized        | 是         |
| Java ReentrantLock       | 是         |
| Java StampedLock         | 否         |

- 可重入锁只能解决同一线程重复获取同一把锁的问题，不能解决所有死锁问题。



### **公平锁与非公平锁**

**公平锁（Fair Lock）**倾向于按照**线程等待的先后顺序分配锁**，通常采用类似 FIFO 的等待队列。

**非公平锁（Unfair Lock）**允许**新到达的线程直接竞争锁**，即使已经存在等待时间更长的线程。

- 新线程抢在等待线程之前获取锁的行为称为 Barging（插队）。

**非公平锁通常吞吐量更高：**假设线程 B 已经被挂起，线程 D 正在 CPU 上运行。

如果采用非公平锁，D 可以直接获取空闲锁，立即执行临界区。

因此，非公平锁可能减少锁空闲时间、线程调度开销和上下文切换。

| 特性         | 公平锁         | 非公平锁       |
| ------------ | -------------- | -------------- |
| 等待顺序     | 倾向 FIFO      | 允许插队       |
| 吞吐量       | 通常较低       | 通常较高       |
| 等待时间波动 | 通常较小       | 可能较大       |
| 饥饿风险     | 较低           | 较高           |
| 适用场景     | 重视等待公平性 | 重视整体吞吐量 |



C++ 的 `std::mutex` 不提供公平性配置，也没有 FIFO 公平保证。

Go 的 `sync.Mutex` 会在普通模式和饥饿模式之间切换，兼顾吞吐量和长期等待问题。

Java 可以显式配置公平锁：

```java
// 非公平锁，默认模式
ReentrantLock lock1 = new ReentrantLock();

// 公平锁
ReentrantLock lock2 = new ReentrantLock(true);
```

- 即使是公平模式的 `ReentrantLock`，无参数的 `tryLock()` 也允许在锁空闲时直接获取锁，而不遵守公平排队策略。

### **乐观锁与悲观锁**

> 非常高频的知识点。不仅出现在并发编程中，还出现在数据库、Redis 和分布式系统中。

**悲观锁（Pessimistic Lock）**认为**并发冲突可能发生**，因此在**访问共享资源之前，先通过锁阻止其他线程**进行冲突操作。

1. 获取锁
2. 读取数据
3. 修改数据
4. 写回数据
5. 释放锁

典型代表包括 **Mutex**、独占写锁以及数据库中的**排他锁**。



**乐观锁（Optimistic Lock）**认为并发**冲突不一定经常发生**，因此**不提前独占**资源，而是在**提交修改时检查**数据是否已经发生变化。

- 如果没有发生冲突，则提交成功。
- 如果**发生冲突，则重试或者返回失败**。

乐观锁的常见实现方式有 CAS 和 Version Number（版本号）。

> 严格来说，乐观锁是一种并发控制策略，不一定存在传统意义上的锁对象。

**C++：CAS 实现乐观更新**

```CPP
#include <atomic>

std::atomic<int> count{0};

void increment() {
    // 两个线程都读取到 `count = 0`，只有一个线程能够成功将其修改为 1，另一个线程需要重新尝试
    int old = count.load();

    while (!count.compare_exchange_weak(
        old, old + 1)) {
        // 失败时 old 会更新为观察到的值
    }
}
```

```GO
import "sync/atomic"

var count atomic.Int64

func increment() {
    for {
        old := count.Load()

        if count.CompareAndSwap(old, old+1) {
            return
        }
    }
}
```

```JAVA
import java.util.concurrent.atomic.AtomicInteger;

AtomicInteger count = new AtomicInteger(0);

void increment() {
    while (true) {
        int old = count.get();

        if (count.compareAndSet(old, old + 1)) {
            return;
        }
    }
}
```



**数据库中的版本号机制:**

```
SELECT stock, version
FROM products
WHERE id = 1;
```

更新时：

```
UPDATE products
SET stock = stock - 1,
    version = version + 1
WHERE id = 1
  AND version = 5
  AND stock > 0;
```

- 如果受影响行数为 1，则更新成功；如果为 0，则说明更新条件未满足，需要判断是版本冲突、库存不足还是其他原因。

| 特性       | 悲观锁                 | 乐观锁                        |
| ---------- | ---------------------- | ----------------------------- |
| 核心思想   | 提前防止冲突           | 提交时检测冲突                |
| 发生冲突   | 等待或获取失败         | 重试或返回失败                |
| 低竞争场景 | 存在加锁成本           | 通常适合                      |
| 高竞争场景 | 通常更容易控制重试成本 | 可能大量重试                  |
| 典型实现   | Mutex                  | CAS、版本号                   |
| 死锁风险   | 可能存在               | 纯 CAS 更新没有传统锁等待死锁 |
| 饥饿风险   | 可能存在               | 可能存在                      |
| 复杂临界区 | 相对容易实现           | 实现难度较高                  |



### **Futex：Linux 锁的底层机制**

Futex 的全称是 Fast Userspace Mutex。

每次获取和释放 Mutex 都必须调用操作系统：

```
用户态
  |
  | system call
  v
内核态
  |
  | 获取锁
  v
用户态
```

而实际上，无竞争情况下只需要通过原子操作修改一个共享内存中的锁状态即可。

因此 Linux 提供了 Futex 机制。

**Futex 的核心思想：无竞争时在用户态完成操作，有竞争且需要阻塞时才请求内核帮助。**

- Fast Path（快速路径）：通过用户态原子操作直接获取锁。
- Slow Path（慢速路径）：处理锁竞争、等待、挂起和唤醒。

**Futex 的两个核心操作**

| 操作       | 功能                                                 |
| ---------- | ---------------------------------------------------- |
| FUTEX_WAIT | 当指定内存中的值仍等于预期值时，原子地检查并进入等待 |
| FUTEX_WAKE | 唤醒在对应 Futex 上等待的指定数量的线程              |

- Futex 本身并不是一个完整的高级 Mutex，而是操作系统提供的等待和唤醒机制。
- 锁的状态管理、所有权、公平性等逻辑通常由用户态锁实现负责。



| 语言 | Linux 下常见的实现路径                                     |
| ---- | ---------------------------------------------------------- |
| C++  | std::mutex → pthread_mutex → 原子操作 / Futex              |
| Go   | sync.Mutex → Runtime Semaphore → goroutine 调度机制        |
| Java | ReentrantLock → AQS → LockSupport.park → JVM / OS 等待机制 |



### **锁竞争（Lock Contention）**

当**多个线程同时尝试获取同一把锁**时，就发生了锁竞争。

通常分为：

| 类型            | 描述                     |
| --------------- | ------------------------ |
| Uncontended     | 无竞争，线程直接获取锁   |
| Low Contention  | 低竞争，偶尔需要等待     |
| High Contention | 高竞争，大量线程同时等待 |

- 锁竞争是并发系统性能下降的主要原因之一。

**线程越多，性能反而可能越差。**

> 假设所有线程都需要获取同一把全局锁。虽然系统有多个 CPU 核心，但是由于所有线程都需要进入同一个临界区，这部分代码实际上仍然是串行执行的。
>
> 之外，还增加了原子操作、缓存一致性通信、线程挂起与唤醒、上下文切换等额外成本。



**Amdahl's Law（阿姆达尔定律）**描述了程序中串行部分对并行加速比的限制。

$S(N)=\frac{1}{(1-P)+\frac{P}{N}}$

其中：

- \(P\)：可以并行执行的比例。
- \(N\)：并行处理单元数量。
- \(S(N)\)：理论加速比。

> 如果程序有 20% 的部分必须串行执行，那么即使拥有无限个 CPU 核心，理论最大加速比也只有 5 倍。

高性能并发系统需要尽可能减少全局共享状态。



### **减少锁竞争**

**方法一：缩小锁的粒度(granularity)**

核心思想：**只保护必须保护的共享状态。**

```cpp
void process() {
    // 前两个操作不需要访问受保护的共享状态，就不应该将它们放入临界区
    readFile();
    auto result = calculate();

    std::lock_guard lock(mtx);
    updateSharedData(result);
}
```

**方法二：锁分段（Lock Striping）**

不同分段上的操作可以并行执行，不再竞争同一把全局锁。

典型应用是分片哈希表、分片缓存、分片计数器。

**方法三：减少共享数据**

例如将一个全局计数器拆分成多个局部计数器。

```sh
Thread 1 → Local Counter 1
Thread 2 → Local Counter 2
Thread 3 → Local Counter 3
Thread 4 → Local Counter 4
                  |
                  v
            汇总计算结果
```

可以减少对同一个内存地址的频繁修改。

**方法四：选择更合适的并发机制**

| 场景           | 可考虑的方案          |
| -------------- | --------------------- |
| 简单计数器     | **原子操作**          |
| 读多写少       | 读写锁、不可变快照    |
| 高频统计计数   | **分片计数器**        |
| 多线程任务传递 | 并发队列、**Channel** |
| 共享哈希表     | 分片锁、并发哈希表    |
| 极短的临界区   | 自适应自旋机制        |
| 大量独立任务   | 线程局部数据          |

> 优化思想在高性能服务器、数据库、Redis、推理引擎和分布式系统中都很常见。



### Go Mutex底层

将 Mutex 的核心状态抽象为：

```go
type Mutex struct {
    state int32
    sema  uint32
}
```

`state` 通过一个整数的不同位保存多个状态。

**Mutex.state 位结构**

| 状态          | 作用                                           |
| ------------- | ---------------------------------------------- |
| mutexLocked   | 是否已被锁定                                   |
| mutexWoken    | 协调已唤醒或正在竞争的等待者，避免不必要的唤醒 |
| mutexStarving | 是否处于饥饿模式                               |
| waiter count  | 等待者数量                                     |
| sema          | Runtime 等待与唤醒使用的信号量状态             |

**Fast Path**：

```
if atomic.CompareAndSwapInt32(&m.state, 0, 1) {
    return
}
```

- 如果没有竞争，就直接通过 CAS 获取锁。
- 如果获取失败，则进入 `lockSlow()`。

**Normal Mode 普通模式**

普通模式下，等待者通常**按照队列组织**。但是被唤醒的 goroutine 并不会立即拥有锁，而是需要**与新到达的 goroutine 重新竞争**。

```
G1 释放锁
    |
    +--> 唤醒 G2
    |
    +--> 新到达的 G3 直接竞争
```

**Starvation Mode 饥饿模式**

Go 经典 Mutex 实现中，如果一个等待者获取锁的等待时间超过约 1ms，并满足相关竞争条件，就可能触发饥饿模式。

饥饿模式下：

- 锁的所有权倾向于**直接交接给队首等待者**。
- 新到达的 goroutine 不再通过普通方式抢占锁。
- 新等待者进入等待队列。
- 不再进行普通模式下的主动自旋竞争。

**普通模式**：优先考虑吞吐量

**饥饿模式**：优先缓解长期等待

当接收锁的等待者发现自己是最后一个等待者，或者自己的等待时间较短时，可以退出饥饿模式。



**Go Mutex 阻塞的是线程还是 goroutine？**

通常情况下，`sync.Mutex` 竞争失败进入等待时，Go Runtime 会挂起当前 goroutine，而不是直接让对应的操作系统线程一直等待这把 Mutex。

```
M：操作系统线程
P：调度资源
G：goroutine
```

M 可以继续执行其他可运行的 goroutine。



### **Java AQS 底层实现**

**AbstractQueuedSynchronizer（抽象队列同步器）**位于 `java.util.concurrent.locks` 包中，为许多同步工具提供通用的底层框架。

- AQS 本身不是一把具体的锁，而是负责同步状态管理、等待队列、线程挂起与唤醒的基础设施。

- `synchronized` 和 `StampedLock` 并不是基于 AQS 实现的。

**AQS 的三个核心组成部分**

**第一部分：同步状态 state**

AQS 内部维护一个具有 volatile 语义的整数状态。

```
private volatile int state;
```

并提供操作状态的方法：

```
getState();
setState(newState);
compareAndSetState(expected, newState);
```

不同同步工具可以赋予 state 不同的含义。

| 同步工具               | state 的含义           |
| ---------------------- | ---------------------- |
| ReentrantLock          | 独占锁的重入次数       |
| Semaphore              | 剩余许可证数量         |
| CountDownLatch         | 尚未完成的计数         |
| ReentrantReadWriteLock | 编码后的读锁与写锁计数 |

**第二部分：等待队列**

AQS 使用一种基于 CLH 思想改造的同步等待队列。

它通过队列组织获取同步状态失败的线程。

节点通常记录等待线程、前后节点关系和等待状态等信息。

**第三部分：线程挂起与唤醒**

AQS 通过 `LockSupport` 管理等待线程。

```
LockSupport.park();

LockSupport.unpark(thread);
```

`park()` 可以挂起当前线程，`unpark()` 为指定线程提供一个许可，使其能够继续运行。

LockSupport 的许可最多只有一个，不能无限累积。

如果先调用 `unpark()`，随后对应线程调用 `park()`，它可以消耗已有许可而直接返回。这与传统的简单通知机制有所不同。



**ReentrantLock 如何实现可重入？**

假设线程 A 第一次获取锁：

```
state = 0

CAS(state, 0, 1) 成功

owner = Thread A
state = 1
```

线程 A 再次获取：

```
发现 owner == 当前线程

state = state + 1

state = 2
```

线程 A 第一次释放：

```
state = 1
```

线程 A 第二次释放：

```
state = 0
owner = null

唤醒合适的等待者
```

**ReentrantLock 如何实现公平锁？**

公平锁与非公平锁的关键区别之一，是获取空闲锁时**是否检查前面存在排队等待者**。

```
if (state == 0) {
    if (!hasQueuedPredecessors()
            && compareAndSetState(0, 1)) {
        setExclusiveOwnerThread(current);
        return true;
    }
}
```

非公平锁的逻辑：

```
if (state == 0) {
    if (compareAndSetState(0, 1)) {
        setExclusiveOwnerThread(current);
        return true;
    }
}
```

非公平锁允许新线程直接尝试 CAS，而公平锁通常先检查是否存在排在当前线程之前的等待者。



** AQS 的独占模式和共享模式**

| 模式           | 特点                           | 典型应用                  |
| -------------- | ------------------------------ | ------------------------- |
| Exclusive Mode | 同一时刻只有一个独占持有者     | ReentrantLock             |
| Shared Mode    | 可以允许多个执行者通过同步条件 | Semaphore、CountDownLatch |
| 混合模式       | 同时支持共享与独占             | ReentrantReadWriteLock    |

**AQS 与 Condition**

Java 的 `ReentrantLock` 还可以创建 Condition：

```
ReentrantLock lock = new ReentrantLock();

Condition condition = lock.newCondition();
```

Condition 拥有独立的条件等待队列。

### **Java synchronized 底层实现**

Java 的每个对象都可以作为 Monitor（监视器）同步机制的关联对象。

```java
synchronized (obj) {
    // Critical section
}
```

不同写法对应的锁对象：

| 写法                     | 锁对象            |
| ------------------------ | ----------------- |
| synchronized(obj)        | obj               |
| synchronized 实例方法    | this              |
| static synchronized 方法 | 对应的 Class 对象 |

**字节码层面的实现**

同步代码块通常使用 JVM 字节码指令：

```
monitorenter

    Critical Section

monitorexit
```

而 synchronized 方法通过方法的 `ACC_SYNCHRONIZED` 标志，由 JVM 在方法调用和退出时处理同步。



**synchronized 的锁升级**

```
无锁
  ↓
偏向锁（Biased Lock）
  ↓
轻量级锁（Lightweight Lock）
  ↓
重量级锁（Heavyweight Lock）
```

其核心思想是：在**低竞争时尽量使用成本较低**的机制，在竞争增加时使用更完整的 Monitor 等待机制。

| 状态     | 传统实现中的核心思想            |
| -------- | ------------------------------- |
| 无锁     | 当前没有线程持有锁              |
| 偏向锁   | 优化同一线程反复获取锁的情况    |
| 轻量级锁 | 尽量通过用户态快速操作完成加锁  |
| 重量级锁 | 使用 Monitor 管理复杂竞争与等待 |

- 上述四阶段模型主要适用于较早版本的 HotSpot。JDK 15 默认禁用了偏向锁，后续版本进一步演进了轻量级锁实现。
- 需要掌握的是低竞争快速路径、竞争处理、Monitor 和线程等待机制。



| 特性         | synchronized              | ReentrantLock      |
| ------------ | ------------------------- | ------------------ |
| 实现层级     | JVM 内置机制              | Java 并发库        |
| 底层框架     | Monitor                   | AQS                |
| 可重入       | 是                        | 是                 |
| 公平模式     | 不提供配置                | 支持               |
| 自动释放     | 支持                      | **需要 finally**   |
| 尝试获取锁   | 不直接支持                | tryLock            |
| 超时获取锁   | 不直接支持                | 支持               |
| 可中断获取锁 | 不直接支持                | lockInterruptibly  |
| 条件等待     | wait / notify             | Condition          |
| 多个条件队列 | 每个 Monitor 一个 WaitSet | 支持多个 Condition |

- 如果只是简单的互斥操作，可以优先考虑 synchronized；
- 如果**需要公平性、超时获取、可中断获取**或者多个条件队列，可以考虑 ReentrantLock。



| 特性         | C++              | Go                | Java                   |
| ------------ | ---------------- | ----------------- | ---------------------- |
| 常用锁       | std::mutex       | sync.Mutex        | ReentrantLock          |
| 主要调度对象 | **OS Thread**    | **Goroutine**     | 平台线程或虚拟线程     |
| 快速路径     | 原子操作         | **CAS**           | CAS                    |
| 慢速路径     | OS 同步机制      | Runtime Semaphore | AQS 等待机制           |
| 可重入       | recursive_mutex  | 无标准可重入锁    | 支持                   |
| 公平性       | 标准不保证       | **普通/饥饿**模式 | 可配置                 |
| 读写锁       | shared_mutex     | RWMutex           | ReentrantReadWriteLock |
| 自动释放     | RAII             | **defer**         | finally / synchronized |
| 内存同步     | C++ Memory Model | Go Memory Model   | Java Memory Model      |

核心思想是高度一致的：

```
原子操作
    +
同步状态管理
    +
内存序保证
    +
竞争处理
    +
等待与唤醒
    =
高级锁机制
```





| 学习内容         | 掌握深度                         | 优先级     |
| ---------------- | -------------------------------- | ---------- |
| Mutex、自旋锁    | 能解释原理并手写简化实现         | P0         |
| 读写锁           | 能解释兼容关系与饥饿问题         | P0         |
| 乐观锁、悲观锁   | 能结合 CAS 和数据库举例          | P0         |
| Futex            | 能完整讲解用户态和内核态快慢路径 | P0         |
| 锁与内存模型     | 能解释 Happens-Before            | P0         |
| 锁竞争与优化     | 能结合实际项目分析               | P0         |
| 公平锁、可重入锁 | 能解释底层状态管理               | P1         |
| C++ RAII 锁管理  | 能熟练编写代码                   | P0（C++）  |
| Go Mutex 源码    | 能解释 state、sema 和两种模式    | P0（Go）   |
| Java AQS         | 能画出获取锁、排队、唤醒流程     | P0（Java） |
| Java Monitor     | 理解 synchronized 底层原理       | P0（Java） |
| MCS、CLH 自旋锁  | 理解基本思想即可                 | P2         |



# 下一章：原子操作与无锁编程**

第五章解决的是如何通过锁实现线程安全。

但是锁可能带来线程等待、上下文切换、缓存竞争、死锁和串行化等问题。

那么，能不能不使用传统的互斥锁，也实现线程安全？

这就是下一章的核心内容。

| 第六章知识点                | 重要程度 |
| --------------------------- | -------- |
| Atomic 原子变量             | ★★★★★    |
| CAS 底层实现                | ★★★★★    |
| CAS 与 CPU 原子指令         | ★★★★★    |
| CAS 自旋重试                | ★★★★★    |
| ABA 问题                    | ★★★★★    |
| LL/SC                       | ★★★★☆    |
| Memory Order 六种内存序     | ★★★★★    |
| Relaxed / Acquire / Release | ★★★★★    |
| Sequential Consistency      | ★★★★★    |
| Blocking / Non-blocking     | ★★★★★    |
| Obstruction-Free            | ★★★★☆    |
| Lock-Free                   | ★★★★★    |
| Wait-Free                   | ★★★★★    |
| 无锁栈与无锁队列            | ★★★★★    |
| Hazard Pointer              | ★★★★☆    |
| Epoch-Based Reclamation     | ★★★★☆    |
