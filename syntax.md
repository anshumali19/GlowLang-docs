# GlowLang Syntax Guide

This guide covers the essentials; the full [language reference](https://github.com/anshumali19/GlowLang-core/blob/main/docs/language_reference.md) has everything else.

## At a glance
* **No Semicolons**: Statements end at the end of the line.
* **Natural Operators**: Read code like English using `when`, `is`, `is not`, `is in`, and `every`.
* **Ends with `end`**: Blocks open with `:` and close with `end`.
* **Output**: `show` prints its values, with no brackets.

---

## 1. Variables and Data Types
Variables are declared using the `let` keyword. 

```glow
let x = 5
let my_list = [1, 2, 3, 4, 5]
let my_dict = {"name": "Glow", "version": 2}
```

## 2. Outputting Data
`show` prints its values, separated by spaces:

```glow
show "Processing numbers..."
show "x is:", x
```
*(`print` works as another name for `show`. Text can be joined with `+`, or written as an f-string: `show f"x is {x}"`.)*

## 3. Conditionals (When)
Conditionals use `when` (or `if`), with `eif` / `otherwise` (or `else`) for the other branches. `is` and `is not` mean `==` and `!=`. Conditionals are closed with the `end` keyword.

```glow
let x = 5
let z = 10

when x is 5:
    show "x is exactly 5!"
end

when x is not z:
    show "x and z are different"
end
```

### Membership Testing
`is in` and `is not in` look for an item in a list, a text or a dictionary's keys.

```glow
let my_list = [1, 2, 3]

when 3 is in my_list:
    show "Found 3 in the list!"
end

when "z" is not in "abcde":
    show "z is missing from the string"
end
```

## 4. Loops (Every)
Loops in GlowLang use the `every` keyword (or `for each`); `from 1 to 5` includes both ends.
`loop when` (or `while`) repeats as long as a condition is true.

```glow
show "Looping from 1 to 5:"
every i in from 1 to 5:
    show i
end

let left = 3
loop when left > 0:
    left -= 1
end
```

## 5. Object-Oriented Programming (Blueprints)
`blueprint` (or `class`) defines a class, and `action` (or `func`) its methods.

```glow
blueprint Counter:
    action init(val):
        self.val = val
    end
    
    action inc():
        self.val = self.val + 1
    end
end

let c = Counter(10)
show "c is:", type(c)

c.inc()
show "c.val after inc:", c.val
```

## 6. Functional Operations
Lists have `map`, `filter` and `reduce` methods, and the `natural` library adds English-style helpers:
`keep`, `apply`, `even`, `avg`, `root` and `dist`. Inline functions are written as a `func` without a name (or `lambda`).

```glow
use "natural"

let nums = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
show "Squares:", nums.map(func(n): n * n)

# Filter list (keep evens)
let evens = keep(func(n): even(n), nums)
show "Evens:", evens

# Map list (double elements)
let doubled = apply(func(n): n * 2, evens)
show "Doubled:", doubled
```

Since 1.17.1 lists also have `in_order`, `backwards`, `numbered` and `pair_up`, which give new
lists, texts have `find_last`, `cut_at` and `code`, and dictionaries have `get_or_add`:

```glow
let scores = [88, 72, 95]
show scores.in_order()                    # [72, 88, 95]
show scores.backwards()                   # [95, 72, 88]
show ["tea", "milk"].numbered(1)          # [[1, "tea"], [2, "milk"]]
show ["tea", "milk"].pair_up([2, 1])      # [["tea", 2], ["milk", 1]]
show "a/b/c".find_last("/")               # 3
show "host:80".cut_at(":")                # ["host", ":", "80"]
show "A".code()                           # 65
let groups = {}
groups.get_or_add("fruit", []).push("apple")
show groups                               # {"fruit": ["apple"]}
```

## 7. Comments and Numbers
Comments start with `#` and run to the end of the line; `/* ... */` spans lines. `//` is floor
division, as in Python, and integers never overflow.

```glow
# a comment
show 7 // 2, -7 // 2, 7 % 3      # 3 -4 1
show 2 ** 100                     # 1267650600228229401496703205376
show 0xff, 0b1010, 1_000_000      # 255 10 1000000
show 6 & 3, 6 | 3, 1 << 10        # 2 7 1024
```

## 8. Functions: Defaults, Named Arguments, `...rest`, `**opts` and Spreading
`give back` (or `return`) ends a function with a value.

```glow
func order(item, qty = 1, gift = false):
    give back f"{qty} x {item}, gift: {gift}"
end
show order("tea", gift = true)    # 1 x tea, gift: true

func total(first, ...rest):
    give back first + sum(rest)
end
let more = [2, 3, 4]
show total(1, ...more)            # 10

func tag(name, **attrs):          # **attrs collects the name = value arguments left over
    give back name + " " + string(attrs)
end
show tag("p", id = "intro")       # p {"id": "intro"}
show tag("a", **{"href": "/"})    # a {"href": "/"}
```

## 9. Unpacking

```glow
let a, b = 1, 2
a, b = b, a
let first, ...others = [10, 20, 30]
show a, b, first, others          # 2 1 10 [20, 30]
```

## 10. Choose and Enums
`choose` runs the first `option` that fits the value, or `otherwise`. `match` / `case` mean the same.

```glow
enum Level: LOW, MEDIUM, HIGH

func describe(value):
    choose value:
        option 0:
            give back "zero"
        option 1, 2, 3:
            give back "small"
        option [head, ...tail]:
            give back f"a list starting with {head}"
        otherwise:
            give back "something else"
    end
end
show describe(2), describe([5, 6]), Level.HIGH    # small a list starting with 5 Level.HIGH
```

## 11. Sets and Comprehensions

```glow
let tags = {"web", "api", "web"}
show len(tags), "api" in tags                    # 2 true
show {1, 2, 3} & {2, 3, 4}                       # {2, 3}
show [n * n for each n in [1, 2, 3, 4] when n % 2 == 0]   # [4, 16]
show {w: len(w) for each w in ["glow", "lang"]}           # {"glow": 4, "lang": 4}
```

## 12. Working with `none`

Since 1.17.6, slicing `none`, a number or a dict raises an error. If a value is either
a list or `none`, choose a default before taking the slice.

```glow
let results = none
let rows = results ?? []
show rows[:3]    # []
```

`a ?? b` gives `b` only when `a` is `none`, and `a?.b` gives `none` instead of an error when `a`
is `none`.

```glow
let user = none
show user?.name ?? "guest"        # guest
let port = none
port ??= 8080
show port                         # 8080
```

## 13. Errors: `attempt`, `catch`, `always`
`attempt` can also be written `try`, and `always` can be written `finally`.

```glow
func parse_age(text):
    attempt:
        let n = int(text)
        when n < 0:
            throw "age cannot be negative"
        end
        give back n
    catch e:
        show "bad input:", e
        give back none
    always:
        show "checked", text
    end
end
show parse_age("41")
show parse_age("-3")
```

## 14. Generators
A function with `hand out` (or `yield`) in it hands over values one at a time, as they are asked for, so it can
even be endless. `next(g)` takes one value; `hand out from` hands over every item of another
sequence; `g.close()` finishes a generator early, running the `always` blocks around where it
is paused.

```glow
func count_up(limit):
    let i = 0
    loop when i < limit:
        hand out i
        i += 1
    end
end
show [n * n for each n in count_up(4)]   # [0, 1, 4, 9]
let g = count_up(2)
show next(g), next(g), next(g, "done")   # 0 1 done
let h = count_up(10)
show next(h)                             # 0
h.close()
show next(h, "closed")                   # closed
```

## 15. Using Blocks
`using` (or `with`) uses a resource for a block and lets go of it however the block ends, even on an error.
Objects take part with `enter()` / `exit(error)` methods, or just `close()`.

```glow
using sqlite.open(":memory:") as db:
    sqlite.exec(db, "CREATE TABLE notes (text TEXT)")
    sqlite.exec(db, "INSERT INTO notes VALUES ('hello')")
end                                       # db is closed here
```

## 16. Decorators
`@d` above a `func` makes the name hold `d(func)`, as in Python. `functools.cache` remembers
results; decorators work on methods too.

```glow
import "functools"

@cache
func fib(n):
    when n < 2:
        give back n
    end
    give back fib(n - 1) + fib(n - 2)
end
show fib(90)                              # 2880067194370816120, at once

func shout(f):
    give back func(...args, **opts): string(f(...args, **opts)).upper() + "!"
end
@shout
func greet(name):
    give back "hello " + name
end
show greet("asha")                        # HELLO ASHA!
```

The [language reference](https://github.com/anshumali19/GlowLang-core/blob/main/docs/language_reference.md)
covers every statement, operator and built-in function.

## 17. Declared Types
A parameter, a return value and a variable can be given a type, with `n: int` and `-> int` or
`n as int` and `gives int`. The value is checked on every call, return and assignment, in the
interpreter and in compiled code alike. `glowlang build --c` compiles typed `int`, `float` and
`bool` functions to C ([language reference](https://github.com/anshumali19/GlowLang-core/blob/main/docs/language_reference.md#declared-types)).

```glow
func fib(n: int) -> int:
    when n < 2:
        give back n
    end
    give back fib(n - 1) + fib(n - 2)
end

func half(x as float) gives float:
    give back x / 2
end

show fib(20)                              # 6765
show half(3)                              # 1.5
let count: int = 0
count += 1
attempt:
    fib("5")
catch e:
    show e                                # fib: n must be int, not string
end
```

## 18. Timing Code
`time()` gives the seconds since 1970 as a float, so the difference of two calls is how long the
code between them took.

```glow
let start = time()
let total = 0
for each i in range(1000000):
    total += i
end
show total                                # 499999500000
show "took", time() - start, "seconds"
```
