# Blog style guide: the post corgi and the post layout

Every post on this blog gets a pixel corgi whose expression fits what the post is about. The corgi is the rotanigroc
character from the asset style guide (`rotanigroc_asset_style_guide.md`, kept outside this repo): a Pembroke Welsh corgi
in chunky rainbow-frame glasses and matte black over-ear headphones, drawn as 16-bit pixel art. This guide covers how the
blog uses that character. The asset guide stays the source of truth for the character itself.

## 1. What the corgi is for

The corgi tells a reader the mood of a post before they read a word: a fire, a puzzle, a lock, a nap. It is decoration,
not content. A post must make sense with the image missing, and the corgi never carries a fact the text does not.

- One corgi per post, no more.
- Match the **outcome or the trouble** the post is about, not its technology. A post about a GPU that was pegged gets the
  corgi next to a smoking PC, whatever the GPU was doing.
- Keep the tone of the character: calm and capable, even when things are on fire. No gore, no anger, no mocking of
  people or vendors.

## 2. Where it goes

The corgi sits at the right end of the post header, **perched on the rule under the title**, the way the error-page
corgis sit on top of their status digits. `_layouts/post.html` places it, and `assets/main.scss` (`.has-corgi`) draws
the rule and sizes it:

| Screen | Corgi height | Placement |
|---|---|---|
| Wider than 600 px | 120 px | Right of the title and date, bottom edge on the rule |
| 600 px or narrower | 88 px | Below the title and date, right-aligned on the rule |

The home page post list shows the same corgi, smaller, at the right of each entry and sitting on a rule under it
(`_layouts/home.html`, `.post-list > li.has-corgi`): 64 px tall, 52 px on phones. There it gets empty alt text, because
the post title beside it already names the entry.

## 3. Picking a pose

Pick the pose whose situation matches the post, and reuse poses freely: a reader sees one post at a time. There are two
families. **Cut-outs** were cut from the error-page badges with the status digits cropped off, so they have a straight
bottom edge. **Stickers** come from the reaction sticker sheets: die-cut sitting poses with a white outline all round.
Both sit on the header rule and can be mixed across posts.

### Cut-outs

| Key | Pose | Use it for | Posts using it |
|---|---|---|---|
| `at-the-laptop` | Typing on a laptop at the night-time desk (the avatar, round) | Calm build-outs; anything run on a laptop | Local AI on an M1 laptop |
| `puzzled` | Scratching its head under a question mark | Mystery bugs, symptoms with no obvious cause | Couch gaming audio dropouts |
| `keycard` | Holding up a key card beside a rejected badge | Sign-in, identity, scoped credentials | One sign-in for admin pages; Secrets for agents |
| `guard` | Security cap, padlock shield | Locking things down: firewalls, isolation, guardrails | Staging a firewall zone; Guardrails for AI agents |
| `magnifier` | Peering through a magnifying glass | Investigation, triage, signal from noise | CVE alerts that mean something |
| `on-fire` | Alarmed beside a smoking PC tower | Outages, overloaded hardware | NVR tuning |
| `blueprint` | Studying a blueprint by a construction barrier | Building something new from a plan, test rigs | Testing a hobby OS without a KVM |
| `patch-cables` | Two unplugged cables with a spark between them | Broken links: network paths, mounts, gateways | Tiered video storage |
| `asleep` | Asleep beside an hourglass | Jobs that run while nobody watches, timeouts | (none yet) |

### Stickers

