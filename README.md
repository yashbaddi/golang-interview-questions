# Go Questions

From basic to advanced: build an intuitive mental model of Go through progressive questions, subtle variations, and recurring concepts.

All code snippets are verified against Go 1.22+ (tested on Go 1.27.1). Read each question and click **Answer** to reveal the correct answer and explanation.

---

### 1. What will this code output?

```go
package main

import "fmt"

func main() {
	a := []int{1, 2, 3}
	b := a
	b[0] = 100

	fmt.Println(a)
}
```

**A:** `[1 2 3]`

**B:** `[100 2 3]`

**C:** Compilation error

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

A slice in Go is not the array itself—it is a small header `(pointer, length, capacity)` describing a view into an underlying backing array.

Assigning `b := a` copies that header, not the elements. Both `a` and `b` point to the same backing array, so setting `b[0] = 100` also changes `a[0]`.

- **A** is incorrect because slice assignment does not copy the underlying elements.
- **C** is incorrect because slice assignment and indexing are valid.
- **D** is incorrect because index `0` is within bounds (`len == 3`).

</details>

---

### 2. What will this code output?

```go
package main

import "fmt"

func main() {
	x := 10
	if true {
		x := 20
		fmt.Print(x, " ")
	}
	fmt.Println(x)
}
```

**A:** `20 20`

**B:** `10 10`

**C:** `20 10`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

In Go, `:=` declares a new variable in the current block scope. Inside the `if` block, `x := 20` creates a brand-new `x` that **shadows** the outer `x` until the `if` block ends.

The outer `x` is untouched, so after the block finishes, `fmt.Println(x)` prints `10`. To reassign the outer variable instead, you would write `x = 20`.

- **A** is incorrect because `:=` inside an inner block does not mutate the outer `x`.
- **B** is incorrect because the inner `fmt.Print` resolves `x` to the inner shadowed variable (`20`).
- **D** is incorrect because shadowing variables in inner blocks is legal in Go.

</details>

---

### 3. What will this code output?

```go
package main

import "fmt"

func main() {
	a := [3]int{1, 2, 3}
	b := a
	b[0] = 100

	fmt.Println(a)
}
```

**A:** `[1 2 3]`

**B:** `[100 2 3]`

**C:** Compilation error

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Notice the `[3]int` instead of `[]int` from Question 1. Adding a fixed length turns `a` from a slice into an **array**.

In Go, arrays are value types—the variable holds the elements directly rather than a pointer to a backing array. Assigning `b := a` copies all three integers into a separate array, so modifying `b[0]` leaves `a` unchanged as `[1 2 3]`.

- **B** is incorrect because arrays are copied by value, unlike slices.
- **C** is incorrect because `[3]int` assignment between arrays of identical length and element type is valid.
- **D** is incorrect because index `0` is within bounds.

</details>

---

### 4. What will this code output?

```go
package main

import "fmt"

func main() {
	var s []int
	var m map[string]int

	fmt.Println(s == nil, m == nil, len(s), len(m))
}
```

**A:** `false false 0 0`

**B:** Runtime panic

**C:** `true false 0 0`

**D:** `true true 0 0`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

In Go, variables declared without an explicit value receive their **zero value**. For both slices (`[]int`) and maps (`map[string]int`), the zero value is `nil`—meaning no backing storage has been allocated yet.

Calling `len()` on a `nil` slice or a `nil` map is completely safe and returns `0`.

- **A** and **C** are incorrect because uninitialized slices and maps are `nil`, not empty allocated containers (such as `[]int{}` or `map[string]int{}`).
- **B** is incorrect because `len()` never panics on `nil` slices or maps.

</details>

---

### 5. What will this code output?

```go
package main

import "fmt"

func main() {
	const n = 5
	var a int = n
	var b float64 = n

	fmt.Println(a, b)
}
```

**A:** Compilation error

**B:** `5 5.0`

**C:** `5 5`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

`const n = 5` is an **untyped constant**. Untyped constants in Go do not yet have a fixed concrete type; instead, they carry high-precision value semantics and automatically adapt to whatever compatible type the context requires.

Here, `n` becomes `int` when assigned to `a` and `float64` when assigned to `b`. `fmt.Println` formats a `float64` with value `5.0` as `5`, producing `5 5`.

- **A** is incorrect because untyped integer constants can initialize `float64` variables without an explicit conversion.
- **B** is incorrect because `fmt.Println` omits trailing `.0` for whole-number floats.
- **D** is incorrect because conversions happen at compile time.

</details>

---

### 6. What will this code output?

```go
package main

import "fmt"

func main() {
	a := make([]int, 2, 4)
	a[0], a[1] = 1, 2

	b := append(a, 3)
	b[0] = 100

	fmt.Println(a, b)
}
```

**A:** `[100 2] [100 2 3]`

**B:** `[1 2] [100 2 3]`

**C:** `[100 2 3] [100 2 3]`

**D:** `[1 2 3] [100 2 3]`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`make([]int, 2, 4)` creates a slice `a` with length `2` and capacity `4`—meaning its backing array already has room for 4 integers.

When `append(a, 3)` runs, there is spare capacity (`len 2 < cap 4`), so `append` does **not** allocate a new array. Instead, it writes `3` into slot `2` of the existing backing array and returns a new slice header `b` with `len=3, cap=4` pointing to that **same** backing array.

Because `a` and `b` still share the backing array, `b[0] = 100` updates `a[0]` too, while `a`'s length remains `2`.

- **B** is incorrect because `append` reused `a`'s backing array.
- **C** and **D** are incorrect because `append` returns a new slice header; `a`'s own `len` is still `2`.

</details>

---

### 7. What will this code output?

```go
package main

import "fmt"

func main() {
	var m map[string]int
	fmt.Println(m["a"])
	m["a"] = 1
}
```

**A:** `0` followed by `1`

**B:** Compilation error

**C:** Runtime panic on `m["a"]`

**D:** `0` followed by a runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

As seen in Question 4, an uninitialized map `m` is `nil`. Reading from a `nil` map is safe in Go and simply returns the zero value of the value type (`0` for `int`).

However, **writing** to a `nil` map (`m["a"] = 1`) causes a runtime panic (`assignment to entry in nil map`) because no hash table has been allocated to store keys. Always initialize a map with `make(...)` or a map literal `{}` before inserting entries.

- **A** is incorrect because a `nil` map cannot store new entries.
- **B** is incorrect because `nil` state is only known at runtime.
- **C** is incorrect because map lookups on `nil` maps never panic.

</details>

---

### 8. What will this code output?

```go
package main

import "fmt"

func main() {
	const n int = 5
	var a int = n
	var b float64 = n

	fmt.Println(a, b)
}
```

**A:** `5 5`

**B:** Compilation error

**C:** `5 5.0`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Compare this directly with Question 5: the only change is adding `int` to `const n int = 5`.

That makes `n` a **typed constant**. Unlike an untyped constant, a typed constant behaves like a fixed type (`int`) and loses its flexibility to adapt implicitly. Go never performs implicit numeric conversions between distinct types, so `var b float64 = n` fails to compile (`cannot use n (constant 5 of type int) as float64 value`).

- **A**, **C**, and **D** are incorrect because the code does not compile without an explicit `float64(n)` conversion.

</details>

---

### 9. What will this code output?

```go
package main

import "fmt"

func main() {
	a := make([]int, 2, 2)
	a[0], a[1] = 1, 2

	b := append(a, 3)
	b[0] = 100

	fmt.Println(a, b)
}
```

**A:** `[1 2] [100 2 3]`

**B:** `[100 2] [100 2 3]`

**C:** `[1 2 3] [100 2 3]`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Look at the single change from Question 6: `make([]int, 2, 2)` instead of `make([]int, 2, 4)`.

Here `a` has `len == cap == 2`, so its backing array is completely full. When `append(a, 3)` runs, there is no room left, so Go allocates a **new, larger backing array**, copies `[1, 2]` into it, appends `3`, and returns `b` pointing to the new array.

Because `a` and `b` now point to **different** backing arrays, `b[0] = 100` leaves `a` untouched as `[1 2]`.

- **B** is incorrect because `b` no longer shares `a`'s backing array after reallocation.
- **C** is incorrect because `a`'s length is still `2`.
- **D** is incorrect because `append` automatically grows slices when capacity is exceeded.

</details>

---

### 10. What will this code output?

```go
package main

import "fmt"

func main() {
	x, y := 1, 2
	y, z := 20, 3

	fmt.Println(x, y, z)
}
```

**A:** Runtime panic

**B:** `1 2 3`

**C:** Compilation error: `y` redeclared

**D:** `1 20 3`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

In Go, `:=` does not always declare every variable on the left-hand side. In the **same** block scope, `:=` is allowed to reuse existing variables as long as at least one **new** variable is being declared (`z`).

Here, `y` is reassigned to `20` (not shadowed, because it's in the same scope as Question 2's outer `y`), while `z` is newly declared as `3`. Note that this is why `val, err := ...` followed by `other, err := ...` in the same function works smoothly.

- **A** is incorrect because variable declarations are resolved at compile time.
- **B** is incorrect because `y` is updated to `20`.
- **C** is incorrect because `z` is a new variable in the same scope, making redeclaration of `y` legal.

</details>

---

### 11. What will this code output?

```go
package main

import "fmt"

func incVal(x int) {
	x++
}

func incPtr(x *int) {
	*x++
}

func main() {
	n := 10
	incVal(n)
	incPtr(&n)
	fmt.Println(n)
}
```

**A:** `10`

**B:** `11`

**C:** `12`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Every argument in Go is passed **by value** (a copy).
- `incVal(n)` receives a copy of `n`'s integer value (`10`), increments that copy to `11`, and discards it—leaving `main`'s `n` at `10`.
- `incPtr(&n)` receives a copy of the **memory address** of `n`. Dereferencing `*x++` follows that address back to `n` in `main`, incrementing it from `10` to `11`.

- **A** is incorrect because `incPtr(&n)` mutates `n` through its pointer.
- **C** is incorrect because `incVal(n)` only modifies a local copy.
- **D** is incorrect because pointer dereferencing with `*x++` is valid.

</details>

---

### 12. What will this code output?

```go
package main

import "fmt"

func main() {
	m := map[string]int{"a": 0}

	v1, ok1 := m["a"]
	v2, ok2 := m["b"]

	fmt.Println(v1, ok1, v2, ok2)
}
```

**A:** `0 true 0 true`

**B:** `0 false 0 false`

**C:** `0 true 0 false`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Looking up a missing key in a map does not fail—it returns the value type's zero value (`0` for `int`). That means `m["a"]` and `m["b"]` both evaluate to `0`, even though `"a"` is in the map and `"b"` is not.

Go's two-value **comma-ok** lookup (`v, ok := m[k]`) solves this ambiguity: `ok1` is `true` because `"a"` exists, while `ok2` is `false` because `"b"` is absent.

- **A** and **B** are incorrect because `"a"` is present while `"b"` is missing.
- **D** is incorrect because reading a missing key from a map never panics.

</details>

---

### 13. What will this code output?

```go
package main

import "fmt"

func main() {
	s := "Go🚀"
	fmt.Println(len(s))
}
```

**A:** `3`

**B:** `4`

**C:** `7`

**D:** `6`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

In Go, a `string` is a read-only slice of **bytes** (usually UTF-8 encoded), not an array of characters. Calling `len(s)` returns the number of **bytes**, not the number of Unicode characters (runes).

In UTF-8, `'G'` takes 1 byte, `'o'` takes 1 byte, and `'🚀'` takes 4 bytes, totaling `1 + 1 + 4 = 6` bytes.

- **A** is incorrect because `3` is the number of runes (`utf8.RuneCountInString(s)`), not bytes.
- **B** and **C** are incorrect UTF-8 byte counts for `"Go🚀"`.

</details>

---

### 14. What will this code output?

```go
package main

import "fmt"

func setFirst(s []int) {
	s[0] = 100
}

func main() {
	a := []int{1, 2, 3}
	setFirst(a)
	fmt.Println(a)
}
```

**A:** `[1 2 3]`

**B:** `[100 2 3]`

**C:** Compilation error

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Combining Question 1 (slice headers) and Question 11 (pass by value): when `a` is passed to `setFirst(s []int)`, Go passes a **copy of the slice header**.

Even though `s` is a copy of `a`'s header, its internal data pointer still points to the **same backing array** as `a`. Writing `s[0] = 100` modifies that shared array, so `a` becomes `[100 2 3]`.

- **A** is incorrect because copying a slice header does not copy the backing array.
- **C** and **D** are incorrect because `s` has length `3` and index `0` is valid.

</details>

---

### 15. What will this code output?

```go
package main

import "fmt"

type point struct {
	x, y int
}

func main() {
	p1 := point{1, 2}
	p2 := p1
	p2.x = 100

	fmt.Println(p1.x, p2.x)
}
```

**A:** `100 100`

**B:** `1 1`

**C:** `1 100`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Just like arrays (Question 3), structs in Go are **value types**. Assigning `p2 := p1` copies all of `p1`'s fields into a separate struct `p2`.

Modifying `p2.x = 100` only updates `p2`, leaving `p1.x` as `1`. (The same happens when passing a struct by value to a function—unless you pass `&p1`.)

- **A** is incorrect because struct assignment copies values rather than sharing a reference.
- **B** is incorrect because `p2.x` was changed to `100`.
- **D** is incorrect because struct copy assignment is standard Go.

</details>

---

### 16. What will this code output?

```go
package main

import "fmt"

func main() {
	var a uint8 = 255
	a++
	fmt.Println(a)
}
```

**A:** `0`

**B:** `256`

**C:** Compilation error

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

