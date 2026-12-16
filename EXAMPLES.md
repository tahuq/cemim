# cemim examples

Worked examples for cemim: each one shows a small input with a zip64 check problem and the exact report it produces.

## Example 1

```
$ cemim sample1.txt
cemim: entry 1: ok (zip64 check)
```

Exit status: 0.

## Example 2

```
$ cemim sample2.txt
cemim: entry 2: ok (zip64 check)
```

Exit status: 0.

## Example 3

```
$ cemim sample3.txt
cemim: entry 3: warn (zip64 check)
```

Exit status: 1.