| Key | Pose | Use it for | Posts using it |
|---|---|---|---|
| `typing` | Typing fast on a keyboard | Config changes, scripting, lots of small edits | Old vs New |
| `upgrade` | Wrench beside a green v2.0 arrow | Patching, upgrades, migrations, version bumps | Auto-patching a cluster |
| `key-and-shield` | Holding a key beside a padlock shield | Secrets, vaults, credentials at rest | Self-hosted secrets server |
| `success` | Waving a checkmark flag | A drill, test or rollout that passed | Disaster-recovery drill |
| `planning` | Hard hat, clipboard with a flowchart | Rehearsals, runbooks, plans written before the change | Rebuild test |
| `waiting` | Chin in paws beside an hourglass | Stuck queues, hangs, things that never finish | Taming the *arr stack |
| `investigating` | Magnifying glass under a question mark | Open questions, digging for a cause | (none yet) |
| `panicking` | Shocked beside a smoking, sparking PC | Something just broke, live incidents | (none yet) |
| `flashlight` | Shining a light into a dusty, cobwebbed PC | Legacy systems, old hardware, archaeology | (none yet) |
| `idea` | Looking up at a lit light bulb | A trick or insight that made it click | A style guide for Nano Banana |
| `coffee` | Sipping a steaming mug | Calm wrap-ups, quiet maintenance, "it just works" | (none yet) |
| `cheering` | Both paws up among sparkles | Wins, launches, milestones | CraftPane runs DOOM |
| `analyzing-charts` | Magnifying glass over bar charts and a dashboard | Benchmarks, measurements, results compared side by side | CraftPane against Windows |
| `lifting` | Straining under a barbell, sweating | Heavy lifts: big migrations, hard upgrades, load tests | (none yet) |
| `treadmill` | Running on a treadmill | Loops and retries, soak tests, work that runs in place | (none yet) |
| `stopwatch` | Coach with stopwatch and clipboard | Timing, latency, measuring before and after | (none yet) |
| `flexing` | Flexing among sparkles | Hardening, more capacity, a system that got stronger | (none yet) |
| `jump-rope` | Skipping rope, grinning | Drills and routine practice | (none yet) |
| `worn-out` | Panting with a towel and water bottle | Long slogs, marathon debugging sessions | (none yet) |
| `tuning-gauge` | Wrench on a sparking speed gauge | Performance tuning, turning knobs for speed | (none yet) |
| `pc-build` | Working inside an open water-cooled PC | Hardware builds and upgrades, new machines | A DNS ad blocker nobody has to babysit |
| `rocket-boost` | Turbo badge beside a launching rocket | Big speedups, caches, fast launches | (none yet) |
| `fixing-gear` | Mechanic's visor, fixing a gear among bolts | Repairs, fixing broken automation | (none yet) |
| `trophy-chart` | Trophy beside a rising chart, confetti | Records and wins backed by numbers | (none yet) |
| `new-year` | Party hat, confetti, noisemaker | Year-in-review and annual wrap-ups | (none yet) |
| `valentines` | Heart-shaped chocolate box, floating hearts | Tools you love, February posts | (none yet) |
| `fourth-of-july` | Sparkler, US flag, fireworks | Independence: leaving a cloud service, self-hosting; July posts | (none yet) |
| `halloween` | Witch hat, jack-o'-lantern | Spooky legacy code, October posts | (none yet) |
| `thanksgiving` | Pilgrim hat, drumstick, pumpkin pie | Thank-you posts, credits to projects, November posts | (none yet) |
| `christmas` | Santa hat, decorated tree, gift | December posts, gifts and holiday-season builds | (none yet) |

When two poses fit, choose the one that matches the post's title. When none fits well, use `at-the-laptop` or `coffee`
and add a new pose later (section 6).

## 4. Adding a corgi to a post

Add one line to the post's front matter, using a key from the table above:

```yaml
---
title: "Your Title"
date: 2026-11-05 14:30:00 -0600
corgi: magnifier
---
```

The key must exist in `_data/corgis.yml`; an unknown key shows no corgi rather than a broken image. Leaving `corgi` out
is allowed, but every published post should have one.

## 5. Image rules

These follow the asset guide's colours and outline rules, adapted to a blog header.

- **Format:** PNG with a transparent background. No baked-in background colour, so one file works in light and dark mode.
- **Outline:** the 2 px (at render size) solid white outline from the asset guide around the whole figure and its props.
  It is what keeps the black headphones visible on the dark theme.
- **Bottom edge:** the image ends at the corgi's lowest point, so it sits on the header rule. Cut-outs are cut straight
  across there; stickers end at their paws. Props that stand on the ground (a PC tower, an hourglass) rest on that line.
- **No text in the image.** No status codes, no captions, no `rotanigroc` lettering: the post title is the text.
- **Size:** exactly 240 px tall (shown at 120 px, so it stays sharp on 2x screens), width as the pose needs. Keep the
  file under 150 KB.
- **Name:** `assets/corgis/<key>.png`, where the key is a short lowercase name for the pose, not for a post.
- **Alt text:** describe the pose in one line in `_data/corgis.yml`, starting with "Pixel-art corgi in rainbow glasses
  and headphones". Do not repeat the post title.
- **Palette:** the asset guide's tokens only (fur `#EB8D3D` / `#C4641B` / `#FDF3E7`, headphones `#1E1F24` / `#3A3D47`,
  rainbow frames `#FF4365` to `#00C2FF`). The blog's own colours stay in `assets/main.scss` and are never baked into a corgi.

## 6. Making a new pose

1. Render it with the asset guide's base prompt (section 6), on `#00FF00` chroma green, with the white outline. Leave
   out the status digits and text, and describe the corgi "sitting on a flat ledge along the bottom edge" so the base is
   level. For example: *The corgi is holding a stopwatch and looking pleased.*
2. Key out the green. For a badge or loose art use `key-chroma.py` (homelab-redux, `swag-lan/error-pages-src/`), adding
   `--stroke 7` if the render came out without a white outline. For a sticker sheet, cut it into cells with `split.py`
   and key each cell with `key-sticker.py` (both kept with the art in `Rotanigroc-PixelCorgi/stickers/`). It only
   removes green that is outside the sticker outline or plain chroma, so green props such as the v2.0 arrow, the
   checkmark flag and the shield stay intact.
