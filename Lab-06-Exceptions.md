# Lab-6 异常

> 完备的异常处理机制是Java程序安全可靠的一大原因，灵活使用异常可以提高程序的鲁棒性，在编写代码中也能够以更优雅的方式处理潜在的错误，即使无法恢复，也能够提供有效的信息供开发人员调试程序以修改错误。

## 1. 实验目的

* 掌握Java中的异常概念和异常处理机制。
* 学会使用 `try-catch-finally` 结构进行异常处理。
* 学会创建自定义异常类。
* 理解检查型异常和非检查型异常的区别。
* 学会抛出异常，理解 `throw` 和 `throws` 关键字的区别。

> 异常并不等同于错误，异常只是表名程序没有按照期望的方式执行，我们捕获异常是为了让程序恢复运行，而错误往往是不可恢复的。当然，也可以认为不可恢复的异常是错误。

## 2. 实验题目

### 2.1 异常与错误

在Java中所有的异常处理都是围绕 `Throwable` 类展开的，它是Java中所有异常和错误的基类，继承结构如下：

```mermaid
graph TB;
A[Object] --> B[Throwable];
B --> C[Error];
B --> D[Exception];
D --> E[RuntimeException];
D --> F[IOException]
```

简述 `Error` 与 `Exception` 的区别。

### 2.2 检查型异常与非检查型异常

简述Java中的检查型异常与非检查型异常的区别，并通过程序案例触发检查型异常和非检查型异常。要求：

1. 简述两种异常的区别
2. 编写一个程序读取磁盘上的文件，并处理 `FileNotFoundException` 检查型异常。
3. 编写一个进行数组操作的程序，故意触发 `ArrayIndexOutOfBoundsException` 非检查型异常。

### 2.3 运行时异常和非运行时异常

简述运行时异常和非运行时异常的区别。

### 2.4 异常的抛出

简述Java异常处理中 `throw` 和 `throws` 关键字的区别。

### 2.5 自定义异常

用户可以创建自定义异常实现更加个性化的异常，用于提供更精细的异常信息等。

请创建一个 `BankAccount` 类，包含 `deposit` 方法 and `withdraw` 方法，并实现以下功能：

* 自定义异常 `InsufficientFundsException` 当提款金额超过账户余额时抛出该异常。
* 当 `withdraw` 方法不满足条件时抛出自定义异常。

提示：

* 通过扩展 `Exception` 类来创建自定义异常。
* 使用 `throw` 语句在条件不满足时触发自定义异常。
* 在自定义异常中提供有意义的错误信息，帮助用户理解问题所在。

### 2.6 异常的处理（一）

用户可以使用 `try-catch-finally` 结构进行异常处理。

编写一个 Java 程序，要求用户输入两个整数并进行除法运算。程序需要处理以下异常情况：

1. 输入的值不是整数（`InputMismatchException`）。
2. 除数为零（`ArithmeticException`）。
3. 无论是否发生异常，都应输出一条提示信息表明程序执行结束。

请使用 `try-catch-finally` 结构编写程序。

### 2.7 异常的处理（二）

在Java中使用 `try-with-resources` 结构相比于使用传统的 `try-catch-finally` 有很多好处：

* 在 `try` 语句中声明的资源会在 `try` 块执行完毕后自动关闭，无需显式调用 `close()` 方法。
* 该结构简化了资源管理，避免资源泄漏，使得代码更加简洁和安全。
* 该结构提高代码的可读性，不必在 `finally` 中手动关闭资源。

请编写一个Java程序，从指定的文件中读取内容并打印到控制台。使用 `try-with-resources` 结构来确保文件资源正确关闭。程序需要处理以下异常情况：

1. 文件未找到（`FileNotFoundException`）。
2. 读取文件时发生错误（`IOException`）。

### 2.8 改错

指出下列程序的错误并改正。

```java
import java.io.IOException;

public class Main {
    public static void start() throws IOException, RuntimeException {
        throw new RuntimeException("Unable to Start");
    }

    public static void main(String[] args) {
        try {
            start();
        } catch (Exception ex) {
            ex.printStackTrace();
        } catch (RuntimeException re) {
            re.printStackTrace();
        }
    }
}
```
