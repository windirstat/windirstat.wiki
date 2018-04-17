# WinDirStat caused a blue-screen!!!

The reason this page exists is because numerous users have accused WinDirStat of causing blue-screens in the past.

**Hint:** no it didn't. It may have *triggered* it, but it didn't *cause* it. Big difference. Read on for the technical view on things and learn how you might be able to figure out the real culprit.

This page is about WinDirStat and how it relates to **blue-screens**, also referred to as **blue-screen** of death or **BSOD**. This is how one might look:

![BSOD with DRIVER_IRQL_NOT_LESS_OR_EQUAL](../images/Issues/bsod.png)

But beware. There are a myriad of possibilities how the details on the BSOD actually look, although there are only a few dozen bug-check codes (`DRIVER_IRQL_NOT_LESS_OR_EQUAL`). Luckily BSODs are getting a lot rarer since Windows XP SP2, but even rarer since Windows Vista and 7.

**Note:** I'll keep this whole page limited to a discussion of (NT-based) Windows, its kernel and how BSODs are caused. I'll also leave aside certain loopholes that exist in the explanation, because the point is to *explain* why WinDirStat cannot cause a BSOD and *not* to give a comprehensive overview of kernel mode programming, programming in general, exploits in particular ... you get the picture.

## What is a blue-screen (BSOD)?

Good you asked. A BSOD is a panic reaction of the Windows kernel to some unforeseen problem situation. As annoying as BSODs seem, they're the **lesser evil**. Really!

The BSOD means that something is really effed up beyond all repair, the Windows kernel noticed it and pulls the plug. The alternative would be that Windows swallows the *fatal* issue, continues to "work", continues to corrupt the files and disks you are working on and gives up when the last thread in the security net bursts. You see now why the BSOD is the **lesser evil**?

But let's dig into a few technical details, although I'll try to keep it in layman's terms as much as possible.

## The playing field

So the Windows kernel is the core that is responsible for providing basic services to other drivers and ultimately to applications such as WinDirStat or your word processor of choice, or your web browser.

Windows divides its operation into two modes: **kernel mode** (KM) and **user mode** (UM). Software that runs in kernel mode is privileged in that it isn't subject to a lot of restrictions. Software in user mode is generally unprivileged. Now when I write unprivileged I mean that in regard to accessing devices or physical memory and some such. Still in UM you usually have several levels of privilege, most notably a super user (admin) and anyone else. But it *can* be configured to be a lot more finegrained than that.

Code in kernel mode is the kernel itself, its components and kernel-mode drivers such as those Microsoft deploys along with Windows and those you install to support your supercool graphics card, USB mouse, sound card or even anti-something program.

**Note:** When I write of drivers from this point on, I am referring to **kernel mode drivers**, because - you have guessed it - there are also user mode drivers which have pretty much the same restrictions as any user mode software, though.

### Storage stack

Since this is about how WinDirStat relates to blue-screens, let us limit ourselves to a look on the storage stack, i.e. the part that allows you to store files and folders on some kind of media (e.g. a hard drive).

When you access a file such as `C:\Windows\explorer.exe` a lot is going on internally.

So what is involved in accessing a file?

* a disk, e.g. a hard drive or a USB key
    * ... and a driver to access the disk
* partitions (sometimes also known as volumes)
    * ... and a driver to make the volume available as a (software) device
* a file system
    * ... and a file system driver to understand said file system and translate your request to open a file of a given name into whatever is needed to read the file's contents
* the Windows kernel, as that is what allows the drivers to run and interact with each other, user mode and hardware devices
* the Windows (Win32) subsystem

Now the top item is the lowest level and the bottom item the highest level item here. WinDirStat itself runs as a process inside the Windows subsystem and is therefore yet another level higher. As we learned above, UM code is generally unprivileged. So it can't under normal circumstances screw up stuff in kernel space. When I write under normal circumstances I mean that there are certain classes of exploitable errors in the kernel or kernel mode drivers which allow user mode code to do stuff it should not be able to do. But that's an exception to the rule.

Now, the whole thing gets even more interesting, though. So you got a hard disk drive, partitioned to have a partition `C:` and formatted with NTFS. Windows was installed in a vanilla fashion, so the file `C:\Windows\explorer.exe` exists.

There are, however, a number of drivers sitting on-top of the file system driver called file system filter drivers. I'll spare you the gory details, just let it be said that features such as OneDrive (files on demand) or your Anti-Malware solution make use of such file system filter drivers.

This means a request to open or read a file usually makes its way through half a dozen different drivers at least before hitting the disk (or the disk cache).

Any of these drivers can be faulty. And especially Anti-Malware file system filters have been known to be frequent offenders here.

Our list from above therefore looks more like this:

* a disk, e.g. a hard drive or a USB key
    * ... and a driver to access the disk
* partitions (sometimes also known as volumes)
    * ... and a driver to make the volume available as a (software) device
