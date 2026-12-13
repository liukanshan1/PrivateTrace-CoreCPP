# PrivateTrace-CoreCPP

[简体中文](README.zh-CN.md)

C++ implementation of the PrivateTrace research prototype for encrypted proximity queries over GPS trajectories. It combines three-dimensional coordinate encoding, GMP-backed cryptographic arithmetic, and concentric-circle indexing to limit the number of candidate comparisons.

## Build

Use a Linux or WSL environment with a C++ compiler, CMake 3.22 or later, and the GMP development library (`libgmp-dev` on Debian or Ubuntu).

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

## Run the experiment

The `PriCT` target runs [main.cpp](main.cpp). Download [Microsoft's GeoLife GPS Trajectories](https://www.microsoft.com/en-us/download/details.aspx?id=52367) and point the two data-directory strings in `main.cpp` to your `Data/003/Trajectory/` and `Data/002/Trajectory/` directories, or arrange the dataset at the paths relative to your working directory. Rebuild if you changed the paths. Run `./build/PriCT` from the working directory used to resolve those paths. The two dataset groups serve as reference and query inputs for the experiment.

The program prints trajectory and point counts, encryption timings, and an estimate of ciphertext communication volume. [Data/](Data/) handles trajectory loading, [Geo/](Geo/) handles coordinate encoding, and [Protocol/](Protocol/) contains the trace index and comparisons. [CMakeLists.txt](CMakeLists.txt) lists additional experimental entry points.

[License](LICENSE) · [Java implementation and algorithm diagrams](https://github.com/liukanshan1/PrivateTrace-Core)
