# Vein roadmap

## Phase 1 - Native foundation

- [x] Verify Windows x64 build, native tests, launch and headless rendering.
- [x] Separate application state, simulation, theme, shell and workspace views.
- [x] Link Overview, Devices, Traffic and Capture with shared selection.
- [x] Add compact navigation, scrolling, directional bandwidth history and recent activity.
- [x] Exercise navigation and packet context in native scene tests.
- [x] Check the demo reducer exhaustively, generate message and accounting cases and validate all sample byte ranges.
- [ ] Test keyboard focus, high DPI, minimum width and resizing on Windows hardware.
- [x] Add two applications per device and two connections per application with stable demo IDs.
- [x] Link sample protocol layers, field explanations and selectable hex and ASCII bytes.
- [x] Add direct breadcrumb navigation from Capture to Devices and Traffic.
- [ ] Add multiple packets per conversation and check packet identity on selection changes.
- [ ] Add controllable demo playback, empty states and offline devices.

## Phase 2 - Data and inspection

- [ ] Check stable identity and record preservation under filtering. Differentially test aggregation and round trips against simple references.
- [ ] Exercise every truncation point in capture fixtures, generate malformed lengths and preserve minimized failures before exposing imported bytes.

- [ ] Define source-aware records for devices, flows and packets. Distinguish observed, inferred and reported fields.
- [ ] Persist settings and local device profiles with names, groups and tags.
- [ ] Read user-selected PCAP and PCAPNG files offline. Validate lengths and handle truncated records.
- [ ] Extend the synchronized byte inspector to variable-length capture records. Add search, filters, annotations and comparison.

## Phase 3 - Authorized monitoring

- [ ] Simulate time and source failures. Model permission revocation, shutdown, deletion and retention before enabling collection.

- [ ] Isolate Windows telemetry behind an opt-in source with permission and visibility indicators.
- [ ] Add authorized inventory imports, local history, retention limits and deletion controls.

## Phase 4 - Advanced workspaces and delivery

- [ ] Model enrollment and authorization lifetimes. Run comprehensive verification and measure costs before packaging.
- [ ] At toolchain upgrades, reassess native contract proof and translation validation for critical kernels against the Blood-only policy. Keep existing checks until coverage is demonstrated.

- [ ] Build Map with selectable topology, zoom, filtering and historical playback.
- [ ] Build Fleet around explicit enrollment, scoped permissions and audited maintenance.
- [ ] Add customizable dashboards and protocol explanations.
- [ ] Profile sustained workloads, package for Windows x64 and assess other native backends.
