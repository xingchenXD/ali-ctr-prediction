# 阿里广告 CTR 预测分析项目

## 1. 项目简介

本项目基于阿里展示广告点击数据，完成从数据清洗、探索性分析、特征工程到点击率预测建模的完整流程。

项目目标是根据用户画像、广告属性、用户历史行为和历史点击反馈，预测用户在某次广告曝光下发生点击的概率，即 pCTR。

本项目主要包括：

- 多表数据清洗与合并；
- 用户行为特征聚合；
- 用户-品牌、用户-类目历史行为特征构造；
- 点击率相关性分析与可视化；
- 多粒度历史 CTR 特征构造；
- Historical CTR、Logistic Regression、LightGBM 模型对比；
- 特征重要性分析与预测分桶验证。

## 2. 数据说明

原始数据来自阿里广告点击率预测相关公开数据集：
https://tianchi.aliyun.com/dataset/56
主要包含：

- 广告曝光与点击数据；
- 用户画像数据；
- 广告商品属性数据；
- 用户历史行为数据。

由于原始数据和中间特征文件体积较大，仓库中不上传 `data/raw/`、`data/processed/` 和 `data/features/` 下的数据文件。

## 3. 项目结构

```text
ali_ctr_prediction/
├── notebooks/              # 数据清洗、特征工程、EDA、建模 notebook
├── reports/
│   └── tableau/            # Tableau 可视化工作簿
├── data/                   # 本地数据目录，已加入 .gitignore
├── README.md
├── requirements.txt
└── .gitignore
