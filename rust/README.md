# Rust 学习计划（面向 C 程序员）

> 本计划专为已有 C 语言基础的开发者设计，目标是帮助你从零开始掌握 Rust。
> 预计学习周期：8–12 周（视投入时间而定，建议每天 1–2 小时）。

---

## 一、为什么 C 程序员适合学 Rust

- Rust 同样是系统级语言，关注内存布局、指针语义、性能与零成本抽象。
- 你已经熟悉栈与堆、指针、手动内存管理的痛点 —— Rust 的所有权模型正是为了消除这些痛点而生。
- C 程序员对「未定义行为」有直觉，Rust 的安全保证会让你感到释然。

---

## 二、学习目标

完成本计划后，你应能够：

1. 熟练使用 Rust 的所有权、借用、生命周期模型编写安全代码。
2. 理解 Rust 的类型系统、泛型、Trait 与错误处理机制。
3. 使用 Cargo 构建与管理项目，编写测试。
4. 编写并发程序（线程、消息传递、`Send`/`Sync`）。
5. 在性能关键路径上使用 `unsafe` 与 FFI 调用 C 代码。
6. 独立完成一个中型 Rust 项目。

---

## 三、阶段划分

### 阶段 1：环境与入门（第 1 周）

**目标**：搭建开发环境，理解 Rust 与 C 的核心差异。

