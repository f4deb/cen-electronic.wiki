f4deb@DESKTOP-2JBVUC8 MINGW64 /d/electronique/git-f4deb/cen-electronic (JJ_132)
$ git remote add svanacker https://github.com/svanacker/cen-electronic.git

f4deb@DESKTOP-2JBVUC8 MINGW64 /d/electronique/git-f4deb/cen-electronic (JJ_132)
$ git remote
origin
svanacker

f4deb@DESKTOP-2JBVUC8 MINGW64 /d/electronique/git-f4deb/cen-electronic (JJ_132)
$ git remote -v
origin  https://github.com/f4deb/cen-electronic.git (fetch)
origin  https://github.com/f4deb/cen-electronic.git (push)
svanacker       https://github.com/svanacker/cen-electronic.git (fetch)
svanacker       https://github.com/svanacker/cen-electronic.git (push)

f4deb@DESKTOP-2JBVUC8 MINGW64 /d/electronique/git-f4deb/cen-electronic (JJ_132)
$ git fetch -all
error: did you mean `--all` (with two dashes ?)

f4deb@DESKTOP-2JBVUC8 MINGW64 /d/electronique/git-f4deb/cen-electronic (JJ_132)
$ git fetch --all
Fetching origin
Fetching svanacker
remote: Counting objects: 554, done.
remote: Compressing objects: 100% (129/129), done.
remote: Total 554 (delta 369), reused 479 (delta 349), pack-reused 50
Receiving objects: 100% (554/554), 276.46 KiB | 0 bytes/s, done.
Resolving deltas: 100% (376/376), completed with 173 local objects.
From https://github.com/svanacker/cen-electronic
 * [new branch]      10         -> svanacker/10
 * [new branch]      113        -> svanacker/113
 * [new branch]      12         -> svanacker/12
 * [new branch]      13         -> svanacker/13
 * [new branch]      132        -> svanacker/132
 * [new branch]      25         -> svanacker/25
 * [new branch]      61         -> svanacker/61
 * [new branch]      71         -> svanacker/71
 * [new branch]      74         -> svanacker/74
 * [new branch]      78         -> svanacker/78
 * [new branch]      82         -> svanacker/82
 * [new branch]      98         -> svanacker/98
 * [new branch]      master     -> svanacker/master

f4deb@DESKTOP-2JBVUC8 MINGW64 /d/electronique/git-f4deb/cen-electronic (JJ_132)
$ ^C

f4deb@DESKTOP-2JBVUC8 MINGW64 /d/electronique/git-f4deb/cen-electronic (JJ_132)
$ git checkout master
Switched to branch 'master'
Your branch is up-to-date with 'origin/master'.

f4deb@DESKTOP-2JBVUC8 MINGW64 /d/electronique/git-f4deb/cen-electronic (master)
$ git fetch -all
error: did you mean `--all` (with two dashes ?)

f4deb@DESKTOP-2JBVUC8 MINGW64 /d/electronique/git-f4deb/cen-electronic (master)
$ git fetch --all
Fetching origin
Fetching svanacker

f4deb@DESKTOP-2JBVUC8 MINGW64 /d/electronique/git-f4deb/cen-electronic (master)
$ git push origin :JJ_132
To https://github.com/f4deb/cen-electronic.git
 - [deleted]         JJ_132
