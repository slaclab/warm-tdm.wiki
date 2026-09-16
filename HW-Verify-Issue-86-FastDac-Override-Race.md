# HW Verify — Issue #86: FastDacDriver override-write race (confirm the `stop_and_zero` fix)

The historical race-fix evidence and explicit acceptance-scope reduction are
maintained on [Issue #86](https://github.com/slaclab/warm-tdm/issues/86). Its closure
is not a physical-measurement pass. Current end-to-end operations acceptance
belongs to [#68](https://github.com/slaclab/warm-tdm/issues/68); the enabled-column
stop/zero follow-up is reviewed in [#107](https://github.com/slaclab/warm-tdm/pull/107).
Record new regressions against their owning issue and selected candidate.

This page is retained so existing links continue to work. The procedure and
recorded results were migrated during [rollout #97](https://github.com/slaclab/warm-tdm/issues/97).
[The pre-migration page](https://github.com/slaclab/warm-tdm/wiki/HW-Verify-Issue-86-FastDac-Override-Race/688fce1b43719553ef298f28ce7847f7d5ea0e3c) remains available
as historical context; its old status and merge gates are not current policy.

See [Hardware Verification](Hardware-Verification) for the live queue and common bench setup.
