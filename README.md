# รวมตัวอย่างโค้ด Go (Golang)

รีโปนี้รวมตัวอย่างโค้ดภาษา Go ตั้งแต่พื้นฐานจนถึงเรื่อง concurrency แต่ละตัวอย่างรันได้แยกกันเป็นไฟล์ของตัวเอง เหมาะสำหรับใช้เรียนรู้หรือเป็นจุดเริ่มต้นของโปรเจกต์คุณเอง

> เป้าหมายของรีโปนี้: **อ่านจบแล้วเขียน Go ได้จริง**

## สารบัญ

1. [การติดตั้ง](#การติดตั้ง)
2. [Go พื้นฐานแบบเร่งรัด](#go-พื้นฐานแบบเร่งรัด)
   - [โปรแกรมแรก: Hello, World](#โปรแกรมแรก-hello-world)
   - [ตัวแปรและชนิดข้อมูล](#ตัวแปรและชนิดข้อมูล)
   - [การควบคุมการทำงาน (Control Flow)](#การควบคุมการทำงาน-control-flow)
   - [ฟังก์ชัน (Functions)](#ฟังก์ชัน-functions)
   - [Array, Slice, Map](#array-slice-map)
   - [Struct และ Method](#struct-และ-method)
   - [Pointer](#pointer)
   - [Interface](#interface)
   - [การจัดการ Error](#การจัดการ-error)
   - [Package และ Module](#package-และ-module)
3. [วิธีรันตัวอย่าง](#วิธีรันตัวอย่าง)
4. [ตัวอย่างทั้งหมด](#ตัวอย่างทั้งหมด)
5. [โจทย์ฝึกเขียน](#โจทย์ฝึกเขียน)
6. [แนวทางการเรียน](#แนวทางการเรียน)
7. [แหล่งเรียนรู้เพิ่มเติม](#แหล่งเรียนรู้เพิ่มเติม)
8. [การร่วมพัฒนา](#การร่วมพัฒนา)
9. [License](#license)

## การติดตั้ง

ก่อนเริ่ม ต้องติดตั้ง Go ลงในเครื่องก่อน ดาวน์โหลดได้จากเว็บไซต์ทางการ: https://golang.org/

จากนั้น clone รีโปนี้:

```
git clone https://github.com/sprite5641/golang-examples.git
```

ตรวจว่า Go ติดตั้งสำเร็จแล้ว:

```
go version
```

## Go พื้นฐานแบบเร่งรัด

ส่วนนี้สรุป Go ให้พอเขียนเองได้ ถ้ารู้พื้นฐานอยู่แล้วข้ามไปดู [ตัวอย่างทั้งหมด](#ตัวอย่างทั้งหมด) ได้เลย

### โปรแกรมแรก: Hello, World

ทุกโปรแกรม Go เริ่มต้นจากฟังก์ชัน `main` ใน package `main` ลองสร้างไฟล์ `hello.go`:

```go
package main

import "fmt"

func main() {
    fmt.Println("สวัสดี Go!")
}
```

สั่งรัน:

```
go run hello.go
```

**สิ่งที่ควรรู้:**
- `package main` คือ package พิเศษที่ทำให้คอมไพล์เป็นโปรแกรมที่รันได้
- `import "fmt"` คือดึง package สำหรับพิมพ์ข้อความ
- `func main()` คือจุดเริ่มต้นของโปรแกรม

### ตัวแปรและชนิดข้อมูล

Go เป็นภาษา **statically typed** คือทุกตัวแปรต้องมีชนิดที่แน่นอน แต่ส่วนใหญ่ Go เดาชนิดให้เองได้

```go
var name string = "อาดา"   // ประกาศแบบเต็ม
var age = 30                // ให้คอมไพเลอร์เดาชนิดเอง (int)
city := "กรุงเทพ"           // แบบสั้น (ใช้ได้แค่ในฟังก์ชัน)

const Pi = 3.14159          // ค่าคงที่ ใช้ const
```

**ชนิดข้อมูลที่ใช้บ่อย:**

| ชนิด | คำอธิบาย |
|------|----------|
| `bool` | true / false |
| `string` | ข้อความ |
| `int`, `int64` | จำนวนเต็ม |
| `float64` | ทศนิยม |
| `byte` | เหมือน `uint8` (0–255) |
| `rune` | ตัวอักษร Unicode 1 ตัว |

**Zero value:** ถ้าประกาศตัวแปรโดยไม่กำหนดค่า Go จะตั้งค่าเริ่มต้นให้เสมอ
- ตัวเลข = `0`
- string = `""`
- bool = `false`
- pointer / map / slice = `nil`

### การควบคุมการทำงาน (Control Flow)

Go มีแค่ `if`, `for`, `switch` เท่านั้น **ไม่มี `while` ไม่มี `do-while`**

```go
// if — ไม่ต้องใส่วงเล็บ แต่ปีกกาบังคับ
if age >= 18 {
    fmt.Println("ผู้ใหญ่")
} else if age >= 13 {
    fmt.Println("วัยรุ่น")
} else {
    fmt.Println("เด็ก")
}

// for — เป็นลูปเดียวที่มี ใช้แทน while ได้
for i := 0; i < 5; i++ { ... }   // แบบคลาสสิก
for x < 10 { x++ }               // ใช้แทน while
for { break }                    // วนไม่จบจนกว่าจะ break

// range — วนผ่าน slice / map / string / channel
nums := []int{10, 20, 30}
for index, value := range nums {
    fmt.Println(index, value)
}

// switch — ไม่ตกเคสต่อโดยอัตโนมัติ ไม่ต้องใส่ break
switch day {
case "เสาร์", "อาทิตย์":
    fmt.Println("วันหยุด")
default:
    fmt.Println("วันทำงาน")
}
```

### ฟังก์ชัน (Functions)

จุดเด่นของ Go คือฟังก์ชัน **คืนค่าได้หลายค่า** ส่วนใหญ่จะใช้คู่กับ `error`

```go
// ฟังก์ชันธรรมดา
func add(a, b int) int {
    return a + b
}

// คืนค่า 2 ค่า: ผลลัพธ์ + error
func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("หารด้วยศูนย์ไม่ได้")
    }
    return a / b, nil
}

// ฟังก์ชันรับจำนวน argument ไม่จำกัด (variadic)
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}

sum(1, 2, 3)         // 6
sum(1, 2, 3, 4, 5)   // 15
```

### Array, Slice, Map

**Array** ขนาดคงที่ ใช้ไม่ค่อยบ่อย
```go
var arr [3]int = [3]int{1, 2, 3}
```

**Slice** ขนาดยืดหยุ่น (ใช้บ่อยที่สุด ~95%)
```go
nums := []int{1, 2, 3}
nums = append(nums, 4, 5)   // เพิ่มสมาชิก
first := nums[0]            // อ่านสมาชิกตัวแรก
sub   := nums[1:3]          // หั่นเอาเฉพาะบางส่วน [2, 3]
fmt.Println(len(nums))      // ความยาว
```

**Map** เก็บข้อมูลแบบ key-value
```go
ages := map[string]int{"อาดา": 30, "บอบ": 25}
ages["ซีเอ"] = 40            // เพิ่ม
v, ok := ages["บอบ"]        // ok = true ถ้า key มีจริง
delete(ages, "อาดา")        // ลบ
```

### Struct และ Method

Go ไม่มีคลาส แต่ใช้ `struct` รวมข้อมูล แล้วเขียน method แยกต่างหาก

```go
type User struct {
    Name string
    Age  int
}

// method แบบ value receiver — ใช้สำเนาของ struct (แก้ไม่ได้)
func (u User) Greet() string {
    return "สวัสดี ฉันคือ " + u.Name
}

// method แบบ pointer receiver — ใช้ตัวจริง (แก้ไขได้)
func (u *User) Birthday() {
    u.Age++
}

u := User{Name: "อาดา", Age: 30}
fmt.Println(u.Greet())  // สวัสดี ฉันคือ อาดา
u.Birthday()
fmt.Println(u.Age)      // 31
```

**กฎจำง่าย:** ถ้า method ต้องแก้ค่าใน struct → ใช้ pointer receiver (`*User`)

### Pointer

Pointer คือ "ตำแหน่งในหน่วยความจำ" ของตัวแปร

```go
x := 10
p := &x          // & = เอา address ของ x
fmt.Println(*p)  // * = เอาค่าที่ pointer ชี้อยู่ → 10
*p = 20          // แก้ค่าผ่าน pointer
fmt.Println(x)   // 20 (x เปลี่ยนตามไปด้วย)
```

Go ไม่มี pointer arithmetic แบบ C ปลอดภัยกว่ามาก

### Interface

Interface ใน Go **ไม่ต้องประกาศว่า "implements"** — ถ้า type มี method ครบ ก็ใช้แทนได้ทันที

```go
type Stringer interface {
    String() string
}

type Point struct{ X, Y int }

// Point มี method String() → ใช้แทน Stringer ได้เลย
func (p Point) String() string {
    return fmt.Sprintf("(%d, %d)", p.X, p.Y)
}

func print(s Stringer) {
    fmt.Println(s.String())
}

print(Point{1, 2})  // (1, 2)
```

`interface{}` หรือ `any` (Go 1.18+) = รับค่าอะไรก็ได้

### การจัดการ Error

Go **ไม่มี exception** ใช้การคืนค่า error ตรง ๆ แทน

```go
import (
    "fmt"
    "os"
)

func readConfig(path string) ([]byte, error) {
    data, err := os.ReadFile(path)
    if err != nil {
        return nil, fmt.Errorf("readConfig: %w", err)
    }
    return data, nil
}

func main() {
    data, err := readConfig("config.json")
    if err != nil {
        fmt.Println("เกิดข้อผิดพลาด:", err)
        return
    }
    fmt.Println(string(data))
}
```

**Pattern ที่จะเจอบ่อยที่สุดใน Go:**

```go
result, err := doSomething()
if err != nil {
    // จัดการ error
}
// ใช้ result ต่อ
```

> `panic` ใช้เฉพาะตอนที่โปรแกรมเจอบั๊กร้ายแรงและกู้ไม่ได้ ดู [ตัวอย่าง 13](#13-panic-and-recover)

### Package และ Module

ทุกไฟล์ `.go` ต้องเริ่มด้วย `package <ชื่อ>` ไฟล์ในโฟลเดอร์เดียวกัน = package เดียวกัน

จัดการ dependency ด้วย Go Modules:

```
go mod init github.com/yourname/yourproject   # เริ่มโปรเจกต์ใหม่
go get github.com/some/dependency             # ติดตั้ง package
go mod tidy                                    # เคลียร์ dependency ที่ไม่ใช้
```

**กฎสำคัญ:** ชื่อขึ้นต้นด้วย **ตัวพิมพ์ใหญ่** = ใช้นอก package ได้ (public)
ชื่อขึ้นต้นด้วยตัวพิมพ์เล็ก = ใช้ได้แค่ใน package เดียวกัน (private)

```go
func PublicFunc()  { ... }   // เรียกจากข้างนอกได้
func privateFunc() { ... }   // ใช้ได้แค่ใน package นี้
```

## วิธีรันตัวอย่าง

แต่ละโฟลเดอร์มีไฟล์ `main.go` ที่รันได้เลย

```
cd 01-Goroutines
go run main.go
```

หรือถ้าจะ build เป็นไฟล์ binary:

```
go build -o app main.go
./app
```

**คำสั่งที่ควรรู้ตอนเริ่มฝึก:**

| คำสั่ง | ใช้ทำอะไร |
|--------|-----------|
| `go run main.go` | รันโปรแกรม |
| `go build` | คอมไพล์เป็น binary |
| `go fmt ./...` | จัดรูปแบบโค้ดให้สวย |
| `go vet ./...` | ตรวจหาข้อผิดพลาดที่อาจเกิด |
| `go test ./...` | รันเทส |
| `go doc fmt.Println` | ดูเอกสารของฟังก์ชัน |

## ตัวอย่างทั้งหมด

### 1. Goroutines

สอนการสร้าง goroutine เพื่อทำงานหลายอย่างพร้อมกัน รวมถึงการส่งค่าเข้า goroutine และรอให้ทำงานเสร็จ

### 2. Channels

สอนใช้ channel ในการสื่อสารระหว่าง goroutine ทั้งการสร้าง ส่งค่า และรับค่า

### 3. WaitGroup

สอนใช้ `sync.WaitGroup` เพื่อรอให้ goroutine หลายตัวทำงานเสร็จก่อนปิดโปรแกรม

### 4. Select Statement

สอนใช้ `select` เพื่อรับค่าจากหลาย channel พร้อมกัน

### 5. Buffered Channels

สอนใช้ channel ที่มี buffer เพื่อให้ส่งค่าได้หลายตัวก่อนรับ

### 6. Context

สอนใช้ `context.Context` เพื่อยกเลิกการทำงาน หรือกำหนด timeout ของ goroutine

### 7. Errors

สอนสร้าง error ตรวจสอบ และจัดการ error ตามแนวทาง idiomatic ของ Go

### 8. Worker Pool

สอนสร้าง worker pool เพื่อกระจายงานให้ goroutine ทำพร้อมกันแบบจำกัดจำนวน

### 9. Mutex และ Shared State

สอนใช้ `sync.Mutex` ป้องกัน data race เวลามีหลาย goroutine แก้ค่าตัวแปรร่วมกัน

### 10. Atomic Operations

สอนใช้ `sync/atomic` ในการอัปเดตตัวแปรร่วมแบบเร็วและปลอดภัย โดยไม่ต้องใช้ mutex

### 11. Rate Limiting (time.Ticker)

สอนใช้ `time.Ticker` จำกัดความถี่ของการทำงาน เช่น ไม่ให้เรียก API เกิน N ครั้งต่อวินาที

### 12. Defer

สอนใช้ `defer` เพื่อสั่งให้โค้ดทำงานตอนที่ฟังก์ชันจบ เหมาะกับการปิดไฟล์ ปิด connection

### 13. Panic and Recover

สอนใช้ `panic` กับ `recover` จัดการเหตุการณ์ผิดปกติแบบรุนแรง

### 14. Custom Types and Methods

สอนสร้าง type ของตัวเอง พร้อม method

### 15. JSON Marshaling and Unmarshaling

สอนแปลง struct เป็น JSON และแปลง JSON กลับเป็น struct

### 16. File I/O

สอนอ่านและเขียนไฟล์ใน Go

### 17. Generics

สอนเขียนฟังก์ชันแบบ generic ด้วย type parameter (Go 1.18+)

## โจทย์ฝึกเขียน

ลองเขียนเองก่อน แล้วค่อยเปิดดู example ที่เกี่ยวข้อง แต่ละข้อใช้โค้ดประมาณ 20–60 บรรทัด

1. **FizzBuzz** — พิมพ์เลข 1 ถึง 100 ถ้าหารด้วย 3 ลงตัวพิมพ์ `Fizz` หาร 5 ลงตัวพิมพ์ `Buzz` หารทั้ง 3 และ 5 ลงตัวพิมพ์ `FizzBuzz` *(ใช้: for, if)*
2. **นับคำ** — รับ string เข้ามา คืน `map[string]int` ที่บอกว่าแต่ละคำปรากฏกี่ครั้ง *(ใช้: strings.Fields, map, range)*
3. **กลับ slice** — เขียน `func Reverse[T any](s []T) []T` คืน slice ที่ลำดับกลับด้าน *(ใช้: generics — ดูตัวอย่าง 17)*
4. **หารปลอดภัย** — เขียน `func Divide(a, b float64) (float64, error)` ถ้า `b == 0` ให้คืน error *(ใช้: errors — ดูตัวอย่าง 7)*
5. **บัญชีธนาคาร** — สร้าง `type Account struct` มี method `Deposit`, `Withdraw`, `Balance` ถ้า `Withdraw` แล้วเงินติดลบให้คืน error *(ใช้: struct, method — ดูตัวอย่าง 14)*
6. **ดาวน์โหลดพร้อมกัน** — รับ URL หลายตัว ดาวน์โหลดพร้อมกันด้วย goroutine + WaitGroup แล้วพิมพ์ status code *(ใช้: ตัวอย่าง 1, 3)*
7. **Producer/Consumer** — goroutine หนึ่งส่งเลข 1–10 เข้า channel อีก goroutine รับมาพิมพ์ อย่าลืม close channel *(ใช้: ตัวอย่าง 2)*
8. **Worker pool** — สร้าง worker `N` ตัว อ่านงานจาก channel ทำเสร็จส่งผลลัพธ์ออกอีก channel *(ใช้: ตัวอย่าง 8)*
9. **โหลด config จาก JSON** — สร้าง `Config` struct อ่านไฟล์ `config.json` แล้ว unmarshal เข้า struct *(ใช้: ตัวอย่าง 15, 16)*
10. **Rate-limited API caller** — เรียก API หลายตัว แต่จำกัดไม่เกิน N ครั้งต่อวินาที *(ใช้: ตัวอย่าง 11)*

## แนวทางการเรียน

ถ้าเพิ่งเริ่ม Go แนะนำเรียงตามนี้:

1. **พื้นฐาน** → อ่าน [Go พื้นฐานแบบเร่งรัด](#go-พื้นฐานแบบเร่งรัด) แล้วทำโจทย์ 1, 2, 3
2. **Error และ type** → ตัวอย่าง 7, 12, 13, 14 → โจทย์ 4, 5
3. **จัดการข้อมูล** → ตัวอย่าง 15, 16, 17 → โจทย์ 9
4. **Concurrency พื้นฐาน** → ตัวอย่าง 1, 2, 3 → โจทย์ 6, 7
5. **Concurrency ขั้นสูง** → ตัวอย่าง 4, 5, 6, 8 → โจทย์ 8
6. **Synchronization และ performance** → ตัวอย่าง 9, 10, 11 → โจทย์ 10

จบแล้วน่าจะเขียน CLI tool, HTTP server เล็ก ๆ หรือ pipeline แบบ concurrent ได้ด้วยตัวเอง

## แหล่งเรียนรู้เพิ่มเติม

- [A Tour of Go](https://go.dev/tour/) — เว็บ tutorial ทางการ มีเขียนโค้ดในบราวเซอร์ได้เลย
- [Effective Go](https://go.dev/doc/effective_go) — แนะนำการเขียน Go แบบ idiomatic
- [Go by Example](https://gobyexample.com/) — ตัวอย่างโค้ดสั้น ๆ รันได้
- [Go Specification](https://go.dev/ref/spec) — เอกสารอ้างอิงภาษา
- [Standard library docs](https://pkg.go.dev/std) — เอกสาร package มาตรฐาน

## การร่วมพัฒนา

อยากร่วมพัฒนารีโปนี้ ทำตามขั้นตอนนี้:

1. Fork รีโป
2. สร้าง branch ใหม่สำหรับฟีเจอร์หรือ bug fix ที่จะแก้
3. แก้โค้ดและ commit
4. Push ขึ้น fork ของคุณ
5. ส่ง Pull Request

## License

โปรเจกต์นี้ใช้ [MIT License](LICENSE) สามารถนำโค้ดไปใช้อ้างอิงหรือเป็นจุดเริ่มต้นของโปรเจกต์ตัวเองได้
