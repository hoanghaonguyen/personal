# Composition vs Inheritance trong Java — IS-A và HAS-A

> Ghi chú tổng hợp 2 video về **Composition** — trụ cột thứ 2 (cùng với Inheritance) để tổ chức class trong OOP. File này giải thích sự khác biệt, khi nào dùng cái nào, và **vì sao composition thường được ưu tiên hơn inheritance**.

---

## 🎯 Khái niệm cốt lõi

| Khái niệm | Quan hệ | Câu hỏi kiểm tra |
|-----------|---------|-------------------|
| **Inheritance** (Kế thừa) | **IS-A** (là một loại của) | "X **là một loại** Y phải không?" |
| **Composition** (Kết hợp) | **HAS-A** (có/sở hữu) | "X **có** Y bên trong không?" |

### Ví dụ trực quan
- **Inheritance (IS-A):**
  - Monitor **là một loại** Product ✅
  - Dog **là một loại** Animal ✅
  - SportsCar **là một loại** Car ✅

- **Composition (HAS-A):**
  - PersonalComputer **có một** Monitor ✅
  - Car **có một** Engine ✅
  - Library **có nhiều** Book ✅

> 💡 **Quy tắc nhớ:** Nếu câu "A là một loại B" nghe đúng → inheritance. Nếu câu "A có một B (là một thành phần)" nghe đúng → composition.

---

## 🏗️ Ví dụ thực tế: Lắp ráp máy tính

### Cây inheritance — quan hệ IS-A

```
                Product (base class)
                ├── model
                ├── manufacturer
                ├── width / height / depth
                ▲
                │ extends
        ┌───────┼───────┬───────────────┐
        │       │       │               │
     Monitor  Motherboard  ComputerCase  PersonalComputer
```

Tất cả 4 class này đều **kế thừa** từ `Product` vì chúng đều là một loại sản phẩm.

### Composition — quan hệ HAS-A

```
        PersonalComputer
        ├─ Monitor       (HAS-A)
        ├─ Motherboard   (HAS-A)
        └─ ComputerCase  (HAS-A)
```

`PersonalComputer` **chứa** 3 thành phần khác — đây là composition.

> 💡 **Điều thú vị:** PersonalComputer **vừa** kế thừa từ Product (IS-A), **vừa** chứa các Product khác (HAS-A). Hai khái niệm này KHÔNG loại trừ nhau — có thể dùng cùng lúc.

---

## 💻 Phần 1 — Code base class và các parts

### Class `Product` (base — dùng cho inheritance)

```java
public class Product {
    private String model;
    private String manufacturer;
    private int width;
    private int height;
    private int depth;

    public Product(String model, String manufacturer) {
        this.model = model;
        this.manufacturer = manufacturer;
    }
}
```

### Các sub-class — kế thừa Product (IS-A)

```java
class Monitor extends Product {
    private int size;
    private String resolution;

    public Monitor(String model, String manufacturer, int size, String resolution) {
        super(model, manufacturer);
        this.size = size;
        this.resolution = resolution;
    }

    public void drawPixelAt(int x, int y, String color) {
        System.out.println(String.format("Drawing pixel at %d, %d in color %s", x, y, color));
    }
}

class Motherboard extends Product {
    private int ramSlots;
    private int cardSlots;
    private String bios;

    public Motherboard(String model, String manufacturer,
                       int ramSlots, int cardSlots, String bios) {
        super(model, manufacturer);
        this.ramSlots = ramSlots;
        this.cardSlots = cardSlots;
        this.bios = bios;
    }

    public void loadProgram(String programName) {
        System.out.println("Program " + programName + " is now loading...");
    }
}

class ComputerCase extends Product {
    private String powerSupply;

    public ComputerCase(String model, String manufacturer, String powerSupply) {
        super(model, manufacturer);
        this.powerSupply = powerSupply;
    }

    public void pressPowerButton() {
        System.out.println("Power button pressed");
    }
}
```

---

## 🔧 Phần 2 — PersonalComputer dùng Composition

