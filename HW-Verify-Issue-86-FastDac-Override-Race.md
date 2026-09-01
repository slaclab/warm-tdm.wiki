# HW Verify — Issue #86: FastDacDriver override-write race (confirm the `stop_and_zero` fix)

**Item:** [Issue #86](https://github.com/slaclab/warm-tdm/issues/86)
(FastDacDriver drops force/override DAC writes issued outside IDLE — one-shot
race). Also closes the loop on
[Issue #32](https://github.com/slaclab/warm-tdm/issues/32) (SW zero'ing function).
**Board status:** ⚠ In Progress — bench (2026-09-01) shows the committed SW
mitigation is **insufficient**: the override never reaches the DAC on current
firmware, even at true idle. The firmware pending-latch (not on `wtj-refactor`)
is required. **Track:** Firmware (SW mitigation alone does not close it).

← back to [Hardware Verification](Hardware-Verification)

> **Helper script:** `software/scripts/hwtest/verify_stop_and_zero.py` automates
> the readback half — set nonzero → run → `stop_and_zero` → assert
> `DacCurrentNow ≈ 0` across N cycles.
> ```bash
> python verify_stop_and_zero.py --host localhost --port 9099 --cycles 5
> ```
> A readback of 0 is necessary but **not** sufficient — the load-board DMM
> confirmation (Part 2) is what closes Issue #32 and stays manual.

## What we are verifying

Writing a force/override value to a fast DAC (`Sq1FbForceCurrent`,
`SaFbForceCurrent`, `Sq1BiasForceCurrent`) can silently fail to reach the DAC if
the write lands while a run is active or in the window just after `EndRun`. Root
cause (see `docs/design/fastdac-override-race.md`): `overrideWrValid` is a
one-cycle pulse that `FastDacDriver` only samples in its `IDLE_S` state, so a
write that arrives mid-sequence is dropped. This is the firmware defect behind
the Issue #32 report that "biases don't zero after MUX."

A **software mitigation is already committed**: `operations.stop_and_zero` was
reordered to end the run, poll `TimingTx.Running` until it drops, and *only then*
write the zeros — so each override write finds the FSM parked in `IDLE_S`. It was
verified in emulate, but **emulate does not clock the DAC FSM against live
timing**, so the fix is unproven on hardware.

**This task confirms the committed fix works on the bench** (reproduces swh76's
Issue #32 scenario). It does *not* require the proposed firmware pending-latch —
that is a separate, not-yet-implemented hardening.

## The two things to show

1. **Reproduce the original failure** (optional but valuable): a force-zero
   issued the *old* way — during/right after a run — does **not** move the DAC.
2. **Confirm the fix**: `stop_and_zero` (stop → wait `Running==0` → zero)
   **does** drive the column force/bias DACs to zero after a real muxed run.

## You will need

- A column module on the bench with its fast-DAC outputs measurable — either a
  **load board + DMM/scope** (cleanest, off-cryostat) or the DAC readback
  registers (below). A load-board measurement is the definitive check.
- The `wtj-refactor` software (which carries the reorder).

## Procedure

### Setup

1. Start the server on `wtj-refactor`, connect, and choose an enabled set
   (see [Common bench setup](Hardware-Verification#common-bench-setup)).
2. Establish a real muxed run so the DAC FSM is actively cycling:

   ```python
   ops.setup_mux(num_pts=512, sample_end_offset=100, sample_num=250, enable_pid=True)
   # confirm it is running:
   sess.group.ColumnBoard[0].WarmTdmCore.Timing.TimingTx.Running.get()   # -> True
   ```

3. Set the SQ1 feedback force current to a clearly nonzero value and confirm the
   DAC actually moved (measure the load-board drop, or read the live readback):

   ```python
   drv = sess.group.ColumnBoard[0].SQ1Fb           # FastDacDriver device
   sess.group.Sq1FbForceCurrent.set([50.0] * len(sess.group.ColTuneEnable.get()))  # µA
   drv.DacCurrentNow.get()   # live per-channel readback (µA), pollInterval=1
   drv.DacRawNow.get()       # raw DAC codes
   ```

   Record the measured output — this is your "DAC is here" baseline.

### Part 1 — reproduce the drop (old ordering)

4. **While still running**, command a force-zero directly (this is the racy path):

   ```python
   sess.group.Sq1FbForceCurrent.set([0.0] * len(sess.group.ColTuneEnable.get()))
   drv.DacCurrentNow.get()   # did it actually go to ~0?
   ```

   Then `EndRun` and immediately re-issue the zero the old way (no wait):

   ```python
   sess.group.ColumnBoard[0].WarmTdmCore.Timing.TimingTx.EndRun()
   sess.group.Sq1FbForceCurrent.set([0.0] * len(sess.group.ColTuneEnable.get()))
   drv.DacCurrentNow.get()   # measure on the load board too
   ```

   **Expected (bug present):** at least sometimes the DAC holds its previous
   (~50 µA) value instead of zeroing. Note how reliably it reproduces — it is a
   race, so it may not fail every time.

### Part 2 — confirm the fix (`stop_and_zero`)

5. Re-establish the nonzero force current and a running mux (repeat steps 2–3).
6. Now use the fixed helper, which stops, waits for `Running` to drop, then zeros:

   ```python
   ops.stop_and_zero()       # stop MUX → poll TimingTx.Running==0 → write zeros
   ```

7. Verify the outputs are actually at zero — **on the load board** (0 mV across
   the 100 Ω / differential mid-scale) and via readback:

   ```python
   sess.group.ColumnBoard[0].SQ1Fb.DacCurrentNow.get()    # ~0 µA
   sess.group.ColumnBoard[0].SAFb.DacCurrentNow.get()
   sess.group.ColumnBoard[0].SQ1Bias.DacCurrentNow.get()
   ```

8. Repeat step 5–7 several times (≥5). The fix is timing-by-construction, so the
   value of the test is showing it holds **every** time across repeated runs.

## Pass criteria

- [ ] Baseline: a force write to a running DAC moves it (readback + load board agree).
- [ ] `stop_and_zero` drives all three column fast DACs (SQ1Fb, SAFb, SQ1Bias) to
      differential zero after a real muxed run, confirmed on the load board.
- [ ] Zeroing is reliable across ≥5 stop/zero cycles (no residual hold).
- [ ] (Optional) Old-ordering repro of the drop documented for the record.

If `stop_and_zero` reliably zeros → the committed SW fix is confirmed; note it on
Issue #86 and Issue #32, and the firmware pending-latch can stay *proposed* (not
required). If it still drops writes → the firmware pending-latch (option 1 in the
design doc) is needed; record the failing sequence.

## Record

**2026-09-01 — ❌ FAIL at the baseline criterion; SW mitigation insufficient.**

- **Firmware:** column board `ColumnFpgaBoard325Coord10G`, Vivado 2024.1, git
  `0x780a85ac89e9e7f14b376a91e4d866aa1eb6258f` (= `wtj-refactor` tip), built
  2026-09-01. Software `wtj-refactor`, conda env `warm-tdm-r615`.
- **Rig:** one column FEB + load board (column 3 excluded — hardware fault).
  Measurement via `DacCurrentNow` readback (load-board DMM step not reached).
- **Method:** `verify_stop_and_zero.py --diagnose --skip-cols 3` — sweeps
  commanded override vs. actual DAC output across four states.
- **Result (`cmd->now`, µA):** in **every** state the override register holds the
  commanded 50 µA but the DAC output stays 0:
  - **A** — true idle (Mode 0, run stopped, PID off): `50->0` on all channels.
  - **B** — running, PID off: `50->0`.
  - **C** — running, PID on: `50->0`.
  - **D** — after `stop_and_zero`: `0->0` (trivially, since output was already 0).
- **Interpretation:** this **fails the first pass criterion** ("a force write to a
  running DAC moves it"). The override reaches its register but never the DAC —
  not PID, not a run-only race: it fails even at true idle. So `stop_and_zero`'s
  premise ("stop the run → FSM idle → override lands") does **not** hold on this
  firmware, and its earlier emulate/readback PASS is vacuous (the DAC was never
  nonzero). The committed SW reorder cannot close Issue #32 on its own.
- **Root cause / next step:** the RTL `overrideWrValid` one-shot fix
  (`docs/design/fastdac-override-race.md`, option 1 pending-latch) is **not on
  `wtj-refactor`** — `FastDacDriver.vhd` is unchanged on the branch. This item
  needs that firmware change + a rebuild; it cannot pass on the current bitfile.
- **Not yet done:** drive a genuine nonzero output via the per-row RAM path
  (a run with nonzero `FastDacMem`/servo values) to characterize whether
  `stop_and_zero` clears a *held* bias — the override path can't create the
  stimulus here.

## References

- Issue #86 (firmware root cause + tasks); Issue #32 (original symptom, closed)
- `docs/design/fastdac-override-race.md` — full analysis + proposed FW hardening
- `firmware/common/warm_tdm/rtl/FastDacDriver.vhd` — the FSM / `overrideWrValid`
- `firmware/python/warm_tdm/_FastDacDriver.py` — `OverrideRaw`, `OverrideCurrent`,
  `DacCurrentNow`, `DacRawNow`
- `operations.stop_and_zero` — `software/python/warm_tdm_api/operations/session.py`
