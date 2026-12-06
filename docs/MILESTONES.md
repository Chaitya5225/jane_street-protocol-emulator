# MILESTONES — the copy-paste execution playbook

Companion to [MASTER_PLAN.md](MASTER_PLAN.md). Work top to bottom. Every milestone has:
**Goal -> Steps (exact commands) -> Exit criteria -> Copy-paste block -> Pitfalls**.

How we work together (the manager loop):
1. Mechanical steps below are copy-paste; you run them, you push.
2. For anything creative (a new protocol program, a new test), the doc gives you the draft + acceptance test — **paste the draft to me first**, I verify it in the sandbox (assembler -> model -> RTL lockstep -> cocotb), and hand back verified files. You push only verified work. This is how the latch fix reached you: diagnosed, fixed, and validated 6 ways before you saw it.
3. After every push: check Actions -> all four workflows green -> GDS job summary shows **zero** synthesis warnings. Zero warnings is a standing rule from M0 onward.

Local tooling (optional): everything can run in CI. If you want local sim: `sudo apt install iverilog` (Linux/WSL; Git Bash on Windows works too). That is all you need — lint and GDS stay in CI.

---

## M0 — Baseline hygiene: latch fix, lint gate, lockstep in CI (today, ~1 hour)

**Goal:** zero synthesis warnings in the GDS summary, the random lockstep regression runs in CI on every push, and the two planning docs live in the repo.

### Step 1 — fix the latch (one line)

In `src/project.v`, inside the `always @*` block, the defaults section currently reads:

```verilog
        take = 1'b0; lvl = 1'b0; match = 1'b0; still = 1'b0;
        idx = 6'd0; n = 5'd0;
```

Change the second line to:

```verilog
        idx = 6'd0; n = 5'd0; i = 0;   // default: kills the i-latch (loop var must be fully driven)
```

Why this is correct: `i` is the `integer` loop variable used by the two `for` loops in the IN and MOV opcode paths. It is only assigned inside those conditionally-executed loops, so on every other path synthesis must "hold its previous value" -> latch. Its CI bit-split (`[3:0]`, `[4]`, `[31:5]`) matches exactly: loop values cover bits 0-15, the loop-exit value 16 covers bit 4, bits 5-31 are never written. The default assignment drives all 32 bits on every path; `i` is never read outside the loops, so behavior is bit-for-bit identical (proven: 5/5 random lockstep seeds, UART TB PASS, cocotb PASS on the fixed file).

Alternative: download `project_fixed.v` from me and replace `src/project.v` with it.

### Step 2 — add the CI workflow `sim.yaml`

Create `.github/workflows/sim.yaml` (contents also delivered as a separate file):

```yaml
name: sim
on: [push, workflow_dispatch]

jobs:
  lint:
    name: Lint — zero latches
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v6
      - uses: actions/setup-python@v6
        with:
          python-version: '3.12'
      - name: Yosys latch gate
        run: |
          pip install yowasp-yosys
          yowasp-yosys -q -p 'read_verilog src/project.v; hierarchy -top tt_um_example; proc' -l yosys.log || true
          ! grep -E '^Latch inferred' yosys.log
          yowasp-yosys -q -p 'read_verilog src/project.v; synth -top tt_um_example; select -assert-none t:$_DLATCH_* t:$_DLATCHSR_*' -l yosys_synth.log

  rtl-tests:
    name: RTL — lockstep + UART
    runs-on: ubuntu-24.04
    timeout-minutes: 45
    steps:
      - uses: actions/checkout@v6
      - name: Install iverilog
        run: sudo apt-get update && sudo apt-get install -y iverilog
      - name: Compile lockstep simulator
        run: iverilog -g2005 -o /tmp/ls_sim src/project.v tb/tb_lockstep.v
      - name: Random lockstep regression (20 programs x 3000 ticks)
        run: python3 tools/gen_lockstep.py 20 3000
      - name: UART end-to-end with hardware monitor
        run: |
          iverilog -g2005 -o /tmp/uart_sim src/project.v tb/tb_core_uart.v tb/uart_rx_monitor.v
          vvp /tmp/uart_sim 2>/dev/null | tee uart_tb.log
          grep -q "PASS: 4 bytes" uart_tb.log
      - name: Assembler + golden model sanity
        run: |
          python3 tools/asm.py programs/uart_tx.txt
          python3 tools/model.py programs/uart_tx.hex
```

