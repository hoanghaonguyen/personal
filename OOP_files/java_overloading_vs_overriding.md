# Method Overloading vs Method Overriding trong Java

> Ghi chú phân biệt 2 khái niệm dễ nhầm nhất trong OOP: **overloading** (cùng tên, khác tham số) và **overriding** (ghi đè method từ cha).

---

## 🔑 So sánh tổng quan

| Đặc điểm | Overloading (nạp chồng) | Overriding (ghi đè) |
|----------|-------------------------|----------------------|
| **Mục đích** | Tái sử dụng **tên method** | Tái sử dụng & thay đổi **hành vi** |
| **Quan hệ class** | Thường trong **1 class** | Bắt buộc giữa **cha–con** (quan hệ "IS-A") |
| **Tên method** | Giống nhau | Giống nhau |
| **Tham số** | **PHẢI khác** (số lượng hoặc kiểu) | **PHẢI giống hệt** |
| **Kiểu trả về** | Có thể khác | Phải giống hoặc là **covariant** |
| **Access modifier** | Có thể khác | Không được **thấp hơn** (ít quyền hơn) cha |
| **Static method** | Có thể overload | **KHÔNG thể** override |
| **Quyết định method nào được gọi** | Tại **compile time** | Tại **runtime** |
| **Tên khác** | Compile-time polymorphism | Runtime polymorphism / Dynamic dispatch |

---

## 📌 Phần 1 — Method Overloading

### Định nghĩa
Cung cấp **nhiều method cùng tên** trong cùng một class, nhưng với **tham số khác nhau**.

### Lợi ích
- Giảm code trùng lặp.
- Không phải nhớ nhiều tên method cho cùng một hành động.
- Code đọc tự nhiên hơn.

### Ví dụ

```java
class Dog {
    public void bark() {
        System.out.println("Woof!");
    }

    public void bark(int times) {              // Overload — thêm tham số
        for (int i = 0; i < times; i++) {
            System.out.println("Woof!");
        }
    }

    public void bark(String sound) {           // Overload — khác kiểu tham số
        System.out.println(sound);
    }
}
```

```java
Dog d = new Dog();
d.bark();           // Gọi version 1
d.bark(3);          // Gọi version 2
d.bark("Grrr!");    // Gọi version 3
```

### Quy tắc của Overloading

**Bắt buộc:**
1. **Cùng tên method.**
2. **Khác tham số** — khác số lượng, hoặc khác kiểu, hoặc khác thứ tự.

**Có thể (không bắt buộc):**
3. Khác kiểu trả về.
4. Khác access modifier (`public`, `private`...).
5. Throw exception khác nhau.

> ⚠️ **CHỈ khác kiểu trả về không đủ** để được coi là overloading. Tham số phải khác.

### Có thể overload ở đâu?
- **Static method** ✅
- **Instance method** ✅
- **Class con** (overload method kế thừa từ cha) ✅

```java
class Animal {
    public void eat() { }
}

class Dog extends Animal {
    public void eat(String food) { }    // ✅ Overload method eat() từ Animal
}
```

### Compile-time polymorphism
Java compiler dựa vào **tên method + danh sách tham số** lúc compile để quyết định gọi version nào. → **"compile-time polymorphism"** hay **static binding**.

---

## 📌 Phần 2 — Method Overriding

### Định nghĩa
**Định nghĩa lại** method ở **class con** với **chữ ký giống hệt** method ở class cha, để thay đổi hành vi.

> **Method signature** = tên method + số lượng và kiểu tham số (theo đúng thứ tự).

### Ví dụ

```java
class Dog {
    public void bark() {
        System.out.println("Woof!");
    }
}

class GermanShepherd extends Dog {
    @Override
    public void bark() {                    // Override — cùng tên, cùng tham số
        System.out.println("WOOF WOOF!");
    }
}
```

