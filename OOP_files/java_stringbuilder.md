# StringBuilder trong Java

> Class `StringBuilder` là phiên bản **mutable** (có thể thay đổi) của `String`. Dùng khi cần xây dựng/chỉnh sửa chuỗi nhiều lần một cách hiệu quả.

---

## ⭐ Khác biệt cốt lõi: String vs StringBuilder

| Đặc điểm | `String` | `StringBuilder` |
|----------|---------|------------------|
| **Mutability** | **Immutable** (bất biến) | **Mutable** (thay đổi được) |
| Mỗi thao tác | Tạo **object mới** | Sửa trực tiếp **object cũ** |
| Cần gán lại kết quả? | **CÓ** (bắt buộc) | **KHÔNG** (object tự cập nhật) |
| Method chaining trả về | Object **MỚI** | **CÙNG object** (self-reference) |
| Hiệu suất nối nhiều chuỗi | **Kém** | **Tốt** |
| Khởi tạo bằng literal | `String s = "abc"` | `new StringBuilder("abc")` ❌ không `= "abc"` |
| Có `equals()` cho nội dung | ✅ | ❌ (so sánh reference) |

> 💡 **Khi nào dùng StringBuilder?** Khi xây/sửa chuỗi nhiều lần — đặc biệt trong **loop** hoặc xử lý động.

---

## 📌 4 cách khởi tạo StringBuilder

```java
// 1. Truyền String
StringBuilder sb1 = new StringBuilder("Hello World");

// 2. Không tham số → capacity mặc định = 16
StringBuilder sb2 = new StringBuilder();

// 3. Truyền số → capacity ban đầu = số đó (không có ký tự)
StringBuilder sb3 = new StringBuilder(32);

// 4. Truyền CharSequence khác (vd: StringBuilder khác)
StringBuilder sb4 = new StringBuilder(sb1);
```

### ⚠️ KHÔNG được gán literal trực tiếp

```java
StringBuilder sb = "Hello";              // ❌ Compile error
StringBuilder sb = new StringBuilder("Hello");  // ✅
```

---

## 🔍 Minh hoạ tính mutable

### Với String — phải gán lại
```java
String s = "Hello World";
s.concat(" and Goodbye");                // Tạo String mới, nhưng KHÔNG gán → mất luôn
System.out.println(s);                   // "Hello World" (không đổi!)

s = s.concat(" and Goodbye");            // ✅ Gán lại → giữ kết quả
System.out.println(s);                   // "Hello World and Goodbye"
```

### Với StringBuilder — tự cập nhật
```java
StringBuilder sb = new StringBuilder("Hello World");
sb.append(" and Goodbye");               // ✅ KHÔNG cần gán lại
System.out.println(sb);                  // "Hello World and Goodbye"
```

---

## 🎯 Sơ đồ bộ nhớ

### String.concat() — tạo object mới
```
Trước:  helloWorld ──► [ "Hello World" ]

Sau s.concat("xyz") (không gán):
        helloWorld ──► [ "Hello World" ]      (không đổi)
                       [ "Hello Worldxyz" ]   (object mới — mồ côi, sẽ bị GC)
```

### StringBuilder.append() — sửa object cũ
```
Trước:  helloWorldBuilder ──► [ "Hello World" ]

Sau sb.append("xyz"):
        helloWorldBuilder ──► [ "Hello Worldxyz" ]   (cùng object, nội dung thay đổi)
```

> 💡 Đây là lý do tại sao **với StringBuilder không cần gán lại kết quả**.

---

## 📏 Capacity (sức chứa) — khái niệm quan trọng

### Định nghĩa
- **Capacity** = số ký tự StringBuilder có thể chứa **trước khi phải xin thêm bộ nhớ**.
- **Length** = số ký tự thực tế đang có.
- `capacity >= length` luôn đúng.

### Default capacity
| Constructor | Capacity ban đầu |
|-------------|------------------|
| `new StringBuilder()` | **16** |
| `new StringBuilder(int n)` | **n** |
| `new StringBuilder(String s)` | `s.length() + 16` |

### Capacity tự động tăng

Khi vượt capacity → JVM tự cấp phát vùng nhớ lớn hơn và **copy** dữ liệu cũ sang. Đây là thao tác **tốn kém**.

```java
StringBuilder sb = new StringBuilder();              // capacity = 16, length = 0
sb.append("A".repeat(17));                           // 17 ký tự
System.out.println(sb.length());                     // 17
System.out.println(sb.capacity());                   // 34  (đã tự nhân lên)
```

