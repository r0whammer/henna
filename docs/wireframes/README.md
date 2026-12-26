# Henna device workspace

This is the design reference for the [Henna roadmap](../../ROADMAP.md). The screenshots show simulated data. The native Blood demo opens the Harbor investigation and provides separate Studio LAN navigation. The atlas and persistent project editing remain planned.

Follow the [device tabs](https://github.com/r0whammer/henna/issues/28) and [pane layout](https://github.com/r0whammer/henna/issues/29) work in Phase 1. Phase 2 covers the [picker](https://github.com/r0whammer/henna/issues/30), [Ports](https://github.com/r0whammer/henna/issues/31), [Services & Logs](https://github.com/r0whammer/henna/issues/32) and [linked time](https://github.com/r0whammer/henna/issues/33).

![Ports with a project sidebar, device tabs and docked service messages](ports.png)

## Decisions

| Area | Behavior |
| --- | --- |
| [Find devices](picker.png) | Keep project groups and working tabs visible. Search the fleet in a quick overlay. Opening a device and saving it to a project are separate actions. Dismissing the picker preserves the workspace. |
| [Device workspace](ports.png) | Open relevant devices in tabs and arrange them in tab groups. New devices open on **Ports**. Keep the local port, service, state, last activity and compact history together. Allow users to split, dock, rearrange and pin panes. Keep each device's selections and layout separate. |
| [Services & Logs](changes.png) | Offer both a dockable companion and a dedicated tab backed by the same records. The companion can follow a selected port, stay pinned or show the whole device. The tab opens on **Changes**, grouped by service. Show the messages behind each change. |
| [By service](by-service.png) | Show reported state history and messages together. Include background services with no listening port. |
| [Log stream](log-stream.png) | Filter across services by time, text or warnings. Inspect nearby messages and return to the prior filters. |
| [Historical review](linked-panes.png) | Only panes explicitly linked to the event cursor follow it. Make each pane's timestamp and link state visible. Preserve independent reference times and restore the originating view when review closes. |

## Example for implementation and interaction tests

The Harbor camera last reported at 14:31. Open **Services & Logs → Changes → Video stream** and select the unexpected stop at 14:26. Link **Ports** and leave **Traffic** independent.

![Linked Ports at 14:26 with Traffic at its 14:31 reference](linked-panes.png)

1. At 14:26, TCP 554 is stopped and TCP 8080 is listening. Traffic still shows 14:31.
2. Select the restart at 14:28. Ports follows the cursor and TCP 554 is listening. Traffic stays at 14:31 until linked.
3. Close the review. The previous service view and filters remain available. Switching devices must never show another device's selection as valid.
4. A missing report at 14:32 leaves the service state unknown. Traffic alone on TCP 7443 does not identify a service. A logged warning can coexist with a later recovery.

## Scope for later work

Keep the working set small across inventories from five to 5,000+ devices. The atlas is the preferred starting point for exploring the fleet. The map design, flow and timeline options, gestures, shortcuts, colors, links across devices, layout persistence and action controls remain open. Starting review panes unlinked is a convention of this example.

For the native implementation, follow [Henna's verification guidance](../../VERIFICATION.md). Exercise layout and interactions with native scenes. Check record identity under filtering, and cover time linking and device selection with deterministic transitions and small finite models where feasible.
