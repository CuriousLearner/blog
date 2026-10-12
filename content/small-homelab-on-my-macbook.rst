Building a small homelab on my MacBook
##########################################
:date: 2026-09-20 09:30
:author: Sanyam Khurana
:category: Experience
:slug: small-homelab-on-my-macbook
:tags: homelab, docker, immich, adguard, tailscale, self-hosting, macos
:summary: I replaced a Kubernetes homelab I barely used with three Docker Compose folders on my MacBook: Immich, AdGuard and Portainer, reachable only from my own devices over Tailscale. Here is the setup and the DNS problems I hit.

**TL;DR:** I run Immich, AdGuard and Portainer on my MacBook with plain Docker
Compose, one folder per service. I share a router with my neighbours, and
Docker's default port publishing exposed all three to them. I now publish the
ports on my Mac's Tailscale address, so only my own devices can reach them.
AdGuard filters DNS for every device on my tailnet without touching the shared
router. The two things that cost me the most time were both DNS: the Mac that
runs AdGuard can't reach it through Tailscale's resolver, and Quad9's encrypted
endpoints kept dropping connections on my network.

----

I wanted to host a few things myself: my photos, an ad-blocker that works at
the DNS level, and some way to manage the containers without doing everything
in a terminal. None of that is unusual. The awkward part is that I already had
a homelab, and it was the wrong one for the job.

The homelab I already had, and didn't need
==========================================

Some months ago I built a "proper" homelab. It was a Kubernetes cluster managed
by ArgoCD, with CloudNativePG running Postgres as an operator, a full
observability stack, network policies, pod security standards and
PodDisruptionBudgets. Terraform sat underneath all of it, and pre-commit and
yamllint checked everything on top.

I'm glad I built it once. It's also complete overkill for running two or three
apps in my house. Every one of those layers solves a problem I don't have at
home: scheduling work across many machines, rolling out updates across a fleet
with no downtime, enforcing policy for a team. At home the thing that actually
goes wrong is "the Mac went to sleep", and no PodDisruptionBudget fixes that.

So this time I gave myself one rule: do the laziest thing that actually works.

homelab-lite: three services, one folder each
=============================================

The whole setup is Docker Compose. Each service gets its own folder, and I
start it by running ``docker compose up -d`` inside that folder::

    ~/personal/homelab-lite/
    |- immich/      -> photo and video server
    |- adguard/     -> DNS ad-blocker
    |- portainer/   -> container management UI

That's all there is. There's no cluster, no operator and no GitOps controller.
When I want a service running, I start it. When I want it gone, I run
``docker compose down``, and the data stays on disk.

Immich, and the part that made me happy
=======================================

Immich is the reason I started this. It's a photo and video server you host
yourself, and it isn't a single container. It needs a server, a
machine-learning service, Redis, and a Postgres build that includes vector
extensions. Their official Compose file wires all of that together, so I used
it as it is.

The feature I like most is external libraries. I didn't have to upload or copy
my photos into Immich. I pointed it at folders I already have and let it scan
them where they are. I mounted those folders read-only, so Immich can look at
my files but can never change them:

.. code-block:: yaml

    volumes:
      - /Users/me/Desktop:/mnt/media/desktop:ro
      - /Users/me/Downloads:/mnt/media/downloads:ro

Then, in the Immich UI, I added ``/mnt/media/desktop`` and
``/mnt/media/downloads`` as import paths and clicked scan. Two things surprised
me, both in a good way:

- It scans subfolders too. I point it at one parent folder and everything
  underneath comes along, so I don't have to list folders one by one.
- It only imports real photos and videos. My Downloads folder is full of PDFs
  and junk files with image-like names, and Immich quietly skipped all of them.

One thing to watch out for: right after a scan, a lot of images showed "error
loading image". That isn't a bug. The scan registers the files instantly, but
the thumbnails are generated afterwards, in the background. My Desktop is full
of HEIC photos, which a browser can't display until Immich has converted each
one to a JPEG. If you open ``Administration -> Jobs`` and wait for the
Thumbnail Generation queue to empty, the errors go away. A few files stayed
broken, which is fair, because they were corrupt and had never been valid
images in the first place.

