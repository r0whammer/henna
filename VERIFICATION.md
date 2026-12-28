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

## Platform coverage

Current build and hardware evidence is for Windows x64. For each
[planned target](ROADMAP.md#platforms), record the revision, Blood version,
OS and architecture or browser version, build steps and observed results.
Distinguish simulator runs from physical devices. Record any host effects
that prevent a test from running and the resulting gaps.

Compare the same actions across hosts. Find HB-CAM-017, link Ports to the
14:28 restart and check that TCP 554 recovers while Traffic keeps its own
time. In Studio LAN, select a packet byte and check that resizing preserves
the selection. Exercise focus or touch and replay timers on each host.
Shared model results alone cannot establish rendering or event delivery.

## Risk and current evidence

### Harbor workspace (#7, #31–33, #44–45, #48–51)

The default scene now opens the Harbor camera. Studio LAN remains a
separate simulation. The inventory is trusted in-memory data. No profile
store, import or live source is attached to this session. Reset replaces
only Harbor's working set. See [ports and report time](docs/ports.md),
[services and logs](docs/logs.md) and [linked review and rates](docs/review.md)
for the component contracts, generated cases and trusted boundaries.

The [integration tests](tests/harbor_test.blood) enumerate both the six
project entries and all 5,120 inventory keys. Seed 44 samples 256 sparse
scans in forward or reverse order with overlapping local event IDs. Only
the owner may supply a message. Named cases check a full working set,
reusing a retired slot and restoring a review after switching groups.
The search page has twelve rows and one lookahead. The first invalid
inventory ID must leave the active device unchanged.

Two finite models apply the production split reducer to each permutation
of two or three panes, nonempty visible subsets, visible focus, maximize
and restore, and shares from 30 to 70 percent in steps of ten. The pair
has one adjustable share. The triple has two. Every reachable layout
must keep each tool exactly once and allow each tool to reopen with focus.
The required closed graphs have 80 states and 960 edges for the pair,
3,600 states and 54,000 edges for the triple. The model excludes pixel
geometry, scroll, tab switching and report times. Review links have their
own finite domain. These checks do not prove unbounded UI behavior.

Native scenes exercise activation, keyboard focus after hiding a pane,
moving tabs, restoring filters and resizing from 1120 × 760 to 480 × 640.
The separate hardware notes below predate this shell. Live Windows focus
and scaling at high DPI and exact scroll offsets after replacing a view
remain unverified. Closing review requests focus on the original message.
The integrated scene checks that focus after a device switch and resize.

The selection model crossed the timing review threshold during integration.
With verdict reuse disabled, an isolated run took 4.76 s in the changed
tree and 5.27 s in a temporary archive of the baseline at cf74e0f.
These individual measurements show host variability and provide no
speedup claim. Both runs retain the complete Studio domain. The finder
caches the current page between input changes to avoid repeating a full
inventory scan during redraw.

### Studio LAN and offline data

| Tier | Guarantee | Evidence and boundary |
| --- | --- | --- |
| 1 · Presentation | Navigation, layout, chart and animation changes keep controls usable | Native fake-shell scenes at 1120 and 480 points exercise pointer, Tab, Enter, Space and Capture arrow keys. A Windows hardware pass at 96 DPI covered Overview through Capture, compact resize and the 480 × 640 minimum size. Compare headless renders for visual changes. The hardware pass predates device tabs and docked panes. |
| 2 · Data | Rates reconcile in integer units before formatting | Six devices, two apps each, two flows per app, three packets per flow. Fixture tests reconcile the splits, pin the last sample to 246 down and 311 up in tenths of Mbps, and check both directions at all 31 sample positions against the 400 ceiling. A differential property compares inventory sums with flow sums for 128 sampled subsets (seed 311). |
| 3 · Selection integrity | A device change resets app, flow, packet and byte. A changed app resets flow, packet and byte. A changed flow resets packet and byte. A changed packet resets byte. Reselecting a parent preserves descendants. Navigation preserves context. Only Range toggles the window. Offset and Nudge stay inside the current packet. Invalid indices do nothing. | The finite model and generated traces in `tests/selection_test.blood` exercise production `update`. A regression starts at the last byte of the last packet of the last device and rejects a packet one past the end. Tab restoration is covered separately below. |
| 3 · Frame access | Every offset belongs to exactly one displayed layer. A word needs two bytes. A selected byte must exist. | Contracts on construction, lookup and decoding, checked FrameOffset input and enumeration of every byte of all 72 generated 80-byte frames. Tests check header lengths, ports, packet IDs and checksums. Reading a nonempty field description does not establish its semantic accuracy. Checksum construction and validation share code. |
| 3 · Capture framing | Reject incomplete or inconsistent records before returning a count. Never expose bytes. | Offline prefix enumeration, finite length checks and generated mutations in [capture_test.blood](tests/capture_test.blood). |

Treat future configuration, serialization, filtering, search, history and
transformations as tier 2. Require tier 3 specifications for further untrusted parsing,
buffer and resource lifetimes, concurrency, authorization, enrollment, integrity,
retention and privacy. Live sources and persistent storage remain unverified.

### Imported byte selection (#18, tier 3)

The file never changes. Original record index, not filtered rank, identifies
a packet. No result uses the one-past ID; no selected byte exists in that
state or in an empty record. Changing packets resets the cursor; a surviving
selection keeps its offset. Notes key on absolute file position, disjoint by
#17 framing. Search compares literal bytes within a single record. Comparison
counts unequal positions and either unmatched tail. The UI emits at most 64
positions per representation and uses the same offset for both.

Ethernet, IPv4 and unfragmented TCP spans require enough bytes before each
read. The Ethernet prefix may be short. IP and TCP require their base headers,
respect declared header and IP lengths, and clip options at the capture end.
Remaining bytes are opaque. This is structural labeling, not validation of
protocol semantics, checksums, reassembly or application contents.

Run `blood test -k inspection -k offline`. tests/offline_test.blood visits
every offset of lengths 1, 3 and 97 plus an empty record, invalid indices,
all prefixes of a 90-byte options fixture, malformed IHL and fragmentation.
Seed 18 samples 256 page positions and header layouts at sizes 1–2048.
Generating every payload byte exhausted the VM byte budget; the property
instead varies only partition inputs, biasing toward IPv4/TCP, with unchanged
trial and length bounds. Arbitrary opaque payloads are not sampled by it.
Named tests check overlapping search, filters, annotations, unequal lengths
and source preservation. FakeShell activates both grids, layers and paging
at 480 × 640. Not exhaustive over interaction sequences. Native event delivery,
text editing, rendering and performance of scanning large files require host
checks; the compiler, runtime, map and #17 framing remain trusted.

### Offline import (#17, tier 3)

Only an explicit first argument `--capture` selects the separate offline scene.
The #14 scanner now accepts either byte order. During import it accumulates
validated payload spans privately and publishes them with the owned file only
after clean EOF. Failures retain neither bytes nor spans. `packet_bytes`
checks the ID and remaining length before borrowing; alignment and trailers
never enter the view. Empty packets remain distinct records.

Run `blood test -k 'offline' -k 'henna.capture '`. Import repeats every #14
prefix and checks payload boundaries, plus both little-endian fixtures and
late maximum lengths. The generated and finite #14 tests exercise the same
scanner without indexing. MemFs covers path selection and read errors;
FakeShell steps records. Verify Windows path handling and native UI separately.
Assume a user-selected regular local file and enough memory for a whole-file
read and one span per packet. Host paths, OS reads and allocation are trusted;
special files, concurrent changes, exhaustion and secure erasure are not modeled.

### Offline capture framing (#14)

[check_capture](src/data/capture.blood) accepts an immutable slice and returns
only a complete packet count or an error. Even a late error discards the count.
Every read follows a remaining-length check. Block minima protect trailer
subtraction and ensure progress. Unsigned 32-bit fields widen to u64 before
padding arithmetic. No allocation or slicing depends on a declared length.
Assume Blood slice lengths, indexing, arithmetic and native execution are sound.

The fixture profile uses big-endian Ethernet PCAP 2.4 (microseconds, nonzero
snapshot) and PCAPNG 1.0 (unknown section length, one interface, zero snapshot
means unlimited, enhanced packets only, no options). Clean EOF after a header
or whole block is acceptable, including an empty section. A captured prefix
may be shorter than the original packet. Lengths alone cannot detect changes
that still describe valid framing, including reinterpreting padding as data.
Payload contents, padding values, timestamps, protocol decoding, arbitrary
format variants, file I/O and UI integration are outside this check.

Run `blood test -k capture`. Independent expected boundaries are 24/44/65
for PCAP and 28/48/84/124 for PCAPNG. All 191 prefixes including both full
inputs are checked. The final PCAPNG total ranges over 0 through 44. Snapshot,
original and captured lengths independently range over 0 through 10 in
1,331 combinations with a fixed eight-byte padded region. Seed 14 samples
256 tapes mutating original, snapshot-relative, payload, block and trailer
lengths after a good first record. Named small witnesses retain a one-byte
short PCAP record, zero, unaligned and oversized block headers, and maximum
u32 packet size with unlimited snapshot. These are constructed regressions.
The finite checks cover only these fixture domains. Sampling and checked
contracts provide no general proof. The native proof limits above apply.

### Inventory and history filters (#13)

Search returns snapshot-local positions in input order. Selection is a
source and local ID pair, unique within the inventory. A hidden selection
has no visible position. Site and service names match exactly, text is a
case-sensitive substring, and minute bounds are inclusive. Reversed bounds
match nothing. Summing at most 2^32 - 1 unsigned 32-bit rates fits in u64.

In `tests/search_test.blood`, seed 13 samples 512 inventories of 0–9 devices
with three events per device, two sources, overlapping local IDs, duplicate
names, saved flags and variable rates. An independent category filter and
direct sum check original, reversed and cleared views. JSON round trips
check every field against the source including project membership and
history. Fixed cases exercise empty input, hidden namesakes, a singleton
time window and a sum above u32. This covers in-memory projections for
#30 and #32, excluding UI persistence, untrusted JSON and arbitrary Unicode
search semantics. The Blood JSON codec is trusted. Sampling is not proof.

### Source records (#15, tier 2)

Source and device scope must survive display reordering and missing metadata.
Only a reported active binding means TCP listening or UDP bound. A stop is
explicit, traffic alone identifies no service, and a gap leaves state unknown
even with earlier activity. No record asserts external reachability.

`tests/records_test.blood` samples 256 cases with seed 15, reusing numeric
IDs across sources, devices and flows. It checks missing and inferred fields,
reversed rows and scoped keys. Examples cover local, remote and switch ports,
socket numbers 0, 65535 and 65536, all eight transport/evidence combinations,
and a background service with a warning, recovery and later gap. The finite
table covers only binding classification. Sampling does not prove identity
uniqueness. The source must assign stable unique IDs and supply consistent
times and provenance. No external ingestion, time aggregation or UI is tested
by these record checks.

### Offline monitoring lifecycle (#19, tier 3)

Only a fresh trusted Grant while stopped starts a session. Epoch zero is
reserved and epochs never wrap. A matching source failure stops intake
immediately. Revoke, Delete and terminal Shutdown stop intake and erase
all history and view references in the same transition. Shutdown closes
the tab and absorbs every event. A new grant starts empty. Reports and
failures never start a session. A report must match both the running
epoch and current tick. Duplicate observations are idempotent.

The simulation keeps one observation per tick for two ticks. An observation
at t expires on the first Advance to t+2 or later, even during failure.
Time never moves backwards. This is a finite example policy, not a live
retention duration. Assume serialized events, advance before processing
inputs at a new time, prompt delivery of revocations and clock advances,
and authentic grant and report identities. A trusted adapter must never
relabel queued data. Snapshots contain only an epoch and tick. An open
tab may be empty. Its selection, pin and linked history cursor resolve
independently against surviving records. Closing drops all three.

The official verify walk in tests/lifecycle_test.blood starts empty and
uses production monitor_event. It explores epochs 1 and 2, ticks 0 through
2, all six identities for Report, Restore and Link, both grants and
failures, three clock inputs, Pin, Close, Revoke, Delete and Shutdown.
The required graph closes at 377 states and 11,310 edges without cutoffs.
An independent membership scan checks every arrival including revisits.
Seed 19 samples 128 traces of 32 events with wider clocks. Named replays
cover purge and same-tick regrant, stale failures, rollback, partial
expiry and a jump to the maximum tick. Keep any failing trace or shrunk
tape as a regression before enabling collection.

This covers one source and one representative tab with a pin and shared
history cursor. It excludes multiple tabs and sources interacting, actual
Desk rendering, OS permissions, timers, concurrency, persistence and
physical erasure. The model stores identities only. Blood's compiler,
native runtime and verify remain trusted. Neither the checked contract
nor the samples prove behavior outside the finite domain. The installed
toolchain has no general static contract proof command.

### Packet identity (#11)

The three sample keys per flow are immutable. List position never selects
a frame. An ID from a different device, app or flow, or a removed ID,
must leave the working selection untouched. A changed parent or missing
sample selects the first available key at byte zero. A compatible reorder
preserves the byte. Refresh must retire stale references before reinsertion.

The selection suite enumerates 24 conversations × 3 saved keys × 80 bytes
× 15 ordered nonempty subsets (86,400 restorations). Each case also sends
the original packet ID to the reducer. The native project scene switches
between samples 2 and 1 at offsets 79 and 78, then injects a reorder,
removal and mismatched ID. Boundary tests cover corrupt lists, foreign IDs,
reinsertion, pins and active changes. Empty lists are rejected because
the demo requires a frame. Refresh is an injected fixture input, disabled
during replay. These checks trust the fixed sample keys and frame lengths
and do not exhaust arbitrary sequences of refreshes, tab and pane edits.

On Windows x64 with Blood 0.0.23 and verdict reuse disabled, all 31 tests
passed in 35.88 s wall time. Blood reported 7.157 s for the graph, 832 ms
for subset enumeration and 752 ms for the project scene. The tagged graph
alone took 6.888 s, down from 16.716 s during concurrent native jobs but
still above the historical review trigger. State now hashes four additional
lists and the walk adds four edges per state. The individual costs of host
load and these changes are unresolved. No limits were reduced.
The native build and 1120 × 760 headless Overview render passed. Compared
with preview.png, the existing projects sidebar, replay header and focus
ring are visible. Live hardware input was not retested.

After integrating #13–15 and #19, the uncached selection graph alone
took 2.498 s before #11 and 5.329 s after it on the same host. The full
integrated suite executed all 45 tests successfully with verdict reuse
disabled (7.565 s for the graph). These single runs suggest a regression
and do not isolate hashing costs from other work. The native Overview
render matched the pre-#11 integration render byte for byte.

### Device panes (#29)

Layout edits must preserve device and record identity. A single slot per
tool prevents duplicates. Only Show and Close change membership. Focus
must identify an open tool whenever one exists. Resize is bounded to
40/50/60 percent. A pinned subject must survive working packet changes,
moves, closes and tab switches. Replay cannot edit a suspended dock.

The verify walk in `tests/dock_test.blood` exercises production edit_layout over
three modes, two orders, three sizes and five membership/focus states.
Twelve actions include both tools and the first invalid index for Show
and Close. The required graph is 90 states and 1,080 edges. It excludes
bookmarks, clocks and viewport geometry. Seed 29 samples 128 sequences
of 32 edits with a pinned final packet and byte. Boundary tests cover
linked time, invalid samples, stale device commands and tab cleanup.
Native scenes cover Enter after Tab traversal, pinning, rearrangement,
tab restoration and reopening at 480 × 640. Headless fixtures compare
1120 × 760 columns and the compact tab fallback. Live Windows focus and
DPI are outside these checks. The fixture IDs, Blood runtime, verification
package and UI host remain trusted. Samples are not a proof.

### Device groups (#28)

Saved project membership is immutable. Each open fixture ID occurs once
across both groups. Focus belongs to a nonempty group whenever tabs exist.
Moving and reordering preserve identity. Only closing discards a bookmark.
Invalid parents invalidate descendants before frame access.

The official verify walk in `tests/tabs_test.blood` calls production arrange on
IDs 0 and 1, invalid 6, two ordered groups, both focus positions, and
seven actions (three opens, close, move, earlier and later). It closes at
17 states and 119 edges. The arrival audit checks multiplicity, bounds,
membership changes and active focus. Seed 28 samples 128 traces of 64
edits over all six devices and wide invalid indices. Neither run exhausts
the product with bookmarks, replay timers or the Studio model below.

Native scenes at 1120 × 760 and 480 × 640 exercise project aliases,
opening, reordering, moving, switching, closing, replay navigation and
restoring Capture. A changed packet ID with slot 2 and byte 79 resets both
to zero. Separate cases cover stale ancestors. The original Inspect action
fell below the viewport with tabs open. Keep the scroll and keyboard
regression and the compact Inspect shortcut. The model found no transition
counterexample. Native host focus, hardware scaling and docked panes are
outside these tests. The compiler and immutable fixture IDs remain trusted.

### Camera replay (#12)

Presentation and data checks cover all ten minute snapshots, including an
independent table of service observations. Empty, confirmed offline and
missing reports are distinct. At 14:32 both services are unknown and the
last report is 14:31. The compact 480 × 640 scene advances actual UI timers
with injected nanoseconds, checks the first deadline, walks to the end,
steps back and verifies the suspended Studio selection reappears.

For selection integrity, Harbor must never read or mutate the suspended
packet through Studio controls. The clock suite tests pause, resume, stale
and duplicate ticks from each minute and seeks to 22 through 33 from each
running start. Seed 1432 samples 128 traces of 32 controls and stale inputs.
The Studio model below keeps its full action domain. It excludes replay
actions and does not exhaust the product with timer queues or arbitrary
ticket values. Assume fewer than 2^64 accepted clock actions per launch.
Native timers, rendering and event delivery remain trusted. No static proof
is claimed. The replay contains no real telemetry or packet samples.

### Model scope

Start at `State {}`. Explore four pages × six devices × two apps × two
flows × three packets × 80 offsets × two time windows. Each state accepts
four Go actions, Range, seven Pick and seven Profile indices, three App and
three Connect indices, four Packet keys, four Sample IDs (the three local
IDs and the next ID), 81 Offset indices, and Nudge by
-8, -1, 1 and 8. Each indexed action includes its first invalid value. The
test requires a complete walk with no depth or state cutoff, **46,080
reachable states and 5,437,440 generated edges**. Device-tab restoration is
outside this model.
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
itself took 0.45–0.57 s initially and 1.37–1.83 s on later runs. After the
packet slot was added, isolated model walks took 1.64–1.74 s; one suite run
measured the model at 2.22 s. A warm 16-test suite took 12.6 s. Two runs
with ten cached verdicts took 8.66 and 13.55 s. A fresh run during a parallel
native build took 22.70 s. Investigate repeated warm checks above 1 s, model
execution above 2 s or suite wall time above 15 s in isolation. These are review triggers,
never reasons to truncate exploration. Keep this model in ordinary tests.
Isolate future costly campaigns by tag and run them in full at milestones.

The native build passed. The default Overview PNG matched preview.png byte
for byte before the keyboard-focus ring. Headless rendering currently focuses
the first control, so `.tools\review.png` shows that ring while a live launch
starts unfocused. Capture breadcrumbs were inspected in temporary Blood render
fixtures at both scene widths with byte 79 selected. The scene tests drive
the actual links and check that the selected context survives navigation.

### Windows hardware, 26 December 2026

This machine reported 96 DPI and 100% scale on both displays: 1920 × 1080
primary and 2560 × 1440 secondary. The live window opened at 1120 × 760
logical points. Tab moved a visible cyan focus ring through the sidebar,
Enter opened Devices, and later Tab plus Enter selected Kitchen speaker and
opened Capture. Right arrow moved the selected byte from 0 to 2. Resizing
from the wide sidebar to a 500-pixel-wide compact window kept Traffic and
then Capture reachable. A 260-pixel resize request clamped to the 480 × 640
minimum; compact tabs stayed on one row. Below that minimum, before the
clamp, a 260-pixel window wrapped tab labels. Headless rendering used a 2×
backing scale on this 96 DPI host. Device tabs (#28) and docked panes (#29)
were not in this pass.
