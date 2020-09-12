In this chapter we are going to talk about all the commands available in MDX. This page will be updated regularly whenever a new command is available. On the bottom of this page you will find a short cheatsheet.

# Setting Breakpoints (break)

Quite trivial, but for the sake of completeness: We can set a breakpoint with the 'break' command. For example, let us set a breakpoint at line 38:

```console
>>> break 38
```
A red marker [b+] should appear at line 38. If not contact me ;)

# Removing Breakpoints (unbreak)

We've just set a breakpoint at line 38 but sadly that is not our desired line. So let's remove this breakpoint:

```console
>>> unbreak 38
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

# Jumping on Breakpoints

Now, let us assume, we just set a breakpoint at line 38:

```assembly
36 [->] push XH
37      push XL
38 [b+] rcall calc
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

# Next EEPROM Cell (en)

[In progress..] 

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
| en            | none          | Scroll to next EEPROM Cell  |
| ep            | none          | Scroll to prev. EEPROM Cell |
| xd            | address       | Examine Data Memory         |
| xe            | address       | Examine EEPROM Memory       |
| xec           | start end     | EEP. Mem. as char literal   |
| xdc           | start end     | Data Mem. as char literal   |
| xdb           | address       | Data Mem. as Bitfield       |
| leep          | file.eep.hex  | Load .eep.hex into MCU      |
| cycles        | none          | Show current Cycles         |
| clock         | none          | Show Clock Frequency        |
| time          | none          | Show elapsed Time           |
| q             | none          | Back to File Selector       |
| q + q         | none          | Quit                        |
| ?             | none          | Show Help (in progress)     |
