# 💻 JavaScript DSA Tricks

> JavaScript-specific things that bite you in interviews — built-in complexities, gotchas, and the
> snippets worth memorizing (including the heap/priority-queue JS lacks).

---

## ⚙️ Built-in Methods & Their Complexities

| Method | Complexity | Notes / gotcha |
|--------|-----------|----------------|
| `arr[i]` | O(1) | direct index |
| `arr.push / pop` | O(1) amortized | end operations |
| `arr.shift / unshift` | **O(n)** | reindexes — avoid in loops; use index pointer |
| `arr.splice(i, …)` | O(n) | shifts elements |
| `arr.slice(a, b)` | O(b−a) | copies |
| `arr.includes / indexOf / find` | O(n) | linear scan |
| `arr.sort(cmp)` | O(n log n) | **TimSort, stable**; default is lexicographic! |
| `arr.reverse` | O(n) | in place |
| `arr.concat / spread [...a]` | O(n) | copies |
| `Map/Set get/set/has/delete` | O(1) avg | preserves insertion order |
| `Object` property access | O(1) avg | keys coerced to strings |
| `str + str` / `+=` | O(n) | **building in a loop is O(n²)** → use array + join |
| `str.slice/substring` | O(k) | copies |
| `str.split / join` | O(n) | |

---

## 🔢 The `sort` Gotcha (most common JS bug)

```javascript
[10, 2, 1].sort();              // [1, 10, 2]  ← lexicographic (strings)!
[10, 2, 1].sort((a, b) => a - b); // [1, 2, 10] ← correct ascending
[10, 2, 1].sort((a, b) => b - a); // [10, 2, 1] ← descending
// Objects: sort((a, b) => a.key - b.key)
// Strings: sort((a, b) => a.localeCompare(b))
```

`sort` is **in place** and returns the same array. Copy first if you need the original: `[...arr].sort(...)`.

---

## 🧰 Array Tricks

```javascript
const a = Array(n).fill(0);                       // n zeros
const grid = Array.from({length: m}, () => Array(n).fill(0)); // 2D — rows NOT shared!
// ⚠️ Array(m).fill(Array(n).fill(0)) shares ONE row reference — bug!

const [x, y] = [y, x];                            // swap, no temp
const last = arr.at(-1);                          // last element (ES2022)
const copy = [...arr];                            // shallow copy
const uniq = [...new Set(arr)];                   // dedup
const sum = arr.reduce((s, v) => s + v, 0);
const max = Math.max(...arr);                     // ⚠️ spread fails for very large arrays (stack); loop instead
arr.fill(0, 2, 5);                                // fill range [2,5)
```

---

## 🗺️ Map vs Object for HashMaps

| Use **Map** when | Use **Object** when |
|------------------|---------------------|
| keys are numbers, objects, or arbitrary | keys are known short strings |
| you need insertion order / `.size` / easy iteration | you want JSON-friendly plain data |
| avoiding prototype-key collisions (`"__proto__"`, `"constructor"`) | micro-perf on string keys |

```javascript
const m = new Map();
m.set(key, (m.get(key) || 0) + 1);   // frequency counting
m.has(key); m.delete(key); m.size;
for (const [k, v] of m) { /* insertion order */ }

// Object pitfall: obj[1] and obj["1"] collide (keys stringified); obj[{}] → "[object Object]"
```

---

## 🔣 Set Operations

```javascript
const s = new Set([1, 2, 3]);
s.has(2); s.add(4); s.delete(1); s.size;
const union = new Set([...a, ...b]);
const inter = new Set([...a].filter(x => b.has(x)));
const diff  = new Set([...a].filter(x => !b.has(x)));
```

---

## ➗ Math Methods for DSA

```javascript
Math.floor(x); Math.ceil(x); Math.round(x); Math.trunc(x); // trunc → toward 0 (good for division)
Math.max(a, b); Math.min(a, b); Math.abs(x);
Math.floor((lo + hi) / 2);  // midpoint — or lo + ((hi - lo) >> 1) to avoid bias
x % n;                      // ⚠️ keeps sign: -1 % 5 === -1 → use ((x % n) + n) % n
Number.MAX_SAFE_INTEGER;    // 2^53 - 1 — integers beyond lose precision → use BigInt
Infinity; -Infinity;        // great initial best/worst values
```

---

## 🔤 String Methods & Gotchas

