---
title: "A DNS Ad Blocker Nobody Has to Babysit"
date: 2026-12-15 15:00:00 -0600
tags: [homelab, networking, security]
corgi: pc-build
tldr:
  - "I built a DNS ad and site blocker for a client site that is hard to visit, where nobody can fix it on the spot: two Raspberry Pi 4s in one printed case, on one 12 V plug."
  - "Ubuntu Core and snaps update themselves overnight, one box at a time. The only way in from outside is a tailnet, and a PIN-protected page lets the client pause ad blocking or ask for a site."
  - "The worst bug was quiet: a script read an empty reply as \"no entries\" and added a duplicate DNS rewrite every hour. The same misreading had also switched off a safety check."
  - "An empty answer is a failed read, not an empty list. The design, scripts and print files are public, so you can build one too."
slideshows:
  build:
    - src: /assets/posts/adbox/01-yellow-sled.webp
      width: 1263
      height: 1600
      alt: "A Raspberry Pi 4 screwed to a flat yellow printed sled with vent slots, lying on a green cutting mat"
      caption: "One Pi on its sled. The sled slides into the case, so the board never has to be screwed to a wall you can't reach."
    - src: /assets/posts/adbox/02-red-sled-inserts.webp
      width: 1134
      height: 1600
      alt: "A red printed sled with four brass threaded inserts in its standoffs, above a bare Raspberry Pi 4"
      caption: "The red sled before its Pi goes on: four brass heat-set inserts, one per standoff. The colour is the box's name."
    - src: /assets/posts/adbox/03-inside-from-above.webp
      width: 1600
      height: 900
      alt: "The open yellow case from above: two buck converters behind a wall on the left, and two Raspberry Pis standing on edge on a red and a yellow sled"
      caption: "Looking down into the open case: two buck converters in their own bay on the left, two Pis standing on edge on the right. Power goes in at the top edge of each board."
    - src: /assets/posts/adbox/04-rear-ports.webp
      width: 1143
      height: 1600
      alt: "The back of the yellow case with two Ethernet ports and one round DC power jack below the left one"
      caption: "The back: two Ethernet ports and one power jack. The jack sits low so that no sled has to pass it."
  finished:
    - src: /assets/posts/adbox/05-assembled-box.webp
      width: 1600
      height: 1178
      alt: "The closed yellow case with two network cables and a power lead on the left, vent slots above and below, and a plate with a QR code and a red microSD cover on its side"
      caption: "Assembled and plugged in. The plate on the side has the QR code for the unblock page and a pocket for the spare microSD card."
    - src: /assets/posts/adbox/06-lid-from-above.webp
      width: 1600
      height: 997
      alt: "The lid from above, with two rows of vent slots and the words DNS - do not unplug"
      caption: "The lid. The label is the cheapest reliability feature on the box."
    - src: /assets/posts/adbox/07-underside.webp
      width: 1600
      height: 915
      alt: "The underside of the case with four round black rubber feet and rows of vent slots"
      caption: "Underneath: rubber feet lift the floor vents off the shelf, so cool air comes in below and leaves through the lid."
---

I look after the network at a client site that is hard to visit. The people there want fewer ads and a custom list of sites blocked on every device, TVs included. They don't want to learn what DNS is, and if something breaks, there is nobody on site who can fix it.

