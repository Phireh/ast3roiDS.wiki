## Using GDB
For hardcore-level debugging citra has a feature called __gdbstub__. It is a local server compatible with the gdb debugger. It opens a local port and waits for the gdb client to connect to it. Apart for being hard to use by itself, gdb is a bit tricky to start:

1. Lauch the .elf game executable in citra.
2. Go to emulation -> configure -> debugging and check `enable GDB stub`.
3. If you have checked the option, citra will hang. _This is normal_. The process is waiting for a gdb client to attach.
4. Open gdb in a terminal, or another compatible debugger of your choice.
5. Set the target architecture: `(gdb) set architecture armv6k`.
6. Attach to the local port that citra is waiting on. The default is 24689: `(gdb) target remote localhost:24689`.
7. Tell gdb which file it should get the debug info from: `(gdb) file ast3roiDS.elf`

Now you can debug as usual. If you want to just play until a certain point you can interrupt the game at any time and start debugging by pressing `Ctrl + C` on the gdb console.