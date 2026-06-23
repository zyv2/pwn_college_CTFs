## **Internal State Mini (x86)**

#### Reversing main
```c
Dump of assembler code for function main:
   0x00000000004012a4 <+0>:     endbr64
   0x00000000004012a8 <+4>:     push   r15
   0x00000000004012aa <+6>:     xorps  xmm0,xmm0
   0x00000000004012ad <+9>:     push   r14
   0x00000000004012af <+11>:    push   r13
   0x00000000004012b1 <+13>:    push   r12
   0x00000000004012b3 <+15>:    push   rbp
   0x00000000004012b4 <+16>:    push   rbx
   0x00000000004012b5 <+17>:    sub    rsp,0x28
   0x00000000004012b9 <+21>:    mov    rax,QWORD PTR fs:0x28
   0x00000000004012c2 <+30>:    mov    QWORD PTR [rsp+0x18],rax
   0x00000000004012c7 <+35>:    xor    eax,eax
   0x00000000004012c9 <+37>:    dec    edi
   0x00000000004012cb <+39>:    movups XMMWORD PTR [rsp],xmm0
   0x00000000004012cf <+43>:    mov    QWORD PTR [rsp+0x10],0x0
   0x00000000004012d8 <+52>:    jle    0x401329 <main+133>
   0x00000000004012da <+54>:    mov    rbp,QWORD PTR [rsi+0x8]
   0x00000000004012de <+58>:    or     rcx,0xffffffffffffffff
   0x00000000004012e2 <+62>:    lea    rsi,[rip+0xe56]        # 0x40213f
   0x00000000004012e9 <+69>:    mov    rdi,rbp
   0x00000000004012ec <+72>:    repnz scas al,BYTE PTR es:[rdi]
   0x00000000004012ee <+74>:    not    rcx
   0x00000000004012f1 <+77>:    lea    rdi,[rbp+rcx*1-0x6]
   0x00000000004012f6 <+82>:    call   0x4011f0 <strcmp@plt>
   
   0x00000000004012fb <+87>:    test   eax,eax
   0x00000000004012fd <+89>:    je     0x401314 <main+112>
   0x00000000004012ff <+91>:    lea    rsi,[rip+0xe3f]        # 0x402145
   0x0000000000401306 <+98>:    mov    edi,0x1
   0x000000000040130b <+103>:   xor    eax,eax
   0x000000000040130d <+105>:   call   0x401210 <__printf_chk@plt>
   
   0x0000000000401312 <+110>:   jmp    0x40135b <main+183>
   0x0000000000401314 <+112>:   xor    esi,esi
   0x0000000000401316 <+114>:   mov    rdi,rbp
   0x0000000000401319 <+117>:   xor    eax,eax
   0x000000000040131b <+119>:   call   0x401230 <open@plt>
   

   0x0000000000401320 <+124>:   xor    esi,esi
   0x0000000000401322 <+126>:   mov    edi,eax
   0x0000000000401324 <+128>:   call   0x4011a0 <dup2@plt>
   
   0x0000000000401329 <+133>:   mov    r12,rsp
   0x000000000040132c <+136>:   or     r8d,0xffffffff
   0x0000000000401330 <+140>:   xor    edi,edi
   0x0000000000401332 <+142>:   mov    edx,0x8
   0x0000000000401337 <+147>:   lea    rcx,[rip+0xe26]        # 0x402164
   0x000000000040133e <+154>:   mov    rsi,r12
   0x0000000000401341 <+157>:   call   0x40167b <read_exact>

// MAGIC NUM check
   0x0000000000401346 <+162>:   cmp    DWORD PTR [rsp],0x474d4963
   0x000000000040134d <+169>:   je     0x401363 <main+191>

//  ERROR NOT VALID MAGIC NUM
   0x000000000040134f <+171>:   lea    rdi,[rip+0xe2c]        # 0x402182
   0x0000000000401356 <+178>:   call   0x401170 <puts@plt>
   0x000000000040135b <+183>:   or     edi,0xffffffff
   0x000000000040135e <+186>:   call   0x401240 <exit@plt>

// VERSION 2 byte check
   0x0000000000401363 <+191>:   cmp    WORD PTR [rsp+0x4],0x2
   0x0000000000401369 <+197>:   lea    rdi,[rip+0xe2f]        # 0x40219f
   0x0000000000401370 <+204>:   jne    0x401356 <main+178>
   
   0x0000000000401372 <+206>:   mov    rdi,r12
   0x0000000000401375 <+209>:   call   0x401816 <initialize_framebuffer>
// load BYTE width , BYTE hight
   0x000000000040137a <+214>:   movzx  ebx,BYTE PTR [rsp+0x6]
   0x000000000040137f <+219>:   movzx  edx,BYTE PTR [rsp+0x7]
   0x0000000000401384 <+224>:   imul   ebx,edx

   0x0000000000401387 <+227>:   movsxd rbx,ebx
// width * hight * 4 -> rbx
   0x000000000040138a <+230>:   shl    rbx,0x2
   0x000000000040138e <+234>:   mov    rdi,rbx
   0x0000000000401391 <+237>:   call   0x401200 <malloc@plt>
   
   0x0000000000401396 <+242>:   lea    rdi,[rip+0xe1e]        # 0x4021bb
   0x000000000040139d <+249>:   mov    rbp,rax
   0x00000000004013a0 <+252>:   test   rax,rax
   0x00000000004013a3 <+255>:   je     0x401356 <main+178>
   
   0x00000000004013a5 <+257>:   mov    edx,ebx
   0x00000000004013a7 <+259>:   mov    rsi,rax
   0x00000000004013aa <+262>:   or     r8d,0xffffffff
   0x00000000004013ae <+266>:   xor    edi,edi
   0x00000000004013b0 <+268>:   lea    rcx,[rip+0xe39]        # 0x4021f0
   0x00000000004013b7 <+275>:   call   0x40167b <read_exact>
   
// check last byte in row to be ascii
   0x00000000004013bc <+280>:   movzx  eax,BYTE PTR [rsp+0x7]
   0x00000000004013c1 <+285>:   movzx  edx,BYTE PTR [rsp+0x6]
   0x00000000004013c6 <+290>:   imul   edx,eax
   0x00000000004013c9 <+293>:   xor    eax,eax
   0x00000000004013cb <+295>:   cmp    edx,eax
   0x00000000004013cd <+297>:   jle    0x4013ff <main+347>
   0x00000000004013cf <+299>:   movzx  ecx,BYTE PTR [rbp+rax*4+0x3]
   0x00000000004013d4 <+304>:   inc    rax
   0x00000000004013d7 <+307>:   lea    esi,[rcx-0x20]
   0x00000000004013da <+310>:   cmp    sil,0x5e
   0x00000000004013de <+314>:   jbe    0x4013cb <main+295>
// ERROR msg
   0x00000000004013e0 <+316>:   mov    rdi,QWORD PTR [rip+0x2cd9]        # 0x4040c0 <stderr@@GLIBC_2.2.5>
   0x00000000004013e7 <+323>:   lea    rdx,[rip+0xe1e]        # 0x40220c
   0x00000000004013ee <+330>:   mov    esi,0x1
   0x00000000004013f3 <+335>:   xor    eax,eax
   0x00000000004013f5 <+337>:   call   0x401250 <__fprintf_chk@plt>
   0x00000000004013fa <+342>:   jmp    0x40135b <main+183>
   
// some type of display
//rbx            0x0                 0
//rsi            0x41e32c0           69087936
//rdi            0x7ffda5bad250      140727383937616
//r12            0x404020            4210720

// rsi -> buffer
// rdi -> HEADER
// r12 -> some data
// rbx -> zero val
   0x00000000004013ff <+347>:   mov    rsi,rbp
   0x0000000000401402 <+350>:   mov    rdi,r12
   0x0000000000401405 <+353>:   lea    r12,[rip+0x2c14]        # 0x404020 <desired_output>
   0x000000000040140c <+360>:   xor    ebx,ebx
   0x000000000040140e <+362>:   call   0x4016cb <display>
/*
--------- this section needed dynamic analysis so it is moved down----------
*/   

// exit with no win
   0x0000000000401477 <+467>:   mov    rax,QWORD PTR [rsp+0x18]
   0x000000000040147c <+472>:   xor    rax,QWORD PTR fs:0x28
   0x0000000000401485 <+481>:   je     0x40148c <main+488>
   0x0000000000401487 <+483>:   call   0x401190 <__stack_chk_fail@plt>

   0x000000000040148c <+488>:   add    rsp,0x28
   0x0000000000401490 <+492>:   xor    eax,eax
   0x0000000000401492 <+494>:   pop    rbx
   0x0000000000401493 <+495>:   pop    rbp
   0x0000000000401494 <+496>:   pop    r12
   0x0000000000401496 <+498>:   pop    r13
   0x0000000000401498 <+500>:   pop    r14
   0x000000000040149a <+502>:   pop    r15
   0x000000000040149c <+504>:   ret
```



