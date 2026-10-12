Recovering a 5 TB drive macOS refused to mount
###############################################
:date: 2026-08-18 01:30
:author: Sanyam Khurana
:category: Experience
:slug: recovering-5tb-drive-macos-refused-to-mount
:tags: macos, exfat, fskit, filesystem, debugging, backup
:summary: My 5 TB exFAT drive stopped mounting and diskutil hung. The cause was a stuck macOS exFAT process, not the disk. Here is how I found it, repaired the drive, and what I learned about 1 MB clusters and checking backups.

**TL;DR:** My 5 TB exFAT drive stopped showing up in Finder and ``diskutil``
hung. The disk was fine. On my Mac running macOS 26, the process that handles
exFAT froze on a drive that had not been ejected cleanly, and it took disk
management down with it. I mounted the drive read-only with the older
``mount_exfat`` tool, repaired it with ``fsck_exfat``, and it has mounted
normally since. I then found that the drive's 1 MB cluster size turned a 27 GB
folder of small files into 310 GB on disk, and that two of my backup archives
were incomplete without any obvious error.

----

I plugged in my 5 TB external drive and nothing happened. Finder didn't show
it, there was no icon on the desktop, and I didn't even get the usual "this
disk is not readable" dialog. It was as if I hadn't plugged anything in.

So I opened a terminal and ran ``diskutil list`` to see what macOS thought was
connected. It hung. I don't mean it was slow. It printed nothing at all, not
even my internal SSD, and after two minutes I gave up and killed it.

Getting the drive back, and then getting my data safely onto it, took a lot
longer than I expected. Along the way I learned that macOS had changed how it
handles exFAT drives, that a formatting choice I made years ago was now costing
me hundreds of gigabytes, and that copying everything would take about eighteen
hours. I also guessed wrong three times. I'm keeping all three wrong guesses in
this post, because I learned more from them than from the fix itself.

First, find tools that won't hang
=================================

When ``diskutil`` hangs, most of the things you'd try next hang too. They all
ask the same background service, ``diskarbitrationd``, which is the part of
macOS that notices disks and mounts them. If that service is stuck, so is
``diskutil list``, ``diskutil info``, and sometimes even ``ls /Volumes``.

So I stopped asking that service and asked the kernel directly. These commands
don't go through ``diskarbitrationd``, so they come back right away no matter
what state it's in:

.. code:: bash

    mount                      # what is mounted right now
    ls /dev/disk*              # which disks the kernel has created devices for
    ioreg -c IOMedia -r -w0    # disks and partitions, as the kernel sees them
    ioreg -p IOUSB -w0 -l      # everything on the USB bus

They showed that the drive itself was fine:

.. code:: text

    /dev/disk4     GUID_partition_scheme, 5.0 TB
    /dev/disk4s1   Microsoft Basic Data, WD_BLACK, offset 1048576

macOS could see the disk, read its partition table, and find the one partition
on it, in the right place. So the drive wasn't dead. Whatever was stuck was
somewhere above it, in software.

I still needed ``diskutil`` for some things, so I needed a way to run it without
losing minutes every time it froze. Linux has a ``timeout`` command for this.
macOS doesn't ship one, so I wrote a small shell function that does the same
job:

.. code:: bash

    cap() { t=$1; shift; perl -e 'alarm shift; exec @ARGV' "$t" "$@"; }
    cap 25 diskutil list          # gives up after 25s instead of hanging forever

It looks like a small thing, but it's what made the rest of the debugging
bearable. Before it, every experiment cost me two minutes of staring at a
frozen terminal.

Wrong guess 1: the drive isn't getting enough power
===================================================

``ioreg`` showed the drive was connected through a USB hub inside my multiport
adapter, and the USB controller reported 42 seconds of accumulated "busy" time.
That looked familiar. A portable hard drive gets its power from the USB port,
and when a hub can't supply enough, the drive keeps dropping off and
reconnecting in a loop. I was sure that was the problem.

It wasn't, and it was cheap to check. I asked ``diskutil`` about just that one
partition, and the answer came back instantly, with everything filled in:

.. code:: bash

    cap 25 diskutil info /dev/disk4s1

.. code:: text

    Volume Name:               WD_BLACK
    Mounted:                   No
    File System Personality:   ExFAT
    Volume Total Space:        0 B

A drive that is starved of power and constantly resetting can't answer that in
under a second. The drive was responding fine, so the power theory was dead.

Two things in that output are worth pointing out. The first is the filesystem,
**ExFAT**, which turns out to be at the centre of this whole story.

The second is ``Volume Total Space: 0 B``, which sent me in the wrong direction
for a while. A 5 TB volume reporting zero bytes looks like a corrupted boot
sector, and I said so. But macOS gets that number by asking the mounted
filesystem (a ``statfs`` call), and this volume wasn't mounted, so zero was the
only thing it could report. I'm writing it down because it's exactly the kind
of scary-looking number that makes you jump to a conclusion.

