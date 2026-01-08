# Lab-8 并发

## 1. 实验目的

- 理解程序、进程和多线程概念及特点
- 理解线程的状态、生命周期及调度策略
- 理解并掌握线程类 `Thread` 和 `Runnable` 接口，并能够进行相关应用的程序设计，实现多线程编程

## 2. 实验题目

### 2.1 概念：程序、进程、线程

简述程序、进程、线程的概念。

### 2.2 概念：死锁

简述产生死锁的四个条件。

### 2.3 概念：创建进程

简述创建进程的两种方式以及它们的优缺点。

### 2.4 概念：判断题

1. 进程是线程 `Thread` 内部的一个执行单元，它是程序中一个单一顺序控制流程。
2. 一个进程可以包括多个线程。两者的一个主要区别是：线程是资源分配的单位，而进程是 CPU 调度 and 执行的单位。
3. 线程可以用 `yield` 使低优先级的线程运行。
4. 当一个线程进入一个对象的一个 `synchronized` 方法后，其它线程可以再进入该对象的其它同步方法执行。
5. `notify` 是唤醒所在对象 `wait pool` 中的第一个线程。

### 2.5 阅读程序并回答问题

阅读下面的程序并回答问题：

```java
public class Main {
    public static void main(String[] args) {
        SyncThread syncThread = new SyncThread();
        Thread thread1 = new Thread(syncThread, "SyncThread1");
        Thread thread2 = new Thread(syncThread, "SyncThread2");
        thread1.start();
        thread2.start();
    }
}

class SyncThread implements Runnable {
    private static int count;

    public SyncThread() {
        count = 0;
    }

    public synchronized void run() {
        for (int i = 0; i < 5; i++) {
            try {
                System.out.println(Thread.currentThread().getName() + ": " + (count++));
                Thread.sleep(100); // ***
            } catch (InterruptedException e) {
                e.printStackTrace();
            }
        }
    }

    public int getCount() {
        return count;
    }
}
```

1. 写出程序输出。
2. 使用 `synchronized` 修饰 `run` 的作用是什么？
3. 标号 `***` 处的 `sleep` 的作用是什么？如果改为 `wait(100)` 输入会发生改变吗？为什么？

### 2.6 阅读程序并回答问题

阅读下面的程序并回答问题：

```java
public class ThreadPrint {
    public static void main(String[] args) throws InterruptedException {
        Object a = new Object();
        Object b = new Object();
        Object c = new Object();
        MyThread threadA = new MyThread("A", c, a);
        MyThread threadB = new MyThread("B", a, b);
        MyThread threadC = new MyThread("C", b, c);
        new Thread(threadA).start();
        Thread.sleep(100);
        new Thread(threadB).start();
        Thread.sleep(100);
        new Thread(threadC).start();
        Thread.sleep(100);
    }
}

class MyThread implements Runnable {
    private String name;
    private Object prev;
    private Object self;

    public MyThread(String name, Object prev, Object self) {
        this.name = name;
        this.prev = prev;
        this.self = self;
    }

    @Override
    public void run() {
        int count = 10;
        while (count > 0) {
            synchronized (prev) {
                synchronized (self) {
                    System.out.print(name);
                    count--;
                    // ===1===
                }
                try {
                    if (count == 0) {
                        // ===2===
                    } else {
                        // ===3===
                    }
                } catch (InterruptedException e) {
                    e.printStackTrace();
                }
            }
        }
    }
}
```

1. 阅读程序并补全。
2. 说明该程序的功能。
3. 主方法中的 `Thread.sleep(100)` 语句能否省略？请给出原因。
4. 主方法中的 `Thread.sleep(100)` 语句全部去除后程序会出现死锁吗？请给出原因。

### 2.7 编程题

创建两个线程，其中一个输出 `1-52` ，另外一个输出 `A-Z` 。

输出格式示例如下：

```
12A 34B 56C 78D 12A 34B 56C 78D 910E 1112F 1314G 1516H 1718I 1920J 2122K 2324L 2526M 2728N 2930O 3132P 3334Q 3536R 3738S 3940T 4142U 4344V 4546W 4748X 4950Y 5152Z
```

