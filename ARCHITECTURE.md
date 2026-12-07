# Architecture

See [README.md](README.md) for the public API, chipsets and examples.

| Project | Responsibility |
| --- | --- |
| [Rpi.SenseHat](RPi.SenseHat/Rpi.SenseHat) | Main HAT abstraction, display and joystick, sensor integration and factory. |
| [RTIMULibCS](RPi.SenseHat/RTIMULibCS) | Sensor drivers, calibration and fusion under RichardsTech.Sensors. |
| [RPi.SenseHat.Tools](RPi.SenseHat/RPi.SenseHat.Tools) | Windows-only development helpers for display calculations and font conversion. |
| [RPi.SenseHat.Demo](RPi.SenseHat/RPi.SenseHat.Demo) | Historical Windows IoT/UWP examples, not current portable build targets. |

The maintained libraries use System.Device.I2c via System.Device.Gpio. SenseHatFactory selects I²C bus 1 and specific devices: LED matrix/joystick controller at 0x46, LSM9DS1, LPS25H and HTS221. It does not discover alternative chipsets. The main API coordinates display, joystick and sensor objects rather than implementing a new operating-system GPIO stack.

Display updates are buffered until Update; sensors and joystick require polling. Sensor values may be absent until valid data arrives and can retain the last valid measurement. Keep device I/O separate from pure transforms and fusion calculations.

OpenSenseHatAsync creates a new disposable instance; GetSenseHat caches its initialization task and returns the shared result. It does not reopen a disposed instance. Preserve lifetime and serialization requirements rather than assuming thread safety.