Wrong guess 2: the partition table is gone again
================================================

This wasn't the first time a drive of mine had vanished from Finder. Years ago
the same thing happened after a bad eject: no icon, ``diskutil`` hanging,
nothing mounting. That time the partition table had been marked as deleted, and
a tool called TestDisk rebuilt it in ten minutes.

The symptoms were identical, so I very nearly reached for TestDisk again. That
would have been a mistake, and possibly a destructive one. TestDisk works by
rewriting the partition table, and this time the partition table was fine.

The proof was already on my screen. macOS had read the partition table (the
GPT), created a device for the partition, worked out that it was exFAT, and
read its label, ``WD_BLACK``. It can't do any of that with a damaged partition
table. Later on, ``fsck_exfat`` even printed the path of a file four folders
deep, which wouldn't be possible either.

So the symptoms matched the old incident exactly, and the cause was something
else.

The actual culprit
==================

The problem turned out to be a process, not the disk. I listed every process
that was stuck waiting on something:

.. code:: bash

    ps -axo pid,stat,wchan,etime,comm | awk '$2 ~ /^[UD]/'

.. code:: text

    2749 Us  03:53  .../com.apple.fskit.exfat.appex/Contents/MacOS/com.apple.fskit.exfat

The ``U`` in the second column stands for "uninterruptible sleep". The process
is waiting for something and nothing can wake it up. And this particular
process is the part of macOS that handles exFAT drives. It had been stuck like
that since boot. While it was stuck, ``diskarbitrationd`` was stuck waiting for
it, which is why every ``diskutil`` command hung and why Finder had nothing to
show.

Here is what was going on. An exFAT drive carries a small flag, usually called
the dirty bit, that says "I wasn't ejected cleanly, check me before you trust
me". If the drive loses its connection in the middle of a write, that flag
stays set.

In older versions of macOS, exFAT support lived inside the kernel. macOS 26
moved it out into FSKit, which lets a filesystem run as an ordinary program
outside the kernel. On my Mac, when that new exFAT program met this drive with
its dirty bit set, it didn't fail with an error. It deadlocked. There was no
dialog and no log message, just a stuck process and silence.

I have only seen this on one Mac and one drive, so I can't say it happens with
every dirty exFAT volume. What I can say is that it was repeatable here. I
rebooted, plugged the drive in with nothing else running, and it froze again
within seconds. And as you will see below, once the dirty bit was cleared, the
same program mounted the same drive without any trouble. So restarting
``diskarbitrationd`` was never going to help. It would only have got stuck
again.

Getting around it
=================

The good news is that the old exFAT mount tool, the one that uses the kernel,
still ships with macOS. Before relying on it, I wanted to be sure it really
didn't go through FSKit, so I looked at which libraries it loads:

.. code:: bash

    otool -L /System/Library/Filesystems/exfat.fs/Contents/Resources/mount_exfat

.. code:: text

    /usr/lib/libutil.dylib
    /System/Library/Frameworks/CoreFoundation.framework/.../CoreFoundation
    /System/Library/Frameworks/IOKit.framework/.../IOKit
    /usr/lib/libSystem.B.dylib

FSKit isn't in that list, so this tool takes a completely separate path. I
killed the stuck process, made a folder to mount the drive on, and mounted it
read-only:

.. code:: bash

    sudo killall -9 com.apple.fskit.exfat
    sudo mkdir -p /Volumes/wd
    sudo /sbin/mount_exfat -o ro /dev/disk4s1 /Volumes/wd

macOS popped up a dialog saying it couldn't repair the disk, and that I should
back up my files and reformat it. It reads like bad news, but the sentence that
matters in it is "You can still open or copy files on the disk". And sure
enough:

.. code:: text

    /dev/disk4s1 on /Volumes/wd (exfat, local, read-only, noowners)

All 3.8 TB was there and readable, and every file was intact.

The repair
==========

A read-only mount is enough to copy data off the drive, but I wanted to write
to it again. For that the dirty bit has to be cleared, and the only thing that
clears it is ``fsck_exfat``, the filesystem checker. I always do a dry run
first. The ``-n`` flag answers "no" to every repair it offers, so it only
reports what it finds:

.. code:: bash

    sudo fsck_exfat -n /dev/rdisk4s1

.. code:: text

    ** Checking main boot region.
    ** Checking file system hierarchy.
       Cluster chain for /Data/iPhone Photos/May 2026/IMG_8979 1.MOV
       overlaps a previously allocated cluster (1145496).
       Inconsistency is beyond the end of file.
    Truncate? NO