I'm treating the database as disposable, and I'm fine with that. I plan to move
Immich onto a NAS later, so I'm not attached to the current Postgres data. If I
lose it, I rescan the folders and Immich rebuilds its index. The original
photos are mounted read-only and are never at risk, which is the whole point.

Writing it down so I can rebuild it
===================================

A homelab you can't rebuild is a liability. So the folder is a private Git
repo, and I only commit the parts needed to rebuild it: the Compose files, an
example env file and a README. Everything else is ignored::

    # secrets
    immich/.env

    # runtime data (regenerable)
    immich/library/
    immich/postgres/
    adguard/work/
    adguard/conf/

The ``.env`` file holds the database password, so it never leaves the machine.
The photo library and the database are data the apps create while running, not
configuration, so they stay out of the repo too. What's left is enough to bring
the whole thing back up from scratch.

The problem with a shared router
================================

This is where it got interesting. I share one router with other people in the
building, so we're all on the same ``192.168.2.x`` network. And Docker has a
default behaviour that I had never really thought about.

When you write this in a Compose file:

.. code-block:: yaml

    ports:
      - "2283:2283"

Docker makes that port available on ``0.0.0.0``, which means every network
interface on the machine. On a shared network, that includes the local network
everyone else is on. So my Immich was reachable at
``http://192.168.2.112:2283``, and anyone else on the router could open it in
their browser. The same was true for Portainer on port ``9443``, and Portainer
controls every container I run. This wasn't a theoretical risk. It was an open
door.

Limiting the services to just my Mac
====================================

The fix is one small change per port. I tell Docker to use the loopback
address, ``127.0.0.1``, and nothing else:

.. code-block:: yaml

    ports:
      - "127.0.0.1:2283:2283"

``127.0.0.1`` is the address a machine uses to talk to itself. Nothing outside
the Mac can reach a port that's bound to it, so as soon as I made this change,
my neighbours could no longer see any of my services. You can confirm it with
``docker ps``: the ports column changes from ``0.0.0.0:2283->2283`` to
``127.0.0.1:2283->2283``.

I was surprised that this didn't break anything inside the setup. Immich's
server could still talk to its Postgres and Redis. That's because containers in
the same Compose project talk to each other over their own private network, and
don't use the published ports at all. Publishing a port only decides who can
reach in from outside. So I lost exactly the exposure I wanted to lose, and
nothing else.

The downside is that my own phone couldn't reach Immich any more either,
because my phone isn't the Mac. That's what the next step solves.

Letting my own devices back in with Tailscale
=============================================

I didn't want to open ports on the router or set up port forwarding on a
network I share with other people. I wanted a private network that only my own
devices are on. That's what Tailscale gives me. Every device I sign in joins my
own small network (Tailscale calls it a tailnet) and gets a ``100.x`` address
that only my other devices can reach.

The plan had two parts:

- Publish the apps on my Mac's Tailscale address, not on loopback. My laptop
  and phone can then reach them, and my neighbours still can't, because a
  ``100.x`` address only works inside my tailnet. Someone on ``192.168.2.x``
  has no route to it.
- Leave the router alone for AdGuard. If I changed the router's DNS, I would be
  blocking ads for the whole building, and that isn't my decision to make. I
  give AdGuard to my own devices through Tailscale's DNS settings: I set my
  Mac's Tailscale IP as the tailnet's nameserver and turn on "override local
  DNS". Every device on my tailnet then sends its DNS queries through AdGuard,
  wherever it is, even away from the home wifi. Nobody else is affected,
  because nobody else is on my tailnet.

That's the tidy version, and it's where I ended up, but it didn't work on the
first try. The macOS network extension installed and then sat in "activated
waiting for user" until I approved it in System Settings. After that, the VPN
got stuck on "Connecting" and the extension process refused to start. A reboot
fixed it. There was nothing cleverer to it than that.

Once Tailscale was up, my Mac and my phone both had addresses on the tailnet::

    $ tailscale status
    100.122.89.101  sanyams-macbook-pro-2  macOS
    100.115.210.47  iphone171              iOS

