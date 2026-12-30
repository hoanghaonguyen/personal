# Compile-time Type vs Runtime Type, Casting & `var` trong Java

> Ghi chú giải thích sự khác biệt giữa **kiểu lúc compile** và **kiểu lúc runtime** — nền tảng để hiểu Polymorphism hoạt động như thế nào thực sự.

---

## 🎯 Vấn đề cốt lõi — Tại sao cần phân biệt 2 kiểu?

```java
Movie movie = Movie.getMovie("A", "Jaws");  // getMovie() trả về kiểu Movie
```

Câu hỏi: biến `movie` đang chứa object thuộc loại gì?

- **Compiler nhìn thấy:** `Movie` (kiểu khai báo bên trái)
- **Khi chạy thực tế:** có thể là `Adventure`, `Comedy`, `SciFi`...

Đây chính là 2 "thế giới" mà Java tồn tại song song.

---

## 📌 Định nghĩa

### Compile-time Type (Kiểu lúc biên dịch)
- Là **kiểu được khai báo** của biến (bên trái dấu `=`).
- Compiler **chỉ nhìn vào đây** để quyết định method nào được gọi hợp lệ.
- **Cứng, quyết định lúc code được biên dịch.**
- Còn gọi là: **declared type**, **static type**.

### Runtime Type (Kiểu lúc chạy)
- Là **kiểu thực tế** của object trong bộ nhớ (bên phải dấu `=`).
- Quyết định **method nào thực sự được thực thi** (do polymorphism).
- **Linh hoạt, chỉ biết khi code đang chạy.**
- Còn gọi là: **actual type**, **dynamic type**.

---

## 💻 Ví dụ minh họa

```java
// Giả sử: Adventure, Comedy, SciFi đều extends Movie
// getMovie("A",...) trả về Adventure
// getMovie("C",...) trả về Comedy

Movie movie = Movie.getMovie("A", "Jaws");
//  ▲                        ▲
//  └─ Compile-time: Movie   └─ Runtime: Adventure
```

```
Compile-time type: Movie
Runtime type:      Adventure (được JVM quyết định khi chạy)
```

### Điều compiler cho phép và không cho phép

```java
// ✅ Compiler hài lòng — Adventure IS-A Movie (Liskov)
Movie movie = Movie.getMovie("A", "Jaws");
movie.watchMovie();           // ✅ watchMovie() có trên Movie

// ❌ Compiler từ chối — không đảm bảo MỌI Movie đều là Adventure
Adventure jaws = Movie.getMovie("A", "Jaws");   // COMPILE ERROR
// Vì: nếu getMovie trả về Comedy thì sao? Comedy không thể gán vào Adventure!

// ❌ Compiler từ chối — watchAdventure() không có trên Movie
movie.watchAdventure();       // COMPILE ERROR
// Compiler chỉ nhìn compile-time type (Movie) — không thấy method này
```

> 💡 **Quy tắc của compiler:** Compiler **không chạy code** để suy luận. Nó chỉ hỏi:
> *"Với compile-time type này, method đó có tồn tại không?"*

---

## 📌 Quy tắc gán kiểu hợp lệ

Một object (runtime type) có thể gán vào biến (compile-time type) khi:

```
Runtime type phải là CÙNG LOẠI HOẶC SUBCLASS của compile-time type
```

```java
Adventure adv = new Adventure("Jaws");

Adventure a = adv;   // ✅ cùng kiểu
Movie m     = adv;   // ✅ Adventure IS-A Movie (parent)
Object o    = adv;   // ✅ mọi class IS-A Object (grandparent)

Comedy c    = adv;   // ❌ Adventure không phải Comedy (anh em, không phải cha con)
```

### Hình dung theo cây kế thừa
```
Object
  └── Movie
        ├── Adventure   ← adv
        ├── Comedy
        └── SciFi
```
Gán lên trên (về phía cha/gốc) → luôn OK.
Gán sang ngang (anh em) → KHÔNG OK.
Gán xuống dưới (về phía con) → cần casting.

---

## 📌 Casting — ép kiểu

### Khi nào cần casting?
Khi bạn muốn gán xuống trong cây kế thừa — gọi là **downcasting**.

```java
Movie movie = Movie.getMovie("A", "Jaws");    // Compile-time: Movie

// Muốn gọi watchAdventure() (chỉ có trên Adventure):
Adventure jaws = (Adventure) movie;            // ✅ Cast ép kiểu
jaws.watchAdventure();                         // ✅ Giờ compiler thấy method này
```

Hoặc gọn hơn không cần biến trung gian:
```java
((Adventure) movie).watchAdventure();
```