3. If the render has anything under the corgi (digits, a ledge), crop it off just above, so the bottom is flat.
4. Scale it to 240 px tall, check it on black and on white (no green fringe, outline intact), and save it as
   `assets/corgis/<key>.png`.
5. Add the key, its width and its alt text to `_data/corgis.yml`, and a row to the table in section 3.

The cut-outs in this repo were made from the error-page badges this way, with the status digits and caption cropped off.
The stickers came from the two reaction sheets (`Reaction-Sheet-1.png`, `Reaction-Sheet-2.png`); full-size keyed copies
of all twelve are in `Rotanigroc-PixelCorgi/stickers/`. Three more sheets (fitness, performance and US holidays, 2026-12-04) were cut with `cut.py`; full-size keyed
copies of those eighteen are also in `Rotanigroc-PixelCorgi/stickers/`.

## 7. Post layout: TL;DR first, details folded

A reader sees the TL;DR first and opens only the parts they want. `_layouts/post.html` does this for every post, so a post
needs no special markup:

- **TL;DR box.** The `tldr:` front matter list is shown in a box under the header. Every post must have one.
- **Folded sections.** Every `##` section becomes a `<details>` block, closed by default, with the heading as the
  clickable summary. Text before the first `##` stays open, so keep that intro to a paragraph or two.
- **No Contents list.** The folded headings are the table of contents. Links to `#a-heading` (from this post or another)
  open that section by themselves, an "Expand all sections" button sits above the list, and printing opens everything.
  Everything works without JavaScript except the button.

```yaml
---
title: "Your Title"
date: 2026-11-05 14:30:00 -0600
corgi: magnifier
tldr:
  - "What happened, in one sentence."
  - "What fixed it, or what was built."
  - "The result, with a number if there is one."
  - "The one lesson to take away."
---
```

TL;DR rules:

- Three or four bullets, one or two sentences each. Quote every bullet (Markdown such as `code` works inside).
- Problem, fix or design, result, lesson. A reader who stops after the TL;DR should know what the post found.
- It is not a copy of the Takeaways section: Takeaways are the general rules, the TL;DR is what happened here.
- Same sanitizing rules as the body (see `about.md`).

Keep `##` for sections and `###` for parts inside them. A post with no `##` headings simply shows as one open page.

### Slideshows for image progressions

When a post shows a run of images that build on each other (prompt by prompt, before and after, step by step), put
them in one slideshow instead of a column of images. Single images stay plain Markdown images.

List the slides in the front matter under `slideshows:`, then place the include where the run belongs:

```yaml
slideshows:
  explore:
    - src: /assets/posts/<post>/01-first.webp
      width: 1024
      height: 572
      alt: "What the image shows, for someone who cannot see it"
      caption: "Prompt: \"...\" → what came back."
```

```liquid
{% include slideshow.html slides=page.slideshows.explore label="From four concepts to one look" %}
```

- Every slide needs `alt` text and its real `width`/`height`. The caption says what changed in that step.
- `label` names the slideshow for screen readers. Two to eight slides per show.
- Put the include on its own line with a blank line before and after it.
- Without JavaScript it is a row of images that scrolls sideways; `assets/js/post.js` adds Prev/Next, an "n of m"
  counter and arrow-key support. Swipe works on phones either way.

## 8. Tags

Every post has one to three tags from the short list in `_data/tags.yml`. The home page shows a filter bar built from
that list (with a count per tag), and each post shows its tags as chips under the title. A tag links to the home page
with `?tag=<key>`, which `assets/js/home.js` turns into a filtered list; without JavaScript the whole list shows.

```yaml
tags: [homelab, security]
```

| Key | Label | Use it for |
|---|---|---|
| `craftpane` | CraftPane | The hobby OS: boot, install, desktop, Win32 programs |
| `homelab` | Home lab | Anything run on the home servers and network |
| `ai` | AI | AI agents, local models, image generation |
| `security` | Security | Sign-in, secrets, patching, firewalls |
| `networking` | Networking | VLANs, firewall zones, network paths |
| `cameras` | Cameras | The NVR, detection, recordings |
| `media` | Media | Media server, downloads, gaming audio |
| `storage` | Storage & backups | Storage tiers, mounts, backups and restores |

- Use only keys from `_data/tags.yml`. A key that is not in the file is not shown anywhere.
- Tag the subject, not every tool mentioned: a post about an NVR's storage is `cameras` and `storage`, not `proxmox`.
- Add a new tag only when at least two posts would use it. Add it to `_data/tags.yml` (the file's order is the
  filter bar's order) and to the table above.