```java
Dog d = new GermanShepherd();
d.bark();    // In: "WOOF WOOF!" — gọi version của con, KHÔNG phải cha
```

### Quy tắc của Overriding

**Bắt buộc:**
1. **Cùng tên** và **cùng tham số** (cùng signature).
2. Kiểu trả về **giống** HOẶC là **covariant** (giải thích bên dưới).
3. Access modifier **KHÔNG được thấp hơn** cha (không được "yếu" hơn).
4. Chỉ override được **method được kế thừa**.

### KHÔNG thể override những gì?
- **Constructor** — không phải method bình thường.
- **Method `private`** — không kế thừa được.
- **Method `final`** — bị cấm override.
- **Method `static`** — gắn với class, không gắn với instance → không có ý nghĩa override (mà gọi là "hiding").

### Annotation `@Override`
```java
@Override
public void bark() { ... }
```
- **Không bắt buộc** nhưng **rất nên dùng**.
- Compiler sẽ báo lỗi nếu method không thực sự override → tránh bug khi viết nhầm tên hoặc tham số.

### Runtime polymorphism / Dynamic dispatch
JVM quyết định gọi method nào **tại runtime** dựa vào **kiểu thực** của object — không phải kiểu của reference.

```java
Animal a = new Dog();
a.makeNoise();     // Gọi makeNoise() của Dog (nếu Dog override),
                   // mặc dù reference khai báo kiểu Animal
```

---

## 🚨 Quy tắc access modifier khi override

| Modifier ở cha | Override ở con được phép | KHÔNG được phép |
|----------------|--------------------------|-----------------|
| `public` | `public` | `protected`, default, `private` |
| `protected` | `protected`, `public` | default, `private` |
| default (package-private) | default, `protected`, `public` | `private` |
| `private` | (không kế thừa được — không override được) | — |

> **Quy tắc nhớ:** override **không được thu hẹp quyền** (no "weaker access privileges"), nhưng có thể **mở rộng quyền** (more visible).

---

## 🧬 Covariant Return Type (kiểu trả về tương thích)

### Định nghĩa
Method override **được phép trả về** kiểu là **subclass** của kiểu trả về ở method cha.

### Ví dụ
```java
class Object {
    protected Object clone() throws CloneNotSupportedException {
        return super.clone();
    }
}

class Person {
    @Override
    public Person clone() throws CloneNotSupportedException {   // Trả về Person, không phải Object
        return (Person) super.clone();
    }
}
```

**Vì sao hợp lệ?**
- Method `clone()` của `Object` trả về `Object`.
- `Person` là một loại `Object` (kế thừa từ Object).
- Trả về `Person` thay vì `Object` vẫn thoả mãn hợp đồng — vì caller mong nhận `Object`, mà `Person` LÀ một `Object`.

### Lợi ích
- Caller không cần `cast` lại kết quả.
- Code rõ ràng và type-safe hơn.

> ⚠️ Thuật ngữ "covariant" rộng hơn "subclass" — bao gồm cả interface và generic types. Sẽ học sau.

---

## 📊 Bảng so sánh chi tiết

| Tiêu chí | Overloading | Overriding |
|----------|-------------|------------|
| Mục đích | Tái sử dụng tên method | Tái sử dụng & thay đổi hành vi |
| Xảy ra ở | Cùng 1 class (hoặc child overload method kế thừa) | Giữa cha–con (quan hệ IS-A) |
| Tên method | Giống | Giống |
| Tham số | **Phải khác** | **Phải giống hệt** |
| Kiểu trả về | Có thể khác | Phải giống hoặc **covariant** |
| Access modifier | Có thể khác (không bị ràng buộc) | Không thấp hơn cha |
| Throw exception | Có thể khác | Không throw exception checked rộng hơn cha |
| Static? | Overload được | KHÔNG override được |
| Final? | Overload được | KHÔNG override được |
| Quyết định lúc nào | Compile time | Runtime |
| Còn gọi là | Compile-time / Static polymorphism | Runtime / Dynamic polymorphism, Dynamic dispatch |

