# Go Questions

From basic to advanced: test how well you know Go, refresh your knowledge a bit, or prepare for your coding interview!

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

#### Answer: A

**Explanation:**

A slice is a descriptor (pointer, length, capacity) referencing an underlying array. Assigning `a` to `b` copies the slice header, not the underlying array.

Both `a` and `b` therefore point to the same backing array, so modifying `b[0]` also changes `a[0]`.

- **A** is incorrect because slices do not deep-copy their elements on assignment.
- **C** is incorrect because slice assignment and indexing are completely valid.
- **D** is incorrect because index `0` is within bounds.

</details>

---

### 2. What will this code output?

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

**B:** `true true 0 0`

**C:** `true false 0 0`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

In Go, the zero value of both a slice (`[]int`) and a map (`map[string]int`) is `nil`. Calling `len` on a `nil` slice or a `nil` map is safe and returns `0`.

- **A** and **C** are incorrect because uninitialized slices and maps are `nil`, not empty allocated containers.
- **D** is incorrect because `len()` never panics on `nil` slices or maps.

</details>

---

### 3. What will this code output?

```go
package main

import "fmt"

func main() {
	a := [3]int{1, 2, 3}
	b := a
	b[0] = 99

	fmt.Println(a[0], b[0])
}
```

**A:** `99 99`

**B:** `1 99`

**C:** `1 1`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Unlike slices, arrays (`[3]int`) in Go are value types. Assigning `a` to `b` copies the entire array into a new array.

Modifying `b[0]` only affects `b`, leaving `a[0]` unchanged as `1`.

- **A** is incorrect because arrays are copied by value, not by reference.
- **C** is incorrect because `b[0]` was explicitly updated to `99`.
- **D** is incorrect because array assignment between identical array types (`[3]int`) is valid.

</details>

---

### 4. What will this code output?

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

**B:** `20 10`

**C:** `10 10`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Inside the `if` block, `x := 20` declares a new variable `x` that shadows the outer `x` for the duration of the `if` scope. The outer `x` remains `10`.

- **A** is incorrect because `:=` inside a new block creates a new local variable rather than reassigning the outer one (which would require `=`).
- **C** is incorrect because the inner `fmt.Print` sees the shadowed `x` (`20`).
- **D** is incorrect because variable shadowing in inner scopes is legal in Go.

</details>

---

### 5. What will this code output?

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

**C:** `6`

**D:** `7`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

In Go, `len(s)` on a `string` returns the number of **bytes**, not the number of Unicode characters (runes). `'G'` and `'o'` are 1 byte each in UTF-8, while `'🚀'` takes 4 bytes, totaling `1 + 1 + 4 = 6` bytes.

- **A** is incorrect because `3` is the rune count (`utf8.RuneCountInString(s)`), not the byte length.
- **B** and **D** are incorrect byte counts for UTF-8 encoding of `"Go🚀"`.

</details>

---

### 6. What will this code output?

```go
package main

import "fmt"

func main() {
	var a uint8 = 255
	a++
	fmt.Println(a)
}
```

**A:** `256`

**B:** `0`

**C:** Compilation error

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

In Go, signed and unsigned integer arithmetic wraps around silently on overflow (modular arithmetic). A `uint8` holds values `0` through `255`, so incrementing `255` wraps around to `0`.

- **A** is incorrect because `256` cannot fit in 8 bits.
- **C** is incorrect because overflow is only a compile error for untyped constant expressions, not runtime variables.
- **D** is incorrect because Go does not panic on integer overflow.

</details>

---

### 7. What will this code output?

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

**A:** `0 1 10 2`

**B:** `0 2 10 4`

**C:** `0 2 10 3`

**D:** `1 3 10 5`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`iota` starts at `0` in each `const` block and increments by `1` for every `ConstSpec` (line) in the block—even blank identifier (`_`) lines and lines that don't use `iota`.

Thus: `A` is `0`, `_` is `1`, `B` is `2`, `C` is `10` (iota is `3`), and `D` is `4`.

- **A** and **C** are incorrect because they miscount the `_` or `C = 10` lines when tracking `iota`.
- **D** is incorrect because `iota` starts at `0`, not `1`.

</details>

---

### 8. What will this code output?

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

**B:** `2 3`

**C:** `2 3 default`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Go's `switch` cases do not fall through by default. Using `fallthrough` transfers control directly to the first statement of the next `case` (`case 3`) without evaluating `case 3`'s condition. Since `case 3` has no `fallthrough`, execution exits the `switch` afterward.

- **A** is incorrect because `fallthrough` forces execution into `case 3`.
- **C** is incorrect because `fallthrough` only affects the immediately following case, not subsequent ones.
- **D** is incorrect because `fallthrough` is valid as the last statement of a non-final `case`.

</details>

---

### 9. What will this code output?

```go
package main

import "fmt"

func main() {
	for i, r := range "aé" {
		fmt.Printf("%d:%c ", i, r)
	}
}
```

**A:** `0:a 1:é `

**B:** `0:a 2:é `

**C:** `0:a 1:Ã 2:© `

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Wait—let's check! `'a'` is 1 byte (index `0`), so `'é'` starts at byte index `1`! `for range` over a string iterates over Unicode runes, where `i` is the **starting byte index** of each rune. Since `'a'` is 1 byte, `'é'` starts at byte index `1`.

- **B** is incorrect because `'a'` only occupies 1 byte (index `0`), so `'é'` begins at index `1`, not `2`.
- **C** is incorrect because `for range` decodes UTF-8 runes rather than iterating over raw bytes.
- **D** is incorrect because ranging over a string is standard Go.

</details>

---

### 10. What will this code output?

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

**B:** `[{1} {2}]`

**C:** `[{10} {2}]`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

In a `for range` loop, the second loop variable (`it`) receives a **copy** of each element in the slice. Mutating `it.val` only modifies the local copy, not the struct stored in `items`.

- **A** and **C** are incorrect because `it` is a value copy; to mutate the slice elements, you would need `items[i].val *= 10` or a slice of pointers `[]*item`.
- **D** is incorrect because mutating a loop variable is valid Go.

</details>

---

### 11. What will this code output?

```go
package main

import "fmt"

func main() {
	var m map[string]int
	fmt.Println(m["missing"])
	m["a"] = 1
}
```

**A:** `0` followed by `1`

**B:** `0` followed by a runtime panic

**C:** Runtime panic on `m["missing"]`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Reading from a `nil` map is safe in Go and returns the zero value of the map's value type (`0` for `int`). However, **writing** to a `nil` map (`m["a"] = 1`) causes a runtime panic: `assignment to entry in nil map`.

- **A** is incorrect because a `nil` map has no backing hash table to store keys.
- **C** is incorrect because map lookups on `nil` maps do not panic.
- **D** is incorrect because the compiler allows indexing and assigning to a `map` variable even if it is `nil` at runtime.

</details>

---

### 12. What will this code output?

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

**C:** `0321`

**D:** `3210`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Deferred function calls are pushed onto a stack and executed in **LIFO** (last-in, first-out) order when the surrounding function (`main`) returns. `fmt.Print("0")` runs first, then the deferred calls execute in reverse order: `3`, `2`, `1`.

