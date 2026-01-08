*你可能需要事先通过 Google 了解的概念：Linux、Mac、终端（terminal）、编译器（compiler）、模拟器（emulator）、nasm、qemu*

**目标：安装运行本教程所需的软件**

我是在 Mac 上进行操作的，不过 Linux 更好一些，因为它通常已经预装了你所需要的所有标准工具。

在 Mac 上，请先[安装 Homebrew](http://brew.sh)，然后执行 `brew install qemu nasm`。

如果你已经安装了 Xcode 开发者工具，请不要使用其中自带的 `nasm`，在大多数情况下它是无法正常工作的。请始终使用 `/usr/local/bin/nasm`。

在某些系统上，qemu 被拆分成多个独立的可执行文件。你可能需要通过如下方式调用它：
`qemu-system-x86_64 binfile`