### Cách 1: Public getters (lộ parts ra ngoài)

```java
public class PersonalComputer extends Product {
    private Monitor monitor;            // HAS-A
    private Motherboard motherboard;    // HAS-A
    private ComputerCase computerCase;  // HAS-A

    public PersonalComputer(String model, String manufacturer,
                            ComputerCase computerCase,
                            Monitor monitor,
                            Motherboard motherboard) {
        super(model, manufacturer);
        this.computerCase = computerCase;
        this.monitor = monitor;
        this.motherboard = motherboard;
    }

    // Getters — cho phép code ngoài truy cập parts
    public Monitor getMonitor() { return monitor; }
    public Motherboard getMotherboard() { return motherboard; }
    public ComputerCase getComputerCase() { return computerCase; }
}
```

### Lắp ráp và sử dụng

```java
public static void main(String[] args) {
    // 1. Tạo từng parts
    ComputerCase theCase = new ComputerCase("2208", "Dell", "240W");
    Monitor monitor = new Monitor("27inch Beast", "Acer", 27, "2540x1440");
    Motherboard motherboard = new Motherboard("BJ-200", "Asus", 4, 6, "v2.44");

    // 2. Lắp ráp PC
    PersonalComputer pc = new PersonalComputer(
        "2208", "Dell", theCase, monitor, motherboard
    );

    // 3. Gọi method qua getter (chain)
    pc.getMonitor().drawPixelAt(10, 10, "red");
    pc.getMotherboard().loadProgram("Windows OS");
    pc.getComputerCase().pressPowerButton();
}
```

> ⚠️ **Vấn đề:** Code bên ngoài đang **trực tiếp** điều khiển từng part. Điều này làm **lộ chi tiết bên trong** PC.

---

## 🛡️ Phần 3 — Composition kết hợp Encapsulation (cách tốt hơn)

### Bỏ getter, expose method "cấp cao" trên PC

```java
public class PersonalComputer extends Product {
    private Monitor monitor;
    private Motherboard motherboard;
    private ComputerCase computerCase;

    public PersonalComputer(...) { ... }

    // KHÔNG còn getter cho từng part!

    // Method nội bộ — chỉ PC tự gọi
    private void drawLogo() {
        monitor.drawPixelAt(1200, 50, "yellow");
    }

    // Method public — code ngoài chỉ gọi cái này
    public void powerUp() {
        computerCase.pressPowerButton();
        drawLogo();
        // ... motherboard.loadProgram("BIOS")...
    }
}
```

### Code sử dụng — đơn giản và sạch hơn

```java
PersonalComputer pc = new PersonalComputer(...);
pc.powerUp();   // ✅ Chỉ cần gọi 1 method — PC tự điều khiển parts

// Output:
// Power button pressed
// Drawing pixel at 1200, 50 in color yellow
```

### Vì sao cách này tốt hơn?
- **Encapsulation tốt hơn:** code ngoài KHÔNG cần biết PC có những part nào.
- **Dễ thay đổi:** sau này thêm GPU, RAM... mà không phải sửa code calling.
- **Master object pattern:** `PersonalComputer` là **master**, quản lý và uỷ thác việc cho các parts.
- **Phản ánh đúng thực tế:** khi bật máy tính, bạn không bấm từng linh kiện — bạn chỉ bấm nút Power.

---

## ⚖️ So sánh Inheritance vs Composition

| Tiêu chí | Inheritance (IS-A) | Composition (HAS-A) |
|----------|--------------------|----------------------|
| Quan hệ | "là một loại" | "có một" |
| Cú pháp | `class B extends A` | `class B { private A a; }` |
| Tái sử dụng | Field & method từ cha | Hành vi từ object thành phần |
| Số lượng quan hệ | **Chỉ 1 class cha** | **Nhiều thành phần** tuỳ ý |
| Khớp với encapsulation | Có thể **phá vỡ** (qua `protected`) | Giữ encapsulation tốt |
| Mức độ linh hoạt | **Cứng** — thay đổi cha ảnh hưởng mọi con | **Linh hoạt** — thay/thêm/bớt part dễ dàng |
| Coupling (sự gắn kết) | **Chặt** giữa cha và con | **Lỏng** giữa các thành phần |
| Quyết định lúc | **Compile time** (kế thừa cố định) | **Runtime** (object thành phần có thể thay) |

