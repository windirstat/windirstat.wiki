# Welcome

Welcome to the WinDirStat Wiki. It uses [Markdown](http://daringfireball.net/projects/markdown/) syntax, which is relatively simple. Most of what will be stored here will be relevant to contributors and so on, but not to end users.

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