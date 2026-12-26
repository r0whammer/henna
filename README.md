# Vein

Vein is a native Windows prototype for exploring network traffic, built in
[Blood](https://github.com/anomalyco/blood) using its native UI package.

Select a device to see its conversation, then choose **Inspect sample packet**
to explore the Ethernet, IPv4, TCP and TLS layers.

![Vein dashboard with simulated network traffic and three devices](preview.png)

## Current scope

The chart, device inventory and packet information use simulated data.
Vein does not scan networks, capture traffic or manage remote devices.

## Build on Windows x64

Tested with [Blood 0.0.23](https://github.com/anomalyco/blood/releases/tag/v0.0.23),
LLVM 19.1.7, Visual Studio 2022 C++ Build Tools and Windows SDK 10.0.26100.
The Windows UI backend is experimental. Install these tools and put Blood,
Clang and lld-link on your PATH. From the repository root in PowerShell run

```powershell
blood check
blood test
blood build -o Vein.exe
.\Vein.exe
```

Use native tests because the UI scene test requires host effects.
To refresh the screenshot, run `.\Vein.exe --headless-render preview.png --frames 2`.

## License

Vein is licensed under the [MIT License](LICENSE).
