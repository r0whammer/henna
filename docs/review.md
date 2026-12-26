# Historical review and device traffic

Issues #33 and #50 cover presentation, data and selection integrity. Review
opens on a device-local event with two independent references initialized
from the selected report. Linking immediately adopts the event minute.
Unlinking holds the displayed minute. Manual time controls affect only an
independent pane. The cursor retains the exact message, including seconds.
Closing review restores the originating report, filters, layout and selection.

The simulated source assigns stable slots to source and device pairs.
The same local ID can appear in different sources. Traffic observations
are disjoint contributions in integer kbps. Each minute with observations
has a sum, even when both rates are zero. A minute with no observations is
shaded and breaks both lines. The fixed chart range is 0 to 8,000 kbps.
The #44 fixtures supply two components per reported device minute, using
the same report availability as Ports. These synthetic rates do not come
from Studio LAN or live measurements. The input contract limits the row
count to 2³² − 1, so each sum of unsigned 32-bit rates fits in u64.

## Coverage in [review_test.blood](../tests/review_test.blood)

- The official verify model starts at event 6 with both references at 14:31.
  It explores the production reducer for stop and restart events 6 and 8,
  invalid event 16, close, two link toggles and four manual inputs per pane
  (26, 28, 31 and invalid 33). Each open state has two event choices with
  four states per pane (linked or one of three independent times). The
  closed state absorbs actions. The expected complete graph has 33 states
  and 462 edges. An independent edge check uses the known event minutes.
- A native scene exercises both link controls, same-service navigation,
  the stop and restart, independent Traffic, unlink and seek, a second tab
  with overlapping local identity, and close at 1120 and 480 point widths.
  It checks report state and restoration of the original investigation.
- Seed 50 samples 256 inputs of 0 to 47 rows, two sources, two local IDs,
  minutes 16 to 33 and unsigned 32-bit rates. A per-minute scan checks both
  totals and report presence. Fixed cases cover the complete two-device
  fixture, the 14:32 camera gap, empty input and a single zero sample.
- Temporary Blood headless fixtures at 2× backing scale exercised the
  native renderer with the top bar actions disabled. At 1120 × 760 the
  camera showed TCP 554 stopped and TCP 8080 listening at 14:26 alongside
  1,710 down and 6,420 up in kbps at 14:31. At 480 × 640 the focused
  Traffic pane showed the marker in the shaded 14:32 gap and both traces
  ended at 14:31. The wireframe uses a shorter timeline and Mbps. The
  native chart includes pre-report history and displays integer kbps.

The graph covers one active device and a finite time alphabet. Tab switching,
arbitrary row order and wider times are outside that graph. Samples and scene
tests do not establish a proof, pixel equivalence or operating system behavior.
The source must supply unique, disjoint observations and consistent event
IDs. This demo does not authenticate or deduplicate external input.
