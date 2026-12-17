# Marker-Controlled Audio

A C++ application that uses a camera and a printed marker to control sound. Moving the marker closer raises the pitch, moving it away lowers it, and rotating it changes the volume. The sound stops when the marker disappears or the input is invalid.

Built as a university group project using OpenCV and SFML.

## How it works

```text
Camera -> marker detection -> marker recognition -> position estimate -> audio
```

OpenCV finds square candidates in each camera frame and checks them against the marker pattern. The recognised corners and camera calibration are passed to `solvePnP` to estimate the marker's 3D position. The app uses that distance for pitch and the rotation reported by the recogniser for volume.

SFML plays a generated 440 Hz tone. Its pitch is mapped to a working distance of 0.2 to 1.0 metres. Changes in rotation adjust the volume, which is limited to 40%.

## Built with

- C++17
- OpenCV 5.0.0
- SFML 3.0.2
- CMake and CTest

## Setup

You need a working camera, a printed copy of [the marker](resources/marker.png), CMake 3.16 or later, OpenCV and SFML 3.

Print the marker at the physical size used by the program: **4.3 cm per side**. The size is set by `markerSize` in `src/main.cpp` and affects the distance estimate.

Install the libraries and make sure CMake can find them. From the project root:

```bash
cmake -S . -B build
cmake --build build
./build/camera_grab
```

For a Visual Studio build on Windows:

```powershell
cmake -S . -B build
cmake --build build --config Debug
.\build\Debug\camera_grab.exe
```

If CMake cannot find a library, set `CMAKE_PREFIX_PATH` to its installation directory when configuring the project. OpenCV 5 builds use the compatibility include already configured in `CMakeLists.txt`.

## Using the app

The app opens camera index `0`. Allow camera access if your operating system asks for it.

1. Hold the printed marker in view of the camera.
2. Move it closer or farther away to change pitch.
3. Rotate it clockwise or counterclockwise to change volume.
4. Remove it from view to stop playback.
5. Press **Esc** to close the app.

The debug windows show the detected square and the recognised marker pattern.

## Project structure

```text
src/
  CameraInput.*         Camera access and frame capture
  CameraCalibration.*   Camera matrix and distortion coefficients
  MarkerDetector.*      Square candidate detection
  MarkerRecognizer.*    Pattern matching and rotation
  PoseEstimator.*       3D position and distance
  AudioControlInput.hpp Values passed to the audio controller
  AudioController.*     Tone generation, playback and input checks
  main.cpp              Connects the components
tests/                  Audio tests
docs/                   Course notes and test evidence
resources/              Marker image and sample videos
```

## Tests

Run the registered audio tests after building:

```bash
ctest --test-dir build --output-on-failure
```

For a Visual Studio build, add `-C Debug`.

The tests check why playback stops when the marker is missing or the distance or rotation is invalid. They also check that playback resumes when valid input returns.

The current copy builds on macOS with Apple Clang 21, OpenCV 5.0.0 and SFML 3.0.2, and the registered audio test passes. The build reports four warnings about deprecated OpenCV matrix initialisation calls. Camera tracking and the latest corner-ordering change have not been retested with a physical marker as part of this check.

## Limitations

The included calibration is for a MacBook Air 2022 camera. Other cameras or image resolutions may need new calibration values in `src/CameraCalibration.cpp`.

Lighting, motion and the marker's angle can affect recognition. If tracking is lost, the sound stops. Distance estimates depend on both camera calibration and the printed marker size.

The original component notes and contribution records are kept in [COMPONENTS.md](COMPONENTS.md) and [CONTRIBUTIONS.md](CONTRIBUTIONS.md). Source and asset details are in [CREDITS.md](CREDITS.md).
