# Clawtastrophe

**Category:** Reverse Engineering  
**Format:** ELF 64-bit  
**Architecture:** x86-64  
**Flag:** `spoye{th3_cl4w_n3v3r_w0rk3d_4nyw4y}`  
**Easter eggs to find:** 3

**Intended Tool:** GNU Debugger (gdb)

## Solution
Open the binary with GDB:
```
gdb ./clawtastrophe
```
Initial run to observe:
```
run
   ___________________________
  |  C L A W T A S T R O P H E |
  |   ___    ___    ___       |
  |  |   |  |   |  |   |      |
  |  | ? |  | ? |  | ? |      |
  |  |___|  |___|  |___|      |
  |___________________________|

[ tokens: 5 ]
 [1] Play the claw (1 token)
 [2] Buy the GOLDEN PRIZE (1,000,000 tokens)
 [3] Quit
```
Let's try all the options:
```
> 1
The claw misses by 3 centimetres and looks embarrassed.
```
```
> 2
The attendant laughs. Not enough tokens. Not even close.
```
```
> AAAAAAAAAAAAAA
The machine doesn't understand that.
```
Now, let's list all the functions of this binary, to see what we are working with:
```
info functions
```
We find some points of interest to investigate further
```
0x0000000000401294  play_claw
0x0000000000401335  main
```
Since our objective is to buy the prize, let's look at that function first:
```
disassemble buy_prize

   0x00000000004012f6 <+0>:	endbr64 
   0x00000000004012fa <+4>:	push   rbp
   0x00000000004012fb <+5>:	mov    rbp,rsp
   0x00000000004012fe <+8>:	mov    eax,DWORD PTR [rip+0x2d0c]        # 0x404010 <tokens>
   0x0000000000401304 <+14>:	cmp    eax,0xf423f
   0x0000000000401309 <+19>:	jle    0x401323 <buy_prize+45>
   0x000000000040130b <+21>:	mov    eax,DWORD PTR [rip+0x2cff]        # 0x404010 <tokens>
   0x0000000000401311 <+27>:	sub    eax,0xf4240
   0x0000000000401316 <+32>:	mov    DWORD PTR [rip+0x2cf4],eax        # 0x404010 <tokens>
   0x000000000040131c <+38>:	call   0x4011f6 <print_flag>
   0x0000000000401321 <+43>:	jmp    0x401332 <buy_prize+60>
   0x0000000000401323 <+45>:	lea    rax,[rip+0xeee]        # 0x402218
   0x000000000040132a <+52>:	mov    rdi,rax
   0x000000000040132d <+55>:	call   0x4010a0
   0x0000000000401332 <+60>:	nop
   0x0000000000401333 <+61>:	pop    rbp
   0x0000000000401334 <+62>:	ret    
```
From that we see that `tokens` is a global variable stored at `0x404010`, so we can directly modify its value.  
Start the program and modify the value:
```
start

set {int}0x404010 = 1000000
```
Now if we check the value of the variable `tokens` we should see 1000000:
```
x/dw 0x404010
0x404010 <tokens>:	1000000
```
Nice, now continue the run and try to buy the prize:
```
continue

   ___________________________
  |  C L A W T A S T R O P H E |
  |   ___    ___    ___       |
  |  |   |  |   |  |   |      |
  |  | ? |  | ? |  | ? |      |
  |  |___|  |___|  |___|      |
  |___________________________|

[ tokens: 1000000 ]
 [1] Play the claw (1 token)
 [2] Buy the GOLDEN PRIZE (1,000,000 tokens)
 [3] Quit
> 2

  *** THE GOLDEN PRIZE DROPS! ***
  Inside the little capsule there is a tiny paper scroll:

      spoye{th3_cl4w_n3v3r_w0rk3d_4nyw4y}
```
That is the flag done:
#### spoye{th3_cl4w_n3v3r_w0rk3d_4nyw4y}

### Easter eggs
We got the flag but there still are 3 more easter eggs to find, so let's look at that.  
Maybe there is some secret string we can input when it asks us for the choice 1/2/3.  

Let's look at what is our input being compared to.  
Make first break at main:
```
b main
```
Run the binary, and make second break at `strcmp`:
```
run 

b strcmp
```
Continue the run, input something into the prompt and wait for the first break at `strcmp`:
```
continue

> 1

Breakpoint 2, __strcmp_avx2 () at ../sysdeps/x86_64/multiarch/strcmp-avx2.S:83
```
Now, look at what is our input being compared to:
```
x/s $rsi
0x402444:	"konami"
```
Interesting, we'll come back to that string later, now continue the run again to see if there are any more comparisons being done:
```
continue
```
We see that it stopped us at another comparison, so look at what it is comparing to:
```
x/s $rsi
0x4024bc:	"42"
```
Good, now if we continue again we see that there is no more comparing being done, so let's try those values we found as the input:
```
> konami
UP UP DOWN DOWN LEFT RIGHT LEFT RIGHT B A
+30 lives! ...just kidding. This isn't that kind of arcade.
```
*(the Konami code)*  
```
> 42
The claw is 42% broken. The other 58% is also broken.
```
*(The Hitchhiker's Guide to the Galaxy)*  
That is 2 of 3 easter eggs found onto the last.
Look at the disassembly of the main function:
```
disassemble main
```
We find that there is another compare being performed, not against our input but our tokens:
```
   0x00000000004013fd <+200>:	call   0x4010b0
   0x0000000000401402 <+205>:	mov    eax,DWORD PTR [rip+0x2c08]        # 0x404010 <tokens>
   0x0000000000401408 <+211>:	cmp    eax,0x539
   0x000000000040140d <+216>:	jne    0x40141e <main+233>
   0x000000000040140f <+218>:	lea    rax,[rip+0xf3a]        # 0x402350
   0x0000000000401416 <+225>:	mov    rdi,rax
```
It is comparing our tokens to a hex constant of `0x539` that translated to decimals is **1337**, classic.  
So, let's give ourselfs those tokens the same way we got the milion for the prize:
```
start

set {int}0x404010 = 1337

continue
```
```
[ tokens: 1337 ]
*** 1337 tokens! Respect. You are officially elite. (Now aim higher.) ***
```
*(leetspeak)*  
With that we found the last easter egg, and our job here is done.