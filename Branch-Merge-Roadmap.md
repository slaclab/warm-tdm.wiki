# Warm-TDM integration roadmap

The [workflow policy](https://github.com/slaclab/warm-tdm/blob/pre-release/docs/WORKFLOW.md)
defines integration and acceptance. Use the
[project board](https://github.com/orgs/slaclab/projects/43) for priority and status,
and the [owning issues](https://github.com/slaclab/warm-tdm/issues) for acceptance.
This page records dependency decisions; it does not maintain a second status list.

## Unwinding the existing stack

The dependency snapshot below was reconciled during [rollout #97](https://github.com/slaclab/warm-tdm/issues/97).
It describes prerequisites, not instructions to merge a child into its parent branch.

```text
pre-release
  ├─ #78 wtj-refactor — operations foundation (#68)
  │    ├─ sensor-wafer-sim (#98)
  │    │    └─ fix-fas-tune (#99)
  │    └─ #87 fp-pid (#70)
  │         └─ #88 cleanup (#70)
  │              └─ channelization (#82)
  └─ #79 tes-bias-waveform (#55) — independent
```

Land each prerequisite into `pre-release` after its required review and appropriate
software/simulation/build checks. Merge `pre-release` into its dependents, resolve
conflicts, and retarget each dependent PR to `pre-release` when its prerequisite
has landed. Open new feature PRs against `pre-release` with prerequisite links.
Keep hardware acceptance open on the owning issue; it does not require keeping
the implementation branch open. Do not rebase.

- **Operations first:** #78 supplies the shared operations and stream-reading
  foundation. Its live-array acceptance is on #68; physical stop/zero is on #86.
- **Sensor/FAS and FP are separate continuations:** `sensor-wafer-sim` and `fp-pid`
  both contain the operations foundation. The FAS branch contains the sensor
  work. Sensor/FAS development does not have to wait for FP hardware acceptance.
- **Resource cleanup follows FP:** #88 reviews the firmware/resource delta;
  the earlier software cleanup was already delivered through #67 and #78.
- **Channelization follows the resource interface:** #82 was based on `cleanup`
  because its frame-builder changes interact with `GEN_PID_DEBUG_G` and the
  matching host stream reader. This is a code dependency, not an inherited
  hardware-before-integration gate. Verify current ancestry before landing;
  a branch that once contained another branch may not contain its latest commits.
- **Regression capability has its own owner:** #90 tracks the cocotb/GHDL/VCS
  harness and its FP dependencies. Its simulation results support integration
  decisions; they do not replace physical acceptance.
- **Independent work can land independently:** #79, Docker PR #58 and setup
  documentation PR #74 do not wait for this whole stack. The maxRows firmware
  work remains on #73; its issue defines the interface and acceptance.

## 2026-09-15: FP-PID and resource cleanup converge into channelization

This supersedes the `#87 fp-pid → #88 cleanup → channelization (#82)` sub-chain
in the snapshot above.

Investigation showed the floating-point PID / accumulator-split core (Issue #70,
Floating-point PID firmware) is **shared history** between `fp-pid` and
`channelization`, and that `channelization` already carries the
resource-optimization RTL of PR #88 (Resource-optimization RTL + legacy-Python
removal) — `GEN_PID_DEBUG_G`, the FAST_DAC BRAM path, ROW_ADDR_BITS slicing — plus
the self-describing frame header of Issue #82 (Self-describing data frames +
channel-layout cleanup). The float PID-debug stream needs that header: `fp-pid`'s
interim bare-body frame cannot be decoded by the host stream reader, whereas Issue
#82's `FormatType`-tagged 16-byte header dispatches PID_FIXED vs PID_FLOAT.

Decision: **land the FP-PID firmware and the resource-optimization RTL through
`channelization`, not as independent PRs.** PR #87 (Floating-point PID firmware)
and PR #88 (Resource-optimization RTL + legacy-Python removal) are **superseded**
by the channelization integration; Issue #70's hardware acceptance now rides on
it. This avoids maintaining two divergent `AdcDspFp` forks and ships the
tagged-frame format once instead of landing an interim format and replacing it.

Enacted as a delta-reducing pair of merges on the `channelization` worktree
(merge, not rebase):
1. `pre-release` → `channelization` — brings the operations/tuning foundation
   (PR #78 operations refactor, the tuning refactor, and the FAS-tune work)
   current; near-clean (one legacy-Python file kept deleted; surf advanced to the
   cosim floor).
2. `fp-pid` → `channelization` — residual was the timing "logical row" rename and
   the operations-layer fixes; conflicts confined to the rename-vs-framing core,
   resolved by keeping channelization's framing and applying the `logicalRow`
   naming. `USE_FLOAT_PID_G` defaults true.

Ancestry verified after the merges: `pre-release` and `fp-pid` are fully contained
in `channelization`, and `cleanup`'s only unique content (the `surf.Ad9681Readout`
merge fix) is already reflected there. Still owed before landing: elaboration /
synthesis (Vivado 2024.1 for the build, 2025.1 for the FP IP in simulation), the
VHDL↔PyRogue register cross-check across the accumulator-split offset shifts, and
the closed-loop cosim verification (Issue #90 harness). Integrated locally on the
worktree; pending those checks and push.

## Reference branches (keep, never merge)

Deliberately kept as a permanent reference; **not** merge candidates and not
triage. Leave them alone.

- **`vesper`** — one-off test project for the Vesper/Boreas amplifier
  column-board variant (device driver, SA bias/offset variant, Boreas config +
  aux-DAC wiring, amp-model→config linkage). Never merges; untracked by design.
- **`artix-us`** — exploration of an **Artix UltraScale+ (AU25P)** column-board
  design (fit + power draw). No board uses this chip today; one is expected
  years out. Compiles end-to-end, clock tree structurally complete, but **timing
  closure not achieved** on `ColumnAu25p`. Status:
  [docs/plans/artix-usp-port/PROGRESS.md](https://github.com/slaclab/warm-tdm/blob/artix-us/docs/plans/artix-usp-port/PROGRESS.md).
  Two pieces here could be worth mainlining later (only once a second FPGA
  architecture is actually planned):
  - **Platform-split RTL** — `{7s,Usp}` variants of ClockDist / Timing Ser-Des /
    Timing Tx-Rx PHY / EthPhy / PgpPhy (+ `PgpRingRouter`).
  - **XDC restructure**, especially the `1g`/`10g` constraint split
    (`WarmTdmCore2_{7s,usp,1g,10g}.xdc`) — potentially mergeable on its own,
    independent of the AU25P chip.

## Branch retirement

After integration, check the actual branch tip against `pre-release` before
retiring a feature branch, and retain its issue while acceptance is outstanding.
Do not delete branches merely because an old table says their work is captured.
Keep `gh-pages` as the documentation publishing branch and the reference branches
above. No branch deletion is part of the policy migration.

The [pre-migration roadmap](https://github.com/slaclab/warm-tdm/wiki/Branch-Merge-Roadmap/688fce1b43719553ef298f28ce7847f7d5ea0e3c)
preserves earlier sequencing decisions and inventory. Its hardware merge gates
and status claims are historical.