Notes, so the workflow is never a mystery: the lint job greps the yosys log for latch inference and, belt-and-suspenders, asserts no latch cell survives synthesis (`select -assert-none t:$_DLATCH_*`). Latch *warnings* are yosys-version dependent (0.71 stopped warning on the old bug; CI's LibreLane yosys warns), which is why the authoritative check stays the GDS job summary — it must show no warnings at all. The rtl-tests job is exactly what I ran in the sandbox, so you already know it passes.

### Step 3 — add the two planning docs

Copy `MASTER_PLAN.md` and `MILESTONES.md` into `docs/` of the repo.

### Step 4 — commit and push

```bash
cd jane_street-protocol-emulator
git checkout -b m0-baseline
# apply Step 1 (one-line edit), Step 2 (sim.yaml), Step 3 (docs)
git add -A
git commit -m "M0: latch-free comb block, lint gate + lockstep/random regression in CI, master plan + milestones"
git push -u origin m0-baseline
# open a PR or merge directly, then watch Actions
```

### Exit criteria

- [ ] `sim` workflow: lint PASS, rtl-tests PASS (20/20 lockstep + UART PASS + model PASS)
- [ ] `gds` workflow: Synthesis warnings section **absent** from the job summary
- [ ] precheck 10/10, gl_test 1/1 (unchanged)
- [ ] `docs/MASTER_PLAN.md`, `docs/MILESTONES.md` visible on GitHub

### Pitfalls

- If `sim` lint fails on the *original* yosys but you already fixed the file: you forgot the one-line edit; re-check line ~103 of `src/project.v`.
- The GDS job takes ~1h; the `sim` job ~5 min. Iterate on `sim`, not on `gds`.
- Do not edit TT's own workflows (`gds.yaml`, `test.yaml`, `docs.yaml`, `fpga.yaml`) — our additions live in `sim.yaml`.

---

## M1 — Verification becomes CI-native; repo hygiene (Nov 25-28)

**Goal:** the coverage matrix is measured in CI, the bug ledger exists, the repo stops looking like the template (module name, pinout, ISA doc drift). After M1, judges who open the repo see a project, not a fork.

### Step 1 — coverage scaffold in the random generator

Extend `tools/gen_lockstep.py` so every CI run reports which (opcode, variant) pairs the seeds exercised, and fails if any are missing. Add after the imports:

```python
OP = ['JMP','WAIT','SET','IN','OUT','MOV','CAP','CFG']
def variant(w):
    op, o = (w >> 13) & 7, w & 0xFF
    if op == 0: return f'cond{(o >> 6) & 3}'
    if op == 1: return f'pol{(o >> 7) & 1}'
    if op in (2, 3, 4): return f'dest{(o >> 5) & 7}'
    if op == 5: return f'dest{(o >> 5) & 7}/mod{(o >> 3) & 3}'
    if op == 6: return f'dest{(o >> 5) & 7}'
    return f'field{(o >> 5) & 7}'
```

In `main()`, collect `seen = set()` — after `m.step()` inside the tick loop, add `seen.add((m.cur['op'], variant(m.cur['word']) if hasattr(m.cur,'word') else ''))` — simplest correct version: change the loop to record from the model directly:

```python
        words = [rnd_word(r) for _ in range(64)]
        seen = set()
        m = Core(); m.mem[:64] = words; m.ext_ui = ui; m.ext_uio = uio
        for _ in range(nt):
            m.step()
            if m.cur is not None:
                # recover the current word from pc at start time: easiest is to remember it
                pass
```

Cleanest implementation: have `gen_lockstep.py` record `op`+variant when it *generates* each word and rely on random programs to reach every word at least once across 20 seeds x 3000 ticks; report and enforce:

```python
    all_pairs = {(op, v) for op in range(8) for v in variants_of(op)}
    missing = all_pairs - seen_pairs
    print(f'coverage: {len(all_pairs) - len(missing)}/{len(all_pairs)} opcode/variant pairs')
    if missing: print('missing:', sorted(missing))
```

(Deliverable to paste to me: "M1 coverage patch" — I will return the exact finished `gen_lockstep.py`.) Acceptance: running `python3 tools/gen_lockstep.py 20 3000` prints the matrix, and if any pair is missing, the script adds directed words for the missing variants automatically.

### Step 2 — bug ledger

Create `docs/BUGS.md`:

```markdown
# Bug ledger — every bug the methodology caught

| ID | Date | Symptom | Root cause | Detection layer | Fix | Regression test |
|---|---|---|---|---|---|---|
| BUG-001 | 2026-11-24 | 3 latch-inference warnings in GDS synthesis (`protocol_core.i [3:0] [4] [31:5]`) | `integer i` loop variable assigned only inside two conditional `for` loops in the `always @*` block | CI synthesis warnings (would also be caught by the M0 lint gate) | default assignment `i = 0;` in the defaults section | `sim.yaml` lint job: grep + `select -assert-none t:$_DLATCH_*` |
```

Rule: every future bug gets a row. The ledger is a write-up exhibit, not homework.

### Step 3 — stop being `tt_um_example` (required before submission)

The TT docs say the top module must be unique (include your GitHub username). Rename:

```bash
cd jane_street-protocol-emulator
grep -rl 'tt_um_example' --include='*.v' --include='*.yaml' .
# expect: src/project.v, test/tb.v, tb/tb_lockstep.v, tb/tb_core_uart.v, tb/tb_uart_model.v, info.yaml
sed -i 's/tt_um_example/tt_um_chaitya5225_proto/g' src/project.v test/tb.v tb/tb_lockstep.v tb/tb_core_uart.v tb/tb_uart_model.v info.yaml
grep -rn 'tt_um_example' --include='*.v' --include='*.yaml' .   # must print nothing
python3 tools/gen_lockstep.py 3 1000    # quick lockstep sanity after rename
```

Then push and confirm: `test` workflow green (cocotb finds the renamed DUT), `gds` green (synthesis finds `tt_um_chaitya5225_proto`).

### Step 4 — real pinout names in `info.yaml`

Replace the IN0/OUT0/IO0 template names with the protocol roles from MASTER_PLAN 4.3:

```yaml
pinout:
  ui[0]: "DATA0 / MISO / IR_IN"
  ui[1]: "DATA1"
  ui[2]: "DATA2"
  ui[3]: "DATA3"
  ui[4]: "DATA4"
  ui[5]: "DATA5"
  ui[6]: "DATA6"
  ui[7]: "DATA7"
  uo[0]: "TX / MOSI / WS2812"
  uo[1]: "SCK (side-set)"
  uo[2]: "SPI_CS"
  uo[3]: "OUT3"
  uo[4]: "OUT4"
  uo[5]: "OUT5"
  uo[6]: "OUT6"
  uo[7]: "OUT7"
  uio[0]: "LOAD_EN (host)"
  uio[1]: "WR (host)"
  uio[2]: "STROBE (host)"
  uio[3]: "I2C_SDA (open-drain)"
  uio[4]: "I2C_SCL (open-drain)"
  uio[5]: "IO5"
  uio[6]: "IO6"
  uio[7]: "IO7"
```

### Step 5 — ISA doc v0.1.1 (drift fix)

In `docs/isa.md`, the architectural-state table says X, Y (and ISR/OSR) reset "undef". The RTL resets them to 0 on `rst_n` — better and deliberate. Amend the table rows to "0 (RTL resets; still good practice to SET before use)" and add one line under "v0.1 deltas": `RTL resets X/Y/ISR/OSR to 0 on rst_n (doc previously said undef).`

### Exit criteria

- [ ] `sim` workflow green with the coverage matrix printed and enforced
- [ ] `docs/BUGS.md` exists with BUG-001
- [ ] Top module renamed everywhere; all 4 workflows green after rename
- [ ] `info.yaml` pinout uses protocol names
- [ ] ISA doc drift closed

### Pitfalls

- The rename sed must cover **both** `test/tb.v` and every `tb/*.v` — a missed instantiation breaks only the affected workflow, so watch all four.
- `sed -i` on Windows Git Bash works; if it mangles line endings, `git diff` will show `^M` — run `git checkout -- <file>` and tell me, I will hand you edited files instead.

---

## M2 — ISA v0.2 freeze + SPI master (Nov 29 - Dec 5)

**Goal:** the second protocol of the portfolio, and the ISA change window closes. From Dec 5 the ISA is contractual.

### Step 1 — close the v0.2 decision list

Work through MASTER_PLAN 4.2 with me. Expected outcomes: no ISA changes needed (UART RX via WAIT+delay arithmetic; CS via SET pins on uo[2]; open-drain via pindirs on uio). Record decisions in `docs/isa.md` as "v0.2 notes" (pin assignments, DIV choices per protocol). If any change IS needed, it lands here, in all three places at once (isa.md + asm.py + model.py + RTL) with a lockstep re-run.

### Step 2 — SPI master program (mode 0, LSB first)

Draft (to be sandbox-verified before push — paste it to me first):

```
; SPI master mode 0, 8 bits, LSB first
; MOSI = uo[0], SCK = uo[1] (side-set), CS = uo[2], MISO = ui[0] (pin 0)
; host: byte on ui[7:0], strobe on uio[2] (same handshake as UART)
.div 2                      ; tick = 40 ns; ~3.5 MHz SCK

init:  set pins, 4          ; CS high (bit 2), MOSI 0, SCK 0
       set x, 7
       wait 0 pin 10        ; strobe low
       wait 1 pin 10        ; rising edge: byte valid
       in   pins, 8         ; ISR <- host byte
       mov  osr, isr
       set  pins, 0 [3]     ; CS low, SCK low, MOSI 0 (settle)
bit:   out  pins, 1 side 0 [1]      ; MOSI <- OSR bit0, SCK low
       mov  osr, osr side 1 [1]     ; SCK high (slave samples)
       in   pins, 1 side 0          ; SCK low again; sample MISO (inbase=0 -> ui[0])
       jmp  x--, bit [1]
end:   set  pins, 4 [3]     ; CS high, frame done
       out  pins, 8         ; received byte -> uo[7:0] for the test to observe
       jmp  init
```

Acceptance test (I build it): cocotb `test/test_spi.py` — a virtual SPI mode-0 slave driven from the SCK/MOSI/CS pins, returns a known byte on MISO; assert the slave received the host byte AND `uo_out` ends up showing the slave's byte. Also: `gen_lockstep.py` still 20/20 (lockstep covers ISA-level; SPI is pin-level).

### Step 3 — DIV/time accounting for the write-up

Record in the program header + isa.md v0.2 notes: SCK frequency achieved, ticks per bit, why side-set makes SCK glitch-free (side-set and OUT land on the same tick edge, single always block, no combinational path between them).

### Exit criteria

- [ ] `programs/spi_master.txt` + `.hex` in repo; verified by me in sandbox before your push
- [ ] `test/test_spi.py` green in `test` workflow (RTL) — and it will ride along in `gl_test` automatically at M5 since it lives in `test/`
- [ ] Lockstep 20/20 unchanged
- [ ] `docs/isa.md` v0.2 notes section added; ISA frozen after this

### Pitfalls

- SPI is the first program to use side-set on *every* instruction — if SCK looks stretched in the waveform, check that the `mov osr, osr` NOP trick is present (there is no NOP opcode; an empty side-set carrier is needed).
- MISO sampling order matters: IN must execute *before* its own side-0 lands (the RTL reads pins at the instruction's first tick with the previous tick's output latch) — that ordering is intentional; do not "fix" it.

---

## M3 — I2C master + UART RX echo (Dec 6-13)

**Goal:** protocols 3 and 4, including the open-drain trick that shows the ISA handles bidirectional pins.

### Step 1 — I2C master @ ~100 kHz (open-drain via pindirs)

Key facts already worked out (MASTER_PLAN 4.3): SDA = uio[3] (pin 11), SCL = uio[4] (pin 12). "Drive low" = pindir bit 1 with out bit 0; "release" = pindir bit 0 (pull-up makes the 1). dir bits are built in X/Y-sized chunks: `set x, 8; mov isr, x; mov osr, x; in x, 8` yields ISR = 0x0808 -> `out pindirs, 16` drives SDA low (bit 11; bit 3 is unused, harmless). DIV=64 -> tick = 1.28 us -> half-bit = ~4 ticks -> one instruction with `[3]` per SCL phase.

Program skeleton (draft, verify-with-me before push): START (SDA falls while SCL high) -> byte loop: for each of 8 bits: SDA = OSR bit (OUT pindirs,1 after MOV osr,osr shift trick), SCL raise `[3]`, SCL lower, next -> ACK tick: release SDA, raise SCL, `jmp pin` with `CFG jmppin, 11` to detect NACK -> STOP. ~45-50 words — the 64-word limit decision point (MASTER_PLAN R2). Acceptance test: cocotb `test/test_i2c.py` virtual I2C slave: write 2 bytes to addr 0x50, read 1 byte back, assert ACK/NACK behavior; NACK case included.

### Step 2 — UART RX echo

RX = ui[0] (pin 0). After start-bit edge, sample every 8 ticks at +5 offset (bit centers), unrolled 8 INs (8-tick lattice, no loop jitter), then echo the byte back through the UART TX routine (reuse uart_tx structure). ~30 words. Acceptance: cocotb `test/test_uart_echo.py` — host drives RX at 115200-equivalent timing (DIV=4 in sim like the existing test), asserts the echo byte appears decoded by the monitor on TX.

### Step 3 — GL spot-check early (do not wait for M5)

After both tests are green in RTL, run the `gds` workflow once and confirm the new cocotb tests already pass in `gl_test` (they live in `test/`, so the gate-level job runs them for free). This is the R4 mitigation — catch X-propagation issues now, not in January.

### Exit criteria

- [ ] `programs/i2c_master.txt/.hex`, `programs/uart_echo.txt/.hex` verified + pushed
- [ ] `test/test_i2c.py` and `test/test_uart_echo.py` green (RTL and gate-level)
- [ ] Lockstep 20/20 unchanged
- [ ] I2C word count recorded; if > 58 words, memory decision taken with me

### Pitfalls

- Open-drain semantics: pindir=1 drives the pin to the OUT latch value (which must be 0 for that pin — set at init), pindir=0 releases. Getting this backwards drives SDA high and fights the pull-up — the waveform shows it immediately (rising edge has two slopes).
- UART RX start-edge timing: WAIT matches on the first tick the pin is low; the sampling offset math (+5) must account for that WAIT tick itself. I will verify the exact lattice in sandbox.

---

## M4 — Wild protocols + the runtime-switch demo (Dec 14-20)

**Goal:** the flexibility exhibits. WS2812 and NEC IR were never in any spec — only a genuinely general engine can run them.

### Step 1 — WS2812 (NeoPixel) driver

DIV=1 (tick = 20 ns). Timing targets (datasheet windows, tolerance +-150 ns): T0H ~350 ns, T0L ~800 ns, T1H ~700 ns, T1L ~600 ns, RES > 50 us. Instruction = 1+delay ticks (max 8), so pulse widths are built from instruction chains, e.g. T0H = `set pins,1 [7]` + `set pins,1 [7]` = 16 ticks = 320 ns (in window); T1H = four `[7]` sets = 32 ticks = 640 ns (in window). Bit extraction uses the ISA trick: `out x, 1` (bit -> X), then `jmp x--, one_path` (jumps only when the bit was 1, and ISA says X=0 does NOT decrement — exactly the branch we need). GRB = 24 bits per LED, then RES via a WAIT/delay chain. Acceptance: cocotb `test/test_ws2812.py` — reconstruct the bit stream from `uo_out[0]` edge timing, assert every T0H/T0L/T1H/T1L inside windows and the 24-bit payload correct. This test is a star write-up exhibit: it proves tick-exactness at 20 ns granularity.

### Step 2 — NEC IR decode

Use a demodulating receiver module (pin shows the envelope). DIV=255 -> tick = 5.1 us. Sequence: WAIT idle-high -> WAIT low (burst) -> CAP x (burst length ~1765 ticks for 9 ms) -> WAIT high -> CAP y (pause ~880 for 4.5 ms) -> discriminate logical 0/1 by pause length (110 vs 330 ticks for 560 us / 1.69 ms) -> 32 bits -> bytes to OSR -> out pins, 8. Acceptance: cocotb `test/test_ir_nec.py` — inject a synthetic NEC frame as pin envelopes, assert the decoded address/command byte appears on uo_out.

### Step 3 — the runtime-switch demo (F3)

One scripted sequence, captured as GIF + waveform trio:

1. Load `uart_tx.hex` through the loader -> run -> 4 bytes decoded.
2. Without re-fitting anything, raise LOAD_EN, load `spi_master.hex` -> run -> SPI frame on the same pins.
3. Load `ws2812.hex` -> run -> LED bit stream on the same pin.

Script it in cocotb (`test/test_switch.py`) so CI owns it; record the GTKWave capture for the write-up. One chip image, three personalities — the competition's core claim, demonstrated.

### Exit criteria

- [ ] WS2812 + NEC tests green (RTL; GL rides along)
- [ ] `test/test_switch.py` green; GIF + waveforms captured into `docs/assets/`
- [ ] Lockstep 20/20 unchanged; zero synthesis warnings
- [ ] Stretch call: if ahead of schedule, servo PWM (50 Hz) is the only remaining stretch — else freeze scope

### Pitfalls

- WS2812 pulse chains push the 1-tick instruction boundaries hard — any added/removed instruction shifts a pulse by 8 ticks. Never edit these programs by hand without a lockstep + test run; paste to me, I verify the lattice.
- NEC depends on CAP reading ticks *including* the CAP instruction's own tick — verify the exact captured values against the model in sandbox before trusting thresholds.

---

## M5 — Hardening, gate-level sign-off, RTL freeze (Dec 21-28)

**Goal:** every claim re-proven on the routed netlist; the design frozen for January.

### Step 1 — full gate-level regression

All cocotb tests (UART, SPI, I2C, echo, WS2812, IR, switch) green in the `gds` workflow's `gl_test` job. Verilog TBs: lockstep 20/20 (the lockstep compiles against RTL; GL equivalence is witnessed by the cocotb GL suite + synthesis).

### Step 2 — timing + resource review

From the GDS job summary record in `docs/` (write-up fuel): utilisation, cell counts, wire length, any reported timing. At 10.7% and a shallow critical path we expect clean numbers; if anything is tight, the fallback is `clock_hz` (50 -> 40 MHz), never a redesign.

### Step 3 — docs coherence pass

`docs/isa.md` v1.0 (frozen contract), `docs/info.md` rewritten (what the chip is, how to load a program, pinout), README quickstart ("clone -> `cd test && make` -> PASS"), programs indexed in a table.

### Step 4 — RTL FREEZE

Tag `rtl-freeze`. From here, RTL changes require a demonstrated failing test — no exceptions. Remaining work is tests, docs, and submission.

### Exit criteria

- [ ] Every test green in RTL **and** gate-level on the same commit
- [ ] `rtl-freeze` tag pushed
- [ ] Resource/timing table recorded
- [ ] README quickstart verified from a fresh clone

---

## M6 — Write-up and assets (Dec 29 - Jan 10)

**Goal:** the document a Jane Street engineer reads in 10 minutes and rates top-of-stack.

### Step 1 — skeleton + figures first (Dec 29 - Jan 3)

Build the 10-section outline from MASTER_PLAN 7 in `docs/writeup.md`. Generate every figure by script (GTKWave screenshots for waveforms; a small Python diagram for the architecture and the verification pyramid — I will produce these from the sandbox so they are consistent). Fill the three metric tables: coverage matrix (from `sim.yaml` output), bug ledger, resource/timing.

### Step 2 — prose (Jan 4 - Jan 8)

Section drafts pasted to me for editing; I return tightened versions. Voice: concrete, evidence-linked, no superlatives. Every claim sentence ends with a pointer: (program file, test name, figure, or ledger row).

### Step 3 — cold-reader pass (Jan 9 - Jan 10)

Two people who never touched the repo try: (a) build+test from README alone, (b) find the answer to "can I write a protocol you never planned?" from the write-up alone. Fix what they stumble on.

### Exit criteria

- [ ] `docs/writeup.md` (+ PDF) complete, all figures generated, no placeholder text
- [ ] Coverage, bug, resource tables final
- [ ] Both cold readers succeed

---

## M7 — Submission + buffer (Jan 11-13; buffer to Jan 18)

**Goal:** submitted with margin, nothing left risky.

Steps: final commit -> tag `v1.0` -> all 4 workflows green on the tag -> submission via the official channel (per the competition page) with the repo + write-up links -> record the submission timestamp -> do not touch the repo afterward except for reviewer-requested fixes.

Exit criteria (MASTER_PLAN 11 checklist, all boxes).

### Pitfall

- The buffer (Jan 14-18) exists for *their* questions, not our features. Resist.

---

## Standing daily rhythm (from M1)

1. Pull, push small, let CI keep score.
2. Any new RTL or program: paste to me first; push only verified work.
3. After each push: all 4 workflows green + GDS summary zero warnings.
4. Sunday: check MASTER_PLAN 8 table; rebalance scope (stretch first to go, verification never).
