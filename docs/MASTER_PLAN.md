# MASTER PLAN — Protocol Emulator ASIC: from "green CI" to "winner"

| | |
|---|---|
| **Status** | v1.0, 2026-11-24, after CI run on commit `0b3e864` |
| **Deadline** | 2027-01-18 (Jane Street / Tiny Tapeout, March 2027 CMOS5L shuttle, ~4 designs taped out) |
| **Days left** | 55 |
| **Where we are** | ~45% of the final deliverable is banked. Pipeline risk: retired. |
| **Companion doc** | [MILESTONES.md](MILESTONES.md) — the copy-paste execution playbook, milestone by milestone |
| **Repo** | github.com/Chaitya5225/jane_street-protocol-emulator (8x4 tiles, IHP 130nm SG13CMOS5L) |

---

## 0. TL;DR — read this if you read nothing else

1. **The chip is already real.** Commit `0b3e864` synthesizes to 6,582 cells, 10.7% of the 8x4 frame, passes all 10 prechecks, and its UART program passed the **gate-level** cocotb test on the routed netlist. The scariest unknowns of an ASIC competition (does the toolchain work end to end? does my RTL fit? does it survive synthesis?) are behind us.
2. **Winning is decided by three things the competition page names explicitly:** flexibility (highest), verification methodology, and the write-up. Not GDS area, not clock speed.
3. **Our edge is the loop we already built:** frozen ISA -> assembler -> tick-exact Python model -> lockstep differential test -> random program generator -> gate-level sign-off. Every protocol claim we make will be a reproducible artifact, not prose.
4. **The gap to close:** the protocol portfolio. Today: UART TX only. Target: UART RX echo, SPI master, I2C master, and two "wild" protocols nobody designed the silicon for (WS2812 LED, NEC IR), plus a runtime protocol-switch demo.
5. **One flaw found in this CI run:** 3 latch warnings from `src/project.v:92` (`integer i` in the combinational block). Root-caused, fixed (one line), and re-validated with 5 random lockstep seeds + UART TB + cocotb. Fix ships with MILESTONES.md M0.
6. **Schedule:** 8 milestones, submit by Jan 13, 5-day buffer. Each milestone is 1 week or less, each has copy-paste steps in MILESTONES.md.

---

## 1. What "winning" means — the rubric, deconstructed

The competition page is unusually explicit about what Jane Street wants. Translate every sentence into a scored dimension:

| Judged dimension | What the page says | How we score it | Our target |
|---|---|---|---|
| **F1 — Breadth** | "Begin with UART, SPI, and I2C" | Programs + tests in CI for each | 6 protocols, all CI-green |
| **F2 — Wildness** | "a brand new program... speak a protocol you never planned for" | A protocol that was never in any spec: WS2812 (NeoPixel), NEC IR decode | 2 wild protocols, one of them visually demoable |
| **F3 — Runtime reprogrammability** | "reprogrammed after fabrication" | One chip image, three programs loaded back-to-back through the loader protocol, no resynthesis | A 60-second demo video/waveform trio |
| **F4 — Toolchain** | "Include the tools as well" | `tools/asm.py`, `tools/model.py`, loader image format, lockstep harness | One command from source text to passing sim |
| **V1 — Differential testing** | (their ownHardcaml/fculture: "verification techniques") | RTL vs tick-exact Python model, state compared every tick | 20 random programs x 3000 ticks, every push |
| **V2 — Random/constrained** | "random constrained tests" explicitly named | `tools/gen_lockstep.py` constrained-random programs | Wired into CI (M1), not just run locally |
| **V3 — Coverage** | judges read methodology | Opcode x operand-mode coverage across seeds | 100% opcode, 100% dest/src variants, reported in write-up |
| **V4 — Gate-level sign-off** | "gl_test" exists in TT flow | Full protocol suite passes on routed netlist | All protocol tests green with GATES=yes |
| **V5 — Formal (stretch)** | "formal methods" explicitly named | 2-3 SVA properties (no-X on outputs, FSM reachability) via SymbiYosys | Optional; only if M5 is done early |
| **W1 — Story** | write-up weight is huge | "The protocol lives in the program, not the silicon" — and we prove it with artifacts | 8-10 page write-up, every claim linked to a test |
| **W2 — Honesty** | judges are engineers | Bug ledger (BUG-001 latch, found and killed by CI) | Real bug table with evidence |
| **W3 — AI disclosure** | "AI tools are allowed... describe how you used them" | We ARE an AI-assisted team; document the workflow openly | Dedicated write-up section |
| **S1 — Silicon hygiene** | precheck + DRC | Zero synthesis warnings, clean precheck 10/10 | After M0: always zero warnings |
| **S2 — Reproducibility** | "open source so others can build on them" | Clone repo -> `make` -> same GDS | README quickstart tested on a fresh clone |

