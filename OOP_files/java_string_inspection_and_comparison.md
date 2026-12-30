# String Methods trong Java — Phần 1: Inspection & Comparison

> Ghi chú về các method của class `String` trong Java, chia thành 3 nhóm chính. File này tập trung vào **Inspection** (kiểm tra) và **Comparison** (so sánh). Phần Manipulation (biến đổi) sẽ ở file riêng.

---

## 📚 Tổng quan

### String là gì?
- **String** = chuỗi ký tự được **sắp xếp và đánh chỉ số (indexed)**.
- **Index bắt đầu từ 0**, không phải 1.
- Class `String` có **hơn 60 method**.

### Ví dụ index
```
Chuỗi:  H  e  l  l  o  ' '  W  o  r  l  d
Index:  0  1  2  3  4   5   6  7  8  9  10
        ↑                                  ↑
     First                           Last (length - 1)
```

- `length` của chuỗi này = **11**
- Index cuối cùng = **10** (= length - 1)

### 3 nhóm method chính
| Nhóm | Mục đích | Ví dụ |
|------|----------|-------|
| **Inspection** (kiểm tra) | Thông tin về chuỗi | `length()`, `isEmpty()`, `charAt()` |
| **Comparison** (so sánh) | Trả về `boolean` | `equals()`, `startsWith()` |
| **Manipulation** (biến đổi) | Tạo chuỗi mới từ chuỗi cũ | `substring()`, `replace()`, `toLowerCase()` *(file sau)* |

---

## 📌 Phần 1 — String Inspection Methods

### Bảng tham khảo nhanh

| Method | Mục đích | Trả về |
|--------|----------|--------|
| `length()` | Số ký tự trong chuỗi | `int` |
| `charAt(int index)` | Ký tự tại vị trí `index` | `char` |
| `indexOf(...)` | Vị trí xuất hiện **đầu tiên** | `int` (`-1` nếu không tìm thấy) |
| `lastIndexOf(...)` | Vị trí xuất hiện **cuối cùng** | `int` (`-1` nếu không tìm thấy) |
| `isEmpty()` | Chuỗi rỗng (length == 0)? | `boolean` |
| `isBlank()` | Chuỗi rỗng hoặc chỉ có whitespace? | `boolean` |

---

### `length()`
```java
String s = "Hello World";
int len = s.length();   // 11
```

### `charAt(int index)`
```java
String s = "Hello World";
char first = s.charAt(0);              // 'H'
char last  = s.charAt(s.length() - 1); // 'd'
char bad   = s.charAt(99);             // ❌ StringIndexOutOfBoundsException
```

> ⚠️ Truyền index ngoài khoảng `[0, length-1]` → **runtime exception**.

### Specifier `%c` trong `printf`
```java
System.out.printf("First char: %c%n", s.charAt(0));   // First char: H
```
- `%c` để in **một ký tự** (single character).
- `%n` để xuống dòng (cross-platform).

---

### `indexOf(...)` và `lastIndexOf(...)`

Cả 2 đều có **nhiều phiên bản overload**:

```java
indexOf(int ch)
indexOf(String str)
indexOf(int ch, int fromIndex)
indexOf(String str, int fromIndex)

lastIndexOf(int ch)
lastIndexOf(String str)
lastIndexOf(int ch, int fromIndex)
lastIndexOf(String str, int fromIndex)
```

#### Ví dụ
```java
String s = "Hello World";

s.indexOf('R');         // -1 (không tìm thấy — chú ý chữ thường/hoa)
s.indexOf('r');         // 8
s.indexOf("World");     // 6
s.indexOf('l');         // 2  (chữ 'l' đầu tiên)
s.lastIndexOf('l');     // 9  (chữ 'l' cuối cùng)
```

#### Tham số `fromIndex` — tìm ký tự thứ N

```java
String s = "Hello World";

// Tìm chữ 'l' thứ 2 — bắt đầu từ vị trí sau lần xuất hiện đầu (2 + 1 = 3)
s.indexOf('l', 3);       // 3  (chữ 'l' thứ 2 nằm ở vị trí 3)

// Tìm chữ 'l' áp chót — bắt đầu tìm ngược từ trước vị trí cuối (9 - 1 = 8)
s.lastIndexOf('l', 8);   // 3
```

