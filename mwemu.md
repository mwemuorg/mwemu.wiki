
## What is mwemu

It's not just an x86 emulator; it also emulates Windows and Linux internals.

It essentially simulates a process address space, including the typical components found in a system process. For Windows, this includes loaded DLLs and structures like PEB, TEB, LDR linked lists, heap, and more. Programs can access these structures and DLL exports as well.

I used it for malware analysis, and it allowed me to make significant progress. It's not perfect and sometimes requires careful preparation of the emulation context, but it was extremely useful for emulating custom cryptography.


## Why rust?

Is the unique language that provides speed and safety at same time, with an awesome strict compiler that avoid runtime problems.

## Whays of using mwemu

1. commandline: ie: cargo run --release -- -f sample.bin -6 -vv -c 100 -h -reg rax,rbx
2. rust module:  develop a rust app using the libmwemu from crates.io or from git
3. python module: make a python emulation script using pymwemu form pypi.org or from git

The versions on pipy and crates.io are older but more tested.


## File formats supported

- pe32
- pe64
- shellcode32 (no format direct raw code)
- shellcode64 (no format direct raw code)
- elf64





