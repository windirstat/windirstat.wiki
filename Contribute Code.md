# How to contribute code changes to WinDirStat

## List of requirements

* Code is contributed under the terms of the [GPL v2](https://www.gnu.org/licenses/old-licenses/gpl-2.0.html) or a [more liberal license (BSD, MIT, zlib)](https://en.wikipedia.org/wiki/Permissive_free_software_license) if it is a new source code file. Documentation is contributed under the terms of the [GNU FDL](https://www.gnu.org/licenses/fdl.html).
* Code must not break compatibility with range of OS versions supported. The next range of Windows versions we're aiming for is Windows 7 and newer (as of this writing in early 2024).
* Code must follow the style in the location it was added/modified.
* Code changes should not be purely cosmetic, but if you find an error in a file you are changing anyway, follow the boy scout rule: leave the place cleaner than you found it.
* Commits must be signed with a [PGP](https://en.wikipedia.org/wiki/Pretty_Good_Privacy) key that has at least two signatures which themselves are signed. The identity must match the `username` setting used for the commit, unless multiple committers are involved.
    * This also implies that you must use your real name, although you can use an email address that you designate for this purpose.


## Change the code

Fork (clone) this repository and then apply code fixes or add new features. You can find an [issue tracker here](https://github.com/windirstat/windirstat/issues). So code away to your heart's delight.

## Sign your commits

Now, for pull requests there is a *requirement*. All commits in the pull requests have to be PGP-signed using the [`commitsigs` Mercurial extension](https://mercurial.selenic.com/wiki/CommitsigsExtension). The reason for this is that if you contribute, you contribute under the project license. The fact that you sign your commits means that you take responsibility for those commits in the sense that you will never be able to revoke your contribution under GPL v2 and that you basically state that the committed code is yours (no copyright infringement in any way).

The method to sign is trivial. In your `~/.hgrc` or the local clone's `.hg/hgrc` or in your `Mercurial.ini` if you are on Windows, configure the [`commitsigs` Mercurial extension](https://mercurial.selenic.com/wiki/CommitsigsExtension).

An example `Mercurial.ini` would look as follows (only relevant lines):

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

Also you need to ensure that the version of GPG you're using is in the `PATH` (an environment variable).

### Recommended program to use for `commitsigs`

Use [GnuPG](https://www.gnupg.org/), also known as GPG, in its Windows incarnation [Gpg4win](https://www.gpg4win.org/).


## Send a pull request

The best approach is to fork the repository here on Bitbucket and then send pull requests.

### Becoming a team member

If you become a frequent or substantial contributor and wish to join the project, this can be done, too. That will give you direct push access (provided you are put into the respective group).

Please note that in the past people have offered to contribute code or help of other kind. Most of the times nothing was ever delivered, though. Therefore your substantial or regular contribution will be required to prove your intentions. Sorry for that. The "casual" contributor may still use pull requests via Bitbucket.