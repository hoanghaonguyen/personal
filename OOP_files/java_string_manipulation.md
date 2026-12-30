# String Methods trong Java — Phần 2: Manipulation

> Phần 2 của bộ ghi chú về `String`. File này tập trung vào các method **biến đổi** chuỗi: làm sạch, tạo chuỗi mới, thay thế, cắt chuỗi.

> 📍 Xem trước: [String Inspection & Comparison](./java_string_inspection_and_comparison.md)

---

## ⭐ Nguyên lý quan trọng nhất

> **String là IMMUTABLE** (bất biến). Mọi method "biến đổi" thực ra tạo ra **String mới**, không sửa String cũ.

```java
String s = "Hello";
s.toUpperCase();           // Tạo "HELLO" mới — nhưng không gán → mất luôn!
System.out.println(s);     // Vẫn in "Hello"

s = s.toUpperCase();       // ✅ Phải gán lại để giữ kết quả
System.out.println(s);     // In "HELLO"
```

> 💡 **Luôn nhớ gán kết quả** vào biến — đây là **bug phổ biến nhất** với String.

---

## 📚 Phân loại Manipulation Methods

### Nhóm 1: Làm sạch (clean-up)
Không thay đổi **ý nghĩa** của text, chỉ thay format/whitespace/case.

| Method | Mục đích |
|--------|----------|
| `strip()` | Bỏ whitespace 2 đầu (Unicode-aware, JDK 11+) |
| `trim()` | Bỏ whitespace 2 đầu (cũ — chỉ ASCII whitespace) |
| `stripLeading()` | Bỏ whitespace bên trái |
| `stripTrailing()` | Bỏ whitespace bên phải |
| `toLowerCase()` | Chuyển toàn bộ về chữ thường |
| `toUpperCase()` | Chuyển toàn bộ về chữ HOA |
| `indent(int)` | Thêm/bớt khoảng trắng đầu mỗi dòng (JDK 15+) |

### Nhóm 2: Biến đổi (transformation)
Tạo chuỗi mới có **ý nghĩa khác** chuỗi gốc.

| Method | Mục đích |
|--------|----------|
| `concat(String)` | Nối thêm chuỗi (= toán tử `+`) |
| `String.join(...)` | (static) Nối nhiều chuỗi với delimiter |
| `repeat(int)` | Lặp chuỗi N lần (JDK 11+) |
| `replace(char, char)` | Thay tất cả ký tự |
| `replace(CharSequence, CharSequence)` | Thay tất cả chuỗi con |
| `replaceFirst(regex, replacement)` | Thay chuỗi con **đầu tiên** (regex) |
| `replaceAll(regex, replacement)` | Thay **tất cả** chuỗi con (regex) |
| `substring(begin)` | Cắt từ vị trí `begin` đến cuối |
| `substring(begin, end)` | Cắt từ `begin` đến `end - 1` |

---

## 📌 `substring()` — cắt chuỗi con

```java
String birthDate = "25/11/1982";

// Lấy từ vị trí 6 tới cuối
String year = birthDate.substring(6);          // "1982"

// Lấy từ vị trí 3 tới 5 (KHÔNG bao gồm 5)
String month = birthDate.substring(3, 5);      // "11"
```

> ⚠️ Tham số thứ 2 là **exclusive** (không bao gồm). `substring(3, 5)` lấy ký tự ở index 3 và 4, KHÔNG lấy index 5.

### Ví dụ kết hợp với `indexOf`
```java
String birthDate = "25/11/1982";
int idx = birthDate.indexOf("1982");          // 6
String year = birthDate.substring(idx);       // "1982"
```

---

## 📌 `String.join()` — nối nhiều chuỗi với delimiter

```java
// Tham số đầu là delimiter, các tham số sau là các chuỗi cần nối
String date = String.join("/", "25", "11", "1982");
// → "25/11/1982"

// Cũng nhận List
List<String> parts = List.of("25", "11", "1982");
String date2 = String.join("/", parts);
// → "25/11/1982"
```

> 💡 Cực kỳ tiện cho việc tạo chuỗi CSV, đường dẫn, danh sách...

---

## 📌 `concat()` vs toán tử `+` vs `String.join()`

### Cách 1: `concat()` — dở
```java
String date = "25";
date = date.concat("/");
date = date.concat("11");
date = date.concat("/");
date = date.concat("1982");
// Mỗi lần concat tạo 1 String object mới — kém hiệu quả
```