In Go, fixed-width integer arithmetic wraps around silently on overflow using modular (two's complement) arithmetic. A `uint8` represents values from `0` through `255`, so incrementing `255` wraps back around to `0`.

- **B** is incorrect because `256` cannot fit in 8 bits.
- **C** is incorrect because variable overflow happens at runtime, not compile time.
- **D** is incorrect because Go does not panic on integer overflow.

</details>

---

### 17. What will this code output?

```go
package main

import "fmt"

func addItem(s []int) {
	s = append(s, 99)
}

func main() {
	a := make([]int, 2, 4)
	a[0], a[1] = 1, 2

	addItem(a)
	fmt.Println(a, a[:3])
}
```

**A:** `[1 2 99] [1 2 99]`

**B:** `[1 2] [1 2 99]`

**C:** `[1 2] [1 2 0]`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

This combines Question 6 (`append` within capacity) and Question 14 (passing a slice header by value):
1. `addItem(a)` receives a **copy** of `a`'s slice header (`len=2, cap=4`).
2. Because `cap` is `4`, `append(s, 99)` writes `99` into slot `2` of the **shared backing array** and updates `addItem`'s local copy of `s` to `len=3`.
3. However, `a` in `main` still has its own header with `len=2`, so `fmt.Println(a)` prints `[1 2]`.
4. Reslicing `a[:3]` exposes slot `2` of that shared backing array—revealing the `99` written by `addItem`!

- **A** is incorrect because `addItem`'s reassignment `s = append(...)` only updates its local slice header.
- **C** is incorrect because `append` wrote `99` into the shared backing array.
- **D** is incorrect because `a[:3]` is within `cap(a) == 4`.

</details>

---

### 18. What will this code output?

```go
package main

import "fmt"

func main() {
	for i, r := range "Go🚀" {
		fmt.Printf("%d:%c ", i, r)
	}
}
```

**A:** `0:G 1:o 3:🚀 `

**B:** `0:G 1:o 2:🚀 3:  `

**C:** `0:G 1:o 2:🚀 `

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

In Question 13, `len("Go🚀")` was `6` bytes. Here, `for range` over a string automatically decodes UTF-8 into Unicode **runes** (`rune` is an alias for `int32`), rather than iterating raw bytes.

The index `i` is the **starting byte offset** of each rune: `'G'` starts at byte `0` (1 byte), `'o'` starts at byte `1` (1 byte), and `'🚀'` starts at byte `2` (4 bytes). If there were another character after `'🚀'`, its index would be `6`.

- **A** is incorrect because `'G'` and `'o'` are each 1 byte, so `'🚀'` starts at byte `2`.
- **B** is incorrect because `for range` yields one iteration per rune, not per byte.
- **D** is incorrect because ranging over strings is standard Go.

</details>

---

### 19. What will this code output?

```go
package main

import "fmt"

func main() {
	const a uint8 = 255 + 1
	fmt.Println(a)
}
```

**A:** Compilation error

**B:** `256`

**C:** `0`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Compare this with Question 16 (`var a uint8 = 255; a++` wrapping to `0`).

Here, `255 + 1` is a **constant expression** evaluated by the compiler at arbitrary precision (`256`), and you are trying to assign it to a `uint8` constant. Unlike runtime integer variables, constants never wrap around on overflow—the compiler rejects `256` because it overflows `uint8` (`constant 256 overflows uint8`).

- **B** and **D** are incorrect because compilation fails before the program can run.
- **C** is incorrect because compile-time constant evaluation does not perform modular wraparound.

</details>

---

### 20. What will this code output?

```go
package main

import "fmt"

func main() {
	for i := 1; i <= 3; i++ {
		defer fmt.Print(i)
	}
	fmt.Print("0")
}
```

**A:** `1230`

**B:** `0123`

**C:** `3210`

**D:** `0321`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

`defer` schedules a function call to run right before the surrounding function (`main`) returns. Each `defer` pushes its call onto a stack, so deferred calls execute in **LIFO** (last-in, first-out) order.

First, the loop registers `fmt.Print(1)`, `fmt.Print(2)`, `fmt.Print(3)`. Next, `fmt.Print("0")` prints `0`. Finally, as `main` returns, the deferred calls unwind in reverse order: `3`, `2`, `1`, producing `0321`.

- **A** and **C** are incorrect because deferred calls do not run until `main` is returning.
- **B** is incorrect because `defer` executes in LIFO order, not FIFO.

</details>

---

### 21. What will this code output?

```go
package main

import "fmt"

func addItem(s []int) []int {
	return append(s, 3)
}

func main() {
	a := []int{1, 2}
	b := addItem(a)
	b[0] = 100

	fmt.Println(a, b)
}
```

**A:** `[100 2] [100 2 3]`

**B:** `[1 2 3] [100 2 3]`

**C:** `[1 2] [100 2 3]`

**D:** `[1 2] [1 2 3]`

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Why did returning the slice still leave `a` as `[1 2]`? Look at how `a` was created: `[]int{1, 2}` has `len == 2` and `cap == 2`.

Inside `addItem`, `append(s, 3)` exceeds `cap == 2`, allocates a **new** backing array for `[1 2 3]`, and returns that new slice header as `b`. Setting `b[0] = 100` modifies `b`'s new backing array, while `a` still points to the original `[1 2]` array. (Notice: in Go, callers typically assign `a = addItem(a)` precisely because `append` may return a new backing array!)

- **A** is incorrect because `a` was full (`cap == 2`), forcing `append` to allocate a new array.
- **B** is incorrect because `a` was never reassigned.
- **D** is incorrect because `b[0]` was updated to `100`.

</details>

---

### 22. What will this code output?

```go
package main

import "fmt"

const (
	A = iota
	_
	B
	C = 10
	D = iota
)

func main() {
	fmt.Println(A, B, C, D)
}
```

**A:** `0 2 10 4`

**B:** `0 1 10 2`

**C:** `0 2 10 3`

**D:** `1 3 10 5`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`iota` is Go's untyped constant generator. It resets to `0` at the start of each `const` block and increments by `1` for every constant specification line (`ConstSpec`) in that block—even lines with `_` or lines that assign an explicit value without referencing `iota`.

Line by line:
- `A = iota` -> `0` (`iota` = 0)
- `_` -> skipped (`iota` = 1)
- `B` -> inherits `= iota` (`2`)
- `C = 10` -> `10` (`iota` = 3)
- `D = iota` -> `4`

- **B** and **C** are incorrect because `_` and `C = 10` still advance `iota`.
- **D** is incorrect because `iota` starts at `0`, not `1`.

</details>

---

### 23. What will this code output?

```go
package main

import "fmt"

type item struct {
	val int
}

func main() {
	items := []item{{1}, {2}}
	for _, it := range items {
		it.val *= 10
	}
	fmt.Println(items)
}
```

**A:** `[{10} {20}]`

**B:** Compilation error

**C:** `[{10} {2}]`

**D:** `[{1} {2}]`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

In a `for range` loop over a slice, the second loop variable (`it`) receives a **copy** of each element. Because `item` is a struct (value type, Question 15), `it` is a separate copy of each struct in `items`.

Mutating `it.val *= 10` updates only the temporary copy `it`, leaving the original structs inside `items` untouched. To mutate the slice elements in place, index directly with `items[i].val *= 10` or store pointers `[]*item`.

- **A** and **C** are incorrect because `it` is a value copy, not a reference to the slice element.
- **B** is incorrect because modifying loop variables is valid Go.

</details>

---

### 24. What will this code output?

```go
package main

import "fmt"

func main() {
	x := 1
	defer fmt.Println(x)
	x = 2
	fmt.Println(x)
}
```

**A:** `2` then `2`

**B:** `2` then `1`

**C:** `1` then `2`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

While a `defer`red function *executes* when the surrounding function returns, its **arguments are evaluated immediately** when the `defer` statement runs.

When `defer fmt.Println(x)` is executed, `x` is `1`, so `1` is captured as the argument. Next, `x = 2` runs and `fmt.Println(x)` prints `2`. Finally, `main` returns and the deferred call prints the saved `1`.

- **A** is incorrect because `x` is evaluated when `defer` is registered, not when `main` returns.
- **C** is incorrect because deferred calls run after `main`'s body completes.
- **D** is incorrect because reassigning `x` after `defer` is valid.

</details>

---

### 25. What will this code output?

```go
package main

import "fmt"

func update(m map[string]int) {
	m["a"] = 100
	m = nil
}

func main() {
	m := map[string]int{"a": 1}
	update(m)
	fmt.Println(m == nil, m["a"])
}
```

**A:** `false 100`

**B:** `false 1`

**C:** `true 0`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Compare this with passing a slice to a function (Question 17): a `map` variable is internally a pointer to a runtime hash table structure (`hmap`).

Passing `m` to `update` copies that map pointer by value. Both `main`'s `m` and `update`'s `m` point to the **same** hash table, so `m["a"] = 100` mutates the caller's map. However, `m = nil` only overwrites `update`'s local copy of the pointer, leaving `main`'s `m` non-nil with `"a": 100`.

- **B** is incorrect because `m["a"] = 100` mutated the shared underlying hash table.
- **C** is incorrect because `m = nil` inside `update` does not affect the caller's variable `m`.
- **D** is incorrect because `main`'s `m` is not `nil`.

</details>

---

### 26. What will this code output?

```go
package main

import "fmt"

func main() {
	a := []int{1, 2, 3, 4}
	b := a[1:3]
	c := a[2:4]

	b[1] = 99
	fmt.Println(a, c)
}
```

**A:** `[1 2 3 4] [3 4]`

**B:** `[1 2 99 4] [3 4]`

**C:** Runtime panic

**D:** `[1 2 99 4] [99 4]`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Slicing an existing slice (`a[1:3]` and `a[2:4]`) does **not** copy elements—both `b` and `c` create slice headers pointing into `a`'s backing array:
- `b` covers indices `1` and `2` of `a` (`[2 3]`).
- `c` covers indices `2` and `3` of `a` (`[3 4]`).

Because index `1` of `b` is index `2` of `a`—which is also index `0` of `c`—assigning `b[1] = 99` updates all three overlapping slices simultaneously.

- **A** and **B** are incorrect because `a`, `b`, and `c` share overlapping regions of the same backing array.
- **C** is incorrect because all indices are within bounds.

</details>

---

### 27. What will this code output?

```go
package main

import "fmt"

func main() {
	x := 10
	fn := func() int {
		return x
	}
	x = 25
	fmt.Println(fn())
}
```

**A:** `10`

**B:** `25`

**C:** `0`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

An anonymous function that references variables from an enclosing scope is a **closure**. In Go, closures capture outer variables **by reference**, not by taking a snapshot of their value when the closure is created.

When `x` is updated to `25`, `fn()` reads the live `x` variable and returns `25`.

- **A** is incorrect because `x` is not copied at the time `fn` is defined.
- **C** and **D** are incorrect because `fn` accesses the shared `x`.

</details>

---

### 28. What will this code output?

```go
package main

import "fmt"

func main() {
	n := 2
	switch n {
	case 1:
		fmt.Print("1 ")
	case 2:
		fmt.Print("2 ")
		fallthrough
	case 3:
		fmt.Print("3 ")
	default:
		fmt.Print("default")
	}
}
```

**A:** `2`

**B:** `2 3 default`

**C:** `2 3 `

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Unlike C or JavaScript, Go's `switch` cases break automatically at the end of each case—you don't write `break`.

If you explicitly write `fallthrough` as the last statement of a case, control jumps directly into the body of the immediately following case (`case 3`) **without evaluating `case 3`'s condition**. Because `case 3` does not have `fallthrough`, execution stops after printing `3 `.

- **A** is incorrect because `fallthrough` forces execution into `case 3`.
- **B** is incorrect because `fallthrough` only applies to the single next case.
- **D** is incorrect because `fallthrough` is valid in non-final cases.

</details>

---

### 29. What will this code output?

```go
package main

import "fmt"

func main() {
	a := []int{1, 2, 3, 4}
	b := a[1:3]
	b = append(b, 99)

	fmt.Println(a)
}
```

**A:** `[1 2 3 4]`

**B:** `[1 2 3 4 99]`

**C:** `[1 2 99 4]`

**D:** `[1 2 3 99]`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Let's combine Question 6 (capacity of `append`) and Question 26 (reslicing):
- `a` has `len=4, cap=4`.
- `b := a[1:3]` starts at index `1` (`[2 3]`), so `len(b) == 2`, and its capacity stretches to the end of `a`'s backing array: `cap(b) == 4 - 1 = 3`.
- Because `len(b) < cap(b)`, `append(b, 99)` does not allocate a new array. It writes `99` into `b`'s third slot, which is `a[3]`!

- **A** is incorrect because `b` shares `a`'s backing array and had spare capacity.
- **B** is incorrect because `a`'s length remains `4`.
- **C** is incorrect because `b` already has length `2` (indices `1` and `2` of `a`), so the new element goes at `a[3]`.

</details>

---

### 30. What will this code output?

```go
package main

import "fmt"

func main() {
	x := 1
	defer func() {
		fmt.Println(x)
	}()
	x = 2
	fmt.Println(x)
}
```

**A:** `2` then `1`

**B:** `2` then `2`

**C:** `1` then `2`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Compare this directly with Question 24 (`defer fmt.Println(x)` printed `2` then `1`) and Question 27 (closures capture by reference)!

Here, the deferred function takes **no arguments**—so nothing is copied at `defer` registration time. Instead, the anonymous closure captures `x` **by reference**. When `x = 2` executes and `main` later returns, the deferred closure reads the current value of `x`, printing `2` then `2`.

- **A** is incorrect because `x` was not passed as an argument to the deferred call.
- **C** is incorrect because deferred calls run after `main`'s body finishes.
- **D** is incorrect because deferring an immediately invoked anonymous function `func() { ... }()` is idiomatic Go.

</details>

---

### 31. What will this code output?

```go
package main

import "fmt"

type point struct {
	x, y int
}

func main() {
	p1 := point{1, 2}
	p2 := point{1, 2}

	fmt.Println(p1 == p2, &p1 == &p2)
}
```

**A:** `true true`

**B:** `false false`

**C:** `true false`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Two structs of the same comparable type are equal (`p1 == p2` is `true`) when all corresponding fields are equal.

However, `p1` and `p2` are separate value variables living at distinct addresses in memory, so comparing their pointers `&p1 == &p2` returns `false`.

- **A** is incorrect because two distinct variables do not share the same memory address.
- **B** is incorrect because struct values are compared field-by-field, not by address.
- **D** is incorrect because `point` contains only comparable `int` fields.

</details>

---

### 32. What will this code output?

```go
package main

import "fmt"

func main() {
	a := []int{1, 2, 3, 4}
	b := a[1:2:2]
	b = append(b, 99)

	fmt.Println(a, b)
}
```

**A:** `[1 2 3 4] [2 99]`

**B:** `[1 2 99 4] [2 99]`

**C:** `[1 2 3 4] [2 3 99]`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

In Question 29, `b := a[1:3]` inherited spare capacity from `a`, causing `append` to overwrite `a[3]`.

The **full slice expression** `a[low:high:max]` prevents that surprise by capping capacity at `max - low`. Here, `a[1:2:2]` sets `len(b) = 2 - 1 = 1` (`[2]`) and `cap(b) = 2 - 1 = 1`. Since `b` has zero spare capacity, `append(b, 99)` allocates a new backing array and leaves `a` untouched.

- **B** is incorrect because `:2` capped `b`'s capacity so it cannot write past index `1` of `a`.
- **C** is incorrect because `a[1:2:2]` only includes index `1` (`2`).
- **D** is incorrect because `1 <= 2 <= 2 <= 4` are valid slice bounds.

</details>

---

### 33. What will this code output?

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	n := 5
	d := n * time.Millisecond
	fmt.Println(d)
}
```

**A:** `5ms`

**B:** Compilation error

**C:** `5000000`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Revisiting Question 8 (typed vs untyped values): `time.Duration` is a **defined type** (`type Duration int64`), not a type alias for `int`.

Why does `5 * time.Millisecond` work while `n * time.Millisecond` fails? Because `5` is an untyped constant that adapts to `time.Duration`, whereas `n` is a variable of concrete type `int`. Go rejects multiplying `int` by `time.Duration` at compile time (`mismatched types int and time.Duration`); you must write `time.Duration(n) * time.Millisecond`.

- **A**, **C**, and **D** are incorrect because Go does not implicitly convert typed variables between defined types.

</details>

---

### 34. What will this code output?

```go
package main

import "fmt"

type user struct {
	name string
	tags []string
}

