Mounting a network drive into Docker on macOS
###############################################
:date: 2026-10-13 21:40
:author: Sanyam Khurana
:category: Experience
:slug: mounting-a-network-drive-into-docker-on-macos
:tags: docker, macos, smb, cifs, immich, self-hosting, debugging
:summary: I tried to attach a 4 TB SMB share to a container on macOS by bind-mounting it from /Volumes. It looked like it worked, then silently stopped. Here is why Docker Desktop cannot pass a network mount through, the volume driver that does work, and the macOS setting that made every Linux client fail authentication.

**TL;DR:** I wanted a container on my Mac to read a 4 TB photo drive shared over
SMB from another machine. Bind-mounting the share from ``/Volumes`` into the
container looks like it works, passes every quick test, and then wedges under
real load, taking the Docker daemon with it. The fix is to stop involving macOS
and let Docker's Linux VM mount the share itself with the ``cifs`` volume
driver. After that I hit a second wall: every Linux client got "permission
denied" while macOS's own client authenticated fine with the same password. The
cause was a checkbox in File Sharing that nobody thinks to look at.

----

I run Immich on my MacBook, which I wrote about in my `last post
<{filename}/small-homelab-on-my-macbook.rst>`_. The best feature in it is
external libraries: instead of uploading photos into the app, you point it at
folders you already have and it scans them in place, read-only. I had been using
it on local folders. The actual archive, about 4 TB of it, lives on a drive
attached to a different machine in the house and shared over SMB.

So the task looked small. Mount the share, hand the path to the container, scan.

The version that looks like it works
======================================

Mount the share on the Mac, then bind-mount that path into the container:

.. code-block:: yaml

    volumes:
      - /Volumes/PHOTOS:/mnt/media/photos:ro

Then check it. I am fairly careful about this, so I checked more than most people
would. The container could list the directory. It could list three levels down.
I picked a real photo and read the first 8 KB out of it, which came back as 8192
bytes. I tried to create a file and got ``Read-only file system``, which is
exactly what I wanted, since the whole point was that the container must never
write to the archive.

Four checks, all green. I added the import paths and started a scan.

The scan found nothing
========================

The log was two lines::

    Starting disk crawl of 5 import path(s) for library b2abc...
    Library b2abc... is empty, no need to check assets

Started and finished in the same second, zero assets imported. The import paths
were stored correctly, so it was not a typo. I went back to the thing I had
already "verified"::

    host      ls on the share        0.387s
    container ls on the same path    timed out after 25s
    container ls on local disk       instant

The share was perfectly healthy on the Mac. The container could no longer see
it at all. Somewhere between my green checks and the scan, the mount had died,
and what killed it was the first real traffic across it.

It got worse. The Docker daemon itself started returning ``500 Internal Server
Error`` for most API calls. ``docker ps`` worked, ``docker logs`` did not,
``docker compose down`` failed halfway. A stuck network mount inside the file
sharing layer had poisoned the daemon, and only restarting Docker Desktop
cleared it.

This is the part worth internalising. Docker Desktop on macOS does not run
containers on macOS. It runs a Linux VM, and every bind mount from your Mac has
to cross a file sharing bridge into that VM. A local folder crosses it fine. A
network mount is a filesystem that can block, time out and retry, and layering
the bridge on top of SMB gives you something that answers small questions
quickly and falls over when asked a real one. A shallow ``ls`` proves nothing.
I had four green checks and a broken mount at the same time.

The version that works
========================

Skip macOS entirely. The Linux VM can speak SMB itself, and Docker's built-in
``local`` volume driver will tell it to:

.. code-block:: yaml

    volumes:
      photos:
        driver: local
        driver_opts:
          type: cifs
          device: "//192.0.2.10/PHOTOS"
          o: "username=youruser,password=${SMB_PASSWORD},ro,vers=3.0,sec=ntlmssp,uid=0,gid=0,file_mode=0444,dir_mode=0555"

and then in the service:

.. code-block:: yaml

    volumes:
      - photos:/mnt/media/photos:ro

