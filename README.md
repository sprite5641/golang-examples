# Go Example Code

This repository contains example code written in Go (Golang) to demonstrate various concepts and techniques. Each example is self-contained and can be used as a starting point for your own Go projects.

## Table of Contents

1. [Installation](#installation)
2. [Go Basics Crash Course](#go-basics-crash-course)
   - [Hello, World](#hello-world)
   - [Variables and Types](#variables-and-types)
   - [Control Flow](#control-flow)
   - [Functions](#functions)
   - [Collections: Arrays, Slices, Maps](#collections-arrays-slices-maps)
   - [Structs and Methods](#structs-and-methods)
   - [Pointers](#pointers)
   - [Interfaces](#interfaces)
   - [Error Handling](#error-handling)
   - [Packages and Modules](#packages-and-modules)
3. [How to Run the Examples](#how-to-run-the-examples)
4. [Examples](#examples)
   - [Example 1: Goroutines](#example-1-Goroutines)
   - [Example 2: Channels](#example-2-Channels)
   - [Example 3: WaitGroup](#example-3-WaitGroup)
   - [Example 4: SelectStatement](#example-4-SelectStatement)
   - [Example 5: BufferedChannels](#example-5-BufferedChannels)
   - [Example 6: Context](#example-6-Context)
   - [Example 7: Errors](#example-7-Errors)
   - [Example 8: WorkerPool](#example-8-WorkerPool)
   - [Example 9: Mutex and Shared State](#example-9-Mutex-and-Shared-State)
   - [Example 10: Atomic Operations](#example-10-Atomic-Operations)
   - [Example 11: Rate Limiting with time.Ticker](#example-11-Rate-Limiting-with-time.Ticker)
   - [Example 12: Defer](#example-12-Defer)
   - [Example 13: Panic and Recover](#example-13-Panic-and-Recover)
   - [Example 14: Custom Types and Methods](#example-14-Custom-Types-and-Methods)
   - [Example 15: JSON Marshaling and Unmarshaling](#example-15-JSON-Marshaling-and-Unmarshaling)
   - [Example 16: File I/O](#example-16-File-I/O)
   - [Example 17: Generics](#example-17-Generics)
5. [Practice Exercises](#practice-exercises)
6. [Suggested Learning Path](#suggested-learning-path)
7. [Further Reading](#further-reading)
8. [Contributing](#contributing)
9. [License](#license)

## Installation

To run the example code, make sure you have Go installed on your system. You can download and install Go from the official website: https://golang.org/

Once Go is installed, clone this repository to your local machine using the following command:

```
git clone https://github.com/sprite5641/golang-examples.git
```

Verify your installation:

```
go version
```

## Go Basics Crash Course

This section gives you the minimum Go knowledge you need to read and write the examples in this repo. If you already know Go, skip ahead to [Examples](#examples).

### Hello, World

Every Go program starts from a `main` function inside a `main` package. Save the following as `hello.go`:

```go
package main

import "fmt"

func main() {
    fmt.Println("Hello, Go!")
}
```

Run it:

```
go run hello.go
```

### Variables and Types

Go is statically typed. You can declare variables explicitly, or let the compiler infer the type with `:=`.

```go
var name string = "Ada"   // explicit
var age = 30              // inferred
city := "Bangkok"         // short form, only inside functions

const Pi = 3.14159        // constants

// Common built-in types:
// bool, string,
// int, int8, int16, int32, int64,
// uint, byte (uint8), rune (int32),
// float32, float64,
// complex64, complex128
```

Zero values are guaranteed: `0` for numbers, `""` for strings, `false` for bools, `nil` for pointers/maps/slices/channels/interfaces.

### Control Flow

Go has only `if`, `for`, and `switch` — no `while`, no `do-while`.

```go
// if (no parentheses, braces required)
if age >= 18 {
    fmt.Println("adult")
} else if age >= 13 {
    fmt.Println("teen")
} else {
    fmt.Println("child")
}

// for is the only loop
for i := 0; i < 5; i++ { ... }   // classic
for x < 10 { x++ }               // while-style
for { break }                    // infinite

// range iterates over slice/map/string/channel
nums := []int{10, 20, 30}
for index, value := range nums {
    fmt.Println(index, value)
}

// switch: no fallthrough by default
switch day {
case "Sat", "Sun":
    fmt.Println("weekend")
default:
    fmt.Println("weekday")
}
```

### Functions

Functions can return multiple values — Go uses this everywhere for `(result, error)` pairs.

```go
func add(a, b int) int {
    return a + b
}

func divide(a, b float64) (float64, error) {
    if b == 0 {
        return 0, fmt.Errorf("divide by zero")
    }
    return a / b, nil
}

// Named return values + naked return
func split(sum int) (x, y int) {
    x = sum * 4 / 9
    y = sum - x
    return
}

// Variadic
func sum(nums ...int) int {
    total := 0
    for _, n := range nums {
        total += n
    }
    return total
}
```

### Collections: Arrays, Slices, Maps

```go
// Array (fixed length, rarely used directly)
var arr [3]int = [3]int{1, 2, 3}

// Slice (dynamic, what you'll use 95% of the time)
nums := []int{1, 2, 3}
nums = append(nums, 4, 5)
first := nums[0]
sub   := nums[1:3]   // [2 3]
fmt.Println(len(nums), cap(nums))

// Map
ages := map[string]int{"Ada": 30, "Bob": 25}
ages["Cy"] = 40
v, ok := ages["Bob"]   // ok == true if key exists
delete(ages, "Ada")
```

### Structs and Methods

Go has no classes. Group data with `struct`, attach behavior with methods.

```go
type User struct {
    Name string
    Age  int
}

// Method with value receiver
func (u User) Greet() string {
    return "Hi, I'm " + u.Name
}

// Method with pointer receiver (can mutate)
func (u *User) Birthday() {
    u.Age++
}

u := User{Name: "Ada", Age: 30}
fmt.Println(u.Greet())
u.Birthday()
```

Use a pointer receiver when the method needs to modify the receiver, or when the struct is large.

### Pointers

```go
x := 10
p := &x        // pointer to x
fmt.Println(*p) // dereference -> 10
*p = 20
fmt.Println(x)  // 20
```

No pointer arithmetic. `nil` is the zero value for pointers.

### Interfaces

Interfaces are satisfied implicitly — no `implements` keyword. If a type has the required methods, it satisfies the interface.

```go
type Stringer interface {
    String() string
}

type Point struct{ X, Y int }

func (p Point) String() string {
    return fmt.Sprintf("(%d, %d)", p.X, p.Y)
}

func print(s Stringer) {
    fmt.Println(s.String())
}

print(Point{1, 2}) // works because Point has String()
```

The empty interface `interface{}` (or `any` in Go 1.18+) holds any value.

### Error Handling

Go uses explicit return values, not exceptions.

```go
import (
    "errors"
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
        fmt.Println("error:", err)
        return
    }
    fmt.Println(string(data))
}

// Sentinel errors
var ErrNotFound = errors.New("not found")
```

The idiomatic pattern is:

```go
result, err := doSomething()
if err != nil {
    // handle error
}
```

`panic` is for unrecoverable bugs only — see [Example 13](#example-13-Panic-and-Recover).

### Packages and Modules

Every `.go` file starts with a `package` declaration. Group related files in a folder = one package. Use Go modules to manage dependencies:

```
go mod init github.com/yourname/yourproject
go get github.com/some/dependency
go mod tidy
```

Identifiers starting with an **uppercase** letter are exported (public). Lowercase names are package-private.

## How to Run the Examples

Each example folder contains a self-contained `main.go`. To run any example:

```
cd 01-Goroutines
go run main.go
```

Or build a binary:

```
go build -o app main.go
./app
```

Useful commands while learning:

```
go fmt ./...      # auto-format all code
go vet ./...      # static analysis to catch suspicious code
go test ./...     # run tests
go doc fmt.Println  # show docs for any symbol
```

## Examples

This repository contains the following examples:

### Example 1: Goroutines

This example demonstrates how to use goroutines to perform concurrent operations. It includes examples of creating goroutines, passing arguments to goroutines, and waiting for goroutines to finish.

### Example 2: Channels

This example demonstrates how to use channels to communicate between goroutines. It includes examples of creating channels, sending values to channels, and receiving values from channels.

### Example 3: WaitGroup

This example demonstrates how to use a WaitGroup to wait for goroutines to finish. It includes examples of creating a WaitGroup, adding goroutines to a WaitGroup, and waiting for goroutines to finish.

### Example 4: SelectStatement

This example demonstrates how to use a select statement to receive values from multiple channels. It includes examples of creating channels, sending values to channels, and receiving values from channels.

### Example 5: BufferedChannels

This example demonstrates how to use buffered channels to send and receive multiple values. It includes examples of creating buffered channels, sending values to buffered channels, and receiving values from buffered channels.

### Example 6: Context

This example demonstrates how to use a context to cancel goroutines. It includes examples of creating a context, passing a context to goroutines, and canceling goroutines.

### Example 7: Errors

This example demonstrates how to use errors to handle unexpected conditions. It includes examples of creating errors, checking for errors, and handling errors.

### Example 8: WorkerPool

This example demonstrates how to use a worker pool to perform concurrent operations. It includes examples of creating a worker pool, adding tasks to a worker pool, and waiting for tasks to finish.


### Example 9: Mutex and Shared State

This example demonstrates how to use a mutex to protect shared resources from concurrent access. It includes examples of creating a mutex, using the mutex to protect critical sections of code, and avoiding race conditions.

### Example 10: Atomic Operations

This example demonstrates how to use atomic operations to perform safe and efficient updates to shared variables without the need for locks.

### Example 11: Rate Limiting with time.Ticker

This example demonstrates how to use a ticker to limit the rate of execution of certain operations.

### Example 12: Defer

This example demonstrates how to use the defer statement to ensure that a function call is executed when the surrounding function exits, regardless of the control flow.

### Example 13: Panic and Recover

This example demonstrates how to use the panic and recover mechanisms to handle exceptional situations gracefully.

### Example 14: Custom Types and Methods

This example demonstrates how to define custom types and methods on them.

### Example 15: JSON Marshaling and Unmarshaling

This example demonstrates how to marshal Go structs into JSON and unmarshal JSON into Go structs.

### Example 16: File I/O

This example demonstrates how to read and write files in Go.

### Example 17: Generics

This example demonstrates how to use generic in Go.

## Practice Exercises

Try these on your own — read the relevant example only after attempting. Each one should fit in 20–60 lines.

1. **FizzBuzz** — Print 1 to 100. Replace multiples of 3 with `Fizz`, multiples of 5 with `Buzz`, multiples of both with `FizzBuzz`. *(uses: for, if, fmt)*
2. **Word counter** — Read a string and return a `map[string]int` counting how often each word appears. *(uses: strings.Fields, map, range)*
3. **Reverse a slice** — Write `func Reverse[T any](s []T) []T` that returns a new reversed slice. *(uses: generics, slices — see Example 17)*
4. **Safe divider** — Write `func Divide(a, b float64) (float64, error)` that returns an error when `b == 0`. *(uses: errors — see Example 7)*
5. **Bank account** — Define a `type Account struct` with `Deposit`, `Withdraw`, and `Balance` methods. Make `Withdraw` return an error if the balance would go negative. *(uses: structs, methods, errors — see Example 14)*
6. **Concurrent downloader** — Given a `[]string` of URLs, fetch each one concurrently using goroutines and a `sync.WaitGroup`, and print the status code of each. *(uses: goroutines, WaitGroup — see Examples 1 & 3)*
7. **Producer/Consumer** — One goroutine sends integers 1..10 into a channel; another reads and prints them. Close the channel correctly. *(uses: channels — see Example 2)*
8. **Worker pool** — Spawn `N` workers that read jobs from a channel, do some work, and write results to another channel. *(uses: worker pool — see Example 8)*
9. **JSON config loader** — Define a `Config` struct, read `config.json` from disk, and unmarshal it. *(uses: encoding/json, os — see Examples 15 & 16)*
10. **Rate-limited API caller** — Make calls to a list of URLs but limit yourself to N requests per second. *(uses: time.Ticker — see Example 11)*

## Suggested Learning Path

If you're new to Go, we recommend tackling the examples in this order:

1. **Foundations** → Read the [Go Basics Crash Course](#go-basics-crash-course), then do exercises 1, 2, 3.
2. **Errors & types** → Examples 7, 12, 13, 14. Then exercises 4, 5.
3. **Working with data** → Examples 15, 16, 17. Then exercise 9.
4. **Concurrency basics** → Examples 1, 2, 3. Then exercises 6, 7.
5. **Concurrency in depth** → Examples 4, 5, 6, 8. Then exercise 8.
6. **Synchronization & performance** → Examples 9, 10, 11. Then exercise 10.

After finishing, you should be comfortable building a small CLI tool, a simple HTTP server, or a concurrent data-processing pipeline.

## Further Reading

- [A Tour of Go](https://go.dev/tour/) — official interactive tutorial
- [Effective Go](https://go.dev/doc/effective_go) — idiomatic style guide
- [Go by Example](https://gobyexample.com/) — short runnable snippets
- [The Go Programming Language Specification](https://go.dev/ref/spec) — reference
- [Standard library docs](https://pkg.go.dev/std)

## Contributing

If you would like to contribute to this project, you can follow these steps:

1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Make your changes and commit them.
4. Push your changes to your fork.
5. Submit a pull request.

## License

This project is licensed under the [MIT License](LICENSE). Feel free to use the code in this repository as a reference or starting point for your own Go projects.