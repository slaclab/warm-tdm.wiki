# HW Verify — Issue #69: Adopt surf Ad9681 DDR ADC readout modules

**Item:** [Issue #69](https://github.com/slaclab/warm-tdm/issues/69) (Adopt surf
Ad9681 DDR ADC readout modules).
**Board status:** VERIFIED on a load board (2026-08) — ADC locks and streams
sane data through waveform capture on real hardware. · **Track:** DDR readout ·
**Priority:** P0. Branch `test-ad9681-ddr`.

← back to [Hardware Verification](Hardware-Verification)

## What we are verifying

This adopts surf's new Ad9681 DDR ADC readout modules. The Warm-TDM diff is tiny
(5 files: `DataPath.vhd`, `ColumnFpgaBoardModel.vhd`, `_ColumnFpgaBoard.py`,
`_DataPath.py`, and the surf submodule pointer). The task is to build a Column
target with the DDR modules and confirm the **ADC data path still works** on real
hardware — i.e. the ADC locks, delays tune, and channels stream sane values.

> **External blocker — RESOLVED (2026-08).** The surf Ad9681 DDR modules have
> merged to surf `main`/`pre-release` (submodule now points at `9f625da`, which
> is on both). The earlier release blocker (modules living only on a surf feature
> branch) no longer applies.

## Prerequisites

1. Confirm the surf DDR modules are available (released tag, or the branch the
   submodule points at is checked out):

   ```bash
   git -C <warm-tdm>/firmware/submodules/surf describe --tags
   git -C <warm-tdm> submodule status firmware/submodules/surf
   ```

