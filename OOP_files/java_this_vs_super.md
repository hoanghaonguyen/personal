# `this` vs `super` trong Java

> Ghi chú phân biệt 4 cách dùng dễ nhầm: `this` (keyword), `super` (keyword), `this()` (constructor call), `super()` (constructor call).

---

## 🔑 So sánh tổng quan

| | Là gì? | Để làm gì? |
|---|---|---|
| **`this`** | Keyword | Truy cập member của **class hiện tại** |
| **`super`** | Keyword | Truy cập member của **class cha** |
| **`this(...)`** | Constructor call | Gọi constructor **khác trong cùng class** |
| **`super(...)`** | Constructor call | Gọi constructor của **class cha** |

> 4 thứ này **trông giống nhau** nhưng **mục đích khác nhau** hoàn toàn. Đừng nhầm `super` (keyword) với `super(...)` (constructor call).

---

## 📌 Phần 1 — Keyword `this` và `super`

### `this` — tham chiếu instance hiện tại

```java
class Person {
    private String name;

    public Person(String name) {
        this.name = name;        // BẮT BUỘC dùng this — vì tham số trùng tên field
    }

    public void setName(String name) {
        this.name = name;        // BẮT BUỘC dùng this
    }

    public String getName() {
        return name;             // KHÔNG cần this (không trùng tên), nhưng dùng cũng được
                                 // = return this.name;
    }
}
```

#### Khi nào BẮT BUỘC dùng `this`?
- Khi tham số/biến local **trùng tên** với instance variable.
- Thường gặp trong **constructor** và **setter**.

#### Khi nào dùng `this` là tùy chọn?
- Trong **getter**, hoặc các method không có biến local trùng tên field.
- Dùng để code rõ ràng hơn (nhưng không bắt buộc).

---

### `super` — truy cập thành viên của class cha

```java
class Animal {
    public void printMethod() {
        System.out.println("Animal");
    }
}

class Dog extends Animal {
    @Override
    public void printMethod() {
        super.printMethod();          // Gọi printMethod() của Animal
        System.out.println("Dog");
    }
}
```

### ⚠️ Cảnh báo nguy hiểm: KHÔNG có `super` → recursive call vô hạn

```java
@Override
public void printMethod() {
    printMethod();   // ❌ Gọi chính nó! → StackOverflowError
                     // Phải viết: super.printMethod();
}
```

> Khi method ở class con **trùng tên** với method ở class cha, gọi `printMethod()` "trống trơn" sẽ gọi version của **chính class con** — gây đệ quy vô hạn cho tới khi tràn stack.

---

### ⛔ Hạn chế của `this` và `super`

> Không thể dùng `this` hoặc `super` trong **static context** (static method, static block).
> Vì static không gắn với instance nào → không có "class hiện tại" hay "class cha của instance" nào để tham chiếu.

```java
public static void doSomething() {
    this.name = "x";   // ❌ Compile error
    super.method();    // ❌ Compile error
}
```

---

## 📌 Phần 2 — Constructor call `this()` và `super()`

### `this(...)` — gọi constructor cùng class

Dùng để **tái sử dụng** constructor khác trong cùng class (constructor chaining).

```java
class Dog {
    private String name;
    private int age;
    private String color;

    public Dog() {
        this("Unknown", 0, "Brown");        // Gọi constructor 3 tham số
    }

    public Dog(String name) {
        this(name, 0, "Brown");             // Gọi constructor 3 tham số
    }

    public Dog(String name, int age, String color) {
        this.name = name;                   // Constructor cuối cùng làm việc thực sự
        this.age = age;
        this.color = color;
    }
}
```

### `super(...)` — gọi constructor class cha

Đã học ở ghi chú Inheritance — dùng để khởi tạo phần "cha" của object trước khi khởi tạo phần "con".

---

## 🚨 Các quy tắc CỰC KỲ quan trọng

### 1. Phải là dòng ĐẦU TIÊN
Cả `this(...)` và `super(...)` đều phải là **dòng đầu tiên** trong constructor.

```java
public Dog() {
    System.out.println("Hello");  // ❌ Không được — code trước super/this
    super();
}
```

### 2. Không dùng cả 2 cùng lúc
**Một constructor chỉ được có** `this(...)` **HOẶC** `super(...)`, **không bao giờ cả 2**.

```java
public Dog() {
    this("Mutt");   // ❌ Không thể dùng cả 2
    super();        // ❌ Compile error
}
```

### 3. Auto-insert
Nếu constructor không gọi `this(...)` hay `super(...)` thủ công → Java **tự thêm** `super()` (gọi default constructor cha).

