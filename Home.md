# Welcome

Welcome to the WinDirStat Wiki. It uses [Markdown](http://daringfireball.net/projects/markdown/) syntax, which is relatively simple. Most of what will be stored here will be relevant to contributors and so on, but not to end users.

# How to build WinDirStat from the source code

If you want to build the source code of WinDirStat, this is relatively straightforward for the released versions, as long as you have the required Visual Studio versions (Pro edition required) and SDKs installed. This section will describe the requirements and steps in details. The source bundles that accompany releases will, on the other hand, make building WinDirStat from source as easy as possible, if you follow the steps with the described tools.

**IMPORTANT** If you intend to build the source code from the Mercurial repository, you'll want to use Visual Studio 2005, 2010 (or later). The Visual Studio 2008 solution is not being maintained and support for building with Visual Studio 2003 has been abandoned. However, you are mostly on your own in such case, but look out for `.txt` and `.md` files in the root folder for clues and hints.

**TBD**


# How to contribute to WinDirStat

The best approach is to fork the repository here and then send pull requests. If you become a frequent contributor and wish to join the project, this can be done, too. That will give you direct push access (provided you are put into the respective group).

Now, for pull requests there is a requirement. All commits in the pull requests have to be GPG-signed. The reason for this is that if you contribute, you contribute under the project license. The fact that you sign your commits means that you take responsibility for those commits in the sense that you will never be able to revoke your contribution under GPL again and that you basically state that the committed code is yours (no copyright infringement in any way).

The method to sign is trivial. In your `~/.hgrc` or the local clone's `.hg/hgrc` or in your `Mercurial.ini` if you are on Windows, configure the [`commitsigs` Mercurial extension](http://mercurial.selenic.com/wiki/CommitsigsExtension).

In my Mercurial.ini this looks as follows (only relevant lines):


```
#!text

[extensions]
commitsigs = C:\utils\thg.extensions\commitsigs\commitsigs.py

[gpg]
cmd = gpg2
key = GPGKEYID

[commitsigs]
scheme = gnupg
gnupg.path = gpg2
gnupg.flags = --local-user name@domain.tld
```

The line with `GPGKEYID` will be *your* key ID (the 8 hexadecimal digits) obviously and `name@domain.tld` will be one identity associated with a key.