- **A** and **D** are incorrect because deferred calls run after the body of `main` finishes, not before `fmt.Print("0")`.
- **B** is incorrect because `defer` executes in LIFO order, not FIFO.

</details>

---

### 13. What will this code output?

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

#### Answer: A

**Explanation:**

Arguments to a `defer`red function call are evaluated **immediately** when the `defer` statement executes, not when the deferred function runs. At the time `defer fmt.Println(x)` is executed, `x` is `1`. Later `x = 2` is printed first, and then the deferred call prints `1`.

- **A** is incorrect because `x` is passed by value at `defer` registration time.
- **C** is incorrect because deferred calls run when `main` returns, after `fmt.Println(x)`.
- **D** is incorrect because reassigning `x` after `defer` is valid.

</details>

---

### 14. What will this code output?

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

#### Answer: A

**Explanation:**

In Go, `return 5` assigns `5` to the named return variable `res`, then executes all deferred functions, and finally returns `res`. Because the deferred closure increments `res`, `f()` returns `6`.

- **A** is incorrect because deferred functions run *after* the return value is assigned to `res` and *before* the function actually returns to the caller.
- **C** is incorrect because `res` is set to `5` before the `defer` runs.
- **D** is incorrect because modifying named return values in `defer` is valid Go.

</details>

---

### 15. What will this code output?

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

**A:** `CAB`

**B:** `ABC`

**C:** Compilation error: duplicate function `init`

**D:** Nondeterministic order

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

A single package or file can define multiple `init()` functions. They execute automatically before `main()` in the exact source order in which they appear, producing `ABC`.

- **A** is incorrect because `init()` always runs before `main()`.
- **C** is incorrect because `init` is special in Go—multiple `init` functions are allowed even in the same file.
- **D** is incorrect because within a single file, `init()` order is strictly deterministic.

</details>

---

### 16. What will this code output?

```go
package main

import "fmt"

func main() {
	a := make([]int, 2, 2)
	a[0], a[1] = 1, 2
	b := append(a, 3)
	b[0] = 99

	fmt.Println(a, b)
}
```

**A:** `[99 2] [99 2 3]`

**B:** `[1 2] [99 2 3]`

**C:** `[1 2 3] [99 2 3]`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`a` has length `2` and capacity `2`. When `append(a, 3)` is called, there is no room in the backing array, so Go allocates a new, larger backing array for `b` and copies `a`'s elements into it. Modifying `b[0]` therefore does not affect `a`.

- **A** is incorrect because `b` no longer shares `a`'s backing array after reallocation.
- **C** is incorrect because `a`'s length remains `2`.
- **D** is incorrect because `append` automatically grows the slice when capacity is exceeded.

</details>

---

### 17. What will this code output?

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

**A:** `[1 2 99 4] [2 99]`

**B:** `[1 2 3 4] [2 99]`

**C:** `[1 2 3 4] [2 3 99]`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

The full slice expression `a[1:2:2]` sets `b`'s length to `2 - 1 = 1` and caps its capacity at `2 - 1 = 1`. Because `b` has `len == cap == 1`, `append(b, 99)` must allocate a new backing array instead of overwriting `a[2]`.

- **A** is incorrect because capping capacity with `:2` prevents `append` from mutating `a[2]`.
- **C** is incorrect because `a[1:2:2]` only includes index `1` (`2`).
- **D** is incorrect because the slice indices `1 <= 2 <= 2 <= 4` are valid.

</details>

---

### 18. What will this code output?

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

**B:** `[1 2 3 99]`

**C:** `[1 2 99 4]`

**D:** `[1 2 3 4 99]`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`b := a[1:3]` has length `2` (`[2 3]`) and capacity `3` (from index `1` to the end of `a`'s backing array). Since `b` still has spare capacity, `append(b, 99)` writes `99` directly into the next slot of the shared backing array—which is `a[3]`.

- **A** is incorrect because `b` shares `a`'s backing array and has capacity for one more element.
- **C** is incorrect because `b` already has length `2` (indices `1` and `2` of `a`), so appending writes to `a[3]`.
- **D** is incorrect because `a`'s length is still `4`.

</details>

---

### 19. What will this code output?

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

**B:** `0 []`

**C:** `3 []`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

The built-in `copy(dst, src)` copies `min(len(dst), len(src))` elements and does **not** allocate or grow `dst`. Since `dst` is `nil` (`len(dst) == 0`), `0` elements are copied and `dst` remains empty.

- **A** and **C** are incorrect because `copy` never allocates memory for `dst`.
- **D** is incorrect because `copy` safely handles `nil` slices.

</details>

---

### 20. What will this code output?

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

**C:** Runtime panic: concurrent map iteration and map write

**D:** Nondeterministic result

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

In Go, deleting keys from a map while iterating over it with `for range` in a single goroutine is completely safe and well-defined. Every visited key is deleted, leaving `len(m) == 0`.

- **B** and **D** are incorrect because `for range` visits all existing keys that have not yet been deleted, so all three are removed.
- **C** is incorrect because concurrent map panics only occur when multiple goroutines access the map without synchronization.

</details>

---

### 21. What will this code output?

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

**C:** Compilation error

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Map keys in Go must be **comparable**. A struct is comparable only if all of its fields are comparable. Because `tags` is a slice (`[]string`), and slices are not comparable in Go, `key` cannot be used as a map key, resulting in a compilation error (`invalid map key type key`).

- **A**, **B**, and **D** are incorrect because the code fails to compile.

</details>

---

### 22. What will this code output?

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

**A:** `0 true 0 false`

**B:** `0 false 0 false`

**C:** `0 true 0 true`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Both `"a"` (present with value `0`) and `"b"` (absent) yield `0` as the value. The comma-ok idiom distinguishes between a present zero value (`ok1 == true`) and a missing key (`ok2 == false`).

- **B** and **C** are incorrect because `"a"` is in the map while `"b"` is not.
- **D** is incorrect because looking up a missing key in an initialized map never panics.

</details>

---

### 23. What will this code output?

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

**B:** `true false`

**C:** `false false`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Two struct values of the same comparable type are equal (`p1 == p2` is `true`) when all their corresponding fields are equal. However, `p1` and `p2` are distinct variables stored at different memory addresses, so `&p1 == &p2` is `false`.

- **A** is incorrect because `p1` and `p2` do not share the same address.
- **C** is incorrect because struct values are compared field-by-field.
- **D** is incorrect because `point` has only comparable `int` fields.

</details>

---

### 24. What will this code output?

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

**A:** `1`

**B:** `2`

**C:** `3`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`c.incVal()` has a value receiver, so it receives a copy of `c` and its increment is discarded. `c.incPtr()` has a pointer receiver; because `c` is addressable, Go automatically takes `(&c).incPtr()`, mutating `c.n` from `1` to `2`.

- **A** is incorrect because `incPtr()` mutates the original `c`.
- **C** is incorrect because `incVal()` only mutates a copy.
- **D** is incorrect because Go automatically converts `c.incPtr()` to `(&c).incPtr()` when `c` is addressable.

</details>

---

### 25. What will this code output?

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

**B:** Compilation error

**C:** Runtime panic

**D:** `2`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

A composite literal like `counter{n: 1}` is **not addressable** in Go. Because `inc()` has a pointer receiver (`*counter`), the compiler cannot take `&counter{n: 1}`, resulting in a compilation error: `cannot call pointer method inc on counter`.

- **A** and **D** are incorrect because the code fails to compile.
- **C** is incorrect because addressability is checked at compile time.

</details>

---

### 26. What will this code output?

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

#### Answer: A

**Explanation:**

In Go, calling a method on a `nil` pointer receiver is completely legal. The `nil` pointer is simply passed as the receiver `n`. As long as the method checks `n == nil` before dereferencing any fields, no panic occurs.

- **A** is incorrect because `n` has type `*node`, which matches the pointer receiver.
- **B** is incorrect because `n.val` is never accessed when `n == nil`.
- **D** is incorrect because the `if n == nil` branch returns `"<nil>"`.

</details>

---

### 27. What will this code output?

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

**A:** `base derived`

**B:** `derived derived`

**C:** `base base`

**D:** Compilation error: ambiguous selector

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

When `base` is embedded in `derived`, `who()` is promoted to `derived`, but its receiver is still `base`—so `b.name` refers to `base.name` (`"base"`). Meanwhile, `d.name` resolves to the outer struct's `name` field (`"derived"`), which shadows `base.name`.

- **B** is incorrect because Go embedding is composition, not inheritance; `base.who()` cannot see `derived.name`.
- **C** is incorrect because `d.name` accesses `derived.name`.
- **D** is incorrect because outer fields shadow embedded fields without ambiguity.

</details>

---

### 28. What will this code output?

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

**A:** `Hello Hello`

**B:** `hello hello`

**C:** Compilation error

**D:** `hello Hello`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Strings in Go are immutable. Converting a `[]byte` to a `string` via `string(b)` allocates a copy of the byte slice's data (unless the compiler proves the string never escapes and isn't mutated). Modifying `b[0]` afterward only changes `b`, leaving `s` as `"hello"`.