### Reversing Display Function

```c
// rsi -> buffer
// rdi -> DATA
// r12 -> desired output
// rbx -> zero val
Dump of assembler code for function display:
   0x00000000004016cb <+0>:     endbr64
   0x00000000004016cf <+4>:     push   r15
   0x00000000004016d1 <+6>:     push   r14
   0x00000000004016d3 <+8>:     push   r13
   0x00000000004016d5 <+10>:    mov    r13,rsi
   0x00000000004016d8 <+13>:    push   r12
   0x00000000004016da <+15>:    xor    r12d,r12d
   0x00000000004016dd <+18>:    push   rbp
   0x00000000004016de <+19>:    mov    rbp,rdi
   0x00000000004016e1 <+22>:    push   rbx
   0x00000000004016e2 <+23>:    sub    rsp,0x48
   
   // buffer -> r13
   // DATA -> rbp
   // desired output -> stack
   // zero val -> stack
   0x00000000004016e6 <+27>:    mov    rax,QWORD PTR fs:0x28
   0x00000000004016ef <+36>:    mov    QWORD PTR [rsp+0x38],rax
   0x00000000004016f4 <+41>:    xor    eax,eax
   0x00000000004016f6 <+43>:    lea    r14,[rsp+0x1f]
   
   // check if hight == zero
   0x00000000004016fb <+48>:    movzx  eax,BYTE PTR [rbp+0x7]
   0x00000000004016ff <+52>:    cmp    eax,r12d
   0x0000000000401702 <+55>:    jle    0x4017a1 <display+214>
   
   0x0000000000401708 <+61>:    xor    ebx,ebx
   
   // check if width == zero
   0x000000000040170a <+63>:    movzx  r15d,BYTE PTR [rbp+0x6]
   0x000000000040170f <+68>:    cmp    r15d,ebx
   0x0000000000401712 <+71>:    jle    0x401799 <display+206>
   
   
   //int __snprintf_chk(char *s, size_t maxlen, int flags, size_t slen, const char *format, ...);
   
   //format_string : "\033[38;2;%03d;%03d;%03dm%c\033[0m"
   //0x7ffc38dfcd1f: "\033[38;2; 004; 065; 065m A\033[0m"
   //snprintf(r14, len=19, 0x1, 0x19, format_string, first_char, second_char, third_char, fourth_char)
   
   0x0000000000401718 <+77>:    mov    r10d,r15d
   0x000000000040171b <+80>:    mov    ecx,0x19
   0x0000000000401720 <+85>:    mov    esi,0x19
   0x0000000000401725 <+90>:    mov    rdi,r14
   0x0000000000401728 <+93>:    imul   r10d,r12d
   0x000000000040172c <+97>:    lea    r8,[rip+0x9a0]        # 0x4020d3
   0x0000000000401733 <+104>:   lea    eax,[r10+rbx*1]
   0x0000000000401737 <+108>:   mov    DWORD PTR [rsp+0xc],r10d
   0x000000000040173c <+113>:   cdqe
   0x000000000040173e <+115>:   push   rdx
   0x000000000040173f <+116>:   lea    rax,[r13+rax*4+0x0]
   0x0000000000401744 <+121>:   movzx  edx,BYTE PTR [rax+0x3]
   0x0000000000401748 <+125>:   push   rdx
   0x0000000000401749 <+126>:   movzx  edx,BYTE PTR [rax+0x2]
   0x000000000040174d <+130>:   push   rdx
   0x000000000040174e <+131>:   movzx  edx,BYTE PTR [rax+0x1]
   0x0000000000401752 <+135>:   push   rdx
   0x0000000000401753 <+136>:   movzx  r9d,BYTE PTR [rax]
   0x0000000000401757 <+140>:   mov    edx,0x1
   0x000000000040175c <+145>:   xor    eax,eax
   0x000000000040175e <+147>:   call   0x401150 <__snprintf_chk@plt>
   
   // r14 -> newly stored format of 4 bytes
   // rdx -> 0
   // r10 -> 0
   // rbx -> 0
   // r15 -> width
   0x0000000000401763 <+152>:   mov    eax,ebx
   0x0000000000401765 <+154>:   mov    r10d,DWORD PTR [rsp+0x2c]
   0x000000000040176a <+159>:   movups xmm0,XMMWORD PTR [r14]
   0x000000000040176e <+163>:   cdq
   0x000000000040176f <+164>:   add    rsp,0x20
   
   0x0000000000401773 <+168>:   inc    ebx
   
   0x0000000000401775 <+170>:   idiv   r15d
   0x0000000000401778 <+173>:   lea    eax,[rdx+r10*1]
   0x000000000040177c <+177>:   xor    edx,edx
   0x000000000040177e <+179>:   div    DWORD PTR [rbp+0x8]
   0x0000000000401781 <+182>:   imul   rdx,rdx,0x18
   0x0000000000401785 <+186>:   add    rdx,QWORD PTR [rbp+0x10]
   0x0000000000401789 <+190>:   movups XMMWORD PTR [rdx],xmm0
   0x000000000040178c <+193>:   mov    rax,QWORD PTR [r14+0x10]
   0x0000000000401790 <+197>:   mov    QWORD PTR [rdx+0x10],rax
   0x0000000000401794 <+201>:   jmp    0x40170a <display+63>

   
   0x0000000000401799 <+206>:   inc    r12d
   0x000000000040179c <+209>:   jmp    0x4016fb <display+48>
   
   // write to the output stream the chars with specific color
   0x00000000004017a1 <+214>:   xor    r12d,r12d
   0x00000000004017a4 <+217>:   lea    rbx,[rip+0x945]        # 0x4020f0
   0x00000000004017ab <+224>:   movzx  eax,BYTE PTR [rbp+0x7]
   0x00000000004017af <+228>:   cmp    eax,r12d
   0x00000000004017b2 <+231>:   jle    0x4017f2 <display+295>
   0x00000000004017b4 <+233>:   movzx  edx,BYTE PTR [rbp+0x6]
   0x00000000004017b8 <+237>:   mov    edi,0x1
   0x00000000004017bd <+242>:   mov    rax,rdx
   0x00000000004017c0 <+245>:   imul   rdx,rdx,0x18
   0x00000000004017c4 <+249>:   movzx  esi,al
   0x00000000004017c7 <+252>:   imul   esi,r12d
   0x00000000004017cb <+256>:   inc    r12d
   0x00000000004017ce <+259>:   movsxd rsi,esi
   0x00000000004017d1 <+262>:   imul   rsi,rsi,0x18
   0x00000000004017d5 <+266>:   add    rsi,QWORD PTR [rbp+0x10]
   0x00000000004017d9 <+270>:   call   0x401180 <write@plt>
   
   0x00000000004017de <+275>:   mov    edx,0x18
   0x00000000004017e3 <+280>:   mov    rsi,rbx
   0x00000000004017e6 <+283>:   mov    edi,0x1
   0x00000000004017eb <+288>:   call   0x401180 <write@plt>
   0x00000000004017f0 <+293>:   jmp    0x4017ab <display+224>
   
   0x00000000004017f2 <+295>:   mov    rax,QWORD PTR [rsp+0x38]
   0x00000000004017f7 <+300>:   xor    rax,QWORD PTR fs:0x28
   0x0000000000401800 <+309>:   je     0x401807 <display+316>
   0x0000000000401802 <+311>:   call   0x401190 <__stack_chk_fail@plt>
   
   
   // cleanup
   0x0000000000401807 <+316>:   add    rsp,0x48
   0x000000000040180b <+320>:   pop    rbx
   0x000000000040180c <+321>:   pop    rbp
   0x000000000040180d <+322>:   pop    r12
   0x000000000040180f <+324>:   pop    r13
   0x0000000000401811 <+326>:   pop    r14
   0x0000000000401813 <+328>:   pop    r15
   0x0000000000401815 <+330>:   ret
```

