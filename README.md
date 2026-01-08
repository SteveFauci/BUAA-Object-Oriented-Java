# BUAA - 面向对象程序设计 (Java) 课程存档

![Java](https://img.shields.io/badge/Language-Java-orange.svg)
![Course](https://img.shields.io/badge/BUAA-OOP-blue.svg)

本仓库包含 **北京航空航天大学 (BUAA)** “面向对象程序设计”课程的全部实验题目（Lab）与迭代项目（Iteration）说明文档

> 注意：本仓库仅包含实验指导书（Requirements），不包含任何源代码（Source Code）

## 仓库结构

```text
.
├── Lab-01-Java-Basics.md       # Java 语法基础、数据类型与基本逻辑
├── Lab-02-Class-Object.md      # 类与对象、封装、初始化顺序
├── Lab-03-Inheritance.md       # 继承机制、'super' 关键字、访问权限
├── Lab-04-Polymorphism.md      # 多态性、抽象类、接口与内部类
├── Lab-05-Generics.md          # 泛型类、泛型方法与通配符应用
├── Lab-06-Exceptions.md        # 异常处理机制、自定义异常
├── Lab-07-Advanced-IO.md       # 字节流/字符流、对象序列化与反序列化
├── Lab-08-Concurrency.md       # 并发编程、线程同步、死锁与异步
├── Iteration-01.md             # 迭代一：教务平台基础框架（用户与课程管理）
├── Iteration-02.md             # 迭代二：用户切换、批量导入导出、课表系统
└── README.md                   # 您当前看到的文件
```

## 内容摘要

### 1. 面向对象核心概念

- **封装 (Encapsulation)**：通过 `private` 属性和 `getter/setter` 实现状态管理
- **继承 (Inheritance)**：代码复用、方法重写（Override）及 `this`/`super` 的深入理解
- **多态 (Polymorphism)**：动态绑定、接口回调、向上转型（Upcasting）

### 2. Java 特性实践

- **泛型**：类型安全容器与可复用工具类的设计
- **异常处理**：使用 `try-with-resources` 进行优雅的资源管理
- **高级 IO**：实现对象状态的持久化存储
- **并发控制**：多线程间的通信与同步机制

### 3. 教务云平台 (ACP) 项目

该系统是一个基于 CLI（命令行）的大型管理系统，模拟真实的教学管理流程：

- **多角色权限**：管理员 (Admin)、教师 (Teacher)、学生 (Student) 的差异化权限控制
- **教务逻辑**：全局课程 ID 分配、选课容量限制、上课时间冲突检测
- **数据处理**：支持课程数据的批量序列化导出与反序列化导入
- **状态切换**：支持多用户同时在线与会话切换

本仓库内容仅供 **个人存档与学术交流** 使用
