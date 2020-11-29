# This wiki page will explain my steps taken in solving this CTF.

To start off, the challenge gives you a VM image and your mission is to figure out the root login.

## Step 1: Find useful files within the image

First thing I did was mount the image given and attempt to find interesting files. For me, an interesting file would be a file that has been recently **edited**, as these files are usually the ones that would have been changed for CTF purposes. 

```find mnt/ -newermt $(date +%Y-%m-%d -d 'July 2') -type f -print > files.txt```

One interesting file this returned was `initramfs-linux.img`. From what it seems, they messed with the kernel image. From this image, I found the next file called `ssdt.aml`

## Step 2: What is ssdt.aml?

Upon googling what ssdt.aml is, I found out that the abbreviation means `Secondary System Description Table`. As it looks like, it should be possible to override the acpi device tree using this file, basically creating your own devices.

I decompiled this using a tool called [maciASL](https://github.com/acidanthera/MaciASL)

## Step 3: Checking through the decompiled file and cracking the flag

Inside this file (decompile.txt), I found a hardcoded sequence of codes.
```
            /* 0000 */  0x2A, 0x2E, 0xAE, 0x14, 0x94, 0x21, 0xA1, 0x1A,  // *....!..
            /* 0008 */  0x9A, 0xAA, 0x1E, 0x9E, 0x2E, 0xAE, 0x19, 0x99,  // ........
            /* 0010 */  0x17, 0x97, 0x2A, 0x0C, 0x8C, 0xAA, 0x32, 0xB2,  // ..*...2.
            /* 0018 */  0x1E, 0x9E, 0x2E, 0xAE, 0x23, 0xA3, 0x17, 0x97,  // ....#...
            /* 0020 */  0x31, 0xB1, 0x12, 0x92, 0x2A, 0x0C, 0x8C, 0xAA,  // 1...*...
            /* 0028 */  0x26, 0xA6, 0x1E, 0x9E, 0x31, 0xB1, 0x22, 0xA2,  // &...1.".
            /* 0030 */  0x16, 0x96, 0x1E, 0x9E, 0x22, 0xA2, 0x12, 0x92,  // ...."...
            /* 0038 */  0x2A, 0x1B, 0x9B, 0xAA, 0x1C, 0x9C               // *.....
```
As it stands, these codes also contain the flag characters for the CTF. If you are lazy, you can write a program to turn these into flag chars, or just look up the codes on a website like [this](https://www.itlnet.net/programming/program/Reference/msc/ng7d68f.html)

As an example, 0x2E stands for the character 'c', 0x14 being 't' etc..

The final flag is CTF{acpi_machine_language}