#### xmm0
```c

// \033 [ 38 ;2; 004; 065; 065m A\033[0m
xmm0           {v8_bfloat16 = {0x5b1b, 0x3833, 0x323b, 0x303b, 0x3430, 0x303b, 0x3536, 0x303b}, v8_half = {0x5b1b, 0x3833, 0x323b, 0x303b, 0x3430, 0x303b, 0x3536, 0x303b}, v4_float = {0x38335b1b, 0x303b323b, 0x303b3430, 0x303b3536}, v2_double = {0x303b323b38335b1b, 0x303b3536303b3430}, v16_int8 = {0x1b, 0x5b, 0x33, 0x38, 0x3b, 0x32, 0x3b, 0x30, 0x30, 0x34, 0x3b, 0x30, 0x36, 0x35, 0x3b, 0x30}, v8_int16 = {0x5b1b, 0x3833, 0x323b, 0x303b, 0x3430, 0x303b, 0x3536, 0x303b}, v4_int32 = {0x38335b1b, 0x303b323b, 0x303b3430, 0x303b3536}, v2_int64 = {0x303b323b38335b1b, 0x303b3536303b3430}, uint128 = 0x303b3536303b3430303b323b38335b1b}
```
this turned out to be an assembly way to manipulate string faster since xmm registers have more space not 8 but 16 bytes of usable space.
#### Extra checking and testing

