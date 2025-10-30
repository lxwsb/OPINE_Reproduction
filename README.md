# OPINE复现项目

## 项目简介
本项目为论文《Open Intent Extraction from Natural Language Interactions》的完整复现实现，基于PyTorch框架构建了多领域开放意图抽取模型OPINE。该模型创新性地提出了开放世界序列标注框架，结合对抗训练和多头注意力机制，在零样本/少样本场景下展现出优异的意图发现能力。

## 环境依赖
pip install -r requirements.txt
（注：建议使用conda创建独立环境，CUDA版本需≥11.3）

## glove.6B.300d.txt下载
axel -a -n 200 https://apache-mxnet.s3.cn-north-1.amazonaws.com.cn/gluon/embeddings/glove/glove.6B.zip

## 数据集说明
本复现采用论文官方发布的[OPINE数据集](https://github.com/vnik18/OPINE)，包含25,000条真实场景对话标注数据。数据格式为TSV三列：
- `Inputs`: 输入文本（支持多句输入）
- `Intent Labels`: 人工标注的意图短语（含ACTION和OBJECT）
- `Intent Tags`: 每个词的标签（ACTION/OBJECT/NONE）

示例：
find me a flight to new york book flight NONE NONE ACTION OBJECT NONE NONE
show me restaurants nearby restaurant search NONE NONE ACTION OBJECT NONE NONE

## 致谢
特别感谢以下贡献者：
- 论文作者团队：Nikhita Vedula, Nedim Lipka等
- 数据集提供方：ACM SIGWEB会议
- 技术支持：Hugging Face Transformers团队

## 引用方式
请在研究成果中标注：
bibtex
@inproceedings{vedula2020open,
title={Open Intent Extraction from Natural Language Interactions},
author={Vedula, Nikhita and Lipka, Nedim and Maneriker, Pranav and Parthasarathy, Srinivasan},
booktitle={Proceedings of The Web Conference 2020},
pages={2009--2020},
year={2020}
}

## 数据集引用：
bibtex
@misc{opinedataset,
author = {Vedula, Nikhita and others},
title = {Open Intent Extraction Dataset},
howpublished = {\url{https://github.com/vnik18/OPINE}},
year = {2020}
}