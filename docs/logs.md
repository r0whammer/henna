# Service history and logs (#32, #44, #51)

The offline catalog resolves event identity by source, device and immutable
local event ID. Messages are ordered by minute, second and event ID. The
Harbor camera has 16 messages from 14:22:04 through 14:31:12. The second
source reuses local IDs 0 and 1 for its two Web console messages. Other
fixture devices have no messages. The UI trusts this deterministic catalog,
the device reports and the ownership mapping. No external log ingestion or
retention is involved.

A report includes its entire minute. Missing reports produce unknown service
state and retain prior messages. A warning is independent of a transition,
so the 14:26:00 stop is both a warning and a stop. The 14:28:00 restart and
14:28:17 recovery leave that earlier warning in history. A binding link
requires a known socket. Recorder and Clock sync have none, and TCP 7443
has no service. The companion follows the selection, a pinned service or
the whole device. Both views use the same ordered lookup and cutoff.

The histogram counts all device messages through the selected minute.
Stream filters intersect a minute, severity and a case-sensitive substring
of the service name or message. The search term holds up to 32 UTF-8 bytes
and truncates at a character boundary. Nearby temporarily displays up to
two earlier and two later events across services. It retains the previous
filters and hides the context if the anchor falls beyond the cutoff.

Tests in [logs_test.blood](../tests/logs_test.blood) check the camera trace,
gaps, missing bindings, cross-source identity, empty results, filtering and
restoration. Seed 3251 samples 256 combinations of three devices, report
and bucket minutes 17 through 32, eight service slots, warning and text
filters and nearby anchors. A direct category scan compares results and
warning counts. These samples are not a proof. Two peer messages at
14:22:00 verify stable ID order and counting. The native scene exercises production views
and event routing in a focused test shell. OS input and scroll retention
across tool replacement require separate checks.