```java
StringBuilder sb2 = new StringBuilder(32);           // capacity = 32, length = 0
sb2.append("A".repeat(17));                          // 17 ký tự — vẫn nằm trong 32
System.out.println(sb2.capacity());                  // 32  (chưa cần tăng)
```

### 💡 Best practice
> Nếu biết trước sẽ chứa nhiều ký tự → **truyền capacity ban đầu lớn** để tránh nhiều lần realloc + copy.

```java
// Tốt khi biết sẽ có khoảng 1000 ký tự
StringBuilder sb = new StringBuilder(1024);
```

---

## 🛠️ Các method quan trọng của StringBuilder

### Method giống String
- `length()` — số ký tự thực tế
- `charAt(i)`, `indexOf(...)`, `substring(...)`, `toString()`...

### Method đặc trưng của StringBuilder

| Method | Mục đích |
|--------|----------|
| `append(...)` | Thêm vào cuối (tương đương `concat`) |
| `insert(offset, ...)` | Chèn vào vị trí `offset` |
| `delete(start, end)` | Xoá đoạn `[start, end)` |
| `deleteCharAt(index)` | Xoá 1 ký tự ở vị trí `index` |
| `replace(start, end, str)` | Thay đoạn `[start, end)` bằng `str` |
| `reverse()` | Đảo ngược chuỗi |
| `setLength(n)` | Cắt hoặc kéo dài chuỗi (dùng `\u0000` để pad) |
| `capacity()` | Sức chứa hiện tại |
| `ensureCapacity(n)` | Đảm bảo capacity tối thiểu |

---

## 💻 Ví dụ chi tiết các method

### `append()` — nối vào cuối
```java
StringBuilder sb = new StringBuilder("Hello");
sb.append(" ").append("World").append("!");
System.out.println(sb);                              // "Hello World!"
```

### `insert(offset, ...)` — chèn vào vị trí
```java
StringBuilder sb = new StringBuilder("Hello World");
sb.insert(5, ",");                                   // "Hello, World"
sb.insert(0, ">> ");                                 // ">> Hello, World"
```

### `delete(start, end)` & `deleteCharAt(index)`
```java
StringBuilder sb = new StringBuilder("Hello World");
sb.delete(5, 11);                                    // "Hello"
                                                     // (xoá từ vị trí 5 đến trước 11)

StringBuilder sb2 = new StringBuilder("Hello");
sb2.deleteCharAt(0);                                 // "ello"
```

### `replace(start, end, str)` — khác String.replace!
```java
StringBuilder sb = new StringBuilder("Hello World");
sb.replace(6, 11, "Java");                           // "Hello Java"
//          ^^^^^ "World" bị thay
```

> ⚠️ **Khác `String.replace`!**
> - `String.replace(oldStr, newStr)` — thay theo nội dung.
> - `StringBuilder.replace(start, end, newStr)` — thay theo **vị trí**.

### `reverse()` & `setLength()`
```java
StringBuilder sb = new StringBuilder("Goodbye");
sb.reverse();                                        // "eybdooG"
sb.setLength(3);                                     // "eyb"  (cắt còn 3 ký tự)

// setLength với số lớn hơn → pad bằng \u0000 (null char)
sb.setLength(5);                                     // "eyb\u0000\u0000"
```

### Method chaining (tự nhiên hơn String)
```java
String result = new StringBuilder("Hello")
    .append(", ")
    .append("World")
    .insert(0, ">> ")
    .reverse()
    .toString();
```

> 💡 Mọi method "mutator" của StringBuilder đều **trả về chính nó** (self-reference) → chain được dễ dàng.

---

## ⚖️ Khi nào dùng `String`, khi nào dùng `StringBuilder`?

### Dùng `String` khi:
- Giá trị **không/ít thay đổi**.
- Khởi tạo từ literal đơn giản.
- Cần truyền qua API yêu cầu String.
- Cần `equals()` so sánh nội dung.

### Dùng `StringBuilder` khi:
- **Nối/sửa chuỗi nhiều lần**, đặc biệt trong **vòng lặp**.
- Cần tạo chuỗi dài từ nhiều phần.
- Quan tâm đến **hiệu suất**.