> - 可以参考上一题。
> - 确保你的程序能够正常结束，不要在输出 `Z` 之后一直阻塞下去。

### 2.8 编程题

在多线程应用程序中，线程间的协调和通信是常见的需求。通过使用 `wait()` 和 `notify()` 方法，线程可以实现基本的通信。

要求：

- 创建一个生产者消费者模型，其中生产者线程生产数据，消费者线程消费数据。
- 使用 `Object` 类的 `wait()` 和 `notify()` 方法来实现线程间的通信。
- 生产者线程在生产数据后通知消费者线程，消费者线程在消费数据后通知生产者线程。

提示：

- 使用 `synchronized` 块来保证 `wait()` 和 `notify()` 方法的正确使用。
- 确保生产者和消费者线程在合适的条件下进行等待和通知。

## 3. 补充知识

除了上面提到的并发编写方式，Java还提供了多种异步编程机制，主要包括 `CompletableFuture` 、`Future` 、`ExecutorService` 、以及 `Reactive Streams` 等。这些机制能够有效地处理并发任务，简化异步编程模型。

### 3.1 `CompletableFuture`

`CompletableFuture` 是Java8引入的，提供了一种更简洁、强大的异步编程方式。它允许通过非阻塞的方式进行计算，并在计算完成后执行某些操作。

```java
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutionException;

public class CompletableFutureExample {
    public static void main(String[] args) {
        CompletableFuture.supplyAsync(() -> {
            // 模拟长时间的计算
            try {
                Thread.sleep(2000);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
            return "Hello";
        }).thenApply(result -> {
            // 处理计算结果
            return result + " World";
        }).thenAccept(System.out::println)
        .exceptionally(ex -> {
            // 处理异常
            ex.printStackTrace();
            return null;
        });
        // 主线程可以继续执行其他任务
        System.out.println("Main thread continues...");
        // 等待异步任务完成
        try {
            Thread.sleep(3000); // 确保主线程等待异步任务完成
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
    }
}
```

### 3.2 `Future` 和 `ExecutorService`

`Future` 是Java5引入的，它代表一个异步计算的结果。`ExecutorService` 用于提交任务并返回 `Future` 对象。可以使用 `Future` 来检查任务是否完成，取消任务以及获取任务结果。

```java
import java.util.concurrent.Callable;
import java.util.concurrent.ExecutionException;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.Future;

public class FutureExample {
    public static void main(String[] args) {
        ExecutorService executor = Executors.newFixedThreadPool(1);
        Callable<String> task = () -> {
            // 模拟长时间的计算
            Thread.sleep(2000);
            return "Hello World";
        };
        Future<String> future = executor.submit(task);
        // 主线程可以继续执行其他任务
        System.out.println("Main thread continues...");
        try {
            // 阻塞直到结果返回
            String result = future.get();
            System.out.println("Result from future: " + result);
        } catch (InterruptedException | ExecutionException e) {
            e.printStackTrace();
        }
        executor.shutdown();
    }
}
```

### 3.3 Reactive Streams

Reactive Streams是Java9引入的，通过 `java.util.concurrent.Flow` 类库提供了支持反应式编程的API。它使得流的处理更加简洁，支持流的异步处理和背压机制。

```java
import java.util.concurrent.Flow;
import java.util.concurrent.SubmissionPublisher;

public class ReactiveStreamsExample {
    public static void main(String[] args) {
        SubmissionPublisher<String> publisher = new SubmissionPublisher<>();
        publisher.subscribe(new Flow.Subscriber<String>() {
            private Flow.Subscription subscription;
            @Override
            public void onSubscribe(Flow.Subscription subscription) {
                this.subscription = subscription;
                subscription.request(1); // 请求1个数据项
            }
            @Override
            public void onNext(String item) {
                System.out.println("Received: " + item);
                subscription.request(1); // 请求下一个数据项
            }
            @Override
            public void onError(Throwable throwable) {
                throwable.printStackTrace();
            }
            @Override
            public void onComplete() {
                System.out.println("Stream completed");
            }
        });
        // 发布数据
        publisher.submit("Hello");
        publisher.submit("World");
        // 关闭发布者
        publisher.close();
    }
}
```