**The trap to avoid:** building a huge RTL (event engines, CRC units, USB blocks) with thin verification. The page explicitly says a chip with "three fixed circuits, one each for UART, SPI, and I2C, misses the point." The winning artifact is a *programmable pin-timing engine plus a bulletproof story that any protocol is just a program*.

---

## 2. Current position — evidence, not vibes (commit `0b3e864`)

Measured facts from the CI run you pasted:

| Fact | Value | What it proves |
|---|---|---|
| Utilisation | 10.746% of the 8x4 frame | ~9x area headroom. ISA v0.2 additions, bigger program memory, debug counters — all affordable. |
| Cell count | 6,582 (ex-fill/tap) | JS budget ~1K cells/tile x 32 tiles = 32K. We are at ~20% of the cell budget. |
| Registers | 1,215 `dfrbp` | Core state + 64x16 program memory implemented in flops. |
| Precheck | 10/10 pass | DRC, LVS-tier checks, pin/boundary/layer checks all clean. |
| gl_test | 1 passed | **Our custom UART cocotb test passed on the gate-level netlist** — not the template smoke test. This is a big deal: silicon-accurate UART decode is already proven. |
| Viewer | 3D / Explorer / 2D all live | The earlier Pages failure is resolved; no action needed. |
| Synthesis warnings | 3 latch inferences on `protocol_core.i` | The one flaw. Root cause: `integer i` in the `always @*` block is only assigned inside two conditionally-executed `for` loops — bits [3:0] assigned by loop values, bit [4] only by the loop-exit value 16, bits [31:5] never. Classic partial-assignment latch. Fixed by one default assignment; validated (see below). |

