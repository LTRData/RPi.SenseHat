# Build and validation

Use the .NET 10 SDK. From the repository root:

```sh
dotnet build RPi.SenseHat/Rpi.SenseHat/Rpi.SenseHat.csproj -c Debug -f net10.0
```

The main and RTIMULibCS libraries target net8.0, net9.0 and net10.0. Build each relevant target; Debug avoids automatic Release package generation. LocalNuGetPath controls package output. Follow tracked path casing on case-sensitive filesystems. The historical UWP demo and Windows-only tools make the full solution unsuitable as a portable build entry point.

Validate display transforms, gamma, calibration and parsing using deterministic inputs where practical. Actual hardware validation requires the correct Sense HAT revision, accessible I²C bus and a supported backend. Report hardware/OS/runtime and whether display updates, joystick polling, sensor readings and disposal were exercised. Compilation alone does not establish hardware support.
