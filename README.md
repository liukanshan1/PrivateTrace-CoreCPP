# PrivateTrace-CoreCPP

[简体中文](README.zh-CN.md)

How much work does an encrypted trajectory query save by filtering candidates first? This C++ experiment builds a time-indexed collection of encrypted circles, searches it and prints a plaintext cross-check. The driver measures preprocessing and query costs separately.

## One pass through the experiment

```mermaid
flowchart TD
    A["GeoLife 003 · reference"] --> B["Read and encode"]
    C["GeoLife 002 · query"] --> B
    B --> D["Encrypt both groups"]
    D --> E["Build reference CCircleTree"]
    D --> F["Serialize query fields"]
    E --> G["Compare query trajectories"]
    B --> H["Plaintext pairwise scan"]
    G --> I["Compare matching query names"]
    H --> I
```

[TrajectoryReader](Data/TrajectoryReader.hpp) groups GPS samples into time intervals. [CCircleTree](Protocol/CCircleTree.hpp) organizes reference samples by time. Within a time slice, [ConcentricCircles](Protocol/ConcentricCircles.hpp) uses distances to a reference center to narrow the search. Two points with very different distances to the same center cannot be close together. Links to adjacent samples allow pruning along a trajectory.

## Reading the output of [main.cpp](main.cpp)

| Output | How to interpret it |
| --- | --- |
| `Positive / Negative` | Reference and query groups selected by directory. These labels describe experimental roles. |
| `Point Num / Enc Point Num` | Compare raw and encoded counts before interpreting timings. Input caps are 60,000 and 40,000 raw points respectively. |
| `Client Comm Byte` | Sums the byte counts returned by `mpz_out_raw` for six fields per query point. The driver reopens `comm.bin` in write mode, so its final file size does not represent that sum. |
| `Compare finished` | CPU time from `clock()`. A query name is printed when `tree->compare` returns false. The later plaintext scan prints the first matching pair per query. |

For a consistency check, compare the set of names printed by the encrypted loop with the first column of the plaintext pairs. Keep the same inputs, point limits and date settings. With `COMM` enabled, multiplication and comparison counters are reset between initialization and search. These counters estimate protocol traffic in a local simulation.

## Build prerequisites and data layout

**Dependency gap.** [Global.hpp](Global.hpp) includes `SOCI/paillier.h` and `SOCI/soci.h`. Both headers are missing from this checkout. Restore a compatible SOCI implementation before building. The linked [SOCI project](https://github.com/HuangMinming/soci) describes the two-party protocols. Compatibility with this driver's counters and interfaces needs verification.

Use Linux or WSL with a C++ compiler, POSIX threads, CMake 3.22+ and GMP development files. From `build/`, the two relative paths resolve to `../../Geolife Trajectories 1.3/Data/{003,002}/Trajectory/`. Place the extracted dataset beside the repository or edit both paths before compiling. Use a fresh build directory.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cd build
./PriCT
```

Record `THREAD=1`, `INTERVAL=10` minutes, `RADIUS=200` m and `IGNORE_DATE=true` when reporting the default configuration. Ignoring dates can align samples recorded on different days.

[GeoLife dataset](https://www.microsoft.com/en-us/download/details.aspx?id=52367) · [Java implementation and historical plots](https://github.com/liukanshan1/PrivateTrace-Core) · [License](LICENSE)