### ⚠️ Nguy hiểm: ClassCastException lúc runtime

```java
Movie movie = Movie.getMovie("C", "Airplane");  // Runtime thực tế: Comedy

Adventure jaws = (Adventure) movie;             // ✅ Compiler chấp nhận (bạn "thề" với compiler)
jaws.watchAdventure();                          // 💥 ClassCastException lúc runtime!
// "Comedy cannot be cast to Adventure"
```

Casting là bạn nói với compiler: **"Tôi biết tôi đang làm gì, anh đừng cản."**
Nếu bạn sai → crash lúc runtime.

### Chuỗi casting theo kiểu cần

```java
Object comedy = Movie.getMovie("C", "Airplane");    // Compile-time: Object

// comedy.watchMovie()      ❌ Object không có watchMovie
// comedy.watchComedy()     ❌ Object không có watchComedy

Movie comedyMovie = (Movie) comedy;
comedyMovie.watchMovie();                            // ✅ Giờ được
// comedyMovie.watchComedy()  ❌ Movie không có watchComedy

Comedy realComedy = (Comedy) comedyMovie;
realComedy.watchComedy();                            // ✅ Giờ mới gọi được
```

> ⚠️ **Vấn đề:** Dùng reference quá chung (`Object`) → phải cast nhiều tầng → code rối.
> **Nguyên tắc:** Khai báo compile-time type **đủ cụ thể** — không quá chung, không quá hẹp.

---

## 📌 `var` — Local Variable Type Inference (LVTI)

### Là gì?
`var` cho phép **compiler tự suy ra kiểu** biến thay cho bạn, dựa trên giá trị được gán.

```java
// Cách cũ — khai báo tường minh
Movie movie = Movie.getMovie("A", "Jaws");

// Dùng var — compiler tự suy ra compile-time type là Movie
var movie = Movie.getMovie("A", "Jaws");

// Compiler thấy: getMovie() return type là Movie → var = Movie
```

### `var` suy ra compile-time type, không phải runtime type

```java
var movie = Movie.getMovie("A", "Jaws");
// Compiler suy ra: Movie (vì đó là return type của method)
// KHÔNG suy ra: Adventure (phải chạy code mới biết)

movie.watchMovie();      // ✅ Movie có method này
movie.watchAdventure();  // ❌ Compile error — compiler chỉ thấy Movie
```

```java
// Nếu gán trực tiếp new instance → compiler suy ra chính xác hơn
var plane = new Comedy("Airplane");
// Compiler suy ra: Comedy (rõ ràng từ new Comedy)
plane.watchComedy();     // ✅ Không cần cast
```

### Giới hạn của `var` — chỉ dùng được cho local variable

```java
// ✅ Được — local variable trong method
var list = new ArrayList<String>();

// ❌ KHÔNG được — field của class
public class Foo {
    var name = "hello";    // Compile error
}

// ❌ KHÔNG được — tham số method
public void doSomething(var arg) { }    // Compile error

// ❌ KHÔNG được — return type
public var getMovie() { }    // Compile error

// ❌ KHÔNG được — khai báo không có giá trị
var x;    // Compile error (không suy ra được kiểu)

// ❌ KHÔNG được — gán null
var x = null;    // Compile error (null không có kiểu)
```

> `var` được giới thiệu từ **Java 10**. Tên "Local Variable" trong LVTI chính là giới hạn phạm vi sử dụng.

---

## 📊 Bảng tóm tắt: Compile-time vs Runtime

| | Compile-time Type | Runtime Type |
|---|---|---|
| **Xác định lúc** | Viết code / biên dịch | Thực thi chương trình |
| **Quyết định bởi** | Kiểu khai báo (bên trái `=`) | Object thực tế trong heap |
| **Dùng để** | Kiểm tra method hợp lệ | Quyết định method nào thực thi |
| **Linh hoạt?** | Cứng | Linh hoạt (polymorphism) |
| **Có thể khác nhau?** | ✅ Có — đây chính là polymorphism | — |
| **Kiểm tra bằng** | Nhìn vào khai báo | `obj.getClass()`, `instanceof` |

---

## 🔄 Cả 3 khái niệm phối hợp với nhau

```java
// 1. Compile-time type = Movie (khai báo)
// 2. Runtime type = Adventure (thực tế)
// 3. Polymorphism: watchMovie() gọi VERSION của Adventure

Movie movie = Movie.getMovie("A", "Jaws");
//  ▲                ▲
// (1)              (2) runtime = Adventure

movie.watchMovie();    // ← JVM gọi Adventure.watchMovie() do (3)
movie.watchAdventure();  // ← Compiler từ chối vì (1) là Movie
((Adventure) movie).watchAdventure();  // ← Cast ép kiểu để vượt qua (1)
```

