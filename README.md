# 光电四源 960 无人机检测模型

使用 YOLO 检测白天和夜晚可见光图片、视频中的无人机，输出检测框和置信度。

## 使用的数据集

| 数据来源 | 训练图片 | 数据说明 |
| --- | ---: | --- |
| 白天实拍 | 430 张 | [光电数据包](https://github.com/FocuZHe/uav-detection-model-dataset/raw/refs/heads/main/datasets/optical.zip) |
| 夜晚实拍 | 292 张 | [光电数据包](https://github.com/FocuZHe/uav-detection-model-dataset/raw/refs/heads/main/datasets/optical.zip) |
| DUT-Anti-UAV | 5,194 张 | [公开无人机数据集](https://github.com/wangdongdut/DUT-Anti-UAV) |
| 困难负样本 | 1,547 张 | 鸟类、飞机、直升机和气球，使用空标签 |

训练集共 **7,463 张**独立图片。光电包包含 1,078 张实拍图。

[下载困难负样本 ZIP](https://github.com/FocuZHe/uav-detection-model-dataset/raw/refs/heads/main/datasets/hard-negatives.zip) 包含 1,781 张图片和同名 YOLO 空标签，按训练、验证、测试划分为 1,495、144、142 张。包内 `manifest.jsonl` 记录全部 1,847 张的来源及划分。65 张 [FGVC-Aircraft](https://www.robots.ox.ac.uk/~vgg/data/fgvc-aircraft/) 和 1 张气球图仅提供索引。

## 如何运行

[下载 best.pt](https://github.com/FocuZHe/uav-detection-model-dataset/raw/refs/heads/main/models/best.pt)，将权重和待检测文件放在同一目录，在该目录打开终端并安装依赖。

```bash
python -m pip install ultralytics==8.3.221
```

将 `source` 换成自己的文件路径，按需运行图片或视频检测。带框结果保存在 `runs/detect/` 下。

```bash
yolo predict model=best.pt source="photo.jpg" imgsz=960 rect=False conf=0.25 iou=0.70 save=True
yolo predict model=best.pt source="video.mp4" imgsz=960 rect=False conf=0.25 iou=0.70 save=True
```

## 光电四源 960 模型检测效果

| 测试集 | 图片数 | 精确率 | 召回率 | AP50 | mAP50–95 |
| --- | ---: | ---: | ---: | ---: | ---: |
| 白天实拍 | 128 | 72.64% | 60.16% | 64.23% | 38.35% |
| 夜晚实拍 | 79 | 83.72% | 91.14% | 94.26% | 60.87% |
| DUT-Anti-UAV | 1,660 | 94.60% | 92.55% | 96.06% | 71.07% |
| **全部（含困难负样本）** | **2,017** | **91.96%** | **90.32%** | **93.81%** | **68.33%** |

150 张困难负样本中有 18 张触发误报，图片误报率为 **12.00%**。实拍测试帧与训练帧来自同一批录像的不同时间段。
