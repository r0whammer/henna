# Henna

Henna is a network observability app written in [Blood](https://github.com/anomalyco/blood).
The current **Windows x64 prototype** runs offline with simulated data.
Use it to explore devices, trace service changes and inspect sample packets.

The [platform roadmap](ROADMAP.md#platforms) targets native apps for
**Windows, Linux and macOS** and a browser app built with **Blood compiled
to WebAssembly (WASM)**. Android and iOS apps are longer-term goals.

![Harbor camera with local port history and service messages](preview.png)

## Explore the demo

Henna opens on **HB-CAM-017** in Harbor. Choose a report minute or
**Latest**. At 14:31 Preview is stopped. At 14:32 the camera is offline
and its service states are unknown. The selected port controls the
companion unless you pin a service or choose **Whole device**.

Open **Services & Logs**, then select the Video stream stop at 14:26.
Link **Ports** and choose the 14:28 restart. TCP 554 recovers while
Traffic stays at its independent reference. **Exit review** returns to
the previous view. Use the pane names to switch tools at compact widths.

**Find devices** searches 5,120 simulated devices by name, address,
site or project. Search is case-sensitive and accepts 32 UTF-8 bytes.
Open up to six devices across two groups. The two Harbor cameras have
report histories. Other devices demonstrate missing data. **Reset demo**
resets the Harbor session and leaves the separate Studio LAN session intact.

### Studio LAN

Choose **Studio LAN** for Overview, Devices, Traffic, Capture and camera
playback. Return via **Harbor workspace** in the sidebar or under
**Projects** at compact widths. Exit camera playback first.

Open a device under **Work** or **Home** in the sidebar. At compact widths
choose **Projects** first. Phone belongs to both projects and shares one tab.
Use **<** and **>** to reorder the active tab, **Move to B** to start a
second group, and **Close** to forget a tab without removing the device.
Each group shows its selected endpoint, packet and byte. Choose **Traffic**
or **Capture** on either card to work on that device in the full view.
The compact layout shows the other group above the active view.

Choose **Panes** on a device tab to compare Traffic and Capture. Choose
**Columns**, **Rows** or **Tabs**, swap the order, or use **−** and **+**
to resize the first pane. Narrow columns become tabs automatically. Select
a closed tool by name to reopen it. **Pin** holds the current packet while
the other pane follows your selection. **Link time** synchronizes only the
LAN download history sample. **Back** returns to the full editor.

1. On **Overview**, select the time range to switch between 15 and 5 minutes.
2. Choose a top device or recent event to open **Devices**.
3. Select either application to open **Traffic**, then choose one of its two connections.
4. Choose **Inspect sample packet**. In **Capture**, select a protocol layer or
   a hex or ASCII cell. Both views highlight the selected byte. The readout
   shows the complete field value and the individual byte.
5. In the packet breadcrumb, choose **Devices** or **Traffic** to return to
   the profile or conversation while keeping the selected byte.

Use the sidebar or compact tabs to change workspaces while keeping the selected
device. Each of the 24 connections has three distinct 80-byte sample frames. The six
devices, gateway health, rates and packet contents are
simulated. Studio LAN is a fixed snapshot.

Choose **Camera replay** on any page. **Play** advances one simulated minute
every two seconds. **Pause** freezes the clock and either step button pauses
at the chosen minute. Watch the video service stop at 14:26 and recover at
14:28, then Preview stop at 14:29. At 14:32 the missing report leaves both
services unknown. Choose **Studio LAN** to restore your investigation.

### Open a local capture

Run `Henna.exe --capture "C:\Samples\trace.pcap"` instead of starting the
demo. Use a regular local file small enough to fit in memory with its index.
Previous and Next show captured and original lengths. A framing error anywhere
rejects the whole file. No network scanning, live collection or remote control.

Both byte orders are supported for Ethernet PCAP 2.4 (microseconds) and
PCAPNG 1.0 (one unknown-length section, one Ethernet interface, enhanced
packets only, no options). Other variants, including optional metadata
blocks, may be rejected. File contents stay in memory for this session.

Select a header, hex byte or ASCII character to move the same cursor. Use
arrow keys, Home/End or the 64-byte page buttons. **Other** includes opaque
data, unrecognized headers and padding inside the captured frame. Truncated
filters to packets shorter than their original length. **Matches** filters by
case-sensitive UTF-8 text; **Find next** wraps inside the displayed packet.
Notes belong to one byte and disappear on exit. Search and notes take up to
32 UTF-8 bytes. **Compare** pins the current packet: change packets to see
different bytes shaded and the count including unmatched tails. **Unpin** clears it.

See the [roadmap](ROADMAP.md) and [source layout](ARCHITECTURE.md#source-layout).

## Build on Windows x64

Tested with [Blood 0.0.23](https://github.com/anomalyco/blood/releases/tag/v0.0.23),
LLVM 19.1.7, Visual Studio 2022 C++ Build Tools and Windows SDK 10.0.26100.
The Windows UI backend is experimental. Install these tools and put Blood,
Clang and lld-link on your PATH. From the repository root in PowerShell run

```powershell
# If the local .tools installation is present, use it for this session.
$env:Path = "$PWD\.tools\bin;$PWD\.tools\llvm\bin;$env:Path"
blood check
blood test
blood build -o Henna.exe
.\Henna.exe
```

Use native tests because the UI scene tests require host effects.
To refresh the screenshot, run `.\Henna.exe --headless-render preview.png --frames 2`.

## Correctness

Henna keeps investigation logic deterministic and verifies it with Blood.
`blood check` checks types and ownership. `blood test` runs native scene tests,
generated properties and the exhaustive demo selection model. Use
`blood test --tag model` for the model alone. The official `verify` package
is test-only. See [verification](VERIFICATION.md) for coverage, assumptions,
timings and reproduction steps.

## License

Henna is licensed under the [MIT License](LICENSE).