---

## ✅ Tổng kết — Những điều cốt lõi

1. **Compile-time type** = kiểu khai báo bên trái `=` → compiler dùng để kiểm tra.
2. **Runtime type** = kiểu object thực tế → JVM dùng khi thực thi.
3. **Polymorphism** = runtime type quyết định method nào chạy, compile-time type quyết định method nào hợp lệ.
4. **Gán hợp lệ:** runtime type phải là cùng class hoặc subclass của compile-time type.
5. **Casting** = "thuyết phục" compiler bỏ qua kiểm tra — nhưng nếu sai → `ClassCastException` lúc runtime.
6. **`var`** = compiler tự suy ra compile-time type từ biểu thức bên phải — **không phải runtime type**.
7. **`var` chỉ dùng cho local variable** — không dùng được cho field, tham số, return type.
8. Tránh dùng kiểu quá chung (`Object`) làm compile-time type → phải cast nhiều, dễ lỗi.

---

## ⚠️ Lỗi tư duy thường gặp

| Sai lầm | Thực tế |
|---------|---------|
| "Compiler xem xét giá trị trả về để suy ra kiểu thực" | KHÔNG — compiler chỉ xem **return type khai báo** của method |
| "Cast an toàn nếu tôi biết runtime type" | Đúng về logic, nhưng **nếu sai thì ClassCastException** lúc runtime — nên dùng `instanceof` trước |
| "`var` giống như Python/JS — kiểu động" | SAI — `var` vẫn là **static typing**, compiler vẫn suy ra 1 kiểu cụ thể |
| "`var` suy ra runtime type" | SAI — `var` suy ra **compile-time type** từ biểu thức |
| "Gán `Object obj = new Adventure()` thì dùng được method Adventure" | SAI — compile-time type là `Object`, chỉ thấy method của `Object` |
| "Càng generic compile-time type càng linh hoạt" | Đúng nhưng đổi lại phải cast nhiều — chọn kiểu **vừa đủ rộng** |

---

## 🎯 Câu hỏi tự kiểm tra

**1.** Đoạn code sau xảy ra lỗi ở bước nào?
```java
Movie m = Movie.getMovie("C", "Airplane");
Adventure a = (Adventure) m;
a.watchAdventure();
```
> *Trả lời: Compile OK (cast hợp lệ về mặt cú pháp), nhưng **ClassCastException lúc runtime** vì Comedy không thể cast thành Adventure.*

**2.** `var` suy ra kiểu gì trong dòng sau?
```java
var x = Movie.getMovie("A", "Jaws");
```
> *Trả lời: `Movie` — vì đó là **return type khai báo** của `getMovie()`. Không phải `Adventure`.*

**3.** Dòng nào compile error và tại sao?
```java
var x = Movie.getMovie("A", "Jaws");
x.watchMovie();          // (a)
x.watchAdventure();      // (b)
```
> *Trả lời: (b) compile error — compile-time type là `Movie`, không có `watchAdventure()` trên `Movie`.*

**4.** Dòng nào compile error?
```java
var a = new Adventure("Jaws");
a.watchAdventure();     // (a)
a.watchMovie();         // (b)
```
> *Trả lời: Cả 2 đều OK — `var` suy ra `Adventure` (vì `new Adventure`), `Adventure` kế thừa `watchMovie()` từ `Movie`.*

---

---

## 📌 Kiểm tra Runtime Type — 3 cách

Khi biến có compile-time type là cha/chung (như `Object`, `Movie`), đôi khi cần biết object thực sự là loại gì để gọi method đặc thù. Có 3 cách:

---

### Cách 1: `getClass().getSimpleName()` — kiểm tra tên class

```java
Object unknownObject = Movie.getMovie("C", "Airplane");

if (unknownObject.getClass().getSimpleName().equals("Comedy")) {
    Comedy c = (Comedy) unknownObject;
    c.watchComedy();
}
```

**`getClass()`** — method có trên **mọi object** (kế thừa từ `Object`), trả về object `Class<?>` đại diện cho kiểu thực tế.

**`getSimpleName()`** — trả về tên class dạng `String` (chỉ tên ngắn, không có package).

| Method | Trả về |
|--------|--------|
| `getClass().getName()` | `"com.example.Comedy"` (full package) |
| `getClass().getSimpleName()` | `"Comedy"` (chỉ tên class) |

**Nhược điểm:**
- So sánh **chuỗi** → dễ lỗi typo.
- Không bắt được subclass (`"GRomCom"` extends `Comedy` → tên khác, bị bỏ qua).
- **Không được khuyến nghị** dùng trong production.

