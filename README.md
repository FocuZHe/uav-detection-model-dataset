# 光电四源 960 无人机检测模型

使用 YOLO 检测白天和夜晚可见光图片、视频中的无人机，输出检测框和置信度。

## 使用的数据集

| 数据来源 | 训练图片 | 数据说明 |
| --- | ---: | --- |
| 白天实拍 | 430 张 | [光电数据包](datasets/user-owned-optical/) |
| 夜晚实拍 | 292 张 | [光电数据包](datasets/user-owned-optical/) |
| DUT-Anti-UAV | 5,194 张 | [公开无人机数据集](https://github.com/wangdongdut/DUT-Anti-UAV) |
| 困难负样本 | 1,547 张 | 鸟类、飞机、直升机和气球，使用空标签 |

训练集共 **7,463 张**独立图片。仓库提供 1,078 张实拍图和部分困难负样本，下载包包含训练集以外的样本。[用户提供的负样本（939 张）](datasets/user-provided-hard-negatives/) · [公开来源负样本（420 张）](datasets/third-party-hard-negatives/)

## 如何运行

[下载 best.pt](https://github.com/FocuZHe/uav-detection-model-dataset/raw/refs/heads/main/artifacts/optical-day-night-960-v1/best.pt)，将权重和待检测文件放在同一目录，在该目录打开终端并安装依赖。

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

150 张困难负样本中有 18 张触发误报，图片误报率为 **12.00%**。实拍测试帧与训练帧来自同一批录像的不同时间段。[查看详细评测数据](artifacts/optical-day-night-960-v1/comparison.json)
