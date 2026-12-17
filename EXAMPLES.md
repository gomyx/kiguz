# kiguz examples

Worked examples for kiguz: each one shows a small input with a trailing lint problem and the exact report it produces.

## Example 1

```
$ kiguz sample1.txt
kiguz: URL 1: fix (trailing lint)
```

Exit status: 1.

## Example 2

```
$ kiguz sample2.txt
kiguz: URL 2: ok (trailing lint)
```

Exit status: 0.

## Example 3

```
$ kiguz sample3.txt
kiguz: URL 3: warn (trailing lint)
```

Exit status: 1.

