# Local port inventory and report time

The Harbor simulation uses fifteen elapsed minutes with sixteen selectable
endpoints, 14:17 through 14:32. **Latest** resolves the last report for
the current device independently of the displayed time. HB-CAM-017
reports at 14:22 through 14:31. Its peer reports through 14:32. A slash
means no report, a dash means the device reported but the socket was
unverified. An underline marks the selected minute.

The six camera rows follow the [reference inventory](wireframes/ports.png).
Five have named service bindings. TCP 7443 has traffic evidence only.
Clock sync and Recorder have no socket. The service IDs are fixture slots
within a device. Reordering changes display positions only. The report
lookup matches the entire source, device, transport and local port key.
Reported activity, a confirmed stop and a missing report have distinct
meanings. Listening and bound contribute to the active count. Traffic
alone cannot identify a service or establish reachability.

Each row samples exact minute boundaries relative to 14:00. Last activity
is the latest positive socket or traffic observation at or before that
boundary. Older evidence remains visible in this column through reporting
gaps. Contradictory same-minute evidence leaves state unknown. Positive
evidence still counts toward historical activity. The simulation supplies
consistent observations and no subminute socket changes. Messages retain
their own seconds.

## Verification

Run `blood test -k ports`. The [tests](../tests/ports_test.blood) cover
every camera row at all sixteen boundaries, overlapping local identifiers
on a second source, service-only slots, invalid selections and both sort
directions on three columns. Seed 49 samples 256 subsets of reports
including reverse order, duplicates, stale and future observations and
a foreign source at the chosen time. An independent scan checks historical
activity and an explicit timetable checks current state. Native fake-shell
scenes at 480 and 1120 points select and sort rows, choose 14:26, 14:28,
14:29, 14:31 and both boundaries, and use step and Latest controls.

The native tests use an isolated scene for the production port and report
controls. The generated cases sample the fixture domain. They do not prove
general ingestion or arbitrary-time behavior. Device keys, the Blood
runtime, native UI and verify package remain trusted.
