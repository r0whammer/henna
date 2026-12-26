# Henna design decisions

## Accepted workspace direction (D)

- Design a network operations environment for an inventory ranging from five devices to thousands.
- Keep the full inventory separate from a small working set of device tabs.
- Keep relevant devices in project-like sidebar groups. The fleet overview doubles as a picker. Detailed investigation and device actions belong on the device page.
- Combine device-specific layouts, multiple tab groups and pinned reference panes. Allow free IDE-style docking, splitting and rearranging of detail panes.
- Preserve device and packet context when switching tabs. Keep targets and results visible for device actions.
- The initial navigation alternatives are superseded. The second comparison illustrates these building blocks separately. None of its three presets is the final layout.

## Working preference for the explorer (D)

- The device atlas is the favorite. Explore it as the default, with the flow map and timeline available for the same selection.
- Keep open tabs, pinned comparisons and filters when changing views. Switching views should not create a new workspace.
- The three-view choice is tentative. Compare alternatives for understanding device location and connectivity before committing to a map design.

## Chosen picker placement (2, quick overlay)

- Open the finder over the current device page from the persistent project sidebar. Keep the selected project, device and pane layout on dismissal.
- Keep saving a device to a project separate from opening its page. The overlay is for discovery and selection. Detailed work happens in device tabs.
- The docked picker and dedicated explorer tab were alternatives. This choice leaves device tools freely dockable.
- Reference the quick overlay in 04-project-device-picker.html. The slash shortcut and precise overlay controls are design proposals.

## Chosen device view (B, port inventory)

- Open a device on its port inventory. Use option B in 06-service-history.html as the reference. Keep the service name, state, last activity and compact history easy to scan. The full timeline and comparison were alternatives.
- Keep the device's local port distinct from the switch port and remote connection endpoints.
- Distinguish a reported stop from a gap in reporting. Traffic alone leaves the service identity unconfirmed.

## Chosen access to services and logs (D, both)

- Combine B and C from 07-services-and-logs.html. Keep Ports as the default. Offer a dockable companion pane beside the inventory and a dedicated Services & Logs tab within each device.
- Both views use the same service records and messages. Make it easy to check a selected port and review the whole device, including background services with no listening port.
- Keep the device and port selection, pinned companion and split layout when visiting the full tab. The records, warnings and service identities in the wireframes are simulated.
- The Ports tab in 08-services-workspace.html combines the two access points. The comparison opens directly on Services & Logs for review. Newly opened devices still start on Ports.

## Chosen Services & Logs views (D, Changes by default)

- Keep all three views from 08-services-workspace.html switchable inside the dedicated device tab. Open Services & Logs on Changes. Ports remains the first view of a newly opened device.
- Changes groups events by service with supporting messages. By service shows state history and service-specific messages. Log stream supports filtering and reading nearby entries across services.
- Keep the distinction between a historical warning and the service state at the selected report time. A restart can coexist with a warning in the log.
- In 09-review-time.html, close the example review to use the combined view switcher. New devices open on Ports and their Services & Logs tab starts on Changes.

## Chosen time policy (B, explicit pane links)

- Use B from 09-review-time.html. The event cursor moves only panes the user has explicitly linked to it. Show link state and time on each pane. Independent panes keep their own reference time.
- The example uses a simulated service stop at 14:26 and a last report at 14:31. A linked Ports pane can show 14:26 while Traffic stays at 14:31. Closing the review returns to the previous service view and filters.
- The consolidated Henna.html starts on Ports. In the example, links start off and apply within a device review. Persistence across sessions and links across devices are undecided.

## Still open

Map details, colors, docking gestures and action workflows remain open for later implementation work. No further questions are needed for this pass.
