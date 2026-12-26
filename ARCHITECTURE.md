# Henna architecture

Henna is one Blood package in the henna namespace. The only runtime dependency is Blood's native UI package. The window host runs in [src/main.blood](src/main.blood). No background service, network access or persistent store is required.

## Platform boundaries

The current host opens a native window on Windows x64. The
[platform roadmap](ROADMAP.md#platforms) calls for native Linux and macOS
hosts, a browser host for Blood compiled to WebAssembly and, later, Android
and iOS apps.

Keep device identity, history, selection and replay transitions in shared
Blood code. Hosts translate keyboard, pointer or touch input into actions
and supply time, rendering and lifecycle events. For example, a host
schedules a replay tick, and the shared clock decides whether it is stale.
Keep access to files and telemetry explicit per host. A viewer can use the
simulated workspace even when a collection source is unavailable.

## Source layout

[Source records](src/data/records.blood) define the offline data vocabulary
for Ports and Services & Logs. A source assigns stable device IDs. Within a
device it assigns flow, service and event IDs, with one event sequence for
logs and gaps. Packet IDs belong to a flow. Port rows group local sockets
by device, transport and number. Multiple snapshots share a subject key.
Times are milliseconds on a common timeline within a source. Service numbers
on messages, flows and bindings refer to the enclosing device. Harbor
joins by source and device. The log fixture retains seconds within a
report minute, and the port evidence stores milliseconds.

Blood discovers nested files in this package. Keep the `henna` namespace
and run commands from the folder containing `package.blood`.

| Location | Responsibility |
| --- | --- |
| [src/main.blood](src/main.blood) | Open the native window and start the scene |
| [src/data/](src/data/) | Simulated inventory, rates, connections, frame construction and field decoding |
| [src/state/](src/state/) | Deterministic selection, tab, dock and replay transitions |
| [src/ui/](src/ui/) | Views, styling and native event dispatch, including timer scheduling in [events.blood](src/ui/events.blood) |
| [tests/](tests/) | Unit tests, generated properties, finite models and native scenes |

For a change to a tool, start with its state transition and the matching
`*_test.blood` file. For example, [dock.blood](src/state/dock.blood) owns
the layout, [pane_view.blood](src/ui/pane_view.blood) renders it and
[dock_test.blood](tests/dock_test.blood) exercises both. Shared scene input
helpers live in [scene_helpers.blood](tests/scene_helpers.blood).

## Investigation state

The native entry point initializes [Harbor](src/state/investigation.blood).
Its Book holds up to six working slots. Each slot resolves through
`Desk.owners` to an immutable [inventory ID](src/data/harbor.blood).
Only the source and local ID together identify a device. A slot belongs
to one device until closed. Opening a different ID in a free slot starts
with fresh selections, layout and review state. Search pages hold twelve
results plus a lookahead. The six project entries stay independent of tabs.

The [shell](src/ui/harbor.blood) composes the report controls, service
views and [pane stack](src/ui/stack.blood). Review keeps a separate layout
and independent references for Ports and Traffic. Closing it restores
the report and port selection. Studio LAN keeps its original Book and
packet records so its flows cannot be attributed to the Harbor camera.

[src/state/selection.blood](src/state/selection.blood) owns State and the message reducer. Go switches workspaces without losing selection. Profile selects a device and opens Devices. Changing device, application or connection resets only selections below it. The byte offset determines the active layer. Range selects the last five or fifteen minutes independently of the investigation.

[src/data/demo.blood](src/data/demo.blood) supplies six fixtures in descending combined throughput order. Rates use integer tenths of Mbps. The newest half-minute sample sums the same records the inventory displays. [src/data/flows.blood](src/data/flows.blood) assigns two application slots per device and two connection slots per application. Each demo flow ID combines the device and both slots independently of display order. Rates are divided in integer kbps with the remainder assigned to the primary slot. These IDs are local to the fixed snapshot.

[src/data/frame.blood](src/data/frame.blood) constructs three outbound 80-byte Ethernet frames per flow including IPv4 and TCP checksums. Packet identity is the flow ID and sample slot, independent of list order. Changing device, application or connection clears the packet and byte. The TLS record body is opaque simulated data. [src/data/fields.blood](src/data/fields.blood) decodes fields at fixed offsets. [src/ui/inspector.blood](src/ui/inspector.blood) synchronizes both byte views. The layout assumes no IP or TCP options. A future file reader must validate lengths and determine field boundaries before displaying external records.

## Device tabs

The Work and Home lists are fixed project memberships. Both reference
Phone by the same immutable fixture ID. The two ordered groups hold only
IDs and focus positions. Studio LAN opens on Devices. Harbor opens on Ports.
Moving a tab appends it to the other group. Closing selects the neighbor
on the right when possible, then the left, then the other group. Closing
the last tab returns to Overview. Closed tabs discard their bookmarks.

Desk owns the active investigation and saves it before switching. Restore
checks the device, app and flow slots, flow ID, sample membership, packet ID and
offset in parent order. App slots are stable within this immutable fixture.
Each open device keeps four ordered lists of immutable sample keys, one
per conversation. Packet rows emit the full packet ID. A delayed click
can only select a currently listed frame in the active conversation.
The fixture refresh input accepts nonempty, duplicate-free subsets.
Reordering keeps the selected key and byte. Removing the key selects
the first remaining sample at byte zero, including in suspended tabs
and pinned panes. Closing the tab discards these fixture overrides.
Replay owns a single timer sequence across tabs. The two group cards share
one full editor, with independent page, range and selection per device.
Tabs last for this process only.

## Device panes

Each open fixture owns one Dock. Traffic and Capture have fixed identities
independent of order, open flags and split ratio. The split can use columns,
rows or tabs. Below 856 points of content width, columns display as tabs
without changing the requested split. The smaller side gets at least 40%.
Pane bodies scroll independently. Closing a pane keeps its settings for
reopening. Closing the device tab clears the dock.

Unpinned tools follow the device investigation. A pin stores a validated
bookmark and uses the same parent checks as tab restoration. Its read-only
reference is independent of the time cursor. Linking joins the device's
shared half-minute LAN history sample and unlinking freezes that sample.
Only LAN download history varies with this cursor. The simulated flow and
packet records are a snapshot. Harbor event review uses the separate
[review reducer](src/state/review.blood) and device-specific rate samples.

## Camera replay

The original camera playback is a separate scenario for empty and offline
states at 14:23 and 14:24. The investigation fixture has reports at those
minutes. The Studio LAN indices remain suspended while playback is active.
Only navigation and replay controls are accepted,
and no Studio inventory or packet view is built. The compact Capture view
puts layers directly under the scroll container. Only wide Capture uses a
packet row, so tests check the layout appropriate to their viewport.

The replay starts empty at 14:23 and explicitly offline at 14:24. Reports
from 14:25 through 14:31 describe the two services. A gap carries the last
report minute and supplies no current service observations. No traffic or
packet data is inferred from service state. The reducer accepts explicit
minute seeks and numbered ticks. The UI schedules one tick per running step
and ignores retired tickets. Late host delivery slows playback without
skipping observations. Returning to Studio resets the replay.

## Presentation

- [src/ui/design.blood](src/ui/design.blood) defines colors, typography, panels and interactive styles. Style IDs belong to the current frame. Focused controls draw a cyan ring.
- [src/ui/shell.blood](src/ui/shell.blood) reads the viewport width and switches from a sidebar to tabs below 900 logical points. Each workspace has a keyed scroll container.
- The window minimum is 480 × 640 logical points so compact tabs stay on one row. Capture binds arrow keys, Home and End to the selected byte.
- [src/ui/overview.blood](src/ui/overview.blood) draws two histories with a shared zero baseline and a 40 Mbps ceiling. At 30 intervals the canvas uses 120 triangles and 65 strokes including grid lines. Blood 0.0.23 allows 128 triangles and 256 strokes per canvas. Downsample longer histories before drawing.
- [src/ui/explore.blood](src/ui/explore.blood) shares inventory and application rows between Devices and Traffic. Capture replaces inventory with protocol layers and a byte grid. Compact layouts stack these panels. Byte ranges are inclusive and exclude the Ethernet frame check sequence.

## Verification and future sources

[src/state/lifecycle.blood](src/state/lifecycle.blood) simulates a single
authorized source offline. It is deliberately separate from the fixture
Desk. A grant epoch and observation tick identify each history entry, so
reusing a ring slot cannot revive a stale bookmark. Failure leaves retained
history readable until expiry. Deletion retires the session to prevent a
queued report from refilling history. See the [safety specification](VERIFICATION.md#offline-monitoring-lifecycle-19-tier-3)
before connecting any source.

[tests/navigation_test.blood](tests/navigation_test.blood) drives native scene activations, keyboard traversal and resize with a fake shell. Tests in [tests/demo_test.blood](tests/demo_test.blood) check rates and chart bounds. Use the README commands for native rendering and testing.

Keep future OS telemetry outside drawing and state transitions. Feed the same presentation layer from explicit, authorized sources with provenance and collection status. Preserve the offline demo as a deterministic test fixture.

## Correctness boundaries

The window adapter forwards messages to the effect-free `update` function.
An invalid profile used to navigate to the previous device. All invalid
indices now leave the whole state unchanged so a rejected selection cannot
present stale context as a successful request. The model calls this same
reducer and audits the before/after relationship independently. It starts
at the default state. Arbitrary struct construction bypasses the reducer.

The fixed frame builder owns its buffer. The inspector borrows the bytes,
and only accepts offsets within this layout. Layer boundaries are half-open
internally. Subtract one only when displaying the inclusive last byte.
Keep external data out of these trusted helpers until lengths and structure
have been validated with recoverable errors. Introduce source-specific
validated types as soon as the fixed fixture assumptions stop holding.

Keep algorithms pure and model resource lifetimes with explicit transitions.
Use Blood effects at the network, clock, randomness, storage and OS boundaries.
Supply test layers or recorded inputs there so failures can be replayed.
Keep visibility and permission decisions in deterministic policy functions.
The [verification inventory](VERIFICATION.md) records what these checks cover.