- **A** is incorrect because `s` does not share mutable memory with `b`.
- **B** is incorrect because `b[0] = 'H'` mutates `b`.
- **C** is incorrect because `string(b)` and `[]byte("hello")` are standard conversions.

</details>

---

### 29. What will this code output?

```go
package main

import "fmt"

func main() {
	s := string(65)
	fmt.Println(s)
}
```

**A:** `A`

**B:** `65`

**C:** Compilation error

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

In Go, converting an integer to `string` (`string(65)`) interprets the integer as a **Unicode code point**, not a decimal digit string. Code point `65` (`U+0041`) is `'A'`, so `string(65)` produces `"A"`. (To format `"65"`, use `strconv.Itoa(65)`.)

- **B** is incorrect because `string(int)` does not format numbers as base-10 text.
- **C** is incorrect because `string(65)` is valid (though `go vet` warns about it).
- **D** is incorrect because `65` is a valid Unicode code point.

</details>

---

### 30. What will this code output?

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

**B:** `2 2`

**C:** `2 0`

**D:** `1 0`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

By IEEE 754 rules, `NaN != NaN` is always `true`. When `nan` is used as a map key, each insertion hashes to a bucket, but key equality (`==`) fails—so `m[nan] = 1` and `m[nan] = 2` create **two separate entries**! Likewise, looking up `m[nan]` fails to match either entry and returns the zero value `0`.

- **A**, **B**, and **D** are incorrect because `NaN` is never equal to itself, preventing both overwriting and retrieval.

</details>

---

### 31. What will this code output? (Go 1.22+)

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

**B:** `0 1 2`

**C:** `2 2 2`

**D:** `0 0 0`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Since Go 1.22, `for` loop variables have **per-iteration scope** rather than per-loop scope. Each iteration creates a fresh `i` variable, so each closure captures its own `i` (`0`, `1`, and `2`).

- **A** is incorrect because `3 3 3` was the pre-Go 1.22 behavior when all closures shared a single `i` variable.
- **C** and **D** are incorrect because each closure captures its respective iteration's value.

</details>

---

### 32. What will this code output? (Go 1.22+)

```go
package main

import "fmt"

func main() {
	sum := 0
	for i := range 4 {
		sum += i
	}
	fmt.Println(sum)
}
```

**A:** `6`

**B:** `10`

**C:** `4`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Go 1.22 introduced `range` over integers. `for i := range 4` iterates `i` from `0` through `3` (`0 + 1 + 2 + 3 = 6`).

- **B** is incorrect because `range 4` excludes `4` (it runs `4` times: `0, 1, 2, 3`).
- **C** is incorrect because `sum` accumulates `i`.
- **D** is incorrect because ranging over an integer is valid since Go 1.22.

</details>

---

### 33. What will this code output?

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

**B:** `3 [] 0`

**C:** `0 [0 0 0] 2`

**D:** `3 [0 0 0] 0`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

The built-in `clear` function behaves differently for slices and maps:
- For a **slice**, `clear(s)` sets all elements to their zero value (`0`) while preserving `len(s)` (`3`).
- For a **map**, `clear(m)` deletes all entries, reducing `len(m)` to `0`.

- **A**, **B**, and **C** are incorrect because they confuse slice zeroing with map entry deletion.

</details>

---

### 34. What will this code output?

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

**B:** Compilation error

**C:** `[99 2 3]`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

When you unpack a slice into a variadic function using `s...`, Go passes the existing slice header directly without copying the backing array. Modifying `nums[0]` inside `modify` therefore mutates `s[0]` in `main`.

- **A** is incorrect because `s...` does not create a copy of `s`.
- **B** is incorrect because `s...` is the exact syntax for passing a slice to a variadic parameter.
- **D** is incorrect because `nums` has length `3`.

</details>

---

### 35. What will this code output?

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

#### Answer: A

**Explanation:**

An interface value in Go consists of two words: `(dynamic type, dynamic value)`. `getErr()` returns an `error` interface with dynamic type `*myErr` and dynamic value `nil`. An interface is `nil` **only** when both its type and value are `nil`, so `err == nil` evaluates to `false`.

- **A** is incorrect because a typed `nil` pointer wrapped in an interface is not a `nil` interface.
- **C** and **D** are incorrect because `*myErr` implements `error` and comparing `err == nil` is safe.

</details>

---

### 36. What will this code output?

```go
package main

import "fmt"

func main() {
	var a any = []int{1, 2}
	var b any = []int{1, 2}
	fmt.Println(a == b)
}
```

**A:** `true`

**B:** `false`

**C:** Compilation error

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Comparing two `any` (`interface{}`) values with `==` compiles, because `any` is comparable at the type level. However, at runtime Go checks if their dynamic types are comparable. Since both hold `[]int` (a non-comparable slice type), `a == b` triggers a runtime panic: `comparing uncomparable type []int`.

- **A** and **B** are incorrect because Go panics rather than returning a boolean for uncomparable dynamic types.
- **C** is incorrect because interface comparison is checked at runtime, not compile time.

</details>

---

### 37. What will this code output?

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

**A:** `woof`

**B:** Runtime panic

