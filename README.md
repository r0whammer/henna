# Henna

Henna is an offline Windows x64 network observability prototype written in
[Blood](https://github.com/anomalyco/blood) with its native UI framework.

![Overview with simulated bandwidth, top devices and recent activity](preview.png)

## Explore the demo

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

Henna does not scan networks,
capture traffic, read capture files or manage remote computers.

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