So the display function does convert the raw bytes to a format string that represent the color in RGB and then print the char in that specific color
```c
int main(){

  

    printf("\033[38;2;255;165;0mHello World!\033[0m\n");

    return 0;

}
```
![](pics/{7FB04893-62F2-4292-99DD-FA1654B2C41F}.png)

### Reversing The Check Conditions
#### R13 examined
it is `width * hight` -> `0x3b * 0x18`
![](pics/{F0AF75FE-8141-49EA-B3C0-C854CC8D105A}.png)

#### R14 examined
it is our input converted to the colored format to be compared to the desired output.
![](pics/{81B6DA2E-E1A3-407E-8125-7BD82D3B35D3}.png)

#### important registers
```c

rdx            0x18                24
// format string for color char
rsi            0x4020f0            4202736
rdi            0x1                 1
// my input
rbp            0xff48770           0xff48770
// start of my input
rsp            0x7ffce655ae40      0x7ffce655ae40
r8             0x0                 0
// 0x7ffce655ac30: "\377\377\377\377" idk
r9             0x7ffce655ac30      140724172860464
// maybe useful
r10            0x54d               1357
r11            0x246               582
// desired colors to solve the challenge
r12            0x404020            4210720
// 0x7ffce655af80: "\001"
r13            0x7ffce655af80      140724172861312
r14            0x0                 0
r15            0x0                 0
rip            0x401413            0x401413 <main+367>
eflags         0x202               [ IF ]
cs             0x33                51
ss             0x2b                43
ds             0x0                 0
es             0x0                 0
fs             0x0                 0
gs             0x0                 0
fs_base        0x799fd4a57540      133727374374208
gs_base        0x0                 0
```