**Quy tắc:**
- `indexOf(ch, fromIndex)` → tìm **xuôi** từ `fromIndex` đến cuối chuỗi.
- `lastIndexOf(ch, fromIndex)` → tìm **ngược** từ `fromIndex` về đầu chuỗi.

---

### `isEmpty()` vs `isBlank()`

| Method | Trả về `true` khi |
|--------|-------------------|
| `isEmpty()` | `length() == 0` (chuỗi rỗng hoàn toàn) |
| `isBlank()` | Chuỗi rỗng **HOẶC** chỉ chứa whitespace (space, tab `\t`, newline `\n`...) |

```java
"".isEmpty();        // true
"".isBlank();        // true

"   ".isEmpty();     // false  (có 3 ký tự space)
"   ".isBlank();     // true   (toàn whitespace)

"\t\n  ".isEmpty();  // false
"\t\n  ".isBlank();  // true

"hi".isEmpty();      // false
"hi".isBlank();      // false
```

> 💡 **Mẹo nhớ:** `isEmpty` = chuỗi RỖNG (không có ký tự nào); `isBlank` = chuỗi TRẮNG (có ký tự nhưng đều là khoảng trắng).

---

## 📌 Phần 2 — String Comparison Methods

### Bảng tham khảo nhanh

| Method | Mục đích | Trả về |
|--------|----------|--------|
| `equals(Object)` | So sánh nội dung (phân biệt hoa/thường) | `boolean` |
| `equalsIgnoreCase(String)` | So sánh, không phân biệt hoa/thường | `boolean` |
| `contentEquals(...)` | So sánh nội dung — chấp nhận cả `StringBuilder` | `boolean` |
| `contains(CharSequence)` | Có chứa chuỗi con không? | `boolean` |
| `startsWith(String)` | Bắt đầu bằng chuỗi đã cho? | `boolean` |
| `endsWith(String)` | Kết thúc bằng chuỗi đã cho? | `boolean` |
| `regionMatches(...)` | So sánh một đoạn cụ thể | `boolean` |
| `compareTo(String)` | So sánh theo thứ tự alphabet (dùng cho sort) | `int` |
| `matches(String regex)` | Khớp với regex không? | `boolean` |

---

### `equals()` vs `equalsIgnoreCase()`

```java
String s = "Hello World";
String lower = s.toLowerCase();      // "hello world"

s.equals(lower);              // false  (khác hoa/thường)
s.equalsIgnoreCase(lower);    // true   (bỏ qua hoa/thường)
```

> ⚠️ **Đừng dùng `==` để so sánh chuỗi** trong Java — `==` so sánh **reference**, không phải nội dung. **Luôn dùng `.equals()`**.

```java
String a = "hi";
String b = new String("hi");

a == b;          // false (2 object khác nhau)
a.equals(b);     // true  ✅
```

---

### `equals()` vs `contentEquals()`

| | `equals()` | `contentEquals()` |
|---|------------|-------------------|
| So sánh với `String` | ✅ | ✅ |
| So sánh với `StringBuilder` | ❌ | ✅ |
| So sánh với `CharSequence` khác | ❌ | ✅ |

```java
String s = "Hello";
StringBuilder sb = new StringBuilder("Hello");

s.equals(sb);          // false  (vì sb không phải String)
s.contentEquals(sb);   // true   ✅
```

> 💡 Vì sao có cả 2? Vì `contentEquals` linh hoạt hơn — chấp nhận bất kỳ `CharSequence` nào. Học `StringBuilder` sau sẽ thấy rõ tác dụng.

---

### `contains()`, `startsWith()`, `endsWith()`

```java
String s = "Hello World";

s.contains("World");      // true
s.contains("world");      // false  (phân biệt hoa/thường)

s.startsWith("Hello");    // true
s.startsWith("hello");    // false

s.endsWith("World");      // true
s.endsWith("d");          // true
```

**Lưu ý:** Cả 3 method này đều **phân biệt hoa/thường**. Nếu cần bỏ qua thì có thể `s.toLowerCase().contains("world")`.

---

### Method được nhắc tới nhưng học sau

- **`compareTo(String other)`** — trả về `int`:
  - `0` nếu bằng nhau
  - **âm** nếu chuỗi này < other (theo alphabet)
  - **dương** nếu chuỗi này > other
  - Dùng cho **sorting**.

- **`matches(String regex)`** — kiểm tra chuỗi có khớp với **regular expression** không.

---

## 💻 Ví dụ tổng hợp

