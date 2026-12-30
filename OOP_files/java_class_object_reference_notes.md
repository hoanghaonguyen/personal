# Class, Object, Instance & Reference trong Java

> Ghi chú tổng hợp về 4 khái niệm cơ bản nhưng dễ nhầm lẫn trong lập trình Java.

---

## 🏠 Phép so sánh với việc xây nhà

| Khái niệm Java | Tương đương ngoài đời |
|----------------|------------------------|
| **Class** | Bản thiết kế (blueprint) của ngôi nhà |
| **Object / Instance** | Ngôi nhà thực được xây từ bản thiết kế |
| **Reference** | Mảnh giấy ghi địa chỉ của ngôi nhà |

**Ý tưởng cốt lõi:**
- Một bản thiết kế (class) → có thể xây nhiều ngôi nhà (object).
- Một ngôi nhà → có thể có nhiều mảnh giấy ghi địa chỉ (reference) cùng trỏ tới.
- Sao chép mảnh giấy địa chỉ ≠ xây thêm nhà mới.

---

## 📌 Định nghĩa từng khái niệm

### Class
- Là **khuôn mẫu / bản thiết kế**, định nghĩa các thuộc tính (field) và hành vi (method).
- Bản thân class không phải là dữ liệu — nó chỉ mô tả "trông thế nào".

### Object / Instance
- Là **thực thể cụ thể** được tạo ra từ class, tồn tại trong bộ nhớ (memory).
- Tạo bằng từ khóa `new`.
- **Object và Instance là 2 từ có nghĩa giống nhau**, có thể dùng thay thế cho nhau.

### Reference
- Là **biến trỏ tới object** trong bộ nhớ.
- Trong Java, bạn **KHÔNG bao giờ** truy cập object trực tiếp — mọi thao tác đều thông qua reference.
- Có thể truyền reference làm tham số cho method và constructor.
- Có thể có nhiều reference cùng trỏ tới **một** object.

---

## 💻 Ví dụ code minh họa

### Class House

```java
class House {
    String color;

    public House(String color) {
        this.color = color;
    }

    public void setColor(String color) {
        this.color = color;
    }
}
```

### Trong hàm main — chạy từng bước

```java
// Bước 1: Tạo object màu xanh dương
House blueHouse = new House("blue");
// → 1 object, 1 reference (blueHouse)

// Bước 2: Tạo thêm reference trỏ tới CÙNG object
House anotherHouse = blueHouse;
// → vẫn 1 object, nhưng giờ có 2 reference cùng trỏ vào nó

System.out.println(blueHouse.color);    // "blue"
System.out.println(anotherHouse.color); // "blue"

// Bước 3: Đổi màu thông qua reference anotherHouse
anotherHouse.setColor("yellow");

// Vì cả 2 reference trỏ tới cùng 1 object → cả 2 đều thấy màu mới
System.out.println(blueHouse.color);    // "yellow"
System.out.println(anotherHouse.color); // "yellow"

// Bước 4: Tạo object MỚI hoàn toàn
House greenHouse = new House("green");
// → giờ có 2 object trong bộ nhớ, 3 reference (blueHouse, anotherHouse, greenHouse)

// Bước 5: Gán lại anotherHouse → trỏ tới object xanh lá
anotherHouse = greenHouse;
// blueHouse → trỏ object màu vàng (cũ)
// anotherHouse + greenHouse → cùng trỏ object màu xanh lá

System.out.println(blueHouse.color);    // "yellow"
System.out.println(anotherHouse.color); // "green"
System.out.println(greenHouse.color);   // "green"
```

### Sơ đồ trạng thái cuối cùng

```
blueHouse  ──────► [ Object: yellow ]

anotherHouse ──┐
               ├──► [ Object: green ]
greenHouse  ───┘
```

---

## 🗑️ Garbage Collection

```java
new House("red");                       // (1) Object không có reference
House myHouse = new House("beige");     // (2) Object có reference myHouse
new House("red");                       // (3) Object khác cũng không có reference
```

- Có **3 object** được tạo, nhưng chỉ có **2 reference** không hợp lệ — thực ra chỉ có **1 reference** (`myHouse`).
- Các object ở dòng (1) và (3) **không thể truy cập được** vì không có reference nào trỏ tới chúng.
- Java có cơ chế tự động gọi là **Garbage Collector** sẽ phát hiện và xóa các object "mồ côi" này khỏi bộ nhớ.
- Object như vậy được gọi là **"eligible for garbage collection"**.

---

## ✅ Những điều cần ghi nhớ

1. **Class** là khuôn mẫu, **Object/Instance** là thực thể được tạo từ khuôn mẫu đó.
2. **Reference** là cách **duy nhất** để giao tiếp với object trong Java.
3. Nhiều reference có thể cùng trỏ tới một object → thay đổi qua reference này thì các reference khác cũng "nhìn thấy" thay đổi.
4. Khi gán `ref2 = ref1`, ta **sao chép địa chỉ**, KHÔNG sao chép object.
5. Khi gán `ref = new X(...)` lần nữa, reference cũ bị "dereferenced" — nó trỏ sang object khác, object cũ có thể bị garbage collect nếu không còn reference nào khác.
6. Object không có reference → bị Garbage Collector dọn dẹp tự động.
7. **99% trường hợp** ta nên gán object mới cho một biến (reference) để còn dùng được sau này.

---

## ⚠️ Lỗi tư duy thường gặp

| Sai lầm | Thực tế |
|---------|---------|
| "`House a = b;` tạo nhà mới" | KHÔNG — chỉ tạo thêm 1 reference trỏ cùng nhà |
| "Đổi `a.color` không ảnh hưởng `b`" | SAI nếu `a` và `b` cùng trỏ 1 object — cả 2 đều đổi |
| "Object và Instance khác nhau" | Giống nhau, dùng thay thế được |
| "Có thể dùng object mà không cần reference" | KHÔNG — Java luôn truy cập object qua reference |