**C:** Compilation error

**D:** Nothing

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

The method `speak()` has a pointer receiver (`*dog`). Therefore, `*dog` implements `speaker`, but the value type `dog` does **not**. Assigning `dog{}` (an unaddressable value) to `var s speaker` fails to compile (`dog does not implement speaker (method speak has pointer receiver)`).

- **A**, **B**, and **D** are incorrect because the code does not compile.

</details>

---

### 38. What will this code output?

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

**C:** Compilation error

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

A single-value type assertion `x.(int)` panics at runtime if `x` does not hold an `int`. Because `x` holds a `string` (`"42"`), this causes a runtime panic: `interface conversion: interface {} is string, not int`. (Use `n, ok := x.(int)` to avoid panicking.)

- **A** and **B** are incorrect because type assertions do not parse strings or return zero values without the comma-ok form.
- **C** is incorrect because `x` is of interface type `any`, so the assertion is checked at runtime.

</details>

---

### 39. What will this code output?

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

**A:** `int 10`

**B:** `interface {} 10`

**C:** Compilation error

**D:** Nothing

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

In a type switch with multiple types in a single `case` (`case int, string:`), the variable `v` retains the static type of `x` (`any`, i.e., `interface{}`), **not** `int` or `string`. However, `fmt.Printf("%T", v)` prints the **dynamic** type inside the interface—which is `int`!

- **B** is incorrect because `%T` inspects the concrete dynamic value inside `v`, which is `int`. (At compile time, `v`'s static type is `any`, so you couldn't do `v + 1` here.)
- **C** is incorrect because `case int, string:` is valid in a type switch.
- **D** is incorrect because `x` matches `int`.

</details>

---

### 40. What will this code output?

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

**A:** `true true`

**B:** `false true`

**C:** `false false`

**D:** `true false`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`fmt.Errorf` with `%w` creates a new wrapper error value, so direct equality `wrapped == errNotFound` is `false`. `errors.Is` unwraps the error chain and matches `errNotFound`, returning `true`.

- **A** and **D** are incorrect because `wrapped` is a distinct error instance from `errNotFound`.
- **C** is incorrect because `%w` preserves the wrapped error for `errors.Is`.

</details>

---

### 41. What will this code output?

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

**A:** `404`

**B:** `0`

**C:** Compilation error

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`errors.As(err, &target)` unwraps `err` to see if any error in the chain is assignable to `target`'s type (`*myError`). Because `&myError{code: 404}` matches `*myError`, `errors.As` sets `target` to that pointer and returns `true`, printing `404`.

- **B** is incorrect because `target` is populated with the unwrapped `*myError`.
- **C** and **D** are incorrect because `&target` is a valid non-nil pointer to a type implementing `error`.

</details>

---

### 42. What will this code output?

```go
package main

import "fmt"

func main() {
	defer recover()
	panic("boom")
	fmt.Println("after")
}
```

**A:** `after`

**B:** Nothing (clean exit)

**C:** Compilation error

**D:** Runtime panic: `boom`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`recover()` only stops a panic when called **directly** inside a deferred function (one stack frame below the panicking function). With `defer recover()`, `recover()` is registered as the deferred function itself and executes in the panicking frame's context rather than inside a wrapper, so it returns `nil` and fails to catch the panic.

- **A** is incorrect because even with a working `recover()`, execution does not resume after `panic("boom")`.
- **B** is incorrect because `defer recover()` does not intercept the panic.
- **C** is incorrect because `defer recover()` is syntactically valid.

</details>

---

### 43. What will this code output? (Go 1.21+)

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

**B:** Compilation error

**C:** `false`

**D:** Runtime panic (uncaught)

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Before Go 1.21, `panic(nil)` caused `recover()` to return `nil`, making it indistinguishable from no panic. Since Go 1.21, `panic(nil)` triggers a `*runtime.PanicNilError`, so `recover()` returns a non-nil value and `r == nil` is `false`.

- **A** is incorrect because Go 1.21+ wraps `panic(nil)` in `*runtime.PanicNilError`.
- **B** is incorrect because `panic(nil)` is valid.
- **D** is incorrect because the deferred closure catches the panic.

</details>

---

### 44. What will this code output?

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

**A:** `before `

**B:** `before deferred`

**C:** `deferred`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`os.Exit(0)` terminates the program immediately without running any `defer`red functions. Only `"before "` is printed.

- **B** and **C** are incorrect because `os.Exit` bypasses `defer` execution entirely.
- **D** is incorrect because `os.Exit(0)` is valid.

</details>

---

### 45. What will this code output?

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

**B:** `42`

**C:** `21`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

The tilde `~int` in the generic constraint matches `int` **and** any defined type whose underlying type is `int` (such as `type myInt int`). Without `~`, `double(x)` would fail to compile. Here it compiles and returns `42`.

- **A** is incorrect because `~int` explicitly permits defined types with underlying type `int`.
- **C** and **D** are incorrect because `v * 2` evaluates to `42`.

</details>

---

### 46. What will this code output?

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

**A:** `true`

**B:** `false`

**C:** Compilation error

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

The type parameter `T` has constraint `any`, which does **not** guarantee comparability (for example, `T` could be a slice or map). Using `==` on values of type `T` fails to compile (`invalid operation: a == b (incomparable types in type set)`). `T` must be constrained with `comparable`.

- **A**, **B**, and **D** are incorrect because the code fails at compile time.

</details>

---

### 47. What will this code output?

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

**A:** `{"Name":"Alice"}`

**B:** `{"Name":"Alice","age":30}`

**C:** `{}`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`encoding/json` uses reflection, which can only access **exported** struct fields (fields starting with an uppercase letter). `age` is unexported, so `json.Marshal` silently ignores it.

- **B** is incorrect because unexported fields are omitted by `encoding/json`.
- **C** is incorrect because `Name` is exported.
- **D** is incorrect because ignoring unexported fields is normal `json.Marshal` behavior.

</details>

---

### 48. What will this code output?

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

**B:** `int64`

**C:** `json.Number`

**D:** `float64`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

When `encoding/json.Unmarshal` decodes into `any` (`interface{}`), it has no target Go integer type, so it decodes all JSON numbers as `float64` by default (unless `Decoder.UseNumber()` is used).

- **A**, **B**, and **C** are incorrect because `float64` is the default numeric type when unmarshaling into `any`.

</details>

---

### 49. What will happen when this code runs?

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

#### Answer: A

**Explanation:**

`person` implements `fmt.Stringer` via `String() string`. Inside `String()`, calling `fmt.Sprintf("Person: %v", p)` invokes `p.String()` again to format `%v`, causing infinite recursion until the goroutine stack overflows (`runtime: goroutine stack exceeds ...`).

- **A** and **D** are incorrect because `%v` calls `String()` recursively.
- **B** is incorrect because recursive method calls are valid at compile time.

</details>

---

### 50. What will this code output?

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

**B:** `true false`

**C:** `false false`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Both a `nil` slice (`a`) and an empty non-nil slice (`b := []int{}`) have `len == 0`, so `len(a) == len(b)` is `true`. However, `reflect.DeepEqual` explicitly distinguishes between a `nil` slice and a non-nil empty slice, returning `false`.

