# 跟我用 AI 做项目 01 · 螺丝外观质检系统

锐检 M2 V3 是一个单机工业视觉实训项目。输入固定工位的单颗螺丝头照片，完成 ONNX 推理、双阈值判定、人工复核、批量检测和质量追溯。配套案例包括进程中断恢复、检测单错连审计和模型对照实验。

[阅读配套 CSDN 文章](https://blog.csdn.net/weixin_51988935/article/details/173153395)

## V3 配套资料

M2-Screw-Inspection-V3.7z 为加密的专栏配套包，包含完整应用源码、ONNX 推理模型、六张样图、测试用例和离线手册。请先确认配套专栏的订阅及领取说明。仅下载压缩包无法解压。请勿在公开评论、提交或问题区发布解压密码。

请用 7-Zip 将文件完整解压到可写目录，打开 00-交付手册.html。使用 64 位 Windows 和 Python 3.10～3.12，双击 启动系统.bat，首次启动需联网安装依赖。完整训练集和训练权重需另行准备。

SHA-256

    31100e83cc8da06443fb09eba99443fd4cf466d5d7341b516e4a53d9f1025771

样图来自 Rizki Putra Prastio、Rodik Wahyu Indrawan 的 [M2 screw defect detection dataset, V2](https://data.mendeley.com/datasets/2y6mcsyrpy/2)，采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。项目使用 HEAD 子集，进行了格式转换、裁切、缩放和显示增强。样图来源与许可详见包内 03-数据与许可.md。