func main() {
	u1 := user{name: "Ada", tags: []string{"go"}}
	u2 := u1
	u2.name = "Grace"
	u2.tags[0] = "rust"

	fmt.Println(u1.name, u1.tags[0])
}
```

**A:** `Ada go`

**B:** `Grace rust`

**C:** `Ada rust`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Combining Question 1 (slice headers) and Question 15 (struct copying): `u2 := u1` copies every field of `u1` **shallowly** by value:
- `u2.name` gets its own string header, and reassigning `u2.name = "Grace"` leaves `u1.name` as `"Ada"`.
- `u2.tags` gets a **copy of the slice header**, which still points to the **same backing array** as `u1.tags`!

Thus, `u2.tags[0] = "rust"` mutates the shared backing array, so `u1.tags[0]` becomes `"rust"`.

- **A** is incorrect because copying a struct does not deep-copy slice fields.
- **B** is incorrect because `u1.name` and `u2.name` are independent fields.
- **D** is incorrect because copying structs containing slices is valid.

</details>

---

### 35. What will this code output?

```go
package main

import "fmt"

func main() {
	var s []int
	var m map[string]int
	count := 0

	for range s {
		count++
	}
	for range m {
		count++
	}
	fmt.Println(count)
}
```

**A:** `0`

**B:** Runtime panic on `s`

**C:** Runtime panic on `m`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

In Question 4 we saw that `len()` works safely on `nil` slices and maps. The same applies to `for range`: ranging over a `nil` slice or a `nil` map is completely safe and simply runs `0` iterations, leaving `count` at `0`.

- **B**, **C**, and **D** are incorrect because `for range` handles `nil` slices and maps gracefully without panicking.

</details>

---

### 36. What will this code output?

```go
package main

import "fmt"

func reset(p *int) {
	y := 99
	p = &y
}

func main() {
	x := 10
	p := &x
	reset(p)
	fmt.Println(*p)
}
```

**A:** `99`

**B:** Runtime panic

**C:** `0`

**D:** `10`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Just like map variables (Question 25) and slice headers (Question 17), a pointer `*int` passed to a function is itself passed **by value**.

Inside `reset(p *int)`, `p` is a local copy of the pointer variable. Reassigning `p = &y` only changes `reset`'s local pointer to point at `y`; it does **not** change `main`'s `p`, which still points to `x` (`10`). (To change what `main`'s `p` points to, `reset` would need `**int` or to write `*p = 99`.)

- **A** is incorrect because `p = &y` only updates the local parameter `p`.
- **B** and **C** are incorrect because `main`'s `p` still points to `x`.

</details>

---

### 37. What will this code output?

```go
package main

import "fmt"

func makeCounter() func() int {
	n := 0
	return func() int {
		n++
		return n
	}
}

func main() {
	c1 := makeCounter()
	c2 := makeCounter()
	fmt.Println(c1(), c1(), c2())
}
```

**A:** `1 2 3`

**B:** `1 1 1`

**C:** `1 2 1`

**D:** `0 1 0`

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Each call to `makeCounter()` allocates its own local variable `n` (initialized to `0`) and returns a closure that captures that specific `n` by reference (Question 27).

`c1` and `c2` do not share `n`—they each hold a reference to the `n` created during their own `makeCounter()` call. Calling `c1()` twice increments `c1`'s `n` to `1` and `2`, while calling `c2()` increments `c2`'s independent `n` to `1`.

- **A** is incorrect because `c1` and `c2` do not share a single global `n`.
- **B** is incorrect because `c1` retains state across calls.
- **D** is incorrect because `n++` runs before `return n`.

</details>

---

### 38. What will this code output?

```go
package main

import "fmt"

type counter struct {
	n int
}

func (c counter) incVal() {
	c.n++
}

func (c *counter) incPtr() {
	c.n++
}

func main() {
	c := counter{n: 1}
	c.incVal()
	c.incPtr()
	fmt.Println(c.n)
}
```

**A:** `2`

**B:** `1`

**C:** `3`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

A method receiver behaves just like the first parameter of a function:
- `c.incVal()` has a **value receiver** (`c counter`), so it receives a copy of `c` (Question 15) and its increment is discarded.
- `c.incPtr()` has a **pointer receiver** (`c *counter`). Even though `c` is a `counter` value (not `*counter`), because `c` is an **addressable** variable, Go automatically rewrites `c.incPtr()` as `(&c).incPtr()`, mutating `c.n` from `1` to `2`.

- **B** is incorrect because `incPtr()` modifies the original `c`.
- **C** is incorrect because `incVal()` only modifies a copy.
- **D** is incorrect because Go automatically takes `&c` for addressable variables.

</details>

---

### 39. What will this code output?

```go
package main

import "fmt"

func main() {
	src := []int{1, 2, 3}
	var dst []int
	n := copy(dst, src)

	fmt.Println(n, dst)
}
```

**A:** `3 [1 2 3]`

**B:** Runtime panic

**C:** `3 []`

**D:** `0 []`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

The built-in `copy(dst, src)` copies `min(len(dst), len(src))` elements from `src` into `dst`. Unlike `append`, `copy` **never allocates** or grows `dst`.

Because `dst` is `nil` (Question 4), `len(dst)` is `0`, so `min(0, 3) = 0` elements are copied and `dst` stays empty. To copy all elements, allocate `dst := make([]int, len(src))` first.

- **A** and **C** are incorrect because `copy` does not allocate storage for `dst`.
- **B** is incorrect because `copy` safely handles `nil` slices.

</details>

---

### 40. What will this code output?

```go
package main

import "fmt"

func f() (res int) {
	defer func() {
		res++
	}()
	return 5
}

func main() {
	fmt.Println(f())
}
```

**A:** `5`

**B:** `6`

**C:** `1`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Revisiting `defer` + closures (Question 30): in Go, a `return expr` statement is not atomic. It executes in three steps:
1. Assign `expr` (`5`) to the return variable (`res`).
2. Run all `defer`red functions (which here increments `res` from `5` to `6`).
3. Actually return the current value of `res` (`6`) to the caller.

Because `res` is a **named return parameter**, the deferred closure captures `res` by reference and modifies the exact variable returned by `f()`.

- **A** is incorrect because `defer` runs *after* `res = 5` and *before* returning to `main`.
- **C** is incorrect because `res` was set to `5` before the deferred closure ran.
- **D** is incorrect because modifying named return values inside `defer` is valid Go.

</details>

---

### 41. What will this code output?

```go
package main

import "fmt"

func main() {
	m := map[string]int{"a": 1, "b": 2, "c": 3}
	for k := range m {
		delete(m, k)
	}
	fmt.Println(len(m))
}
```

**A:** `0`

**B:** `1`

**C:** Runtime panic: concurrent map iteration and write

**D:** Nondeterministic result

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

In Go, deleting keys from a map while iterating over it with `for range` in a **single goroutine** is well-defined and safe. Every key visited is removed, leaving `len(m) == 0`. (Note: *inserting* new keys during iteration is also safe, though whether newly added keys are visited during the same loop is unspecified.)

- **B** and **D** are incorrect because all three existing entries are visited and deleted.
- **C** is incorrect because concurrent map errors only happen when multiple goroutines access the map unsynchronized.

</details>

---

### 42. What will this code output?

```go
package main

import "fmt"

type counter struct {
	n int
}

func (c *counter) inc() {
	c.n++
}

func main() {
	counter{n: 1}.inc()
	fmt.Println("done")
}
```

**A:** `done`

**B:** `2`

**C:** Runtime panic

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Compare this directly with Question 38, where `c := counter{n: 1}; c.incPtr()` compiled cleanly.

Here, `counter{n: 1}` is a temporary composite literal value, which is **not addressable** in Go. Because `inc()` has a pointer receiver (`*counter`), the compiler cannot automatically rewrite `counter{n: 1}.inc()` into `(&counter{n: 1}).inc()`, resulting in a compilation error (`cannot call pointer method inc on counter`).

- **A**, **B**, and **C** are incorrect because addressability for pointer receivers is enforced at compile time.

</details>

---

### 43. What will this code output?

```go
package main

import "fmt"

func f() int {
	res := 5
	defer func() {
		res++
	}()
	return res
}

func main() {
	fmt.Println(f())
}
```

**A:** `6`

**B:** `5`

**C:** `1`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Compare this side-by-side with Question 40 (`func f() (res int)`): the only change is that the return value is **unnamed**.

Because the return value is unnamed, Go creates an implicit, anonymous return slot. When `return res` executes:
1. The current value of `res` (`5`) is copied into that anonymous return slot.
2. The deferred closure increments the local variable `res` to `6`.
3. `f()` returns the anonymous return slot—which still holds `5`!

- **A** is incorrect because `res` is a local variable, not the return slot itself.
- **C** and **D** are incorrect because `res` starts at `5` and the code compiles cleanly.

</details>

---

### 44. What will this code output?

```go
package main

import "fmt"

func zeroFirst(a *[3]int) {
	a[0] = 0
}

func main() {
	arr := [3]int{10, 20, 30}
	zeroFirst(&arr)
	fmt.Println(arr)
}
```

**A:** `[10 20 30]`

**B:** Compilation error

**C:** `[0 20 30]`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

In Question 3 we saw that `[3]int` arrays are value types—so passing `arr` directly to a function would copy all elements and leave `arr` unchanged.

Here, `zeroFirst` accepts `*[3]int` (a pointer to the array) and receives `&arr`. Notice also that Go lets you index a pointer to an array directly (`a[0] = 0` is shorthand for `(*a)[0] = 0`), which mutates `arr[0]` in `main` to `0`.

- **A** is incorrect because `&arr` shares `arr`'s memory address rather than copying the array.
- **B** is incorrect because indexing a pointer to an array (`a[0]`) is valid syntax in Go.
- **D** is incorrect because `a` is non-nil and index `0` is in bounds.

</details>

---

### 45. What will this code output?

```go
package main

import "fmt"

type counter struct {
	n int
}

func main() {
	m := map[string]counter{"a": {n: 1}}
	m["a"].n++
	fmt.Println(m["a"].n)
}
```

**A:** `2`

**B:** `1`

**C:** Runtime panic

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Combining maps and addressability (Question 42): map elements in Go are **not addressable**, because a map may relocate entries in memory as it grows and rehashes.

Since `m["a"]` is not addressable, you cannot mutate a struct field directly in place (`cannot assign to struct field m["a"].n in map`), nor can you call a pointer-receiver method directly on `m["a"]`. Instead, either store pointers (`map[string]*counter`) or read, modify, and reassign the struct value.

- **A**, **B**, and **C** are incorrect because the compiler rejects modifying fields of non-addressable map values.

</details>

---

### 46. What will this code output?

```go
package main

import "fmt"

func main() {
	s := []int{1, 2, 3}
	for _, v := range s {
		s = append(s, v)
	}
	fmt.Println(len(s))
}
```

**A:** `3`

**B:** `6`

**C:** Infinite loop

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Why doesn't appending inside `for range s` create an infinite loop?

In Go, the expression after `range` (`s`) is evaluated **once** before the loop begins, making a copy of `s`'s slice header (`len == 3`). The loop therefore runs exactly `3` iterations (`1`, `2`, `3`), appending three values to `s` so `len(s)` becomes `6`. (By contrast, `for i := 0; i < len(s); i++` re-evaluates `len(s)` on every iteration and *would* loop forever!)

- **A** is incorrect because `s` is reassigned with each `append`.
- **C** is incorrect because `range` iterates over the initial slice header copy of length `3`.
- **D** is incorrect because `append` safely allocates when needed.

</details>

---

### 47. What will this code output?

```go
package main

import "fmt"

type speaker interface {
	speak() string
}

type cat struct{}

func (cat) speak() string {
	return "meow"
}

func greet(s speaker) {
	fmt.Println(s.speak())
}

func main() {
	greet(cat{})
}
```

**A:** Compilation error: `cat{}` is not addressable

**B:** Compilation error: `cat` does not declare `implements speaker`

**C:** `meow`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

In Go, interfaces are satisfied **implicitly** (structural typing). A type implements an interface simply by defining all of its required methods—there is no `implements` keyword.

Because `cat` defines `speak() string` with a value receiver, `cat{}` satisfies `speaker` and `greet(cat{})` prints `meow`.

- **A** is incorrect because `speak()` has a value receiver, so `cat{}` does not need to be addressable.
- **B** is incorrect because Go has no explicit `implements` declaration.
- **D** is incorrect because `s` holds a valid `cat{}` value.

</details>

---

### 48. What will this code output?

```go
package main

import "fmt"

func main() {
	b := []byte("hello")
	s := string(b)
	b[0] = 'H'

	fmt.Println(s, string(b))
}
```

**A:** `hello Hello`

**B:** `hello hello`

**C:** `Hello Hello`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Strings in Go are **immutable**. Converting a mutable `[]byte` slice to a `string` via `string(b)` copies the bytes into an independent string buffer (unless the compiler proves `b` is never modified and `s` never escapes).

Updating `b[0] = 'H'` mutates only the byte slice `b`, leaving `s` untouched as `"hello"`.

- **B** is incorrect because `b[0]` was mutated to `'H'`.
- **C** is incorrect because `s` does not share mutable backing memory with `b`.
- **D** is incorrect because `[]byte` and `string` convert back and forth cleanly.

</details>

---

### 49. What will this code output?

```go
package main

import "fmt"

func main() {
	a := [3]int{1, 2, 3}
	for i, v := range a {
		if i == 0 {
			a[1] = 100
		}
		fmt.Print(v, " ")
	}
}
```

**A:** `1 100 3 `

**B:** `1 2 3 `

**C:** `100 2 3 `

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Combine Question 3 (arrays are value types) and Question 46 (`for range` evaluates its expression once before looping):

Because `a` is an **array** (`[3]int`), `for i, v := range a` evaluates and **copies all 3 elements** of `a` into a temporary array before the first iteration runs. Setting `a[1] = 100` updates the original `a`, not the copy being iterated over—so `v` still prints `1 2 3 `! (If `a` were a slice `[]int` or array pointer `&a`, it would print `1 100 3 `.)

- **A** is incorrect because `a` is an array, not a slice.
- **C** is incorrect because `a[1]` was modified, not `a[0]`.
- **D** is incorrect because mutating `a` inside a loop is valid.

</details>

---

### 50. What will this code output?

```go
package main

import "fmt"

type node struct {
	val int
}

func (n *node) label() string {
	if n == nil {
		return "<nil>"
	}
	return fmt.Sprintf("%d", n.val)
}

func main() {
	var n *node
	fmt.Println(n.label())
}
```

**A:** Compilation error

**B:** Runtime panic: nil pointer dereference

**C:** `<nil>`

**D:** `0`

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Calling a method on a `nil` pointer in Go is completely valid! A method is just a function whose first parameter is the receiver, so `n.label()` simply passes `nil` as `n`.

As long as the method checks `n == nil` before dereferencing fields like `n.val`, no panic occurs and `"<nil>"` is returned.

- **A** is incorrect because `n` has type `*node`, matching the receiver.
- **B** is incorrect because `n.val` is not accessed when `n == nil`.
- **D** is incorrect because the `if n == nil` guard returns `"<nil>"`.

</details>

---

### 51. What will this code output?

```go
package main

import "fmt"

type speaker interface {
	speak()
}

type dog struct{}

func (d *dog) speak() {
	fmt.Println("woof")
}

func main() {
	var s speaker = dog{}
	s.speak()
}
```

**A:** Compilation error

**B:** Runtime panic

**C:** `woof`

**D:** Nothing

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Compare this with Question 47 (`cat` with value receiver) and Question 42 (`counter{n: 1}.inc()` unaddressable value):

In Go's **method set** rules:
- The method set of `*T` contains methods with both `*T` and `T` receivers.
- The method set of `T` contains **only** methods with `T` (value) receivers.

Here, `speak()` has a pointer receiver (`*dog`). Thus `*dog` implements `speaker`, but `dog` does **not** (values stored inside an interface are not addressable). Assigning `dog{}` to `speaker` fails to compile (`dog does not implement speaker (method speak has pointer receiver)`).

- **B**, **C**, and **D** are incorrect because the code fails at compile time.

</details>

---

### 52. What will this code output? (Go 1.22+)

```go
package main