---

## 💡 Ví dụ trực quan — so sánh side-by-side

### Overriding (1 class extends 1 class)
```java
class Dog {
    public void bark() {
        System.out.println("Woof");
    }
}

class GermanShepherd extends Dog {
    @Override
    public void bark() {                  // SAME name, SAME parameters
        System.out.println("WOOF WOOF");
    }
}
```

### Overloading (cùng 1 class, nhiều method)
```java
class Dog {
    public void bark() {                  // SAME name
        System.out.println("Woof");
    }

    public void bark(int times) {          // SAME name, DIFFERENT parameters
        for (int i = 0; i < times; i++) System.out.println("Woof");
    }
}
```

---

## ✅ Tổng kết

1. **Overloading** = cùng tên, **khác tham số** → tái sử dụng tên method trong 1 class.
2. **Overriding** = cùng signature, **ở class con** → thay đổi hành vi của cha.
3. **`@Override`** không bắt buộc nhưng nên dùng để tránh bug.
4. **Static method** có thể overload nhưng KHÔNG override được.
5. **Constructor, `private`, `final` method** không override được.
6. Overload quyết định tại **compile time**; Override quyết định tại **runtime**.
7. **Covariant return type** cho phép method con trả về subclass của kiểu cha trả về.
8. Override **không được thu hẹp access modifier** (không yếu hơn cha).

---

## ⚠️ Lỗi tư duy thường gặp

| Sai lầm | Thực tế |
|---------|---------|
| "Khác kiểu trả về là đủ để overload" | KHÔNG — phải khác tham số |
| "Override = thêm method ở class con với tên giống cha" | Phải có **cùng signature**, không chỉ cùng tên |
| "Static method override được" | KHÔNG — gọi là "method hiding", không phải override |
| "Override có thể giảm quyền truy cập (`public` → `private`)" | KHÔNG — không được thu hẹp |
| "Override phải trả về cùng kiểu chính xác" | Có thể trả về **subclass** (covariant) |
| "`@Override` là bắt buộc" | KHÔNG bắt buộc nhưng nên dùng |
| "Constructor override được" | KHÔNG — constructor không kế thừa được |
| "Method `final` override được" | KHÔNG — `final` chính là để cấm override |
| "Overloading chỉ xảy ra trong 1 class" | Class con cũng overload được method kế thừa từ cha |

---

## 🎯 Câu hỏi tự kiểm tra

1. Đoạn code sau là overloading hay overriding?
   ```java
   class A { public void foo(int x) {} }
   class B extends A { public void foo(int x) {} }
   ```
   *Trả lời: Overriding — cùng signature, ở class con.*

2. Đoạn code sau là overloading hay overriding?
   ```java
   class A {
       public void foo(int x) {}
       public void foo(int x, int y) {}
   }
   ```
   *Trả lời: Overloading — khác số tham số trong cùng class.*

3. Đoạn code sau hợp lệ không?
   ```java
   class A { protected void foo() {} }
   class B extends A { private void foo() {} }   // ❓
   ```
   *Trả lời: KHÔNG — `private` "yếu" hơn `protected`, không được thu hẹp quyền.*

4. Hai method này có phải overload nhau không?
   ```java
   public int foo(int x) {}
   public String foo(int x) {}
   ```
   *Trả lời: KHÔNG — chỉ khác kiểu trả về, tham số y hệt → compile error.*

---

## 🔗 Liên kết với các ghi chú khác

- **[Inheritance toàn tập](./java_inheritance_complete_guide.md)** — nền tảng của overriding
- **[`this` vs `super`](./java_this_vs_super.md)** — gọi method của cha bằng `super.method()`
- **[Static vs Instance Methods](./java_static_vs_instance_methods.md)** — vì sao static không override được
- *Sắp có:* Polymorphism chi tiết