It found one problem: cross-linked clusters. A cluster is the unit of space
exFAT hands out to files, and here two files both claimed the same one. That is
the classic result of a write being cut off halfway.

The line that matters is ``Inconsistency is beyond the end of file``. It means
the overlap sits past the end of the video's recorded size, so cutting it off
(the "Truncate?" question) throws away nothing real. If that line had been
missing, the two files would have been sharing real data, and one of them would
have lost part of its content.

Then I ran it for real, with ``-y`` to say yes to the repairs, and
``caffeinate -i`` so the laptop couldn't go to sleep in the middle of it:

.. code:: bash

    caffeinate -i sudo fsck_exfat -y /dev/rdisk4s1

``fsck_exfat`` doesn't show progress. It only prints when it finds a problem,
so a quiet terminal is good news, but it also tells you nothing about how far
along it is. I watched it from the outside instead:

.. code:: bash

    ps -axo pid,etime,time,comm | grep fsck_exfat   # elapsed vs CPU
    iostat -Id disk4                                # cumulative MB read

After 21 minutes it had used only 10 seconds of CPU. That told me it was
spending its time waiting on the disk, not spinning in a loop. Comparing the
``iostat`` numbers between checks gave a steady 36 MB/s.

Wrong guess 3: this will take 29 hours
--------------------------------------

This is the wrong guess I'd most like to take back. The read rate was perfectly
steady, at exactly 1 MB per read, and I took that to mean it was reading
through the entire 3.8 TB of used space. At 36 MB/s that works out to 29 hours,
so I told myself to come back the next day.

It finished in under four hours, after reading only 391 GB. ``fsck`` reads
ahead heavily, so the number of bytes it has read tells you nothing about how
much work is left. How long it takes depends on how many files there are, not
on how big the drive is. My estimate was off by about ten times, and it was
built on a number that looked reassuringly precise.

There was a much simpler way to know it was done. ``diskutil list`` hangs for
exactly as long as the drive is dirty. The moment it starts returning
instantly, the dirty bit is gone:

.. code:: bash

    diskutil list external          # returns immediately = repaired
    diskutil mount disk4s1

.. code:: text

    /dev/disk4s1 on /Volumes/WD_BLACK (exfat, local, nodev, nosuid, noowners, noatime, fskit)

There is no ``read-only`` in those flags, so the drive was mounted read-write.
Notice the ``fskit`` at the end too: this is the same FSKit handler that had
been deadlocked all night, now working normally. I didn't want to trust the
flags alone, so I wrote a file and deleted it:

.. code:: bash

    echo test > /Volumes/WD_BLACK/.writetest && rm /Volumes/WD_BLACK/.writetest

Part two: 27 GB turned into 310 GB
==================================

With the drive working again, I started copying my ``Downloads`` folder onto
it. The folder is 27 GB. The copy ran for hours, and the free space on the
drive went down by **310 GB**.

To find out why, I wrote a one-byte file to my internal disk and another to the
external drive, and asked how much space each one really takes up:

.. code:: bash

    printf 'x' > /tmp/tiny.txt
    printf 'x' > /Volumes/WD_BLACK/.tiny.txt
    du -k /tmp/tiny.txt /Volumes/WD_BLACK/.tiny.txt

.. code:: text

    4       /tmp/tiny.txt                    # APFS
    1024    /Volumes/WD_BLACK/.tiny.txt      # exFAT

Those sizes are in kilobytes. A one-byte file takes 4 KB on my internal APFS
disk and a full megabyte on the exFAT drive. The drive's settings confirmed it:

.. code:: bash

    diskutil info disk4s1 | grep "Allocation Block Size"
    # Allocation Block Size:     1048576 Bytes

The drive hands out space in 1 MB pieces, and a file can't take less than one
piece. So a 2 KB file uses 1 MB. My Downloads folder has 119,473 files, and
118,242 of them are smaller than 1 MB. Those needed about 118 GB of disk for
maybe 3 GB of actual data.

It gets worse. exFAT can't store the extra metadata macOS attaches to files
(extended attributes), so macOS writes a hidden companion file, with a name
starting with ``._``, next to each file to hold it. Every one of those
companion files took its own 1 MB piece as well.

None of this is a bug. exFAT keeps a table with one 4-byte entry for every
cluster on the drive, so the smaller the clusters, the bigger the table:

.. code:: text

    cluster     clusters on 5 TB      table size
      4 KB      1.22 billion          ~4.9 GB
    128 KB      38 million            ~153 MB
      1 MB      4.8 million           ~19 MB

A 4.9 GB table is unusable, so on a big drive exFAT gives up space efficiency
to keep the table small enough to load. APFS avoids the problem by keeping
track of files differently. Instead of one entry per block, it records "start
here and carry on for this many blocks", so it can keep small 4 KB blocks
without a giant table.