Publishing on the tailnet
=========================

The port change is the same one-line edit as before, with a different address:

.. code-block:: yaml

    ports:
      - "100.122.89.101:2283:2283"

So there are three addresses, and each one means something different.
``0.0.0.0`` is the whole building. ``127.0.0.1`` is this Mac talking to itself.
``100.122.89.101`` is my devices and nobody else's. Tailscale runs on a
WireGuard tunnel, so the traffic is encrypted even though the URL says
``http``. I ran ``docker compose up -d`` in each folder, and ``docker ps``
showed the new setup::

    100.122.89.101:2283->2283/tcp
    100.122.89.101:3000->3000/tcp
    100.122.89.101:9443->9443/tcp

Tailscale's MagicDNS means I don't have to remember that number either.
``http://sanyams-macbook-pro-2:2283`` works on every device I own.

This does add one new way for things to break, and it's worth knowing about in
advance. Tailscale has to be running before the containers start. If Docker is
asked to use an address that doesn't exist yet, it refuses with ``cannot assign
requested address``.

AdGuard gets port 53 back
=========================

DNS turned out to be a pleasant surprise. DNS normally runs on port ``53``, but
I had put AdGuard on port ``5300``, because Homebrew's dnsmasq was already
using ``53`` on my Mac. That was a problem, because Tailscale's nameserver
setting takes a plain IP address with no port. Port ``5300`` was never going to
work with it.

It turns out dnsmasq doesn't take port ``53`` on every address. It listens on
specific addresses only::

    $ netstat -an -p udp | grep '\.53 '
    udp4  127.0.0.1.53
    udp4  192.168.2.112.53

That's loopback and the local network address, and nothing else. The Tailscale
address isn't in the list, because that network interface didn't exist when
dnsmasq started. So ``100.122.89.101:53`` had been free the whole time, and
AdGuard could simply use it:

.. code-block:: yaml

    ports:
      - "100.122.89.101:53:53/tcp"
      - "100.122.89.101:53:53/udp"

So I now have two DNS servers on one machine, both on port ``53``, and they
don't clash, because each one listens on a different address. It's obvious in
hindsight. It also meant I didn't have to stop dnsmasq, which would have broken
the local development domains that depend on it.

The DNS server can't use its own DNS
====================================

With AdGuard set up, I turned on "Override local DNS" in the Tailscale admin
console and pointed the tailnet at ``100.122.89.101``. My Mac lost DNS
immediately, and completely. ``ping github.com`` said "cannot resolve", browser
tabs hung, and ``dscacheutil`` stopped returning anything at all.

The confusing part was that AdGuard was perfectly healthy the whole time::

    $ dig @100.122.89.101 github.com +short
    140.82.112.3

If I asked the server directly, it answered instantly. The server was fine. The
route to it was what broke. With the override on, the Mac sends its DNS queries
to Tailscale's own resolver at ``100.100.100.100``, and that resolver forwards
them to the nameserver I configured, ``100.122.89.101``. But that address is
the Mac itself. The query goes into the tunnel looking for a machine it's
already on, and never comes back.

So the one machine that runs the DNS server is the one machine that can't reach
it through Tailscale. It has to opt out of the tailnet's DNS settings::

    tailscale set --accept-dns=false

That brought DNS back on the Mac. It changed nothing for my other devices,
because the tailnet settings still point them at AdGuard. But it also meant the
machine I use the most was now the only one with no ad-blocking, which is a
silly place to stop. The fix is to skip Tailscale's resolver and point the Mac
straight at AdGuard, using the same address that worked in the ``dig`` command
above::

    networksetup -setdnsservers Wi-Fi 100.122.89.101

And that works. An ad domain now resolves to nothing::

    $ dscacheutil -q host -a name doubleclick.net
    name: doubleclick.net
    ipv6_address: ::

I added one more thing, because that address only exists while Tailscale is
running. If the Mac's only nameserver can disappear, then a Tailscale outage
doesn't just turn off ad-blocking. It leaves the Mac with no working DNS at
all. So I added the router as a second entry::

    networksetup -setdnsservers Wi-Fi 100.122.89.101 192.168.2.1

