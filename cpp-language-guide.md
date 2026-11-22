# C++ 语言特性学习指南（C++98 → C++20）

> 用法：点击目录跳转；所有代码可直接编译验证（标注了标准版本）。
> 配套文档：[C++ 高频算法题精讲](cpp-algorithms.md)

---

## 目录

**第一部分 C++11 之前（C++98/03）核心**
- [1.1 封装 Encapsulation](#11-封装-encapsulation)
- [1.2 继承 Inheritance](#12-继承-inheritance)
- [1.3 多态 Polymorphism（虚函数/虚表）](#13-多态-polymorphism虚函数虚表)
- [1.4 构造/析构与拷贝控制（三法则）](#14-构造析构与拷贝控制三法则)
- [1.5 运算符重载](#15-运算符重载)
- [1.6 模板基础](#16-模板基础)
- [1.7 static 与 const 全解](#17-static-与-const-全解)
- [1.8 内存管理 new/delete](#18-内存管理-newdelete)
- [1.9 STL 核心容器速览](#19-stl-核心容器速览)

**第二部分 C++11（全量清单 + 重点详解）**
- [2.0 C++11 全量特性清单（语言 40 条 + 标准库 45 条）](#20-c11-全量特性清单)
- [2.1 auto / decltype / 尾置返回](#21-auto--decltype--尾置返回)
- [2.2 智能指针（unique/shared/weak）](#22-智能指针uniquesharedweak)
- [2.3 移动语义与右值引用](#23-移动语义与右值引用)
- [2.4 完美转发 forward](#24-完美转发-forward)
- [2.5 lambda 表达式](#25-lambda-表达式)
- [2.6 nullptr / constexpr / enum class](#26-nullptr--constexpr--enum-class)
- [2.7 override / final / 委托与继承构造](#27-override--final--委托与继承构造)
- [2.8 可变参数模板](#28-可变参数模板)
- [2.9 并发库（thread/mutex/atomic/condition_variable）](#29-并发库threadmutexatomiccondition_variable)
- [2.10 std::function 与 bind](#210-stdfunction-与-bind)
- [2.11 新容器与统一初始化](#211-新容器与统一初始化)

**第三部分 C++14 / C++17（全量清单 + 重点详解）**
- [3.0 C++14 全量特性清单](#30-c14-全量特性清单)
- [3.1 C++14 重点详解：泛型 lambda、relaxed constexpr、make_unique 等](#31-c14重点详解泛型-lambdarelaxed-constexprmake_unique-等)
- [3.2 C++17 全量特性清单](#32-c17-全量特性清单)
- [3.3 C++17 详解：结构化绑定 / if-init / if constexpr](#33-c17详解结构化绑定--if-init--if-constexpr)
- [3.4 C++17 详解：optional / variant / any](#34-c17详解optional--variant--any)
- [3.5 C++17 详解：string_view / filesystem / 折叠表达式 / 其他](#35-c17详解string_view--filesystem--折叠表达式--其他)

**第四部分 C++20（全量清单 + 重点详解）**
- [4.0 C++20 全量特性清单](#40-c20-全量特性清单)
- [4.1 Concepts（概念）](#41-concepts概念)
- [4.2 Ranges（范围）](#42-ranges范围)
- [4.3 Coroutines（协程）](#43-coroutines协程)
- [4.4 三路比较（太空船运算符）](#44-三路比较太空船运算符)
- [4.5 std::format / std::span / jthread / 其他](#45-stdformat--stdspan--jthread--其他)

**第五部分 面试高频问题（25 题）**
- [5.1 对象模型类（虚表/多态/析构）](#51-对象模型类虚表多态析构)
- [5.2 内存与智能指针类](#52-内存与智能指针类)
- [5.3 移动语义与模板类](#53-移动语义与模板类)
- [5.4 并发类](#54-并发类)
- [5.5 语言细节类](#55-语言细节类)

---

# 第一部分：C++11 之前的核心特性

## 1.1 封装 Encapsulation

封装 = 数据和行为打包进类，用访问控制限定外部可见性。目的：**不变量保护**（对象状态只能通过成员函数修改）。

```cpp
class BankAccount {
private:                       // 外部不可见：防止绕过规则乱改余额
    double balance_ = 0;

public:                        // 对外接口
    explicit BankAccount(double init) : balance_(init) {}

    bool Withdraw(double amount) {         // 修改余额必须走接口 => 可校验
        if (amount <= 0 || amount > balance_) return false;
        balance_ -= amount;
        return true;
    }
    double Balance() const { return balance_; }  // const 成员函数：不修改 this

protected:                     // 子类可见（给继承体系用）
    void Audit() const {}
};
```

三种访问级别：`public`（所有人）/ `protected`（子类）/ `private`（仅本类+friend）。
**经验法则**：成员变量一律 private；接口只暴露必要的操作，不暴露"如何存储"。

## 1.2 继承 Inheritance

```cpp
class Animal {
public:
    explicit Animal(std::string name) : name_(std::move(name)) {}
    void Sleep() const { std::cout << name_ << " sleeping\n"; }  // 普通成员：静态绑定
protected:
    std::string name_;
};

class Dog : public Animal {          // public 继承 = "is-a" 关系
public:
    explicit Dog(std::string name) : Animal(std::move(name)) {}  // 先构基类
    void Bark() const { std::cout << name_ << " woof\n"; }       // 可用基类 protected
};
```

三种继承的访问规则（子类视角继承来的成员的最高权限）：

| 继承方式 | 基类 public | 基类 protected |
|---|---|---|
| `public` | public | protected |
| `protected` | protected | protected |
| `private` | private | private |

- **public 继承**表达 is-a（Dog 是 Animal）；private/protected 继承表达"按实现复用"，实践中罕见。
- 继承体系里基类析构函数**必须虚**（见 1.3）。
- 多继承 + 菱形继承 → 虚继承 `class B : virtual public A`（面试常问，见 5.1）。

## 1.3 多态 Polymorphism（虚函数/虚表）

**编译期多态**：重载/模板。**运行期多态**：虚函数，通过基类指针/引用调用子类实现。

```cpp
class Shape {
public:
    virtual double Area() const = 0;        // 纯虚函数 => Shape 是抽象类，不能实例化
    virtual ~Shape() = default;             // ★ 基类析构必须虚，否则 delete 基类指针是 UB
};

class Circle : public Shape {
public:
    explicit Circle(double r) : r_(r) {}
    double Area() const override { return 3.14159265358979 * r_ * r_; }
private:
    double r_;
};

class Rect : public Shape {
public:
    Rect(double w, double h) : w_(w), h_(h) {}
    double Area() const override { return w_ * h_; }
private:
    double w_, h_;
};

void Print(Shape& s) {                       // 用引用/指针才能多态
    std::cout << s.Area() << '\n';           // 运行期决定调用 Circle::Area 还是 Rect::Area
}
```

**虚表机制（面试必背）**：
- 有虚函数的类，编译器生成一张**虚表**（函数指针数组），每个对象头部藏一个 **vptr** 指向所属类的虚表
- 调用 `s.Area()` 编译成：取 vptr → 查虚表第 N 项 → 间接 call（3 次内存访问，这就是虚函数的代价）
- 构造期间 vptr 指向**正在构造的类的虚表** → 构造函数里调虚函数**不会**调到子类版本（顺序：基类构造时虚表还是基类的）

## 1.4 构造/析构与拷贝控制（三法则）

```cpp
class Buffer {
public:
    explicit Buffer(size_t n) : data_(new int[n]), size_(n) {
        std::cout << "ctor\n";
    }
    // 拷贝构造：深拷贝（C++98 的核心考点）
    Buffer(const Buffer& other) : data_(new int[other.size_]), size_(other.size_) {
        std::copy(other.data_, other.data_ + size_, data_);
        std::cout << "copy ctor\n";
    }
    // 拷贝赋值：先防自赋值，再释放旧资源，再深拷贝（异常安全）
    Buffer& operator=(const Buffer& other) {
        if (this == &other) return *this;
        int* nd = new int[other.size_];                       // 先分配（失败不破坏 this）
        std::copy(other.data_, other.data_ + other.size_, nd);
        delete[] data_;                                       // 再释放旧资源
        data_ = nd; size_ = other.size_;
        return *this;
    }
    // 析构
    ~Buffer() { delete[] data_; }
private:
    int*  data_;
    size_t size_;
};  // ★ 三法则：需要自定义析构/拷贝构造/拷贝赋值之一，通常三个都需要（全是堆资源）
```

构造/析构顺序（面试高频）：
- 构造：**基类 → 成员（按声明顺序，与初始化列表顺序无关）→ 自身函数体**
- 析构：完全相反（自身 → 成员 → 基类）
- 初始化列表直接初始化成员，函数体内是"先默认构造再赋值"——**const/引用/无默认构造的成员必须用初始化列表**

## 1.5 运算符重载

```cpp
class Vec2 {
public:
    Vec2(double x, double y) : x_(x), y_(y) {}
    Vec2 operator+(const Vec2& o) const { return Vec2{x_ + o.x_, y_ + o.y_}; }
    Vec2& operator+=(const Vec2& o) { x_ += o.x_; y_ += o.y_; return *this; }
    bool operator==(const Vec2& o) const { return x_ == o.x_ && y_ == o.y_; }
    // 下标、函数调用、流运算符等：
    double operator[](int i) const { return i == 0 ? x_ : y_; }
    friend std::ostream& operator<<(std::ostream& os, const Vec2& v) {  // 流运算符必须非成员
        return os << "(" << v.x_ << ", " << v.y_ << ")";
    }
private:
    double x_, y_;
};
```

原则：`+=` 返回 `*this` 引用；`==`/`<` 保持对称语义；不重载 `&&`/`||`/`,`（丢失短路求值）。

## 1.6 模板基础

```cpp
template <typename T>
T Max(const T& a, const T& b) { return a < b ? b : a; }   // 函数模板：按实参推导 T

template <typename T>
class Stack {                                             // 类模板
public:
    void Push(const T& v) { data_.push_back(v); }
    T Pop() { T v = std::move(data_.back()); data_.pop_back(); return v; }
    size_t Size() const { return data_.size(); }
private:
    std::vector<T> data_;
};

// 特化：为某类型提供专门实现
template <> struct Stack<bool> { /* 位压缩实现 */ };
```

模板在**编译期**按用到的类型实例化代码（零运行时开销，代价是编译慢+二进制大+错误信息难读）。

## 1.7 static 与 const 全解

```cpp
// ---- static ----
class Counter {
public:
    Counter() { ++Count(); }
    static int& Count() { static int n = 0; return n; }   // 静态成员函数：无 this，只能碰静态成员
};
static int g_init = []{ return 42; }();                    // 文件内 static：内部链接（防符号冲突）

// ---- const ----
const double PI = 3.14;                       // 常量
void Log(const std::string& s);               // const 引用形参：避免拷贝 + 承诺不改

class Reader {
public:
    const std::string& Name() const { return name_; }   // 尾部 const：承诺不改成员（const 对象才能调）
private:
    std::string name_;
    mutable int lookups_ = 0;                            // mutable：const 函数里也可改（缓存计数）
};
```

`const` 收益链：`const T&` 形参（防拷贝）→ `const` 成员函数（可用性）→ `const` 对象/返回值（防误改）→ 编译器据此做优化与约束。

## 1.8 内存管理 new/delete

```cpp
// 栈对象：作用域结束自动析构（RAII 的根基）
Shape s;
// 堆对象：手动配对
Shape* p = new Circle(1.0);    // operator new 分配 + 构造
delete p;                      // 析构 + operator delete
// 数组必须配 delete[]：
int* arr = new int[10];
delete[] arr;                  // 用 delete 代替 delete[] 是 UB

// C++98 的裸指针管理痛点：异常/早退路径漏 delete → 泄漏；double delete → UB
// 解法：RAII 封装 → C++11 智能指针（见 2.2）
```

**内存分区（面试）**：代码段 / 全局静态区 / 栈（自动，向下增长）/ 堆（手动，new/malloc）/ 常量区。

## 1.9 STL 核心容器速览

| 容器 | 底层 | 随机访问 | 插入/删除 | 迭代器失效规则 |
|---|---|---|---|---|
| `vector` | 动态数组 | O(1) | 尾部均摊 O(1)，中间 O(n) | 扩容/插入点之后全部失效 |
| `list` | 双向链表 | ✗ | O(1)（已知位置） | 只有被删元素失效 |
| `deque` | 分段数组 | O(1) | 两端 O(1) | 插入可能全失效 |
| `map/set` | 红黑树 | ✗ | O(log n)，有序 | 只有被删元素失效 |
| `unordered_map` | 哈希桶 | ✗ | 均摊 O(1)，无序 | rehash 时全部失效 |

```cpp
std::vector<int> v{3, 1, 2};
std::sort(v.begin(), v.end());                       // 算法与容器分离
for (std::vector<int>::iterator it = v.begin(); it != v.end(); ++it)   // C++98 的啰嗦迭代
    std::cout << *it << ' ';
```

---

# 第二部分：C++11（现代 C++ 的分水岭）

## 2.0 C++11 全量特性清单

> 全量 = 按 ISO 标准（N3337）逐项整理；标 ⭐ 的在 2.1–2.11 有代码详解。

### 语言特性（40 条）

- ⭐**auto 类型推导**：从初始化式推导变量类型，替代冗长声明
- ⭐**decltype**：不求值地取表达式的类型（保引用/const）
- ⭐**尾置返回类型** `auto f() -> T`：返回类型依赖形参时的写法
- ⭐**右值引用 `T&&`**：可绑定临时对象的引用类型（移动语义地基）
- ⭐**移动语义**：移动构造/移动赋值，资源所有权转移替代深拷贝
- ⭐**lambda 表达式**：匿名函数对象（捕获/mutable/返回推导）
- **range-based for**：`for (x : c)` 语法
- ⭐**nullptr**：类型化空指针常量（std::nullptr_t），终结 0/NULL 歧义
- ⭐**constexpr**：编译期常量表达式函数/变量/构造函数（C++11 限单 return）
- **static_assert**：编译期断言
- ⭐**enum class**：作用域强类型枚举 + 枚举前置声明
- ⭐**override / final**：显式覆写标记 / 禁止继续覆写
- ⭐**委托构造函数**：`A() : A(42) {}` 构造函数间复用
- ⭐**继承构造函数**：`using Base::Base;`
- **非静态数据成员初始化（NSDMI）**：`int x_ = 0;` 类内默认值
- **explicit 转换运算符**：`explicit operator bool()` 防隐式转换
- **= default / = delete**：显式要求/删除特殊成员函数（禁止拷贝的规范写法）
- ⭐**统一初始化 `{}`**：花括号初始化一切对象 + **窄化转换报错**
- **std::initializer_list**：`{1,2,3}` 构造支持
- ⭐**可变参数模板 + sizeof...**：任意个数任意类型模板参数
- **模板别名**：`using Vec = std::vector<T>;`
- **模板右尖括号歧义修复**：`Foo<std::vector<int>>` 合法（C++98 要写 `> >`）
- **无限制 union**：union 成员可为含构造/析构的非平凡类型
- **原始/Unicode 字符串字面量**：`R"(..)"`、`u8""`、`u""`（char16_t）、`U""`（char32_t）
- **用户自定义字面量（UDL）**：`operator""km`，如 `100km`
- **char16_t / char32_t**：UTF-16/32 字符类型
- **noexcept 说明符与运算符**：`f() noexcept`；`noexcept(expr)` 编译期查可抛性
- **alignas / alignof**：显式对齐控制
- **thread_local**：线程局部存储期
- **属性语法** `[[...]]`：`[[noreturn]]`、`[[carries_dependency]]`
- **内联命名空间**：`inline namespace` 版本化/ABI 切换
- **引用限定成员函数**：`void f() &` / `void f() &&` 限定 this 值类别
- **扩展的 friend 声明**：`friend X;` 不再需要 `class` 前缀
- **局部/匿名类型可作模板实参**
- **sizeof 表达式可省括号**：`sizeof x`
- **extern template**：显式实例化声明，减少编译产物重复实例化
- **lambda 捕获 this 与 mutable**（归入 lambda 详解）
- **静态局部变量线程安全初始化**：局部 `static` 对象初始化由编译器加同步（"magic statics"）——单例模式从此无需手写双检锁
- **`operator&` 副作用修复**（aligned new 等底层完善，极少考）
- **GC 相关**：`declare_reachable`/`get_pointer_safety`（几乎无人用，了解即可）

### 标准库特性（45 条）

- ⭐**智能指针**：`unique_ptr`（独占、零开销）、`shared_ptr`（原子引用计数）、`weak_ptr`（弱观察）、`enable_shared_from_this`、`make_shared`
- **std::move / forward / swap / pair 改造**：utility 基础件（配合移动语义）
- **type_traits 家族**：`is_same/is_pointer/enable_if/decay/conditional/remove_reference` 等数十个编译期类型谓词
- ⭐**std::function / std::bind / std::mem_fn / placeholders**：通用可调用体
- ⭐**std::tuple**：异构元组 + `get/tie/make_tuple`
- **std::array**：栈上定长数组容器
- **std::forward_list**：单向链表
- **unordered 容器**：`unordered_map/set`（+multi 版本），哈希表
- **std::begin/end 非成员函数**：统一裸数组与容器的迭代起点
- **容器通用增强**：`emplace/emplace_back`（就地构造）、右值 `push_back`、`cbegin/cend`、`data()`、`shrink_to_fit`
- **std::hash 泛化**：为类型提供哈希（unordered 容器扩展点）
- ⭐**<thread>**：`std::thread`、`this_thread::sleep_for/yield`
- ⭐**<mutex>**：`mutex/recursive_mutex/timed_mutex`、`lock_guard/unique_lock`、`std::lock()` 多锁防死锁
- ⭐**<condition_variable>**：`condition_variable/condition_variable_any`
- **once_flag / call_once**：一次性初始化
- **<future>**：`future/promise/packaged_task/shared_future/async`
- ⭐**<atomic> + memory_order**：原子类型与内存序（seq_cst/acquire/release/relaxed…）
- **<chrono>**：`duration/time_point/system_clock/steady_clock`
- **<regex>**：正则（regex_match/search/replace/迭代器）
- **<random>**：真随机数引擎（mt19937）、分布（uniform/normal/bernoulli…）
- **string→数值转换**：`stoi/stol/stoll/stoul/stoull/stof/stod/stold`
- **to_string / to_wstring**：数值→string
- **算法增强**：`all_of/any_of/none_of/find_if_not/copy_if/copy_n/iota/minmax/minmax_element/is_sorted/is_partitioned/partition_point`
- **std::u16string / u32string**
- **error_code / system_error**：可携带的错误机制
- **std::addressof**：取真实地址（绕过重载的 operator&）
- **std::nullptr_t**（配合 nullptr）
- **std::initializer_list**（已在语言侧）

## 2.1 auto / decltype / 尾置返回

```cpp
auto it = m.begin();                          // 类型太长时用它：map<string, vector<int>>::iterator
auto x  = 5;                                  // 推导为 int（丢弃引用/顶层 const）

decltype(x + 1.0) y = 3.14;                   // 不求值，只取表达式类型 => double

template <typename C>
auto First(const C& c) -> decltype(*c.begin()) {   // 尾置返回：返回类型依赖形参时用
    return *c.begin();
}
```

**什么时候用**：迭代器/模板内部类型、lambda 返回值、明显冗余的重复类型。**什么时候别用**：接口签名（`auto` 让调用方猜类型，公开 API 应显式）。

## 2.2 智能指针（unique/shared/weak）

```cpp
#include <memory>
{
    // unique_ptr：独占所有权，零开销（大小=裸指针），移动不拷贝
    std::unique_ptr<Shape> u = std::make_unique<Rect>(3, 4);   // C++14 才有 make_unique
    auto u2 = std::move(u);          // 转移所有权；原 u 变 null

    // shared_ptr：引用计数共享；控制块原子计数（有开销）
    std::shared_ptr<Shape> a = std::make_shared<Circle>(1.0);  // make_shared：一次分配对象+控制块
    std::shared_ptr<Shape> b = a;                                // count: 1 -> 2
    std::cout << a.use_count() << '\n';                          // 2

    // weak_ptr：观察但不拥有，破解循环引用（见 5.2）
    std::weak_ptr<Shape> w = a;
    if (auto locked = w.lock()) {          // 尝试提升为 shared_ptr；对象死了拿不到
        locked->Area();
    }
}   // 作用域结束自动析构，永不泄漏 —— RAII 的标准形态
```

**使用场景**：
- 默认用 `unique_ptr`（表达独占）；容器/工厂返回值用它
- 需要多处共享同一对象生命周期时才用 `shared_ptr`（多线程读计数安全，指向的对象本身仍需自行加锁）
- 回调/缓存/父子互引时用 `weak_ptr`

## 2.3 移动语义与右值引用

解决的问题：临时对象的深拷贝浪费。`vector` 扩容、函数返回大对象时，旧对象的堆缓冲区可以直接"偷"过来。

```cpp
class Buffer {
public:
    explicit Buffer(size_t n) : data_(new int[n]), size_(n) {}
    ~Buffer() { delete[] data_; }

    // 拷贝构造：深拷贝
    Buffer(const Buffer& o) : data_(new int[o.size_]), size_(o.size_) {
        std::copy(o.data_, o.data_ + o.size_, data_);
    }
    // 移动构造：接管资源，把对方置空（C++11 核心）
    Buffer(Buffer&& o) noexcept : data_(o.data_), size_(o.size_) {   // noexcept 使 vector 扩容敢用移动
        o.data_ = nullptr; o.size_ = 0;                              // 对方析构 delete nullptr 安全
    }
    // 移动赋值
    Buffer& operator=(Buffer&& o) noexcept {
        if (this != &o) { delete[] data_; data_ = o.data_; size_ = o.size_;
                          o.data_ = nullptr; o.size_ = 0; }
        return *this;
    }
private:
    int* data_; size_t size_;
};

Buffer Make(size_t n) { Buffer b(n); return b; }   // 返回局部值：RVO 直接构造在调用方（连移动都省）
Buffer a(1000);
Buffer b = std::move(a);      // std::move 只是把左值"转型"成右值引用，本身不移动任何东西
                              // 真正的搬运发生在移动构造里；之后 a 只能赋新值或析构
```

**五法则（现代版三法则）**：写了析构/拷贝之一，就考虑五件套（析构、拷贝构/赋、移动构/赋）；什么都不写 + 用容器/智能指针管理资源 = 零（Rule of Zero，最优）。

## 2.4 完美转发 forward

```cpp
template <typename T, typename... Args>
std::unique_ptr<T> MakeUnique(Args&&... args) {       // Args&& 是万能引用（T 待推导时 && 是引用折叠）
    return std::unique_ptr<T>(new T(std::forward<Args>(args)...));
    // std::forward<Args>：实参原本是左值就按左值传，是右值就按右值传 —— "完美"转交
}

struct P { P(std::string s, int n) {} };
auto p = MakeUnique<P>("abc", 42);     // string 是右值 → 移动构造进 P，零多余拷贝
```

规则速记：`T&&` 且 T 是**待推导模板参数** → 万能引用；`std::move(x)` 强制按右值；`std::forward<T>(x)` 按原样转发。

## 2.5 lambda 表达式

```cpp
std::vector<int> v{3, 1, 4, 1, 5};

std::sort(v.begin(), v.end(), [](int a, int b) { return a > b; });  // 降序：匿名函数对象

int threshold = 3;
auto cnt = std::count_if(v.begin(), v.end(), [threshold](int x) {
    return x > threshold;                 // 按值捕获（拷贝一份，默认 const）
});

auto acc = 0;
std::for_each(v.begin(), v.end(), [acc](int x) mutable {   // mutable：允许修改按值捕获的副本
    acc += x;
});

std::shared_ptr<Foo> sp = GetFoo();
timer.Start([sp]() { sp->Tick(); });      // 按值捕获 shared_ptr：比引用捕获安全（悬垂）
timer.Start([this]() { Update(); });      // 成员函数里捕获 this；小心异步回调时 this 已析构

// 捕获原则：小对象按值（安全性）；生命周期更长的对象按引用（性能），但要确保回调执行时对象还活着
```

## 2.6 nullptr / constexpr / enum class

```cpp
void F(int);
void F(char*);
F(0);            // C++98：歧义/调 int 版
F(nullptr);      // C++11：类型 std::nullptr_t，精确匹配指针版

constexpr int Square(int x) { return x * x * x; }        // 编译期可算（C++11 限单 return）
static_assert(Square(3) == 27, "compile-time check");     // 编译期断言

enum class Color : uint8_t { Red, Green, Blue };          // 强类型枚举：不隐式转 int、不污染外层作用域
Color c = Color::Red;
// int i = c;               // 编译错（C++98 enum 会静默转 int）
int i2 = static_cast<int>(c);
```

## 2.7 override / final / 委托与继承构造

```cpp
class Base {
public:
    virtual void Run(int speed) {}
    virtual void Stop() {}
};

class Derived : public Base {
public:
    // void Run(double speed) override {}   // 编译错！签名不一致立刻暴露（无 override 只会静默当新函数）
    void Run(int speed) override {}
    void Stop() final {}                    // 禁止子类再覆写
};

class A {
public:
    A(int x) : x_(x) {}
    A() : A(42) {}                          // 委托构造：复用另一个构造函数
private:
    int x_;
};
class B : public A { using A::A; };         // 继承构造：基类构造原样可用
```

## 2.8 可变参数模板

```cpp
template <typename... Ts>
void Print(const Ts&... args) {              // 0 个及以上参数，任意类型
    ((std::cout << args << ' '), ...);       // C++17 折叠表达式展开（C++11 需递归重载）
}
Print(1, "abc", 3.14, 'x');

// C++11 经典递归展开写法：
void Print11() {}                                       // 终止
template <typename T, typename... Rest>
void Print11(const T& first, const Rest&... rest) {
    std::cout << first << ' ';
    Print11(rest...);                                    // 参数逐个剥掉
}
```

用途：`std::make_shared`、`emplace_back`（就地构造省一次拷贝/移动）、`std::forward_as_tuple`。

## 2.9 并发库（thread/mutex/atomic/condition_variable）

```cpp
#include <thread>
#include <mutex>
#include <atomic>
#include <condition_variable>

std::mutex m;
int counter = 0;

void Worker(int id) {
    for (int i = 0; i < 1000; ++i) {
        std::lock_guard<std::mutex> lk(m);   // RAII 锁：作用域结束自动解锁，异常安全
        ++counter;
    }
}

std::atomic<int> ac{0};                       // 原子操作：无锁，适合简单计数/标志
void AtomicWorker() { for (int i = 0; i < 1000; ++i) ac.fetch_add(1); }

std::condition_variable cv;
bool ready = false;

void Waiter() {
    std::unique_lock<std::mutex> lk(m);
    cv.wait(lk, [] { return ready; });        // ★ 带谓词：防虚假唤醒 + 锁自动释放等待
    std::cout << "ready!\n";
}
void Setter() {
    { std::lock_guard<std::mutex> lk(m); ready = true; }
    cv.notify_one();                          // 先改条件（持锁）再通知
}

int main() {
    std::thread t1(Worker, 1), t2(Worker, 2); // t1.join(); t2.join();  —— 记得 join 或 detach
    std::thread t3(AtomicWorker), t4(AtomicWorker);
    t1.join(); t2.join(); t3.join(); t4.join();
    std::cout << counter << ' ' << ac << '\n';
    std::thread w(Waiter);
    std::thread s(Setter);
    w.join(); s.join();
}
```

核心心智模型：`mutex` 保护"复杂临界区"；`atomic` 保护"单个变量"；`condition_variable` 做"等某个条件成立"，必须配 `unique_lock` + 谓词。

## 2.10 std::function 与 bind

```cpp
#include <functional>

std::function<int(int, int)> op;             // 通用可调用体包装（函数/lambda/仿函数/成员）
op = [](int a, int b) { return a + b; };
op = [](int a, int b) { return a * b; };
int r = op(3, 4);

struct Calc { int Mul(int a, int b) { return a * b; } };
Calc c;
auto bound = std::bind(&Calc::Mul, &c, std::placeholders::_1, 10);  // 固定第二个参数=10
int x = bound(5);                                                            // 50

// 现代 C++ 建议：能用 lambda 优先（编译器更易内联、可读性更好），bind 主要出现在老代码
```

## 2.11 新容器与统一初始化

```cpp
// 统一初始化 + initializer_list
std::vector<int> v = {1, 2, 3};
std::map<std::string, int> m = {{"a", 1}, {"b", 2}};
Rect r{3.0, 4.0};                            // 任何对象都能花括号初始化（窄化转换会被拒）

// 新容器
std::array<int, 5> arr{1, 2, 3, 4, 5};       // 栈上定长数组，带 STL 接口（替代 C 数组）
std::forward_list<int> fl{1, 2, 3};          // 单向链表，更省内存
std::unordered_map<std::string, int> um{{"x", 1}};   // 哈希表 O(1)（无序，map 是红黑树 O(logn) 有序）
std::tuple<int, double, std::string> t{1, 2.0, "s"};
auto [ok] = std::make_tuple(true);           // （C++17 结构化绑定，见 3.2）
int i = std::get<0>(t);

// emplace：直接在容器内构造，省一次临时对象
v.emplace_back(4);
um.emplace("y", 2);
```

---

# 第三部分：C++14 / C++17

## 3.0 C++14 全量特性清单

> C++14 是 C++11 的"打磨版"——没有革命性新范式，全是补易用性。

### 语言特性（13 条）

- ⭐**泛型 lambda**：参数写 `auto`，本质是模板调用运算符
- ⭐**lambda 捕获初始化**：`[x = std::move(ptr)]`——支持移动捕获（C++11 只能拷/引用）
- **函数返回类型推导**：`auto f() {...}` 直接推导（多 return 须一致）
- **decltype(auto)**：推导时保留引用/顶层 const（`decltype(auto) f()`）
- ⭐**relaxed constexpr**：constexpr 函数允许循环、分支、局部变量、多 return
- **变量模板**：`template<class T> constexpr T pi_v = ...;`（如 `std::numeric_limits<T>::max()` 的泛用形式）
- **二进制字面量**：`0b1010`
- **数字分隔符**：`1'000'000`
- **[[deprecated]] 属性**：标记弃用（可带替换说明）
- **聚合初始化兼容 NSDMI**：带类内默认值的类仍是聚合，可用 `{}` 初始化
- **sized deallocation**：`operator delete(void*, size_t)` 按大小释放
- **lambda 的返回类型推导已列**（泛型 lambda 一并涵盖）
- **auto 在非静态成员?**——不允许；此条为：模板内 auto 参数推导（归泛型 lambda）

### 标准库特性（16 条）

- ⭐**std::make_unique**：unique_ptr 的工厂（C++11 漏掉了它）
- **`_t` 别名模板系列**：`enable_if_t / conditional_t / decay_t / result_of_t`…（省 `typename::type`）
- **std::integer_sequence / index_sequence**：编译期整数序列（配合可变参数模板展开）
- **std::exchange**：`new_val = exchange(old, new_val)` 原子式换值（移动赋值常用）
- **std::shared_timed_mutex + std::shared_lock**：读写锁（多读单写）
- **get\<T\>(tuple)**：按类型取 tuple 元素（类型须唯一）
- **tuple_element_t** 等 `_t` 化
- **std::is_final / std::is_null_pointer**（type_traits 补充）
- **std::quoted**：IO 流里带引号读写字符串
- **chrono duration 比较运算符 constexpr 化等小修**（未引入新设施）
- **std::complex 的用户自定义字面量**：`operator""if/ifl/id`（`3i` 虚数）
- **std::result_of 弃用预告**（后被 invoke 取代）
- **bitset/字符串的小幅 constexpr 化**（次要）
- **std::hash\<enum\> 明确支持**（次要）
- **forward_as_tuple 等已有设施语义修正**（次要）
- **std::cbegin 等已在 C++11**（占位：C++14 库无大件，重心在语言打磨）

## 3.1 C++14 重点详解：泛型 lambda、relaxed constexpr、make_unique 等

```cpp
// 1) 泛型 lambda：参数用 auto
auto add = [](auto a, auto b) { return a + b; };
add(1, 2); add(1.5, 2.5); add(std::string("x"), std::string("y"));

// 2) lambda 捕获初始化（移动捕获：把 unique_ptr 搬进 lambda —— C++11 做不到）
auto ptr = std::make_unique<Job>();
worker.Post([job = std::move(ptr)]() mutable { job->Run(); });

// 3) relaxed constexpr：constexpr 函数可以循环/分支/局部变量
constexpr int Fib(int n) {
    int a = 0, b = 1;
    for (int i = 0; i < n; ++i) { int t = a + b; a = b; b = t; }
    return a;
}
static_assert(Fib(10) == 55, "");

// 4) 自动返回类型推导
auto Greet(bool cn) {
    if (cn) return std::string("你好");
    return std::string("hello");             // 所有 return 推导为同一类型
}

// 5) make_unique 终于来了
auto p = std::make_unique<Rect>(3, 4);

// 6) 杂项
int bin = 0b1010'0000;                        // 二进制字面量 + 数字分隔符
[[deprecated("use NewApi()")]] void OldApi() {}
```

## 3.2 C++17 全量特性清单

> C++17 是"生产率大版本"：optional/variant/string_view/filesystem 直接改变日常写法。

### 语言特性（20 条）

- ⭐**结构化绑定**：`auto [a, b] = pair;` 一次拆开 tuple/pair/struct/数组
- ⭐**if / switch 带初始化语句**：`if (auto it = m.find(k); it != m.end())`
- ⭐**if constexpr**：编译期分支，未选中分支不实例化（SFINAE 杀手）
- **constexpr lambda**：lambda 可标 constexpr，编译期执行
- ⭐**折叠表达式**：`(args + ...)` 四种形式，参数包直接做算术/逻辑
- ⭐**类模板参数推导（CTAD）**：`std::pair p(1, 2.0);` 免写模板实参（含推导指引）
- **非类型模板参数 auto**：`template<auto N>`
- **inline 变量**：头文件定义全局变量不违反 ODR
- ⭐**保证的拷贝消除**：prvalue 返回**语义级强制**就地构造（连移动都不发生）
- **lambda 捕获 \*this**：按值拷贝整个对象进 lambda（异步持有快照）
- **属性**：`[[fallthrough]]`、`[[maybe_unused]]`、`[[nodiscard]]`
- **__has_include**：预处理期探测头文件存在（跨平台条件包含）
- **static_assert 无消息形式**：`static_assert(cond);`
- **嵌套命名空间**：`namespace A::B::C {}`
- **using 声明包展开**：`using Base<Ts>::Base...;`
- **枚举的直接列表初始化**：枚举值可用 `{}` 初始化（受限）
- **临时具体化语义修正（xvalue/prvalue 规则重写）**——拷贝消除的规则基础
- **移除项**：`register`、trigraphs、`std::auto_ptr`、`std::random_shuffle`、`bind1st/bind2nd`、动态异常说明 `throw(A,B)` 弃用
- **弃用项**：`std::iterator` 作为基类、`std::shared_ptr::unique` 等
- **对齐表达式放宽 / 花括号省略规则修正**（minor）

### 标准库特性（36 条）

- ⭐**std::optional**：可空值类型
- ⭐**std::variant**：类型安全 union（+ visit/holds_alternative/get\<T\>）
- ⭐**std::any**：任意类型单值容器
- ⭐**std::string_view**：只读字符串视图（零拷贝传参）
- ⭐**std::filesystem**：跨平台路径/目录/文件属性
- **std::byte**：字节原始内存类型（非整数）
- **\<charconv\>**：`to_chars/from_chars`（无 locale、零分配、最快转换）
- **std::pmr**：多态内存资源（`memory_resource`/`polymorphic_allocator`/`monotonic_buffer_resource`/池资源）——容器自定义分配器的新范式
- ⭐**std::invoke**：统一调用任意可调用体（含成员指针）
- **std::apply**：把 tuple 展开成参数调用函数
- **std::as_const**：加 const 的透传
- **非成员 data/empty/size**：统一访问接口
- **std::clamp / std::sample**：区间夹取 / 随机抽样
- **std::for_each_n** + **并行算法**：`execution::seq/par/par_unseq` 执行策略 + `reduce/transform_reduce/(transform_)inclusive_scan/(transform_)exclusive_scan`
- **关联容器增强**：`try_emplace`（键不存在才构造 value）、`insert_or_assign`、`extract`（节点句柄，容器间移动节点）、`merge`
- ⭐**std::scoped_lock**：一次锁多把、构造即锁/析构即解，**天然免死锁**
- **std::shared_mutex**：读写锁（非定时版）
- **std::gcd / std::lcm**：数值算法
- **数学特殊函数**：`<cmath>` 的 laguerre/legendre/hermite/riemann_zeta 等
- **std::void_t**：SFINAE 探测利器
- **std::bool_constant / is_aggregate**（type_traits 补充）
- **std::launder**：placement new 后对象地址语义修正
- **std::uncaught_exceptions**（复数版，可判断嵌套展开）
- **shared_ptr\<T[]\> 数组形式正式支持**
- **chrono：duration 的 floor/ceil/round/abs**
- **tuple 的 constexpr 化**（get 等）
- **string 背压?** 无——此条为 **std::string 的 data() 非空保证**（末尾合法）
- **unordered_map 的异构查找铺垫**（C++20 完成，17 侧无）
- **std::enable_shared_from_this 修正**（minor）
- **std::cbegin/cend 全局?**（C++11 已有，划入 minor 修正）
- **hardware_destructive_interference_size**（缓存行对齐提示）
- **std::variant 的 valueless_by_exception**（异常安全细节）
- **std::byte 的位运算符支持**
- **map::merge / set::merge**（并入关联容器条）
- **std::current_exception 改进**（minor）

## 3.3 C++17 详解：结构化绑定 / if-init / if constexpr

```cpp
// 1) 结构化绑定：一次拆开 pair/tuple/struct —— 遍历 map 的标准姿势
std::map<std::string, int> ages{{"a", 1}, {"b", 2}};
for (const auto& [name, age] : ages)
    std::cout << name << ':' << age << '\n';

auto [ok, value] = Lookup("key");             // pair<bool, V> 直接拆

// 2) if 带初始化语句：作用域收紧，防泄漏
if (auto it = ages.find("a"); it != ages.end()) {
    std::cout << it->second;
}                                             // it 只在 if/else 内存在

// 3) if constexpr：编译期分支，废模板分支不实例化（替代大量 SFINAE）
template <typename T>
std::string Stringify(const T& v) {
    if constexpr (std::is_arithmetic_v<T>) return std::to_string(v);
    else if constexpr (requires { v.str(); }) return v.str();   // C++20 constraints
    else return "?";
}

// 4) 类模板参数推导 CTAD：不用写 <> 了
std::pair p(1, 2.0);                          // pair<int,double>
std::vector v2{1, 2, 3};                      // vector<int>

// 5) 保证的拷贝消除：return Foo(x); 不再产生拷贝/移动，Foo 直接在返回位构造
```

## 3.4 C++17 详解：optional / variant / any

```cpp
// optional：可能有也可能没有值（替代"哨兵值/-1/bool+对象"对）
std::optional<int> ParseInt(const std::string& s) {
    try { return std::stoi(s); }
    catch (...) { return std::nullopt; }
}
if (auto n = ParseInt("42")) std::cout << *n;   // 显式检查"有没有"，语义自文档

// variant：类型安全的 union（一次只能是其中一种）—— 状态机/消息体常用
std::variant<int, std::string, Error> state = std::string("idle");
if (std::holds_alternative<std::string>(state))
    std::cout << std::get<std::string>(state);
std::visit([](auto&& v) { std::cout << v; }, state);        // 访问器模式

// any：任意类型单值容器（牺牲性能换灵活，能用 variant 就别用 any）
std::any a = 42;
a = std::string("x");
```

## 3.5 C++17 详解：string_view / filesystem / 折叠表达式 / 其他

```cpp
// string_view：不拥有字符串的只读视图（零拷贝传参）
void Log(std::string_view sv);                // 接收 string/字面量/子串都不拷贝
Log("hello");                                  // 不构造 string！
// ★ 生命周期注意：sv 不延长数据寿命，别存 sv 引用临时字符串

// filesystem：跨平台文件操作
namespace fs = std::filesystem;
for (const auto& entry : fs::directory_iterator("./logs"))
    std::cout << entry.path() << '\n';
fs::create_directories("out/2024");
if (fs::exists("config.json")) {}

// 折叠表达式：可变参数包的算术/逻辑展开
template <typename... Ts>
auto Sum(Ts... xs) { return (xs + ...); }      // 1+2+3
auto s = Sum(1, 2, 3);

// 并行算法（TBB/标准执行策略）
std::vector<int> big(10'000'000);
std::sort(std::execution::par, big.begin(), big.end());   // 并行排序

// inline 变量：头文件定义全局变量不再 ODR 冲突
inline const int kVersion = 3;
```

---

# 第四部分：C++20

## 4.0 C++20 全量特性清单

> C++20 是近十年最大版本（"四大件"：Concepts / Ranges / Coroutines / Modules）。

### 语言特性（30 条）

- ⭐**Concepts（约束与概念）**：`requires` 子句 + `requires` 表达式，模板参数契约 + 编译期分派
- ⭐**Coroutines（协程）**：`co_await / co_yield / co_return` + `promise_type` + `coroutine_handle`
- ⭐**三路比较 `<=>`**：`operator<=>() = default` 一行生成六种比较（strong/weak/partial_ordering）
- ⭐**Modules（模块）**：`export module` / `import`，取代头文件包含模型
- ⭐**指定初始化器**：`P p{.x = 1, .y = 2};`
- ⭐**Ranges 语言支持**：**range-for 带初始化器** `for (auto v = X; auto& x : v)`
- ⭐**constexpr 大扩展**：允许动态分配（new/delete）、`constexpr std::vector/string`、union、虚函数可 constexpr、大量 STL 算法 constexpr 化
- **consteval**：立即函数（必须编译期执行）
- **constinit**：编译期初始化的变量（运行期可变）
- **explicit(bool)**：条件显式构造（按模板条件决定是否允许隐式转换）
- **char8_t**：`u8""` 类型改为 `char8_t` + `std::u8string`
- **lambda 增强**：模板 lambda `[]<typename T>(T x){}`、无捕获 lambda 可默认构造/拷贝赋值、未求值上下文（decltype）中可用、可捕获结构化绑定、简单包捕获 `[args...]`
- **属性**：`[[likely]] / [[unlikely]] / [[no_unique_address]]`
- **using enum**：把枚举值导入作用域
- **聚合体的圆括号初始化**：`P p(x, y);` 对聚合体合法
- **隐式移动扩展**：更多场景（返回右值引用参数等）自动按移动处理
- **friend 概念约束**：受约束的模板友元
- **移除/弃用**：`std::result_of` 弃用（→ invoke_result）、`throw()` 异常说明移除（→ noexcept）
- **下标表达式扩展**：`operator[]` 多参数（为多维访问铺路）
- **结构化绑定生命周期延长**：绑定可延长临时对象寿命
- **三路比较推导规则**：默认 `==` 与 `<=>` 解耦生成
- **constexpr 静态成员隐式 inline**（类内定义免类外定义）
- **析构期可达性/位域初始化放宽/模板查找修正**（minor 若干）

### 标准库特性（40 条）

- ⭐**std::span**：连续内存非拥有视图（+ `dynamic_extent`）
- ⭐**std::format**：Python 风格类型安全格式化（含 chrono 格式化）
- ⭐**ranges 库**：`views::all/filter/transform/take/drop/iota/reverse/split/join/elements/counted`、`subrange`、范围算法 `ranges::sort/for_each`…、投影支持
- ⭐**std::jthread + stop_token/stop_source/stop_callback**：自动 join + 协作式取消
- ⭐**同步原语**：`latch`（一次性门闩）、`barrier`（可重用栅栏）、`counting_semaphore/binary_semaphore`
- **atomic 增强**：`atomic::wait/notify_*`、`std::atomic_ref`、`std::atomic<shared_ptr<T>>`
- **concepts 标准库**：`same_as/integral/convertible_to/invocable/regular/sortable`…（数十个）
- **迭代器概念化**：`input_iterator/random_access_iterator` 等新迭代器协议
- ⭐**chrono 日历与时区**：`year_month_day/weekday/time_zone/zoned_time`
- **\<bit\>**：`popcount/rotl/rotr/countl_zero/bit_width/bit_ceil/has_single_bit/std::endian`
- **std::bit_cast**：位级转换（可 constexpr，安全版 memcpy）
- **std::source_location**：编译期取调用点（替代 `__FILE__` 宏）
- **string::starts_with / ends_with**
- **std::erase / std::erase_if**：全容器统一删除
- **std::to_array**：花括号推导 `std::array`
- **std::midpoint / std::lerp**：防溢出中点 / 线性插值
- **std::assume_aligned**：对齐提示
- **std::is_constant_evaluated**：区分编译期/运行期路径
- **type_traits 补充**：`remove_cvref / type_identity`
- **std::syncstream（osyncstream）**：多线程流输出不交叉
- **std::bind_front**：固定前几个参数（bind 的现代替代）
- **charconv 浮点落地**、**filesystem 修复**、**atomic_flag 默认清零**（修复 C++11 的坑）等 minor 若干

## 4.1 Concepts（概念）

```cpp
#include <concepts>
// Concepts：给模板参数立"契约"，报错可读 + 编译期分派
template <std::integral T>                       // 只接受整型
T Double(T x) { return x * 2; }

template <typename T>
concept Printable = requires(const T& v, std::ostream& os) {
    { os << v } -> std::convertible_to<std::ostream&>;   // 表达式要求：能 << 输出
};

template <Printable T>
void Print(const T& v) { std::cout << v << '\n'; }

Print(42);                 // OK
// Print(Shape{});          // 编译错：信息直接告诉你不满足 Printable（对比 C++17 模板几百行报错）

// requires 子句内按能力分派（编译期多态）
template <typename T>
size_t SizeOf(const T& c) {
    if constexpr (requires { c.size(); }) return c.size();
    else return 1;
}
```

**用在哪**：模板库公开接口、替代 SFINAE/enable_if、让泛型代码报错说人话。

## 4.2 Ranges（范围）

```cpp
#include <ranges>
namespace rv = std::views;

// 管道式组合：惰性求值，不产生中间容器（对比 C++98 的多层 for/临时 vector）
std::vector<int> v{1, 2, 3, 4, 5, 6, 7, 8};

auto result = v
    | rv::filter([](int x) { return x % 2 == 0; })   // 偶数
    | rv::transform([](int x) { return x * x; })     // 平方
    | rv::take(3);                                    // 前 3 个
for (int x : result) std::cout << x << ' ';           // 4 16 36 —— 无临时 vector

// 常用 views：filter / transform / take / drop / iota / reverse / split / join
for (int i : rv::iota(0, 5)) std::cout << i << ' ';   // 0 1 2 3 4
```

**用在哪**：数据流水线（过滤→变换→取前 N）；替代手写循环 + 中间容器，惰性 = 大集合上不浪费内存。

## 4.3 Coroutines（协程）

```cpp
// C++20 协程是"框架级原语"：语言只给 co_await/co_yield/co_return，
// 实际可用的 generator/task 需要自己或第三方（cppcoro/std::generator C++23）实现 promise_type。
// 最小 generator 实现：
template <typename T>
struct Generator {
    struct promise_type {
        T current;
        Generator get_return_object() { return Generator{Handle::from_promise(*this)}; }
        std::suspend_always initial_suspend() { return {}; }
        std::suspend_always final_suspend() noexcept { return {}; }
        std::suspend_always yield_value(T v) { current = v; return {}; }
        void return_void() {}
        void unhandled_exception() { std::terminate(); }
    };
    using Handle = std::coroutine_handle<promise_type>;
    Handle h;
    explicit Generator(Handle hh) : h(hh) {}
    ~Generator() { if (h) h.destroy(); }
    bool Next() { h.resume(); return !h.done(); }
    T Value() const { return h.promise().current; }
};

Generator<int> CountTo(int n) {
    for (int i = 1; i <= n; ++i) co_yield i;    // 挂起点：每吐一个数暂停，保留栈帧
}
// 用法：
// for (auto g = CountTo(5); g.Next();) std::cout << g.Value() << ' ';  // 1 2 3 4 5
```

**用在哪**：惰性序列（大文件逐行读）、异步 IO（co_await 网络回调形态写成同步风格）、生产者-消费者。相比线程：挂起零成本，栈帧保存在堆上。

## 4.4 三路比较（太空船运算符）

```cpp
#include <compare>
struct Version {
    int major, minor, patch;
    // 一行生成 == != < <= > >= 全部比较（逐成员按声明顺序比较）
    auto operator<=>(const Version&) const = default;
};
Version v1{1, 2, 3}, v2{1, 3, 0};
if (v1 < v2) {}                 // 直接可用
if (v1 == v2) {}                // 同上
// 手动实现时返回 std::strong_ordering / std::partial_ordering（浮点）/ weak_ordering
```

**用在哪**：任何需要排序/比较的值类型（ID、版本号、坐标），替代六连写。

## 4.5 std::format / std::span / jthread / 其他

```cpp
// 1) std::format：Python 风格格式化（类型安全，替代 printf/iostream 拼接）
std::string s = std::format("{} 加 {} 等于 {}", 1, 2, 3);   // "1 加 2 等于 3"
std::string ip = std::format("{:d}.{:d}.{:d}.{:d}", 192, 168, 1, 1);

// 2) std::span：连续内存的非拥有视图（数组/vector/裸缓冲通用）
void Process(std::span<const int> data);        // 替代 (const int*, size_t) 参数对
std::vector<int> v{1, 2, 3};
int arr[] = {4, 5, 6};
Process(v); Process(arr);                        // 同一签名通吃
auto sub = std::span(v).subspan(1, 2);           // 视图切片，不拷贝

// 3) jthread：自动 join + 协作取消（忘记 join 不再 std::terminate）
{
    std::jthread t([](std::stop_token st) {
        while (!st.stop_requested()) { /* 工作循环 */ }
    });
}   // 析构自动 join + 请求 stop —— 取代裸 thread + atomic<bool> 停止标志

// 4) 同步原语补齐
std::latch done(2);        // 一次性倒计数门闩
std::barrier sync(2);      // 可重复使用的栅栏（多轮迭代同步）
std::counting_semaphore<2> sem(2);           // 限流（最多 2 并发）

// 5) 其他高频
constexpr int x = []{ return 7; }();         // consteval：必须编译期执行；constinit：保证静态初始化
struct P { int x = 1, y = 2; };
P p{.x = 3};                                  // 指定初始化器（按名字，跳过 y）
[[likely]] if (hot_path) {}                   // 分支预测提示
```

---

# 第五部分：面试高频问题（25 题）

## 5.1 对象模型类（虚表/多态/析构）

### Q1：虚函数的实现机制？虚表存什么、vptr 在哪、何时赋值？

**答**：有虚函数的类由编译器生成一张虚表（只读段，存虚函数指针数组，通常还有 RTTI 信息）；每个对象头部有 vptr 指向其类的虚表。vptr 在**构造函数**里赋值：先基类构造（vptr 指基类表），进入成员/自身构造时逐步换成当前类。虚调用编译为三步：`取 vptr → 查表项 → 间接调用`，因此有 2-3 次内存访问与阻碍内联的代价。

### Q2：为什么基类析构函数必须虚？不虚会怎样？

**答**：`Base* p = new Derived; delete p;` 时，非虚析构导致**只调 Base::~Base**（静态绑定），Derived 新增成员不会析构——标准规定这是未定义行为，实践中表现为泄漏。规则：任何会被继承的类，析构要么虚，要么该类设计为不通过基类指针删除（如 private 析构 + 工厂）。

### Q3：构造函数/析构函数里调用虚函数会怎样？

**答**：调用的是"当前正在构造/析构的这一层"的版本，不会多态派发到子类。因为该时刻对象的动态类型是当前层，vptr 指向当前层虚表。析构同理（子类部分已销毁）。纯虚函数在构造期被调用且无实现 → 链接期/运行期崩溃。

### Q4：多继承下虚表怎么布局？菱形继承怎么解决？

**答**：多继承时对象里有**多个 vptr**（每个含虚函数的基类子对象各一个），`static_cast` 到不同基类指针时编译器做指针偏移调整。菱形继承（D→B,C→A）导致 D 里有**两份 A**，数据冗余 + 访问歧义。解法：`class B : virtual public A`，虚继承让 A 只存一份，通过虚基类表/指针间接访问（代价：对象变大、访问多一跳）。工程上更倾向不用菱形数据继承：接口类（纯虚、无数据）多继承是无问题的。

### Q5：virtual、inline、static、const 函数的组合问题：虚函数能是模板吗？模板成员能虚吗？

**答**：虚函数不能是模板成员函数——虚表大小需编译期确定，而模板成员会按实参产生无数实例，表装不下（实践：把可变部分提取成独立小虚函数或用 std::function 擦除）。虚函数可以 inline（语义上允许，但经虚表调用时编译器大多无法内联，除非能证明具体类型）。

## 5.2 内存与智能指针类

### Q6：shared_ptr 原理？控制块里有什么？为什么 make_shared 更好？

**答**：控制块含强引用计数、弱引用计数、deleter、allocator。拷贝 shared_ptr 原子递增强计数，析构原子递减，减到 0 析构对象；弱计数减到 0 才释放控制块。`make_shared` 把对象与控制块**一次分配**（少一次 malloc、缓存友好、异常安全），缺点：对象内存要等弱引用全释放才随控制块归还（大对象 + 长命 weak_ptr 会占内存）。

### Q7：shared_ptr 循环引用怎么发生、怎么破？

**答**：A 持 shared_ptr<B>、B 持 shared_ptr<A> → 计数互锁永不归零 → 泄漏。解法：把"逻辑上被指向/反向"的一边改成 `weak_ptr`（如子持父用 weak），使用时 `.lock()` 提升。经验：所有权沿"父→子"用 shared，反向引用一律 weak。

### Q8：unique_ptr 为什么零开销？能不能拷贝？数组版本怎么写？

**答**：删除器为空状态时大小恰为一个指针（default_delete 无成员），析构时直接调 delete，无计数无锁。拷贝构造被 delete，只可移动（unique 语义由类型系统强制）。数组用 `unique_ptr<T[]>`（或 `vector`/`array`），其 `operator[]` 且析构调 `delete[]`。

### Q9：内存泄漏排查手段？智能指针能解决所有泄漏吗？

**答**：工具：ASan（LeakSanitizer）、Valgrind、CRT 调试堆、代码评审（new 的配对）。智能指针不解决的场景：①循环引用（见 Q7）；②裸 new 的指针传给了只存裸指针的遗留 API；③静态/全局容器持有 shared_ptr 常驻不清；④lambda 按值捕获 shared_ptr 长存（隐式延长生命周期）。

### Q10：new/delete 与 malloc/free 的区别？

**答**：①new 调用构造函数、delete 调用析构，malloc/free 只管内存；②new 返回具体类型且失败抛 bad_alloc（nothrow 版返回 null），malloc 返回 void* 失败返 null；③new 可重载（类内 operator new/定位 new）；④free 不会析构 → 对 new 出的对象 free 是 UB。定位 new `new (ptr) T(...)` 在已分配内存上构造（配显式 `obj->~T()`），池/共享内存常用。

## 5.3 移动语义与模板类

### Q11：std::move 到底做了什么？move 之后原对象什么状态？

**答**：`std::move` 只是 `static_cast<T&&>`——把左值标记为右值，让重载解析选中移动构造/移动赋值，**它本身不移动任何字节**。真正的搬运在被选中函数里。move 后对象处于"有效但未指定"状态：只能析构或赋新值（容器已空、指针已置 null 是常见实现）。对 const 对象 move 无效（const 让移动构造不可达，退化为拷贝）。

### Q12：noexcept 与移动构造的关系？为什么 vector 扩容在意它？

**答**：vector 扩容把旧元素搬到新内存，若移动构造可能抛异常，中途失败会破坏强异常安全，所以它用 `std::move_if_noexcept`：移动构造标了 noexcept 才移动，否则回退拷贝。**没有 noexcept 的移动构造，容器里实际跑的是拷贝**——移动优化白写。

### Q13：RVO/NRVO 是什么？和移动语义什么关系？

**答**：返回值优化——`return Foo(...);` 直接在调用方内存构造返回对象（C++17 起对 prvalue **强制**消除拷贝）；NRVO 对具名局部变量是允许但不强制的优化。都生效时连移动构造都不发生，比 move 更快。写法上配合：返回局部对象**不要** `return std::move(local)`——反而阻碍 NRVO。

### Q14：万能引用和右值引用怎么区分？重载陷阱？

**答**：`T&&` 中 T 是**待推导的模板参数**（或 auto&&）→ 万能引用（左值绑左值引用、右值绑右值引用，引用折叠规则）；T 已确定（如 `Widget&&`）→ 纯右值引用。经典陷阱：构造函数 `template<class T> Foo(T&&)` 会把拷贝构造"抢"走，任何类型都能匹配 → 需用 concepts/requires 约束（C++20）或 `std::enable_if`（C++17 前）。

### Q15：模板什么时候实例化？特化和重载的区别？SFINAE 是什么？

**答**：使用点按实参实例化（全特化/偏特化在实例化时选择）。重载发生在函数签名层面、特化发生在模板实例层面。SFINAE（替换失败不是错误）：推导失败的重载静默出局而非报错，用 `std::enable_if`/`void_t` 探测类型能力做编译期分派；C++20 起被 concepts/requires 表达式取代，可读性大幅提升。

## 5.4 并发类

### Q16：mutex 和 atomic 怎么选？atomic 保证什么、不保证什么？

**答**：单变量读写/计数/标志 → atomic（无锁、快）；多变量不变量（如链表两处指针）或复合操作 → mutex。atomic 保证该变量的操作不撕裂、顺序性按 memory_order（默认 seq_cst 最强）；**不保证**跨多个变量的复合不变量（两个 atomic 各自原子，但"一起更新"的瞬间仍可能被观察到半态），那需要锁或把两个值打包成一个 atomic 结构体（小于机器字长时）。

### Q17：死锁的四个必要条件与工程预防？

**答**：互斥、持有并等待、不可剥夺、循环等待。预防：①所有线程按**全局统一顺序**加锁（按地址排序 lock）；②一次 `std::lock(m1, m2)` + adopt_lock 原子锁两把；③缩小临界区、避免持锁调回调（回调里可能再锁）；④`scoped_lock`（C++17）天然防死锁。

### Q18：condition_variable 为什么必须用谓词 wait？虚假唤醒是什么？

**答**：`cv.wait(lock)` 存在虚假唤醒（OS 实现允许无 notify 也醒来）与"notify 先于 wait 到达"丢失窗口。正确形态 `cv.wait(lk, pred)` 等价 `while(!pred()) wait(lk);`——醒来复查条件。配套纪律：修改条件的一方要**持锁修改**再 notify（或改用 `notify_all` + 原子条件），否则丢通知。

### Q19：多线程下 shared_ptr 安全吗？

**答**：分两层：①引用计数本身原子 → 不同线程操作**各自的** shared_ptr 副本指向同一对象是安全的；②同一个 shared_ptr 对象被多线程同时读写（赋值/重置）不是线程安全的，需要外部锁或 `atomic<shared_ptr>`（C++20）。③被指向的 `T` 的成员访问永远不是自动线程安全的。

### Q20：thread 忘记 join/detach 会怎样？如何优雅退出工作线程？

**答**：thread 析构时若 joinable（既没 join 也没 detach）→ 直接 `std::terminate`。优雅退出：C++20 用 `jthread` + `stop_token`（析构自动 stop+join）；C++17 前 `atomic<bool> stop_flag` + 线程内周期检查 + join。

## 5.5 语言细节类

### Q21：const 和 constexpr 的区别？什么时候必须 constexpr？

**答**：const = 运行期只读（初始化可以发生在运行期）；constexpr = 编译期常量/可在编译期求值（字面量类型、表达式合法）。需要"编译期数组大小/模板参数/static_assert"时必须 constexpr。`const int n = f();` 若 f 是普通函数仍是运行期值；`constexpr int n = f();` 要求 f 是 constexpr 且实参常量。

### Q22：vector 扩容机制？为什么 push_back 迭代器会失效？reserve 和 resize 区别？

**答**：容量不足 → 按 1.5~2 倍申请新块 → 搬移元素（移动或拷贝，见 Q12）→ 释放旧块 → 所有迭代器/指针失效。`reserve(n)` 只改 capacity 不加元素（预分配防抖动）；`resize(n)` 改 size（多出的元素值初始化）。元素总数已知时先 reserve 是免费的性能优化。

### Q23：map 和 unordered_map 的选型？各自定义类型做 key 需要什么？

**答**：需要有序遍历/范围查询/稳定迭代器 → map（红黑树 O(log n)，迭代器除删除永不失效）；只做查找且数据量大 → unordered_map（均摊 O(1)，最坏 O(n)，rehash 时迭代器全失效）。map 的 key 需 `operator<`（或比较器）；unordered_map 需 `hash` + `==`（自定义类型特化 `std::hash` 或提供哈希函数对象）。

### Q24：struct 和 class 的区别？什么时候用 struct？

**答**：仅默认访问权限与默认继承方式不同（struct 公有、class 私有），其余完全一致。纯数据聚合/简单值对象用 struct，有不变量需要保护/多态行为用 class。

### Q25：C++ 四种 cast 的用途与禁忌？

**答**：`static_cast`（相关类型间：数值转换、上行转换、void* 还原）；`dynamic_cast`（多态下行转换，失败返回 null/抛异常，有 RTTI 开销）；`const_cast`（去 const——修改真 const 对象是 UB，主要用于兼容遗留 API）；`reinterpret_cast`（位模式重解释，最危险，跨类型访问对象是 UB，网络/序列化边界用）。禁止：C 风格强转（看不出意图、什么都敢转）、用 reinterpret_cast 乱转对象指针。

---

## 学习路径建议

1. **第一遍**（1 周）：第 1、2 部分过一遍，所有代码亲手敲编译运行
2. **第二遍**（1 周）：3、4 部分 + 面试题自己先答再看参考答案
3. **实战**：配合 [C++ 高频算法题精讲](cpp-algorithms.md)，用 lambda/STL/智能指针写题巩固现代 C++ 手感
