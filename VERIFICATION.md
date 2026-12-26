# Verification in Henna

State the observable guarantee first. Use the cheapest Blood-native check
that can detect its violation, then add stronger checks where the cost of
failure warrants them. Keep the fixture, reducer and test inputs deterministic.

## Toolchain

Windows x64, Blood 0.0.23 (#5451f8f8), official [verify package](https://github.com/anomalyco/blood/tree/v0.0.23/pkg/verify)
locked as a test dependency. Inspect the installed surface with `blood guide
language`, `blood guide testing` and `blood guide effects`.

- The compiler checks types and ownership. Refinements can trap on violation.
  Use `.check` to obtain an option for fallible inputs. Internal `requires`
  and `ensures` express checked contracts. Never rely on a trap to reject a file.
- Native tests can run `verify.property` with a std.Tape, including shrinking
  and replay. Direct test parameters `(seed: u64, mut t: std.Tape)` require
  the VM, which cannot host our native UI suite. The package also offers
  differential comparison, simulation, conformance and liveness drivers.
- The [compiler verifier](https://github.com/anomalyco/blood/tree/dev/compiler/prove)
  checks intermediate code and can discharge individual guards. The installed
  CLI exposes no general static contract proof or backend equivalence command.
  Track [static contracts](https://github.com/anomalyco/blood/issues/1478)
  and [translation validation](https://github.com/anomalyco/blood/issues/1753)
  as proposals. Reassess only Blood-native approaches.

## Risk and current evidence

| Tier | Guarantee | Evidence and boundary |
| --- | --- | --- |
| 1 · Presentation | Navigation, layout, chart and animation changes keep controls usable | Native fake-shell scenes at 1120 and 480 points exercise navigation, layer and byte actions. Compare headless renders for visual changes. Hardware DPI, keyboard focus and resizing remain open. |
| 2 · Data | Rates reconcile in integer units before formatting | Six devices, two apps each, two flows per app. Fixture tests reconcile the splits, pin the last sample to 246 down and 311 up in tenths of Mbps, and check both directions at all 31 sample positions against the 400 ceiling. A differential property compares inventory sums with flow sums for 128 sampled subsets (seed 311). |
| 3 · Selection integrity | A device change resets app, flow and byte. A changed app resets flow and byte. A changed flow resets byte. Reselecting a parent preserves descendants. Navigation preserves context. Only Range toggles the window. Invalid indices do nothing. | The finite model and generated traces in `selection_tests.blood` exercise production `update`. A regression starts at the last byte of the last device and rejects a profile one past the end. |
| 3 · Frame access | Every offset belongs to exactly one displayed layer. A word needs two bytes. A selected byte must exist. | Contracts on construction, lookup and decoding, checked FrameOffset input and enumeration of every byte of all 24 generated 80-byte frames. Tests check header lengths, ports and checksums. Reading a nonempty field description does not establish its semantic accuracy. Checksum construction and validation share code. |

Treat future configuration, serialization, filtering, search, history and
transformations as tier 2. Require tier 3 specifications for untrusted parsing,
buffer and resource lifetimes, concurrency, authorization, enrollment, integrity,
retention and privacy. These features have no current verification coverage.

### Model scope

Start at `State {}`. Explore four pages × six devices × two apps × two
flows × 80 offsets × two time windows. Each state accepts four Go actions,
Range, seven Pick and seven Profile indices, three App and three Connect
indices, and 81 Offset indices. Each indexed action includes its first
invalid value. The test requires a complete walk with no depth or state
cutoff, **15,360 reachable states and 1,628,160 generated edges**.
The arrival key includes the edge audit result so an invalid return to a
previously reached state remains visible. A bounded or unknown verdict fails.

Separately, seed 1482 runs 200 sampled traces of 32 messages including wide
unsigned indices. This does not exhaust u64 inputs. No claim extends to
arbitrary initial states, OS event delivery, rendering or future data sources.
We trust the Blood compiler, runtime, verify implementation, native backend,
UI and host. The fixed fixture layout excludes options and the Ethernet FCS.

## Workflow and results

Use the [Windows setup](README.md#build-on-windows-x64). Run these commands
from the package root. Keep the default incremental store and verdict cache.

```powershell
blood test -k "generated"
blood test --skip-tag model
blood test --tag model
blood check
blood test --slowest 5
blood build -o Henna.exe
.\Henna.exe --headless-render .tools\review.png --frames 2
```

The first three commands are iteration options. Run the full suite after
edits and include build, visual comparison against preview.png and relevant
hardware checks at milestones. Use a writable output directory if .tools
is absent. For fresh verdicts set `$env:BLOOD_NO_VERDICT_CACHE=1` in a
temporary shell. Time wall cost with a stopwatch and compare with `--slowest`.

On failure retain the emitted action trace or minimized tape and original
seed. Rerun the named test with `-k`. Use the package's `replay:` input
for property tapes. Reserve CLI `--replay` for compatible VM test tokens.
Reduce to a named regression, verify it fails before the fix and keep it
afterwards. Explain specification changes and record any coverage loss.

The initial integrated suite passed all 13 tests. Local warm checks took
0.38–0.59 s. With verdict reuse disabled the eight-test baseline took
4.46–7.52 s and the expanded suite 6.99–9.27 s (11.48 s on first integration).
These separate runs include compilation and host variability. The model
itself took 0.45–0.57 s initially and 1.37–1.83 s on later runs. Two runs
with ten cached verdicts took 8.66 and 13.55 s. A fresh run during a parallel
native build took 22.70 s. Investigate repeated warm checks above 1 s, model
execution above 2 s or suite wall time above 15 s in isolation. These are review triggers,
never reasons to truncate exploration. Keep this model in ordinary tests.
Isolate future costly campaigns by tag and run them in full at milestones.

The native build passed. The default Overview PNG matched preview.png byte
for byte. Capture breadcrumbs were inspected in temporary Blood render
fixtures at both scene widths with byte 79 selected. The scene tests drive
the actual links and check that the selected context survives navigation.
