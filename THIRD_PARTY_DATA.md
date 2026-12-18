第三方数据集来源

本次训练使用以下第三方公开数据。原始图片没有上传到本仓库。请在获取和使用前阅读相应数据集的许可、引用和再分发要求。

- DUT-Anti-UAV：https://github.com/wangdongdut/DUT-Anti-UAV
- Open Images V7：https://storage.googleapis.com/openimages/web/download_v7.html
- FBD-SV-2024：https://github.com/Ziwei89/FBD-SV-2024_github
- IBERBIRDS：https://zenodo.org/records/15090760
- FGVC-Aircraft：https://www.robots.ox.ac.uk/~vgg/data/fgvc-aircraft/
- Flying Object Dataset：https://github.com/sekilab/FlyingObjectDataset
- Matterport Balloon：https://github.com/matterport/Mask_RCNN/tree/master/samples/balloon

最新训练使用 1,847 张困难负样本，其中 939 张可追溯到用户提供的归档并按用户明确要求随仓库发布。另有 907 张可追溯到公开数据来源，未重新分发。剩余 1 张的来源无法从训练清单确认，也未发布。

用户提供归档内的子集没有附带许可文件。本仓库将其标注为“用户提供的素材”，不宣称其原始作者身份或上游许可。使用者应核对原归档中各数据子集的再分发条件。

## 已发布的困难负样本子集

公开数据源的图像仅在确认再分发许可并提供署名后打包。已上传的 420 张困难负样本及空 YOLO 标签位于 [`datasets/third-party-hard-negatives/`](datasets/third-party-hard-negatives/README.md)，逐图来源与 SHA-256 见目录内清单。按来源统计，Open Images V7 CC BY 2.0 为 254 张，IBERBIRDS CC BY 4.0 为 21 张，Flying Object Dataset MIT 为 145 张。

其余参与训练的第三方来源样本没有随包再分发，原因和数量见该目录的 `SOURCE_COUNTS.json`。相应数据集的原始下载链接仍列于上文。
