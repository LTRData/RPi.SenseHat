# RPi.SenseHat agent instructions

Read [README.md](README.md), [ARCHITECTURE.md](ARCHITECTURE.md), [BUILD.md](BUILD.md) and [CONTRIBUTING.md](CONTRIBUTING.md). This is a maintained LTRData fork modernized for cross-platform .NET and System.Device.Gpio.

- Preserve the main Sense HAT API and RTIMULibCS responsibilities, public namespaces, package IDs and framework compatibility. Do not reintroduce Windows IoT/UWP APIs into the portable libraries.
- Respect I²C bus/address selection and the actual sensor chipsets. Do not assume compatibility with different HAT revisions from the product name alone.
- Preserve display buffering, rotation/mirroring, gamma, sensor calibration/fusion, polling and nullable reading semantics. A stale or missing reading is not a new successful measurement.
- Preserve factory caching and ownership contracts; do not assume concurrent access to shared bus or hardware objects is safe. Coordinate disposal with active operations.
- Keep historical demos, tools and packaging separate from current library builds. Follow existing code style, preserve attribution and MIT notices, document public API changes, and avoid new compiler warnings or nullable inconsistencies.
- Use synthetic inputs for algorithm and protocol tests. Only operate real hardware explicitly authorized for testing. Report actual build, test and hardware coverage, including untested platforms.