import "fmt"

func main() {
	var funcs []func() int
	for i := 0; i < 3; i++ {
		funcs = append(funcs, func() int {
			return i
		})
	}
	fmt.Println(funcs[0](), funcs[1](), funcs[2]())
}
```

**A:** `3 3 3`

**B:** `0 0 0`

**C:** `2 2 2`

**D:** `0 1 2`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Recall Question 27 (closures capture variables by reference). Historically in Go (before 1.22), a `for` loop declared a single `i` variable reused across all iterations, so every closure shared that final `i == 3` and printed `3 3 3`.

Since **Go 1.22**, variables declared in a `for` loop header (`for i := 0; i < 3; i++` or `for i := range ...`) have **per-iteration scope**: each iteration gets a distinct `i` variable, so the three closures capture `0`, `1`, and `2` respectively.

- **A** is incorrect because `3 3 3` was the pre-Go 1.22 behavior.
- **B** and **C** are incorrect because each closure captures its own iteration's `i`.

</details>

---

### 53. What will this code output? (Go 1.22+)

```go
package main

import "fmt"

func main() {
	var funcs []func() int
	i := 0
	for i < 3 {
		funcs = append(funcs, func() int {
			return i
		})
		i++
	}
	fmt.Println(funcs[0](), funcs[1](), funcs[2]())
}
```

**A:** `0 1 2`

**B:** `2 2 2`

**C:** `3 3 3`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Look carefully at the subtle change from Question 52: `i := 0` is now declared **outside** the `for` loop!

Go 1.22's per-iteration variable rule applies *only* to variables declared by the `for` statement itself. Here, there is only one `i` variable in `main`'s scope, and all three closures capture a reference to that same `i` (Question 27). When the loop finishes, `i` is `3`, so all three closures return `3`.

- **A** is incorrect because `i` is not scoped per iteration when declared outside the `for` header.
- **B** is incorrect because the loop exits only after `i++` increments `i` to `3`.
- **D** is incorrect because `for i < 3` is valid Go.

</details>

---

### 54. What will this code output?

```go
package main

import (
	"errors"
	"fmt"
)

func main() {
	err := errors.New("outer")
	if true {
		val, err := 42, errors.New("inner")
		_ = val
		_ = err
	}
	fmt.Println(err)
}
```

**A:** `outer`

**B:** `inner`

**C:** `<nil>`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Compare this with Question 10 (where `:=` in the **same** scope reassigned `y`) and Question 2 (where `:=` in an **inner** block shadowed `x`):

Because `val, err := ...` appears inside the `if` block, it creates a **brand-new local `err`** scoped only to that `if` block—even though `err` already existed in `main`! The outer `err` remains `"outer"`. This is one of the most common real-world Go bugs when checking errors inside `if` blocks.

- **B** is incorrect because `:=` inside a nested block shadows `err` instead of reassigning it.
- **C** is incorrect because outer `err` was initialized to `"outer"`.
- **D** is incorrect because shadowing `err` in an inner scope is legal.

</details>

---

### 55. What will this code output?

```go
package main

import "fmt"

func f() (x int) {
	if true {
		x := 5
		_ = x
		return
	}
	return 1
}

func main() {
	fmt.Println(f())
}
```

**A:** `5`

**B:** `0`

**C:** `1`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Combining Question 40 (named return values) and Question 54 (inner shadowing with `:=`):

A bare ("naked") `return` returns the current values of the named return parameters (`x` from `f() (x int)`). However, inside the `if` block, `x` has been shadowed by `x := 5`, making it ambiguous which `x` a naked `return` refers to. Go's compiler catches this trap at compile time: `result parameter x not in scope at return`. (Using `return x` explicitly instead of naked `return` compiles.)

- **A**, **B**, and **C** are incorrect because the compiler rejects naked returns when a named return variable is shadowed.

</details>

---

### 56. What will this code output?

```go
package main

import "fmt"

type myErr struct{}

func (e *myErr) Error() string { return "err" }

func getErr() error {
	var p *myErr = nil
	return p
}

func main() {
	err := getErr()
	fmt.Println(err == nil)
}
```

**A:** `true`

**B:** `false`

**C:** Compilation error

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

An interface value (like `error`) is stored internally as a pair: `(dynamic type, dynamic value)`.

In `getErr()`, `p` has concrete type `*myErr` and value `nil`. Returning `p` as `error` boxes it into `(*myErr, nil)`. An interface value equals `nil` **only** when **both** its dynamic type and dynamic value are `nil`. Because the dynamic type is `*myErr`, `err == nil` evaluates to `false`! (Always return `nil` explicitly, not a typed `nil` pointer.)

- **A** is incorrect because a typed `nil` pointer inside an interface makes the interface non-nil.
- **C** and **D** are incorrect because `*myErr` satisfies `error` (Question 50 showed `nil` pointer receivers are valid) and comparing `err == nil` is safe.

</details>

---

### 57. What will this code output?

```go
package main

import "fmt"

func run() {
	for i := 0; i < 3; i++ {
		defer fmt.Print(i)
		fmt.Print("x")
	}
}

func main() {
	run()
}
```

**A:** `xxx210`

**B:** `012xxx`

**C:** `x0x1x2`

**D:** `xxx012`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`defer` is scoped to the **surrounding function** (`run`), *not* to the `for` loop block!

During the loop, each iteration prints `"x"` and pushes `fmt.Print(i)` onto `run`'s defer stack (evaluating `i` at each registration: `0`, `1`, `2`). Once the loop completes (`xxx`), `run` returns and executes the deferred calls in LIFO order (`210`), producing `xxx210`. (This is why calling `defer file.Close()` inside a loop keeps files open until the whole function finishes!)

- **B** and **D** are incorrect because `defer` runs after the loop in LIFO order.
- **C** is incorrect because `defer` does not execute at the end of each loop iteration.

</details>

---

### 58. What will this code output?

```go
package main

import "fmt"

func modify(nums ...int) {
	nums[0] = 99
}

func main() {
	s := []int{1, 2, 3}
	modify(s...)
	fmt.Println(s)
}
```

**A:** `[1 2 3]`

**B:** Runtime panic

**C:** Compilation error

**D:** `[99 2 3]`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Inside `modify(nums ...int)`, `nums` has type `[]int`. When you unpack an existing slice with `s...`, Go does **not** copy the elements into a fresh slice—it passes `s`'s slice header directly (just like Question 14!).

Modifying `nums[0] = 99` therefore writes directly to `s`'s backing array, changing `s` to `[99 2 3]`.

- **A** is incorrect because `s...` shares `s`'s backing array.
- **B** is incorrect because `nums` has length `3`.
- **C** is incorrect because `s...` is the standard syntax for passing a slice to a variadic parameter.

</details>

---

### 59. What will this code output?

```go
package main

import "fmt"

type point struct {
	x int
}

func main() {
	p := point{x: 1}
	var a any = p
	p.x = 99

	fmt.Println(a.(point).x, p.x)
}
```

**A:** `99 99`

**B:** `1 99`

**C:** `1 1`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Combining structs as value types (Question 15) and interfaces (Question 47): assigning a struct value `p` to an interface variable `var a any = p` **copies** `p` into the interface.

Updating `p.x = 99` afterward only mutates the local `p`, leaving the copy boxed inside `a` at `1`. (If you instead assigned `&p`, both would point to the same `point`.)

- **A** is incorrect because `a` holds a copy of `p`, not `&p`.
- **C** and **D** are incorrect because `p.x` was updated to `99` and type assertion `a.(point)` is valid.

</details>

---

### 60. What will this code output?

```go
package main

import "fmt"

func main() {
	var x any = "42"
	n := x.(int)
	fmt.Println(n)
}
```

**A:** `42`

**B:** `0`

**C:** Runtime panic

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Just as maps offer a safe two-value comma-ok form (Question 12), **type assertions** also have single-value and comma-ok forms:
- `n, ok := x.(int)` safely returns `0, false` when `x` does not hold an `int`.
- Single-value `n := x.(int)` **panics at runtime** (`interface conversion: interface {} is string, not int`) because `x`'s dynamic value is a `string` (`"42"`), not an `int`.

- **A** and **B** are incorrect because type assertions never parse strings or silently return zero values without `, ok`.
- **D** is incorrect because `x` has static interface type `any`, so the concrete type check occurs at runtime.

</details>

---

### 61. What will this code output?

```go
package main

import "fmt"

type key struct {
	id   int
	tags []string
}

func main() {
	m := map[key]string{}
	fmt.Println(len(m))
}
```

**A:** `0`

**B:** `nil`

**C:** Runtime panic

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

In Question 31 we compared two `point` structs with `==`. A struct is **comparable** only if all of its fields are comparable.

Map keys in Go must be comparable so the hash table can test key equality. Because `tags` is a slice (`[]string`), and slices are **not comparable** with `==` (except against `nil`), `key` is not comparable and cannot be a map key (`invalid map key type key`).

- **A**, **B**, and **C** are incorrect because key comparability is checked at compile time.

</details>

---

### 62. What will this code output?

```go
package main

import "fmt"

func main() {
	s := []int{1, 2, 3}
	m := map[string]int{"a": 1, "b": 2}
	clear(s)
	clear(m)

	fmt.Println(len(s), s, len(m))
}
```

**A:** `0 [] 0`

**B:** `3 [0 0 0] 0`

**C:** `0 [0 0 0] 2`

**D:** `3 [] 0`

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

The built-in `clear` function behaves differently depending on whether you pass a slice or a map:
- For a **slice**, `clear(s)` sets every element up to `len(s)` to its zero value (`0`), **preserving `len(s)`** (`3`).
- For a **map**, `clear(m)` deletes all key-value entries, reducing `len(m)` to `0` (while keeping the map non-nil and retaining its allocated buckets).

- **A**, **C**, and **D** are incorrect because they confuse slice element zeroing with map entry removal.

</details>

---

### 63. What will this code output?

```go
package main

import "fmt"

type base struct {
	name string
}

func (b base) who() string {
	return b.name
}

type derived struct {
	base
	name string
}

func main() {
	d := derived{
		base: base{name: "base"},
		name: "derived",
	}
	fmt.Println(d.who(), d.name)
}
```

**A:** `base base`

**B:** `derived derived`

**C:** `base derived`

**D:** Compilation error: ambiguous selector

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Struct embedding in Go is **composition**, not object-oriented inheritance.

Embedding `base` inside `derived` promotes `who()` so you can call `d.who()`, which is shorthand for `d.base.who()`. Its receiver is still `base`, so `b.name` inside `who()` reads `base.name` (`"base"`). Meanwhile, `d.name` resolves to `derived.name` (`"derived"`), which shadows `base.name` at the outer level.

- **A** is incorrect because `d.name` selects `derived.name`.
- **B** is incorrect because `base.who()` has no knowledge of `derived` or `derived.name`.
- **D** is incorrect because outer struct fields shadow embedded fields without ambiguity.

</details>

---

### 64. What will this code output?

```go
package main

import "fmt"

func main() {
	var a any = []int{1, 2}
	var b any = []int{1, 2}
	fmt.Println(a == b)
}
```

**A:** Runtime panic

**B:** `false`

**C:** Compilation error

**D:** `true`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Combine Question 59 (values inside interfaces) and Question 61 (slices are uncomparable):

Interfaces (`any`) are comparable at the **type** level, so `a == b` compiles cleanly. However, at runtime Go checks whether the dynamic types stored inside `a` and `b` are comparable. Since both hold `[]int` (an uncomparable type), `a == b` triggers a runtime panic: `comparing uncomparable type []int`.

- **B** and **D** are incorrect because comparing interfaces with identical uncomparable dynamic types panics rather than returning a bool.
- **C** is incorrect because the dynamic type inside `any` is only known at runtime.

</details>

---

### 65. What will this code output?

```go
package main

import "fmt"

func main() {
	var x any = 10
	switch v := x.(type) {
	case int, string:
		fmt.Printf("%T %v\n", v, v)
	}
}
```

**A:** `interface {} 10`

**B:** `int 10`

**C:** Compilation error

**D:** Nothing

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

In a type switch, if a `case` lists a single type (`case int:`), `v` has static type `int`. When a `case` lists **multiple** types (`case int, string:`), `v` retains the static type of `x` (`any` / `interface{}`), so you could not write `v + 1` inside that block.

However, `fmt.Printf("%T", v)` inspects the **dynamic type** stored inside the interface `v`, which is `int`! Thus it prints `int 10`.

- **A** is incorrect because `%T` reports the concrete dynamic type inside `v`, not its static interface type `any`.
- **C** is incorrect because listing multiple types in a type switch `case` is valid.
- **D** is incorrect because `x` matches `int`.

</details>

---

### 66. What will happen when this code runs?

```go
package main

import "fmt"

type person struct {
	name string
}

func (p person) String() string {
	return fmt.Sprintf("Person: %v", p)
}

func main() {
	fmt.Println(person{name: "Bob"})
}
```

**A:** Prints `Person: {Bob}`

**B:** Compilation error

**C:** Runtime stack overflow

**D:** Prints `Person: Bob`

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Because `person` defines `String() string`, it implicitly implements `fmt.Stringer` (Question 47).

Whenever `fmt.Println` or `fmt.Sprintf("%v", p)` formats a `person`, it automatically calls `p.String()`. Inside `String()`, calling `fmt.Sprintf("Person: %v", p)` invokes `p.String()` again in infinite recursion until the goroutine's stack overflows (`runtime: goroutine stack exceeds ...`). (To format the raw struct fields safely, convert or access `p.name` directly.)

- **A** and **D** are incorrect because `%v` keeps calling `String()` recursively.
- **B** is incorrect because recursive method calls are valid at compile time.

</details>

---

### 67. What will happen when this code runs?

```go
package main

import "fmt"

func main() {
	defer fmt.Print("1 ")
	defer fmt.Print("2 ")
	panic("boom")
	fmt.Println("after")
}
```

**A:** Prints `2 1 ` and then terminates with panic `boom`

**B:** Panics immediately without printing `1` or `2`

**C:** Prints `after` and panics

**D:** Prints `1 2 ` and then terminates with panic `boom`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

When `panic("boom")` executes, normal execution of `main` stops immediately (`fmt.Println("after")` is never reached), and Go unwinds the stack.

During unwinding, all `defer`red calls already registered before the `panic` still run in **LIFO** order (Question 20). So `2 ` prints first, then `1 `, and finally the uncaught panic `boom` crashes the program.

- **B** is incorrect because `defer`red calls always run during panic unwinding.
- **C** is incorrect because statements after `panic` are never executed.
- **D** is incorrect because `defer` runs in LIFO order.

</details>

---

### 68. What will this code output?

```go
package main

import (
	"errors"
	"fmt"
)