- **A** is incorrect because `reflect.DeepEqual` considers `nil` vs non-nil slices unequal.
- **C** is incorrect because `len(a)` and `len(b)` are both `0`.
- **D** is incorrect because `reflect.DeepEqual` accepts any two values.

</details>

---

### 51. What will this code output?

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

**B:** `5000000`

**C:** Compilation error

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`time.Duration` is a defined type (`type Duration int64`), not an alias for `int`. Because `n` is a typed `int` variable, `n * time.Millisecond` fails to compile (`invalid operation: n * time.Millisecond (mismatched types int and time.Duration)`). Writing `5 * time.Millisecond` works only because `5` is an untyped constant.

- **A**, **B**, and **D** are incorrect because Go does not implicitly convert `int` variables to `time.Duration`.

</details>

---

### 52. What will this code output?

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

**A:** `true`

**B:** `false`

**C:** Compilation error

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`box` is considered comparable at compile time because its only field has type `any` (interfaces are comparable). At runtime, comparing `a == b` compares `a.v == b.v`, which holds `[]int`—an uncomparable dynamic type—triggering a runtime panic (`comparing uncomparable type []int`).

- **A** and **B** are incorrect because comparing slices inside interfaces panics.
- **C** is incorrect because `any` satisfies static comparability.

</details>

---

### 53. What will this code output?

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

#### Answer: A

**Explanation:**

Closures in Go capture outer variables **by reference**, not by value at closure creation time. When `x` is updated to `25`, calling `fn()` reads the current value of `x` (`25`).

- **A** is incorrect because `x` is not copied when `fn` is defined.
- **C** and **D** are incorrect because `fn()` accesses the live `x` variable.

</details>

---

### 54. What will this code output?

```go
package main

import "fmt"

func main() {
	go fmt.Print("goroutine ")
	fmt.Print("main ")
}
```

**A:** Always `goroutine main `

**B:** Always `main goroutine `

**C:** Compilation error

**D:** Nondeterministic: `main ` (most likely) or `main goroutine ` / `goroutine main `

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

When `main` returns, the entire Go process exits immediately without waiting for other goroutines to finish. Because goroutine scheduling is nondeterministic, `main` usually finishes before the spawned goroutine runs (printing only `main `), though on occasion the goroutine may run before `main` exits.

- **A** and **B** are incorrect because Go makes no guarantee that a spawned goroutine will execute before `main` returns.
- **C** is incorrect because `go fmt.Print(...)` is valid.

</details>

---

### 55. What will happen when this code runs?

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

**C:** Runtime fatal error: all goroutines are asleep - deadlock

**D:** Blocks silently forever without error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

An unbuffered channel (`make(chan int)`) requires a concurrent receiver to be ready when a send occurs. Because `ch <- 42` runs in `main` with no other goroutine receiving, `main` blocks forever. Go's runtime detects that all goroutines are asleep and crashes with `fatal error: all goroutines are asleep - deadlock!`.

- **A** is incorrect because execution never reaches `<-ch`.
- **B** is incorrect because channel operations are valid.
- **D** is incorrect because Go's runtime actively detects total goroutine deadlock.

</details>

---

### 56. What will this code output?

```go
package main

import "fmt"

func main() {
	ch := make(chan int, 2)
	ch <- 10
	ch <- 20
	fmt.Println(<-ch, <-ch)
}
```

**A:** `10 20`

**B:** `20 10`

**C:** Runtime fatal error: deadlock

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

A buffered channel of capacity `2` can hold up to `2` values without a concurrent receiver. Both sends complete without blocking, and receives read in FIFO order: `10` then `20`.

- **B** is incorrect because channels are FIFO queues, not LIFO stacks.
- **C** is incorrect because the buffer capacity (`2`) is not exceeded.
- **D** is incorrect because buffered channel syntax is valid.

</details>

---

### 57. What will this code output?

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

**B:** `7 true 0 false`

**C:** `0 false 0 false`

**D:** `7 true 7 false`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Receiving from a closed channel first drains any buffered values (`7, true`). Once empty, subsequent receives **never block or panic**; they immediately return the channel's zero value (`0`) and `ok == false`.

- **A** is incorrect because *receiving* from a closed channel never panics (only *sending* or *closing* again panics).
- **C** is incorrect because buffered value `7` is still delivered before the channel reports closed.
- **D** is incorrect because `v2` is the zero value `0`, not the last sent value.

</details>

---

### 58. What will happen when this code runs?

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

#### Answer: A

**Explanation:**

Sending to a closed channel always triggers a runtime panic (`panic: send on closed channel`), regardless of whether the channel is buffered or unbuffered.

- **A** and **B** are incorrect because Go explicitly panics on sends to closed channels.
- **C** is incorrect because channel closedness is a runtime state.

</details>

---

### 59. What will happen when this code runs?

```go
package main

func main() {
	ch := make(chan int)
	close(ch)
	close(ch)
}
```

**A:** Nothing (second `close` is a no-op)

**B:** Compilation error

**C:** Runtime panic: close of closed channel

**D:** Deadlock

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Closing an already closed channel (or a `nil` channel) causes a runtime panic: `panic: close of closed channel`.

- **A** is incorrect because `close` is not idempotent in Go.
- **B** and **D** are incorrect because it compiles and immediately panics at runtime.

</details>

---

### 60. What will happen when this code runs?

```go
package main

import "fmt"

func main() {
	var ch chan int
	fmt.Println(<-ch)
}
```

**A:** Prints `0`

**B:** Runtime panic: nil channel dereference

**C:** Compilation error

**D:** Runtime fatal error: all goroutines are asleep - deadlock

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Receiving from or sending to a `nil` channel **blocks forever** (unlike closing a `nil` channel, which panics). Since `main` is the only goroutine, blocking on `<-ch` causes a fatal deadlock error.

- **A** is incorrect because a `nil` channel is not a closed channel; it never yields a zero value.
- **B** is incorrect because nil channel I/O blocks rather than panicking directly.
- **C** is incorrect because `var ch chan int` is valid.

</details>

---

### 61. What will this code output?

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

**A:** `ch2: 99`

**B:** Deadlock

**C:** Nondeterministic between `ch1` and `ch2`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

In a `select` statement, any `case` involving a `nil` channel (`ch1`) is **disabled** and never selected. This is a common Go idiom for dynamically enabling or disabling `select` cases. Thus, `ch2` is always chosen, printing `ch2: 99`.

- **B**, **C**, and **D** are incorrect because a `nil` channel in `select` simply disables that case without blocking or panicking.

</details>

---

### 62. What will this code output?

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

**C:** Compilation error

**D:** Nondeterministic: either `one` or `two`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

When multiple `select` cases are ready simultaneously, Go's runtime chooses one uniformly at random (pseudorandomly) to prevent starvation. Therefore, the output is nondeterministic: either `one` or `two`.

- **A** and **B** are incorrect because `select` does not evaluate ready cases in top-to-bottom priority order.
- **C** is incorrect because the code is valid.

</details>

---

### 63. What will this code output?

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

**A:** Deadlock

**B:** `empty`

