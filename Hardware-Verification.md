# Hardware Verification

Hardware acceptance belongs to the original feature/fix issue. A reviewed PR
may integrate before those checks pass; its issue remains open through acceptance.
See [Development and work tracking](https://github.com/slaclab/warm-tdm/blob/pre-release/docs/WORKFLOW.md).

## Find work

- [All outstanding hardware acceptance](https://github.com/slaclab/warm-tdm/issues?q=is%3Aissue%20is%3Aopen%20label%3Ahw-verification)
- [Verification history](https://github.com/slaclab/warm-tdm/issues?q=is%3Aissue%20is%3Aclosed%20label%3Ahw-verification)
- [Hardware backlog on the board](https://github.com/orgs/slaclab/projects/43/views/2) — all open labeled acceptance issues.
- [Ready for bench](https://github.com/orgs/slaclab/projects/43/views/3) — the same queue restricted to Needs HW Test.
- [Verification history on the board](https://github.com/orgs/slaclab/projects/43/views/4) — closed labeled issues; consult their evidence and closure reason.

The full backlog includes work under development, blocked checks and failed tests
awaiting fixes. A move out of Needs HW Test does not remove an open acceptance
issue from that backlog. Keep Priority, Track and Status on the board; this page
does not duplicate them.

## Run and record a check

1. Choose an owning issue and follow its acceptance procedure on a fixed candidate.
2. Record firmware/software commits, submodules, image identity, build settings,
   board/setup, configuration and pass/fail evidence in an issue comment.
3. Keep failed/incomplete acceptance open and link corrective PRs. Close the issue
   only when its acceptance is complete, or record an explicit cancellation outcome.
4. Reference one result from related issues when the same bench run covers them.
   Do not copy status/checklists into this wiki or PR descriptions.

Existing `HW-Verify-Issue-*` URLs point to their owning issues and preserve links
to historical procedures. The completed tracking rollout is recorded in [#97](https://github.com/slaclab/warm-tdm/issues/97).

## Common bench setup

Most issue procedures start from a running server and a client. Do this once
per session.

### 1. Environment

Firmware builds and the software both live in the `warm-tdm` repo. For the
**software** side (server, GUI, client, notebooks) use the conda environment
with a recent rogue:

```bash
cd <warm-tdm>
conda activate warm-tdm-r615      # rogue 6.15.x; the base warm-tdm-env is too old
```

For **firmware** builds you must
use Vivado **2024.1** (later versions cause hold-time errors):

```bash
source /sdf/group/faders/tools/xilinx/2024.1/Vivado/2024.1/settings64.sh
```

### 2. Start the server

The server entry points are in `software/scripts/`. Match the flags to the
crate on the bench (board counts, coordinator IP, and — importantly — the row
address width the deployed bitfile was built with):

```bash
cd software/scripts
# Real hardware, headless (attach a GUI later):
python warmTdmServer.py --ip 192.168.3.11 --columnBoards 1 --rowBoards 1 \
                        --rowAddrBits 8 --maxRows 256
# Real hardware, with GUI:
python warmTdmGui.py    --ip 192.168.3.11 --columnBoards 1 --rowBoards 1
# No hardware (sanity-check the software only — will NOT exercise analog):
python warmTdmGui.py    --emulate
```

Key `warmTdmServer.py` / `warmTdmGui.py` args (from
`warm_tdm_api/_ArgParser.py`): `--ip` (coordinator board IP, default
`192.168.3.11`), `--columnBoards`, `--rowBoards`, `--rowAddrBits` (must equal the
RTL `ROW_ADDR_BITS_G` the bitfile was built with), `--maxRows`, `--gui`,
`--emulate`, `--sim`, `--pollEn`. There is **no** config-file flag — configs are
loaded at runtime (step 4).

Confirm the board is reachable first (`ping 192.168.3.11`). The server prints
the ZMQ port it serves on (default **9099**).

### 3. Connect a client

For scripted / notebook work, use the `operations` API. In a Jupyter kernel or
`python`:

```python
import warm_tdm_api.operations as ops
sess = ops.connect(host="localhost", port=9099)   # returns the default Session
ops.status()                                       # one-shot state summary
ops.print_hardware()                               # firmware build stamp per board
r     = sess.root                                  # raw pyrogue tree (client mirror)
group = sess.group                                 # the Group device
```

`ops.print_hardware()` prints each board's `BuildStamp` / git hash — **record
these in every result** so a pass is pinned to a specific firmware+software
version. A worked end-to-end example lives at
`software/jupyter/operations_template.py`.

### 4. Choose the enabled set (the anchor)

Almost every analog procedure needs an enabled set chosen **first** (see
`docs/design/muxed-run-bringup.md`): which columns and rows participate.

```python
# Match the API to the selected candidate. PR #107 introduces the new names.
if hasattr(group, "ColEnableMask"):
    group.ColEnableMask.set(0xFF)          # columns 0–7
else:
    group.ColTuneEnable.set([True] * 8)   # earlier candidates

group.RowMap1x32()                       # choose a map for the actual array
if hasattr(group, "RowReadoutOrder"):
    group.RowReadoutOrder.set([0, 1, 2, 3])
else:
    group.RowIndexOrderList.set([0, 1, 2, 3])
```

### 5. Safe state when you are done

```python
if not sess.stop_and_zero():
    raise RuntimeError("Stop/zero did not complete; inspect the server log")
```

This checks software/fast-DAC register behavior, not independent physical
measurement. Row DACs are not zeroed. Match the candidate to
[PR #107](https://github.com/slaclab/warm-tdm/pull/107)'s enabled-column fixes;
older candidates can skip disabled columns' slow outputs. The current operations
acceptance is on [#68](https://github.com/slaclab/warm-tdm/issues/68). [#86](https://github.com/slaclab/warm-tdm/issues/86)
preserves the earlier race fix and its explicit acceptance-scope decision.

---

These operations-package examples require a candidate containing PR #78. Match APIs to the selected candidate.

## Evidence format

Use the [issue evidence requirements](https://github.com/slaclab/warm-tdm/blob/pre-release/docs/WORKFLOW.md#acceptance-and-evidence).
The common setup above is reusable guidance; candidate-specific outcomes belong
on the issue. Match commands and device paths to the selected candidate's API.
