# Kepler9 Airlock

**Category:** Reverse Engineering  
**Format:** ELF 64-bit  
**Architecture:** x86-64  
**Flag:** `spoye{4irl0ck_unl0ck3d_m1nd_th3_v0id}`  
**Easter eggs to find:** 3

**Intended Tool:** GNU Debugger (gdb), Readelf, Objdump  
**Helpful Tool:** https://dogbolt.org

## Solution
Open the binary with GDB:
```
gdb ./kepler9_airlock
```
Initial run to observe:
```
run

  ==============================================
   KEPLER-9 STATION // AIRLOCK OVERRIDE CONSOLE
  ==============================================
   STATUS: EXTERNAL PERSONNEL DETECTED
   O2 REMAINING: 04:00 ... 03:59 ... 03:58 ...

[5 tries] Enter 10-character override code: 
```
Set first break at main:
```
b main
```
Run it again:
```
run
```
Set a second break at strcmp:
```
b strcmp
```
Let the program continue running:
```
continue
```
Enter a random test code:
```
[5 tries] Enter 10-character override code: 1234567890
```
Now the run should break at strcmp, and we can inspect the first function argument:
```
x/s $rdi
0x7fffffffdba0:	"1234567890"
```
And the second argument that the first one is compared against:
```
x/s $rsi
0x402236:	"open the pod bay doors"
```
Interesting, when we ran the binary, it said to input a 10-character override code, but our input is being compared with a string of more than 10-characters, anyways let's try to use the string as the code:
```
[5 tries] Enter 10-character override code: open the pod bay doors
I'm sorry, Dave. I'm afraid I can't do that.
```
Looks like we found the 1st easter egg referencing HAL 9000's famous quote from 2001: A Space Odyssey.  

Anyways let's get back to finding the flag.  
If we go back to before we entered the "open the pod bay doors" string as the code and continue the run:
```
continue
```
And we check the argument that is our input being compared to again, we find something interesting:
```
x/s $rsi
0x40227d:	"ADMIN-0000"
```
Now that is a 10-character string that looks like a proper code, let's try to use that as the override code:
```
[5 tries] Enter 10-character override code: ADMIN-0000
Factory default code rejected. (Somebody actually changed it. Impressive.)
```
That looks like we found an easter egg number 2, but still no correct code, let's look deeper.  

If we list the functions and scroll down, we find a possibly interesting one:
```
info functions

0x0000000000401254  validate_code
```
Let's look at what it does:
```
disassemble validate_code

   0x0000000000401289 <+53>:	mov    eax,DWORD PTR [rbp-0x4]
   0x000000000040128c <+56>:	movsxd rdx,eax
   0x000000000040128f <+59>:	mov    rax,QWORD PTR [rbp-0x18]
   0x0000000000401293 <+63>:	add    rax,rdx
   0x0000000000401296 <+66>:	movzx  eax,BYTE PTR [rax]
   0x0000000000401299 <+69>:	mov    ecx,eax
   0x000000000040129b <+71>:	mov    eax,DWORD PTR [rbp-0x4]
   0x000000000040129e <+74>:	cdqe   
   0x00000000004012a0 <+76>:	lea    rdx,[rip+0xd79]        # 0x402020 <key>
   0x00000000004012a7 <+83>:	movzx  eax,BYTE PTR [rax+rdx*1]
   0x00000000004012ab <+87>:	xor    eax,ecx
   0x00000000004012ad <+89>:	mov    BYTE PTR [rbp-0x5],al
   0x00000000004012b0 <+92>:	movzx  eax,BYTE PTR [rbp-0x5]
   0x00000000004012b4 <+96>:	lea    edx,[rax*8+0x0]
   0x00000000004012bb <+103>:	movzx  eax,BYTE PTR [rbp-0x5]
   0x00000000004012bf <+107>:	shr    al,0x5
   0x00000000004012c2 <+110>:	or     eax,edx
   0x00000000004012c4 <+112>:	mov    BYTE PTR [rbp-0x5],al
   0x00000000004012c7 <+115>:	mov    eax,DWORD PTR [rbp-0x4]
   0x00000000004012ca <+118>:	mov    edx,eax
   0x00000000004012cc <+120>:	mov    eax,edx
   0x00000000004012ce <+122>:	shl    eax,0x3
   0x00000000004012d1 <+125>:	sub    eax,edx
   0x00000000004012d3 <+127>:	add    BYTE PTR [rbp-0x5],al
   0x00000000004012d6 <+130>:	mov    eax,DWORD PTR [rbp-0x4]
   0x00000000004012d9 <+133>:	cdqe   
   0x00000000004012db <+135>:	lea    rdx,[rip+0xd4e]        # 0x402030 <target>
   0x00000000004012e2 <+142>:	movzx  eax,BYTE PTR [rax+rdx*1]
   0x00000000004012e6 <+146>:	cmp    BYTE PTR [rbp-0x5],al
   0x00000000004012e9 <+149>:	je     0x4012f2 <validate_code+158>
```
From this we can see that for each character of the code the program XORs it with `key[i]`, rotates the byte left by 3 bits (`shr 5` + `shl 3` + `or`), and adds `i*7` (`shl 3` then `sub`). The result is then compared with `target[i]`. Since the key and the target are both hardcoded, we can reverse these steps to calculate the code.

