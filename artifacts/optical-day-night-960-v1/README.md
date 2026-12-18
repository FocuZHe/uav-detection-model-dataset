# 光电四源 960 模型发布包

## 内容

- `best.pt`：验证集选择的最佳权重。
- `last.pt`：第 10 轮权重。
- `training.json`：训练参数、环境和初始权重哈希。
- `evaluation-summary.json` 与 `comparison.json`：测试集规模及与曝光增强基线的对照结果。
- `../../datasets/user-owned-optical/optical-day-night-confirmed-1078.zip`：确认的白天 660 张、夜晚 418 张自有光电图像和 YOLO 标签。
- `../../datasets/user-provided-hard-negatives/hard-negatives-user-supplied-939.zip`：939 张用户提供归档中的困难负样本及空标签。

权重和数据包由 Git LFS 存储，检出后运行 `git lfs pull` 下载内容。

## 训练配置

单类别 `uav` 检测，输入尺寸 960×960，10 轮训练，AdamW，初始学习率 0.00025，随机种子 42。模型从曝光增强模型第 20 轮权重继续训练，使用 Ultralytics 8.3.221、PyTorch 2.7.1+cu118 和 AMP。

训练还使用了 DUT-Anti-UAV 公共数据（训练 5,194、验证 2,598、测试 1,660 张）与已确认困难负样本（训练 1,547、验证 150、测试 150 张）。这两类图像未上传。困难负样本来源混合，故未作为数据包公开。

## 本轮测试结果

实拍测试 207 张，基线检出 98 张，本模型检出 149 张。白天 52→77，夜晚 46→72。夜晚误报框 10→14。DUT 测试集召回 1,580/1,705→1,578/1,705。困难负样本触发数 19→18。结果仅适用于本轮固定测试集。

## 公开数据来源

- [DUT-Anti-UAV](https://github.com/wangdongdut/DUT-Anti-UAV)

仅记录第三方数据来源，不重新分发其图像。困难负样本说明见仓库根目录 `THIRD_PARTY_DATA.md`。请查阅原项目许可与引用要求。

## 完整说明和校验

仓库根目录 [README.md](../../README.md) 保留原任务四服务说明。该文件还提供本模型发布说明的入口。文件摘要见同目录 `SHA256SUMS.txt`。
