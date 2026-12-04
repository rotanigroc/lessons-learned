---
title: "CraftPane Against Windows: Benchmarking a Hobby OS with the Phoronix Test Suite"
date: 2026-12-03 17:30:00 -0600
tags: [craftpane]
corgi: analyzing-charts
tldr:
  - "I now run real Phoronix Test Suite profiles on CraftPane and the same programs on Windows 10 on the same laptop, and a Grafana board shows CraftPane as a percentage of Windows."
  - "32 of the 41 tests in the Windows baseline give a result on CraftPane. CPU-bound tests are now within 5 percent of Windows or ahead; file writes, Lua's string and file cases, most Win32 calls, and eight tests that do not run are the gaps."
  - "The first numbers were 30 percent slow for a reason that had nothing to do with the code under test: CraftPane never asked the CPU for turbo. A control benchmark caught it, and three kernel changes took the clock from 2.2 to 3.2 GHz."
  - "Run a control benchmark first, and do not trust any other number until it matches the reference."
---

Since [CraftPane ran DOOM]({% post_url 2026-11-16-craftpane-runs-doom %}), the question changed from "does it run" to "how well does it run". To answer that I wanted numbers someone else designed, not numbers from my own test programs. So CraftPane now runs real [Phoronix Test Suite](https://www.phoronix-test-suite.com/) (PTS) profiles, the same programs run on Windows 10 on the same laptop, and a Grafana dashboard puts the two side by side.

This post is where that stands after its first few days, where CraftPane is far from what I expected, and the gotchas on the way.

## The setup

PTS itself is a PHP program, and CraftPane cannot run PHP. So the PTS side runs on my Mac, and only the benchmark program runs on CraftPane:

```text
Mac:       fetch the profile (XML + its Windows .exe) -> stage the programs and a run list
CraftPane: run X.EXE <PTS arguments>   (over SSH on the laptop, or in QEMU)
Mac:       parse the output with the profile's own result parser -> PTS result file, CSV
           push -> Pushgateway -> Prometheus -> Grafana
```

The same stage (same program files, same arguments, same number of runs) also runs on Windows 10 over SSH. The laptop boots one OS or the other from the network, so both sides run on the same CPU, memory and SSD.

A profile can run on CraftPane only if it lists Windows as supported, ships a Windows download, and its install script is a plain `X.exe ARGS > log` line. Of the 556 current PTS profiles, 28 pass those rules, and 16 of those need a GPU. So I added a few profiles of my own in the same format: a control benchmark, a file I/O test, Lua, a Win32 call timer, a GL triangle test and a DOOM timedemo.

What is "expected" here is simple: **Windows on the same machine**. Every row on the board is CraftPane's result divided by Windows' result, turned so that higher is always better. 100 means "as fast as Windows".

## Where CraftPane stands

Numbers from the dashboard's own queries, laptop on bare metal, CraftPane 0.1.973 against Windows 10 22H2, mean of 3 runs each.

| Stat | Value |
|---|---|
| Tests in the Windows baseline | 41 |
| Tests that give a result on CraftPane | 32 |
| Geometric-mean score of the tests that run (Windows = 100) | 20.7 |
| Sessions marked invalid | 1 |

The score of 21 looks bad, and it is not the headline. It comes from two groups of rows: file I/O and Win32 calls. The CPU-bound programs are at par. Here is every row:

![Horizontal bar chart of CraftPane speed as a percentage of Windows for each test. Unbuffered file reads are 134 to 242 percent, Win32 Sleep(1) 124 percent, Lua loops, primesieve, Lua sort and crafty 96 to 106 percent, file writes 13 to 86 percent, Win32 calls mostly 0.6 to 40 percent, Lua fread 14, Lua strings 3 and Lua fwrite 1 percent. Five warm file reads are 4 to 12 percent and marked as a design choice. Eight tests do not run, and the GL test ran but its session failed the timing check.]({{ '/assets/posts/craftpane-pts/01-percent-of-windows.webp' | relative_url }})

The PTS profiles and the CPU-bound cases:

| Test | Windows | CraftPane | CraftPane as % of Windows |
|---|---|---|---|
| primesieve 1e10 (seconds, lower is better) | 0.757 | 0.717 | 106 |
| crafty chess bench (nodes/s) | 5.42M | 5.19M | 96 |
| Lua loops (ops/s) | 44.6M | 47.5M | 106 |
| Lua sort (ops/s) | 1.86M | 1.90M | 102 |
| Lua strings (ops/s) | 987,286 | 26,035 | **3** |
| Lua fwrite (MB/s) | 2,285 | 23.5 | **1** |
| Lua fread (MB/s) | 1,189 | 168 | **14** |

File I/O (FBENCH, 16 MiB file):

| Case | Windows MB/s | CraftPane MB/s | % of Windows |
|---|---|---|---|
| write 4 KiB | 166 | 22.0 | **13** |
| write 64 KiB | 290 | 155 | 54 |
| write 1 MiB | 289 | 249 | 86 |
| unbuffered read 4 KiB | 66.0 | 160 | 242 |
| unbuffered read 64 KiB | 170 | 249 | 147 |
| unbuffered read 1 MiB | 370 | 245 | 66 |
| unbuffered random read 4 KiB | 25.1 | 33.6 | 134 |
| warm reads (5 cases) | 826 to 4,596 | 34 to 245 | 4 to 12 (by design) |

Win32 calls (W32BENCH, my own timer for single Windows calls; Windows rows run in the logged-on desktop session):

| Case | Windows | CraftPane | % of Windows |
|---|---|---|---|
| Sleep(1) at a 1 ms timer period (sleeps/s) | 511 | 636 | 124 |
| VirtualAlloc and first touch (MB/s) | 4,363 | 1,730 | 40 |
| process start to exit (procs/s) | 178 | 25.6 | 14 |
| mutex wait and release (ops/s) | 2.68M | 288k | 11 |
| thread create and join (threads/s) | 13,506 | 1,001 | **7** |
| StretchDIBits 320x240 to 640x480 (frames/s) | 9,248 | 662 | **7** |
| heap alloc and free (ops/s) | 11.2M | 136k | **1.2** |
| SendMessage round trip (msgs/s) | 12.2M | 97,818 | **0.8** |
| event ping-pong (trips/s) | 170,824 | 1,000 | **0.6** |

The GL triangle test (400 frames through the Mesa software renderer, the same DLL on both sides) gives 63.6 fps on Windows and 64.5 on CraftPane. The CraftPane session fails its timing check (below), so the board leaves that bar out.

And the eight that give no number at all:

| Test | Why it does not run on CraftPane |
|---|---|
| astcenc | The profile runs the AVX2 build. CraftPane does not turn on the AVX register state yet, so the first AVX2 instruction is an invalid-opcode fault. |
| webp | It cannot open its input photo. The file name is long, and CraftPane's file copy over SSH only takes 8.3 names. Behind that, it would need the Windows Imaging Component. |
| jpegxl, ospray | They need the Universal C Runtime (`ucrtbase.dll`), which CraftPane does not provide yet. |
| iozone | A Cygwin build: 172 functions it imports are missing, starting with `ADVAPI32!AccessCheck`. |
| FBENCH raw volume read | Opening a whole volume (`\\.\C:`) is not supported. |
| Win32 PostMessage round trip | CraftPane has `PostMessageW` but not `PostMessageA`. |
| Win32 BitBlt fill | `CreateCompatibleDC` (and the GDI calls around it) are missing. |

One more, LuxCoreRender, fails on Windows too (a DLL its package does not ship), so it is in neither count.

## The biggest differences, and why

**Unbuffered reads, 1.3 to 2.4 times Windows.** Small unbuffered reads are faster on CraftPane, and the 1 MiB case then falls to 66 percent. Why, in both directions, is not yet known: nobody has profiled the read path on either side yet.

**Warm reads, 4 to 12 percent.** Windows serves a file it just read from its cache. CraftPane has no file cache, on purpose, for now. The board shows those rows in their own state ("design choice") and leaves them out of the score.

**Small writes and Lua's file cases, 1 to 14 percent.** Same root area (the file write path, no cache), different sizes. Lua's `fwrite` writes a 64 MiB file 8 times: 0.2 seconds on Windows, about 25 seconds on CraftPane. The exact cause is not yet known; the gap report points at the file system and write path, and the counters around each run are recorded for when I dig in.

**Lua strings, 3 percent.** Lua's string case builds and joins many short strings. It is all CPU and memory, no files. It runs 50 seconds on CraftPane against about 1.5 on Windows. The cause is not yet known. The suspects are the C runtime string functions and the heap, both CraftPane's own, but no profile has been taken of this row yet.

**Win32 waits, 0.6 and 7 percent.** Event ping-pong and thread create-and-join both sit at almost exactly 1,000 per second on CraftPane. That is the scheduler's 1 ms tick: a woken thread waits for the next tick before it runs. Windows does 170,824 trips a second, so it is not waiting for a tick. `Sleep(1)` is the one Win32 row above Windows: CraftPane wakes after about 1.57 ms, Windows after about 1.96 ms.

**Heap, SendMessage and drawing, 0.8 to 7 percent.** Not yet known. These are CraftPane's own heap, message and GDI paths, and none of them has been profiled yet.

**Everything CPU-bound, 96 to 106 percent.** That was not true a day ago. The next section is why.

## Gotcha: the benchmark was measuring the clock, not the code

The first laptop session had every CPU-bound program at about 0.7 of Windows: crafty at 0.71, Lua loops 0.74, Lua sort 0.71, primesieve 0.81. It would have been easy to read that as "CraftPane's code is slower".

It was not the code. Before every session a small control benchmark of my own (CTLBENCH) runs integer, float and memory-copy loops with no OS calls at all. If those loops are slower than on Windows, the machine is running differently, and nothing else in the session can be trusted. The rule: integer and float within 3 percent of Windows, copies within 10, or every row of the session is marked invalid.

The control failed by 30 percent. The laptop's i7 has a 2.2 GHz base clock and a 3.2 GHz one-core turbo. CraftPane never asked for anything, so it ran at the base clock, while Windows on its High performance power plan used the turbo. It took three kernel changes to match it:

![Bar chart of the control benchmark's integer score as a percentage of Windows across four builds: 69 percent at 2.2 GHz with no P-state request, 91 percent at 2.9 GHz after asking for turbo, 95 percent at 3.1 GHz with deep C-states for idle CPUs, and 101 percent at 3.2 GHz with tickless idle, inside the 3 percent band of the control gate.]({{ '/assets/posts/craftpane-pts/02-control-gate.webp' | relative_url }})

| Change | One busy core ran at | Control, integer |
|---|---|---|
| Nothing asked (firmware default) | 2.2 GHz | 69% |
| Every CPU asks for the highest P-state, turbo included | 2.9 GHz | 91% |
| Idle CPUs sleep in deep C-states with `MWAIT` instead of `hlt` | 3.1 GHz | 95% |
| Idle CPUs stop their 1 kHz timer tick (tickless idle) | 3.2 GHz | 101% |

Each step needed evidence. Turbo alone stopped at 2.9 GHz, most likely because idle CPUs waiting in `hlt` still count as active cores, so the CPU only allows its all-core turbo. With `MWAIT` the idle cores went to C7, but the CPU's own limit-reason register still reported turbo being held back. The last cause was the timer: every idle CPU woke 1,000 times a second, so the hardware kept seeing more than one active core. With the tick stopped on idle CPUs, a busy core reached 3.2 GHz and the control passed (integer +0.7 percent, float -0.6 percent).

Then the CPU rows moved together: crafty 0.71 to 0.96, primesieve 0.81 to 1.06, Lua loops 0.74 to 1.06. Not one line of those programs' paths changed.

**Old**

```text
run the benchmarks -> compare with Windows -> "CraftPane is 30% slower"
```

**New**

```text
run the control first -> gate within 3% of Windows -> only then compare the rest
```

## More gotchas

| Symptom | Cause | Fix |
|---|---|---|
| Every laptop row failed the wall-time check (1.8 s of benchmark time against 8.6 s of wall) | The wall time was measured on the Mac around the whole SSH call, which adds 5 to 7 seconds of connection and program load | The kernel times the run itself (`run --ob-time` prints `run: took N ms`) and that is the wall time |
| Rates timed with `QueryPerformanceCounter` read ten times too high | `QueryPerformanceFrequency` said 10 MHz for a 1 MHz counter | The frequency matches the counter |
| Lua's own timings were all zero | `clock()` in CraftPane's C runtime returned 0 | `clock()` counts milliseconds since the runtime started |
| Long QEMU runs failed the wall check | The guest clock counted timer interrupts, which ran 10 to 20 percent fast on a busy host | The clock counts the time-stamp counter's ticks |
| Programs started with one thread on an 8-CPU machine | CraftPane told programs they had one CPU | `GetSystemInfo` and friends report the CPUs that run program threads |
| A whole session landed in a machine group with no Windows rows | New `cpu` output lines also started with `cpu N:`, so the parser counted 16 CPUs instead of 8 | Count only the `cpu N: apic` lines; drop and re-parse the 46 rows |
| A long run line hung the QEMU leg | The harness waited for the echo of an 88-character command, which the terminal had wrapped over two rows | Join wrapped echoes; stop at once on a cut line |
| The first push overwrote its own `test` label | A Pushgateway grouping label replaces the pushed label of the same name | Group by `pts_group`, keep `test` as data |
| Two Windows builds in one baseline | Windows Update ran between two sessions on consecutive days | Every Windows row carries the full build number, and the board shows both |
| A GUI benchmark on Windows over SSH never saw a desktop | SSH programs run in session 0, which has no desktop | GUI rows run as a scheduled task in the logged-on user's session, with autologon set up for the run and removed after it |
| The DOOM timedemo on Windows aborted after about 1,000 frames | The DOOM back end calls `SwapBuffers` after each frame on a window with no OpenGL format. Windows then loads `opengl32.dll`, and from the benchmark folder it found the Mesa copy staged there for the GL test. With Windows' own copy it does not abort, but each frame waits about 60 ms | No DOOM number on either side yet: the bench build will drop the `SwapBuffers` call, and CraftPane must send a GUI program's output back over SSH |
| The "newest" result was the biggest one | `last_over_time` over a range picks a value per series, and `max` then picks the largest build | Comparison panels use an instant read of the newest value |

One thing is open: the GL triangle test reports 6.2 seconds of benchmark time against 9.0 seconds of kernel run time, so the wall check marks it invalid. Cause not yet known.

## How the board is built

The dashboard is generated by a script in the CraftPane repository, not clicked together, so its queries are reviewed like code. A few rules made it readable:

- **One platform at a time.** Bare metal, a Proxmox VM and QEMU are never averaged together. QEMU without KVM swings two to three times for one build, so its numbers live in their own section, labelled "tracks regressions, not speed".
- **Bars, not lines.** A result is one number per run of one build. A bar per build, in run order, with CraftPane blue and Windows orange, shows progress better than a line between sparse points.
- **A test that does not run is a bar of 0**, not a missing bar, and a "Does not run" table gives the reason: the first missing import, the fault, or the clock check.
- **Invalid sessions are counted, not hidden.** They are left out of the percentages, and a stat at the top says how many there are.

## Takeaways

- **Benchmark against the same machine.** A Windows install on the same laptop gave every CraftPane number a meaning. Published numbers from other machines would have hidden the turbo problem entirely.
- **Run a control first, and gate on it.** A loop with no OS calls tells you whether the machine itself is the same. Here it caught a 30 percent error before I blamed the wrong code.
- **Check the timer before you trust the timing.** Four of the gotchas were clocks: the wall time, the performance counter, `clock()`, and a guest clock that ran fast.
- **Let the benchmarks pick the next work.** The gaps are now concrete: file writes, Lua strings, the 1 ms wake-up, AVX state, the Universal C Runtime. Each one has a card and a number to beat.
- **Show what does not run.** Eight zero bars say more about where CraftPane is than the 32 bars that do run.
- **Know what your benchmark loads.** The DOOM timedemo on Windows measured a GL swap from a DLL it picked up from its own folder, not DOOM.
