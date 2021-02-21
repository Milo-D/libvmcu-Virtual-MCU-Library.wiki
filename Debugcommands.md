**Note: This Wiki page needs an update**

In this chapter we are going to talk about all the commands available in MDX. This page will be updated regularly whenever a new command is available. Below you will find a short Cheatsheet and then a detailed explanation of each command.

# Cheatsheet

| Table Commands| Arguments     | Description                 |
| ------------- |:-------------:|:----------------------------|
| break         | address       | Setting a Debug Breakpoint  |
| unbreak       | address       | Removing Debug Breakpoint   |
| def           | alias seq     | Defining 'seq' as 'alias'   |
| pn            | none          | Show next Table Page        |
| pp            | none          | Show previous Table Page    |
   
   
   
| Debug Commands| Arguments     | Description                 |
| ------------- |:-------------:|:----------------------------|
| n             | none          | Single Step forward         |
| b             | none          | Step backwards              |
| rn            | none          | Show next GPR Page          |
| rp            | none          | Show prev. GPR Page         |
| dn            | none          | Scroll to next Data Cell    |
| dp            | none          | Scroll to prev. Data Cell   |
| jb            | delay in ms   | Jump to next Breakpoint     |
| jc            | cycles        | Jump n Cycles forward       |
| en            | none          | Scroll to next EEPROM Cell  |
| ep            | none          | Scroll to prev. EEPROM Cell |
| xd            | address       | Examine Data Memory         |
| xe            | address       | Examine EEPROM Memory       |
| xec           | start end     | EEP. Mem. as char literal   |
| xdc           | start end     | Data Mem. as char literal   |
| xdb           | address       | Data Mem. as Bitfield       |
| xeb           | address       | EEP. Mem. as Bitfield       |
| leep          | file.eep.hex  | Load .eep.hex into MCU      |
| cycles        | none          | Show current Cycles         |
| clock         | none          | Show Clock Frequency        |
| time          | none          | Show elapsed Time           |
| cc            | addr comment  | Create comment in disasm.   |
| q             | none          | Back to File Selector       |
| q + q         | none          | Quit                        |
| ?             | none          | Show Help (in progress)     |

# Setting Breakpoints (break)

Quite trivial, but for the sake of completeness: We can set a breakpoint with the 'break' command. For example, let us set a breakpoint at address 0x0038:

```console
>>> break 0x0038
```
or simply

```console
>>> break 38
```

A red marker [b+] should appear at address 0x0038. If not contact me ;)

# Removing Breakpoints (unbreak)

We've just set a breakpoint at 0x0038 but sadly that is not our desired line. So let's remove this breakpoint:

```console
>>> unbreak 0x0038
```
This should remove our breakpoint.

# Redefining Code (def)

Since the disassembler won't recover details such as labelnames, register definitions, etc. we have to do this on our own. That's where the 'def' command comes into play. For example, we want to rename the register 'r16' into something more readable like 'tmp' in this code snippet:

```assembly
ldi r16, 0xff
mov r17, r16
```
We simply use the following command...

```console
>>> def tmp r16
```
...and we'll get:

```assembly
ldi tmp, 0xff
mov r17, tmp
```
(Note that this feature is currently disabled and will be activated again soon)

# Next page please (pn)

Sometimes our code is too big (especially in assembly) to fit on the screen. With the 'pn' command we can change pages and see the next x lines of our code:

```console
>>> pn
```

# Previous page (pp)

Analogous to the previous command, we can display the previous page by typing 'pp':

```console
>>> pp
```

# Single-Step forward (n)

Now the actual simulation begins. By typing 'n' we can take a single step forward:

```console
>>> n
```

# Single-Step backwards (b)

Did you ever stepped too far while debugging ? Then why aren't you just stepping back ? Let us take a step back by typing 'b':

```console
>>> b
```
Important: Back-Stepping will erase all external data (data that has not been produced by the code itself), such as EEPROM data from the 'leep' command.

# Next Register page (rn)

So we started to step through our disassembled hex-file. Until we stepped over this line of code:

```assembly
mov r16, r21
```
But wait. Where is our register 'r16' ? 'rn' should do the job. By typing 'rn' we are able to see the other registers:

```console
>>> rn
```

# Previous Register page (rp)

Analogous to 'rn' the 'rp' command will take us to the previous register page.

```console
>>> rp
```

# Next Data Cell (dn)

If you want to scroll through your data memory just use the 'dn' command.

```console
>>> dn
```

# Previous Data Cell (dp)

The counterpart of 'dn' is 'dp':

```console
>>> dp
```

# Jumping on Breakpoints (jb)

Now, again, let us assume, we just set a breakpoint at 0x0038:

```assembly
0x0036 [->] push XH
0x0037      push XL
0x0038 [b+] rcall calc
```
The 'jb <delay>' command speeds up the execution until the program counter reaches a breakpoint. We also have to specify a delay in milliseconds:

```console
>>> jb 100
```
If we want to jump instantly to our breakpoints, setting the delay equals to 0 will help:

