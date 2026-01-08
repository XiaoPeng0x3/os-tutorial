*Concepts you may want to Google beforehand: assembler, BIOS*

**Goal: Create a file which the BIOS interprets as a bootable disk**

This is very exciting, we're going to create our own boot sector!

Theory
------

When the computer boots, the BIOS doesn't know how to load the OS, so it
delegates that task to the boot sector. Thus, the boot sector must be
placed in a known, standard location. That location is the first sector
of the disk (cylinder 0, head 0, sector 0) and it takes 512 bytes.

To make sure that the "disk is bootable", the BIOS checks that bytes
511 and 512 of the alleged boot sector are bytes `0xAA55`.

This is the simplest boot sector ever:

```
e9 fd ff 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
[ 29 more lines with sixteen zero-bytes each ]
00 00 00 00 00 00 00 00 00 00 00 00 00 00 55 aa
```

It is basically all zeros, ending with the 16-bit value
`0xAA55` (beware of endianness, x86 is little-endian). 
The first three bytes perform an infinite jump

Simplest boot sector ever
-------------------------

You can either write the above 512 bytes
with a binary editor, or just write a very
simple assembler code:

```nasm
; Infinite loop (e9 fd ff)
loop:
    jmp loop 

; Fill with 510 zeros minus the size of the previous code
times 510-($-$$) db 0
; Magic number
dw 0xaa55 
```

To compile:
`nasm -f bin boot_sect_simple.asm -o boot_sect_simple.bin`

> OSX warning: if this drops an error, read chapter 00 again

I know you're anxious to try it out (I am!), so let's do it:

`qemu boot_sect_simple.bin`

> On some systems, you may have to run `qemu-system-x86_64 boot_sect_simple.bin` If this gives an SDL error, try passing the --nographic and/or --curses flag(s).

You will see a window open which says "Booting from Hard Disk..." and
nothing else. When was the last time you were so excited to see an infinite
loop? ;-)

> from chatGPT
你可能需要事先通过 Google 了解的概念：汇编器（assembler）、BIOS

目标：创建一个会被 BIOS 识别为可引导磁盘的文件

这非常令人兴奋，我们将要创建属于自己的引导扇区（boot sector）！

原理（Theory）

当计算机启动时，BIOS 并不知道如何加载操作系统，因此它会把这个任务交给引导扇区。因此，引导扇区必须被放置在一个已知的、标准的位置。这个位置就是磁盘的第一个扇区（柱面 0、磁头 0、扇区 0），其大小为 512 字节。

为了确认“磁盘是可引导的”，BIOS 会检查所谓的引导扇区的 第 511 和第 512 个字节，它们必须是 0xAA55。

下面是最简单的引导扇区：

e9 fd ff 00 00 00 00 00 00 00 00 00 00 00 00 00
00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00
[ 后面还有 29 行，每行 16 个 0 字节 ]
00 00 00 00 00 00 00 00 00 00 00 00 00 00 55 aa


它基本上全是 0，结尾是一个 16 位的值 0xAA55（注意字节序，x86 是小端序）。
前三个字节执行了一条无限跳转指令。

最简单的引导扇区（Simplest boot sector ever）

你可以使用二进制编辑器直接写出上述 512 个字节，或者编写一段非常简单的汇编代码：

; 无限循环（e9 fd ff）
loop:
    jmp loop 

; 用 0 填充，直到总大小达到 510 字节
times 510-($-$$) db 0
; 魔数
dw 0xaa55 


编译方式如下：

nasm -f bin boot_sect_simple.asm -o boot_sect_simple.bin

OSX 警告：如果这里报错，请重新阅读第 00 章

我知道你已经迫不及待想要试一试了（我也是！），那我们开始吧：

qemu boot_sect_simple.bin

在某些系统上，你可能需要运行
qemu-system-x86_64 boot_sect_simple.bin
如果出现 SDL 错误，可以尝试添加 --nographic 和/或 --curses 参数。

你会看到一个窗口弹出，上面写着 “Booting from Hard Disk...”，然后什么也不会发生。
你上一次因为看到一个无限循环而如此兴奋，是什么时候呢？😉 