```java
public Dog() {
    // Java ngầm thêm: super();
    name = "Rex";
}
```

### 4. Nếu cha không có default constructor
Class cha **không có** constructor không tham số → con **BẮT BUỘC** phải gọi `super(...)` thủ công với tham số phù hợp.

---

## ❌ Ví dụ XẤU — code trùng lặp

```java
class Dog {
    private String name;
    private int age;
    private String color;

    public Dog() {
        this.name = "Unknown";        // ⚠️ Lặp lại
        this.age = 0;
        this.color = "Brown";
    }

    public Dog(String name) {
        this.name = name;
        this.age = 0;                 // ⚠️ Lặp lại
        this.color = "Brown";         // ⚠️ Lặp lại
    }

    public Dog(String name, int age, String color) {
        this.name = name;             // ⚠️ Logic khởi tạo nằm rải rác 3 chỗ
        this.age = age;
        this.color = color;
    }
}
```

**Vấn đề:** Sửa logic khởi tạo → phải sửa 3 nơi → dễ sót → sinh bug.

---

## ✅ Ví dụ TỐT — dùng `this(...)` chain

```java
class Dog {
    private String name;
    private int age;
    private String color;

    public Dog() {
        this("Unknown");                       // → Gọi constructor 1 tham số
    }

    public Dog(String name) {
        this(name, 0);                         // → Gọi constructor 2 tham số
    }

    public Dog(String name, int age) {
        this(name, age, "Brown");              // → Gọi constructor 3 tham số
    }

    public Dog(String name, int age, String color) {
        this.name = name;                      // 🎯 CHỈ chỗ này làm việc thực
        this.age = age;
        this.color = color;
    }
}
```

**Lợi ích:**
- Logic khởi tạo **duy nhất ở 1 chỗ** → dễ sửa, ít bug.
- Constructor khác chỉ "uỷ thác" công việc.
- Đây là **constructor chaining** — kỹ thuật code clean rất phổ biến.

---

## 🌟 Ví dụ kết hợp `this()` và `super()` trong cùng 1 class

```java
class Shape {
    protected int x, y;

    public Shape(int x, int y) {
        this.x = x;
        this.y = y;
    }
}

class Rectangle extends Shape {
    private int width, height;

    public Rectangle() {
        this(0, 0, 10, 10);                     // ① this() — gọi constructor cùng class
    }

    public Rectangle(int x, int y, int width, int height) {
        super(x, y);                            // ② super() — gọi constructor Shape
        this.width = width;
        this.height = height;
    }
}
```

> Constructor `Rectangle()` dùng `this(...)`, còn constructor 4 tham số dùng `super(...)`. **Cùng class** dùng cả 2 — nhưng **mỗi constructor** chỉ chứa 1 trong 2.

---

## ✅ Tổng kết

| Tình huống | Dùng cái nào |
|------------|--------------|
| Tham số trùng tên field trong constructor/setter | `this.field = field;` |
| Gọi method/field của cha khi method bị override | `super.method()` hoặc `super.field` |
| Constructor con gọi constructor cha | `super(...)` ở dòng đầu |
| Constructor gọi constructor khác cùng class | `this(...)` ở dòng đầu |
| Chuỗi constructor chain để tránh trùng lặp | `this(...)` |

---

## ⚠️ Lỗi tư duy thường gặp

| Sai lầm | Thực tế |
|---------|---------|
| "`super` và `super()` là một" | KHÁC — `super` là keyword truy cập member; `super(...)` là gọi constructor |
| "Có thể đặt code trước `this()` hoặc `super()`" | KHÔNG — phải là dòng đầu tiên |
| "Constructor có thể có cả `this()` và `super()`" | KHÔNG — chỉ được 1 trong 2 |
| "Gọi `printMethod()` trong override sẽ gọi cha" | SAI — gọi chính nó (đệ quy vô hạn) — phải dùng `super.printMethod()` |
| "Dùng `this` được trong static method" | KHÔNG — static không gắn với instance |
| "Không dùng `this.` thì bị lỗi" | Không bắt buộc khi không có biến trùng tên |

---

## 🔗 Liên kết với các ghi chú khác

- **[Inheritance toàn tập](./java_inheritance_complete_guide.md)** — chi tiết về `super()` và overriding
- **[Class, Object, Instance & Reference](./java_class_object_reference_notes.md)** — nền tảng
- **[Overloading vs Overriding](./java_overloading_vs_overriding.md)** — phân biệt 2 khái niệm dễ nhầm
