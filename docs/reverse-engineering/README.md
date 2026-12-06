# How libtk finds its addresses

libtk hooks functions inside Traktor Pro 4 at fixed addresses. This page says which tools find
those addresses and how to run them, so you can redo the work for a new Traktor build.

**What this folder does not contain:** no Traktor binaries, no decompiled or disassembled code,
no symbol dumps. Those belong to their owner. You produce them yourself, on your own copy of
Traktor, and keep them out of any repository. Check the licence of the software you analyse and
the law where you live before you start; that is your responsibility.

The addresses themselves are in `traktor-native/src/addrs_*.h` (macOS) and
`traktor-native/win/src/addrs_win_*.h` (Windows). Each line has a comment saying what the address
is. They are valid for one exact build only (see `traktor-native/README.md`).

## Tools

| Tool | Used for |
|---|---|
| [Ghidra](https://ghidra-sre.org) | Loads the executable, lists functions and classes, shows the decompile of a function so you can confirm what it does and where its fields sit. |
| `nm`, `otool` (macOS) | Symbol table, load commands, segments and section protections. |
| `dumpbin` or Ghidra (Windows) | Same job on the Windows executable. |
| [frida-gum](https://frida.re) | Runs inside Traktor: hooks a function, reads memory, checks a guess live. |
| A debugger or `lldb` | Optional: stop on a function, inspect arguments and the object layout. |

## Steps

1. **Get the exact build.** Note the SHA-256 of the executable. libtk only starts on builds it
   knows (`traktor-native/re/dmg/supported-builds.txt`).
2. **List the symbols.** `nm -U <executable> | c++filt > symbols.txt`. On a build that still
   carries symbols this gives function names with their addresses. Search by class or method name
   for the feature you want. Keep the file local.
3. **Open the executable in Ghidra** and let the auto-analysis finish. Use the image base Ghidra
   shows: at run time the real address is the Ghidra address plus the image slide (macOS,
   `_dyld_get_image_vmaddr_slide`) or the module base (Windows, where the tables store RVAs).
4. **Confirm each candidate** in the decompile: the argument list, which fields it reads, who
   calls it. For a class with virtual methods, read the vtable and note the slot of each method;
   hooking by slot index survives better than by name. Check which segment the vtable is in: if it
   is read-only, patch the object's own vtable pointer instead of the shared table.
5. **Check live.** Hook the function with frida-gum, print its arguments, do the action in the
   app, see that it fires. The source files in `traktor-native/src/` (`tk_*.mm`) show how libtk
   does this, including readability checks before it touches memory.
6. **Write the address down** with a one-line comment, in the same header format, plus the first
   12 bytes of the function on Windows (libtk compares them before hooking and stays inactive on
   a mismatch).

## Moving to a new Traktor build

Addresses move with every build. Expect to redo steps 2 to 6 for each function libtk uses. A
cheaper start: take the first bytes of each old function and search the new executable for the
same byte pattern, then confirm in Ghidra. Functions whose code did not change are found this
way; the rest need the manual route.

## Safety

- Work on a copy of your own Traktor installation and your own collection.
- libtk never changes Traktor's files on disk; it loads into the running process.
- If libtk's byte check fails, it must stay inactive. Never relax that check to make a new
  build "work".