```java
public class Main {
    public static void main(String[] args) {
        printInformation("Hello World");
        printInformation("");
        printInformation("\t   \n");

        String s = "Hello World";

        // Inspection
        System.out.printf("Index of 'l': %d%n", s.indexOf('l'));            // 2
        System.out.printf("Last index of 'l': %d%n", s.lastIndexOf('l'));   // 9
        System.out.printf("2nd 'l' (forward): %d%n", s.indexOf('l', 3));    // 3
        System.out.printf("2nd 'l' (backward): %d%n", s.lastIndexOf('l', 8)); // 3

        // Comparison
        if (s.equalsIgnoreCase("HELLO WORLD")) {
            System.out.println("Match (ignore case)");
        }
        if (s.startsWith("Hello")) System.out.println("Starts with Hello");
        if (s.endsWith("World")) System.out.println("Ends with World");
        if (s.contains("o W")) System.out.println("Contains 'o W'");
    }

    public static void printInformation(String s) {
        int length = s.length();
        System.out.printf("Length: %d%n", length);

        if (s.isEmpty()) {
            System.out.println("String is empty");
            return;          // Tránh charAt với chuỗi rỗng
        }
        if (s.isBlank()) {
            System.out.println("String is blank");
        }

        System.out.printf("First char: %c%n", s.charAt(0));
        System.out.printf("Last char:  %c%n", s.charAt(length - 1));
        System.out.println("---");
    }
}
```

---

## ✅ Tổng kết — Những điều cốt lõi

1. String **index bắt đầu từ 0**, ký tự cuối ở index `length - 1`.
2. `charAt(index)` với index không hợp lệ → **runtime exception**.
3. `indexOf` / `lastIndexOf` trả về `-1` nếu không tìm thấy.
4. Hai method này có overload với tham số `fromIndex` để tìm tiếp.
5. **`isEmpty` ≠ `isBlank`**: empty là không có ký tự nào; blank là toàn whitespace.
6. **Không dùng `==`** để so sánh String — **dùng `.equals()`**.
7. `equals` phân biệt hoa/thường; `equalsIgnoreCase` thì không.
8. `contentEquals` linh hoạt hơn `equals` — chấp nhận `CharSequence` (gồm `StringBuilder`).
9. `contains`, `startsWith`, `endsWith` đều phân biệt hoa/thường.

---

## ⚠️ Lỗi thường gặp

| Sai lầm | Thực tế |
|---------|---------|
| Dùng `==` so sánh String | Dùng `.equals()` — `==` so sánh reference, không phải nội dung |
| `isEmpty()` trả `true` với chuỗi `"   "` | SAI — chỉ trả `true` khi length = 0; dùng `isBlank()` |
| `indexOf` chỉ tìm được ký tự đơn | SAI — có overload nhận `String` để tìm chuỗi con |
| Index của ký tự cuối = `length()` | SAI — là `length() - 1` |
| `charAt(-1)` để lấy ký tự cuối (như Python) | SAI — Java throw exception, không hỗ trợ index âm |
| `indexOf` không tìm thấy trả về `0` | SAI — trả về `-1` |

---

## 🔗 Liên kết với các ghi chú khác

- *Sắp có:* **String Manipulation Methods** (phần 2)
- **[Class, Object, Instance & Reference](./java_class_object_reference_notes.md)** — vì sao dùng `equals()` không phải `==`
- *Liên quan:* `StringBuilder`, `printf` formatting

---

## 📝 Cheat sheet 1-dòng-mỗi-method

```java
str.length()                        // số ký tự
str.charAt(i)                       // ký tự tại vị trí i
str.indexOf(ch)                     // tìm xuôi, vị trí đầu tiên
str.indexOf(ch, from)               // tìm xuôi từ vị trí from
str.lastIndexOf(ch)                 // tìm ngược, vị trí cuối cùng
str.lastIndexOf(ch, from)           // tìm ngược từ vị trí from
str.isEmpty()                       // length == 0?
str.isBlank()                       // rỗng hoặc toàn whitespace?

str.equals(other)                   // bằng nhau (phân biệt hoa/thường)
str.equalsIgnoreCase(other)         // bằng nhau (không phân biệt)
str.contentEquals(charSeq)          // bằng nhau (nhận cả StringBuilder)
str.contains(sub)                   // có chứa chuỗi con?
str.startsWith(prefix)              // bắt đầu bằng?
str.endsWith(suffix)                // kết thúc bằng?
```
