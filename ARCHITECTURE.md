# Vein architecture

Vein is one Blood package in the vein namespace. The only dependency is Blood's native UI package. The window host runs in main.blood. No background service, network access or persistent store is required.

## Investigation state

main.blood owns State and the message reducer. Go switches workspaces without losing selection. Profile selects a device and opens Devices. Pick clears the layer on device changes. Range selects the last five or fifteen minutes independently of the investigation.

demo.blood supplies six fixtures in descending combined throughput order. Rates use integer tenths of Mbps. The newest half-minute sample sums the same records the inventory displays. Each index currently identifies one device, application, TCP conversation and illustrative packet. These indices only work for a fixed list. Introduce stable identifiers before sorting, filtering or ingesting external records.

## Presentation

- design.blood defines colors, typography, panels and interactive styles. Style IDs belong to the current frame.
- shell.blood reads the viewport width and switches from a sidebar to tabs below 900 logical points. Each workspace has a keyed scroll container.
- overview.blood draws two histories with a shared zero baseline and a 40 Mbps ceiling. At 30 intervals the canvas uses 120 triangles and 65 strokes including grid lines. Blood 0.0.23 allows 128 triangles and 256 strokes per canvas. Downsample longer histories before drawing.
- explore.blood shares the inventory and selected device across three workspaces. The compact layout puts detail first. Byte offsets are inclusive and describe a simulated frame without the Ethernet checksum. No packet bytes are decoded.

## Verification and future sources

navigation_test.blood drives native scene activations with a fake shell. Tests in demo.blood check rates and chart bounds. Use the README commands for native rendering and testing.

Keep future OS telemetry outside drawing and state transitions. Feed the same presentation layer from explicit, authorized sources with provenance and collection status. Preserve the offline demo as a deterministic test fixture.