### Ví dụ minh hoạ
```java
// ❌ KHÔNG NÊN — tạo N String mới trong loop
String result = "";
for (int i = 0; i < 1000; i++) {
    result += i + ", ";              // mỗi lần = 1 String mới
}

// ✅ NÊN — chỉ 1 StringBuilder, tự lớn lên
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.append(i).append(", ");
}
String result = sb.toString();
```

> ⚠️ Với 1000 lần lặp, cách đầu tạo ~1000 String objects → ảnh hưởng GC và hiệu suất rõ rệt.

---

## ⚠️ Một số gotcha

### 1. `equals()` của StringBuilder so sánh REFERENCE
```java
StringBuilder a = new StringBuilder("hi");
StringBuilder b = new StringBuilder("hi");

a.equals(b);                  // false! (so sánh reference, không phải nội dung)
a.toString().equals(b.toString());  // true ✅
```

> 💡 Đây là lý do `String` có method `contentEquals()` — nó so sánh nội dung **cả với StringBuilder**.

### 2. StringBuilder không phải là String
```java
StringBuilder sb = new StringBuilder("hi");
String s = sb;                // ❌ Compile error
String s = sb.toString();     // ✅
```

### 3. `StringBuilder` KHÔNG thread-safe
- Nếu cần thread-safe → dùng **`StringBuffer`** (cùng API nhưng có `synchronized`).
- Trong code 1 luồng → `StringBuilder` nhanh hơn `StringBuffer`.

---

## ✅ Tổng kết — Những điều cốt lõi

1. **String immutable, StringBuilder mutable.**
2. Method của StringBuilder **không cần gán lại** vì sửa cùng object.
3. **4 constructor**: String, no-arg (capacity 16), int (capacity), CharSequence.
4. **Capacity ≥ Length** — capacity tự tăng khi cần (tốn kém vì copy).
5. Truyền capacity lớn khi biết trước số ký tự → tránh nhiều lần realloc.
6. Method chaining của StringBuilder **tự nhiên hơn** String vì cùng object.
7. `StringBuilder.replace(start, end, str)` dùng **vị trí**, khác `String.replace(old, new)` dùng **nội dung**.
8. **`equals()` của StringBuilder so sánh reference** — không phải nội dung.
9. Dùng StringBuilder thay String trong **loop** hoặc khi nối nhiều phần.
10. Nếu cần thread-safety → dùng `StringBuffer`.

---

## ⚠️ Lỗi thường gặp

| Sai lầm | Thực tế |
|---------|---------|
| `StringBuilder sb = "hello"` | KHÔNG — phải `new StringBuilder("hello")` |
| `sb.equals(otherSb)` so sánh nội dung | KHÔNG — so sánh reference; phải dùng `toString().equals(...)` |
| `sb.append(x)` cần gán lại | KHÔNG cần — object tự cập nhật |
| `StringBuilder.replace(old, new)` thay theo nội dung | SAI — thay theo vị trí: `replace(start, end, str)` |
| `String result = sb` | KHÔNG — phải `sb.toString()` |
| `StringBuilder` thread-safe | KHÔNG — dùng `StringBuffer` nếu cần đa luồng |
| Trong loop dùng `+` vẫn ổn | Với loop lớn → kém hiệu suất, nên dùng StringBuilder |

---

## 🔗 Liên kết các ghi chú khác

- **[String Inspection & Comparison](./java_string_inspection_and_comparison.md)**
- **[String Manipulation Methods](./java_string_manipulation.md)** — bộ ba với file này
- *Liên quan:* `StringBuffer` (thread-safe variant), `CharSequence` interface

---

## 📝 Cheat sheet StringBuilder

```java
// Khởi tạo
new StringBuilder()              // capacity 16
new StringBuilder("text")        // capacity = length + 16
new StringBuilder(32)            // capacity 32, length 0
new StringBuilder(otherSb)       // copy

// Thông tin
sb.length()                      // số ký tự thực
sb.capacity()                    // sức chứa hiện tại
sb.charAt(i)
sb.indexOf(str)
sb.toString()                    // chuyển thành String

// Thêm/sửa/xoá
sb.append(...)                   // thêm cuối
sb.insert(pos, ...)              // chèn
sb.delete(start, end)            // xoá đoạn [start, end)
sb.deleteCharAt(i)               // xoá 1 ký tự
sb.replace(start, end, str)      // thay đoạn theo vị trí
sb.reverse()                     // đảo ngược
sb.setLength(n)                  // cắt/kéo dài

// Quản lý capacity
sb.ensureCapacity(n)
sb.trimToSize()                  // thu nhỏ về vừa đủ length
```
