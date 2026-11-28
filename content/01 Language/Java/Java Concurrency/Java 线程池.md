线程池是 Java 生态中最常见的提高线程资源利用率的做法。

其优势在于：
- 提高线程资源利用率
	- 使用线程池可以重复利用已创建的线程，减少用户态与内核态之间相互转换的过程，因为从池中取线程是用户态操作，而创建线程则需要内核参与。
- 提高响应速度
	- 在池中有空闲线程时，任务无需等待线程创建就可以立即执行。
- 提高线程的可管理性
	- 合理地配置线程池，监控线程的运行状态。

# 核心参数

## corePoolSize

一般情况下会一直存活的线程，不会被超时回收。

## maximumPoolSize

核心线程数 + 非核心线程数。当工作队列满时，会创建非核心线程，如果使用无界队列，该参数将失效。

## workQueue

如果核心线程均在执行任务，继续添加的任务会存放到任务队列作为缓冲。

- PriorityBlockingQueue
	- 无界阻塞队列。
- ArrayBlockingQueue
	- 有界阻塞队列，强制指定容量。
	- 入队和出队使用同一把锁，因此吞吐量略低于 LinkedBlockingQueue。
- LinkedBlockingQueue
	- 非强制有界阻塞队列，如果构造时不传容量，则相当于无界队列。
	- 入队和出队使用不同的锁。
- SynchronousQueue
	- 零容量的阻塞队列。
	- 生产者投递任务后不会返回，而是会等待消费者来取走这个元素。消费者在取任务时，如果没有生产者在等待，它也会被阻塞，直到有生产者提供数据。
	- 因此它的行为类似于 ‘移交’，直接将任务从生产者交给消费者。在这种队列下，线程池的 maximumPoolSize 通常被设置为无限大，适合一些快问快答的场景。

## handler

如果线程池在以最大线程数运行，继续添加任务就会触发拒绝策略。

- AbortPolicy（默认）
	- 放弃任务并抛出异常。在关键业务中使用，可以在系统无法承受并发量时及时发现。
- DiscardPolicy
	- 直接放弃任务，相当于 AbortPolicy 的静默版本，适合一些不太重要的业务。
- CallerRunsPolicy
	- 由添加任务的线程（生产者）负责执行该任务。在不想放弃任务的时候使用，此时生产者在帮助消费，不能继续生产（添加任务）。
	- 极端情况下，有可能生产者消费这一任务需要花费很长时间，而在这个过程中，线程池已经将任务队列中的任务全部消费完了，接下来线程池就会陷入饥饿。
- DiscardOldestPolicy
	- 喜新厌旧，即从队列中把队头挤出去，重新尝试添加该任务到队尾。

# 非核心参数

keepAliveTime
- 一般情况下只针对非核心线程，如果在这个时长内没有执行任何任务，则会被回收。
- 因此在一般情况下，线程池中的线程数目会在 \[corePoolSize，maximumPoolSize\] 的范围内动态变化。

threadFactory
- 使所有线程都可以在创建时获得统一的处理，从而为池中的所有线程提供统一的配置。
- 如果不填，则会使用 Executors 类中默认的线程工厂实现，该实现会为每个线程设置一个线程组、一个名称前缀，并确保线程不是守护线程且具有正常的优先级。
- 如果想自己命名和决定是否为守护线程，可以实现 ThreadFactory 接口。

# 工作原理

初始时线程池内部的工作线程数为 0。只有当新任务提交时，才会按需创建线程（懒加载）。

当任务提交到线程池时：

- 当前线程数 < corePoolSize：创建新线程执行任务（即使有其他空闲线程）。

- 当前线程数 >= corePoolSize：将任务放入队列等待，当有空闲线程时取出执行。

- 队列已满且线程数 < maximumPoolSize：创建新线程执行任务。

- 队列已满且线程数 >= maximumPoolSize：触发拒绝策略。

当线程空闲时间超过 keepAliveTime，多余的线程会被回收，直到线程数不超过 corePoolSize。

# 任务提交

两种基本方式：
- `void excute(Runnable command)`
- `<T> Future<T> submit(Callable<T> task)`

submit 可以接收任务返回值，也可以进行异常捕获。

```java
public <T> Future<T> submit(Callable<T> task) {
    if (task == null) throw new NullPointerException();
    RunnableFuture<T> ftask = new FutureTask<T>(callable); // 将任务包装为 FutureTask
    execute(ftask); // submit 依然调用 execute
    return ftask; // 返回 FutureTask 引用
}
```

# 线程池状态

![[Pasted image 20261019183516.png]]

调用 `shutdown()` 后，线程池将为空闲线程设置中断信号，线程池不再接受新任务，会直接采用拒绝策略，但会将正在执行的任务与缓冲区中的剩余任务执行完毕。

​调用 `shutdownNow()` 后，线程池将为所有线程设置中断信号，线程池不再接受新任务，会直接采用拒绝策略，然后直接将任务队列中的任务转移到一个 List 中返回给调用方。

注意，Java 中线程的中断始终是协作式的，因此即使调用 `shutdownNow()` 也不意味着对线程池的关闭可以很快成功，这还取决于任务是否能够对中断信号做出及时响应。如果任务不检查 `Thread.interrupted()` 状态，那么线程还是会继续执行完整个任务后才释放。因此，任务在原则上应该有响应中断信号的能力。

​调用 `shutdown()` 或 `shutdownNow()` 的线程并不会等待线程池 close，这两个方法都会立即返回。如果要等待线程池关闭完成，需主动调用 `awaitTermination(long timeout, TimeUnit unit)`。

## 正确关闭线程池

``` java
public void gracefulShutdown(ExecutorService executor,
							long timeout, 
							TimeUnit unit) throws InterruptedException {
    executor.shutdown(); // 阻止新任务提交

    try {
        // 等待现有任务完成
        if (!executor.awaitTermination(timeout, unit)) {
            executor.shutdownNow(); // 如果超时，尝试取消正在执行的任务
            // 再次等待，给任务响应中断的机会
            if (!executor.awaitTermination(timeout, unit)) {
                System.err.println("线程池未完全终止");
            }
        }
    } catch (InterruptedException e) {
        executor.shutdownNow(); // 如果当前线程被中断，也尝试立即关闭
        Thread.currentThread().interrupt(); // 恢复中断状态
    }
}
```

# 线程池的应用

[[Java 线程池的应用]]