---

## 🌟 Vì sao Composition thường được ưu tiên?

### 1. Linh hoạt hơn
- Thêm/bớt part không ảnh hưởng dây chuyền (downstream).
- Đổi loại Monitor (LCD → OLED) chỉ cần truyền vào instance khác.

### 2. Tái sử dụng vượt khỏi cây kế thừa
- Một class có thể **dùng chung** một thành phần với class khác không cùng hệ.
- Ví dụ: cả `Car` và `Boat` đều **có** `Engine` mà không cần kế thừa chung.

### 3. Inheritance phá vỡ encapsulation
- Khi dùng `protected`, sub-class **truy cập trực tiếp** vào state của cha.
- Thay đổi cha → có thể vỡ con. Đây là **coupling chặt**.

### 4. Tránh "bứt khung" mô hình
- Nếu mọi thứ đều phải extends một class, sớm hay muộn sẽ có lớp **không phù hợp** với cây kế thừa.

---

## 🚨 Ví dụ kinh điển: Khi Inheritance gây vấn đề

### Bài toán
Bạn muốn thêm **`DigitalProduct`** (phần mềm) vào hệ thống. Nếu `DigitalProduct extends Product`:

```java
class DigitalProduct extends Product {
    // Kế thừa: model, manufacturer ✅
    // Kế thừa: width, height, depth ❌ KHÔNG có ý nghĩa cho phần mềm!
}
```

> 🤔 Phần mềm làm gì có chiều rộng, chiều cao, chiều sâu? Mô hình **không còn phản ánh đúng thực tế**.

### Giải pháp: Refactor bằng Composition

**Bước 1:** Tách `Dimensions` thành class riêng.
```java
class Dimensions {
    private int width;
    private int height;
    private int depth;

    public Dimensions(int w, int h, int d) { ... }
}
```

**Bước 2:** Làm `Product` gọn lại — chỉ giữ field chung.
```java
class Product {
    private String model;
    private String manufacturer;
    // ❌ Bỏ width, height, depth
}
```

**Bước 3:** Class nào CẦN dimensions thì **chứa** một instance Dimensions.
```java
class Motherboard extends Product {
    private Dimensions dimensions;   // ✅ HAS-A
    // ...
}

class DigitalProduct extends Product {
    // KHÔNG có dimensions — không cần! ✅
}
```

### Kết quả
- `DigitalProduct` không bị "lôi vào" cây kế thừa của Product với những field thừa thãi.
- `Motherboard`, `Monitor`... vẫn có dimensions thông qua composition.
- Mô hình **linh hoạt và đúng thực tế hơn**.

---

## 📐 Sơ đồ so sánh trước-sau

### TRƯỚC — Mọi thứ phải có dimensions
```
Product (model, manufacturer, width, height, depth)
   ▲
   │ extends
   ├── Monitor
   ├── Motherboard
   ├── ComputerCase
   ├── PersonalComputer
   └── DigitalProduct  ⚠️ Có width/height/depth không cần thiết!
```

### SAU — Composition cho dimensions
```
Product (model, manufacturer)
   ▲
   │ extends
   ├── Monitor ────── HAS-A ───► Dimensions
   ├── Motherboard ── HAS-A ───► Dimensions
   ├── ComputerCase ─ HAS-A ───► Dimensions
   ├── PersonalComputer
   └── DigitalProduct  ✅ Không cần Dimensions
```

---

## 🎯 Quy tắc chọn lựa — "Composition over Inheritance"

> 💡 **Lời khuyên cộng đồng Java:** Khi thiết kế, **hãy xem xét Composition TRƯỚC, Inheritance SAU**.