### Cách 2: Toán tử `+` với literal — tốt hơn
```java
String date = "25" + "/" + "11" + "/" + "1982";
// Compiler nhận diện đây toàn literal → optimize thành 1 String duy nhất
// trong bytecode
```

### Cách 3: Method chaining với `concat` — chỉ là cú pháp khác
```java
String date = "25".concat("/").concat("11").concat("/").concat("1982");
// Vẫn tạo nhiều String object, chỉ là viết liền nhau
```

### Cách 4: `String.join` — sạch và rõ ràng nhất
```java
String date = String.join("/", "25", "11", "1982");   // ✅ Tốt nhất
```

### 💡 Tổng kết
- **Nối nhiều literal**: dùng `+` (compiler tự tối ưu).
- **Nối với delimiter**: dùng `String.join`.
- **Nối nhiều String trong loop / xử lý động**: dùng **`StringBuilder`** (xem file riêng).
- **Tránh dùng** `.concat()` chuỗi dài — gây tạo nhiều object không cần thiết.

---

## 📌 `replace()` vs `replaceFirst()` vs `replaceAll()` — 3 method DỄ NHẦM

| Method | Tham số 1 | Phạm vi | Hỗ trợ regex? |
|--------|-----------|---------|---------------|
| `replace(char, char)` | char | **Tất cả** | ❌ |
| `replace(CharSequence, CharSequence)` | chuỗi (literal) | **Tất cả** | ❌ |
| `replaceFirst(String regex, String)` | **Regex** | **Lần đầu tiên** | ✅ |
| `replaceAll(String regex, String)` | **Regex** | **Tất cả** | ✅ |

### Ví dụ
```java
String date = "25/11/1982";

// replace — string literal, thay TẤT CẢ
date.replace("/", "-");           // "25-11-1982"
date.replace('/', '-');           // "25-11-1982"
date.replace("2", "00");          // "005/11/19800" (thay cả 2 chữ số 2)

// replaceFirst — REGEX, chỉ thay lần đầu
date.replaceFirst("/", "-");      // "25-11/1982"

// replaceAll — REGEX, thay tất cả
date.replaceAll("/", "---");      // "25---11---1982"
```

### ⚠️ CẢNH BÁO: `replaceFirst` và `replaceAll` nhận **regex**, không phải string thường

```java
String s = "a.b.c";

s.replace(".", "-");          // "a-b-c"   ✅ literal
s.replaceAll(".", "-");       // "-----"   ⚠️ regex "." khớp MỌI ký tự!
s.replaceAll("\\.", "-");     // "a-b-c"   ✅ escape regex
```

> 💡 **Khi nào dùng `replaceFirst`/`replaceAll`?** Khi cần pattern matching (regex). Nếu chỉ thay string đơn giản → dùng `replace`.

---

## 📌 `repeat()` — lặp chuỗi (JDK 11+)

```java
String hr = "-".repeat(20);        // "--------------------"
String greeting = "Hi! ".repeat(3); // "Hi! Hi! Hi! "

// Tạo chuỗi nhiều dòng
String multiLine = "ABC\n".repeat(3);
// "ABC\nABC\nABC\n"
```

---

## 📌 `indent()` — thêm/bớt thụt đầu dòng (JDK 15+)

```java
String text = "ABC\n".repeat(3);

// Thêm 8 khoảng trắng đầu mỗi dòng
String indented = text.indent(8);
// "        ABC\n        ABC\n        ABC\n"

// Số âm → bớt khoảng trắng
String text2 = "    ABC\n".repeat(3);   // có sẵn 4 spaces đầu mỗi dòng
String unindented = text2.indent(-2);
// "  ABC\n  ABC\n  ABC\n"  (chỉ còn 2 spaces)
```

> 💡 Đặc biệt hữu ích với **text blocks** (chuỗi nhiều dòng `"""..."""`).

---

## 🔗 Method chaining với String

Vì mọi method của String đều **trả về String**, bạn có thể gọi liên tiếp:

```java
String result = "  Hello World  "
    .strip()           // "Hello World"
    .toLowerCase()     // "hello world"
    .replace(" ", "_") // "hello_world"
    .repeat(2);        // "hello_worldhello_world"
```

> ⚠️ Mỗi `.method()` đều tạo **String mới** — đẹp về cú pháp nhưng vẫn tốn object.
> Nếu cần xử lý nhiều bước phức tạp/loop → cân nhắc dùng **`StringBuilder`**.

