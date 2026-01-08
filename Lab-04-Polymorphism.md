# Lab4：多态&Object

> 至此，你已经见识到面向对象的三大的核心概念了——封装、继承和多态。😋
>
> - Encapsulation
> - Inheritance
> - Polymorphism

## 实验目的

- 理解静多态和动多态的概念
- 理解多态的必要性和实现机制
- 理解并灵活使用方法重载和方法覆盖
- 理解并灵活使用抽象类和抽象方法
- 理解接口的必要性（将接口用作 API）
- 掌握如何定义接口、实现接口
- 将接口用作类型、使用接口回调
- 理解并掌握接口的继承
- 面向接口的编程
- 简单了解 `Object` 类
- 掌握重写 `Object `类中方法的能力
- 简单了解内部类、匿名类

## 实验题目

### Question 1：多态  1 *（输出 / 简答题）*

阅读下面这段代码，回答问题。

```java
class PrivateOverride {
    private void f() {
        System.out.println("private f()");
    }

    public static void main(String[] args) {
        PrivateOverride po = new Derived();
        po.f();
    }
}

class Derived extends PrivateOverride {
    public void f() {
        System.out.println("public f()");
    }
}

public class Test {
    public static void main(String[] args) {
        PrivateOverride.main(args);
    }
}
```

- 运行 `Test` 的 `main` 方法，程序的输出是什么？
- 如果将父类中的方法声明为 `public`，而子类为 `private`，编译能通过吗？如果能，最后会输出什么？

> **题外话**
>
> `private`方法默认是`final`的。

### Question 2：多态 2 *（输出 / 简答题）*

阅读下面这段代码，回答问题。

```java
class Super {
    public int field = 0;

    public int getField() {
        return field;
    }
}

class Sub extends Super {
    public int field = 1;

    public int getField() {
        return field;
    }

    public int getSuperField() {
        return super.field;
    }
}

public class Test {
    public static void main(String[] args) {
        Super sup = new Sub(); // upcasting
        System.out.println("sup.field = " + sup.field +
                           ", sup.getField() = " + sup.getField());
        Sub sub = new Sub();
        System.out.println("sub.field = " + sub.field +
                           ", sub.getField() = " + sub.getField() +
                           ", sub.getSuperField() = " + sub.getSuperField());
    }
}
```

- 运行 `Test` 的 `main` 方法，程序的输出是什么？
- 类的**非静态属性**能体现多态性吗？

### Question3：多态 3 *（输出 / 简答题）*

阅读下面这段代码，回答问题。

```java
class StaticSuper {
    public static String staticGet() {
        return "Base staticGet()";
    }

    public String dynamicGet() {
        return "Base dynamicGet()";
    }
}

class StaticSub extends StaticSuper {
    public static String staticGet() {
        return "Derived staticGet()";
    }

    public String dynamicGet() {
        return "Derived dynamicGet()";
    }
}

public class Test {
    public static void main(String[] args) {
        StaticSuper sup = new StaticSub(); // upcasting
        System.out.println(StaticSuper.staticGet());
        System.out.println(sup.dynamicGet());
    }
}
```

- 运行 `Test` 的 `main` 方法，程序的输出是什么？
- 类的**静态属性**和**静态方法**能体现多态性吗？

### Question4：多态 4 *（输出 / 简答题）*

阅读下面的代码，回答问题。

```java
public class Demo {
    public static void main(String[] args) {
        Child child=new Child();
        child.name="张三";
        // upcasting
        Parent parent=child;
        parent.name="李四";
        System.out.println("parent.name="+parent.name);
        System.out.println("child.name="+child.name);
        parent.eat();
        parent.sleep();
        child.eat();
        child.sleep();
        parent.study();
    }
}
class Parent{
    public String name;
    public void eat(){
        System.out.println("父类eating");
    }
    public static void sleep(){
        System.out.println("父类sleeping");
    }
}
class Child extends Parent{
    public int age;
    public String name;
    @Override
    public void eat(){
        System.out.println("子类eating");
    }
    public static void sleep(){
        System.out.println("子类sleeping");
    }
    public void study(){
        System.out.println("子类studying");
    }
}
```

- 程序可以编译通过吗？如果不可以的话需要怎么改动，为什么？
- 程序的正确输出是什么？
- 给出程序这样输出的解释。

> 提示：
>
> Java多态中变量和方法调用的口诀：对于非静态方法，编译看左边，运行看右边；对于静态方法、静态变量、成员变量，编译运行都看左边。
>
> 当子类的对象指向父类变量时（比如`Parent parent=new Child()`）在这个引用变量`parent`指向的对象中，它的成员变量和静态方法与父类是一致的，而它的非静态方法在编译时与父类是一致的，运行时却与子类一致（子类override）。也就是说子类的同名的静态方法、静态变量和成员变量，不会覆盖父类的，调用`parent`的这些属性找的是父类的属性；子类同名的非静态方法覆盖父类，调用`parent`的方法找的是子类的方法。调用`parent`的变量或方法会检查父类`Parent`是否存在此变量或方法，如果不存在（只有子类有）或者父类的变量或方法用private修饰，则编译不通过。

### Question 5：ShapeFactory 1 *（编程题）*

在 **Lab3** 的`Shape`的基础上，实现一个满足如下需求的 `ShapeFactory` 类：

- 提供一个 `ShapeType` 的枚举类，其中有表示矩形、菱形、椭圆的枚举量；
- 具有方法 `public Shape makeShape(ShapeType type, double a, double b)`，返回一个由 `type` 指定类型，`a` 和 `b` 指定大小的形状，参数不合法时，返回 `null` 或抛出异常。
- 具有方法 `public Shape randomNextShape()`，返回一个随机类型，随机大小的形状。
  > 随机得到的形状要合法，不能随机出来 `null`。

