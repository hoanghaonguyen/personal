# Inheritance (Kế thừa) trong Java — Hướng dẫn toàn tập

> Ghi chú tổng hợp 3 video về Inheritance: từ khái niệm cơ bản, cách dùng `extends` và `super()`, đến method overriding, modifier `protected`, và polymorphism.

---

## 📚 Mục lục

1. [Inheritance là gì và vì sao mạnh mẽ](#1-inheritance-là-gì)
2. [Class diagram và ví dụ Animal/Dog](#2-class-diagram-và-ví-dụ-animaldog)
3. [Từ khóa `extends`](#3-từ-khóa-extends)
4. [Từ khóa `super()` — gọi constructor cha](#4-từ-khóa-super---gọi-constructor-cha)
5. [Truyền sub class vào method nhận super class](#5-truyền-sub-class-vào-method-nhận-super-class)
6. [Constructor chaining trong inheritance](#6-constructor-chaining-trong-inheritance)
7. [Method Overriding (ghi đè method)](#7-method-overriding-ghi-đè-method)
8. [Từ khóa `super.method()` — gọi method của cha](#8-từ-khóa-supermethod---gọi-method-của-cha)
9. [Modifier `protected`](#9-modifier-protected)
10. [Cơ chế lookup của Java](#10-cơ-chế-lookup-của-java)
11. [Polymorphism (đa hình)](#11-polymorphism-đa-hình)
12. [Mọi class đều ngầm kế thừa từ Object](#12-mọi-class-đều-ngầm-kế-thừa-từ-object)

---

## 1. Inheritance là gì?

**Inheritance** (kế thừa) là một dạng **tái sử dụng code** (code reuse).

- Tổ chức class theo dạng cây phả hệ **cha-con**.
- Class con **kế thừa** (tái sử dụng) các field và method từ class cha.
- Mô phỏng được mối quan hệ "là một loại của" — ví dụ: "Dog **là một loại** Animal".

**Vì sao mạnh mẽ?**
- Không phải viết lại code chung cho mỗi class con.
- Có thể viết code ở cha → mọi con đều dùng được.
- Dễ mở rộng: thêm class con mới mà không phải sửa code cũ.

---

## 2. Class diagram và ví dụ Animal/Dog

### Class diagram là gì?
- Bản vẽ mô tả class với 2 phần: **field** (thuộc tính) ở trên, **method** (hành vi) ở dưới.
- Giúp thiết kế class trước khi code.

### Ví dụ phân cấp Animal → Dog

```
┌─────────────────────────┐
│        Animal           │  ← super class (parent / lớp cha)
├─────────────────────────┤
│ - type: String          │
│ - size: String          │
│ - weight: double        │
├─────────────────────────┤
│ + move(speed)           │
│ + makeNoise()           │
│ + toString()            │
└─────────────────────────┘
            △
            │ extends
            │
┌─────────────────────────┐
│         Dog             │  ← sub class (child / lớp con)
├─────────────────────────┤
│ - earShape: String      │
│ - tailShape: String     │
├─────────────────────────┤
│ + bark()                │
│ + run()                 │
│ + walk()                │
│ + wagTail()             │
└─────────────────────────┘
```

Dog **tự động có** các field `type`, `size`, `weight` và method `move`, `makeNoise`, `toString` của Animal — KHÔNG cần khai báo lại.

---

## 3. Từ khóa `extends`

```java
class Dog extends Animal {
    // Dog kế thừa toàn bộ thành viên không-private từ Animal
}
```

### Quy tắc quan trọng
- **Một class chỉ được `extends` đúng 1 class** (Java không hỗ trợ đa kế thừa class).
- `extends` đặt sau tên class, trước dấu `{`.

### Thuật ngữ
| Cách gọi | Vai trò |
|---------|---------|
| **Super class / Parent class / Base class** | Lớp cha (Animal) |
| **Sub class / Child class / Derived class** | Lớp con (Dog) |

---

## 4. Từ khóa `super()` — gọi constructor cha

### Bài toán
Khi viết class `Dog extends Animal`, IDE báo lỗi:
> *"There is no default constructor available in Animal class"*

Vì sao? Vì Animal đã khai báo constructor có tham số → Java **không tự sinh** default constructor nữa. Mà Dog cần gọi constructor của Animal trước khi tự khởi tạo.

### Giải pháp: `super(...)`
```java
class Dog extends Animal {
    public Dog() {
        super();  // Gọi constructor không tham số của Animal
    }
}
```

### So sánh `this()` và `super()`

| Đặc điểm | `this(...)` | `super(...)` |
|----------|-------------|--------------|
| Gọi cái gì? | Constructor **cùng class** | Constructor **class cha** |
| Vị trí? | **Phải là dòng đầu tiên** của constructor | **Phải là dòng đầu tiên** của constructor |
| Dùng cùng nhau? | **KHÔNG** — chỉ được dùng 1 trong 2 | **KHÔNG** — chỉ được dùng 1 trong 2 |

### Quy tắc về `super()`
1. **Nếu không gọi `super()` thủ công** → Java tự thêm `super()` (gọi default constructor cha).
2. **Nếu class cha KHÔNG có default constructor** → BẮT BUỘC phải tự gọi `super(...)` với tham số phù hợp.
3. `super(...)` **phải là dòng đầu tiên** trong constructor.

### Ví dụ đầy đủ

```java
class Animal {
    protected String type;
    protected String size;
    protected double weight;

    public Animal() { }   // Default constructor

    public Animal(String type, String size, double weight) {
        this.type = type;
        this.size = size;
        this.weight = weight;
    }
}

class Dog extends Animal {
    public Dog() {
        super("Mutt", "big", 50);  // Gọi constructor 3 tham số của Animal
    }
}
```

---

## 5. Truyền sub class vào method nhận super class

```java
public static void doAnimalStuff(Animal animal, String speed) {
    animal.makeNoise();
    animal.move(speed);
    System.out.println(animal);
}

// Trong main:
Dog rex = new Dog();
doAnimalStuff(rex, "fast");  // ✅ Hợp lệ — Dog là một loại Animal
```

**Tại sao được?** Vì Dog **là một loại** Animal (quan hệ "is-a"). Đây là nền tảng của **polymorphism**.

---

## 6. Constructor chaining trong inheritance

Có thể kết hợp `this(...)` và `super(...)` qua các constructor khác nhau trong **chuỗi constructor**:

```java
class Dog extends Animal {
    private String earShape;
    private String tailShape;

    // Constructor 4 tham số — gọi super()
    public Dog(String type, double weight, String earShape, String tailShape) {
        super(type, weight < 15 ? "small"
                  : weight < 35 ? "medium"
                  : "large", weight);   // Dùng ternary trong arg của super
        this.earShape = earShape;
        this.tailShape = tailShape;
    }

    // Constructor 2 tham số — gọi this() để dùng lại constructor trên
    public Dog(String type, double weight) {
        this(type, weight, "perky", "curled");  // Mặc định tai dựng, đuôi cong
    }
}
```

### Mẹo hay
- Có thể **tính toán** trong argument list của `super(...)` (như dùng ternary), miễn là `super(...)` vẫn là dòng đầu tiên.
- Đây là cách "trá hình" để xử lý logic trước khi gọi constructor cha.

---

## 7. Method Overriding (ghi đè method)

### Định nghĩa
**Overriding** = tạo method ở **class con** với **chữ ký giống hệt** method ở class cha, để **thay đổi hành vi**.

> **Method signature** = tên method + số lượng và kiểu của tham số.

### Cú pháp
```java
class Dog extends Animal {
    @Override                    // Annotation (khuyến nghị dùng)
    public void makeNoise() {
        System.out.println("Woof!");
    }
}
```

### Annotation `@Override`
- **Không bắt buộc** nhưng **rất nên dùng**.
- Giúp compiler kiểm tra: nếu không thực sự override (do sai chữ ký) → báo lỗi ngay.

### 3 cách override một method

| Cách | Khi nào dùng | Ví dụ |
|------|--------------|-------|
| **1. Thay thế hoàn toàn** | Muốn hành vi hoàn toàn khác cha | `makeNoise()` của Dog in "Woof!" thay vì gọi cha |
| **2. Chỉ gọi `super.method()`** | Hiếm khi cần — bằng việc không override | `move()` chỉ gọi `super.move(speed)` |
| **3. Mở rộng (extend) hành vi** | Làm những gì cha làm + thêm việc riêng | `move()` gọi `super.move()` rồi in thêm "dog walks, runs..." |

### Ví dụ extend hành vi (cách 3)
```java
@Override
public void move(String speed) {
    super.move(speed);   // Vẫn làm những gì Animal làm
    System.out.println("Dogs walk, run, and wag tail");  // + thêm việc riêng
}
```

---

## 8. Từ khóa `super.method()` — gọi method của cha

> ⚠️ **Khác hoàn toàn với `super(...)`!**

| Cú pháp | Mục đích | Vị trí |
|---------|----------|--------|
| `super(...)` | Gọi **constructor** cha | Phải ở dòng đầu của constructor |
| `super.xxx()` hoặc `super.field` | Gọi **method/field** của cha | Bất kỳ đâu trong code |

### Ví dụ
```java
@Override
public String toString() {
    return "Dog{earShape='" + earShape + "', tailShape='" + tailShape + "'} "
           + super.toString();   // Gọi toString() của Animal
}
```

### Tương quan với `this`
- `this.xxx` = truy cập field/method của instance hiện tại.
- `super.xxx` = truy cập field/method của class cha (khi bị che hoặc đã override).

---

## 9. Modifier `protected`

### Vấn đề
Khi field ở Animal khai báo `private`, **không class con nào** (kể cả Dog) truy cập được trực tiếp.

```java
class Animal {
    private String type;   // Dog không truy cập được type!
}

class Dog extends Animal {
    public void someMethod() {
        if (type.equals("wolf")) { }  // ❌ Compile error
    }
}
```

### Giải pháp: `protected`
```java
class Animal {
    protected String type;   // ✅ Class con truy cập được
}
```

### So sánh các access modifier

| Modifier | Cùng class | Cùng package | Class con (khác package) | Bất kỳ đâu |
|----------|:----------:|:------------:|:------------------------:|:----------:|
| `private` | ✅ | ❌ | ❌ | ❌ |
| (default / package-private) | ✅ | ✅ | ❌ | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

> `protected` được gọi là **"encapsulation có điều kiện"** — cho phép class con truy cập nhưng vẫn ẩn với code ngoài.

---

## 10. Cơ chế lookup của Java

Khi gọi `obj.method()` hoặc truy cập `obj.field`:

```
1. Java tìm ở class của chính object trước.
2. Nếu không có → đi lên class cha.
3. Tiếp tục lên cho tới class Object (lớp gốc).
4. Vẫn không có → compile error.
```

### Ý nghĩa thực tế
- Khi class con override method của cha → Java sẽ gọi method của **con** (kể cả khi reference khai báo kiểu cha).
- Khi class con không override → method của **cha** được gọi.

### Ví dụ runtime polymorphism
```java
Animal a = new Dog();
a.toString();   // Gọi toString() của Dog (nếu Dog override),
                // KHÔNG phải của Animal — dù a được khai báo kiểu Animal
```

> Java quyết định gọi method nào **tại runtime**, dựa trên kiểu thực của object, không dựa trên kiểu của reference.

---

## 11. Polymorphism (đa hình)

### Định nghĩa
**Polymorphism** = "nhiều hình thái" (many forms).

Một biến kiểu Animal có thể trỏ tới object thuộc nhiều loại khác nhau: Animal, Dog, Fish, Wolf...

```java
Animal a1 = new Animal("generic", "huge", 400);
Animal a2 = new Dog("Mutt", 50);
Animal a3 = new Fish("Goldfish", 0.25, 2, 3);

// Cùng gọi method, nhưng kết quả khác nhau tùy loại object
doAnimalStuff(a1, "slow");   // Generic animal makes some kind of noise
doAnimalStuff(a2, "fast");   // Woof!, dog runs...
doAnimalStuff(a3, "fast");   // muscles moving, backfin moving
```

### 2 Lợi ích chính

**1. Code đơn giản hơn:**
- Viết code 1 lần dùng kiểu cha → áp dụng cho mọi kiểu con.
- Method `doAnimalStuff()` không cần biết về `Dog` hay `Fish`.

**2. Dễ mở rộng (code extensibility):**
- Thêm class `Fish`, `Wolf`, `Bird`... mà KHÔNG sửa method `doAnimalStuff()`.
- Java tự quyết định method nào được gọi tại runtime.

> Đây là một trong **4 trụ cột của OOP**: Encapsulation, **Inheritance**, **Polymorphism**, Abstraction.

---

## 12. Mọi class đều ngầm kế thừa từ Object

Trong Java, **mọi class** (kể cả class bạn tự viết) đều **ngầm kế thừa** từ một class có sẵn của Java: **`java.lang.Object`**.

Đó là lý do mọi object đều có sẵn các method như:
- `toString()`
- `equals(Object o)`
- `hashCode()`
- `getClass()`

```java
class MyClass { }
// Tương đương với:
class MyClass extends Object { }
```

> Sẽ có video riêng nói chi tiết về class Object.

---

## ✅ Tổng kết — Những điều cốt lõi cần nhớ

1. **Inheritance** = tái sử dụng code qua quan hệ cha-con (`extends`).
2. **Một class chỉ được `extends` 1 class duy nhất.**
3. **`super()`** gọi constructor cha — phải là dòng đầu của constructor.
4. **`super.method()`** gọi method cha — khác hoàn toàn `super()`.
5. **`this()` và `super()`** không thể dùng cùng nhau trong 1 constructor.
6. **Method overriding** = ghi đè method với cùng chữ ký, dùng `@Override`.
7. **`protected`** = cho class con và class cùng package truy cập.
8. Java lookup từ subclass lên — quyết định method nào được gọi **tại runtime**.
9. **Polymorphism** cho phép code làm việc với super class mà vẫn xử lý đúng cho mọi sub class.
10. **Mọi class đều ngầm extends Object.**

---

## ⚠️ Lỗi tư duy thường gặp

| Sai lầm | Thực tế |
|---------|---------|
| "Class con kế thừa được cả `private` field của cha" | KHÔNG — `private` field chỉ class chứa nó mới dùng được. Class con dùng được chỉ khi field là `protected` hoặc `public` |
| "`super()` và `super.x()` là một" | KHÁC NHAU — `super()` gọi constructor, `super.x()` gọi method/field |
| "Có thể `extends` nhiều class cùng lúc" | KHÔNG — chỉ 1. Nhiều kế thừa dùng `interface` (sẽ học sau) |
| "Override = overload" | KHÁC — Override (ghi đè ở class con, chữ ký giống); Overload (cùng tên, khác tham số ở cùng class) |
| "`@Override` là bắt buộc" | KHÔNG — chỉ khuyến nghị, nhưng nên dùng để tránh bug |
| "Java gọi method dựa trên kiểu của reference" | SAI — gọi dựa trên **kiểu thực của object** tại runtime |
| "Có thể đặt code trước `super(...)` trong constructor" | KHÔNG — `super(...)` phải là dòng đầu tiên |

---

## 🔗 Liên kết với các ghi chú khác

- **[Class, Object, Instance & Reference](./java_class_object_reference_notes.md)** — nền tảng
- **[Static vs Instance Variables](./java_static_vs_instance_variables.md)**
- **[Static vs Instance Methods](./java_static_vs_instance_methods.md)**
- *Sắp có:* Class `Object`, POJO & Record
- *Sắp có:* Polymorphism chi tiết, Abstract class, Interface
