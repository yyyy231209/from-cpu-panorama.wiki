# RK3588 CPU 全景拼接 · Wiki

> **Panorama Stitching Evolution Gen1 — Pure CPU Warp + NPU Detection**
> 多路相机 → CPU 图像变换与拼接 → NPU 裂缝检测（YOLOv8），纯 CPU 实现全景、NPU 做检测。

---

## 这是什么 / What This Is

本仓库是 RK3588 全景拼接**演进序列的第 1 代**，目标是：在不依赖 GPU/RGA 硬件加速的前提下，用纯 CPU 完成图像单应变换与拼接，并用 NPU 跑 YOLOv8 裂缝检测，作为「从 CPU 到 GPU 到零拷贝」演进路线的起点。

| 代际 | 仓库 | 拼接实现 | 说明 |
|---|---|---|---|
| 第 1 代 | **本仓库** | 纯 CPU warp | 教学起点，最容易理解 |
| 第 2 代 | `to-gpu-panorama` | Mali GPU OpenCL warp | 引入 GPU 加速 |
| 第 3 代 | `zero-copy-vpu-gpu-rga-stitch` | GPU warp + RGA 混合 | 零拷贝、四路实时 |

---

## 快速开始 / Quick Start

构建与运行请以仓库 `README.md` 为准，核心步骤：

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/rga_gpu_cpu_stitch
```

离线测试（不接相机）：

```bash
g++ -O2 -o test_model test_model.cpp postprocess_crack.cpp \
    include/yolo/yolov8.cc -Iinclude -Iinclude/yolo -Iinclude/include_yolo \
    -lrga -lrknnrt -lturbojpeg
./test_model <model.rknn> <image>
```

---

## 页面导航 / Navigation

| 主题 | 位置 |
|---|---|
| 构建与运行 | `README.md`「构建 / 运行」 |
| 文件与架构说明 | `README.md`「架构与数据流 / 文件解析」 |
| 模型与标定数据 | `README.md`「模型与标定数据」 |
| 故障排查 | `README.md`「踩坑 / 故障排查」 |

---

## 相关仓库 / Related

- [to-gpu-panorama](https://github.com/yyyy231209/to-gpu-panorama) — 第 2 代 GPU warp
- [zero-copy-vpu-gpu-rga-stitch](https://github.com/yyyy231209/zero-copy-vpu-gpu-rga-stitch) — 第 3 代零拷贝
- [zero-copy-tri-core-npu-inference](https://github.com/yyyy231209/zero-copy-tri-core-npu-inference) — 三核 NPU 检测

---

## 许可 / License

MIT。其中 `rknn_api.h` 等为 Rockchip SDK 版权头（vendored SDK），`stb_image` 为 Sean Barrett 公有领域单头库，详见 `README.md` 与 `LICENSE`。