---

### Cách 2: `instanceof` — toán tử kiểm tra kiểu (Java cổ điển)

```java
Object unknownObject = Movie.getMovie("A", "Jaws");

if (unknownObject instanceof Adventure) {
    Adventure adv = (Adventure) unknownObject;  // vẫn phải cast thủ công
    adv.watchAdventure();
}

// Hoặc cast ngay trong biểu thức, không cần biến trung gian
else if (unknownObject instanceof Comedy) {
    ((Comedy) unknownObject).watchComedy();
}
```

**`instanceof`** trả về `true` nếu object là instance của kiểu đó **hoặc bất kỳ subclass nào**.

```java
Adventure adv = new Adventure("Jaws");

adv instanceof Adventure  // true
adv instanceof Movie      // true  (Adventure IS-A Movie)
adv instanceof Object     // true  (mọi object IS-A Object)
adv instanceof Comedy     // false
adv instanceof null       // false (không throw exception)
```

**Ưu điểm hơn cách 1:**
- Kiểm tra **kiểu thực**, không phải chuỗi tên → không lỗi typo.
- Bắt được subclass tự động.

**Nhược điểm:**
- Vẫn phải **cast thủ công** sau khi check → dư thừa, boilerplate.

---

### Cách 3: Pattern Matching `instanceof` — (Java 16+) ✨ Tốt nhất

```java
Object unknownObject = Movie.getMovie("S", "Star Wars");

if (unknownObject instanceof Comedy c) {
    c.watchComedy();              // c đã là Comedy — KHÔNG cần cast!
}
else if (unknownObject instanceof Adventure adv) {
    adv.watchAdventure();         // adv đã là Adventure — KHÔNG cần cast!
}
else if (unknownObject instanceof ScienceFiction syfy) {
    syfy.watchScienceFiction();   // syfy đã là ScienceFiction — KHÔNG cần cast!
}
```

**Cú pháp:** `instanceof TênKiểu tênBiến`

**JVM làm 2 việc trong 1 dòng:**
1. Kiểm tra kiểu như `instanceof` thông thường.
2. Nếu `true` → **tự động gán** object vào biến với đúng kiểu.

**Phạm vi của biến pattern:**
```java
if (obj instanceof Comedy c) {
    c.watchComedy();   // ✅ c có tại đây
}
// c KHÔNG tồn tại ở đây
```

**Kết hợp với điều kiện:**
```java
if (obj instanceof Comedy c && c.getRating() > 8) {
    c.watchComedy();   // ✅ c dùng được trong cùng điều kiện
}
```

---

### So sánh 3 cách

| | `getSimpleName().equals(...)` | `instanceof` (cũ) | Pattern matching (Java 16+) |
|---|---|---|---|
| **Kiểm tra** | Tên class (chuỗi) | Kiểu thực | Kiểu thực |
| **Bắt subclass?** | ❌ | ✅ | ✅ |
| **Cần cast?** | ✅ Cần | ✅ Cần | ❌ Không cần |
| **Typo-safe?** | ❌ | ✅ | ✅ |
| **Code ngắn gọn?** | ❌ | ❌ | ✅ |
| **Khuyến nghị?** | ❌ Không | ⚠️ Được, nhưng dư | ✅ Java 16+ |

---

### ⚡ Vì sao cần kiểm tra runtime type? — Và khi nào KHÔNG cần

**Cần kiểm tra khi:** muốn gọi method **đặc thù của subclass** mà không có trên class cha.

```java
// watchAdventure() chỉ có trên Adventure, không có trên Movie
// → buộc phải instanceof + cast để gọi
```

**KHÔNG cần kiểm tra khi:** method đã được **override** ở subclass.

```java
// watchMovie() có trên Movie, được Adventure override
Movie m = Movie.getMovie("A", "Jaws");
m.watchMovie();   // ✅ JVM tự gọi Adventure.watchMovie() — không cần instanceof!
```

> 💡 **Đây là sức mạnh của Polymorphism:**
> Nếu bạn đang viết code `if instanceof ... else if instanceof ...` nhiều → đó là dấu hiệu bạn **nên dùng method overriding** thay vì kiểm tra tay.
> `instanceof` cần thiết nhưng dùng nhiều thường là code smell.

---

## 🔗 Liên kết các ghi chú khác

- **[Inheritance toàn tập](./java_inheritance_complete_guide.md)** — cơ sở của runtime type
- **[Composition vs Inheritance](./java_composition_vs_inheritance.md)** — IS-A và cây kế thừa
- **[Overloading vs Overriding](./java_overloading_vs_overriding.md)** — runtime dispatch khi override
