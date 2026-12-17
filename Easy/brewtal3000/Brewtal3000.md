# Brewtal3000

**Category:** Reverse Engineering  
**Format:** ELF 64-bit  
**Architecture:** x86-64  
**Flag:** `spoye{br3w1ng_my_f1rst_br34kp01nt}`  
**Easter eggs to find:** 3

**Intended Tool:** GNU Debugger (gdb)

## Solution
Open the binary with GDB:
```
gdb ./brewtal3000
```
Initial run to observe:
```
run


          ( (
           ) )
        .-------.
        |       |]
        |       |]     B R E W T A L   3 0 0 0
         `-----'       Maintenance Terminal

[3 attempt(s) left] Enter maintenance PIN: 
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
Enter a random PIN:
```
[3 attempt(s) left] Enter maintenance PIN: 1234 
```
Now the run should break at strcmp, and we can inspect the first function argument:
```
x/s $rdi
0x7fffffffdbb0:	"1234"
```
And the second argument that the first one is compared against:
```
x/s $rsi
0x4023df:	"tea"
```
Interesting we can try to pass the second function argument that is being compared to as the PIN:
```
[3 attempt(s) left] Enter maintenance PIN: tea
HTTP 418: I'm a teapot. I refuse to brew this.
```
Okay, that is not the intended PIN but the first Easter egg.

If we go back to the part before putting "tea" as the pin, and continue the run:
```
continue
```
And we check the argument that is our input being compared to, we find something interesting:
```
x/s $rsi
0x7fffffffdbf0:	"d0ubl3_sh0t"
```
Ahaa, there is another strcmp call comparing our input against a different string, which turns out to be d0ubl3_sh0t.
```
[3 attempt(s) left] Enter maintenance PIN: d0ubl3_sh0t

  *** MAINTENANCE MODE UNLOCKED ***
  The machine hums happily and dispenses a tiny paper scroll:

      spoye{br3w1ng_my_f1rst_br34kp01nt}
```
That is the flag done:

### spoye{br3w1ng_my_f1rst_br34kp01nt}

### Now onto the 2nd easter egg:
Let's look at the `main` function:
```
disassemble main
```
We can see another comparison, this time checking the command-line arguments rather than the PIN:
```
   0x0000000000401402 <+49>:	cmp    DWORD PTR [rbp-0x64],0x1
   0x0000000000401406 <+53>:	jle    0x401442 <main+113>
   0x0000000000401408 <+55>:	mov    rax,QWORD PTR [rbp-0x70]
   0x000000000040140c <+59>:	add    rax,0x8
   0x0000000000401410 <+63>:	mov    rax,QWORD PTR [rax]
   0x0000000000401413 <+66>:	lea    rdx,[rip+0xea1]        # 0x4022bb
   0x000000000040141a <+73>:	mov    rsi,rdx
   0x000000000040141d <+76>:	mov    rdi,rax
   0x0000000000401420 <+79>:	call   0x4010d0
   0x0000000000401425 <+84>:	test   eax,eax
   0x0000000000401427 <+86>:	jne    0x401442 <main+113>

```
It checks that `argc` is greater than 1, then loads `argv[1]` into `rdi` and the address `0x4022bb` into `rsi`, which are the two arguments for the `strcmp` call. So our first argument is being compared against a hidden string at `0x4022bb`.

Let's check what string it is comparing the argument against:
```
x/s 0x4022bb
0x4022bb:	"--version"
```
So now run the binary with the `--version` argument:
```
run --version

BREWTAL 3000 firmware v1.0 - made with love and too much caffeine
[Inferior 1 (process 37543) exited normally]
```
With that, we found the 2nd easter egg:
**Running the binary with `--version` as an argument, prints the firmware version.**

### Lastly, onto the 3rd and final easter egg.
Let's list all the functions and look for something interesting that is not normally called:
```
info functions
```
if we scroll down, we find an interesting function:
```
0x0000000000401303  secret_menu
```
Start the program and try to manually call the function to see what happens:
```
start
```
```
call ((void(*)())0x401303)()

  +--------------------------------------------------+
  |            ~ THE SECRET DECAF MENU ~             |
  +--------------------------------------------------+
  |  1) Double espresso ................ (sold out)   |
  |  2) Triple espresso ................ (sold out)   |
  |  3) Cup of segmentation fault ...... (served hot) |
  |  4) Bug-free latte ................. (not in      |
  |                          stock since 1970)        |
  +--------------------------------------------------+
  You called a function that nobody calls. That's the
  GDB spirit. (No flag here - go back and finish the job!)
```
And that is the 3rd and final easter egg found.
Now all that is left to do is to go and drink some well deserved coffee.