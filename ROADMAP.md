# Henna roadmap

[GitHub milestones](https://github.com/r0whammer/henna/milestones) track phase progress.
Use the linked [issues](https://github.com/r0whammer/henna/issues) for current status, acceptance criteria
and verification results. Close the issue when its criteria are met.
Keep this document in sync when scope or phase order changes.

The [device workspace wireframes](docs/wireframes/README.md) show the planned
interaction between the project sidebar, device tabs and dockable tools.
Build the workspace with simulated data first. Keep the quick picker separate
from the open tabs and use **Ports** as the device landing view. The full
**Services & Logs** tab opens on **Changes**. Only explicitly linked panes
follow an event's time.

## Platforms

Platform milestones run alongside the feature phases below. Windows x64 is
the tested prototype. The first goal across desktop and browser is the same
offline investigation workflow with simulated data. Live telemetry depends
on each host's capabilities and permissions.

### [Native desktop](https://github.com/r0whammer/henna/milestone/6)

- [#54](https://github.com/r0whammer/henna/issues/54) Separate host effects from shared Blood data and state.
- [#55](https://github.com/r0whammer/henna/issues/55) Verify the Windows x64 workflow alongside the hardware and packaging work in #7 and #27.
- [#56](https://github.com/r0whammer/henna/issues/56) Build, package and verify the native Linux app.
- [#57](https://github.com/r0whammer/henna/issues/57) Build, package and verify the native macOS app.

### [Browser with Blood and WebAssembly](https://github.com/r0whammer/henna/milestone/7)

- [#58](https://github.com/r0whammer/henna/issues/58) Compile Blood to WASM and load Harbor in a browser without a native app.
- [#59](https://github.com/r0whammer/henna/issues/59) Connect input, resizing and timers. Verify interactive investigations across browsers.

### [Mobile apps](https://github.com/r0whammer/henna/milestone/8)

Longer term, bring the shared workspace to phones with touch navigation
and test how investigations survive suspension and resume.

- [#60](https://github.com/r0whammer/henna/issues/60) Build, install and verify the Android app.
- [#61](https://github.com/r0whammer/henna/issues/61) Build, install and verify the iOS app.

## [Phase 1 - Native foundation](https://github.com/r0whammer/henna/milestone/1)

- [#1](https://github.com/r0whammer/henna/issues/1) Verify Windows x64 build, native tests, launch and headless rendering.
- [#2](https://github.com/r0whammer/henna/issues/2) Separate application state, simulation, theme, shell and workspace views.
- [#3](https://github.com/r0whammer/henna/issues/3) Link Overview, Devices, Traffic and Capture with shared selection.
- [#4](https://github.com/r0whammer/henna/issues/4) Add compact navigation, scrolling, directional bandwidth history and recent activity.
- [#5](https://github.com/r0whammer/henna/issues/5) Exercise navigation and packet context in native scene tests.
- [#6](https://github.com/r0whammer/henna/issues/6) Check the demo reducer exhaustively, generate message and accounting cases and validate all sample byte ranges.
- [#7](https://github.com/r0whammer/henna/issues/7) Test keyboard focus, high DPI, minimum width and resizing across the native workspaces, tabs and split panes on Windows.
- [#8](https://github.com/r0whammer/henna/issues/8) Add two applications per device and two connections per application with stable demo IDs.
- [#9](https://github.com/r0whammer/henna/issues/9) Link sample protocol layers, field explanations and selectable hex and ASCII bytes.
- [#10](https://github.com/r0whammer/henna/issues/10) Add direct breadcrumb navigation from Capture to Devices and Traffic.
- [#11](https://github.com/r0whammer/henna/issues/11) Add multiple packets per conversation and revalidate packet identity when switching devices or restoring a tab.
- [#12](https://github.com/r0whammer/henna/issues/12) Add reproducible playback, empty states, offline devices and reporting gaps.
- [#28](https://github.com/r0whammer/henna/issues/28) Separate the project sidebar from the working set of device tabs and tab groups. Preserve valid context per device.
- [#29](https://github.com/r0whammer/henna/issues/29) Split, dock, rearrange and pin native tool panes within a device workspace.

## [Phase 2 - Data and inspection](https://github.com/r0whammer/henna/milestone/2)

- [#13](https://github.com/r0whammer/henna/issues/13) Check stable identity and record preservation under inventory and log filtering. Differentially test aggregation and round trips against simple references.
- [#14](https://github.com/r0whammer/henna/issues/14) Exercise every truncation point in capture fixtures, generate malformed lengths and preserve minimized failures before exposing imported bytes.

- [#15](https://github.com/r0whammer/henna/issues/15) Define source-aware device, flow, packet, port, service and log records. Distinguish observed, inferred and reported fields.
- [#16](https://github.com/r0whammer/henna/issues/16) Persist settings and local device profiles with names, saved project groups and tags.
- [#17](https://github.com/r0whammer/henna/issues/17) Read user-selected PCAP and PCAPNG files offline. Validate lengths and handle truncated records.
- [#18](https://github.com/r0whammer/henna/issues/18) Extend the synchronized byte inspector to variable-length capture records. Add search, filters, annotations and comparison.
- [#30](https://github.com/r0whammer/henna/issues/30) Find devices in a quick overlay across inventories of five to 5,000+ devices. Keep opening a tab separate from saving a device to a project.
- [#31](https://github.com/r0whammer/henna/issues/31) Open new device tabs on a sortable Ports inventory with service state, last activity and compact history.
- [#32](https://github.com/r0whammer/henna/issues/32) Share service history between a dockable companion and a dedicated Services & Logs tab with Changes, By service and Log stream views.
- [#33](https://github.com/r0whammer/henna/issues/33) Link pane timestamps explicitly for historical review and preserve independent reference times and filters.

## [Phase 3 - Authorized monitoring](https://github.com/r0whammer/henna/milestone/3)

- [#19](https://github.com/r0whammer/henna/issues/19) Simulate time and source failures. Model permission revocation, shutdown, deletion and retention across open and pinned views before enabling collection.

- [#20](https://github.com/r0whammer/henna/issues/20) Isolate Windows telemetry behind an opt-in source and display permission, collection and availability in the device workspace.
- [#21](https://github.com/r0whammer/henna/issues/21) Add authorized inventory imports and apply local history, retention and deletion controls across the picker and device views.

## [Phase 4 - Advanced workspaces and delivery](https://github.com/r0whammer/henna/milestone/4)

- [#22](https://github.com/r0whammer/henna/issues/22) Model enrollment and authorization lifetimes. Run comprehensive verification and measure costs before packaging.
- [#23](https://github.com/r0whammer/henna/issues/23) At toolchain upgrades, reassess native contract proof and translation validation for critical kernels against the Blood-only policy. Keep existing checks until coverage is demonstrated.

- [#24](https://github.com/r0whammer/henna/issues/24) Build Map with selectable topology, zoom, filtering and historical playback. Evaluate the atlas alongside flow and timeline options while preserving workspace context.
- [#25](https://github.com/r0whammer/henna/issues/25) Build Fleet around explicit enrollment, scoped permissions and audited maintenance with visible targets and results.
- [#26](https://github.com/r0whammer/henna/issues/26) Add customizable dashboards and protocol explanations.
- [#27](https://github.com/r0whammer/henna/issues/27) Profile sustained workloads from small inventories to 5,000+ devices, package for Windows x64 and assess other native backends.