func main() {
	e1 := errors.New("not found")
	e2 := errors.New("not found")
	fmt.Println(e1 == e2)
}
```

**A:** `true`

**B:** Runtime panic

**C:** Compilation error

**D:** `false`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Under the hood, `errors.New(text)` allocates a new `errorString` struct on the heap and returns a **pointer** (`&errorString{text}`) wrapped in the `error` interface.

Even though `e1` and `e2` contain the exact same message string, they hold **two distinct pointers** to separate allocations. Just like `&p1 == &p2` in Question 31, comparing `e1 == e2` compares the pointer addresses and returns `false`! This is why sentinel errors in Go (like `io.EOF`) are defined once as package-level variables.

- **A** is incorrect because `errors.New` compares error identity by pointer address, not error message text.
- **B** and **C** are incorrect because `*errors.errorString` pointers are comparable.

</details>

---

### 69. What will happen when this code runs?

```go
package main

import "fmt"

func main() {
	defer recover()
	panic("boom")
	fmt.Println("after")
}
```

**A:** Prints `after` and exits cleanly

**B:** Exits cleanly with no output

**C:** Runtime panic: `boom`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

`recover()` stops a panic **only** when called directly inside a deferred function (one call frame deeper than the panicking function).

When you write `defer recover()`, `recover` itself is the deferred function—the runtime treats it as being called directly from `main`'s unwinding frame rather than from inside a deferred wrapper function, so `recover()` returns `nil` and does not intercept `"boom"`. You must wrap it: `defer func() { _ = recover() }()`.

- **A** is incorrect because execution never resumes after `panic("boom")`.
- **B** is incorrect because `defer recover()` fails to catch the panic.
- **D** is incorrect because `defer recover()` compiles cleanly.

</details>

---

### 70. What will this code output?

```go
package main

import "fmt"

func step(name string, v int) int {
	fmt.Print(name)
	return v
}

func sum(a, b int) int {
	return a + b
}

func main() {
	fmt.Println(sum(step("A", 1), step("B", 2)))
}
```

**A:** `AB3`

**B:** `BA3`

**C:** `3AB`

**D:** Nondeterministic between `AB3` and `BA3`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Unlike C or C++ where function argument evaluation order is unspecified, the Go language specification guarantees **strict left-to-right** evaluation of arguments in a function call.

`step("A", 1)` runs first (printing `A`), then `step("B", 2)` runs (printing `B`), and finally `sum(1, 2)` returns `3`, producing `AB3`.

- **B** and **D** are incorrect because argument evaluation order in Go is deterministic and left-to-right.
- **C** is incorrect because arguments must be evaluated before `sum` and `fmt.Println` execute.

</details>

---

### 71. What will this code output?

```go
package main

import "fmt"

func sideEffect() bool {
	fmt.Print("called ")
	return true
}

func main() {
	if false && sideEffect() {
		fmt.Print("inside ")
	}
	if true || sideEffect() {
		fmt.Print("done")
	}
}
```

**A:** `called called done`

**B:** `called done`

**C:** `inside done`

**D:** `done`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Logical operators `&&` and `||` use **short-circuit evaluation**:
- In `false && sideEffect()`, the left side is `false`, so the whole expression is guaranteed `false` and `sideEffect()` is skipped.
- In `true || sideEffect()`, the left side is `true`, so the whole expression is guaranteed `true` and `sideEffect()` is skipped again.

Only `"done"` is printed.

- **A**, **B**, and **C** are incorrect because `sideEffect()` is never called.

</details>

---

### 72. What will this code output?

```go
package main

import "fmt"

func main() {
	x := 15
	switch {
	case x > 20:
		fmt.Println("big")
	case x > 10:
		fmt.Println("medium")
	default:
		fmt.Println("small")
	}
}
```

**A:** Compilation error

**B:** `medium`

**C:** `small`

**D:** `big`

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Revisiting `switch` (Question 28): a `switch` with no expression after `switch` is shorthand for `switch true`.

Each `case` is evaluated top-to-bottom as a boolean condition, and the first case that evaluates to `true` (`x > 10`) runs and exits—printing `medium`.

- **A**, **C**, and **D** are incorrect because tagless `switch` is valid Go and `15 > 10` is the first true condition.

</details>

---

### 73. What will this code output?

```go
package main

import (
	"errors"
	"fmt"
)

var errNotFound = errors.New("not found")

func main() {
	wrapped := fmt.Errorf("lookup: %w", errNotFound)
	fmt.Println(wrapped == errNotFound, errors.Is(wrapped, errNotFound))
}
```

**A:** `false true`

**B:** `true true`

**C:** `false false`

**D:** `true false`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

In Question 68 we saw that `==` compares error pointers directly. `fmt.Errorf("lookup: %w", errNotFound)` allocates a **new** wrapper error around `errNotFound`, so `wrapped == errNotFound` is `false`.

However, `%w` preserves the underlying error chain via an `Unwrap()` method. `errors.Is(wrapped, errNotFound)` walks that chain and returns `true`.

- **B** and **D** are incorrect because `wrapped` and `errNotFound` are distinct error values.
- **C** is incorrect because `%w` makes `errNotFound` discoverable by `errors.Is`.

</details>

---

### 74. What will this code output?

```go
package main

import "fmt"

type box struct {
	v int
}

func (b box) get() int {
	return b.v
}

func main() {
	b := box{v: 10}
	fn := b.get
	b.v = 20
	fmt.Println(fn())
}
```

**A:** `20`

**B:** Compilation error

**C:** `0`

**D:** `10`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

`fn := b.get` creates a **method value**—a function value bound to receiver `b`.

Because `get()` has a **value receiver** (`b box`), Go evaluates and **copies** `b` (`{v: 10}`) at the moment `fn` is created (just like `defer` copies arguments in Question 24!). Updating `b.v = 20` afterward does not affect the copy stored inside `fn`, so `fn()` returns `10`. (Had `get` used a pointer receiver `*box`, `fn` would have captured `&b` and returned `20`.)

- **A** is incorrect because `get` takes a value receiver, not a pointer receiver.
- **B** and **C** are incorrect because method values are valid Go.

</details>

---

### 75. What will this code output?

```go
package main

import "fmt"

func main() {
	defer fmt.Print("1 ")
	defer func() {
		if r := recover(); r != nil {
			fmt.Print(r, " ")
		}
	}()
	defer fmt.Print("2 ")
	panic("err")
}
```

**A:** `err 2 1 `

**B:** `2 err 1 `

**C:** `1 err 2 `

**D:** Uncaught panic

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Combining Question 67 (panic unwinds `defer`s in LIFO order) and Question 69 (`recover()` must be called inside a deferred function):

1. `defer fmt.Print("2 ")` was registered last, so it runs first and prints `2 `.
2. The deferred closure runs next, calls `recover()`, catches `"err"`, and prints `err `.
3. `defer fmt.Print("1 ")` runs last and prints `1 `.

- **A**, **C**, and **D** are incorrect because deferred calls always execute in reverse registration order.

</details>

---

### 76. What will this code output?

```go
package main

import (
	"errors"
	"fmt"
)

type myError struct{ code int }

func (e *myError) Error() string { return "err" }

func main() {
	err := fmt.Errorf("wrap: %w", &myError{code: 404})
	var target *myError
	if errors.As(err, &target) {
		fmt.Println(target.code)
	}
}
```

**A:** Compilation error

**B:** `0`

**C:** `404`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

While `errors.Is` checks whether a sentinel error *value* is in an error chain (Question 73), `errors.As(err, &target)` checks whether any error in the chain matches a specific **type** (like a type assertion across the entire unwrap chain, Question 60!).

Because `&myError{code: 404}` matches `*myError`, `errors.As` assigns it to `target` and returns `true`, printing `404`. Notice why `&target` (pointer to `*myError`) is passed: `errors.As` needs a pointer so it can populate `target`.

- **A** and **D** are incorrect because `&target` is a valid pointer to a type implementing `error`.
- **B** is incorrect because `target` is assigned `&myError{code: 404}`.

</details>

---

### 77. What will this code output?

```go
package main

import "fmt"

func main() {
	defer func() {
		fmt.Println("caught:", recover())
	}()
	defer func() {
		panic("second")
	}()
	panic("first")
}
```

**A:** `caught: first`

**B:** Uncaught panic

**C:** `caught: <nil>`

**D:** `caught: second`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

When `panic("first")` begins unwinding the stack, the inner `defer` runs in LIFO order and triggers `panic("second")`. That new panic **replaces** `"first"` as the active panic on the call stack.

When the outer `defer` runs and calls `recover()`, it intercepts only the active panic—`"second"`.

- **A** is incorrect because `"second"` superseded `"first"` while unwinding.
- **B** and **C** are incorrect because the outer `defer` recovers `"second"`.

</details>

---

### 78. What will this code output?

```go
package main

import "fmt"

type box struct {
	v int
}

func (b box) show() {
	fmt.Println(b.v)
}

func main() {
	b := box{v: 10}
	defer b.show()
	b.v = 20
}
```

**A:** `20`

**B:** `10`

**C:** `0`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Combining Question 24 (`defer` evaluates arguments immediately) and Question 74 (method values copy value receivers when bound):

The receiver `b` in `defer b.show()` is treated just like an argument to `defer`. When `defer b.show()` executes, `b` (`{v: 10}`) is copied immediately. Changing `b.v = 20` afterward does not affect the deferred call, which prints `10` when `main` returns. (By contrast, `defer func() { b.show() }()` would capture `b` by reference and print `20`.)

- **A** is incorrect because `show` has a value receiver evaluated at `defer` time.
- **C** and **D** are incorrect because deferring a method call is valid Go.

</details>

---

### 79. What will this code output?

```go
package main

import "fmt"

type num int

func (n num) add(x num) num {
	return n + x
}

func main() {
	fn := num.add
	fmt.Println(fn(10, 5))
}
```

**A:** `10`

**B:** Compilation error

**C:** `15`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

In Question 74 we used a *method value* (`b.get`) bound to an instance. Here, `num.add` is a **method expression** on the *type* `num` itself.

A method expression turns a method into a regular function whose **first parameter is the receiver**: `func(num, num) num`. Calling `fn(10, 5)` is identical to `num(10).add(5)`, returning `15`.

- **A** and **D** are incorrect because `10 + 5 == 15`.
- **B** is incorrect because method expressions on types are valid Go.

</details>

---

### 80. What will this code output?

```go
package main

import "fmt"

func init() {
	fmt.Print("A")
}

func init() {
	fmt.Print("B")
}

func main() {
	fmt.Print("C")
}
```

**A:** `ABC`

**B:** `CAB`

**C:** Compilation error: duplicate function `init`

**D:** Nondeterministic order

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`init()` is a special package-initialization function in Go:
- A single package (and even a single file) may define **multiple** `init()` functions.
- They cannot be called manually; instead, Go runs them automatically after package-level variables are initialized and **before** `main()`.
- Within the same file, `init()` functions execute deterministically in source order, printing `ABC`.

- **B** is incorrect because `init()` always runs before `main()`.
- **C** is incorrect because Go explicitly permits multiple `init` functions.
- **D** is incorrect because declaration order within a file is deterministic.

</details>

---

### 81. What will this code output?

```go
package main

import (
	"fmt"
	"os"
)

func main() {
	defer fmt.Println("deferred")
	fmt.Print("before ")
	os.Exit(0)
}
```

**A:** `before deferred`

**B:** `before `

**C:** `deferred`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Unlike `return` or `panic`, calling `os.Exit(0)` asks the operating system to terminate the process immediately. Deferred functions are **not** executed when `os.Exit` is called, so only `"before "` is printed.

- **A** and **C** are incorrect because `os.Exit` skips all `defer`red calls.
- **D** is incorrect because `os.Exit(0)` is standard Go.

</details>

---

### 82. What will this code output?

```go
package main

import "fmt"

func main() {
	s := string(65)
	fmt.Println(s)
}
```

**A:** Compilation error

**B:** `65`

**C:** `A`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Revisiting strings and runes (Questions 18 and 48): converting an integer directly to `string` (`string(65)`) does **not** format the number as decimal text. Instead, Go interprets the integer as a **Unicode code point** (a rune) and encodes it as UTF-8.

Code point `65` (`U+0041`) is `'A'`, so `string(65)` evaluates to `"A"`. (To format `"65"`, use `strconv.Itoa(65)` or `fmt.Sprint(65)`.)

- **A** is incorrect because `string(65)` is valid Go (though `go vet` warns about it as a common mistake).
- **B** is incorrect because `string(int)` converts code points, not base-10 digits.
- **D** is incorrect because `65` is a valid Unicode code point.

</details>

---

### 83. What will this code output?

```go
package main

import "fmt"

type box struct {
	v any
}

func main() {
	a := box{v: []int{1}}
	b := box{v: []int{1}}
	fmt.Println(a == b)
}
```

**A:** Runtime panic

**B:** `false`

**C:** Compilation error

**D:** `true`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Combining Question 31 (struct equality), Question 61 (uncomparable fields), and Question 64 (comparing interfaces holding slices):

At compile time, `box` appears comparable because its field `v` has interface type `any` (interfaces are statically comparable). At runtime, comparing `a == b` compares `a.v == b.v`. Because both hold `[]int`, an uncomparable dynamic type, Go panics: `comparing uncomparable type []int`.

- **B** and **D** are incorrect because comparing slices inside interfaces panics.
- **C** is incorrect because static comparability only sees `any`, not `[]int`.

</details>

---

### 84. What will this code output?

```go
package main

import (
	"errors"
	"fmt"
)

func safeRun() (err error) {
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("recovered: %v", r)
		}
	}()
	panic("boom")
}

func main() {
	err := safeRun()
	fmt.Println(err != nil, errors.Is(err, errors.New("recovered: boom")), err)
}
```

**A:** `false false <nil>`

**B:** `true true recovered: boom`

**C:** Uncaught panic

**D:** `true false recovered: boom`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

This brings together named returns in `defer` (Question 40), `errors.New` identity (Question 68), and `recover()` (Question 75):
1. `panic("boom")` unwinds `safeRun`, triggering the deferred closure.
2. `recover()` catches `"boom"` and assigns `err = fmt.Errorf("recovered: %v", r)` to the named return parameter `err`.
3. `safeRun()` returns that `err` cleanly (`err != nil` is `true`).
4. `errors.Is(err, errors.New("recovered: boom"))` is `false`, because `errors.New(...)` creates a **separate** pointer instance that is not equal to `err` (even with the same text!).

- **A** is incorrect because `err` is updated via the named return parameter.
- **B** is incorrect because `errors.Is` does not compare error text strings—it checks error identity/unwrapping.
- **C** is incorrect because `recover()` caught the panic.

</details>

---

### 85. What will this code output?

```go
package main

import "fmt"

func newInt() *int {
	x := 42
	return &x
}

func main() {
	p := newInt()
	fmt.Println(*p)
}
```

**A:** Undefined behavior / garbage value

**B:** Compilation error: returning pointer to local variable

**C:** `42`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

In languages like C or C++, returning the address of a local stack variable produces a dangling pointer and undefined behavior.

In Go, the compiler performs **escape analysis** at compile time. Because `&x` outlives `newInt()`'s stack frame, `x` is said to **escape to the heap**—so Go automatically allocates `x` on the garbage-collected heap instead of the stack, making `return &x` completely safe and idiomatic.

- **A**, **B**, and **D** are incorrect because Go's escape analysis guarantees the pointed-to value remains valid as long as a reference exists.

</details>

---

### 86. What will this code output?

```go
package main

import "fmt"