```console
>>> jb 0
```
Important: 1ms <= delays <= 10ms are not recommended.

# Jumping n Cycles forward (jc)

Now imagine you've configured the EEPROM for a Write Access and now you are stuck in a waitloop and you have no line of code to set a breakpoint. That is why 'jc <n cycles>' exists. It allows us to jump independently from any breakpoint. It behaves like a breakpoint in the timeline of the Microcontroller.

Back to the EEPROM example: On the ATmega328(P) an atomic Erase/Write Access needs approx. 26,368 Cycles of the internal calibrated RC Oscillator in order to finish the operation. Now let us assume that we are simulating the ATmega328P with a clockspeed of 1MHz. The internal RC Oscillator is clocking with approx. 8MHz. That leads us to following calculation: 

(26,368 [RC cycles] / (8 [MHz] / 1 [MHz])) = 3296 [CPU cycles]. Therefore we can easily skip the Write Access time with this command:

```console
>>> jc 3296
```

# Next EEPROM Cell (en)

Analogous to the 'dn'/'dp' commands, we can scroll (towards high address) through the EEPROM with 'en':

```console
>>> en
```

# Previous EEPROM Cell (ep)

'ep' will show us lower addresses of the EEPROM:

```console
>>> ep
```

# Examine Data (xd)

But what happens if we are at (data)-address 0x0060 and we want to look at address 0x085f ? 

```assembly
0x005c      0xe0
0x005d      0x00
0x005e      0x00
0x005f      0x0f
0x0060      0x11
0x0061      0x00
0x0062      0x00
0x0063      0x00
0x0064      0x21
```
Scrolling from 0x0060 to 0x085f would take too much time. That's where we can use the examine commands. In
this case we need the 'xd' command:

```console
>>> xd 0x085f
```
Instead of writing '0x085f' we can write '85f' too...Anyway, this takes us to this region:

```assembly
0x085b      0x00
0x085c      0x00
0x085d      0x00
0x085e      0x01
0x085f      0xc1




```
Also the value of the specified address will be printed on the Outputpanel.

# Examine EEPROM (xe)

Same goes for the EEPROM. 'xe' will jump directly to the specified address and print out the value:

```console
>>> xe 0x0021
```

# Examine EEPROM as a char literal (xec)

The 'xec' command allows us to interpret (and print) the EEPROM value as a char literal. It accepts two arguments,
first is the start address, and second is the length. For example we could have something like this...

```assembly
0x000a      0x64
```
...and by using 'xec'...

```console
>>> xec 0x000a 1
```
... we will get something like this:

```console
(mdx) EEPROM[0x000a][1] ~> "d"
```

# Examine DATA as a char literal (xdc)

'xdc' behaves exactly the same as 'xec' except that it operates on the DATA memory:

```console
>>> xdc 0x0060 12
```
This will print a char literal from DATA address 0x0060 to 0x006b.

# Examine DATA as a Bitfield (xdb)

'xdb' prints a single byte in DATA space as its corresponding bitfield. This is especially helpful when dealing with SFRs like
EECR.

```console
>>> xdb 0x003c
```

```console
(mdx) 0x003c ~> 0000 0110
```

# Examine EEPROM as a Bitfield (xeb)

'xeb' prints the binary representation of the specified EEPROM byte.


```console
>>> xeb 0x0200
```

```console
(mdx) 0x0200 ~> 1111 1111
```

# Load .eep.hex into EEPROM (leep)

If we want to load an additional .eep.hex file into MDX, we can use the 'leep' command. The path to the .eep.hex file is required.

```console
>>> leep test/eeprom/load.eep.hex
```
This will load 'test/eeprom/load.eep.hex' into our EEPROM.

# Show current Cycles (cycles)

Simply prints out current cyclecount. No arguments required.

```console
>>> cycles
```

```console
(mdx) Cycles: 121
```
# Show Clock of MCU (clock)

'cycles' shows us the current clock of our microcontroller.

```console
>>> clock
```

```console
(mdx) Clock: 1.000.000 [Hz]
```

# Show elapsed time (time)

'time' prints the elapsed time based on clock and current cycle-count.

```console
>>> time
```

```console
(mdx) Elapsed Time: 82.000000 [μs]
```

# Create comment in disassembly (cc)

By default, MDX creates generic comments for each instruction when disassembling. If we want to replace some of these comments, we can easily create a new individual comment with 'cc [address] [comment]'

```assembly
0x0001 jmp L0       ; PC <- 0x34
```
```console
>>> cc 0x0001 reset_vector
```
```assembly
0x0001 jmp L0       ; reset_vector
```
Currently, it is not allowed to use whitespace in the comments. Any comment with whitespace will be ignored. This will change soon, until then, it is recommended to use underscores, etc.

# Back to File-Selector (q)

'q' takes us to the file-selector (MainWindow), where we can switch between debug sessions. When switching to another file, the current debugstate is saved and you can resume by switching back.

```console
>>> q
```

# Quit (q + q)

Pressing once again 'q' in the file-selector (MainWindow) will quit MDX.
