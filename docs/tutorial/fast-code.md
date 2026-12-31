# Fast code

Most programs wait for a disk, a database or a network, and nothing on this page helps them. This page is for
the part that computes: sorting, searching, scanning arrays. Measure first, change one place, measure again.

All numbers are from one Windows 11 laptop (Core Ultra 7 258V) on 31 December 2026: a NativeAOT program at the default
`--opt size`, one thread, the fastest of several rounds. The machine was in use, so read the ratios, not the milliseconds.
The source is in the DotCure repository, under `benchmarks/algorithms`.

## Sorting numbers

```csharp
Array.Sort(numbers);       // CURE5001
CureSort.Sort(numbers);    // the same order
```

In a native program .NET sorts numbers by calling a delegate for every comparison. `CureSort` compares directly
when there are few numbers and uses a radix sort, which does not compare at all, when there are many.

How many times faster than `Array.Sort`, random numbers:

| Type | 100 numbers | 1,000 | 10,000 | 500,000 |
|---|---:|---:|---:|---:|
| `int` | 1.4× | 7.6× | 8.9× | 12× |
| `long` | 1.2× | 3.4× | 3.5× | 6.7× |
| `double` | 1.3× | 4.5× | 3.9× | 5.8× |
| `float` | 1.3× | 6.8× | 11× | 15× |
| `byte` | 9.6× | 19× | 26× | 30× |

On the JIT, 500,000 `int` were 10× faster.

- It takes an array, a `List<T>` or a `Span<T>` of whole numbers, `char`, `float` or `double`. Anything else throws
  `NotSupportedException`; keep `Array.Sort` there, and for strings, your own types and your own order.
- From 32 to 256 numbers up, depending on the type, it borrows a second buffer as large as the data.
- It is a source file in the `cure/` folder of your project and is left out of the program when you do not call it.
  `<CureSort>false</CureSort>` in the project file removes it altogether.
- A project made by an older `cure` gets it with [`cure upgrade`](/reference/cli#cure-upgrade).

## A branch nobody can predict

A processor guesses which way an `if` goes. In a loop over random data half of the guesses are wrong, and each wrong
one costs more than the work itself. .NET keeps such a branch inside a loop; the compilers of Go, Rust and Java
turned this one into arithmetic. You can do the same by hand:

```csharp
// before: two branches that depend on the data
v = x == y ? diag + 1 : Math.Max(up, left);

// after: masks of all ones or all zeros
int same = ((x ^ y) - 1) >> 31;             // -1 when equal, for values from 0 to 2^31 - 1
int more = (left - up) >> 31;               // -1 when up > left, as long as the difference fits an int
int max  = (up & more) | (left & ~more);
v = ((diag + 1) & same) | (max & ~same);
```

In the longest common subsequence of two random rows of 2,000 this was 1.7× faster. It is harder to read, so it belongs only in the innermost loop, next to a test that compares it with the
readable version. When the data is regular the processor guesses well and there is nothing to gain.

## Nodes side by side

A tree of `class` nodes is spread over the memory: every step may wait for a new piece of it. Keep the nodes as
structs in one array and let an index be the link:

```csharp
struct Slot { public int Key, Left, Right; }   // 0 means: no child

static bool Contains(Slot[] slots, int key)
{
    int n = 1;
    while (n != 0)
    {
        ref Slot slot = ref slots[n];
        if (key == slot.Key) return true;
        n = key < slot.Key ? slot.Left : slot.Right;
    }
    return false;
}
```

Inserting 300,000 random keys into a search tree and looking up 600,000 was 1.8× faster this way. The price: the array has to be large enough or grow, and removing a node leaves a hole that you manage
yourself.

## Several numbers at once

.NET does not turn an ordinary loop into vector instructions. `Vector<T>` does, and it takes the width the program
was compiled for:

```csharp
int j = 0, width = Vector<double>.Count;
var factor = new Vector<double>(t);
for (; j <= row.Length - width; j += width)
    (new Vector<double>(row[j..]) + factor * new Vector<double>(source[j..])).CopyTo(row[j..]);
for (; j < row.Length; j++) row[j] += t * source[j];   // what is left over
```

Multiplying two 200×200 matrices, compared with the ordinary loop:

| | Times faster |
|---|---:|
| `Vector<double>` | 1.7× |
| `Vector<double>` and `cure publish --cpu v3` | 2.5× |
| the ordinary loop with `--cpu v3` | no gain |

`--cpu v3` makes the program require a processor from 2013 or later: see [`--cpu`](/reference/cli#cpu). Choose it when
you know the machines it will run on.

Look first at what .NET already has: `span.IndexOf`, `span.Contains` and `span.Count` use vectors by themselves, and so
does `TensorPrimitives` (package `System.Numerics.Tensors`) for sums, products and maxima.

## The build options

Nine small programs (sorting, trees, hash map, shortest path, matrices, primes, text comparison, recursion), relative to
`--opt size`:

| | `balanced` | `speed` |
|---|---:|---:|
| average of the nine (geometric) | 4% faster | 6% faster |
| the one that gains most: a function that only calls itself | 1.2× | 1.8× |

The other eight differed by 12% or less, in both directions, which is about as much as the machine itself varied. So `size`
stays the default. If your program spends its time calling very small functions, measure it with `--opt speed`.