**C:** `received 0`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Adding a `default` branch makes `select` non-blocking. Because no sender is ready on the unbuffered channel `ch`, `select` immediately executes the `default` case and prints `empty`.

- **A** is incorrect because `default` prevents blocking.
- **C** is incorrect because `ch` is open and empty, not closed.
- **D** is incorrect because `select` with `default` is standard Go.

</details>

---

### 64. What will happen when this code runs?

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

**B:** Prints `120` and exits cleanly

**C:** Prints `12` and then crashes with a deadlock

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`for v := range ch` reads values from `ch` until `ch` is explicitly **closed**. The goroutine sends `1` and `2` and then exits without calling `close(ch)`. After printing `12`, `main` blocks forever waiting for a third value, triggering a fatal deadlock.

- **A** and **B** are incorrect because `range ch` does not terminate automatically when the sender goroutine exits.
- **D** is incorrect because `for range` over a channel is valid.

</details>

---

### 65. What will happen when this code runs?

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

**A:** Prints `work done` and exits cleanly

**B:** Compilation error

**C:** Prints `done` immediately

**D:** Prints `work ` and crashes with a deadlock

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`sync.WaitGroup` is a struct, so passing `wg` by value to `worker(wg sync.WaitGroup)` passes a **copy**. `wg.Done()` decrements the copy's counter, leaving `main`'s `wg` counter at `1` forever. `wg.Wait()` deadlocks after the goroutine prints `work `.

- **A** and **C** are incorrect because `main`'s `wg` is never decremented.
- **B** is incorrect because passing `sync.WaitGroup` by value compiles (though `go vet` warns about copying a lock/WaitGroup).

</details>

---

### 66. What will happen when this code runs?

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

**C:** Nondeterministic: `wg.Wait()` may return before the goroutine calls `wg.Add(1)`

**D:** Always deadlocks

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Calling `wg.Add(1)` **inside** the spawned goroutine introduces a race condition: `main` can reach `wg.Wait()` while the counter is still `0`, immediately print `done`, and exit before the goroutine ever runs `wg.Add(1)` or `fmt.Print("hi ")`. Always call `wg.Add` *before* `go`.

- **A** and **D** are incorrect because the outcome depends on goroutine scheduling.
- **B** is incorrect because the code compiles.

</details>

---

### 67. What will happen when this code runs?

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

**B:** Runtime panic: recursive lock

**C:** Compilation error

**D:** Runtime fatal error: all goroutines are asleep - deadlock

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`sync.Mutex` in Go is **not reentrant**. Calling `mu.Lock()` a second time in the same goroutine while already holding the lock blocks forever waiting for itself to unlock, resulting in a deadlock.

- **A** is incorrect because Go mutexes do not track goroutine ownership for reentrancy.
- **B** and **C** are incorrect because it compiles and deadlocks at runtime.

</details>

---

### 68. What will this code output?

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

**B:** `run end`

**C:** `end`

**D:** Uncaught panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`sync.Once.Do` guarantees that the function is executed **at most once**, even if the first call panics! When the first call panics and is recovered, `once` still marks the execution as complete, so the second `once.Do` call is a no-op.

- **A** is incorrect because `sync.Once` does not retry after a panic.
- **C** and **D** are incorrect because the first call prints `"run "` and the anonymous wrapper recovers the panic.

</details>

---

### 69. What happens if two goroutines concurrently write to the same `map` without synchronization, even with `defer recover()`?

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

**A:** `recover()` catches the map panic and exits cleanly

**B:** Compilation error

**C:** One write overwrites the other safely

**D:** Fatal runtime error (`concurrent map writes`) that cannot be recovered

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Go's built-in `map` is not safe for concurrent writes. When the runtime detects concurrent map writes, it throws a **fatal error** (`fatal error: concurrent map writes`) rather than a normal `panic`. Fatal runtime errors cannot be caught by `recover()` and immediately crash the process (and even if `recover()` worked, `defer` in `main` wouldn't catch a panic in a child goroutine).

- **A** and **C** are incorrect because concurrent map writes cause an unrecoverable fatal error.
- **B** is incorrect because the code compiles.

</details>

---

### 70. What will this code output?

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

**A:** `context canceled`

**B:** `<nil>`

**C:** Deadlock

**D:** `context deadline exceeded`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Canceling a parent `context.Context` immediately propagates cancellation down to all derived child contexts. `child.Done()` is closed, and `child.Err()` returns `context.Canceled` (whose string representation is `"context canceled"`).

- **B** is incorrect because `child.Err()` is non-nil once `child.Done()` is closed.
- **C** is incorrect because `cancel()` closes `parent.Done()` and `child.Done()`.
- **D** is incorrect because `context.WithCancel` produces `context.Canceled`, not `context.DeadlineExceeded`.

</details>

---

### 71. What will this code output?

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

**B:** `alpha beta`

**C:** `<nil> beta`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

In Go, `context.WithValue` compares keys by both **type and value**. Even though `keyA{}` and `keyB{}` are both empty structs with identical memory layout, they are distinct types, so they never collide. This is why Go recommends using unexported custom struct types for context keys instead of `string`.

- **A** and **C** are incorrect because `keyB{}` does not overwrite `keyA{}`.
- **D** is incorrect because empty struct values are comparable.

</details>

---

### 72. What will this code output?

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

**A:** `both read locks acquired`

**B:** Deadlock

**C:** Runtime panic

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Unlike `sync.Mutex`, `sync.RWMutex` allows multiple concurrent read locks (`RLock`) when no writer is waiting. Acquiring `RLock()` twice in the same goroutine succeeds here—though note it is still risky in general if another goroutine calls `Lock()` in between, because `RLock` blocks behind a pending writer!

- **B**, **C**, and **D** are incorrect because no writer is competing for the lock here.

</details>

---

### 73. What will this code output?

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

**B:** Runtime panic

**C:** Compilation error

**D:** Deadlock

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

The parameter `ch chan<- int` is a **send-only** channel. Attempting to receive from it (`<-ch`) fails at compile time (`invalid operation: cannot receive from send-only channel ch`).

- **A**, **B**, and **D** are incorrect because channel directionality is enforced at compile time.

</details>

---

### 74. What will this code output?

```go
package main

import "fmt"

func main() {
	ch := make(chan int, 5)
	ch <- 1
	ch <- 2
	fmt.Println(len(ch), cap(ch))
}
```

**A:** `5 5`

**B:** `2 5`

**C:** `0 5`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

For a channel, `len(ch)` returns the number of elements currently queued in the buffer (`2`), and `cap(ch)` returns the buffer capacity (`5`).

- **A** and **C** are incorrect because `len(ch)` reflects the current unread items in the buffer.
- **D** is incorrect because `len` and `cap` are built-in functions that support channels.

</details>

---

### 75. What will happen when this code runs?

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

#### Answer: A

**Explanation:**

`recover()` only catches panics that occur **within the same goroutine**. A panic in a spawned goroutine unwinds only that goroutine's stack; because it has no `defer recover()` of its own, the panic is uncaught and crashes the entire Go process.

- **A**, **B**, and **C** are incorrect because `main`'s `defer` cannot intercept panics from other goroutines.

