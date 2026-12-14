# Trator GPS Firmware

Firmware for the tractor GPS controller (ESP32) — in-development.

## Project Overview

This repository contains the ESP32 firmware for the "trator_gps" project. It uses the ESP-IDF build system (CMake) and is organized with a `main/` application, a set of tasks under `main/tasks/`, and additional components under `components/` and `managed_components/`.

The firmware implements the basic project structure, a task-oriented design, and a state machine task scaffold located at `main/tasks/state_machine_task.c`.

## Things to fix
- Nothing at the moment
## Next Steps
- New tests with the latest hardware revision

## Repository Structure (high-level)
- `trator_gps_firmware/` -  top level entry folder
- `CMakeLists.txt` — top-level CMake config for ESP-IDF
- `sdkconfig`, `sdkconfig.ci`, `sdkconfig.old` — build configuration files
- `build/` — build artifacts (auto-generated)
- `main/` — main application; contains `CMakeLists.txt`, `main.c`, `tasks/`, and component code
- `components/` — local components
- `managed_components/` — vendor-managed components (e.g., `espressif__cjson`)

## Build & Flash (development)

Prerequisites:

- Install and configure ESP-IDF and toolchain for your platform. Follow the official ESP-IDF setup instructions for Windows/PowerShell.

Typical build and flash workflow (run inside an ESP-IDF-enabled shell or PowerShell with environment set):

```powershell
idf.py build
idf.py -p <YOUR_SERIAL_PORT> flash monitor
```

Replace `<YOUR_SERIAL_PORT>` with the appropriate COM port.

If you use other ESP-IDF helper scripts or a specific target you can run `idf.py set-target esp32` before building.

## Configuration

- `sdkconfig` controls build-time configuration. To change options run `idf.py menuconfig` from the project root.

## Testing & Logs

- Use the serial monitor (via `idf.py monitor`) to view log output from the device.
- Unit tests are not yet included in this repository; consider adding component/unit tests using the ESP-IDF Unity framework.

## Next Steps / To Do

- Complete and document the `state_machine_task` implementation (current file scaffold present).
- Add higher-level documentation for each task/component describing responsibilities and interfaces.
- Add CI for builds and automated tests (optional: `sdkconfig.ci` present as starting point).
- Add flashing and recovery instructions for field use.

## Contributing

- Create an issue describing the feature or bug.
- Open a pull request with changes; include build notes and tested targets.


