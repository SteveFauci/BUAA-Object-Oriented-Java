# Lab5：泛型

## 实验目的

* 掌握Java语言泛型的基本概念和语法
* 理解泛型在提高代码复用性、安全性和可读性方面的作用。
* 学会使用泛型类、泛型方法和通配符。
* 掌握Java集合框架中常用泛型类的基本用法，并能够在程序开发中灵活使用。

## 实验题目

### Q1. 泛型类的设计与实现

编写一个泛型类 `Pair<T1,T2>` 用于存储一对值，请实现以下功能：

1. 提供构造方法以初始化这对值。
2. 提供 `getter` 方法和 `setter` 方法。
3. 提供 `swap` 方法当这对值的类型相同时，交换这两个值的位置；当类型不同时，不做任何操作。

> 关于第三点要求，我们要保证的是 `T1` 和 `T2` 相同，如果 `T1` 和 `T2` 都是 `Parent` 类型，而这对值的类型分别是 `Child1` 和 `Child2` 类型，即 `Parent` 类的子类，我们也认为是可以交换的。

示例：

```java
class Parent {
    // fields and methods
}

class Child1 extends Parent {
    // fields and methods
}

class Child2 extends Parent {
    // fields and methods
}

class Main {
    public static void main(String[] args) {
        Parent child1 = new Child1();
        Parent child2 = new Child2();
        Pair<Parent, Parent> pair = new Pair<>(child1, child2);
        pair.swap(); // can swap the two values
        
        Pair<String, Integer> another = new Pair<>("str", 114514);
        another.swap(); // do nothing
    }
}
```

**本题不做要求，感兴趣的可以看看讨论区文章。🙃**

### Q2. 泛型方法的实现

编写一个工具类 `ArrayUtils` 包含一个泛型方法 `printArray` 用于打印任何类型的数组。

> 注意：需要支持一维数组及高维数组；有兴趣还可以做 `ArrayList` 等的打印支持。

打印示例：

```java
int[] arr1 = {1, 2, 3};
// output: [1, 2, 3]
int[][] arr2 = {{11, 12, 13}, {21, 22, 23}, {31, 32, 33}};
// output: [[11, 12, 13], [21, 22, 23], [31, 32, 33]]
```

可以添加必要的换行符改善打印效果。

### Q3. 泛型通配符的使用

定义一个泛型类 `Box<T>` 用于存储单个对象，并编写一个静态方法用于比较两个 `Box` 中存储的数值大小，并返回较大值。

```java
public class Box<T extends Number> {
    // other fields and methods ...
    public static Number compareBoxes(Box<? extends Number> b1, Box<? extends Number> b2) {
        // your implementation
    }
    // other fields and methods ...
}
```

> 注意，需要尽量保证不损失精度。

### Q4. 集合框架的使用

Java中的集合框架大量使用了泛型，以增强代码的类型安全性和灵活性。

下面请你使用集合框架中的 `LinkedList` 实现一个支持泛型的双端队列 `MyDeque` ：

```java
import java.util.LinkedList;

public class MyDeque<T> {
    private final LinkedList<T> elements;
    
    public MyDeque() {
        this.elements = new LinkedList<>();
    }
    
    public void addFirst(T element) {}
    
    public void addLast(T element) {}
    
    public T removeFirst() {}
    
    public T removeLast() {}
}
```

## 关于泛型

想要完全掌握泛型，这里的示例是远远不够的，大家需要自行查找相关资料进行学习。

* [Java泛型|菜鸟教程](https://www.runoob.com/java/java-generics.html)
* [The Basics of Java Generics](https://www.baeldung.com/java-generics)
* [Generic Types](https://docs.oracle.com/javase/tutorial/java/generics/types.html)

> 题外话，泛型不一定只能命名为单字母，也可以是一个单词或词组，比如 `Key` 和 `Value` 等，只不过看起来Java一般习惯使用单字母。
