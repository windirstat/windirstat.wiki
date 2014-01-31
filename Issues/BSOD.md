# WinDirStat caused a blue-screen!!!

**Hint:** no it didn't. It may have *triggered* it, but it didn't *cause* it. Big difference. Read on for the technical view on things and learn how you might be able to figure out the real culprit.

This page is about WinDirStat and how it relates to **blue-screens**, also referred to as **blue-screen** of death or **BSOD**. This is how one might look:

![BSOD with DRIVER_IRQL_NOT_LESS_OR_EQUAL](../images/Issues/bsod.png)

But beware. There are a myriad of possibilities how the details on the BSOD actually look, although there are only a few dozen bug-check codes (`DRIVER_IRQL_NOT_LESS_OR_EQUAL`). Luckily BSODs are getting a lot rarer since Windows XP SP2, but even rarer since Windows Vista and 7.

**Note:** I'll keep this whole page limited to a discussion of (NT-based) Windows, its kernel and how BSODs are caused. I'll also leave aside certain loopholes that exist in the explanation, because the point is to *explain* why WinDirStat cannot cause a BSOD and *not* to give a comprehensive overview of kernel mode programming, programming in general, exploits in particular ... you get the picture.

## What is a blue-screen (BSOD)?

Good you asked. A BSOD is a panic reaction of the Windows kernel to some unforeseen problem situation. As annoying as BSODs seem, they're the **lesser evil**. Really.

The BSOD means that something is really f\*\*\*ed up beyond all repair, the Windows kernel noticed it and pulls the plug. The alternative would be that Windows swallows the *fatal* issue, continues to "work", continues to corrupt the files and disks you are working on and gives up when the last thread in the security net bursts. You see now why the BSOD is the **lesser evil**?

But let's dig into a few technical details, although I'll try to keep it in layman's terms as much as possible.

### The playing field

So the Windows kernel is the core that is responsible for providing basic services to other drivers and ultimately to applications.

Windows divides its operation into two modes: **kernel mode** (KM) and **user mode** (UM). Software that runs in kernel mode is privileged in that it isn't subject to a lot of access restrictions. Software in user mode is generally unprivileged.

Software in kernel mode is the kernel itself, its components and kernel-mode drivers such as those Microsoft deploys along with Windows and those you install to support your supercool graphics card, USB mouse, sound card or even anti-something program.

**Note:** When I write of drivers from this point on, I am referring to **kernel mode drivers**, because - you have guessed it - there are also user mode drivers which have the same restrictions as any user mode software, though.

Work in progress