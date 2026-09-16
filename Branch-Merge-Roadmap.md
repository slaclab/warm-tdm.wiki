# Warm-TDM integration roadmap

The [workflow policy](https://github.com/slaclab/warm-tdm/blob/pre-release/docs/WORKFLOW.md)
defines integration and acceptance. Use the
[project board](https://github.com/orgs/slaclab/projects/43) for priority and stage,
[issues](https://github.com/slaclab/warm-tdm/issues) for unfinished work and acceptance,
and [open PRs](https://github.com/slaclab/warm-tdm/pulls) for implementation review.
This page explains dependencies; it does not duplicate their live checklists.

## Consolidated integration

The operations, sensor-model and tuning foundations are recorded by
[#78](https://github.com/slaclab/warm-tdm/pull/78),
[#101](https://github.com/slaclab/warm-tdm/pull/101),
[#102](https://github.com/slaclab/warm-tdm/pull/102),
[#104](https://github.com/slaclab/warm-tdm/pull/104) and
[#105](https://github.com/slaclab/warm-tdm/pull/105). Their acceptance decisions
remain on the owning issues; a merged PR is not a hardware-pass claim.

```text
pre-release
  ├─ operations follow-up #107 (ops-fixes)
  │    └─ merge its integrated baseline into channelization
  └─ consolidated firmware integration #106 (channelization)
       ├─ frame/file identity and stream routing #82
       ├─ accumulator + integer/FP PID + resource/compatibility work #70
       └─ regression framework #90
```

[#106](https://github.com/slaclab/warm-tdm/pull/106) supersedes the former
[#87](https://github.com/slaclab/warm-tdm/pull/87) →
[#88](https://github.com/slaclab/warm-tdm/pull/88) stack. Its tagged frame header
lets the host distinguish integer and float PID data, avoiding an intermediate
bare FP format and divergent controller implementations. Retain the old PRs as
historical reviews; do not land them independently.

The September 16 ancestry audit found all `ops-fixes` work through `5549d4c` in
`channelization` at `fae7151`. The only unique `fp-pid` tip commit is a SURF pin
update already superseded by the newer descendant on `channelization`; the only
non-merge commit unique to `cleanup` corrects the ADC entity name already used
there. These facts justify the consolidation, not automatic acceptance of the
combined firmware. Later fixes to #107 must also reach #106.

Land coherent prerequisites into `pre-release`, merge that baseline into
dependents, resolve conflicts and inspect the remaining diff. Do not rebase or
merge child PRs into feature branches. Required software, simulation and Vivado
2024.1 build checks precede integration; physical acceptance may follow on the
owning issue. `pre-release` is not automatically a verified release candidate.

## Separate workstreams and ownership

| Work | Owner and design context |
|---|---|
| Frame identity, channels and compatibility | [#82](https://github.com/slaclab/warm-tdm/issues/82), [format contract](https://github.com/slaclab/warm-tdm/blob/channelization/firmware/common/DataChannelization.md) |
| Integer/FP correctness, resource configurations and system/build acceptance | [#70](https://github.com/slaclab/warm-tdm/issues/70), [FP implementation evidence](https://github.com/slaclab/warm-tdm/blob/channelization/docs/plans/pid-cosim-verification/FP_FIX_IMPLEMENTATION.md) |
| Regression tools and generated-IP qualification | [#90](https://github.com/slaclab/warm-tdm/issues/90), [native vendor bench](https://github.com/slaclab/warm-tdm/blob/channelization/firmware/simulations/AdcDspFpTb/README.md) |
| Operations and enabled-set behavior | [#68](https://github.com/slaclab/warm-tdm/issues/68), [#83](https://github.com/slaclab/warm-tdm/issues/83), [#107](https://github.com/slaclab/warm-tdm/pull/107) |
| Sensor-model and FAS/tuning work | [#98](https://github.com/slaclab/warm-tdm/issues/98), [#99](https://github.com/slaclab/warm-tdm/issues/99) |
| Leading empty frame/readout-count defect | [#100](https://github.com/slaclab/warm-tdm/issues/100); parser tolerance is not a fix |
| Runtime row-capacity discovery | [#73](https://github.com/slaclab/warm-tdm/issues/73); software row sizing alone does not complete it |
| PID analyzer proposal | [#108](https://github.com/slaclab/warm-tdm/issues/108); independent of decoder repairs |
| Larger RSSI segments / throughput proposal | [#109](https://github.com/slaclab/warm-tdm/issues/109); distinct from configurable window depth |

[#44](https://github.com/slaclab/warm-tdm/issues/44) owns physical gain
interpretation; [#42](https://github.com/slaclab/warm-tdm/issues/42) and
[#52](https://github.com/slaclab/warm-tdm/issues/52) retain their physical servo
investigations. Model-based regressions do not close those issues.
Multi-Group decisions (#80), tune-point persistence (#81), notebook curation
(#56), selectable locking slope (#27), and AD5679R deferred writes (#103) remain
separately scoped. Docker/setup PRs #58/#74 do not depend on the firmware stack;
their own review, integration and runtime checks determine readiness.

## Evidence and release boundary

Use [Hardware Verification](Hardware-Verification) and a fixed candidate.
GHDL models, generated vendor IP, full GroupTb, timing closure and bench results
establish different properties. Old cosim passes do not transfer automatically
to later arithmetic, model, format or configuration changes. Preserve exact
source/IP revisions and artifacts in issue evidence.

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
