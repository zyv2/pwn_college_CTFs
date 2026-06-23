

### **Reversing The Main**

```c
Dump of assembler code for function main:
   0x0000000000401264 <+0>:     endbr64
   0x0000000000401268 <+4>:     push   r12
   0x000000000040126a <+6>:     mov    r8d,edi
   0x000000000040126d <+9>:     mov    ecx,0xe
   0x0000000000401272 <+14>:    push   rbp
   0x0000000000401273 <+15>:    push   rbx
   0x0000000000401274 <+16>:    sub    rsp,0x20
   0x0000000000401278 <+20>:    mov    rax,QWORD PTR fs:0x28
   0x0000000000401281 <+29>:    mov    QWORD PTR [rsp+0x18],rax
   0x0000000000401286 <+34>:    xor    eax,eax
   0x0000000000401288 <+36>:    lea    rdi,[rsp+0xa]
   0x000000000040128d <+41>:    dec    r8d
   0x0000000000401290 <+44>:    lea    rbp,[rsp+0xa]
   0x0000000000401295 <+49>:    rep stos BYTE PTR es:[rdi],al
   0x0000000000401297 <+51>:    jle    0x4012e8 <main+132>
   0x0000000000401299 <+53>:    mov    r12,QWORD PTR [rsi+0x8]
   0x000000000040129d <+57>:    or     rcx,0xffffffffffffffff
   0x00000000004012a1 <+61>:    lea    rsi,[rip+0xe48]        # 0x4020f0
   0x00000000004012a8 <+68>:    mov    rdi,r12
   0x00000000004012ab <+71>:    repnz scas al,BYTE PTR es:[rdi]
   0x00000000004012ad <+73>:    not    rcx
   0x00000000004012b0 <+76>:    lea    rdi,[r12+rcx*1-0x6]
   0x00000000004012b5 <+81>:    call   0x4011b0 <strcmp@plt>
   
   0x00000000004012ba <+86>:    test   eax,eax
   0x00000000004012bc <+88>:    je     0x4012d3 <main+111>
   0x00000000004012be <+90>:    lea    rsi,[rip+0xe31]        # 0x4020f6
   0x00000000004012c5 <+97>:    mov    edi,0x1
   0x00000000004012ca <+102>:   xor    eax,eax
   0x00000000004012cc <+104>:   call   0x4011d0 <__printf_chk@plt>
   
   0x00000000004012d1 <+109>:   jmp    0x40132a <main+198>
   0x00000000004012d3 <+111>:   xor    esi,esi
   0x00000000004012d5 <+113>:   mov    rdi,r12
   0x00000000004012d8 <+116>:   xor    eax,eax
   0x00000000004012da <+118>:   call   0x4011f0 <open@plt>
   
   0x00000000004012df <+123>:   xor    esi,esi
   0x00000000004012e1 <+125>:   mov    edi,eax
   0x00000000004012e3 <+127>:   call   0x401170 <dup2@plt>
   
   0x00000000004012e8 <+132>:   or     r8d,0xffffffff
   0x00000000004012ec <+136>:   xor    edi,edi
   0x00000000004012ee <+138>:   lea    rcx,[rip+0xe20]        # 0x402115
   0x00000000004012f5 <+145>:   mov    rsi,rbp
   0x00000000004012f8 <+148>:   mov    edx,0xe
   0x00000000004012fd <+153>:   call   0x40163b <read_exact>
   
   
   // check header[magic_number]
   0x0000000000401302 <+158>:   cmp    BYTE PTR [rsp+0xa],0x63
   0x0000000000401307 <+163>:   jne    0x40131e <main+186>
   0x0000000000401309 <+165>:   cmp    BYTE PTR [rsp+0xb],0x49
   0x000000000040130e <+170>:   jne    0x40131e <main+186>
   0x0000000000401310 <+172>:   cmp    BYTE PTR [rsp+0xc],0x4d
   0x0000000000401315 <+177>:   jne    0x40131e <main+186>
   0x0000000000401317 <+179>:   cmp    BYTE PTR [rsp+0xd],0x47
   0x000000000040131c <+184>:   je     0x401332 <main+206>
   
   // print error
   0x000000000040131e <+186>:   lea    rdi,[rip+0xe0e]        # 0x402133
   0x0000000000401325 <+193>:   call   0x401140 <puts@plt>
   0x000000000040132a <+198>:   or     edi,0xffffffff
   0x000000000040132d <+201>:   call   0x401200 <exit@plt>
   
   // check version
   0x0000000000401332 <+206>:   cmp    DWORD PTR [rsp+0xe],0x2
   0x0000000000401337 <+211>:   lea    rdi,[rip+0xe12]        # 0x402150
   0x000000000040133e <+218>:   jne    0x401325 <main+193>
   
   // check width
   0x0000000000401340 <+220>:   cmp    WORD PTR [rsp+0x12],0x3b
   0x0000000000401346 <+226>:   lea    rdi,[rip+0xe1f]        # 0x40216c
   0x000000000040134d <+233>:   jne    0x401325 <main+193>
   
   // check hight
   0x000000000040134f <+235>:   cmp    DWORD PTR [rsp+0x14],0x18
   0x0000000000401354 <+240>:   lea    rdi,[rip+0xe29]        # 0x402184
   0x000000000040135b <+247>:   jne    0x401325 <main+193>
   
   // hardcored size not based on the width and hight
   0x000000000040135d <+249>:   mov    edi,0x1620
   0x0000000000401362 <+254>:   call   0x4011c0 <malloc@plt>
   
   // malloc error check
   0x0000000000401367 <+259>:   lea    rdi,[rip+0xe2f]        # 0x40219d
   0x000000000040136e <+266>:   mov    rbx,rax
   0x0000000000401371 <+269>:   test   rax,rax
   0x0000000000401374 <+272>:   je     0x401325 <main+193>
   
   // size of data is hardcoded to 0x1620
   0x0000000000401376 <+274>:   mov    edx,0x1620
   0x000000000040137b <+279>:   mov    rsi,rax
   0x000000000040137e <+282>:   or     r8d,0xffffffff
   0x0000000000401382 <+286>:   xor    edi,edi
   0x0000000000401384 <+288>:   lea    rcx,[rip+0xe47]        # 0x4021d2
   0x000000000040138b <+295>:   call   0x40163b <read_exact>
   
   0x0000000000401390 <+300>:   movzx  edx,WORD PTR [rsp+0x12]
   0x0000000000401395 <+305>:   imul   edx,DWORD PTR [rsp+0x14]
   0x000000000040139a <+310>:   xor    eax,eax
   0x000000000040139c <+312>:   cmp    edx,eax
   0x000000000040139e <+314>:   jbe    0x4013d0 <main+364>
   0x00000000004013a0 <+316>:   movzx  ecx,BYTE PTR [rbx+rax*4+0x3]
   0x00000000004013a5 <+321>:   inc    rax
   0x00000000004013a8 <+324>:   lea    esi,[rcx-0x20]
   0x00000000004013ab <+327>:   cmp    sil,0x5e
   0x00000000004013af <+331>:   jbe    0x40139c <main+312>
   
   // print ERROR
   0x00000000004013b1 <+333>:   mov    rdi,QWORD PTR [rip+0x2c88]        # 0x404040 <stderr@@GLIBC_2.2.5>
   0x00000000004013b8 <+340>:   lea    rdx,[rip+0xe2f]        # 0x4021ee
   0x00000000004013bf <+347>:   mov    esi,0x1
   0x00000000004013c4 <+352>:   xor    eax,eax
   0x00000000004013c6 <+354>:   call   0x401210 <__fprintf_chk@plt>
   0x00000000004013cb <+359>:   jmp    0x40132a <main+198>
   // display pixels  
   0x00000000004013d0 <+364>:   mov    rsi,rbx
   0x00000000004013d3 <+367>:   mov    rdi,rbp
   0x00000000004013d6 <+370>:   call   0x40168b <display>
   
   // load width
   0x00000000004013db <+375>:   movzx  ecx,WORD PTR [rsp+0x12]
   // eax is the index to the data array
   0x00000000004013e0 <+380>:   xor    eax,eax
   0x00000000004013e2 <+382>:   xor    esi,esi
   // load hight and multiply by width
   0x00000000004013e4 <+384>:   imul   ecx,DWORD PTR [rsp+0x14]
   // some flag
   0x00000000004013e9 <+389>:   mov    edx,0x1
   ->0x00000000004013ee <+394>:   cmp    ecx,eax
   0x00000000004013f0 <+396>:   jbe    0x401410 <main+428>
   
   0x00000000004013f2 <+398>:   cmp    BYTE PTR [rbx+rax*4],0x8c
   0x00000000004013f6 <+402>:   jne    0x401409 <main+421>
   
   0x00000000004013f8 <+404>:   cmp    BYTE PTR [rbx+rax*4+0x1],0x1d
   0x00000000004013fd <+409>:   jne    0x401409 <main+421>
   0x00000000004013ff <+411>:   cmp    BYTE PTR [rbx+rax*4+0x2],0x40
   0x0000000000401404 <+416>:   cmovne edx,esi
   0x0000000000401407 <+419>:   jmp    0x40140b <main+423>
   
   // zero the flag
   0x0000000000401409 <+421>:   xor    edx,edx
   0x000000000040140b <+423>:   inc    rax
   0x000000000040140e <+426>:   jmp    0x4013ee <main+394>
   
   0x0000000000401410 <+428>:   xor    eax,eax
   0x0000000000401412 <+430>:   xor    esi,esi
   0x0000000000401414 <+432>:   cmp    ecx,eax
   0x0000000000401416 <+434>:   jbe    0x401426 <main+450>
   // fourth byte in the first row must be 0x20
   0x0000000000401418 <+436>:   cmp    BYTE PTR [rbx+rax*4+0x3],0x20
   0x000000000040141d <+441>:   je     0x401421 <main+445>
   
   0x000000000040141f <+443>:   inc    esi
   0x0000000000401421 <+445>:   inc    rax
   0x0000000000401424 <+448>:   jmp    0x401414 <main+432>
   // there must be 0x588 bytes that are not equal to 0x20
   0x0000000000401426 <+450>:   cmp    esi,0x588
   
   0x000000000040142c <+456>:   jne    0x40143a <main+470>
   // check the flag
   0x000000000040142e <+458>:   and    dl,0x1
   0x0000000000401431 <+461>:   je     0x40143a <main+470>
   // WIN
   0x0000000000401433 <+463>:   xor    eax,eax
   0x0000000000401435 <+465>:   call   0x401546 <win>
   0x000000000040143a <+470>:   mov    rax,QWORD PTR [rsp+0x18]
   0x000000000040143f <+475>:   xor    rax,QWORD PTR fs:0x28
   0x0000000000401448 <+484>:   je     0x40144f <main+491>

   0x000000000040144a <+486>:   call   0x401160 <__stack_chk_fail@plt>
   0x000000000040144f <+491>:   add    rsp,0x20
   0x0000000000401453 <+495>:   xor    eax,eax
   0x0000000000401455 <+497>:   pop    rbx
   0x0000000000401456 <+498>:   pop    rbp
   0x0000000000401457 <+499>:   pop    r12
   0x0000000000401459 <+501>:   ret
```