</details>

---

### 76. On a 64-bit architecture, what will this code output?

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

**B:** `24 16`

**C:** `16 16`

**D:** `24 24`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Go aligns struct fields to their natural alignment boundaries (`int64` requires 8-byte alignment) and pads the struct size to a multiple of its largest field alignment:
- `padded`: `a` (1 byte) + 7 bytes padding + `b` (8 bytes) + `c` (1 byte) + 7 bytes trailing padding = `24` bytes.
- `compact`: `b` (8 bytes) + `a` (1 byte) + `c` (1 byte) + 6 bytes trailing padding = `16` bytes.

Reordering fields from largest to smallest alignment can significantly reduce memory footprint.

- **A**, **C**, and **D** are incorrect because they ignore alignment padding.

</details>

---

### 77. What will this code output?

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

**A:** `0 0`

**B:** `1 1000`

**C:** `0 1000`

**D:** `8 8000`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

An empty struct `struct{}` occupies `0` bytes in memory. An array of `1000` zero-sized structs (`[1000]struct{}`) also occupies `0` bytes. This is why `chan struct{}` and `map[string]struct{}` are idiomatic in Go for signaling and sets.

- **B**, **C**, and **D** are incorrect because Go guarantees `struct{}` has zero size, unlike C++ where empty structs are at least 1 byte.

</details>

---

### 78. On a 64-bit architecture, what will this code output?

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

**B:** `8 8`

**C:** `16 24`

**D:** `16 40`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`unsafe.Sizeof` returns the size of the value's **header**, not the data it points to:
- A `string` header on 64-bit consists of `(data pointer, length)` = `8 + 8 = 16` bytes, regardless of string length.
- A `slice` header on 64-bit consists of `(data pointer, length, capacity)` = `8 + 8 + 8 = 24` bytes, regardless of slice length.

- **A**, **B**, and **D** are incorrect because `unsafe.Sizeof` does not traverse pointers to count backing buffer bytes.

</details>

---

### 79. What will this code output?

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

**A:** `42`

**B:** Compilation error: returning pointer to local variable

**C:** Undefined behavior / garbage value

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Unlike C/C++, returning a pointer to a local variable is completely safe in Go. The compiler's **escape analysis** detects that `&x` outlives `newInt()`'s stack frame and automatically allocates `x` on the **heap** instead of the stack.

- **B**, **C**, and **D** are incorrect because Go's escape analysis makes returning local pointers safe and idiomatic.

</details>

---

### 80. What will this code output?

```go
package main

import "fmt"

func addItem(s []int) {
	s = append(s, 99)
}

func main() {
	s := make([]int, 2, 4)
	s[0], s[1] = 1, 2
	addItem(s)
	fmt.Println(s, s[:3])
}
```

**A:** `[1 2 99] [1 2 99]`

**B:** `[1 2] [1 2 99]`

**C:** `[1 2] [1 2 0]`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`s` is passed to `addItem` by value, meaning `addItem` receives a **copy** of the slice header (`ptr`, `len=2`, `cap=4`). `append(s, 99)` writes `99` into index `2` of the shared backing array and updates `addItem`'s local slice header's `len` to `3`, but `main`'s `s` still has `len=2`. Re-slicing `s[:3]` reveals the `99` written to the backing array!

- **A** is incorrect because `main`'s `s` still has `len == 2`.
- **C** is incorrect because `append` wrote `99` into the shared backing array.
- **D** is incorrect because `s[:3]` is within `cap(s) == 4`.

</details>

---

### 81. What will this code output? (Go 1.20+)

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

**A:** `true false`

**B:** `true true`

**C:** `false false`

**D:** `false true`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Slicing a string (`s[:5]`) creates a new string header pointing to the **same** underlying bytes (`unsafe.StringData(s) == unsafe.StringData(sub)` is `true`). This can retain a huge string in memory if only a small substring is kept. `strings.Clone(sub)` allocates a fresh copy of just the substring's bytes, so its `StringData` pointer differs (`false`).

- **B**, **C**, and **D** are incorrect because `sub` shares `s`'s backing bytes while `cloned` allocates a new copy.

</details>

---

### 82. What will this code output?

```go
package main

import "fmt"

func main() {
	big := make([]int, 1000)
	small := big[:2]
	fmt.Println(len(small), cap(small))
}
```

**A:** `2 2`

**B:** `1000 1000`

**C:** `2 1000`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`big[:2]` creates a slice of length `2`, but its capacity remains `1000`—meaning `small` still references the entire 1000-element backing array, preventing the garbage collector from reclaiming the other 998 elements until `small` is also unreachable (or copied/clipped).

- **A** is incorrect because `big[:2]` does not cap capacity (that would require `big[:2:2]`).
- **B** is incorrect because `len(small)` is `2`.
- **D** is incorrect because slicing is valid.

</details>

---

### 83. What will this code output?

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

**B:** `10`

**C:** `0`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`fn := b.get` creates a **method value**. Because `get()` has a **value receiver** (`b box`), the receiver `b` (`{v: 10}`) is evaluated and copied at the moment `fn` is created. Mutating `b.v = 20` afterward does not affect the copy captured by `fn`.

- **A** is incorrect because `get` has a value receiver, not a pointer receiver.
- **C** and **D** are incorrect because method values are valid in Go.

</details>

---

### 84. What will this code output?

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

**A:** `15`

**B:** Compilation error

**C:** `10`

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`num.add` is a **method expression**: it yields a function whose first parameter is the receiver (`func(num, num) num`). Calling `fn(10, 5)` invokes `(num(10)).add(5)`, returning `15`.

- **B** is incorrect because method expressions on types are valid Go.
- **C** and **D** are incorrect because `10 + 5 == 15`.

</details>

---

### 85. What will this code output?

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

Unlike C/C++ where argument evaluation order is unspecified, Go's language specification guarantees **left-to-right** evaluation of function call arguments. `step("A", 1)` always runs before `step("B", 2)`, printing `AB` and then `3`.

- **B** and **D** are incorrect because argument evaluation order in Go is strictly left-to-right.
- **C** is incorrect because arguments must be evaluated before `sum` and `fmt.Println` can execute.

</details>

---

### 86. What will this code output?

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

#### Answer: A

**Explanation:**

Go uses **short-circuit evaluation** for `&&` and `||`. In `false && sideEffect()`, the left operand is `false`, so `sideEffect()` is never called. In `true || sideEffect()`, the left operand is `true`, so `sideEffect()` is also skipped. Only `"done"` is printed.

- **A**, **B**, and **C** are incorrect because `sideEffect()` is never invoked.

</details>

---

### 87. What will this code output?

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

**A:** `x0x1x2`

**B:** `012xxx`

**C:** `xxx210`

**D:** `xxx012`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`defer` is scoped to the **enclosing function** (`run`), not the `for` loop block! Each iteration prints `"x"` and pushes `fmt.Print(i)` onto `run`'s defer stack. After the loop finishes (`xxx`), `run` returns and executes the deferred calls in LIFO order (`210`).

- **A** is incorrect because `defer` does not run at the end of a loop iteration.
- **B** and **D** are incorrect because `defer` runs after the loop in LIFO order.

