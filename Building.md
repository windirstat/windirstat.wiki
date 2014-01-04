This page explains how to build WinDirStat from its source code.

[TOC]

# Prerequisites

# Step by step instructions

## Install Visual Studio

This description uses Visual Studio 2013 for the screenshots and explanations, so use common sense whenever something is different on your Visual Studio version.

**Note:** you'll probably need at least the Pro edition of Visual Studio, but I don't want to waste the time on verifying the Express edition works nor do I have the MSDN subscription level to test higher editions.

## Install TortoiseHg (or another Mercurial client)

For this description we'll install [TortoiseHg](http://tortoisehg.bitbucket.org/), but in general any Mercurial client will do. And if you feel happy using some foreign tool to get the code and commit, that's fine too. Just keep in mind that for example the Git/Hg tools rely on a local repository of the native type you cloned from. I found that this local repository *must* be kept archived, because any new clone will be "unrelated" and therefore the mappings between the two version control systems will break.

### Clone from one of the repositories

Relevant URLs:

* `ssh://hg@bitbucket.org/windirstat/windirstat`
* `https://assarbad@bitbucket.org/windirstat/windirstat`






**TBD**

If you want to build the source code of WinDirStat, this is relatively straightforward for the released versions, as long as you have the required Visual Studio versions (Pro edition required) and SDKs installed. This section will describe the requirements and steps in details. The source bundles that accompany releases will, on the other hand, make building WinDirStat from source as easy as possible, if you follow the steps with the described tools.

**IMPORTANT** If you intend to build the source code from the Mercurial repository, you'll want to use Visual Studio 2005, 2010 (or later). The Visual Studio 2008 solution is not being maintained and support for building with Visual Studio 2003 has been abandoned. However, you are mostly on your own in such case, but look out for `.txt` and `.md` files in the root folder for clues and hints.