* a file system
    * ... and a file system driver to understand said file system and translate your request to open a file of a given name into whatever is needed to read the file's contents
    * Filter Manager (`fltmgr.sys`, a driver included since XP and backported to Windows 2000 with certain update packages)
        * Your Anti-Malware solution (`MpFilter` when using Microsoft's solution)
        * Your online defragmentation solution
        * Your backup solution
        * Your sandbox solution
    * Legacy file system filter drivers (soon to be phased out of Windows 10, likely in 1803)
* the Windows kernel, as that is what allows the drivers to run and interact with each other, user mode and hardware devices
* the Windows (Win32) subsystem

You can inspect loaded file system filter drivers using the built-in `fltmc` command line tool (when run as admin!).

This will show you the filter name, how many instances they have (usually corresponding to the volumes to which they are attached), their altitude (only for mini filters, as they must be ordered in some way) and the frame. The altitude defines at which level in the filter stack said driver sits.

Typical output might look like this

```
C:\Windows\System32>fltmc

Filter Name                     Num Instances    Altitude    Frame
------------------------------  -------------  ------------  -----
oodivdh                                                     <Legacy>
oodisrh                                                     <Legacy>
DKTLFSMF                                8       366992         0
tcefs                                   8       366785         0
MpFilter                               12       328000         0
DKRtWrt                                 9       137100         0
luafv                                   1       135000         0
SbieDrv                                12        86900         0
FileInfo                               12        45000         0
```

* `oodivdh` and `oodisrh` belong to O&O DiskImage
* `DKTLFSMF` (telemetry), `tcefs` (Tiered Cache for Enterprise) and `DKRtWrt` (IntelliWrite) belong to Condusiv Diskeeper
* `MpFilter` belongs to Microsoft Malware Protection (on newer Windows versions integrated with Windows Defender, AFAIK)
* `SbieDrv` belongs to Sandboxie
* `luafv` (Limited User Account file/folder virtualization) and `FileInfo` are built into Windows and the former is used for the feature where older programs/setups will be allowed to run for limited user accounts, but the installed files will *really* end up somewhere in the user's profile

Now, given the number of instances we can assume that on this system a request for `C:\Windows\explorer.exe` would go through at least **9** filter drivers. And to that we need to add the file system driver itself and the drivers providing the volume device object and the physical device object for the hard drive.

As you can see there's a lot of software involved and that means there's a lot that can go wrong. If you are mounting an encrypted volume you can add at least one more driver to the stack here.

### Faults

As was explained in the section **What is a blue-screen (BSOD)?** if any of these involved drivers missteps and the kernel finds out - as it is bound to - you will end up with a blue-screen. And considering this you should be amazed just how rarely that *actually* happens.

In reality not all requests will traverse the whole stack of drivers, especially due to caching at the disk and file system level, but there are still numerous drivers involved.

Now if a hapless UM software like WinDirStat does *anything* it usually relies on services provided by kernel mode (be it by the kernel itself or some driver).

#### 30,000 ft view

So if WinDirStat calls `CreateFile()` (to open an existing file) this will be translated to `NtCreateFile()`, still in user mode (inside `ntdll.dll`), and that function will translate into a so-called system call. During the translation to `NtCreateFile()` the path also gets translated into its native form, e.g. to `\GLOBAL??\C:\Windows\explorer.exe`.

Head over to [ntobjx](https://bitbucket.org/assarbad/ntobjx/downloads/) to fetch the latest version of a tool I wrote (the download is code-signed!). Now start it as admin and inspect the item `\GLOBAL??\C:` yourself (on older Windows versions this may be `\??\C:` or `\DosDevices\??`, depending on the exact version and edition). On my system this is a symbolic link to `\Device\HarddiskVolume12`. That's the volume device object mentioned before.

That system call will end up in the kernel mode through a so-called call gate and the lookup in a table - aptly named system service descriptor table - will determine the where the call ends up. In case of `NtCreateFile()` the kernel mode function goes by the same name. After some privilege checks the function will hand off work to the object manager and other kernel mode entities such as the I/O and cache manager to resolve the file name. The object manager will look up the passed path and figure out that `\GLOBAL??\C:` already is a device object. So it will hand off the request to the device, passing the remainder of the path to the driver which created that device, i.e. `\Windows\explorer.exe` in our case.

From there things are a bit opaque and if you're sincerely interested I recommend you grab a copy of a recent edition of "Windows Internals" and read through the details yourselves.

The gist is that based on that I/O request the file system driver will know what file is being asked for, what operation to perform and due to the nature of the storage stack being a stack, it'll know to which lower level driver to pass lower level requests (such as "read that sector").

## Why WinDirStat (and generally any other user mode software is innocent)

At this point you should have figured out who the real culprits are: any of the kernel components. I would suspect the third-party drivers first. I know it's a traditional part of Microsoft bashing to assign blame for blue-screens to Microsoft, but it's just incredible how far we've come in terms of stability of the on-board drivers in Windows. So don't assign blame prematurely, have someone take a look at the memory dump to find out the cause. There are semi-automated tools, like [BlueScreenView](https://www.nirsoft.net/utils/blue_screen_view.html), [WhoCrashed](http://www.resplendence.com/whocrashed) or [OSR's online analysis](http://www.osronline.com/page.cfm?name=Analyze), to give you somewhat of a clue, but it often takes a painstaking process of post-mortem debugging to find out what caused a particular BSOD. Feel free to get in touch with me, but I cannot promise that I'll have the time and/or leisure to look into your particular issue.

WinDirStat, just as any other user mode program, may indeed *trigger* a blue-screen. However, it will not be the *cause* of that blue-screen. That's the big difference I tried to convey at the very top.

User mode software runs unprivileged and therefore cannot tamper with kernel mode memory, structures, what have you ... (exception to the rule: software defects in the Windows kernel or kernel mode drivers).

The only possible causes for a blue-screen are therefore the Windows kernel or drivers loaded alongside the Windows kernel.

### Okay okay ...

There is a handful of user mode processes which are deemed critical. The session manager `smss.exe` and `winlogon.exe` are two of those. If they crash, this will also ultimately lead to a blue-screen.

So here the cause of the blue-screen is the unexpected *absence* of these critical processes.

This means that there are exceptions to the above explanation, but for all practical purposes we can state: **user mode processes can't *cause* blue-screens**, but they can *trigger* them.