---

## 💻 Ví dụ tổng hợp

```java
public class StringManipulationDemo {
    public static void main(String[] args) {
        String birthDate = "25/11/1982";

        // Cắt chuỗi
        System.out.println(birthDate.substring(6));        // "1982"
        System.out.println(birthDate.substring(3, 5));     // "11"

        // Tạo chuỗi từ phần
        String newDate = String.join("/", "25", "11", "1982");
        System.out.println(newDate);                       // "25/11/1982"

        // Thay thế
        System.out.println(newDate.replace("/", "-"));     // "25-11-1982"
        System.out.println(newDate.replaceFirst("/", "-")); // "25-11/1982"
        System.out.println(newDate.replaceAll("/", "---")); // "25---11---1982"

        // Lặp + indent
        String banner = "*".repeat(20);
        String content = "Hello\nWorld\n".indent(4);
        System.out.println(banner);
        System.out.print(content);
        System.out.println(banner);

        // Method chaining
        String cleaned = "  HELLO world  "
            .strip()
            .toLowerCase()
            .replace("world", "Java");
        System.out.println(cleaned);                       // "hello Java"
    }
}
```

---

## ✅ Tổng kết — Những điều cốt lõi

1. **String là IMMUTABLE** — mọi method "biến đổi" tạo ra String mới.
2. **PHẢI gán lại kết quả** vào biến — nếu không thì thay đổi bị mất.
3. **`substring(begin, end)`** — tham số `end` là exclusive.
4. **`String.join`** > `+` literals > `concat` chuỗi dài > chained `concat`.
5. **`replace`** dùng string literal; **`replaceFirst`/`replaceAll`** dùng regex.
6. **Method chaining** đẹp nhưng vẫn tốn object → cân nhắc StringBuilder cho xử lý nhiều.
7. **`strip`** mới (JDK 11+) hơn `trim` — strip xử lý đúng Unicode whitespace.
8. **`repeat`, `indent`** là method tương đối mới, rất tiện.

---

## ⚠️ Lỗi thường gặp

| Sai lầm | Thực tế |
|---------|---------|
| `s.toUpperCase()` thay đổi `s` | KHÔNG — String immutable; phải `s = s.toUpperCase()` |
| `substring(3, 5)` lấy 3 ký tự (index 3, 4, 5) | SAI — lấy 2 ký tự (index 3, 4); `end` là exclusive |
| `replaceAll(".", "X")` thay tất cả dấu chấm | SAI — `.` trong regex là **mọi ký tự**; phải escape `\\.` |
| `concat` hiệu quả hơn `+` | NGƯỢC LẠI — với literal, `+` được compiler tối ưu |
| String hỗ trợ index âm (như Python) | KHÔNG — Java throw exception |
| `trim` và `strip` y hệt nhau | Khác — `strip` hỗ trợ Unicode whitespace; `trim` chỉ ASCII |
| `replace` hỗ trợ regex | KHÔNG — chỉ `replaceFirst` và `replaceAll` mới hỗ trợ regex |

---

## 🔗 Liên kết các ghi chú khác

- **[String Inspection & Comparison (phần 1)](./java_string_inspection_and_comparison.md)** — `length`, `charAt`, `indexOf`, `equals`...
- **[StringBuilder](./java_stringbuilder.md)** — class **mutable** thay thế khi cần xử lý nhiều
- *Liên quan sau:* Regular expressions, text blocks

---

## 📝 Cheat sheet 1-dòng-mỗi-method

```java
// Cắt
str.substring(begin)              // từ begin đến cuối
str.substring(begin, end)         // từ begin đến end-1

// Tạo & nối
str.concat(other)                 // = str + other
String.join(delim, parts...)      // nối với delimiter
str.repeat(n)                     // lặp n lần

// Thay thế
str.replace(oldChar, newChar)     // thay tất cả (char)
str.replace(oldStr, newStr)       // thay tất cả (literal)
str.replaceFirst(regex, repl)     // thay lần đầu (regex)
str.replaceAll(regex, repl)       // thay tất cả (regex)

// Làm sạch
str.strip() / trim()              // bỏ whitespace 2 đầu
str.stripLeading() / stripTrailing()
str.toLowerCase() / toUpperCase()
str.indent(n)                     // thêm/bớt indent
```