**编写测试类**

使用以上的两种生成形状的方式，分别随机生成五个形状并存储到 `Shape` 类型的数组（或其他容器）中，最后使用 `foreach` 循环将它们的面积输出。

**注意：不能修改上一次的 `Shape`。**

> **题外话**
>
> 这题不是设计模式中的工厂方法模式（Factory method pattern）。本题中的工厂，如果你为 `Shape` 添加了一个新的子类（比如直角三角形类），那么你就需要给 `ShapeType` 添加新的枚举量，还要重新写 `makeShape` 和 `randomNextShape`。

### Question 6：Inner Class （代码填空）

阅读下面这段代码，回答问题。

```java
class Outer {
    public int num = 10;

    class Inner {
        public int num = 20;

        public void show() {
            int num = 30;
            System.out.println(/*【1】*/);
            System.out.println(/*【2】*/);
            System.out.println(/*【3】*/);
        }
    }
}

public class Test {
    public static void main(String[] args) {
        Outer.Inner oi = /*【4】*/;
        oi.show();
    }
}
```

在**注释部分**填写代码，使程序**先后输出** 30、20、10。提交包含代码和运行结果的截图。

注意：

- 不允许修改已经有的代码。
- 考察的是内部类的构造以及访问外部类的方法，**不要用加减运算**这种操作。

### Question 7：Anonymous Class （代码填空）

阅读下面这段代码，回答问题。

```java
interface Inter {
    void show();
}

class Outer {
    /* ??? */
}

public class Test {
    public static void main(String[] args) {
        Outer.method().show();
    }
}
```

在**注释部分**填写代码，使程序输出 `DuluDulu`。提交包含代码和运行结果的截图。

注意：

- 不允许修改已经有的代码。
- 考察的是匿名类，但是用内部类也可以实现。

### Question 8：ShapeSequence（编程题）

> Warning：
>
> 这是一个主动要求大家造轮子的题，因此不允许继承或组合任何 Java 自带的容器（除了数组）。
>
> Tips：
>
> 关于内部类实现迭代器，可以参考：[An iterator that is an inner class](https://www.cs.cornell.edu/courses/JavaAndDS/iteratorIterable/04stackIterator.pdf)。

在 `Shape` 的基础上，定义一个满足如下需求的 `ShapeSequence` 类：

- 具有属性 `private Shape[] shapes`
- 构造方法 `ShapeSequence(int size)`
  - `size` 用于指定 `shapes` 的最大长度，如果 `size` 是负数，那么按照 `0` 来处理。
  - 构造方法中应当对 `shapes` 进行初始化赋值，在其他过程中 `shapes` 的大小不应该被改变
- 方法 `public void add(Shape shape)`
  - 向 `shapes` 中添加一个新的元素
  - 当 `shapes` 被填满时，什么都不做
- 方法 `public String toString()`
  - 返回这个容器的字符串表达，格式为 `[Type, Type,...]`
  - 格式中的 `Type` 是形状类型的全小写英文单词，比如 `rectangle、ellipse`
- 方法 `public SequenceIterator iterator() {return new SequenceIterator(); }`
  思考：结合之后内部类的访问权限，这个返回值有问题吗？
- 具有内部类 `private class SequenceIterator`，它用于序列遍历的迭代器
  - 默认构造方法，在被构造时，迭代器指向的位置代表数组下标 `0`
  - 方法 `public boolean isEnd()`，迭代器完成遍历时，返回 `true`
    - 完成遍历不代表迭代器指向了最后一个元素，而是指向了最后一个元素的下一个位置
  - 方法 `public Shape current()`，返回当前迭代器指向位置的 `Shape` 对象
    - `isEnd()` 是 `true` 时，访问 `current` 是非法操作
  - 方法 `public void moveNext()`，使迭代器移动到下一个元素的位置
    - `isEnd()` 是 `true` 时，什么都不做
  - 方法 `public boolean equals(Object o)`，当 `o` 是 `SequenceItetator` 类型的、且 `o` 和 `this` 的外部类对象相同、且 `o` 和 `this` 的位置相同时，返回 `true`

对于 `ShapeSequence` 的 `iterator` 方法，由于内部类是 `private`的，如果直接返回 `SequenceIterator`，是无法编译通过的。因此，你可能需要使用**接口来进行实现的隐藏**，具体可以参考 [An iterator that is an inner class](https://www.cs.cornell.edu/courses/JavaAndDS/iteratorIterable/04stackIterator.pdf)。为此，你**可以更改**上文给出的需求。

**编写测试类并描述你的测试计划。提交项目代码文件夹。**

**注意：**`toString` 和 `equals` 是 override 继承自 `Object` 的方法，尽量避免出现诸如 `ToString`、 `equals` 的参数类型不是 `Object` 等情况。

题目中省略了一些实现上必要但是方式不唯一的属性：比如你可以在 `ShapeSequence` 类中声明一个 `int` 属性来表示当前容器被填充到了什么位置；给 `SequenceIterator` 一个 `int` 属性表示当前迭代器指向的位置，当使用 `isEnd` 时，判断迭代器位置和外部类容器的填充位置进行比较。当然，你可以按自己的想法设计。

> **题外话**
>
> - 本题的目的是进行内部类、`Object` 相关的综合实践。
> - 后续容器和泛型课程中，会引入可变长容器以及匿名类实现的迭代器。
> - 虽然我们上机并不评测程序的性能，但是在实现本题的 `toString` 时，还是推荐考虑使用 `StringBuilder`。
> - 你可以考虑一下不使用内部类时要如何实现迭代器：内部类为这种数据访问是否带来了足够的便利？（不要求作答）
> - 为什么 `SequenceIterator` 被限定为了 `private`？（不要求作答）