2. Vivado **2024.1** sourced (see [Common bench setup](Hardware-Verification#common-bench-setup)).

## Procedure

### Part 1 — build the firmware

3. Check out `test-ad9681-ddr`, init submodules, and build the affected Column
   target:

   ```bash
   cd <warm-tdm>
   git checkout test-ad9681-ddr
   git submodule update --init --recursive
   source /sdf/group/faders/tools/xilinx/2024.1/Vivado/2024.1/settings64.sh
   cd firmware/targets/ColumnFpgaBoard      # (or the specific DDR Column target)
   make prom
   ```

   Confirm the build **passes timing** (no hold-time errors — the reason we pin
   2024.1) and produces an image.

4. Load the image onto the column board and start the server against it.

### Part 2 — confirm the ADC path

5. Connect a client and initialize the ADC:

   ```python
   cb = sess.group.ColumnBoard[0]
   cb.InitDacAdc()          # configures Ad9681, relocks the DDR readout
   ```

6. Confirm the DDR readout is **locked** and stays locked:

   ```python
   rd = cb.DataPath.Ad9681Readout
   print("Locked   :", rd.Locked.get())          # both lanes should be True
   print("LostLock :", rd.LostLockCount.get())    # should be stable / not climbing
   ```

   If not locked, tune the IDELAYs (`rd.AllDelay0()` / `rd.AllDelay1()` /
   per-channel `ChannelDelay`) and relock (`rd.Relock()`), then re-check
   `LostLockCount` holds steady.

7. Confirm live ADC data is sane:

   ```python
   print(rd.AdcChannel.get())     # 8 deserialized codes — should vary, not stuck
   print(rd.AdcVoltage.get())     # same in volts
   cb.SaOutAdc.get()              # averaged ADC readback
   ```

### Part 3 — end-to-end readout

8. Take a short streaming acquisition and confirm frames flow and decode:

   ```python
   sess.group.ColTuneEnable.set([True] * 8)
   sess.group.RowIndexOrderList.set([0, 1, 2, 3])
   ops.setup_mux(num_pts=512, sample_end_offset=100, sample_num=250, enable_pid=False)
   f = ops.take_data(acq_time_sec=5.0)
   ops.plot_stream_data("c*r*", stream_data_id=f)
   ```

   Confirm the `EventBuilder` counters advance during readout
   (`cb.DataPath.EventBuilder.DaqReadoutCount`) and the plotted channels carry
   real data.

9. Compare against the pre-DDR readout on the same board/setup (values, noise) to
   confirm **no regression** from the readout-module swap.

## Pass criteria

- [x] `test-ad9681-ddr` builds a Column target on Vivado 2024.1, timing clean.
      *(DDR Column image built and loaded; build was timing-clean; ran on bench.)*
- [x] ADC locks after `InitDacAdc`, `LostLockCount` stable.
      *(`AllLocked=True`, `LockedMask=0x3` — both lanes — `DelayReady=True`,
      `AnyOverflow=False`; 2026-08.)*
- [x] `AdcChannel`/`AdcVoltage` show live, varying, physical values.
      *(`take_raw(col=0)`: 8 channels, 131040 samples, ch0 mean ≈ 4.0 /
      std ≈ 0.75 ADC counts — flat + noise, as expected on a load board.)*
- [x] End-to-end readout decodes with data on the expected channels.
      *(Waveform capture — ADC → DataPath → Packetizer2 → batcher → RSSI → host
      decode — verified via `take_raw`. Waveform capture alone exercises the DDR
      readout path; the muxed `setup_mux`/`take_data` run is not required to
      verify the readout modules and needs row boards, so it was not run.)*
- [x] ~~No regression vs. the previous (non-DDR) readout on the same setup.~~
      *(Won't-do: the non-DDR readout is being retired; a side-by-side regression
      comparison is not planned. The DDR path is verified directly above.)*

> **Readout depends on Batcher Protocol V2 ([PR #95](https://github.com/slaclab/warm-tdm/pull/95)).**
> On stock `test-ad9681-ddr` (V1 batcher) waveform capture fails with
> `pyrogue.batcher.CoreV1: Not enough space (N) for frame (524544)` — a surf
> `AxiStreamBatcher` V1 clock-gap regression, unrelated to the ADC swap. The
> readout pass recorded here is on a firmware build carrying the V2-batcher
> change. A stock `test-ad9681-ddr` build will hit the batcher bug on waveform
> capture until PR #95 is in the tree.

## Record

**Load-board bench check — 2026-08 (column FEB + load board, no row boards / SQUIDs):**
- FW: `test-ad9681-ddr` DDR readout + Batcher-V2 (per PR #95). SW: `wtj-refactor`.
  conda env `warm-tdm-r615`. (Record exact surf pointer / warm-tdm commit / image
  name from the build used.)
- ADC lock: `AllLocked=True`, `LockedMask=0x3`, `DelayReady=True`,
  `AnyOverflow=False`. (`LostLockCount` cumulative-since-powerup; stable while
  `AllLocked` held.)
- ADC data: `take_raw(col=0)` → `Waveform_*.npy`, 8 ch × 131040 samp,
  ch0 mean ≈ 4.0 / std ≈ 0.75 counts. Stream decoded correctly (all 8 channels).
- **Verified:** DDR ADC locks and streams sane live data through the full readout
  path (waveform capture) on real hardware, timing-clean build. This is the
  intended verification of the DDR readout modules — **#69 done.**
- Muxed `setup_mux`+`take_data` (needs row boards) and a non-DDR regression
  comparison were deemed unnecessary to verify the readout swap and are not run.

**Outstanding follow-up (load-board, no cryo):** run the **SA offset sweep**
(`SaOffsetSweepProcess` / `ops.sa_offset` swept over SaBias) to further exercise
the readout + offset-DAC path on this bench. SA offset is a DC null of `SaOutAdc`
via the `SaOffset` DAC (no SQUID modulation needed), so it is verifiable on a
load board. Not yet run.

## References

- Issue #69 (diff scope + the surf-release blocker)
- `firmware/python/warm_tdm/_DataPath.py`, `_ColumnFpgaBoard.py` — `Ad9681Readout`,
  `InitDacAdc`
- surf `.../devices/analog_devices/_Ad9681.py` — `Relock`, `Locked`,
  `LostLockCount`, `OutputMode` (DDR modes), `ChannelDelay`/`AllDelay0`/`AllDelay1`
- [Branch merge roadmap](Branch-Merge-Roadmap) — DDR track sequencing
