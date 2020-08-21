MDX has three different modes, each specified by an argument:

- Interactive Mode (default mode)
- Disassembler Mode (-d)
- Headless Mode (-hl)

### Interactive Mode

The default Mode will open up the CLI, which gives you insight into the internal memory of the simulated microcontroller. It also gives you the opportunity to step through the disassembled hex-file. It is possible to specify up to four hex-files and then quickly switch between them.

**Interactive Mode**:
```console
You@Terminal:~$ mdx file.hex
```
Now you are able to step through the code of 'file.hex'.

### Disassembler Mode

The built-in disassembler of MDX can be used to disassemble single hex-files. This might be useful when reversing hex-dumps of AVR microcontrollers or when you just lost the source to your hex-file.

**Disassembler Mode**:
```console
You@Terminal:~$ mdx -d file.hex
```
This will disassemble 'file.hex'. The result will be printed to stdout.

### Headless Mode

This mode will step through the specified file without showing you the internals or the steps in-between. After detecting EOF (or max. 5 seconds runtime) MDX will terminate and print the latest internal memory-data in form of a json-file to stdout. This might be useful when fuzzing AVR programs or when you just need a quick result.

**Headless Mode**:
```console
You@Terminal:~$ mdx -hl file.hex
```
And soon you will see the result of the program in json-format. It might be useful (when using headless mode) to avoid endless loops like...

```assembly
end:
rjmp end
```
...so that MDX terminates in under 5 seconds.