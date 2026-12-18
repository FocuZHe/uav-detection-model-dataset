# 光电四源 960 无人机检测模型

使用 YOLO 检测白天和夜晚可见光图片、视频中的无人机，输出检测框和置信度。

[模型](models/) · [数据集](datasets/) · [红外模型](https://github.com/FocuZHe/infrared-uav-dataset)

## 使用的数据集

| 数据来源 | 训练图片 | 数据说明 |
| --- | ---: | --- |
| 白天实拍 | 430 张 | [光电数据包](https://github.com/FocuZHe/uav-detection-model-dataset/raw/refs/heads/main/datasets/optical.zip) |
| 夜晚实拍 | 292 张 | [光电数据包](https://github.com/FocuZHe/uav-detection-model-dataset/raw/refs/heads/main/datasets/optical.zip) |
| DUT-Anti-UAV | 5,194 张 | [公开无人机数据集](https://github.com/wangdongdut/DUT-Anti-UAV) |
| 困难负样本 | 1,547 张 | [困难负样本包](https://github.com/FocuZHe/uav-detection-model-dataset/raw/refs/heads/main/datasets/hard-negatives.zip) · 鸟类、飞机、直升机和气球，使用空标签 |

训练集共 **7,463 张**独立图片。光电包包含 1,078 张实拍图。

困难负样本包包含全部 **1,847 张图片和同名空标签**，其中训练 1,547 张、验证 150 张、测试 150 张。来源和划分见包内 `manifest.jsonl`。

## 如何运行

[下载 best.pt](https://github.com/FocuZHe/uav-detection-model-dataset/raw/refs/heads/main/models/best.pt)，把它和待检测的图片或视频放在同一文件夹。在这个文件夹打开终端，安装依赖。

```bash
python -m pip install ultralytics==8.3.221
```

把 `photo.jpg` 或 `video.mp4` 换成自己的文件名，任选一条命令运行。带框结果保存在 `runs/detect/` 下。

```bash
yolo predict model=best.pt source="photo.jpg" imgsz=960 rect=False conf=0.25 iou=0.70 save=True
yolo predict model=best.pt source="video.mp4" imgsz=960 rect=False conf=0.25 iou=0.70 save=True
```

## 光电四源 960 模型检测效果

**置信度阈值为 0.25（25%）。** 表中的精确率、召回率和下方的误报率都按这个阈值统计。预测框与标注框的重合度（IoU）至少达到 0.50 才算命中。

AP50 综合多个置信度阈值计算。命令中的 `iou=0.70` 用于去除重复框。

| 测试集 | 图片数 | 精确率 | 召回率 | AP50 |
| --- | ---: | ---: | ---: | ---: |
| 白天实拍 | 128 | 72.64% | 60.16% | 64.23% |
| 夜晚实拍 | 79 | 83.72% | 91.14% | 94.26% |
| DUT-Anti-UAV | 1,660 | 94.60% | 92.55% | 96.06% |
| **全部（含困难负样本）** | **2,017** | **91.96%** | **90.32%** | **93.81%** |

150 张困难负样本中有 18 张触发误报，图片误报率为 **12.00%**。实拍测试帧与训练帧来自同一批录像的不同时间段。