### Dùng Inheritance khi:
- Quan hệ thực sự là **"X LÀ một loại Y"** không thể chối cãi.
- Mọi sub-class **thực sự cần** mọi field/method của cha.
- Bạn muốn dùng **polymorphism** (đa hình) — code dùng kiểu cha xử lý mọi loại con.

### Dùng Composition khi:
- Quan hệ là **"X CÓ một Y"**.
- Cần **tái sử dụng** functionality mà không phải kế thừa.
- Cần **linh hoạt** đổi/thay component.
- Khi `extends` tạo ra mô hình không tự nhiên (như DigitalProduct trên).

---

## ✅ Tổng kết — Những điều cốt lõi

1. **Inheritance = IS-A**, **Composition = HAS-A**.
2. Composition = **chứa object khác như field**, không phải `extends`.
3. Một class có thể dùng **cả 2 cùng lúc** (PersonalComputer extends Product VÀ chứa Monitor).
4. Master object **uỷ thác** công việc cho parts — không lộ chi tiết bên trong.
5. **Composition over Inheritance** — nguyên tắc thiết kế phổ biến.
6. Inheritance **phá vỡ encapsulation** khi dùng `protected` rộng rãi.
7. Composition **linh hoạt hơn** — thêm/đổi part dễ dàng.
8. Khi inheritance khiến mô hình không tự nhiên → refactor bằng composition.
9. Bỏ getter cho parts + expose method cấp cao → encapsulation đẹp hơn.

---

## ⚠️ Lỗi tư duy thường gặp

| Sai lầm | Thực tế |
|---------|---------|
| "Composition và Inheritance loại trừ nhau" | KHÔNG — có thể dùng cùng lúc trong 1 class |
| "Có quan hệ giữa 2 class thì cứ extends cho dễ" | SAI — phải kiểm tra "IS-A" có thực sự đúng không |
| "Composition luôn tốt hơn Inheritance" | Không tuyệt đối — tuỳ ngữ cảnh; nhưng nên ưu tiên xem xét composition trước |
| "Composition = nhiều kế thừa (multiple inheritance)" | KHÔNG — composition là chứa, không phải kế thừa |
| "Composition kém polymorphism" | Sai — composition + interface vẫn cho phép polymorphism (sẽ học sau) |
| "Phải lộ getters cho mọi field thành phần" | KHÔNG — nên expose method cấp cao, ẩn parts |
| "Class A `extends` B nghĩa là A có B" | SAI — A LÀ một loại B, không phải A có B |

---

## 🎯 Câu hỏi tự kiểm tra

**1.** `Car` và `Engine` nên là quan hệ gì?
> *Trả lời: Composition (HAS-A). Car có Engine, chứ Car không phải là một loại Engine.*

**2.** `SportsCar` và `Car` nên là quan hệ gì?
> *Trả lời: Inheritance (IS-A). SportsCar là một loại Car.*

**3.** `Library` và `Book` nên là quan hệ gì?
> *Trả lời: Composition. Library chứa nhiều Book.*

**4.** `Manager` và `Employee` nên là quan hệ gì?
> *Trả lời: Inheritance — Manager là một loại Employee. (Lưu ý: nếu Manager có thêm danh sách subordinates, đó là composition song song).*

**5.** Bạn cần thêm class `Bicycle` vào hệ thống `Vehicle` (Vehicle có engine). Nên kế thừa Vehicle không?
> *Trả lời: KHÔNG — Bicycle không có engine. Refactor: Vehicle là base chung, dùng composition cho Engine để chỉ Car/Motorcycle/... có Engine.*

---

## 🔗 Liên kết các ghi chú khác

- **[Inheritance toàn tập](./java_inheritance_complete_guide.md)** — kiến thức nền về kế thừa
- **[`this` vs `super`](./java_this_vs_super.md)** — gọi constructor cha trong inheritance
- **[Class, Object, Instance & Reference](./java_class_object_reference_notes.md)** — nền tảng
- *Sắp có:* Polymorphism chi tiết, Encapsulation sâu hơn, Abstract class, Interface
