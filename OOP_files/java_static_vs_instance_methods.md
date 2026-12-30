# Static Methods vs Instance Methods trong Java

> Ghi chú phân biệt 2 loại method trong class: **static method** (thuộc class) và **instance method** (thuộc object).

---

## 🔑 So sánh nhanh

| Đặc điểm | Static Method | Instance Method |
|----------|---------------|-----------------|
| Khai báo | Có từ khóa `static` | KHÔNG có `static` |
| Thuộc về | **Class** | **Instance** (object cụ thể) |
| Cần tạo instance để gọi? | KHÔNG | CÓ — phải `new` trước |
| Dùng `this` được? | KHÔNG | CÓ |
| Truy cập instance variable/method trực tiếp? | KHÔNG | CÓ |
| Truy cập static variable/method trực tiếp? | CÓ (nếu cùng class) | CÓ |
| Cách gọi | `ClassName.methodName()` | `reference.methodName()` |

---

## 📌 Static Method (method tĩnh)

### Đặc điểm chính
- Khai báo bằng modifier `static`.
- **KHÔNG thể** truy cập instance method/variable trực tiếp.
- **KHÔNG dùng được** từ khóa `this` (vì `this` đại diện cho instance hiện tại, mà static method không gắn với instance nào).
- Thường dùng cho các thao tác **không cần dữ liệu từ instance**.
- Không cần tạo instance vẫn gọi được.

### Cách gọi
```java
// Cách 1: Qua tên class (rõ ràng nhất)
Calculator.printSum(5, 10);

// Cách 2: Nếu method static ở cùng class với chỗ gọi, có thể bỏ tên class
printHello();
```

### Quy tắc nhận biết
> Nếu method **không sử dụng** instance variable nào → nên khai báo là `static`.

### Ví dụ kinh điển
- Method `main` luôn là static → JVM gọi nó khi khởi động ứng dụng mà chưa có instance nào.

---

## 💻 Ví dụ Static Method

```java
class Calculator {
    public static void printSum(int a, int b) {
        System.out.println(a + b);
    }
}
```

```java
public class Main {
    public static void main(String[] args) {
        Calculator.printSum(5, 10);  // Gọi qua tên class
        printHello();                // Cùng class → bỏ tên class
    }

    public static void printHello() {
        System.out.println("Hello!");
    }
}
```

---

## 📌 Instance Method (method thực thể)

### Đặc điểm chính
- KHÔNG dùng từ khóa `static`.
- **Thuộc về instance cụ thể** của class.
- Phải **tạo instance trước** (dùng `new`) thì mới gọi được.
- Có thể truy cập **trực tiếp** instance variable và instance method khác.
- Có thể truy cập **trực tiếp** static variable và static method (nếu cùng class).
- "Trực tiếp" = không cần viết `this.` hay `ClassName.` trước (nhưng vẫn viết được nếu muốn rõ ràng).

---

## 💻 Ví dụ Instance Method

```java
class Dog {
    public void bark() {        // KHÔNG có static
        System.out.println("Woof!");
    }
}
```

```java
public class Main {
    public static void main(String[] args) {
        Dog rex = new Dog();    // Phải tạo instance trước
        rex.bark();             // Gọi qua reference
    }
}
```

---

## 🧠 Khi nào dùng cái nào?

```
Bạn đang viết method mới — hỏi:

  ┌─ Method này có dùng instance variable
  │   (field) hoặc instance method của object không?
  │
  ├── CÓ  ──► INSTANCE METHOD
  │
  └── KHÔNG ──► STATIC METHOD
```

> **Thực tế:** instance method được tạo nhiều hơn static method.
> **Nhưng:** nếu method không động tới field nào → cứ static cho gọn.

---

## ✅ Những điều cần ghi nhớ

1. **Static method** thuộc **class** → gọi mà không cần object.
2. **Instance method** thuộc **object** → phải `new` mới gọi được.
3. Static method **không dùng được** `this`, **không truy cập** instance member trực tiếp.
4. Instance method truy cập được **cả** instance member **lẫn** static member.
5. Gọi static method qua **tên class** giúp code rõ ràng hơn.
6. Method `main` là static vì JVM cần gọi nó khi chưa có instance nào.
7. **Quy tắc vàng:** không dùng field/instance method → cân nhắc làm static.

---

## ⚠️ Lỗi tư duy thường gặp

| Sai lầm | Thực tế |
|---------|---------|
| "Static method nhanh hơn, cứ dùng cho mọi thứ" | SAI — chỉ dùng khi method không phụ thuộc state của object |
| "Static method có thể gọi instance method trong cùng class" | SAI — phải có reference tới một instance mới gọi được |
| "Trong static method, `this` trỏ tới class" | SAI — `this` không tồn tại trong static context |
| "Instance method không gọi được static method" | SAI — gọi được bình thường |
| "Phải tạo instance mới gọi được static method" | KHÔNG cần — gọi trực tiếp qua tên class |

---

## 🔗 Liên kết với các ghi chú khác

- **[Class, Object, Instance & Reference](./java_class_object_reference_notes.md)** — hiểu sự khác biệt giữa class và instance
- **[Static Variables vs Instance Variables](./java_static_vs_instance_variables.md)** — tương tự về biến, nguyên lý giống method
