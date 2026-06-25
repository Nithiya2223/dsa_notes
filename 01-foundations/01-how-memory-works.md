# How Memory Works

> Why this matters: Almost every "why is this O(1) vs O(n)?" question comes down to **how data sits in memory**. If you understand memory, complexity stops being memorization and becomes obvious.

---

## 🧠 What is RAM?

**RAM (Random Access Memory)** is your computer's short-term working memory. When a program
runs, its variables, objects, and data live in RAM. It's called *random access* because the CPU
can jump to **any address in the same amount of time** — reading byte #5 is just as fast as byte
#5,000,000.

Think of RAM as a giant array of numbered boxes (bytes). Each box has:
- An **address** (its index — a number like `0x7ffe…`).
- A **value** (one byte = 8 bits).

```
Address:  0    1    2    3    4    5    6    7    8 ...
        +----+----+----+----+----+----+----+----+----+
RAM:    | 00 | 41 | FF | 0A | 00 | 00 | 7B | 00 | .. |
        +----+----+----+----+----+----+----+----+----+
```

The CPU asks "give me the 4 bytes starting at address 6," and the memory controller returns them
**in constant time**. This "I can compute an address and jump straight to it" property is the
foundation of why arrays are fast.

---

## 📚 Stack vs Heap Memory

A running program splits its memory into regions. The two you care about for DSA are the
**stack** and the **heap**.

```
   HIGH ADDRESSES
  +--------------------+
  |       STACK        |  <- grows DOWN. Function calls, local vars, return addresses.
  |  (function frames) |     Fast. Automatically cleaned up. Small & fixed-ish size.
  |         |          |
  |         v          |
  |                    |
  |   (free space)     |
  |                    |
  |         ^          |
  |         |          |
  |        HEAP        |  <- grows UP. Objects, arrays, anything dynamic.
  |  (dynamic objects) |     Bigger, slower, managed by garbage collector in JS.
  +--------------------+
   LOW ADDRESSES
```

### The Stack
- Stores **function call frames**: local variables, parameters, and where to return after the function finishes.
- Works **LIFO** (last in, first out): the most recent function call is on top.
- **Very fast** — allocating is just moving a pointer.
- **Limited size** (typically a few MB). Too many nested calls → **stack overflow**.

### The Heap
- Stores **dynamically sized data** — objects, arrays, closures.
- **Slower** to allocate than the stack (the runtime must find a free block).
- Managed by the **garbage collector** in JavaScript.
- Much larger than the stack.

### Example mapping (JavaScript)

```javascript
function demo() {
  let count = 5;              // primitive -> value lives on the STACK
  let user = { name: "Ada" }; // object -> the OBJECT lives on the HEAP,
                              //            'user' holds a REFERENCE on the stack
}
```

```
STACK (frame for demo)        HEAP
+-----------------+           +----------------------+
| count = 5       |           | { name: "Ada" }      |  <- address 0x1000
| user  = 0x1000 -|---------> +----------------------+
+-----------------+
```

`count` *is* the value `5`. `user` is **not** the object — it's a reference (an address)
pointing to where the object lives on the heap.

---

## 👉 What is a Pointer / Reference?

A **pointer** (called a **reference** in JS) is a value that **holds the memory address** of
another piece of data, instead of holding the data itself.

- In C you manipulate raw addresses directly.
- In JavaScript you never see the raw address, but references absolutely exist under the hood — that's why two variables can point to the *same* object.

```javascript
let a = { score: 10 };
let b = a;        // b copies the REFERENCE, not the object
b.score = 99;
console.log(a.score); // 99  <- a and b point to the SAME heap object
```

```
STACK            HEAP
a = 0x2000 --\
              >--> { score: 99 }   (one object, two references)
b = 0x2000 --/
```

This single concept explains a huge class of bugs and interview gotchas (mutating a shared
object, copying arrays "wrong," etc.).

---

## 🔢 Primitive vs Reference Types in JavaScript

JavaScript has two categories of values, and they behave differently in memory.

| Category | Types | Stored as | Copy behavior |
|----------|-------|-----------|---------------|
| **Primitive** | `number`, `string`, `boolean`, `null`, `undefined`, `symbol`, `bigint` | The value itself (conceptually on the stack) | **Copy by value** — you get an independent copy |
| **Reference** | `object`, `array`, `function` | A reference to a heap object | **Copy by reference** — you share the same object |

```javascript
// Primitive: copy by value
let x = 1;
let y = x;   // y is an independent copy
y = 2;
console.log(x); // 1  (unaffected)

// Reference: copy by reference
let arr1 = [1, 2, 3];
let arr2 = arr1; // same array
arr2.push(4);
console.log(arr1); // [1, 2, 3, 4]  (both changed!)
```