The 1 MB setting was my own doing. I formatted this drive on Windows years ago
so that both my Windows machine and my Mac could read it. That was the right
call at the time. I don't own that Windows machine any more, and I had never
gone back and questioned the choice.

The fix was to stop writing 119,473 small files and write one big one:

.. code:: bash

    tar -cf "$DEST/downloads_full.tar" -C ~ Downloads

That took 28 minutes and produced a single 28.6 GB file.

Checking the backups, because an unchecked backup isn't a backup
================================================================

I was doing all of this because the laptop was about to go in for a repair, so
"it's probably fine" wasn't good enough. I gave every archive two checks: read
it from start to finish, and compare what's inside against the original folder.

The checks paid off straight away, by catching a mistake of my own. One ``tar``
run had been interrupted, and it left behind a 604 MB file that looked like a
perfectly good backup. Listing the top-level folders inside it told a different
story:

.. code:: bash

    tar -tf "$DEST/desktop_docs.tar" | awk -F/ '{print $1}' | sort -u
    # Desktop        <- Documents entirely absent, archive truncated

Permissions caught me out as well. macOS won't let a terminal read Desktop and
Documents until you give it Full Disk Access in System Settings. When ``tar``
hits a folder it isn't allowed to read, it prints one line, carries on with the
rest, and still exits as if everything went fine:

.. code:: text

    tar: Documents: Couldn't visit directory: Operation not permitted

That line means nothing from Documents went into the archive, and it's very
easy to scroll past.

The biggest archive was 166 GB, and reading all of it took 90 minutes. I only
needed to confirm that two particular folders had made it in. ``tar`` writes
folders in the order you list them on the command line, and those two were
last, so they had to be at the end of the file. I read just the last 3 GB and
searched it for their paths:

.. code:: bash

    SZ=$(stat -f %z code.tar); SKIP=$(( SZ/1048576 - 3000 ))
    dd if=code.tar bs=1m skip=$SKIP 2>/dev/null \
      | grep -a -o -E '(dotfiles|scratchpad)/[A-Za-z0-9._/-]{0,60}' \
      | sort -u

That took 75 seconds instead of 90 minutes, and it found 7,172 paths from one
folder and 463 from the other.

For the final check, I compared the actual lists of files, not just how many
there were:

.. code:: bash

    ( cd ~ && find Downloads -type f | sort ) > /tmp/src.txt
    grep -v '/$' /tmp/archive_list.txt | sort   > /tmp/arc.txt
    comm -23 /tmp/src.txt /tmp/arc.txt | wc -l     # 0 missing

Nothing was missing. The archive did have 18 *more* entries than the source
folder, though, and my first, simpler check (are the two counts equal?) had
reported that as a failure. The extras were symlinks inside Python virtualenvs:
``find -type f`` skips symlinks, but ``tar`` includes them. The backup was
right and my check was wrong, which is a good reason to compare the lists
themselves and not just the totals.

While I was at it, I also looked for git repositories with no remote, meaning
code that had never been pushed anywhere. There were sixteen, and that laptop
held the only copy of each:

.. code:: bash

    find ~ -maxdepth 3 -name .git -type d | while read g; do
      r=$(dirname "$g")
      [ -z "$(git -C "$r" remote)" ] && echo "NO REMOTE: $r"
    done

What I am changing
==================

**Clean the port first.** What started all of this was lint packed into a USB-C
port. It made the connector wobble, and the drive lost its connection in the
middle of a write. exFAT has no journal, which is the log other filesystems use
to finish or undo an interrupted write the next time they are mounted. On exFAT
an interrupted write just stays half done. Everything else in this post
followed from that. It's the same physical cause as my TestDisk incident years
ago, with different damage. Repairing the filesystem without cleaning the port
would only have bought me some time.

**APFS on everything.** Every problem here comes back to exFAT: no journal,
1 MB clusters, the ``._`` companion files, and the FSKit deadlock. I kept exFAT
so that Windows could read the drive, and I haven't needed that in years. I
might need it once every five years, and when that day comes, ``apfs-fuse`` on
Linux or a USB stick will cover it. That isn't worth living with a filesystem
that can't recover from a crash.

**Keep a second copy.** The real near miss wasn't the corruption. It was that
3.8 TB of data existed in exactly one place. I got everything back only because
the data happened to still be there, and that is luck, not a plan.

**Always check the backup.** I almost sent the laptop to a repair shop trusting
a truncated 604 MB archive and a backup that permissions had quietly left two
folders out of. I caught both by counting what was inside, not by glancing at
the files.

A power problem, a deleted partition table and a 29 hour scan all sounded
reasonable. I argued for each of them with confidence, and all three were
wrong. The checks that moved things forward, ``diskutil info``, ``otool -L``,
and ``du -k`` on a one-byte file, took a few seconds each.
