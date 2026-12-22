# GlowLang Tutorial: Building a Counter

This page builds a small counter, one step at a time.

## Step 1: Outputting text
`show` prints its values. A statement ends at the end of the line.

```glow
show "Welcome to the Counter App!"
```

## Step 2: Creating a Blueprint
A `blueprint` is a class, and an `action` is one of its methods. `init` runs when an object is made.

```glow
blueprint Counter:
    action init(start_value):
        self.val = start_value
    end
    
    action inc():
        self.val = self.val + 1
    end
end
```

## Step 3: Instantiating and Looping
Make a counter and increase it 5 times with an `every` loop, which includes both ends.

```glow
let my_counter = Counter(0)

every i in from 1 to 5:
    my_counter.inc()
    show "Counter is now at:", my_counter.val
end
```

## Step 4: Membership checking
`when` is `if`, and `is in` looks for a value in a list.

```glow
let target_values = [3, 4, 5, 6]

when my_counter.val is in target_values:
    show "Target reached successfully!"
end
```

## Complete Code
Put it all together in a file called `app.glow`:

```glow
blueprint Counter:
    action init(start_value):
        self.val = start_value
    end
    
    action inc():
        self.val = self.val + 1
    end
end

show "Welcome to the Counter App!"
let my_counter = Counter(0)

every i in from 1 to 5:
    my_counter.inc()
    show "Counter is now at:", my_counter.val
end

let target_values = [3, 4, 5, 6]
when my_counter.val is in target_values:
    show "Target reached successfully!"
end
```

Run it:

```bash
glowlang run app.glow
```