func main() {
	go fmt.Print("goroutine ")
	fmt.Print("main ")
}
```

**A:** Nondeterministic: `main ` (most likely) or `main goroutine ` / `goroutine main `

**B:** Always `main goroutine `

**C:** Compilation error

**D:** Always `goroutine main `

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

The `go` keyword schedules `fmt.Print("goroutine ")` to run concurrently as a **goroutine**, and `main` immediately proceeds to `fmt.Print("main ")`.

Crucially, Go does **not** automatically wait for spawned goroutines when `main()` returns—once `main()` finishes, the entire program exits immediately. Because goroutine scheduling is nondeterministic, `main` usually exits before the spawned goroutine prints anything, though occasionally both may print in either order.

- **B** and **D** are incorrect because no synchronization coordinates `main` and the spawned goroutine.
- **C** is incorrect because `go fmt.Print(...)` is valid.

</details>

---

### 87. What will happen when this code runs?

```go
package main

import "fmt"

func main() {
	ch := make(chan int)
	ch <- 42
	fmt.Println(<-ch)
}
```

**A:** Prints `42`

**B:** Compilation error

**C:** Blocks silently forever without error

**D:** Runtime fatal error: all goroutines are asleep - deadlock

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

`make(chan int)` creates an **unbuffered channel** (capacity `0`). Sending on an unbuffered channel (`ch <- 42`) blocks until another goroutine is ready to receive (`<-ch`) at the same time—it is a synchronous handshake.

Because `main` is the only goroutine and blocks on `ch <- 42` before reaching `<-ch`, no goroutine can ever make progress. Go's runtime detects this and crashes with `fatal error: all goroutines are asleep - deadlock!`.

- **A** is incorrect because execution never reaches `<-ch`.
- **B** is incorrect because channel operations are syntactically valid.
- **C** is incorrect because Go's runtime actively detects when all goroutines are deadlocked.

</details>

---

### 88. What will this code output?

```go
package main

import "fmt"

func main() {
	ch := make(chan int)
	go func() {
		ch <- 42
	}()
	fmt.Println(<-ch)
}
```

**A:** Nondeterministic: `42` or nothing

**B:** `42`

**C:** Deadlock

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Combine Question 86 (spawning a goroutine) and Question 87 (unbuffered channel handshake):

Here, `main` calls `<-ch`, which **blocks** until the spawned goroutine executes `ch <- 42`. Because `main` waits for the handshake to complete before returning, the output is guaranteed to be `42` every single time.

- **A** is incorrect because `<-ch` synchronizes `main` with the goroutine before `main` can exit.
- **C** is incorrect because two goroutines participate in the send and receive.
- **D** is incorrect because the code is valid.

</details>

---

### 89. What will this code output? (Go 1.21+)

```go
package main

import (
	"fmt"
	"slices"
)

func main() {
	big := make([]int, 1000)
	small := big[:2]
	clipped := slices.Clip(small)

	fmt.Println(len(small), cap(small), len(clipped), cap(clipped))
}
```

**A:** `2 1000 2 2`

**B:** `2 1000 2 1000`

**C:** `2 2 2 2`

**D:** `1000 1000 2 2`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Revisiting sub-slicing (Question 32) and memory retention (Question 85):

`small := big[:2]` has length `2`, but its capacity remains `1000`. That means `small` still holds a pointer to the entire 1000-element backing array, preventing the garbage collector from freeing the unused 998 elements as long as `small` stays alive!

`slices.Clip(small)` returns `small[:len(small):len(small)]`, trimming unused capacity so `cap(clipped)` becomes `2` (matching `len`). Note that to actually release the backing array for GC, you must `copy` into a new slice or `slices.Clone(small)`—`Clip` prevents accidental `append` overwrites (Question 32), while `Clone` breaks the pointer reference to the large array.

- **B**, **C**, and **D** are incorrect because `big[:2]` preserves `cap == 1000` while `slices.Clip` sets `cap == len`.

</details>

---

### 90. What will this code output?

```go
package main

import "fmt"

func main() {
	ch := make(chan int, 3)
	ch <- 10
	ch <- 20
	fmt.Println(len(ch), cap(ch), <-ch, <-ch)
}
```

**A:** Deadlock

**B:** `3 3 20 10`

**C:** `2 3 20 10`

**D:** `2 3 10 20`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Unlike an unbuffered channel (Question 87), a **buffered channel** `make(chan int, 3)` holds up to `3` queued values without blocking the sender.

Just like slices, channels support `len(ch)` (number of items currently buffered: `2`) and `cap(ch)` (buffer capacity: `3`). Receives read values in **FIFO** (first-in, first-out) order: `10`, then `20`.

- **A** is incorrect because `2 <= 3` fits inside the buffer.
- **B** and **C** are incorrect because channels are FIFO queues, not LIFO stacks, and `len(ch)` counts queued items (`2`).

</details>

---

### 91. What will this code output? (Go 1.22+)

```go
package main

import "fmt"

func main() {
	ch := make(chan int, 3)
	for i := 0; i < 3; i++ {
		go func() {
			ch <- i
		}()
	}
	fmt.Println(<-ch + <-ch + <-ch)
}
```

**A:** `9`

**B:** `3`

**C:** Nondeterministic between `3` and `9`

**D:** Deadlock

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Combining Go 1.22 loop variables (Question 52) and channels (Question 90):

Because `i` is declared in the `for` header, each iteration creates a **distinct `i`** variable (`0`, `1`, `2`) captured by its goroutine. While the 3 goroutines may finish in any order, the three values sent into `ch` are guaranteed to be `0`, `1`, and `2`, so `<-ch + <-ch + <-ch` always sums to `3`. (Prior to Go 1.22, all three goroutines shared one `i` and could have sent `3 + 3 + 3 = 9`!)

- **A** and **C** are incorrect because Go 1.22+ gives each iteration its own `i`.
- **D** is incorrect because all three goroutines send one value each and `main` receives three values.

</details>

---

### 92. What will this code output?

```go
package main

import "fmt"

func main() {
	ch := make(chan int, 1)
	ch <- 7
	close(ch)

	v1, ok1 := <-ch
	v2, ok2 := <-ch
	fmt.Println(v1, ok1, v2, ok2)
}
```

**A:** `7 true` followed by a runtime panic

**B:** `0 false 0 false`

**C:** `7 true 0 false`

**D:** `7 true 7 false`

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Just as maps and type assertions use the **comma-ok** idiom (Questions 12 and 60), channel receives support `v, ok := <-ch`:
1. Closing `ch` does **not** discard values already in its buffer—`v1, ok1` drains `7, true`.
2. Once a closed channel is empty, subsequent receives **never block and never panic**. They immediately yield the element type's zero value (`0`) and `ok == false`.

- **A** is incorrect because receiving from a closed channel never panics.
- **B** is incorrect because buffered value `7` is still delivered first.
- **D** is incorrect because empty closed channels return the zero value `0`, not the last sent value.

</details>

---

### 93. What will happen when this code runs?

```go
package main

func main() {
	ch := make(chan int, 1)
	close(ch)
	ch <- 1
}
```

**A:** `ch <- 1` blocks forever (deadlock)

**B:** `ch <- 1` is silently ignored

**C:** Compilation error

**D:** Runtime panic: send on closed channel

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

In Question 92 we saw that *receiving* from a closed channel succeeds safely. By contrast, **sending** to a closed channel (or calling `close(ch)` a second time) always triggers a runtime panic: `panic: send on closed channel`. This holds true for both buffered and unbuffered channels, even if buffer space appears available.

- **A** and **B** are incorrect because Go panics rather than blocking or dropping the send.
- **C** is incorrect because channel closedness is a runtime state.

</details>

---

### 94. What will happen when this code runs?

```go
package main

import "fmt"

func main() {
	ch := make(chan int)
	go func() {
		ch <- 1
		ch <- 2
	}()
	for v := range ch {
		fmt.Print(v)
	}
}
```

**A:** Prints `12` and exits cleanly

**B:** Prints `12` and then crashes with a deadlock

**C:** Prints `120` and exits cleanly

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

`for v := range ch` receives values from `ch` repeatedly until `ch` is explicitly **closed** with `close(ch)`.

Here, the sender goroutine sends `1` and `2` and then returns **without** calling `close(ch)`. After `main` prints `12`, it waits on `ch` for a third value that will never arrive, causing a fatal deadlock!

- **A** and **C** are incorrect because a channel does not close automatically when a goroutine exits.
- **D** is incorrect because `for range` over channels is valid Go.

</details>

---

### 95. What will this code output? (Go 1.20+)

```go
package main

import (
	"fmt"
	"strings"
	"unsafe"
)

func main() {
	s := "hello world"
	sub := s[:5]
	cloned := strings.Clone(sub)

	fmt.Println(unsafe.StringData(s) == unsafe.StringData(sub), unsafe.StringData(s) == unsafe.StringData(cloned))
}
```

**A:** `false false`

**B:** `true true`

**C:** `true false`

**D:** `false true`

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Just as sub-slicing a large slice retains its backing array (Question 89), slicing a `string` (`sub := s[:5]`) creates a string header pointing directly to the **same** underlying bytes (`unsafe.StringData(s) == unsafe.StringData(sub)` is `true`).

If `s` were a 10 MB log line and you kept `sub` long-term, all 10 MB would remain pinned in memory. Calling `strings.Clone(sub)` allocates a fresh 5-byte copy (`false`), allowing the original string to be garbage collected.

- **A**, **B**, and **D** are incorrect because `sub` shares `s`'s backing bytes while `strings.Clone` allocates an independent buffer.

</details>

---

### 96. What will happen when this code runs?

```go
package main

import "fmt"

func main() {
	var ch chan int
	fmt.Println(<-ch)
}
```

**A:** Runtime fatal error: all goroutines are asleep - deadlock

**B:** Runtime panic: nil channel receive

**C:** Compilation error

**D:** Prints `0`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Compare the behaviors of `nil` containers across Go (Questions 4, 7, 35, 92):
- Reading from a `nil` map returns the zero value.
- Receiving from a **closed** channel returns the zero value.
- Receiving from (or sending to) a **`nil` channel blocks forever**! (Meanwhile, calling `close(ch)` on a `nil` channel panics.)

Because `main` is the only goroutine and blocks forever on `<-ch`, Go crashes with a deadlock error.

- **B** is incorrect because `nil` channel sends/receives block rather than panicking.
- **C** is incorrect because `var ch chan int` is valid.
- **D** is incorrect because a `nil` channel is uninitialized, not closed.

</details>

---

### 97. What will this code output?

```go
package main

import "fmt"

func sendOnly(ch chan<- int) {
	fmt.Println(<-ch)
}

func main() {
	ch := make(chan int, 1)
	ch <- 5
	sendOnly(ch)
}
```

**A:** `5`

**B:** Compilation error

**C:** Runtime panic

**D:** Deadlock

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Go lets you restrict channel parameters to one direction in the type system:
- `chan<- int` is **send-only** (you can send to it and `close` it, but cannot receive from it).
- `<-chan int` is **receive-only** (you can receive from it, but cannot send or `close` it).

Attempting `<-ch` inside `sendOnly` is caught at compile time (`invalid operation: cannot receive from send-only channel ch`).

- **A**, **C**, and **D** are incorrect because channel directionality is enforced statically by the compiler.

</details>

---

### 98. What will this code output?

```go
package main

import "fmt"

func main() {
	ch1 := make(chan string, 1)
	ch2 := make(chan string, 1)
	ch1 <- "one"
	ch2 <- "two"

	select {
	case v := <-ch1:
		fmt.Println(v)
	case v := <-ch2:
		fmt.Println(v)
	}
}
```

**A:** Always `one`

**B:** Always `two`

**C:** Nondeterministic: either `one` or `two`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

`select` waits until one of its channel cases can proceed. When **multiple** cases are ready at the same time (here both `ch1` and `ch2` already have buffered items), Go's runtime picks one **uniformly at random** so no case is starved by source order.

- **A** and **B** are incorrect because `select` does not prioritize cases from top to bottom.
- **D** is incorrect because `select` syntax is valid.

</details>

---

### 99. What will this code output?

```go
package main

import "fmt"

func main() {
	ch := make(chan int)
	select {
	case v := <-ch:
		fmt.Println("received", v)
	default:
		fmt.Println("empty")
	}
}
```

**A:** `empty`

**B:** Deadlock

**C:** `received 0`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Adding a `default` branch makes a `select` statement **non-blocking**. If no channel case is immediately ready, Go executes `default` instead of waiting—printing `empty`.

- **B** is incorrect because `default` prevents blocking.
- **C** is incorrect because `ch` is open and empty, not closed.
- **D** is incorrect because `default` in `select` is idiomatic Go.

</details>

---

### 100. What will this code output?

```go
package main

import "fmt"

func main() {
	var ch1 chan int
	ch2 := make(chan int, 1)
	ch2 <- 99

	select {
	case v := <-ch1:
		fmt.Println("ch1:", v)
	case v := <-ch2:
		fmt.Println("ch2:", v)
	}
}
```

**A:** Runtime panic

**B:** Deadlock

**C:** Nondeterministic between `ch1` and `ch2`

**D:** `ch2: 99`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Combine Question 96 (`nil` channels) and Question 98 (`select`):

Outside a `select`, `<-ch1` on a `nil` channel blocks forever. **Inside** a `select`, any case whose channel is `nil` is **disabled** and never chosen! This is a core Go pattern for dynamically turning `select` cases on or off (for instance, setting a channel variable to `nil` once it closes). Thus `ch2` is always selected, printing `ch2: 99`.

- **A**, **B**, and **C** are incorrect because a `nil` channel in `select` simply disables its case.

</details>

---

### 101. What will this code output?

```go
package main

import "fmt"

func main() {
	ch1 := make(chan int)
	close(ch1)

	ch2 := make(chan int, 1)
	ch2 <- 99

	select {
	case v, ok := <-ch1:
		fmt.Println("ch1:", v, ok)
	case v := <-ch2:
		fmt.Println("ch2:", v)
	}
}
```

**A:** Always `ch2: 99`

**B:** Always `ch1: 0 false`

**C:** Nondeterministic: either `ch1: 0 false` or `ch2: 99`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Combine Question 92 (receiving from a closed channel never blocks) and Question 98 (`select` random selection):

Because `ch1` is closed, `<-ch1` is **always immediately ready** (yielding `0, false`). Meanwhile, `ch2` has `99` buffered, so `<-ch2` is *also* ready. Because both cases are ready, `select` picks uniformly at random between `ch1: 0 false` and `ch2: 99`. (This is why, inside a loop, failing to set a closed channel to `nil` causes a busy CPU spin!)

- **A** and **B** are incorrect because a closed channel is ready just like a buffered channel with data, and `select` chooses randomly among ready cases.
- **D** is incorrect because receiving from a closed channel never panics.

</details>

---

### 102. What will happen when this code runs?

```go
package main

import (
	"fmt"
	"sync"
)

func worker(wg sync.WaitGroup) {
	defer wg.Done()
	fmt.Print("work ")
}