##### The needed format to win

```text
\033[38;2;035;151;093mc\033[0m
\033[38;2;016;074;065mI\033[0m
\033[38;2;184;116;152mM\033[0m
\033[38;2;016;231;151mG\033[0m
```

Reversing
```c
// r13 -> width * hight
// r14 -> input converted to colored format
//r12 -> desired output to win
// bl  -> win flag
   0x0000000000401413 <+367>:   mov    r13d,DWORD PTR [rsp+0x8]
   0x0000000000401418 <+372>:   mov    r14,QWORD PTR [rsp+0x10]
   // check if the total size is 0x4
   0x000000000040141d <+377>:   cmp    r13d,0x4
   // win_flag = 1
   0x0000000000401421 <+381>:   sete   bl
   0x0000000000401424 <+384>:   xor    ebp,ebp
   0x0000000000401426 <+386>:   xor    r15d,r15d
   // compare some counter to 0x4
   0x0000000000401429 <+389>:   cmp    ebp,0x4
   0x000000000040142c <+392>:   je     0x40146c <main+456>
   // compare counter with total size 
   0x000000000040142e <+394>:   cmp    r13d,ebp
   0x0000000000401431 <+397>:   jbe    0x40146c <main+456>
   // index setup for the target row (every row is 24 bytes)
   0x0000000000401433 <+399>:   imul   rdi,rbp,0x18

   0x0000000000401437 <+403>:   mov    al,BYTE PTR [r14+rdi*1+0x13]
   // compare the char in input with char in desired output
   0x000000000040143c <+408>:   cmp    al,BYTE PTR [r12+0x13]
   // set the lose flag to zero if the chars match
   0x0000000000401441 <+413>:   cmovne ebx,r15d
   
   // bytes that bypass the memcmp call (bad chars)
   0x0000000000401445 <+417>:   cmp    al,0x20
   0x0000000000401447 <+419>:   je     0x401463 <main+447>
   
   0x0000000000401449 <+421>:   cmp    al,0xa
   0x000000000040144b <+423>:   je     0x401463 <main+447>
   
   // call memcmp(my_row, desired_output, 0x18)
   0x000000000040144d <+425>:   add    rdi,r14
   0x0000000000401450 <+428>:   mov    edx,0x18
   0x0000000000401455 <+433>:   mov    rsi,r12
   0x0000000000401458 <+436>:   call   0x4011e0 <memcmp@plt>
   // set lose flag to zero if they match
   0x000000000040145d <+441>:   test   eax,eax
   0x000000000040145f <+443>:   cmovne ebx,r15d
   
   0x0000000000401463 <+447>:   inc    rbp
   0x0000000000401466 <+450>:   add    r12,0x18
   0x000000000040146a <+454>:   jmp    0x401429 <main+389>
   
   // if win_flag == 1{ win()}
   0x000000000040146c <+456>:   test   ebx,ebx
   0x000000000040146e <+458>:   je     0x401477 <main+467>
   0x0000000000401470 <+460>:   xor    eax,eax
   0x0000000000401472 <+462>:   call   0x401586 <win>
```