```javascript
s[i]; s.charCodeAt(i);                 // 'a'=97, 'A'=65, '0'=48
String.fromCharCode(97);               // 'a'
s.split('');                           // chars (UTF-16 units) — splits emoji!
[...s];                                // true code points (handles surrogate pairs)
'abc'.repeat(3);                       // 'abcabcabc'
parts.join('');                        // O(n) string build — NEVER += in a loop (O(n²))
/[a-z0-9]/i.test(c);                   // alphanumeric check
```

**Frequency array for lowercase:** `const f = new Array(26).fill(0); f[c.charCodeAt(0) - 97]++;`

---

## 🧮 Integer Overflow — When to Care

- JS numbers are 64-bit floats: exact integers only up to **`2⁵³ − 1`**. Factorials, big products,
  and large counts overflow silently.
- **Bitwise ops** coerce to **32-bit signed** (`1 << 31` is negative!).
- Fix: use **BigInt** (`123n`, `a * b` exact) or take the answer **mod 1e9+7** as problems usually ask.

```javascript
const MOD = 1_000_000_007n;
let result = (BigInt(a) * BigInt(b)) % MOD;
```

---

## 🏔️ Priority Queue / Heap (JS has none — bring your own)

```javascript
class Heap {
  constructor(compare = (a, b) => a - b) { this.d = []; this.cmp = compare; }
  size() { return this.d.length; }
  peek() { return this.d[0]; }
  push(v) { this.d.push(v); this._up(this.d.length - 1); }
  pop() {
    const top = this.d[0], last = this.d.pop();
    if (this.d.length) { this.d[0] = last; this._down(0); }
    return top;
  }
  _up(i) { while (i > 0) { const p = (i - 1) >> 1; if (this.cmp(this.d[i], this.d[p]) >= 0) break;
    [this.d[i], this.d[p]] = [this.d[p], this.d[i]]; i = p; } }
  _down(i) { const n = this.d.length; while (true) { let s = i, l = 2*i+1, r = 2*i+2;
    if (l < n && this.cmp(this.d[l], this.d[s]) < 0) s = l;
    if (r < n && this.cmp(this.d[r], this.d[s]) < 0) s = r;
    if (s === i) break; [this.d[i], this.d[s]] = [this.d[s], this.d[i]]; i = s; } }
}
const minHeap = new Heap((a, b) => a - b);
const maxHeap = new Heap((a, b) => b - a);
```

---

## ✂️ Useful Snippets

```javascript
// Swap
[a, b] = [b, a];

// Non-negative modulo
const mod = (x, m) => ((x % m) + m) % m;

// GCD / LCM
const gcd = (a, b) => { while (b) { [a, b] = [b, a % b]; } return a; };
const lcm = (a, b) => a / gcd(a, b) * b;

// Binary search (lower bound: first index with arr[i] >= target)
function lowerBound(arr, t) {
  let lo = 0, hi = arr.length;
  while (lo < hi) { const m = (lo + hi) >> 1; if (arr[m] < t) lo = m + 1; else hi = m; }
  return lo;
}

// Efficient queue with an index pointer (avoid O(n) shift)
class Queue { constructor(){this.a=[];this.h=0;} push(x){this.a.push(x);}
  pop(){return this.a[this.h++];} get size(){return this.a.length - this.h;} }

// 2D array (independent rows)
const dp = Array.from({length: m}, () => new Array(n).fill(0));

// Iterate bitmask subsets
for (let mask = 0; mask < (1 << n); mask++) { for (let i = 0; i < n; i++) if (mask & (1 << i)) {/*...*/} }
```

---

## ⚠️ Top JS Interview Footguns

1. `sort()` without a comparator on numbers.
2. `+=` building strings in a loop (O(n²)) — use array + `join`.
3. `arr.shift()` as a queue front (O(n)) — use an index pointer.
4. `Array(n).fill(Array(...))` — shared row references.
5. Bitwise ops on values > 2³¹−1 (32-bit coercion); negative `%`.
6. Assuming a built-in `PriorityQueue` exists — it doesn't; implement a heap.
7. Operator precedence: `(x & 1) === 0`, not `x & 1 === 0`.
8. `Math.max(...hugeArray)` can overflow the call stack — loop for very large arrays.

Related: [Pattern Recognition Guide](./pattern-recognition-guide.md) · [Complexity Cheatsheet](./complexity-cheatsheet.md) · [Interview Strategy](./interview-strategy.md)