The share is now mounted once, by the kernel that actually reads it, with no
translation layer in between. The ``ro`` in the mount options and the ``:ro`` on
the bind are both there on purpose: one tells the SMB client not to request
write access, the other tells the container it cannot write even if the mount
would allow it. The password goes in the environment file that is already
gitignored, next to the database password.

The wall after that
=====================

The mount failed. Every dialect, same error::

    vers=3.0,sec=ntlmssp      permission denied
    vers=3.0,sec=ntlmv2       permission denied
    vers=3.02                 permission denied
    vers=2.1,sec=ntlmssp      permission denied
    vers=3.1.1                operation not supported

The obvious conclusion is a wrong password. It was not. I tested the same
credentials straight against the server with the macOS client::

    $ smbutil view //youruser:password@192.0.2.10
    Share            Type
    PHOTOS           Disk
    ...

Authenticated, shares listed, correct password. So: Apple's client works, every
non-Apple client is refused, same credentials. That shape is a fact about the
server, not about me.

It is this. macOS only stores a password hash that non-Apple SMB clients can use
when you explicitly turn on per-user SMB sharing: System Settings, General,
Sharing, File Sharing, Options, tick "Share files and folders using SMB", then
tick the box next to the account and re-enter its password. Apple's own client
authenticates through a different path and does not need it, which is why
everything looks fine until something that is not a Mac asks to connect.

One checkbox later, the same mount command worked on the first try.

I pinned ``vers=3.0,sec=ntlmssp`` rather than letting it negotiate. SMB 3.1.1 is
not supported by Docker Desktop's VM kernel, and I would rather the mount fail
loudly on a version I chose than quietly renegotiate into the configuration that
had just cost me an hour.

The check I should have run first
===================================

With the mount working I finally counted what I was about to import: roughly
63,000 files.

Immich generates a thumbnail and a preview for every asset. At a few hundred KB
each that is around 22 GB of new files on the boot disk, and the boot disk had
21 GB free. The scan would have filled it, and a full boot disk does not just
stop Immich, it takes Postgres down with it.

Attaching 4 TB of read-only media costs you nothing in storage. Indexing it
does, on the other disk, the one you were not thinking about. Worth doing that
arithmetic before starting the scan rather than during it.

While looking for space I ran ``docker system df`` and found 26 GB of build
cache with nothing using it. Which is its own small lesson about where the free
space on a developer machine goes.

The same failure, one layer down
==================================

A similar thing happened on the machine that hosts the drive. While copying files
off a 5 TB exFAT disk attached to another Mac, a session started over SSH could
not list the volume at all. The same ``ls`` in a local Terminal window on
that Mac worked. Even root got ``Operation not permitted``.

On macOS the disk was fine. The process serving the SSH session had no permission
to read removable volumes. The fix was to grant Full Disk Access to
``sshd-keygen-wrapper`` in System Settings, Privacy and Security. After that the
listing and a write test both passed over SSH. I did not test whether
``sshd-session`` needs the same grant.

It is the same shape as the SMB password. One client worked, another was refused,
and the disk was healthy the whole time. The lesson is to run the test from the
same path the real consumer uses, not from the one that is easiest to reach.

What I would tell someone starting this
=========================================

Do not bind-mount a network share from ``/Volumes`` into a container on macOS.
It will pass your tests and fail in production, which is the worst order for
those two things to happen in. Let the Linux VM mount it with the ``cifs``
driver.

Test under load, not with ``ls``. My four green checks were all cheap questions,
and the mount only broke when something asked an expensive one.

If a remote session cannot see a drive that a local terminal can, look at the
process before you look at the disk. On macOS, that process may need its own Full
Disk Access grant.

When one client authenticates and another does not, stop re-checking the
password. The password is the same in both tests. The difference is the client,
so go and look at what the server offers each of them.

And when a tool you trust starts failing in ways that make no sense, check
whether you broke the tool. I spent a while reading Docker error messages that
were telling me, accurately, that Docker was no longer healthy.
