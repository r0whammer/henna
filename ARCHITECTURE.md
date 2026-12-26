# Henna architecture

Henna is one Blood package in the henna namespace. The only runtime dependency is Blood's native UI package. The window host runs in main.blood. No background service, network access or persistent store is required.

## Investigation state

main.blood owns State and the message reducer. Go switches workspaces without losing selection. Profile selects a device and opens Devices. Changing device, application or connection resets only selections below it. The byte offset determines the active layer. Range selects the last five or fifteen minutes independently of the investigation.

demo.blood supplies six fixtures in descending combined throughput order. Rates use integer tenths of Mbps. The newest half-minute sample sums the same records the inventory displays. flows.blood assigns two application slots per device and two connection slots per application. Each demo flow ID combines the device and both slots independently of display order. Rates are divided in integer kbps with the remainder assigned to the primary slot. These IDs are local to the fixed snapshot.

frame.blood constructs one outbound 80-byte Ethernet frame per flow including IPv4 and TCP checksums. The TLS record body is opaque simulated data. inspector.blood reads fixed header offsets and synchronizes both byte views. The layout assumes no IP or TCP options. A future file reader must validate lengths and determine field boundaries before displaying external records.

## Presentation

- design.blood defines colors, typography, panels and interactive styles. Style IDs belong to the current frame.
- shell.blood reads the viewport width and switches from a sidebar to tabs below 900 logical points. Each workspace has a keyed scroll container.
- overview.blood draws two histories with a shared zero baseline and a 40 Mbps ceiling. At 30 intervals the canvas uses 120 triangles and 65 strokes including grid lines. Blood 0.0.23 allows 128 triangles and 256 strokes per canvas. Downsample longer histories before drawing.
- explore.blood shares inventory and application rows between Devices and Traffic. Capture replaces inventory with protocol layers and a byte grid. Compact layouts stack these panels. Byte ranges are inclusive and exclude the Ethernet frame check sequence.

## Verification and future sources

navigation_test.blood drives native scene activations with a fake shell. Tests in demo.blood check rates and chart bounds. Use the README commands for native rendering and testing.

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
