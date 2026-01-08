*Concepts you may want to Google beforehand: interrupts, CPU
registers*

**Goal: Make our previously silent boot sector print some text**

We will improve a bit on our infinite-loop boot sector and print
something on the screen. We will raise an interrupt for this.

On this example we are going to write each character of the "Hello"
word into the register `al` (lower part of `ax`), the bytes `0x0e`
into `ah` (the higher part of `ax`) and raise interrupt `0x10` which
is a general interrupt for video services.

`0x0e` on `ah` tells the video interrupt that the actual function
we want to run is to 'write the contents of `al` in tty mode'.

We will set tty mode only once though in the real world we 
cannot be sure that the contents of `ah` are constant. Some other
process may run on the CPU while we are sleeping, not clean
up properly and leave garbage data on `ah`.

For this example we don't need to take care of that since we are
the only thing running on the CPU.

Our new boot sector looks like this:
```nasm
mov ah, 0x0e ; tty mode
mov al, 'H'
int 0x10
mov al, 'e'
int 0x10
mov al, 'l'
int 0x10
int 0x10 ; 'l' is still on al, remember?
mov al, 'o'
int 0x10

jmp $ ; jump to current address = infinite loop

; padding and magic number
times 510 - ($-$$) db 0
dw 0xaa55 
```

You can examine the binary data with `xxd file.bin`

Anyway, you know the drill:

`nasm -fbin boot_sect_hello.asm -o boot_sect_hello.bin`

`qemu boot_sect_hello.bin`

Your boot sector will say 'Hello' and hang on an infinite loop

> from chatGPT

你可能需要事先通过 Google 了解的概念：中断（interrupts）、CPU 寄存器（CPU registers）

目标：让之前“沉默”的引导扇区在屏幕上打印一些文本

我们将对之前的无限循环引导扇区做一个小改进，在屏幕上输出一些内容。为此，我们将触发一次中断。

在这个示例中，我们会把字符串 “Hello” 中的每一个字符依次写入寄存器 al（ax 的低 8 位），把字节值 0x0e 写入寄存器 ah（ax 的高 8 位），然后触发 0x10 号中断。该中断是用于视频服务的通用 BIOS 中断。

当 ah 中的值为 0x0e 时，它会告诉视频中断：我们希望执行的具体功能是“以 tty 模式将 al 中的内容输出到屏幕上”。

在真实环境中，我们通常只会设置一次 tty 模式，但实际上并不能保证 ah 中的内容始终保持不变。因为在我们休眠或等待期间，CPU 可能会运行其他进程，而这些进程如果没有正确清理状态，可能会在 ah 中留下垃圾数据。

不过在本示例中，我们不需要考虑这些情况，因为当前运行在 CPU 上的只有我们自己的代码。

我们的新引导扇区如下所示：

你可以使用 xxd file.bin 来查看生成的二进制数据。

总之，流程你已经很熟悉了：

你的引导扇区将会输出 “Hello”，然后停留在一个无限循环中。