So the box had to look after itself. This is what it took to get there, what went wrong on the way, and how to build one from the [public repository](https://github.com/rotanigroc/adbox). "Admin" below means whoever looks after the boxes, which here is me.

One caveat up front: the week of burn-in on my bench started only yesterday, so this is a report on building it, not on a year of running it.

## What it had to do

| Need | What that ruled out |
|---|---|
| Block ads and a custom list of sites for every device | Browser extensions, or anything installed per device |
| Update itself, and survive a bad update | A normal Linux install that waits for someone to log in |
| Keep DNS up if one machine dies | A single Pi. No DNS means no internet, as far as anyone there can tell |
| Be reachable for me, and for nobody else outside | Port forwards and public admin pages |
| Let the client get past a wrong block without calling | An admin login, or "just turn it off" |
| Be repairable over the phone | Anything that needs more than "swap this card" |

DNS filtering has limits, and it helps to know them first. It can only block by name, so ads served from the same name as the content get through, and a device that uses its own encrypted DNS skips it. A blocklist of known DNS-bypass services covers part of that.

## The hardware

Two Raspberry Pi 4s share one case and one power plug. They are named by the colour of their sleds, so on the phone "the red one" is enough.

{% include slideshow.html slides=page.slideshows.build label="From bare Pi to wired case" %}

| Part | Why this one |
|---|---|
| 2 x Raspberry Pi 4B (3 GB and 2 GB) | DNS for one site is almost no load, so the small ones do |
| Stick-on heatsink set per Pi | Passive cooling: no fan to fail or hum |
| 12 V, 2.08 A brick and a panel-mount 5.5 x 2.1 mm jack | One plug for the client to think about |
| 2 x 3-way Wago lever nuts | Split 12 V + and 12 V − to both converters, with levers instead of a solder joint |
| 2 x LM2596 buck converters, set to 5.15 V | One per Pi, so one failed converter takes down one box |
| 2 x right-angle USB-C pigtails | Feed each Pi from its top edge, under the lid |
| 2 x microSD cards and a spare | The spare ships with the box, in a pocket on its side |

```text
12 V brick -> jack -> Wago pair -+-> buck converter (5.15 V) -> USB-C -> red Pi   (DNS1, primary)
                                 +-> buck converter (5.15 V) -> USB-C -> yellow Pi (DNS2, copy)
```

Set and lock each converter's voltage **before** a Pi is connected. Once it is mounted, the adjustment screw faces a wall.

Two Pis don't cover everything. They share a brick, a case and probably a switch, so this protects against a dead card, a dead Pi, a dead converter or a bad update, not against a dead brick.

{% include slideshow.html slides=page.slideshows.finished label="The finished box from the side, above and below" %}

### The case took three designs

The first version had a battery module in it. The second was flat, with two side fans. The current one stands both Pis on edge, which shrank it from about 1.2 litres to 0.7, and lets warm air rise along the boards and out of the lid without a fan. A second lid with a fan mount is in the repo in case a hot room needs it.

There is also a split version, cut into flat pieces that slide together, so that nothing prints tall and the wiring is done with both long sides open. I have not printed that one yet. The case in the photos has the one-piece base.

## The software, and why

| Choice | Why |
|---|---|
| **Ubuntu Core** | The root filesystem is read-only, updates install by themselves, and a failed system or kernel update goes back to the last good boot |
| **Staggered update windows** | Red updates between 03:00 and 04:00, yellow between 04:00 and 05:00, so both are never restarting for updates at once |
| **AdGuard Home** as a snap | One service for blocklists, custom rules and the query log, updated like the rest of the system |
| **adguardhome-sync** | Red holds the settings, and yellow copies them every 10 minutes. I only ever change red |
| **Tailscale** | Remote access with nothing opened on the client's router |
| **Self-chosen fixed addresses** | DNS servers need fixed addresses, and the box moves from my bench to another network. Each box finds a free pair near the bottom of the range and keeps DHCP as well |
| **An hourly reconcile script** | Puts every setting that contains an address back in step with the current addresses |
| **A provisioning script** | Takes a fresh card to a working red or yellow box, and changes nothing on a healthy one |

One thing still doesn't update itself: the container that does the sync. It is on my list, and it is a reminder to ask "what updates this?" about every part, not only the operating system.

### The unblock page

Blocking always breaks something sooner or later. The client scans the QR code on the box, or types a short address, and gets a page with two choices:

- **Allow ads for 15 minutes**, with a PIN. This switches off the ad lists only. The custom list stays on, and the pause ends by itself.
- **Ask to allow a site.** The page lists what was blocked on that device in the last half hour, so nobody has to know that the broken page needed some tracking domain.

A request goes to a Signal group as a message with a short code. I react with a thumbs up or down, or reply yes or no, and the box applies it within about a minute. The message also has approve and deny links that work once, expire after 7 days, and open only from the tailnet.

### No keys to home on a box I don't control

My first version let the box send its message through Home Assistant directly, which meant keeping a Home Assistant token on it. That token would have sat on an SD card at a site I can't get to quickly.

**Old**

```text
box --(Home Assistant token)--> Home Assistant --> Signal
```

**New**

```text
box --(secret for this one webhook)--> relay on the tailnet --> n8n --> Signal group
box --"any decisions for me?" every 30 s--> the same relay
```

The secret on the box can now do one thing: ask for a site to be unblocked. n8n checks each request and limits how many a box can send. The box also fetches its answers, so nothing on my side needs a path into it.

### Watching it from a distance

Each box exposes node-exporter metrics, and Prometheus scrapes them over the tailnet. Alerts cover a box that is down, DNS that stopped answering, heat, a filling SD card and reboot loops. Logs go to Loki the same way. DNS has its own check because "the box is up" and "the box answers" are different facts.

## What went wrong

### An empty reply is not an empty list

Each box makes sure the unblock page's name points at its own address. It reads the list of DNS rewrites from red, and adds its entry if it is missing. Then I found the same entry in the list again and again: yellow was adding another copy every hour.

Ubuntu Core has no `curl`, so the script speaks HTTP through `nc`. It used `nc -N`, which closes the sending side as soon as the request is out. With a reverse proxy (Caddy) in front of AdGuard Home, that early close made the proxy drop the request and answer `200` with an empty body.

**Old**

```sh
reply=$(printf '%s' "$request" | nc -N -w 15 "$host" 80)
# status 200, empty body -> "my entry isn't in the list" -> add it, every hour
```

**New**

```sh
reply=$(printf '%s' "$request" | nc -w 15 "$host" 80)
[ -n "$body" ] || return 1    # every read here returns JSON, so an empty body is a failed read
```

The duplicates were harmless. What else used that function was not. A safety check pauses the sync when red looks freshly installed, so that an empty red can never wipe yellow's settings. It was reading the same empty replies, so it would never have triggered. The visible bug was the lucky part.

### Two requests, one lost

In the first test of the Signal approvals, two unblock requests came in a few seconds apart, and one vanished from the list of open requests. I kept that list in the n8n workflow's own saved state. Two overlapping runs each worked on their own copy, and one overwrote the other.

The fix was to give each request its own row in a table. The lost request could still be closed with the link in its message, which is a good argument for having a second way to do the same thing.

### A port that was free on one box only

Putting the proxy on port 80 meant moving AdGuard Home's admin page to another port. I picked 8080. On yellow, the sync tool already had its own API there, so AdGuard Home didn't start and that box had no DNS for about two minutes.

It now uses a port that is free on both. More usefully, the provisioning script checks that AdGuard Home is running after the change and puts the old setting back if it isn't.

### Port 53 was taken

On Ubuntu Core, `systemd-resolved` already listens on port 53 on the loopback addresses, so AdGuard Home fails with `bind: address already in use`. `/etc` is mostly read-only there, but the drop-in folder is writable:

```ini
# /etc/systemd/resolved.conf.d/adguardhome.conf
[Resolve]
DNSStubListener=no
```

After a restart of `systemd-resolved`, each box resolves its own lookups through its own AdGuard Home.

### What the printer taught me

| Symptom | Cause | Fix |
|---|---|---|
| The Pi's ports ended up about 16 mm too far back | The model placed the sled with a reflection, so the exported file was a mirror image | Export it the right way round, and check one sled before printing two |
| The sled guides were flimsy | They were free-standing posts | A cross wall with a groove for each sled |
| The power jack blocked a sled | It sat in the sled's path | Moved low on the rear wall, under the board |
| The lid screw pads fought the sleds | They stuck out into the same slots | Screw points now hang from the lid, with screws through the side walls |
| The small text on the side plate came out as dashes | 3.2 mm regular type has strokes thinner than a 0.4 mm nozzle can lay down | 3 mm **bold**, thickened to strokes of about 0.6 mm |

![Yellow printed plate with a crisp QR code and the words Scan or go to unblock.home. Two lines of smaller text below are broken into unreadable dashes. A spare microSD card sits in a pocket beside its red swing-out cover.]({{ '/assets/posts/adbox/08-side-plate-first-print.webp' | relative_url }})

That is the first side plate. The QR code scans and the large text is fine, but the two small lines are lost. Stroke width decides whether text prints, not letter height: the replacement type is slightly shorter and much heavier.

## Build your own

Everything is in [rotanigroc/adbox](https://github.com/rotanigroc/adbox). Plan on a soldering iron, a multimeter, a 3D printer and a tailnet you already use.

1. **Print the parts.** PETG or ASA, 0.2 mm layers, 4 walls, no supports. From `case/vertical/one-piece/` you need the base, the lid and two sleds. Print the base and **one** sled first and check the fit. The QR side plate is optional and has its own folder. Files and options are in [`case/vertical/README.md`](https://github.com/rotanigroc/adbox/blob/main/case/vertical/README.md).
2. **Assemble it.** Follow [`ASSEMBLY-GUIDE.md`](https://github.com/rotanigroc/adbox/blob/main/ASSEMBLY-GUIDE.md). Set each converter to 5.15 V with no Pi attached, check the jack's polarity with the meter, then wire and close.
3. **Flash Ubuntu Core** onto both cards and boot each Pi once with a screen and keyboard. That first setup takes your Ubuntu One account, which must already have your SSH key. Section numbers and commands are in [`OS-CONFIGURATION.md`](https://github.com/rotanigroc/adbox/blob/main/OS-CONFIGURATION.md).
4. **Fill in the settings.** Copy [`adbox.env.example`](https://github.com/rotanigroc/adbox/blob/main/adbox.env.example) to `adbox.env` and replace the placeholders: host names, tailnet, SSH user, and the command that reads secrets from your password manager. The file holds references to secrets, never the secrets.
5. **Put your own list in** `filters/custom-rules.txt`. The one in the repo is an example of one client's choices. Paste it into AdGuard Home on red.
6. **Provision each box**, with a dry run first. The script joins the box to your tailnet, installs the snaps, sets up AdGuard Home, the sync and the unblock page, and can be run again at any time.

   ```sh
   scripts/provision.sh <ssh-host> red --dry-run
   scripts/provision.sh <ssh-host> red
   scripts/provision.sh <ssh-host> yellow
   ```

7. **Decide how requests reach you.** The n8n workflow and the relay are not in the repo. Without them the PIN pause still works, but nobody is told when a site is asked for. Any service that accepts a webhook and sends you a message can fill the gap.
8. **Point a router at the boxes.** Red's fixed address is the first DNS server and yellow's the second. Don't add a public resolver as a fallback, because devices will use it and skip the filter. Reserve both addresses in the router, and check that IPv6 isn't handing out another DNS server.
9. **Test it like the client would.** Scan the QR code, pause with the PIN, ask for a site, approve it. Then give the client [`UNBLOCK-HOWTO.md`](https://github.com/rotanigroc/adbox/blob/main/UNBLOCK-HOWTO.md), which is one page without jargon.
10. **Burn it in at home for a week.** Pull the power on each box. Unplug red and check that browsing continues. Wait for one automatic update. Run an hour of CPU stress with the lid on, and use the fan lid if it passes about 70 °C.
11. **Prepare the spare card** with `scripts/provision.sh <ssh-host> spare`, take a backup with `scripts/provision.sh backup`, and ship both the box and the card.

If a card or a Pi's software dies later, the client swaps in the spare and turns the box back on. I run the provisioning script from here, and it takes over the dead box's name, settings and address.

## Where it stands

Both boxes run on my bench: filtering, syncing, taking unblock requests and reporting in. On the first day, nearly idle, the processors sat mostly in the 40s °C.

Some of it is still unproven, and the repo says so where it applies. The week of burn-in started on 14 December, one day before this post, so the boxes have not yet shown that they can run for long without me. The closed-lid stress test is part of that week. The full spare-card swap hasn't been rehearsed from start to finish, the heavier side-plate text hasn't been printed, and neither has the split case. None of that should be found out at the client's site.

## Takeaways

- **An empty read is a failure until proven otherwise.** "I couldn't read the list" and "the list is empty" lead to opposite actions. Make the code tell them apart, above all where it writes or deletes.
- **When a helper is wrong, check everyone who calls it.** The duplicates were cosmetic. The disabled safety check behind the same function was not.
- **Design for the phone call.** Coloured sleds, a label on the lid, a QR code and a spare card in a pocket do more for a remote site than another dashboard.
- **Put as little trust as possible in a box you can't reach.** One narrow secret, no token for anything at home, and a box that asks for its answers instead of being sent them.
- **Give people a safe way around you.** A 15-minute pause with a PIN means a wrong block is a small annoyance, not a support call.
- **Print one before you print two.** A mirrored part looks perfect until you try to fit it.
