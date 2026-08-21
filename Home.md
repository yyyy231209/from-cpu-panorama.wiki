# RK3588 CPU 全景拼接 · Wiki

> **Panorama Stitching Evolution Gen1 — Pure CPU Warp + NPU Detection**
> 多路相机 → CPU 图像变换与拼接 → NPU 裂缝检测（YOLOv8），纯 CPU 实现全景、NPU 做检测。

---

## 这是什么 / What This Is

本仓库是 RK3588 全景拼接**演进序列的第 1 代**：在不依赖 GPU/RGA 硬件加速的前提下，用纯 CPU 完成图像单应变换与拼接（`cv::remap` + 逐像素归属融合），拼接结果经 RGA 硬件缩放后送入 RK3588 三核 NPU 跑 YOLOv8 裂缝检测，最终以 HTTP MJPEG 流（8080 端口）对外输出。

| 代际 | 仓库 | 拼接实现 | 说明 |
|---|---|---|---|
| 第 1 代 | **本仓库** | 纯 CPU warp | 性能基线，最容易理解 |
| 第 2 代 | `to-gpu-panorama` | Mali GPU OpenCL warp | 引入 GPU 加速 |
| 第 3 代 | `zero-copy-vpu-gpu-rga-stitch` | GPU warp + RGA 混合 | 零拷贝、四路实时 |

---

## 架构概览 / Architecture

```
 +-----------+    +-----------+    +-----------+    +-----------+
 | video21   |    | video23   |    | video25   |    | video27   |
 | V4L2 MJPG |    | V4L2 MJPG |    | V4L2 MJPG |    | V4L2 MJPG |
 +-----+-----+    +-----+-----+    +-----+-----+    +-----+-----+
       |                |                |                |
  worker_cpu ×4   (V4L2 mmap 采集 + MJPEG 解码)
       |                |                |                |
       +----------------+----------------+----------------+
                        |
                  CPUQueue (4 × SingleQueue 环形缓冲)
                        |
                  stitch thread: cpu_warp + cpu_H_fuc
                  cv::remap(H12/H32/H42) + owner map 逐像素归属
                        |
                  正方形填充 → RGA imresize (HW)
                        |
                  NPUQueue (dma-heap, 6 bufs + display)
                        |
          worker_npu ×3 (RKNN YOLOv8 crack detect + RGA 画框)
                        |
                  main loop: RGA imcopy + RGB2BGR + FPS
                        |
                MjpegStreamer (HTTP :8080)
```

**数据流 / Data flow**

1. **采集 / Capture** — 4 个 `worker_cpu` 线程通过 V4L2 `mmap` 采集 320×240 MJPEG 帧，`cv::imdecode` 解码后推入各自的 `SingleQueue`。
2. **拼接 / Stitch** — 拼接线程从 4 个队列各取一帧，调用 `stitch_four_cpu()` 完成 CPU 全景拼接（`cv::remap` + owner map 逐像素归属）。
3. **缩放 / Resize** — 全景画布填充为正方形，经 RGA `imresize` 缩放到模型输入尺寸，写入 NPU 队列的共享 buffer。
4. **推理 / Inference** — 3 个 `worker_npu` 线程用 RKNN YOLOv8 做裂缝检测，并用 RGA `imfill` 画出检测框。
5. **输出 / Output** — 主循环取出就绪 buffer，RGA `imcopy` + 颜色转换后叠加 FPS，推给 MJPEG 流（HTTP 8080）。

拼接本身是**纯 CPU** 的——这是与第 2 代（GPU warp）、第 3 代（GPU+RGA 零拷贝）的本质区别；GPU/RGA 只负责缩放、格式转换等辅助环节。

---

## 快速开始 / Quick Start

构建与运行以仓库 `README.md` 为准，核心步骤：

```bash
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j
./build/rga_gpu_cpu_stitch . best.rknn
```

- 第一个参数为包含 `H12.bin` `H32.bin` `H42.bin` 的目录（默认 `.`）。
- 第二个参数为 RKNN 模型路径（默认 `best.rknn`）。`best.rknn` 为裂缝检测模型（YOLOv8，1024×1024 输入），不在仓库内，需自行准备。
- 摄像头设备节点默认为 `/dev/video21` `/dev/video23` `/dev/video25` `/dev/video27`（V4L2 MJPEG，320×240）。
- MJPEG 流地址：`http://<设备IP>:8080/`，按 `Ctrl-C` 退出。

离线模型测试（不接相机，验证 RKNN 模型 + 后处理）：

```bash
g++ -std=c++17 -O2 test_model.cpp postprocess_crack.cpp \
    include/yolo/yolov8.cc include/include_yolo/postprocess.cc \
    include/include_yolo/dma_alloc.cpp \
    include/utils/file_utils.c include/utils/image_utils.c \
    include/utils/image_drawing.c \
    -Iinclude -Iinclude/yolo -Iinclude/include_yolo -Iinclude/utils \
    $(pkg-config --cflags --libs opencv4) -lrknnrt -lrga -lturbojpeg -lm -o test_model
./test_model <image.jpg> <best.rknn>
```

---

## 关键文件 / Key Files

| 文件 | 作用 |
|---|---|
| `main.cpp` | 入口：加载单应矩阵、启动各线程、主显示循环与退出清理 |
| `cpu_H_fuc.{h,cpp}` | 加载 H12/H32/H42 单应矩阵、计算画布尺寸、生成 remap 映射与 owner map |
| `cpu_warp.{h,cpp}` | 拼接线程：取帧 → `stitch_four_cpu` → 正方形填充 → RGA 缩放入队 |
| `cpu_queue.{h,cpp}` | 每路摄像头的环形缓冲队列（4 槽位） |
| `worker_cpu.{h,cpp}` | V4L2 采集线程（mmap + MJPEG 解码） |
| `worker_npu.{h,cpp}` | RKNN YOLOv8 推理线程 + RGA 画框 |
| `npu_queue.{h,cpp}` | dma-heap 共享 buffer 队列，状态机 FREE/FILLED/PROCESSING/READY |
| `mjpeg_streamer.{h,cpp}` | HTTP MJPEG 流服务器 |
| `postprocess_crack.{h,cpp}` | 裂缝检测后处理（stride 8/16/32、DFL、NMS） |
| `crack_labels.txt` | 类别标签（`crack`） |
| `H12.bin / H32.bin / H42.bin` | 3×3 double 单应矩阵（示例数据，部署时替换为自己的标定结果） |
| `include/` | 内置 yolo 辅助 SDK（rknn_api、yolov8 封装、图像工具） |

---

## 相关仓库 / Related

- `to-gpu-panorama` — 第 2 代 GPU warp
- `zero-copy-vpu-gpu-rga-stitch` — 第 3 代零拷贝

---

## 许可 / License

MIT。其中 `rknn_api.h` 等为 Rockchip SDK 版权头（vendored SDK），`stb_image` 为 Sean Barrett 公有领域单头库，详见 `README.md` 与 `LICENSE`。