func main() {
	var wg sync.WaitGroup
	wg.Add(1)
	go worker(wg)
	wg.Wait()
	fmt.Println("done")
}
```

**A:** Prints `work ` and crashes with a deadlock

**B:** Compilation error

**C:** Prints `done` immediately

**D:** Prints `work done` and exits cleanly

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Combine struct copying (Question 15) and concurrency! `sync.WaitGroup` is a struct, so `worker(wg sync.WaitGroup)` receives a **copy** of `main`'s `wg`.

Inside `worker`, `wg.Done()` decrements the copy's internal counter, leaving `main`'s `wg` counter at `1` forever. After the goroutine prints `work `, `wg.Wait()` in `main` deadlocks! Always pass `*sync.WaitGroup` (or capture `wg` in a closure).

- **B** is incorrect because copying `sync.WaitGroup` compiles (though `go vet` warns against it).
- **C** and **D** are incorrect because `main`'s `wg` is never decremented to `0`.

</details>

---

### 103. What will happen when this code runs?

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var wg sync.WaitGroup
	go func() {
		wg.Add(1)
		defer wg.Done()
		fmt.Print("hi ")
	}()
	wg.Wait()
	fmt.Println("done")
}
```

**A:** Always prints `hi done`

**B:** Compilation error

**C:** Always deadlocks

**D:** Nondeterministic: `wg.Wait()` may return before the goroutine calls `wg.Add(1)`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

In Question 102, `wg.Add(1)` happened in `main` before `go`. Here, `wg.Add(1)` was moved **inside** the spawned goroutine.

That introduces a race condition: `main` can reach `wg.Wait()` while the counter is still `0`, immediately return, print `done`, and exit the process before the goroutine even starts running `wg.Add(1)`. Always call `wg.Add` in the parent goroutine *before* launching `go`.

- **A** and **C** are incorrect because the outcome depends on goroutine scheduling.
- **B** is incorrect because the code compiles cleanly.

</details>

---

### 104. What will happen when this code runs?

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var mu sync.Mutex
	mu.Lock()
	mu.Lock()
	fmt.Println("acquired")
}
```

**A:** Prints `acquired`

**B:** Runtime fatal error: all goroutines are asleep - deadlock

**C:** Compilation error

**D:** Runtime panic: recursive lock

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

`sync.Mutex` in Go is **not reentrant**. A mutex does not track which goroutine acquired it—it only tracks whether it is locked or unlocked.

Calling `mu.Lock()` a second time in the same goroutine while already holding the lock blocks forever waiting for itself to call `Unlock()`, resulting in a deadlock.

- **A** is incorrect because Go mutexes cannot be re-entered by the holding goroutine.
- **C** and **D** are incorrect because it compiles and deadlocks at runtime.

</details>

---

### 105. What will happen when this code runs?

```go
package main

import (
	"fmt"
	"sync"
)

func lockCopy(mu sync.Mutex) {
	mu.Lock()
	fmt.Println("locked")
	mu.Unlock()
}

func main() {
	var mu sync.Mutex
	mu.Lock()
	lockCopy(mu)
	mu.Unlock()
}
```

**A:** Deadlock

**B:** Compilation error

**C:** Runtime panic

**D:** Prints `locked` and exits cleanly

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Combine struct copying (Question 102) and `sync.Mutex` (Question 104):

`mu` is locked in `main` and then passed **by value** to `lockCopy(mu sync.Mutex)`. Passing a `sync.Mutex` struct by value copies its internal locked state! Inside `lockCopy`, `mu.Lock()` sees the copied mutex as already locked, and because no other code holds a reference to that copy to ever unlock it, `lockCopy` deadlocks forever. Always pass `*sync.Mutex`.

- **B** and **C** are incorrect because copying structs is valid Go (though `go vet` warns about copying `sync.Mutex`).
- **D** is incorrect because `lockCopy` blocks on a locked copy of `mu`.

</details>

---

### 106. What will happen when this code runs?

```go
package main

import (
	"fmt"
	"time"
)

func main() {
	defer func() {
		if r := recover(); r != nil {
			fmt.Println("recovered:", r)
		}
	}()

	go func() {
		panic("boom")
	}()

	time.Sleep(50 * time.Millisecond)
	fmt.Println("done")
}
```

**A:** Prints `recovered: boom` and `done`

**B:** Prints `recovered: boom` and exits

**C:** Prints `done` and exits cleanly

**D:** Uncaught panic crashes the entire program

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Combine `recover()` (Question 75) and goroutines (Question 86):

`defer` and `recover()` are strictly **per-goroutine**. A `panic` unwinds only the call stack of the goroutine where it occurred. Because the spawned goroutine has no `defer recover()` of its own, its panic goes uncaught and crashes the entire Go process—`main`'s `defer` cannot intercept it.

- **A**, **B**, and **C** are incorrect because `main`'s deferred handler only catches panics on `main`'s goroutine.

</details>

---

### 107. What will this code output? (Go 1.21+)

```go
package main

import "fmt"

func main() {
	defer func() {
		r := recover()
		fmt.Println(r == nil)
	}()
	panic(nil)
}
```

**A:** `true`

**B:** `false`

**C:** Compilation error

**D:** Runtime panic (uncaught)

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Before Go 1.21, calling `panic(nil)` caused `recover()` to return `nil`, making an explicit `panic(nil)` indistinguishable from no panic at all.

Since **Go 1.21**, `panic(nil)` causes the runtime to wrap it in a `*runtime.PanicNilError`, so `recover()` returns a non-nil value and `r == nil` evaluates to `false`.

- **A** is incorrect because Go 1.21+ replaces `nil` panic values with `*runtime.PanicNilError`.
- **C** is incorrect because `panic(nil)` compiles cleanly.
- **D** is incorrect because the deferred closure catches the panic.

</details>

---

### 108. What will this code output?

```go
package main

import (
	"fmt"
	"unsafe"
)

func main() {
	var a struct{}
	var b [1000]struct{}
	fmt.Println(unsafe.Sizeof(a), unsafe.Sizeof(b))
}
```

**A:** `0 1000`

**B:** `1 1000`

**C:** `0 0`

**D:** `8 8000`

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

An empty struct `struct{}` has zero fields and occupies **`0` bytes** in memory. Consequently, an array of `1000` empty structs (`[1000]struct{}`) also occupies `1000 * 0 = 0` bytes.

This zero-memory guarantee is why `chan struct{}` (for signaling) and `map[string]struct{}` (for sets) are idiomatic in Go.

- **A**, **B**, and **D** are incorrect because Go guarantees `struct{}` takes 0 bytes (unlike C++ where empty structs are at least 1 byte).

</details>

---

### 109. On a 64-bit architecture, what will this code output?

```go
package main

import (
	"fmt"
	"unsafe"
)

type padded struct {
	a bool
	b int64
	c bool
}

type compact struct {
	b int64
	a bool
	c bool
}

func main() {
	fmt.Println(unsafe.Sizeof(padded{}), unsafe.Sizeof(compact{}))
}
```

**A:** `10 10`

**B:** `24 24`

**C:** `16 16`

**D:** `24 16`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Go aligns struct fields to their natural alignment boundaries (`int64` requires 8-byte alignment, `bool` requires 1-byte) and pads total struct size to a multiple of its largest field alignment:
- `padded`: `a` (1 byte) + 7 bytes padding + `b` (8 bytes) + `c` (1 byte) + 7 bytes trailing padding = **`24` bytes**.
- `compact`: `b` (8 bytes) + `a` (1 byte) + `c` (1 byte) + 6 bytes trailing padding = **`16` bytes**.

Ordering struct fields from largest to smallest alignment saves memory without changing any behavior.

- **A**, **B**, and **C** are incorrect because they ignore alignment padding rules.

</details>

---

### 110. On a 64-bit architecture, what will this code output?

```go
package main

import (
	"fmt"
	"unsafe"
)

func main() {
	s := "a very long string in Go"
	sl := []int{1, 2, 3, 4, 5}
	fmt.Println(unsafe.Sizeof(s), unsafe.Sizeof(sl))
}
```

**A:** `24 40`

**B:** `16 24`

**C:** `8 8`

**D:** `16 40`

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Recall Question 1 (slice header) and Question 95 (string header): `unsafe.Sizeof` measures the size of the **value header itself**, not the backing data it points to:
- On 64-bit, a `string` header holds `(data pointer, len)` = `8 + 8 = 16` bytes, no matter how long the string is.
- On 64-bit, a `slice` header holds `(data pointer, len, cap)` = `8 + 8 + 8 = 24` bytes, no matter how many elements are in the slice.

- **A**, **C**, and **D** are incorrect because `unsafe.Sizeof` never follows pointers to count backing buffer bytes.

</details>

---

### 111. What happens if two goroutines concurrently write to the same `map` without synchronization, even with `defer recover()`?

```go
package main

func main() {
	defer func() { _ = recover() }()
	m := make(map[int]int)
	done := make(chan struct{})
	go func() {
		for i := 0; i < 1000; i++ {
			m[i] = i
		}
		close(done)
	}()
	for i := 0; i < 1000; i++ {
		m[i] = i
	}
	<-done
}
```

**A:** `recover()` catches the error and exits cleanly

**B:** Compilation error

**C:** Fatal runtime error (`concurrent map writes`) that cannot be recovered

**D:** One write overwrites the other safely

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Combine maps (Question 41) and panics across goroutines (Question 106):

Go's built-in `map` is not safe for concurrent writes (or concurrent read + write). When the runtime detects unsynchronized concurrent map writes, it aborts with a **fatal runtime error** (`fatal error: concurrent map writes`) rather than a recoverable `panic`. Fatal errors cannot be caught by `recover()` anywhere, immediately terminating the program. Protect concurrent map access with a `sync.Mutex`, `sync.RWMutex`, or `sync.Map`.

- **A** and **D** are incorrect because concurrent map writes trigger an unrecoverable fatal error.
- **B** is incorrect because the code compiles cleanly.

</details>

---

### 112. What will this code output?

```go
package main

import "fmt"

func main() {
	m := map[int]string{1: "a", 2: "b", 3: "c"}
	for k := range m {
		fmt.Print(k)
	}
}
```

**A:** Nondeterministic: iteration order is randomized

**B:** Always `321`

**C:** Always the same order across runs

**D:** Always `123`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Just like `select` randomizes among ready cases (Question 98), Go intentionally randomizes `for range` iteration order over a `map` by picking a random starting bucket offset on every loop. This ensures programs never accidentally depend on hash table ordering. If you need sorted output, collect and sort the keys with `slices.Sort`.

- **B**, **C**, and **D** are incorrect because Go's runtime actively randomizes map iteration order.

</details>

---

### 113. What will this code output?

```go
package main

import (
	"fmt"
	"math"
)

func main() {
	m := make(map[float64]int)
	nan := math.NaN()
	m[nan] = 1
	m[nan] = 2

	fmt.Println(len(m), m[nan])
}
```

**A:** `1 2`

**B:** `2 0`

**C:** `2 2`

**D:** `1 0`

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

By IEEE 754 floating-point rules, `NaN != NaN` is always `true`.

`float64` is a valid comparable map key type, so `m[nan] = 1` hashes `nan` and inserts an entry. When `m[nan] = 2` runs next, Go checks key equality (`nan == nan`), which evaluates to `false`! Instead of overwriting the first entry, Go inserts a **second** distinct entry (`len(m) == 2`). Similarly, looking up `m[nan]` fails to match either entry and returns the zero value `0`.

- **A**, **C**, and **D** are incorrect because `NaN` never compares equal to itself, preventing both updates and lookups.

</details>

---

### 114. What will this code output?

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var rw sync.RWMutex
	rw.RLock()
	rw.RLock()
	fmt.Println("both read locks acquired")
	rw.RUnlock()
	rw.RUnlock()
}
```

**A:** Runtime panic

**B:** Deadlock

**C:** `both read locks acquired`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Unlike `sync.Mutex` (Question 104), `sync.RWMutex` permits multiple concurrent **readers** (`RLock`) as long as no writer is waiting.

Acquiring `RLock()` twice in the same goroutine succeeds here because no other goroutine is calling `Lock()`. However, recursive `RLock()` is still discouraged in real code: if another goroutine calls `Lock()` between the two `RLock()` calls, the second `RLock()` blocks behind the pending writer—causing a deadlock!

- **A**, **B**, and **D** are incorrect because no writer is competing for the lock in this single-goroutine program.

</details>

---

### 115. What will this code output?

```go
package main

import (
	"fmt"
	"sync"
	"sync/atomic"
)

func main() {
	var counter atomic.Int64
	var wg sync.WaitGroup

	for i := 0; i < 100; i++ {
		wg.Add(1)
		go func() {
			defer wg.Done()
			counter.Add(1)
		}()
	}
	wg.Wait()
	fmt.Println(counter.Load())
}
```

**A:** `100`

**B:** Nondeterministic (less than or equal to 100)

**C:** `0`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Plain `counter++` across 100 goroutines would cause a data race (lost updates). `atomic.Int64` uses hardware-level atomic CPU instructions (`Add`, `Load`) that are safe for concurrent access without a mutex.

