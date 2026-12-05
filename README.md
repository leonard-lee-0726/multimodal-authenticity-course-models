# 中文文本真实性检测 · 课程实验权重

此仓库发布多模态内容真实性检测课程项目的两份冻结中文分类权重。主模型经过中文跨体裁微调，第二份在主模型基础上继续训练，供短回复规则在适用范围内调用。

预训练基础采用 [HFL Chinese RoBERTa-wwm-ext](https://huggingface.co/hfl/chinese-roberta-wwm-ext)，由其作者按 Apache License 2.0 提供。本项目对基础参数进行了任务微调。网页、推理源码、分词配置、校准系数及判定规则由课程附件提供。权重在登记数据上的表现见课程报告。

## 恢复到课程附件

解压附件后，在系统目录中运行资源准备脚本，或从下表下载对应文件，按相对路径放置。两份文件各为 409,100,240 字节。恢复程序会逐文件校验 SHA-256。

| 权重 | 目标相对路径 | SHA-256 |
|---|---|---|
| [chinese-cred-v2.safetensors](https://github.com/leonard-lee-0726/multimodal-authenticity-course-models/releases/download/v1.0.0/chinese-cred-v2.safetensors) | 模型/中文文本/chinese_roberta_wwm_ext_cred_v2/model.safetensors | 14193b9dfe4587879173980d64c50f0e47d58f3b3ae8a5d3d9058ef370364120 |
| [chinese-short-reply.safetensors](https://github.com/leonard-lee-0726/multimodal-authenticity-course-models/releases/download/v1.0.0/chinese-short-reply.safetensors) | 模型/中文文本/roberta_wwm_ext_daily_zh/model.safetensors | fd03e7c7d811ed4f402cdfeae9c1942353718fe035c6a5b6091dc3fb40623b4e |
