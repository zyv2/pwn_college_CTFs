

## Printing vars

Intel syntax
`set disassembly-flavor intel`


```


p/x $rdi
p $rdi
p/i
p/4i
p *(long) $rip


x/<n><u><f> <address>
x/8i $rip
x/16i main

# will print the first 16 values on the stack
x/16gx $rsp

# will print the local variable stored there on the stack
x/gx $rbp-0x32
```


## Ch 3

Important values in the stack

```
[rbp - 18] -> the secret value
[rbp - 10] -> user input

[rip - 0xe3c] -> opened

info breakpoints
info display
undisplay


```

## Calling function

```
call (void)win()


(gdb) p/x $rip+0x75b
No registers.
(gdb) p/x $rip+0x2612
```