**Verified in sandbox before this plan was written (so you don't have to trust it):**

| Check | Result |
|---|---|
| Yosys `proc` on fixed RTL | 0 latch inferences (baseline reproduces the CI bit-split exactly on CI's yosys; 0.71 is smarter, which is why the gate in `sim.yaml` greps the log AND asserts no latch cells survive synthesis) |
| `tools/gen_lockstep.py 5 2000` (with fix) | 5/5 random programs matched the Python model tick-for-tick |
| `tb_core_uart` + hardware UART monitor (with fix) | PASS: 4 bytes decoded |
| cocotb test path (`test/Makefile`, with fix) | PASS (this is the exact test CI runs in RTL and gate-level) |
| `tools/asm.py` -> `tools/model.py` round trip | PASS: 115740 baud, 8 ticks/bit, 80-tick frames |

**The one-line fix (in `src/project.v`, defaults section of the `always @*` block):**

```verilog
        idx = 6'd0; n = 5'd0; i = 0;   // default: kills the i-latch (loop var must be fully driven)
```

---

## 3. Winning thesis — how we beat 100+ repos

Most entrants will ship: a big pile of RTL, one or two testbenches, a README written at 23:58 on Jan 17. The recon sweep (WilliamZhang, Sameerakhatoon, OliverKlug, pivotvlsi, pouyahatami — full deep-dive lands as `docs/competitive_analysis.md`) shows the credible leaders are already investing in verification infrastructure and rubric-mirrored docs. Nobody we found combines **all** of:

1. **A frozen, tick-deterministic ISA with a published contract** (`docs/isa.md`: 16-bit word, 1+delay timing rule, side-set semantics, loader protocol). Judges can read the contract and know exactly what silicon does.
2. **An independent golden model** (`tools/model.py`) — not derived from the RTL, written first, used as the reference. This is the textbook "verification methodology" answer, and we already run it differentially.
3. **Constrained-random differential testing in CI** (`tools/gen_lockstep.py`): random legal programs, per-tick state comparison, N seeds per push. Most teams never wire randomness into CI at all.
4. **Protocol claims that are artifacts**: every protocol = program text in `programs/` + assembler output + a CI test + a waveform figure in the write-up. Claim -> evidence chain, no exceptions.
5. **Wild protocols**: WS2812 and NEC IR were never in any design brief. They *only* work if the silicon is genuinely general — the strongest possible flexibility proof.
6. **An honest engineering narrative**: the bug ledger starting with BUG-001 (latch caught in CI, fixed in one line) reads exactly like what a Jane Street reviewer does for a living.

**Non-negotiable rule from M1 onward:** no protocol is "supported" until its program passes a CI test in RTL *and* gate-level. Anything else is a claim, not a result.

---

## 4. Architecture target — ISA v0.1 -> v0.2, pins, clock

### 4.1 ISA v0.1 (frozen 2026-11-21, implemented in RTL `0b3e864`)

16-bit word: `[15:13] opcode | [12:10] delay | [9] side-en | [8] side-val | [7:0] operand`.
Opcodes: JMP, WAIT, SET, IN, OUT, MOV, CAP, CFG. One tick = DIV clocks (word 64). Every instruction = 1 + delay ticks; WAIT stalls longer. Side-set drives uo[1] on every tick of its instruction. Loader: parallel, LOAD_EN/WR/ui[7:0], 65-word image (64 program + word 64 = DIV). Full contract: `docs/isa.md`.

### 4.2 The v0.2 decision list (close by Dec 5, then RTL freezes)

| Question | Analysis so far | Default decision |
|---|---|---|
| Is 64x16 program memory enough? | UART TX = 11 words. SPI master est. ~22-28. I2C master est. ~40-48. Tight but likely fits; if not, first try tighter code, then consider a bigger bank (area is only 10.7%, so a 128-word flop bank or one IHP SRAM macro is affordable) | Decide with real I2C code in M3, not before |
| Pin-edge capture for UART RX? | CAP measures ticks since last CAP only. UART RX can be done in firmware: WAIT on start edge + delay arithmetic to sample bit centers. No ISA change needed | No ISA change; revisit only if RX proves ugly |
| Branch-on-X without decrement? | JMP cond=01 decrements only when jumping; bit-loop for WS2812 uses `OUT x,1` + `jmp x--` trick. Works | No change |
| Reset values | RTL resets X/Y/ISR/OSR to 0; ISA doc says "undef". RTL is better; amend doc | ISA v0.1.1 doc amendment in M1 |
| Clock | `clock_hz: 50000000`, DIV=54 -> 115740 baud (+0.47%). Page says no clock target; 60 MHz OK. At 60 MHz, DIV=52 -> 115384 (-0.16%) | Stay 50 MHz; note 60 MHz option in write-up |

### 4.3 Pin budget (24 pins, loader time-multiplexed with protocols)

| Pin | Loader phase | Run phase (protocols) |
|---|---|---|
| ui[7:0] | data byte | host byte-in / generic inputs; ui[0] doubles as MISO / IR demod input |
| uio[0] | LOAD_EN | reserved (host keeps low during run) |
| uio[1] | WR strobe | reserved (host keeps low during run) |
| uio[2] | (unused) | host strobe for UART data-valid handshake (pin 10) |
| uio[3] | (unused) | I2C SDA (open-drain via pindirs) |
| uio[4] | (unused) | I2C SCL (open-drain via pindirs) |
| uo[0] | (unused) | TX / MOSI / WS2812 DIN |
| uo[1] | (unused) | SCK / side-set target |
| uo[2] | (unused) | SPI CS |
| uo[3..7], uio[5..7] | (unused) | spare for stretch protocols / debug |

Key insight recorded here so we never trip on it: **I2C must live on uio pins** (open-drain needs pindir release), so SDA/SCL cannot collide with push-pull uo pins, and the loader pins (uio[0], uio[1]) stay host-controlled during run. This is exactly the kind of constraint the write-up should show being *designed*, not discovered.

### 4.4 Speed reality check (for the write-up)

Max clean pin rate with this ISA: back-to-back 1-tick instructions toggle a pin every 2 ticks; at DIV=1 (50 MHz) that is a 25 MHz square wave, ~2.5x margin below the ~66 MHz pad round-trip limit the page quotes. WS2812 at 800 kHz needs 20 ns granularity — DIV=1 gives exactly that. All numbers land comfortably inside spec; document them.

---

## 5. Verification strategy — the pyramid (rubric's #2)

```
Level 6  Formal (stretch, M5+)        SymbiYosys: no-X after reset, one-hot FSM, loader ptr bound
Level 5  Coverage (M1 scaffold)       opcode x dest/src/consume matrix across seeds, reported per CI run
Level 4  Gate-level sign-off (M5)     same protocol suite vs routed netlist (GATES=yes)
Level 3  Protocol tests (M2-M4)       cocotb: UART monitor, virtual SPI slave, virtual I2C slave, loopbacks
Level 2  Differential lockstep (NOW)  RTL vs tools/model.py, state compare every tick, 20 random programs
Level 1  Golden model unit tests      model.py PASS on uart_tx (done); extend per protocol
Level 0  Lint gate (M0/M1)            yosys: zero latch inference, zero latch cells, check -assert
```

CI topology after M0:

| Workflow | Job | Guarantees on every push |
|---|---|---|
| `sim.yaml` (new, ships with MILESTONES) | lint | no latch inference, no latch cells, `check -assert` clean |
| | rtl-tests | 20-seed random lockstep, UART end-to-end TB, assembler + model sanity |
| `test.yaml` (exists) | cocotb | UART program end-to-end in RTL sim |
| `gds.yaml` (exists) | gds + precheck + gl_test + viewer | synthesis clean, 10/10 prechecks, **gate-level** UART pass, GDS artifacts |

**Bug ledger** (`docs/BUGS.md`, starts M1): every bug the methodology catches gets an ID, symptom, root cause, detection layer, fix, and regression test. BUG-001 = the latch. A ledger with 5-10 real entries by January is worth more to the rubric than any amount of "we tested carefully" prose.

**Coverage definition (V3):** across the random seeds, every (opcode, operand-variant) pair must execute at least once in the golden model — JMP all 4 conditions, WAIT both polarities, SET/IN/OUT/MOV/CAP/CFG all dest/src variants, delays 0 and nonzero, side-set on/off. `gen_lockstep.py` gains a coverage report in M1; gaps get directed words appended to the generator. Target: 100% of the matrix by M3.

---

## 6. Protocol portfolio — the flexibility evidence

| # | Protocol | Program | Pins | DIV / timing | Test | Status |
|---|---|---|---|---|---|---|
| 1 | UART TX 8N1 @ 115200 | `programs/uart_tx.txt` (11 words) | uo[0] TX, ui[7:0] data, uio[2] strobe | DIV=54, 8 ticks/bit | cocotb RTL + GL + TB monitor | **DONE** (RTL + gate-level) |
| 2 | UART RX echo | M3 | ui[0] RX, uo[0] TX | DIV=54, sample at bit center | cocotb: host sends, monitor decodes echo | planned |
| 3 | SPI master mode 0 | M2 | uo[0] MOSI, uo[1] SCK (side-set), uo[2] CS, ui[0] MISO | DIV=2 -> 3.125 MHz SCK | cocotb virtual SPI slave, byte TX + RX | planned |
| 4 | I2C master @ 100 kHz | M3 | uio[3] SDA, uio[4] SCL (open-drain) | DIV=1, bit-banged with pindirs | cocotb virtual I2C slave incl. ACK/NACK | planned |
| 5 | **WS2812 (wild)** | M4 | uo[0] DIN | DIV=1, 20 ns granularity, tick arithmetic in MILESTONES | cocotb timing checks on T0H/T1H/T0L/T1L | planned |
| 6 | **NEC IR decode (wild)** | M4 | ui[0] demod input | DIV=255 (5.1 us ticks), CAP-based envelope timing | cocotb frame inject -> bytes out | planned |
| + | Runtime switch demo | M4 | all | - | Load UART -> run -> reload SPI -> run -> reload WS2812 -> run | planned |
| stretch | Servo PWM 50 Hz / 1-Wire | only if ahead | uo[0] | CFG-heavy | - | optional |

Why wild protocols matter: WS2812 needs 350/600 ns pulse widths — nothing in the ISA or loader ever mentioned LEDs. NEC IR needs envelope timing via CAP — never designed for it. If those run, the judges' core question ("can someone write a program for a protocol you never planned?") is answered with silicon-accurate evidence.

---

## 7. Write-up plan (rubric's #3)

Outline (target 8-10 pages, skeleton in repo by M2, prose from M5):

1. **What we built** — one paragraph + the hero diagram (chip frame with core, loader, pin view).
2. **Why** — protocols are frozen into silicon today; the program, not the metal, should define them. Quote the brief back at itself.
3. **The ISA** — table + the timing rule + why 1+delay and side-set make pin timing exact. Link `docs/isa.md`.
4. **The toolchain** — `asm.py` -> 65-word image -> loader -> core; `model.py` as the executable spec. "Two implementations of one ISA that must agree tick-for-tick."
5. **Verification methodology** — the pyramid diagram; differential lockstep, constrained-random, coverage matrix, gate-level sign-off, formal (if done). **This section is the rubric's #2 — give it the most space.**
6. **The bug ledger** — BUG-001 onward, each with detection layer. Shows the methodology catches real bugs.
7. **Protocol portfolio** — one subsection per protocol: program listing, timing math (the WS2812 tick arithmetic is a star exhibit), waveform figure, CI status.
8. **The wild demo** — one chip image, three protocols, runtime reload. GIFs from GTKWave (+ board video if silicon arrives).
9. **Silicon facts** — 6,582 cells, 10.7% of 8x4, precheck 10/10, timing, DIV options, speed limits.
10. **AI-assisted development** — how the manager/executor loop worked, what the AI did (ISA draft, model, RTL review, test harness, this plan), what the human decided. The page explicitly invites this; honesty here is credibility.

Asset checklist (tracked in MILESTONES M6): hero diagram, pyramid diagram, ISA table, 6 waveform figures, coverage table, bug table, resource table, demo GIFs, quickstart-verified README.

---

## 8. Timeline — 55 days, 8 milestones, submit Jan 13

| Milestone | Dates | Deliverable | Exit criterion | % after |
|---|---|---|---|---|
| M0 Baseline hygiene | Nov 24 (today) | latch fix + `sim.yaml` + these docs pushed | GDS summary shows **zero** synthesis warnings; sim workflow green | 47% |
| M1 Verification in CI | Nov 25-28 | lockstep wired into CI, coverage scaffold, bug ledger, module rename `tt_um_chaitya5225_proto`, real pinout names | all 4 workflows green; coverage matrix reported | 52% |
| M2 ISA v0.2 + SPI | Nov 29 - Dec 5 | SPI master program + virtual-slave test; v0.2 questions closed | SPI byte TX/RX passes RTL test; lockstep still 20/20 | 62% |
| M3 I2C + UART RX | Dec 6-13 | I2C master (open-drain) + UART RX echo + tests | both pass RTL tests; GL spot-check | 72% |
| M4 Wild protocols | Dec 14-20 | WS2812 + NEC IR + runtime-switch demo | both wild tests pass; demo waveform trio captured | 80% |
| M5 Hardening & freeze | Dec 21-28 | full suite gate-level, timing review, ISA doc v1.0, **RTL FREEZE** | every test green with GATES=yes; zero warnings; docs coherent | 87% |
| M6 Write-up | Dec 29 - Jan 10 | write-up + all assets + repo polish | two cold readers reproduce claims from repo alone | 96% |
| M7 Submit + buffer | Jan 11-13 (spare to Jan 18) | submission | submitted, tag `v1.0`, CI green on the tag | 100% |

Working rhythm from M1: small pushes daily, CI is the bookkeeper; never carry more than one milestone of unpushed work; every Sunday, compare actual % against this table and rebalance scope (drop stretch protocols before dropping verification depth).

---

## 9. Risk register

| # | Risk | L | I | Mitigation |
|---|---|---|---|---|
| R1 | SPI/I2C programs reveal ISA gaps (e.g., CPOL=1 awkwardness) | M | M | v0.2 decision window closes Dec 5; changes additive only; sandbox-verify every program before push |
| R2 | 64 words too small for I2C | M | M | Count real words in M2; tighter coding first; flop bank or IHP SRAM macro is affordable at 10.7% utilisation |
| R3 | Solo bandwidth + December holidays | H | H | Milestones <= 1 week; M6 has 13 days; scope drops from the stretch list first, never from verification |
| R4 | Gate-level X-propagation failures appear late | M | M | Run GATES=yes spot-checks from M2, not only in M5; cocotb loader already handles pre-reset X |
| R5 | Timing violation at 50 MHz | L | M | Shallow critical path (one combinational block + flop ring); TT summary reports timing; fallback = lower `clock_hz` |
| R6 | Write-up rush | M | H | Skeleton exists from M2; M6 is 13 days; assets generated by scripts, not screenshots |
| R7 | Competitor out-polishes us late | M | M | `competitive_analysis.md` (in progress) + re-scan of public repos every 2 weeks |
| R8 | CI flakes (Pages incident already seen) | M | L | Playbook: re-run failed jobs first; Pages Source = GitHub Actions; never block content work on viewer jobs |
| R9 | Latch/ lint class bugs reappear as RTL grows | M | M | `sim.yaml` lint gate from M0; rule: no push with new synthesis warnings, ever |
| R10 | AI disclosure done badly | L | M | Dedicated honest write-up section; the workflow is a strength, not something to hide |

---

## 10. Scope guardrails — what we deliberately will NOT build

- **No general CPU swap** (no RISC-V core). The 8-opcode pin-timing ISA is the design; a CPU would be a different, riskier project.
- **No USB / Ethernet.** The page says "you can go after" them — optional. Six deep protocols with bulletproof verification beat eight shallow ones, and low-speed USB's 1.5 MHz NRZI + bit-stuffing is a schedule trap.
- **No ISA v0.3.** After Dec 5, the ISA is contractual. RTL changes only to honor it.
- **No analog**, no PLL, no second SRAM macro unless memory pressure is proven in M3.
- **No protocol without a CI test.** If it can't be tested this week, it isn't claimed in the write-up.

---

## 11. Submission checklist (Jan 11-13)

- [ ] All 4 workflows green on the submission commit and on tag `v1.0`
- [ ] GDS summary: zero synthesis warnings, precheck 10/10, gl_test green
- [ ] `info.yaml`: title/author/description final, top module `tt_um_chaitya5225_proto`, pinout names = protocol names
- [ ] README: quickstart tested on a fresh clone ("clone -> make -> PASS" in <= 5 commands)
- [ ] Write-up PDF + hero GIF in `docs/`; bug ledger final; coverage table final
- [ ] Programs: every listed protocol has program + hex + CI test
- [ ] Submit via the official Tiny Tapeout/jane Street channel; keep the Jan 14-18 buffer untouched
