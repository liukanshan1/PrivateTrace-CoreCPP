# PrivateTrace-CoreCPP

[English](README.md)

先筛选候选点能为密文轨迹查询节省多少计算？这个 C++ 实验把加密圆按时间组织起来，完成索引查询后再输出明文对照结果。驱动程序分别统计预处理和查询开销。

## 一轮实验的数据流

```mermaid
flowchart TD
    A["GeoLife 003 · 参考组"] --> B["读取与编码"]
    C["GeoLife 002 · 查询组"] --> B
    B --> D["加密两组轨迹"]
    D --> E["参考组构建 CCircleTree"]
    D --> F["序列化查询字段"]
    E --> G["逐条比较查询轨迹"]
    B --> H["明文逐对扫描"]
    G --> I["对照命中的查询轨迹名"]
    H --> I
```

[TrajectoryReader](Data/TrajectoryReader.hpp) 将 GPS 点按时间间隔分组。[CCircleTree](Protocol/CCircleTree.hpp) 按时间组织参考样本。同一时间片内，[ConcentricCircles](Protocol/ConcentricCircles.hpp) 根据各点到参考圆心的距离缩小搜索范围。若两点到同一圆心的距离差很大，它们彼此也不可能很近。相邻采样点的链接还支持沿轨迹裁剪。

## 解读 [main.cpp](main.cpp) 的输出

| 输出 | 解读 |
| --- | --- |
| `Positive / Negative` | 按目录选取的参考组与查询组，名称表示实验角色。 |
| `Point Num / Enc Point Num` | 解读计时前先对照原始和编码点数。两组原始点数上限分别为 60,000 和 40,000。 |
| `Client Comm Byte` | 累加每个查询点六个字段的 `mpz_out_raw` 返回字节数。程序反复以写入模式打开 `comm.bin`，最终文件大小不能代表累计值。 |
| `Compare finished` | 使用 `clock()` 统计 CPU 时间。`tree->compare` 返回 false 时打印查询名，之后的明文扫描对每条查询只打印首个命中对。 |

检查一致性时，将密文循环打印的名称集合与明文对照的第一列比对，保持输入、点数限制和日期设置一致。开启 `COMM` 后，程序在初始化和查询之间清零乘法与比较计数器。这些计数用于估算本地模拟中的协议通信量。

## 构建条件与数据目录

**依赖缺口。** [Global.hpp](Global.hpp) 引用了仓库中缺失的 `SOCI/paillier.h` 和 `SOCI/soci.h`。构建前需要补齐兼容实现。[SOCI 项目](https://github.com/HuangMinming/soci)介绍了双参与方协议，其接口和计数器与本驱动的兼容性仍需验证。

使用具备 C++ 编译器、POSIX 线程、CMake 3.22+ 和 GMP 开发库的 Linux 或 WSL 环境。从 `build/` 运行时，程序读取 `../../Geolife Trajectories 1.3/Data/{003,002}/Trajectory/`。将数据集解压到仓库的同级目录，或在编译前修改两处路径。使用全新的构建目录。

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
cd build
./PriCT
```

默认参数为单线程、10 分钟时间桶、200 米半径和 `IGNORE_DATE=true`。忽略日期会让不同日期的样本进入同一时间桶，报告结果时应注明此设置。

[GeoLife dataset](https://www.microsoft.com/en-us/download/details.aspx?id=52367) · [Java implementation and historical plots](https://github.com/liukanshan1/PrivateTrace-Core) · [License](LICENSE)
