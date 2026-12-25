## Errata: *Growing a Machine*

Corrections to the printed book, ISBN 978-91-8150-600-6. Page numbers are the ones
printed on the page. The code in this repository has the corrections.

| # | Where                     | Code                 | What                                  |
|---|---------------------------|----------------------|---------------------------------------|
| 1 | §16.2, p. 172; Chapter 17 | `vm.c` and `vm.py`   | `RESUME` does not check everything    |
| 2 | Chapter 17                | `vm.c`               | The longest time slice does not work  |

To run an example, save it as `x.asm` in the folder of chapter 17:

```bash
python3 asm.py x.asm x.vm
make vm
./vm x.vm
python3 vm.py x.vm
```



### 1. `RESUME` does not check everything

*§16.2, p. 172. The code is in chapters 16 and 17.*

The book says that a program can write into a coroutine's blocks with `SETF`,
"so `RESUME` checks everything before it believes any of it". One check was
missing. Each saved call has the fp to go back to, and `RESUME` checked only that
it lies within the saved part of the stack. It must also be no lower than the
fp of the call before it, and no higher than the coroutine's own fp.

Here `f` yields with three values saved, and the main program changes the fp of
the call from 0 to 3:

```
main:   CORO body
        LOAD 0
        PUSH 0
        RESUME          ; body calls f, and f yields
        DROP
        LOAD 0
        PUSH 2
        GETF            ; the block its stack and frames are saved in
        PUSH 4
        PUSH 3
        SETF            ; the fp of the saved call: 3, where it was 0
        LOAD 0
        PUSH 0
        RESUME
        HALT
body:   CALL f 1
loop:   DROP
        JMP loop
f:      PUSH 8
        PUSH 9
        PUSH 7
        YIELD
        RET
```

When `f` returns, the stack ends below fp. `DROP` traps only when the two are
equal, so it went on, past the bottom of the stack. The machine in C read
outside its array and crashed, and the one in Python stopped with an `IndexError`.
Now both trap: *not a coroutine*.

A program that does not write into a coroutine's blocks is not affected, and
none of the book's compilers makes one that does.

In `restore`, in both `vm.c`, this

```c
        if (f < 0 || f > n)
            trap("not a coroutine");
```

is now

```c
        if (f < (i == 0 ? 0 : heap[s + HEADER + n + 2 * i - 1].n) || f > rel.n)
            trap("not a coroutine");
```

and in `resume`, in both `vm.py`, this

```python
            if any(f < 0 or f > n for _, f in pairs):
```

is now

```python
            fps = [0] + [f for _, f in pairs] + [rel]
            if fps != sorted(fps):
```



### 2. The longest time slice does not work

*Chapter 17. The specification, p. 346, is right; the code was not.*

`SLICE` takes any number from 0 up. The machine in C counted one more than the
slice, in an `int`, and for 2147483647 that does not fit. What C does then is
undefined. In our build the coroutine was stopped before it had printed anything:

```
main:   PUSH 2147483647
        SLICE
        CORO body
        PUSH 0
        RESUME
        PRINT
        HALT
body:   PUSH 1
        PRINT
        RET
```

This should print 1 and then 0, as `vm.py` does. `vm.c` printed only 0. Every
shorter slice was counted correctly.

In `vm.c`, `fuel` is now a `long long`, and `1LL` is added in the two places where
it is set to one more than the slice:

```c
static long long fuel = 0;       /* left in this turn */
```

```c
        fuel = slice + 1LL;             /* this instruction counts too */
```

```c
        fuel = a + 1LL;
```
