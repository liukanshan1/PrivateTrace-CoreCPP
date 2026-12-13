# PrivateTrace-CoreCPP

[English](README.md)

PrivateTrace 科研原型的 C++ 实现，用于 GPS 轨迹的密文接近查询。程序结合三维坐标编码、GMP 大整数密码运算与同心圆索引，以减少候选比较次数。

## 构建

使用配有 C++ 编译器、CMake 3.22 或更高版本及 GMP 开发库的 Linux 或 WSL 环境。Debian 和 Ubuntu 上的 GMP 开发包名为 `libgmp-dev`。

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

## 运行实验

`PriCT` 目标运行 [main.cpp](main.cpp)。下载[微软 GeoLife GPS 轨迹](https://www.microsoft.com/en-us/download/details.aspx?id=52367)，将 `main.cpp` 中的两处目录路径设为本地的 `Data/003/Trajectory/` 和 `Data/002/Trajectory/`，也可以按源码中的相对路径布置数据。修改源码路径后需要重新构建。从用于解析路径的工作目录运行 `./build/PriCT`。两组轨迹分别作为实验的参考数据与查询数据。

程序输出轨迹与采样点数量、加密计时和密文通信量估算。[Data/](Data/) 负责轨迹读取，[Geo/](Geo/) 负责坐标编码，[Protocol/](Protocol/) 实现轨迹索引与比较。[CMakeLists.txt](CMakeLists.txt) 中还列有其他实验入口。

[许可证](LICENSE) · [Java 实现与算法示意图](https://github.com/liukanshan1/PrivateTrace-Core)
