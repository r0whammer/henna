# Vein roadmap

[GitHub milestones](https://github.com/r0whammer/vein/milestones) track phase progress.
Use the linked [issues](https://github.com/r0whammer/vein/issues) for current status, acceptance criteria
and verification results. Close the issue when its criteria are met.
Keep this document in sync when scope or phase order changes.

## [Phase 1 - Native foundation](https://github.com/r0whammer/vein/milestone/1)

- [#1](https://github.com/r0whammer/vein/issues/1) Verify Windows x64 build, native tests, launch and headless rendering.
- [#2](https://github.com/r0whammer/vein/issues/2) Separate application state, simulation, theme, shell and workspace views.
- [#3](https://github.com/r0whammer/vein/issues/3) Link Overview, Devices, Traffic and Capture with shared selection.
- [#4](https://github.com/r0whammer/vein/issues/4) Add compact navigation, scrolling, directional bandwidth history and recent activity.
- [#5](https://github.com/r0whammer/vein/issues/5) Exercise navigation and packet context in native scene tests.
- [#6](https://github.com/r0whammer/vein/issues/6) Check the demo reducer exhaustively, generate message and accounting cases and validate all sample byte ranges.
- [#7](https://github.com/r0whammer/vein/issues/7) Test keyboard focus, high DPI, minimum width and resizing on Windows hardware.
- [#8](https://github.com/r0whammer/vein/issues/8) Add two applications per device and two connections per application with stable demo IDs.
- [#9](https://github.com/r0whammer/vein/issues/9) Link sample protocol layers, field explanations and selectable hex and ASCII bytes.
- [#10](https://github.com/r0whammer/vein/issues/10) Add direct breadcrumb navigation from Capture to Devices and Traffic.
- [#11](https://github.com/r0whammer/vein/issues/11) Add multiple packets per conversation and check packet identity on selection changes.
- [#12](https://github.com/r0whammer/vein/issues/12) Add controllable demo playback, empty states and offline devices.

## [Phase 2 - Data and inspection](https://github.com/r0whammer/vein/milestone/2)

- [#13](https://github.com/r0whammer/vein/issues/13) Check stable identity and record preservation under filtering. Differentially test aggregation and round trips against simple references.
- [#14](https://github.com/r0whammer/vein/issues/14) Exercise every truncation point in capture fixtures, generate malformed lengths and preserve minimized failures before exposing imported bytes.

- [#15](https://github.com/r0whammer/vein/issues/15) Define source-aware records for devices, flows and packets. Distinguish observed, inferred and reported fields.
- [#16](https://github.com/r0whammer/vein/issues/16) Persist settings and local device profiles with names, groups and tags.
- [#17](https://github.com/r0whammer/vein/issues/17) Read user-selected PCAP and PCAPNG files offline. Validate lengths and handle truncated records.
- [#18](https://github.com/r0whammer/vein/issues/18) Extend the synchronized byte inspector to variable-length capture records. Add search, filters, annotations and comparison.

## [Phase 3 - Authorized monitoring](https://github.com/r0whammer/vein/milestone/3)

- [#19](https://github.com/r0whammer/vein/issues/19) Simulate time and source failures. Model permission revocation, shutdown, deletion and retention before enabling collection.

- [#20](https://github.com/r0whammer/vein/issues/20) Isolate Windows telemetry behind an opt-in source with permission and visibility indicators.
- [#21](https://github.com/r0whammer/vein/issues/21) Add authorized inventory imports, local history, retention limits and deletion controls.

## [Phase 4 - Advanced workspaces and delivery](https://github.com/r0whammer/vein/milestone/4)

- [#22](https://github.com/r0whammer/vein/issues/22) Model enrollment and authorization lifetimes. Run comprehensive verification and measure costs before packaging.
- [#23](https://github.com/r0whammer/vein/issues/23) At toolchain upgrades, reassess native contract proof and translation validation for critical kernels against the Blood-only policy. Keep existing checks until coverage is demonstrated.

- [#24](https://github.com/r0whammer/vein/issues/24) Build Map with selectable topology, zoom, filtering and historical playback.
- [#25](https://github.com/r0whammer/vein/issues/25) Build Fleet around explicit enrollment, scoped permissions and audited maintenance.
- [#26](https://github.com/r0whammer/vein/issues/26) Add customizable dashboards and protocol explanations.
- [#27](https://github.com/r0whammer/vein/issues/27) Profile sustained workloads, package for Windows x64 and assess other native backends.