lets convert the desired output to the raw input we need to use
```c
// structure
\033[38;2;%03d;%03d;%03dm%c\033[0m
// our first 3 bytes is converted to decimal
// last one is a char

// desired 
\033[38;2;035;151;093mc\033[0m
\033[38;2;016;074;065mI\033[0m
\033[38;2;184;116;152mM\033[0m
\033[38;2;016;231;151mG\033[0m


// Conversion
035;151;093 | 'c' -> "\x23\x97\x5Dc"
016;074;065 | 'I' -> "\x10\x4A\x41I"
184;116;152 | 'M' -> "\xB8\x74\x98M"
016;231;151 | 'G' -> "\x10\xE7\x97G"
```

### My Decompilation
```c

// try to read from file
CIMG cimg = {0};

if ( cimg.magic_number == '\x63\x49\x4d\x47' && cimg.version == 0x0002 ){

	int total_size = cimg.width * cimg.hight ;
	p_data = malloc(total_size * 4);
	
	for (; p_data; p_data+=0x3)	{
		if (!is_ascii(*p_data)){
			GOTO ERROR
		}
	}
	// rsi -> buffer
	// rdi -> HEADER
	// r12 -> some data
	// rbx -> zero val
	char *desired_output = "\033[38;2;035;151;093mc\033[0m \
\033[38;2;016;074;065mI\033[0m \
\033[38;2;184;116;152mM\033[0m \
\033[38;2;016;231;151mG\033[0m"
	char *converted_format_input = NULL;
	display(p_data, converted_format_input, 0, desired_output);
	bool win_flag = 0
	if (total_size == 0x4){
	
		win_flag = 1;
		BYTE *p_row = 0;
		
		for (int i = 0; i < total_size, i != 4; i++){
		
			// place where the char exist in the format
			index_of_char = i * 0x18 + 0x13;
			
			if (
			converted_format_input[index_of_char] == *(desired_output+0x13)
			)
			{
				p_row = converted_format_input + (i * 0x18)
				if (!memcmp(p_row, desired_output, 0x18) == 0){
					win_flag = 0;
				}
				
				desired_output+= 0x18;
			}
			else {
				win_flag = 0;
			}
		}
	}
	else{
		// no flag
		exit()
	}
	
	if ( win_flag){
		win();
	} 
}
```



### Solution

```python
import struct

# hit condition 0x4
width = 0x2
hight = 0x2

# desired output
signature = b"\x23\x97\x5Dc\x10\x4A\x41I\xB8\x74\x98M\x10\xE7\x97G"
  
  
# care about the sizes
s = b"\x63\x49\x4d\x47" + struct.pack('<H', 2) +struct.pack('<B', width) + struct.pack('<B', hight) + signature

command = f"echo -ne '{repr(s)[2:-1]}' | /challenge/cimg"
print(command)
```
