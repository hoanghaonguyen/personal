# Static Variables vs Instance Variables trong Java

> Ghi chú phân biệt 2 loại biến trong class: **biến static** (dùng chung) và **biến instance** (riêng từng đối tượng).

---

## 🔑 So sánh nhanh

| Đặc điểm | Static Variable | Instance Variable |
|----------|-----------------|-------------------|
| Khai báo | Có từ khóa `static` | KHÔNG có `static` |
| Tên gọi khác | Static member variable | Field, member variable |
| Thuộc về | **Class** | **Từng instance** (object) |
| Bộ nhớ | 1 bản duy nhất, chia sẻ giữa mọi instance | Mỗi instance có 1 bản riêng |
| Giá trị | Mọi instance thấy cùng 1 giá trị | Mỗi instance có thể có giá trị khác nhau |
| Cần instance để truy cập? | KHÔNG | CÓ |
| Cách truy cập tốt nhất | Qua **tên Class** (`Dog.name`) | Qua **reference** (`rex.name`) |

---

## 📌 Static Variable (biến tĩnh)

### Đặc điểm chính
- Khai báo bằng từ khóa `static`.
- **Mọi instance của class chia sẻ chung một biến static.**
- Nếu một instance thay đổi giá trị → tất cả instance khác đều "nhìn thấy" thay đổi đó.
- Không cần tạo instance vẫn truy cập được giá trị của nó.

### Best practice
- **Nên truy cập bằng tên Class** (ví dụ: `Dog.count`), KHÔNG nên qua reference (`rex.count`).
- Điều này làm rõ rằng biến gắn với class, không gắn với instance cụ thể.

### Khi nào dùng static?
Không dùng thường xuyên, nhưng hữu ích trong các trường hợp:
- Đếm số lượng (counters) — ví dụ: đếm tổng số object đã tạo.
- Sinh ID duy nhất (unique IDs).
- Lưu hằng số không đổi (ví dụ: `PI`).
- Quản lý tài nguyên dùng chung: file log, database connection, input/output stream...

---

## ⚠️ Ví dụ dùng static SAI cách

```java
class Dog {
    static String name;   // ❌ Đây nên là instance variable!

    public Dog(String name) {
        this.name = name;
    }

    public void printName() {
        System.out.println(name);
    }
}
```

```java
public static void main(String[] args) {
    Dog rex = new Dog("Rex");
    Dog fluffy = new Dog("Fluffy");

    rex.printName();    // In ra: "Fluffy"  ⚠️
    fluffy.printName(); // In ra: "Fluffy"
}
```

### Vì sao cả hai đều in "Fluffy"?
- Vì `name` là **static** → chỉ có **1 biến duy nhất** được chia sẻ.
- Khi `new Dog("Rex")` chạy → biến static `name = "Rex"`.
- Khi `new Dog("Fluffy")` chạy → biến static `name` bị **ghi đè** thành `"Fluffy"`.
- Cả hai object truy cập cùng 1 biến → đều thấy `"Fluffy"`.

> **Lưu ý logic:** Không nên nói "cả 2 con chó cùng tên Fluffy" vì thực ra **chỉ có 1 biến name duy nhất**, không phải 2 con cùng tên.

---

## 📌 Instance Variable (biến thực thể)

### Đặc điểm chính
- KHÔNG dùng từ khóa `static`.
- Thuộc về **từng instance cụ thể** của class.
- Mỗi instance có **bản copy riêng** của biến.
- Đại diện cho **trạng thái (state)** của một instance cụ thể.

---

## ✅ Ví dụ dùng instance variable ĐÚNG cách

```java
class Dog {
    String name;   // ✅ Instance variable — mỗi con chó có name riêng

    public Dog(String name) {
        this.name = name;
    }

    public void printName() {
        System.out.println(name);
    }
}
```

```java
public static void main(String[] args) {
    Dog rex = new Dog("Rex");
    Dog fluffy = new Dog("Fluffy");

    rex.printName();    // In ra: "Rex"     ✅
    fluffy.printName(); // In ra: "Fluffy"  ✅
}
```

### Vì sao đúng?
- Mỗi object `Dog` có vùng nhớ riêng cho `name`.
- `rex.name = "Rex"` không ảnh hưởng tới `fluffy.name`.

---

## 🧠 Tư duy chọn dùng

```
Hỏi: Dữ liệu này thuộc về RIÊNG một object, hay CHUNG cho cả class?

┌─ Riêng từng object (tên, tuổi, màu sắc, số dư tài khoản...)
│   → Dùng INSTANCE VARIABLE
│
└─ Chung cho cả class (đếm số object, ID counter, hằng số, tài nguyên dùng chung...)
    → Dùng STATIC VARIABLE
```

---

## ✅ Những điều cần ghi nhớ

1. **Static** = gắn với **class** → chỉ có 1 bản, dùng chung.
2. **Instance** = gắn với **object** → mỗi object có bản riêng.
3. Thay đổi biến static từ 1 chỗ → ảnh hưởng tới **toàn bộ** instance.
4. Truy cập biến static **nên** dùng tên class (`ClassName.varName`), không qua reference.
5. Biến static **không cần** tạo instance vẫn dùng được.
6. **Phần lớn trường hợp** nên dùng instance variable; static chỉ dùng khi thật sự cần chia sẻ.
7. Dùng static sai chỗ → gây bug khó hiểu (như ví dụ `Dog` ở trên).

---

## ⚠️ Lỗi tư duy thường gặp

| Sai lầm | Thực tế |
|---------|---------|
| "`static` để tiết kiệm bộ nhớ vì chỉ tạo 1 lần" | Đúng kỹ thuật nhưng SAI mục đích — chỉ dùng static khi dữ liệu thực sự cần chia sẻ |
| "Mỗi object có giá trị static riêng" | SAI — chỉ có 1 biến duy nhất cho cả class |
| "Phải tạo object mới gọi được biến static" | KHÔNG — gọi trực tiếp qua tên class |
| "Constructor chạy 2 lần thì static cũng có 2 bản" | SAI — constructor chỉ **ghi đè** lên biến static duy nhất |