Because `wg.Add(1)` runs before `go` (avoiding Question 103's race) and `wg.Wait()` waits for all 100 goroutines to finish, `counter.Load()` is guaranteed to print `100`.

- **B** is incorrect because `atomic.Int64.Add` is race-free.
- **C** and **D** are incorrect because all 100 goroutines complete before `Load()`.

</details>

---

### 116. What will this code output?

```go
package main

import (
	"fmt"
	"sync"
)

func main() {
	var once sync.Once
	for i := 0; i < 2; i++ {
		func() {
			defer func() { _ = recover() }()
			once.Do(func() {
				fmt.Print("run ")
				panic("fail")
			})
		}()
	}
	fmt.Println("end")
}
```

**A:** `run run end`

**B:** Uncaught panic

**C:** `end`

**D:** `run end`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

`sync.Once.Do` guarantees that its function runs **at most once**—not "until it succeeds once."

In the first iteration, `once.Do` runs, prints `run `, and panics; the wrapper's `defer recover()` catches `"fail"`. Even though the function panicked, `sync.Once` marks itself as already executed (via a `defer` inside `Do`), so the second iteration's `once.Do` is a no-op.

- **A** is incorrect because `sync.Once` never retries after a panic.
- **B** and **C** are incorrect because the first call prints `run ` and the anonymous wrapper recovers the panic.

</details>

---

### 117. What will this code output?

```go
package main

import (
	"fmt"
	"reflect"
)

func main() {
	var a []int
	b := []int{}
	fmt.Println(len(a) == len(b), reflect.DeepEqual(a, b))
}
```

**A:** `true true`

**B:** `false false`

**C:** `true false`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Revisiting Question 4 (`nil` slices): both a `nil` slice (`var a []int`) and an allocated empty slice (`b := []int{}`) have `len == 0`, so `len(a) == len(b)` is `true`.

However, `reflect.DeepEqual` explicitly distinguishes between a `nil` slice and a non-nil empty slice, returning `false`. Keep this in mind in unit tests (or use `slices.Equal(a, b)`, which treats `nil` and empty slices as equal).

- **A** is incorrect because `reflect.DeepEqual` considers `nil` and non-nil empty slices unequal.
- **B** is incorrect because both slices have length `0`.
- **D** is incorrect because `reflect.DeepEqual` accepts any values.

</details>

---

### 118. What will this code output?

```go
package main

import "fmt"

func equal[T any](a, b T) bool {
	return a == b
}

func main() {
	fmt.Println(equal(1, 1))
}
```

**A:** Compilation error

**B:** `false`

**C:** `true`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Recall Question 61 (slices are not comparable): in generics, type parameters must state what operations they support in their **constraint**.

The constraint `any` allows *every* type—including slices and maps, which do not support `==`. Therefore, the compiler rejects `a == b` inside `equal` (`invalid operation: a == b (incomparable types in type set)`), even though `main` only called `equal(1, 1)`. Replacing `any` with `comparable` fixes it.

- **B**, **C**, and **D** are incorrect because generic constraints are checked at compile time.

</details>

---

### 119. What will this code output?

```go
package main

import "fmt"

type myInt int

func double[T ~int](v T) T {
	return v * 2
}

func main() {
	var x myInt = 21
	fmt.Println(double(x))
}
```

**A:** Compilation error

**B:** Runtime panic

**C:** `21`

**D:** `42`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Revisiting defined types (Question 33) and generics (Question 118):

A constraint of `int` matches *only* the exact type `int`, rejecting `type myInt int`. Adding the tilde `~int` means **"any type whose underlying type is `int`"**, which matches both `int` and `myInt`. Thus `double(x)` compiles cleanly and returns `myInt(42)`.

- **A** is incorrect because `~int` explicitly permits defined types with underlying type `int`.
- **B** and **C** are incorrect because `21 * 2 == 42`.

</details>

---

### 120. What will this code output?

```go
package main

import "fmt"

func zeroVal[T any]() T {
	var zero T
	return zero
}

func main() {
	fmt.Println(zeroVal[int](), zeroVal[string]() == "", zeroVal[[]int]() == nil)
}
```

**A:** `0 false false`

**B:** `0 true true`

**C:** Compilation error: cannot declare `var zero T` for generic `T`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

How do you return a "zero value" in a generic function when `T` could be an `int`, a `string`, a `struct`, or a slice? You cannot write `return nil` or `return 0`, because neither works for all types `T`.

Instead, declaring `var zero T` (a zero-initialized local variable of type `T`) works for **every** Go type, yielding `0` for `int`, `""` for `string`, and `nil` for `[]int`.

- **A** is incorrect because `""` is the zero value of `string` and `nil` is the zero value of `[]int`.
- **C** and **D** are incorrect because `var zero T` is the idiomatic Go pattern for generic zero values.

</details>

---

### 121. What will this code output?

```go
package main

import "fmt"

type speaker interface {
	speak() string
}

type dog struct{}

func (dog) speak() string { return "woof" }

func speakAll(list []speaker) {
	for _, s := range list {
		fmt.Println(s.speak())
	}
}

func main() {
	dogs := []dog{{}, {}}
	speakAll(dogs)
}
```

**A:** Compilation error

**B:** Prints `woof` twice

**C:** Runtime panic

**D:** Prints nothing

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Combining slices (Question 110) and interfaces (Questions 47 and 59):

Even though `dog` implements `speaker`, `[]dog` is **not** assignable to `[]speaker`! Why? Because a slice header points to a contiguous array in memory: each `dog` here takes `0` bytes, whereas each `speaker` interface value takes `16` bytes `(type, data)` on 64-bit! Converting `[]dog` to `[]speaker` automatically would require allocating a brand-new slice and boxing every element, which Go refuses to do implicitly (`cannot use dogs (variable of type []dog) as []speaker value`).

- **B**, **C**, and **D** are incorrect because Go has no slice covariance; it fails at compile time.

</details>

---

### 122. What will this code output?

```go
package main

import (
	"encoding/json"
	"fmt"
)

type user struct {
	Name string
	age  int
}

func main() {
	u := user{Name: "Alice", age: 30}
	b, _ := json.Marshal(u)
	fmt.Println(string(b))
}
```

**A:** Runtime panic

**B:** `{"Name":"Alice","age":30}`

**C:** `{}`

**D:** `{"Name":"Alice"}`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

`encoding/json` inspects struct fields at runtime using reflection (`reflect`), which obeys Go's package visibility rules: external packages can only read and write **exported** struct fields (those starting with an uppercase letter).

Because `age` starts with a lowercase letter, it is unexported and `json.Marshal` silently skips it—producing `{"Name":"Alice"}`.

- **A** is incorrect because omitting unexported fields is normal behavior.
- **B** is incorrect because unexported fields are never marshaled by `encoding/json`.
- **C** is incorrect because `Name` is exported.

</details>

---

### 123. What will this code output?

```go
package main

import (
	"encoding/json"
	"fmt"
)

func main() {
	var data any
	_ = json.Unmarshal([]byte(`{"count": 5}`), &data)
	m := data.(map[string]any)
	fmt.Printf("%T\n", m["count"])
}
```

**A:** `int`

**B:** `float64`

**C:** `json.Number`

**D:** `int64`

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

When `json.Unmarshal` decodes into a concrete struct (`struct { Count int }`), it knows the target Go type is `int`.

When you unmarshal into `any` (`interface{}`), `encoding/json` has no concrete numeric type hint—JSON itself only has a single `number` type—so it defaults to decoding all JSON numbers as **`float64`**. (If you need exact integer or decimal precision when decoding into `any`, use `json.NewDecoder` with `dec.UseNumber()`.)

- **A**, **C**, and **D** are incorrect because `float64` is `json.Unmarshal`'s default type for JSON numbers into `any`.

</details>

---

### 124. What will this code output?

```go
package main

import (
	"context"
	"fmt"
)

func main() {
	parent, cancel := context.WithCancel(context.Background())
	child, _ := context.WithCancel(parent)
	cancel()

	<-child.Done()
	fmt.Println(child.Err())
}
```

**A:** Deadlock

**B:** `<nil>`

**C:** `context canceled`

**D:** `context deadline exceeded`

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

`context.Context` forms a tree of cancellation signals: canceling a **parent** context immediately cancels every derived **child** context beneath it.

Calling `cancel()` closes both `parent.Done()` and `child.Done()`. Remember from Question 92 that receiving from a closed channel never blocks, so `<-child.Done()` returns immediately and `child.Err()` reports `context.Canceled` (`"context canceled"`).

- **A** is incorrect because `cancel()` closes `child.Done()`.
- **B** is incorrect because `child.Err()` becomes non-nil as soon as `child.Done()` closes.
- **D** is incorrect because `context.WithCancel` yields `context.Canceled`, not `context.DeadlineExceeded`.

</details>

---

### 125. What will this code output?

```go
package main

import (
	"context"
	"fmt"
)

func main() {
	parent, parentCancel := context.WithCancel(context.Background())
	defer parentCancel()

	_, childCancel := context.WithCancel(parent)
	childCancel()

	fmt.Println(parent.Err())
}
```

**A:** `context canceled`

**B:** Runtime panic

**C:** Deadlock

**D:** `<nil>`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Compare this directly with Question 124: cancellation in `context.Context` flows strictly **top-down** (parent to child), never bottom-up!

Calling `childCancel()` cancels only that child context and its descendants, leaving `parent` active with `parent.Err() == nil`. This lets individual requests or subtasks abort or time out without tearing down sibling tasks or the parent server context.

- **A** is incorrect because canceling a child never cancels its parent.
- **B** and **C** are incorrect because `parent.Err()` is a non-blocking check returning `nil`.

</details>

---

### 126. What will this code output?

```go
package main

import (
	"context"
	"fmt"
	"time"
)

func main() {
	ctx, cancel := context.WithTimeout(context.Background(), 10*time.Millisecond)
	defer cancel()

	<-ctx.Done()
	fmt.Println(ctx.Err())
}
```

**A:** `context canceled`

**B:** `context deadline exceeded`

**C:** `<nil>`

**D:** Deadlock

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

`context.WithTimeout` cancels the context automatically once the duration elapses (unless `cancel()` is called earlier).

Because `defer cancel()` only runs when `main` returns, the `10ms` timer expires first, closing `ctx.Done()` and setting `ctx.Err()` to `context.DeadlineExceeded` (`"context deadline exceeded"`). Calling `defer cancel()` is still best practice so internal timer resources are freed immediately if work finishes early.

- **A** is incorrect because `cancel()` was not called before the deadline expired.
- **C** and **D** are incorrect because `ctx.Done()` closes when the timeout fires.

</details>

---

### 127. What will this code output?

```go
package main

import (
	"context"
	"fmt"
)

type keyA struct{}
type keyB struct{}

func main() {
	ctx := context.WithValue(context.Background(), keyA{}, "alpha")
	ctx = context.WithValue(ctx, keyB{}, "beta")
	fmt.Println(ctx.Value(keyA{}), ctx.Value(keyB{}))
}
```

**A:** `beta beta`

**B:** `<nil> beta`

**C:** `alpha beta`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Combine empty structs (Question 108) and contexts (Question 124):

`context.WithValue` stores `(key, val)` using `any` and compares keys using `==`—which checks **both dynamic type and value**. Even though `keyA{}` and `keyB{}` are both zero-byte empty structs, they are distinct types, so `keyA{} == keyB{}` is `false` and they cannot collide! That is why Go recommends unexported zero-sized struct types as context keys instead of plain `string` keys.

- **A** and **B** are incorrect because `keyB{}` does not overwrite `keyA{}`.
- **D** is incorrect because empty struct values are comparable.

</details>

---

### 128. What can this code output after `runtime.GC()`?

```go
package main

import (
	"fmt"
	"runtime"
	"sync"
)

func main() {
	p := &sync.Pool{}
	p.Put("cached")
	runtime.GC()
	fmt.Println(p.Get())
}
```

**A:** `<nil>` (or `cached` depending on runtime GC victim cache)

**B:** Compilation error

**C:** Always `cached`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`sync.Pool` is built for reusing temporary allocations across goroutines to reduce garbage collection pressure—it is **not** a durable cache.

During garbage collection (`runtime.GC()`), pooled objects may be cleared (a single GC moves items to a temporary victim cache and a second GC clears them). Never assume something `Put` into a `sync.Pool` will still be there on the next `Get()`.

- **B** and **D** are incorrect because `p.Get()` safely returns `nil` when empty.
- **C** is incorrect because `sync.Pool` makes no retention guarantee across GC cycles.

</details>

---

### 129. What will this code output?

```go
package main

import (
	"context"
	"fmt"
)

func main() {
	ctx, cancel := context.WithCancel(context.Background())
	ch := make(chan int)
	done := make(chan struct{})

	go func() {
		defer close(done)
		select {
		case ch <- 42:
			fmt.Println("sent")
		case <-ctx.Done():
			fmt.Println("aborted")
		}
	}()

	cancel()
	<-done
}
```

**A:** `sent`

**B:** `aborted`

**C:** Deadlock

**D:** Nondeterministic: either `sent` or `aborted`

<details>
<summary><b>Answer</b></summary>

#### Answer: B

**Explanation:**

Combining unbuffered channels (Question 87), `select` (Question 98), and `context.WithCancel` (Question 124):

Nobody ever receives from `ch`, so `ch <- 42` can never succeed (`select` would block forever on it alone—causing a **goroutine leak**). By adding `case <-ctx.Done():`, calling `cancel()` closes `ctx.Done()`, immediately unblocking the goroutine to print `aborted`, close `done`, and exit cleanly.

- **A** and **D** are incorrect because `main` never receives from `ch`, so `ch <- 42` is never ready.
- **C** is incorrect because `cancel()` unblocks the goroutine via `<-ctx.Done()`.

</details>

---

### 130. What will this code output? (Go 1.22+)

```go
package main

import "fmt"

func main() {
	ptrs := make([]*int, 3)
	for i := 0; i < 3; i++ {
		ptrs[i] = &i
	}
	fmt.Println(ptrs[0] == ptrs[1], *ptrs[0], *ptrs[1], *ptrs[2])
}
```

**A:** `true 3 3 3`

**B:** `true 0 1 2`

**C:** `false 0 1 2`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: C

**Explanation:**

Combining Go 1.22 loop variables (Question 52) and escape analysis (Question 85):

Because `i` has per-iteration scope in Go 1.22+ *and* its address `&i` escapes into `ptrs`, Go allocates a **separate heap integer** for each iteration of the loop! Thus `ptrs[0]`, `ptrs[1]`, and `ptrs[2]` hold distinct addresses (`ptrs[0] == ptrs[1]` is `false`) pointing to `0`, `1`, and `2`. (Before Go 1.22, all three pointers pointed to the same `i` variable, printing `true 3 3 3`.)

- **A** and **B** are incorrect because each iteration allocates its own `i` on the heap.
- **D** is incorrect because taking `&i` of a loop variable is valid Go.

</details>

---

### 131. What will this code output?

```go
package main

import "fmt"

func main() {
	a := []int{1, 2, 3, 4}
	b := a[:2]
	d := a[1:4]
	c := append(b, 99)

	fmt.Println(a, c, d)
}
```

**A:** `[1 2 99 4] [1 2 99] [2 99 4]`

**B:** `[1 2 3 4] [1 2 99] [2 3 4]`

**C:** `[1 2 99 4] [1 2 99] [2 3 4]`

**D:** `[1 2 3 4] [1 2 99] [2 99 4]`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Bringing together our entire slice mental model (Questions 1, 6, 26, 29, 32):
1. `a` has `len=4, cap=4` (`[1 2 3 4]`).
2. `b := a[:2]` shares `a`'s backing array with `len=2, cap=4` (`[1 2]`).
3. `d := a[1:4]` also shares `a`'s backing array (`[2 3 4]`, where `d[1]` is `a[2]`).
4. Because `b` has spare capacity (`len 2 < cap 4`), `append(b, 99)` overwrites slot `2` of the shared backing array (`a[2] = 99`), producing `c = [1 2 99]` while silently mutating **both** `a` (`[1 2 99 4]`) and `d` (`[2 99 4]`)! (Using `b := a[:2:2]` would have forced `append` to allocate a new array.)

- **B**, **C**, and **D** are incorrect because `a`, `b`, `c`, and `d` all point into the exact same backing array.

</details>

---

### 132. What will this code output?

```go
package main

import (
	"errors"
	"fmt"
)

var errBoom = errors.New("boom")

type myErr struct{ msg string }

func (e *myErr) Error() string { return e.msg }

func run(shouldPanic bool) (err error) {
	var typedNil *myErr
	defer func() {
		if r := recover(); r != nil {
			err = fmt.Errorf("failed: %w", errBoom)
		}
	}()
	if !shouldPanic {
		return typedNil
	}
	panic("crash")
}

func main() {
	e1 := run(false)
	e2 := run(true)
	fmt.Println(e1 == nil, errors.Is(e2, errBoom))
}
```

**A:** `true true`

**B:** `true false`

**C:** `false false`

**D:** `false true`

<details>
<summary><b>Answer</b></summary>

#### Answer: D

**Explanation:**

Let's trace all four Go mechanics working together here:
1. **`run(false)`** returns `typedNil` (`*myErr` with value `nil`) as an `error` interface. As we saw in Question 56, an interface holding `(*myErr, nil)` has a non-nil dynamic type, so `e1 == nil` is **`false`**!
2. **`run(true)`** executes `panic("crash")`.
3. The `defer`red closure runs during unwinding (Question 67), catches `"crash"` with `recover()` (Question 75), and assigns `fmt.Errorf("failed: %w", errBoom)` to the **named return** variable `err` (Questions 40 and 84).
4. `errors.Is(e2, errBoom)` unwraps `%w` (Question 73) and returns **`true`**.

- **A**, **B**, and **C** are incorrect because `e1` holds a typed `nil` pointer (making `e1 != nil`) while `e2` wraps `errBoom` via `defer` + `recover` on the named return `err`.

</details>