- [ ] 安装 `rustup`，配置 `cargo`、`rustc`、`rust-analyzer`。
- [ ] 用 `cargo new hello_rust` 创建第一个项目，理解项目结构。
- [ ] 阅读 [The Rust Book](https://doc.rust-lang.org/book/) 第 1–3 章。
- [ ] 重点对比：`main` 函数、变量不可变默认、`let` 与 `let mut`、`println!` 宏。

**练习**：
- 用 Rust 重写一个你写过的小型 C 程序（如命令行计算器、文件行数统计）。

**C 程序员备忘**：
| C 概念 | Rust 对应 |
|---|---|
| `int x = 5;` | `let x: i32 = 5;` |
| `const` / `#define` | `const` / `static` |
| `printf` | `println!` |
| `NULL` | `Option::None` |
| `malloc`/`free` | 所有权系统自动管理 |

---

### 阶段 2：所有权、借用与生命周期（第 2–3 周）★ 核心

**目标**：彻底搞懂 Rust 最独特的概念。

- [ ] 所有权（Ownership）：值在栈/堆上的移动语义。
- [ ] 借用（Borrowing）：`&` 与 `&mut`，一条值同一时刻只能有一个可变引用或多个不可变引用。
- [ ] 生命周期（Lifetimes）：`'a` 标注，编译器如何验证引用有效性。
- [ ] 切片 `&[T]`、字符串切片 `&str` 与 `String` 的区别。

**C 程序员视角**：
- 把「所有权」理解为「谁负责 free 这块内存」。
- 借用规则让你免于 use-after-free、double-free、data race。
- 生命周期标注类似 C 中「这块指针的有效作用域」，但是编译期静态检查。

**练习**：
- 实现一个字符串拼接函数，分别用 `String` 和 `&str` 做参数。
- 编写会产生编译错误的借用代码，理解错误信息。

---

### 阶段 3：类型系统、枚举与模式匹配（第 4 周）

**目标**：掌握 Rust 比 C 强大的类型表达力。

- [ ] 结构体 `struct`、元组 `tuple`、数组与 `Vec<T>`。
- [ ] 枚举 `enum` 与 `Option<T>`、`Result<T, E>`（替代 NULL 与错误码）。
- [ ] 模式匹配 `match`、`if let`、`while let`。
- [ ] 方法 `impl` 块。

**对比 C**：
- C 的 `enum` 只是一组整数常量；Rust 的 `enum` 是代数数据类型，可携带数据。
- `Option<T>` 取代了「指针可能为 NULL」的隐患。
- `Result<T, E>` 取代了「返回错误码 + errno」的写法。

**练习**：
- 用 `enum` 表达一个简易 JSON 值（Null/Bool/Num/Str/Array/Object）。
- 实现一个链表节点，注意生命周期与所有权。

---

### 阶段 4：集合、错误处理与模块系统（第 5 周）

- [ ] `Vec<T>`、`HashMap<K,V>`、`BTreeMap` 的使用与选择。
- [ ] 错误处理：`Result`、`?` 运算符、`Box<dyn Error>`、自定义错误类型。
- [ ] 模块系统：`mod`、`pub`、`use`、`crate`、`crate root`、可见性。
- [ ] Cargo：依赖管理、feature flag、workspace。

**练习**：
- 写一个读取文件、解析数字、求和的小工具，全程用 `?` 传播错误。

---

### 阶段 5：泛型、Trait 与迭代器（第 6–7 周）

- [ ] 泛型函数与泛型结构体（对应 C 的 `void*` 但类型安全）。
- [ ] Trait：定义行为，类似接口；`impl Trait`、`dyn Trait`、Trait Object。
- [ ] Trait Bound、默认实现、关联类型。
- [ ] 迭代器 `Iterator` trait，`map`/`filter`/`collect`/`fold`，零成本抽象。
- [ ] 闭包 `|x| x + 1`，捕获语义（`Fn`/`FnMut`/`FnOnce`）。

**练习**：
- 实现自己的 `Iterator` trait。
- 写一个泛型函数 `max<T: Ord>`，与 C 的 `void* + cmp` 函数指针对比。

---

### 阶段 6：并发与并行（第 8 周）

- [ ] `std::thread` 创建线程。
- [ ] `mpsc` 通道与 `crossbeam` 通道。
- [ ] `Mutex<T>`、`RwLock<T>`、`Arc<T>`。
- [ ] `Send` 与 `Sync` 标记 Trait：编译期数据竞争检测。
- [ ] `async`/`await` 基础（可选进阶）。

**C 程序员视角**：
- Rust 的并发安全在编译期保证，没有 data race。
- `Send`/`Sync` 类似 C 中「这个类型能否跨线程安全使用」的语义，但由编译器静态判定。

**练习**：
- 用通道实现生产者—消费者模式。
- 用 `Arc<Mutex<T>>` 实现 4 线程求和。

---

### 阶段 7：unsafe 与 FFI（第 9 周）★ C 程序员的杀手锏

- [ ] `unsafe` 块：解引用裸指针 `*const T` / `*mut T`、调用 unsafe 函数、访问可变 static、实现 unsafe trait。
- [ ] FFI：`extern "C"` 声明与导出，在 Rust 中调用 C 库、在 C 中调用 Rust。
- [ ] `bindgen` / `cbindgen` 自动生成绑定。
- [ ] 何时该用 `unsafe`，以及如何把它压缩到最小范围。

**练习**：
- 用 Rust 封装 `libc` 的 `strlen` / `qsort`。
- 写一个 Rust 库，导出 `extern "C"` 函数供 C 调用。

---

### 阶段 8：测试、文档与工程实践（第 10 周）

- [ ] 单元测试 `#[test]`、集成测试、`cargo test`。
- [ ] 文档注释 `///` 与 `cargo doc`。
- [ ] `clippy` 静态检查、`rustfmt` 格式化。
- [ ] 项目结构、CI 配置、发布到 crates.io（可选）。

---

### 阶段 9：综合项目（第 11–12 周）

选择一个项目实战，建议规模 500–2000 行：

- 一个简易 Shell（`fork`/`exec` 在 Rust 中的对应）。
- 一个 HTTP 静态文件服务器（用 `std::net` 或 `tokio`）。
- 一个 `grep` 的 Rust 实现（参考《Rust 权威指南》minigrep）。
- 用 Rust 重写你工作中的某个 C 工具，对比性能与可维护性。

---

## 四、推荐资源

### 官方
- [The Rust Programming Language](https://doc.rust-lang.org/book/)（必读）
- [Rust by Example](https://doc.rust-lang.org/rust-by-example/)
- [Rustlings](https://github.com/rust-lang/rustlings)（小练习集，强烈推荐）
- [Rust Reference](https://doc.rust-lang.org/reference/)

### 进阶
- [Rustonomicon](https://doc.rust-lang.org/nomicon/) — unsafe 与底层细节
- [Asynchronous Programming in Rust](https://rust-lang.github.io/async-book/)
- Jon Gjengset 的 [Crust of Rust](https://www.youtube.com/playlist?list=PLqbS7AVCErPyWko20tI6yYV7tS6o5gA4H) 视频系列

### 中文
- [Rust 语言圣经](https://course.rs/)
- [Rust 程序设计语言（中文版）](https://rustwiki.org/zh-CN/book/)

### 工具
- `cargo`、`rust-analyzer`（LSP）、`clippy`、`rustfmt`、`bindgen`、`cbindgen`

---

## 五、C → Rust 常见陷阱

| 陷阱 | 说明 |
|---|---|
| 滥用 `unsafe` | 大多数场景不需要，先尝试安全写法 |
| 用 `String` 代替一切 | 只读场景应优先 `&str` |
| 把所有东西放进 `Box`/`Rc` | Rust 默认值传递，优先栈上对象 |
| 与借用检查器对抗 | 改数据结构或加生命周期，而非堆 `clone()` |
| 期望 `enum` 像 C 那样是整数 | Rust `enum` 是独立类型，需 `as u32` 转换 |
| 忽略 `Result` | 用 `?` 处理，避免 `unwrap()` 满天飞 |
| 在循环里频繁 `clone` | 考虑借用、索引或 `Cow` |

---

## 六、进度自检表

- [ ] 阶段 1：能独立创建 cargo 项目并运行
- [ ] 阶段 2：能在不看资料的情况下正确处理借用与生命周期
- [ ] 阶段 3：能用 `enum` + `match` 表达带数据的分支
- [ ] 阶段 4：能用 `?` 串联多步错误处理
- [ ] 阶段 5：能写出泛型函数并加上 Trait Bound
- [ ] 阶段 6：能写出无数据竞争的多线程程序
- [ ] 阶段 7：能用 Rust 调用一个 C 库
- [ ] 阶段 8：项目有测试与文档
- [ ] 阶段 9：完成一个综合项目并发布

---

祝学习愉快！Rust 的学习曲线在「借用检查器」处最陡，坚持过去之后，你会获得一个前所未有的安全且高性能的编程体验。