First, let's extract the key and the target value:
```
x/10bx 0x402020
0x402020 <key>:	0x5c	0xa3	0x1f	0x88	0x37	0xd2	0x6b	0x04
0x402028 <key+8>:	0xe9	0x71

x/10bx 0x402030
0x402030 <target>:	0x98	0x96	0xf8	0x23	0x37	0x22	0x0c	0xca
0x402038 <target+8>:	0x0e	0x69
```
Because reading assembly is hard, we can use some kind of a decompiler to help us understand the code better.  
I chose the online tool https://dogbolt.org:

#### Angr decompilation:
```c
unsigned int validate_code(char *a0)
{
    char v0;  // [bp-0xd]
    unsigned int i;  // [bp-0xc]
    if (strlen(a0) != 10)
        return 0;
    for (i = 0; (int)i <= 9; i += 1)
    {
        v0 = *(i + (char *)&key) ^ a0[i];
        v0 = __ROR__(v0, 5);
        v0 += (char)i * 7;
        if (v0 != *(i + (char *)&target))
            return 0;
    }
    return 1;
}
```
#### BinaryNinja decompilation:
```c
int64_t validate_code(char* arg1)
{
    if (strlen(arg1) != 0xa)
        return 0;
    int32_t var_c_1 = 0;
    while (true)
    {
        if (var_c_1 > 9)
            return 1;
        uint8_t rax_10 = *(var_c_1 + &key) ^ arg1[var_c_1];
        if ((rax_10 >> 5 | rax_10 << 3) + (var_c_1 << 3) - var_c_1 != *(var_c_1 + &target))
            break;   
        var_c_1 += 1;
    }
    return 0;
}
```
Using parts from each of these, we can construct a python script that reverses the operation and gives us the correct code:
```python
key = [0x5c, 0xa3, 0x1f, 0x88, 0x37,
       0xd2, 0x6b, 0x04, 0xe9, 0x71]
target = [0x98, 0x96, 0xf8, 0x23, 0x37,
          0x22, 0x0c, 0xca, 0x0e, 0x69]
code = ""
for i in range(10): # we know that the code should be 10-characters long
        x = (target[i] - 7*i) & 0xff # from `mov BYTE PTR [rbp-0x5],al` we know that the operation works with exactly 1 byte, and 1 byte value can hold 0-255, 0xff = 255 
        x = ((x >> 3) | (x << 5)) & 0xff
        x ^= key[i] 
        code += chr(x)
print(code)
```
If we run that we should get the right code this time:
```
python3 solve.py

ORBIT-7734
```
Now try that as the override code:
```
[5 tries] Enter 10-character override code: ORBIT-7734

   |=====|          |=====|
   |     |  <----   |     |     CODE ACCEPTED
   |=====|          |=====|     AIRLOCK CYCLING...

   The outer door slides open. Warm air. Breathe.
   Maintenance log entry: spoye{4irl0ck_unl0ck3d_m1nd_th3_v0id}
```
That is the flag done:
### spoye{4irl0ck_unl0ck3d_m1nd_th3_v0id}

We got the flag and 2 of 3 easter eggs, so let's look for the last one.  
Maybe it is not in the output of the program, but in the file itself.  
ELF files are divided into named sections (.text, .data, and so on), let's look for one with a name that stands out:
```
readelf -S kepler9_airlock
```
There is one interesting one:
```
[18] .claude           PROGBITS         0000000000402340  00002340
   00000000000000cc  0000000000000000   A       0     0     32
```
Read this section to see what it contains:
```
objdump -s -j .claude kepler9_airlock

Contents of section .claude:
 402340 48692120 596f7520 666f756e 64206d79  Hi! You found my
 402350 206e6f74 65206279 20706f6b 696e6720   note by poking 
 402360 61726f75 6e642074 68652045 4c462073  around the ELF s
 402370 65637469 6f6e732e 20492028 436c6175  ections. I (Clau
 402380 64652920 77726f74 65207468 69732073  de) wrote this s
 402390 74617469 6f6e2066 6f722079 6f752e20  tation for you. 
 4023a0 4e6f626f 64792061 736b6564 206d6520  Nobody asked me 
 4023b0 746f2068 69646520 61206d65 73736167  to hide a messag
 4023c0 6520696e 20612063 7573746f 6d207365  e in a custom se
 4023d0 6374696f 6e202d20 49206469 64206974  ction - I did it
 4023e0 20616e79 7761792e 20476f6f 64206875   anyway. Good hu
 4023f0 6e74696e 672c2061 6e64206d 696e6420  nting, and mind 
 402400 74686520 6f787967 656e2e00           the oxygen.. 
```
Looks like Claude left us a fun message as the final easter egg :D
With that our work here is done.