### My Decompilation


```c


first check 
if (header[magic_number] == "\x63\x49\x4d\x47")
	pass
	

if (header[version] == 0x00000002)
	pass


if (header[width] == 0x003b && header[hight] == 0x00000018)
	pass

// 0x3b * 0x18 * 4 = 0x1620
BYTE *data = malloc(width * hight * sizeof(int))   

   // that last byte of every row (fourth byte) must be a valid ascii
   max_size = width * hight * sizeof(int)
   for (int i = 3; i 
	   else{
		   FLAG = 0x0;
		   CONTINUE
	   }
	   i++;
   
   }
   
   special_counter = 0;
   while (i < max_size/4){
	   if(data[i+3] != 0x20){
		   special_counter++;
	   }
	   i++;
   }
   
   if (special_counter == 0x588 && flag == 0x1){
	   WIN()
   }< max_size; i+=3)
	   if ( is_ascii(data[i]) )
		   pass
		else { GOTO FAILED_CHECK}
   // check the first 3 bytes of every row for the signature
   FLAG = 0x1
   while (i < max_size/4){
   
	   if(data[i] == 0x8c && data[i+1] == 0x1d && data[i+2] == 0x40){
		   pass
	   }
   else{
	   GOTO FAILED
   }
```


### my solution
```python
  

import struct  

width = 0x3b

hight = 0x18

## last byte need to be ascii but not 0x20
fill = b'\x8c\x1d\x40\x41' * ((width * hight))

s = b"\x63\x49\x4d\x47" + struct.pack('<L', 2) +struct.pack('<H', width) + struct.pack('<L', hight) + fill
command = f"echo -ne '{repr(s)[2:-1]}' | /challenge/cimg"
print(command)
```
Note: Check the size of each member of the struct 
```c
// width is two bytes
0x0000000000401340 <+220>:   cmp    WORD PTR [rsp+0x12],0x3b
// hight is 4 bytes
0x000000000040134f <+235>:   cmp    DWORD PTR [rsp+0x14],0x18
```