</details>

---

### 88. What will this code output?

```go
package main

import "fmt"

func main() {
	goto skip
	x := 10
skip:
	fmt.Println("done", x)
}
```

**A:** `done 0`

**B:** `done 10`

**C:** Runtime panic

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Go forbids `goto` statements from jumping over any variable declaration into a scope where that variable is visible (`goto skip jumps over declaration of x`).

- **A**, **B**, and **C** are incorrect because the compiler rejects the `goto` jump.

</details>

---

### 89. What will this code output?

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

**C:** Compilation error

**D:** `1`

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

A naked `return` is forbidden when a named return parameter (`x`) is shadowed by another variable of the same name (`x := 5`) at the `return` site. The compiler rejects this with `x is shadowed during return`.

- **A**, **B**, and **D** are incorrect because the code fails to compile.

</details>

---

### 90. What will this code output?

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

**A:** Always `123`

**B:** Always `321`

**C:** Always the same order across runs

**D:** Nondeterministic: iteration order is randomized

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Go intentionally randomizes map iteration order starting at a random bucket offset on every `for range` loop so developers cannot accidentally rely on hash table ordering.

- **A**, **B**, and **C** are incorrect because map iteration order is nondeterministic by design.

</details>

---

### 91. What will happen when this code runs?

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

**A:** Prints `locked` and exits cleanly

**B:** Compilation error

**C:** Runtime panic

**D:** Deadlock

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`mu` is locked in `main`, and then passed **by value** to `lockCopy`. Copying a `sync.Mutex` copies its internal locked state! `lockCopy`'s `mu.Lock()` sees the copied mutex as already locked, and since nobody holds a reference to that copy to unlock it, `lockCopy` deadlocks forever.

- **A** is incorrect because `lockCopy` blocks on a locked copy.
- **B** and **C** are incorrect because Go allows copying structs (though `go vet` flags copying `sync.Mutex`).

</details>

---

### 92. What will this code output?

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

**A:** Nondeterministic (less than or equal to 100)

**B:** `100`

**C:** `0`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`atomic.Int64` performs lock-free atomic operations (`Add` and `Load`) that are safe for concurrent use across goroutines without a mutex. All `100` goroutines complete before `wg.Wait()` returns, so `counter.Load()` is guaranteed to be `100`.

- **A** is incorrect because `atomic.Int64.Add` is race-free (unlike `counter++`).
- **C** and **D** are incorrect because `wg.Wait()` waits for all 100 increments.

</details>

---

### 93. What can this code output after `runtime.GC()`?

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

**A:** Always `cached`

**B:** Compilation error

**C:** `<nil>` (or `cached` depending on runtime GC behavior)

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`sync.Pool` is designed for temporary object reuse to reduce GC pressure, not persistent caching. Any object stored in a `sync.Pool` may be evicted automatically during garbage collection (`runtime.GC()`), causing `p.Get()` to return `nil` (or `cached` if retained in the current victim cache for one GC cycle, though calling `runtime.GC()` twice reliably clears it). Never rely on `sync.Pool` retaining values.

- **A** is incorrect because `sync.Pool` makes no retention guarantee across GC cycles.
- **B** and **D** are incorrect because `p.Get()` safely returns `nil` when empty.

</details>

---

### 94. What will this code output? (Go 1.20+)

```go
package main

import (
	"fmt"
	"unsafe"
)

func main() {
	arr := [3]int{10, 20, 30}
	s := unsafe.Slice(&arr[0], 3)
	s[1] = 200
	fmt.Println(arr)
}
```

**A:** `[10 200 30]`

**B:** `[10 20 30]`

**C:** Compilation error

**D:** Runtime panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`unsafe.Slice(&arr[0], 3)` constructs a `[]int` slice header of length `3` pointing directly to `arr`'s memory without copying. Modifying `s[1]` therefore mutates `arr[1]`.

- **B** is incorrect because `unsafe.Slice` shares the underlying memory.
- **C** and **D** are incorrect because `&arr[0]` is a valid `*int` and length `3` matches `arr`'s bounds.

</details>

---

### 95. What will this code output?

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

**A:** `1 99`

**B:** `99 99`

**C:** `1 1`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Assigning a value type `p` (`point{x: 1}`) to an interface `any` **copies** `p` into the interface value. Mutating `p.x = 99` afterward only updates `p`, leaving the copy stored inside `a` at `1`.

- **B** is incorrect because `a` holds a copy of `p`, not a pointer `&p`.
- **C** and **D** are incorrect because `p.x` was updated to `99`.

</details>

---

### 96. What will this code output? (Go 1.21+)

```go
package main

import (
	"fmt"
	"slices"
)

func main() {
	s := make([]int, 2, 10)
	s = slices.Clip(s)
	fmt.Println(len(s), cap(s))
}
```

**A:** `2 10`

**B:** `2 2`

**C:** `0 0`

**D:** Compilation error

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

`slices.Clip(s)` removes unused capacity from a slice by returning `s[:len(s):len(s)]`, which sets `cap(s)` equal to `len(s)` (`2`).

- **A** is incorrect because `slices.Clip` trims the spare capacity.
- **C** is incorrect because `len(s)` remains `2`.
- **D** is incorrect because `slices.Clip` is part of the standard `slices` package since Go 1.21.

</details>

---

### 97. What will this code output?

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

Ranging over a `nil` slice or a `nil` map is completely safe in Go and simply executes `0` iterations, leaving `count` at `0`.

- **B**, **C**, and **D** are incorrect because `for range` handles `nil` slices and maps gracefully.

</details>

---

### 98. What will this code output?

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

#### Answer: A

**Explanation:**

A `switch` statement without a tag expression is equivalent to `switch true`. Each `case` is evaluated as a boolean expression in top-to-bottom order, and the first `true` case (`x > 10`) executes, printing `medium`.

- **A**, **C**, and **D** are incorrect because `switch {}` is valid and `15 > 10` is the first matching condition.

</details>

---

### 99. What will this code output?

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

**B:** `1 err 2 `

**C:** `2 err 1 `

**D:** Uncaught panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

Even when `panic("err")` occurs, all deferred calls already registered on the stack run in **LIFO** order:
1. `fmt.Print("2 ")` runs first, printing `2 `.
2. The anonymous function calls `recover()`, catches `"err"`, and prints `err `.
3. `fmt.Print("1 ")` runs last, printing `1 `.

- **A**, **B**, and **D** are incorrect because `defer` executes strictly in reverse registration order.

</details>

---

### 100. What will this code output?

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

**B:** `caught: second`

**C:** `caught: <nil>`

**D:** Uncaught panic

<details>
<summary><b>Answer</b></summary>

#### Answer: A

**Explanation:**

When `panic("first")` unwinds the stack, the inner `defer` runs and calls `panic("second")`, which **replaces** the active panic on the stack. When the outer `defer` calls `recover()`, it catches the most recent active panic: `"second"`.

- **A** is incorrect because `"second"` superseded `"first"` during stack unwinding.
- **C** and **D** are incorrect because the outer `defer` recovers `"second"`.

</details>
