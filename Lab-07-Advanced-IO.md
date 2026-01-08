# Lab-7 高级IO

## 1. 实验目的

* 理解并掌握控制台读入数据、标准输入输出、`Scanner` 类（基础的输入输出）
* 熟悉Java高级IO（如序列化、对象输入输出流、文件处理）的基本概念和用法。
* 理解Java高级IO的实际应用场景，掌握如何进行对象的序列化 and 反序列化。
* 学习如何在Java中处理复杂的文件操作 and 数据存储。

## 2. 实验题目

### 2.1 字符流与字节流

在 `java.io` 包中，输入输出相关的类大致可分为两种：字符流类和字节流类。

字节流类的继承关系如下：

```
Object
  |
  └── InputStream (抽象类)
        ├── FileInputStream
        ├── ByteArrayInputStream
        ├── BufferedInputStream
        └── DataInputStream
  |
  └── OutputStream (抽象类)
        ├── FileOutputStream
        ├── ByteArrayOutputStream
        ├── BufferedOutputStream
        └── DataOutputStream
```

字符流类的继承关系如下：

```
Object
  |
  └── Reader (抽象类)
        ├── FileReader
        ├── StringReader
        ├── BufferedReader
        ├── CharArrayReader
        └── InputStreamReader
  |
  └── Writer (抽象类)
        ├── FileWriter
        ├── StringWriter
        ├── BufferedWriter
        ├── CharArrayWriter
        └── OutputStreamWriter
```

简述字符流类和字节流类的区别，并回答如下问题：

如果准备按字节读取一个文件的内容，应当使用 `FileInputStream` 流还是 `FileReader` 流，为什么？

### 2.2 阅读程序并回答问题

阅读下面的程序并回答问题：

```java
import java.io.File;
import java.io.FileInputStream;
import java.io.FileOutputStream;
import java.io.IOException;

public class FileInputStreamTest {
    public static void main(String[] args) {
        File f = new File("hello.txt");
        byte[] a = "abcd".getBytes();
        try {
            FileOutputStream out = new FileOutputStream(f);
            out.write(a);
            out.close();
            FileInputStream in = new FileInputStream(f);
            byte[] tom = new byte[3];
            // Part 1
            int m = in.read(tom, 0, 3);
            System.out.println(m);
            String s = new String(tom, 0, 3);
            System.out.println(s);
            // Part 2
            m = in.read(tom, 0, 3);
            System.out.println(m);
            s = new String(tom, 0, 3);
            System.out.println(s);     
        } catch (IOException e) {
            System.out.println(e.getMessage());
        }
    }
}
```

1. 写出程序的输出
2. 解释 `Part 1` 和 `Part 2` 的输出为什么不同。

### 2.3 文件处理与数据存储

编写两个方法：

* 第一个方法，使用 `BufferedWriter` 将多个 `Student` 对象的信息写入一个文本文件，每个学生的信息占一行，字段之间用逗号分隔。
* 第二个方法，使用 `BufferedReader` 读取上述文件中的学生信息，将其转换回 `Student` 对象并返回。

```java
public class Main {
    public static void main(String[] args) {
        var students = new Student[];
        // step1. add data into this array
        // step2. write this array into file
        // step3. read students from file and print
    }
}

class Student {
    private String studentId;
    private String name;
    private double score;
    // constructor(s) and other methods ...
    public void writeIntoFile(Student[] students) {
        // your implementation
    }
    public Student[] readFromFile(String filePath) {
        // your implementation
    }
}
```

文件中的内容格式示例：

```
2021001, John Doe, 85.5
2021002, Jane Smith, 90.0
```

### 2.4 对象的序列化与反序列化

将上面的 `Student` 数组以对象序列化的形式保存到文件中，然后再从该文件中以对象反序列化的方式读取出来。

```java
public class Main {
    public static void main(String[] args) {
        var students = new Student[];
        // step1. add data into this array
        // step2. write this array into file
        // step3. read students from file and print
    }
}

class Student {
    private String studentId;
    private String name;
    private double score;
    // constructor(s) and other methods ...
    public void serializeIntoFile(Student[] students) {
        // your implementation
    }
    public Student[] deserializeFromFile(String filePath) {
        // your implementation
    }
}
```

### 2.5 编程题：移除注释

设计一个方法，用于移除文件中的注释。

```java
public class Main {
    public static void main() {
        // your can call and test your method here
    }
    
    public static void removeComments(String inputPath, String outputPath) throws IOException {
        // your implementation
    }
}
```

### 2.6 编程题：添加行号

设计一个方法，将一个文本文件的内容按行读出，每读出一行就顺序添加行号，并写入到另一个文件中。

```java
public class Main {
    public static void main() {
        // your can call and test your method here
    }
    
    public static void addLineNo(String inputPath, String outputPath) throws IOException {
        // your implementation
    }
}
```

### 2.7 编程题：复制文件

设计一个方法，实现复制源文件 `sourceFile` 到目标文件 `targetFile` 的功能。

```java
public class Main {
    public static void main() {
        // your can call and test your method here
    }
    
    public static void copyFile (String sourceFile, String targetFile) throws IOException {
        // your implementation
    }
}
```

### 2.8 编程题：递归复制

设计一个方法，复制一个文件夹下面所有文件和后代文件夹内容到另一文件夹，即递归复制。

```java
public class Main {
    public static void main() {
        // your can call and test your method here
    }
    
    public static void copyDirectory(String sourceDir, String targetDir) throws IOException {
        // your implementation
    }
}
```