**Interview implication:** When a problem says "do it in-place," you mutate the passed-in array
(reference) directly. When you need an untouched copy, you must **clone** it
(`[...arr]`, `arr.slice()`, `structuredClone(obj)`).

---

## 📍 What is a Memory Address?

A memory address is simply **the index of a byte in RAM**. Just like `arr[5]` is the 6th element,
address `0x1004` is byte number 4100 in RAM. Addresses are usually shown in hexadecimal.

The key insight: **if you know the address of the start of a block and the size of each element,
you can compute the address of any element with arithmetic** — no scanning required. This is the
secret behind O(1) array access.

---

## 🧱 Why Contiguous Memory Matters for Arrays

A true array stores its elements **back-to-back in one continuous block** of memory.

```
int array (4 bytes each), starting at address 1000:

 index:     0      1      2      3      4
         +------+------+------+------+------+
 value:  |  10  |  20  |  30  |  40  |  50  |
         +------+------+------+------+------+
 addr:    1000   1004   1008   1012   1016
```

To access `array[i]`:

```
address = base_address + (i * element_size)
        = 1000 + (3 * 4)
        = 1012   ->  jump straight there. O(1).
```

There's **no loop** — just multiplication and addition. That's why:
- **Access by index = O(1)** — direct address math.
- **Search by value = O(n)** — you don't know where it is, so you may scan everything.
- **Insert/delete in the middle = O(n)** — everything after the gap must shift to keep things contiguous.

```
Delete index 1 -> shift everyone left to fill the hole:

 before:  [10][20][30][40][50]
 delete 20
 after:   [10][30][40][50][  ]   <- 30,40,50 each moved one slot (O(n) work)
```

> ⚠️ JavaScript arrays are technically more flexible objects (they can be sparse, hold mixed
> types, and grow dynamically). But for dense numeric arrays, modern engines optimize them into
> real contiguous blocks, so the complexity intuition above holds in practice.

---

## ♻️ Garbage Collection in JavaScript

In languages like C, **you** free memory manually. In JavaScript, the **garbage collector (GC)**
does it automatically.

**The rule:** an object stays in memory as long as it is **reachable** — i.e., something still
references it (directly or through a chain). When nothing can reach it anymore, it becomes
eligible for collection.

```javascript
let user = { name: "Ada" }; // object is reachable via `user`
user = null;                // nothing references the object now -> GC can reclaim it
```

Modern engines (like V8) use **mark-and-sweep**: start from "roots" (global variables, the
current call stack), mark everything reachable, then sweep away the unmarked.

**Why you care for DSA:**
- **Memory leaks** happen when you accidentally keep references alive (e.g., never removing items from a global cache, closures capturing big arrays).
- Creating tons of temporary objects in a tight loop causes **GC pressure** (frequent pauses). In hot algorithm code, prefer reusing arrays/primitives over allocating new objects each iteration.

---

## 🗺️ Putting It Together: Array vs Linked List in Memory

This contrast is the single most useful memory picture in all of DSA.

```
ARRAY (contiguous) — fast random access, slow middle insert
 addr: 1000 1004 1008 1012
      +----+----+----+----+
      | 10 | 20 | 30 | 40 |
      +----+----+----+----+
  -> array[2] = base + 2*size  -> O(1)

LINKED LIST (scattered) — slow random access, fast insert if you have the node
  node@5000        node@8200        node@3100
 +------+-----+   +------+-----+   +------+------+
 | 10   | 8200|-> | 20   | 3100|-> | 30   | null |
 +------+-----+   +------+-----+   +------+------+
   val   next       val   next       val   next
  -> to reach 3rd node you must FOLLOW pointers from the head -> O(n)
```

- **Array:** elements adjacent → index math → O(1) access, but inserting shifts everything → O(n).
- **Linked list:** nodes scattered, each pointing to the next → no index math → O(n) access, but inserting only rewires a couple pointers → O(1) (if you already hold the node).

---

## ✅ Key Takeaways

1. RAM is addressable boxes; the CPU reaches any address in constant time.
2. **Stack** = fast, automatic, function frames & primitives. **Heap** = dynamic objects, GC-managed.
3. A **reference** holds an address; copying a reference shares the object.
4. **Primitives copy by value; objects/arrays copy by reference** — root cause of many bugs.
5. **Contiguous memory** is *why* arrays give O(1) access and O(n) middle insert.
6. JavaScript frees memory via **reachability-based garbage collection**; leaks come from lingering references.

➡️ Next: [02 · Time Complexity](./02-time-complexity.md) — turning these memory facts into a vocabulary for speed.