AdGuard still answers first, and after the change the ad domain was blocked on
eight tries out of eight. That is a quick check and not a guarantee about how
macOS picks between the two servers. The trade-off is that the fallback is silent. If
AdGuard stops answering, everything keeps working, nothing is filtered, and
nothing tells me. I'd take that over a laptop with no DNS, but it is a real
trade-off and not a free win.

The upstream that quietly didn't work
=====================================

Then websites started failing at random. Amazon wouldn't load, then the App
Store, then WhatsApp media, then Mullvad. Each one worked when I tried again,
which is the worst kind of bug, because it happens just rarely enough that you
blame the website.

The cause was AdGuard's upstream, which is the DNS server AdGuard itself asks
when it doesn't already know an answer. The setup wizard had left me on Quad9
using DNS-over-HTTPS, and the container log was full of the same line::

    [error] dnsproxy: exchange failed upstream=https://dns10.quad9.net:443/dns-query
      question=";www.amazon.ca. IN A" err="... : unexpected EOF"

"unexpected EOF" means the HTTPS connection was cut off in the middle of a
request. I didn't want to guess, so I measured it. I sent five requests to each
endpoint I might use::

    https://dns10.quad9.net/dns-query        0/5 ok
    https://dns.quad9.net/dns-query          0/5 ok
    https://cloudflare-dns.com/dns-query     5/5 ok
    https://dns.google/dns-query             5/5 ok

Five requests is a small sample, but zero out of five against five out of five
on the same network, together with the errors in the log, was enough for me.
Quad9 over HTTPS wasn't slow from here, it just never succeeded. Plain UDP to ``9.9.9.10`` was fine, so Quad9 itself is
reachable. Only its encrypted endpoints get cut off. Next I tried Quad9's
DNS-over-TLS endpoint. It connects cleanly when you test it once, and then
drops connections under real traffic with the same ``EOF`` error. That made two
attempts and two dead ends, and both looked healthy if you only tested them
once.

So the upstream is Cloudflare now. I retested twenty domains that had been
failing, and all twenty resolved, with no upstream errors in the log so far. I would
have liked to stay on Quad9, but I can't use a resolver that can't hold a
connection open.

I should also say what this did *not* fix. Facebook was stuck on its loading
screen through all of this, and I assumed it had the same cause. It didn't.
When I pointed the Mac back at the router's DNS, with AdGuard completely out of
the picture, Facebook was stuck in exactly the same way. It fixed itself a few
minutes later. The most likely explanation is that Chrome was still holding on
to dead connections and cached lookups from the period when DNS really was
down. So there were two broken things at the same time, and the more visible
one had nothing to do with the change I had just made.

When a DNS server is broken, you notice within seconds. When its *upstream* is
broken, it looks like a flaky internet connection. I checked the wifi, the
browser and the websites long before I thought of reading the log of the thing
I had installed the day before.

Where it stands
===============

Immich, AdGuard and Portainer are all running. I can reach them from my laptop
and my phone over the tailnet, and from nowhere else. My neighbours see
nothing. Ads and trackers are blocked on every device I own, at home or on
mobile data, and I never touched the shared router.

I have two blocklists turned on, AdGuard's own DNS filter and OISD Big, with
around 427,000 rules between them. About a quarter of all DNS queries from this
machine now get blocked. I stopped at two lists on purpose. Adding more mostly
adds duplicates, and on the day a website breaks, I want a short list of
suspects and not fifteen.

There are two caveats, and they come down to the same thing. While this Mac is
asleep, the tailnet has no DNS server, so my phone's DNS stops working too. And
the whole setup lives on a laptop that gets closed. The answer to both is a
machine that stays awake. That's the NAS, and it's what I'm doing next.

The lesson I keep relearning is that the small version isn't only less work to
build. It's also less work to run. I have a Kubernetes homelab that I'm proud
of and barely touch, and a twenty-line Compose homelab that I actually use.
