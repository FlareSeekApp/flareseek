# 类视搜图 - 本地AI图片搜索引擎

<div align="center">

![类视搜图 Logo](picture/favicon.png)

**用AI重新定义本地图片搜索**

[![下载量](https://img.shields.io/badge/下载量-10K+-blue)](https://flareseek.com/download)
[![版本](https://img.shields.io/badge/版本-v2.0-green)](https://flareseek.com/download)
[![系统支持](https://img.shields.io/badge/系统-Windows%2010%2F11-blue)](https://flareseek.com/docs/installation)
[![许可协议](https://img.shields.io/badge/许可-专有软件-red)](https://flareseek.com/license)

[官网](https://flareseek.com) • [文档](https://flareseek.com/docs/installation) • [下载](https://flareseek.com/download) • [博客](https://flareseek.com/blog)

[English](./README_EN.md) | 简体中文

</div>

---

## 📖 关于项目

[**类视搜图**](https://flareseek.com)是一款专业的本地AI图片搜索软件，采用先进的深度学习技术，让你能够在电脑中快速、精准地搜索图片。**完全本地化运行，无需联网，保护隐私安全**。

### 💡 为什么选择类视搜图？

- 🔍 **强大的以图搜图**：上传一张图片，快速找到所有相似图片
- 🧠 **AI主体识别**：智能识别图片中的多个主体，分别搜索
- 🔒 **隐私保护**：所有数据本地处理，永不上传
- ⚡ **极速搜索**：AI索引技术，秒级返回搜索结果
- 🎨 **专业级准确度**：商品、服装、家具等垂直领域识别准确率95%+

---

## ✨ 核心功能

### 🔍 以图搜图 - 核心功能

**以图搜图**是本软件的核心能力，通过AI深度学习技术，实现高精度的图片相似度匹配：

| 功能 | 描述 | 应用场景 |
|------|------|----------|
| **相似图片搜索** | 上传任意图片，找出所有相似图片 | 查找同款商品、相似设计素材、重复照片 |
| **主体识别搜索** | 一图多物，自动识别并分别搜索每个主体 | 穿搭图分离上衣、裤子、鞋子单独搜索 |
| **精准度控制** | 可调整相似度阈值，控制搜索精度 | 模糊匹配或精确匹配 |
| **批量对比** | 支持多张图片同时搜索对比 | 快速找出最相似的结果 |

**其他智能搜索功能：**
- 🧠 **语义搜索**：用自然语言描述搜索图片（"蓝色的天空"、"开心的小孩"）
- 📝 **文字搜索**：OCR识别图片中的文字内容
- 🔄 **重复检测**：智能识别并清理重复图片

### 🎯 主体识别技术（核心优势）

传统搜图工具无法处理复杂背景，类视搜图的AI主体识别技术能够：

```
场景示例：一张穿搭照片
┌─────────────────────────────────┐
│  👤 模特                          │
│  ┌────┐  ┌────┐  ┌────┐         │
│  │帽子 │  │上衣 │  │裤子 │  ← AI自动识别4个主体
│  └────┘  └────┘  └────┘         │
│           ┌────┐                 │
│           │鞋子 │                 │
│           └────┘                 │
└─────────────────────────────────┘
```

**效果对比：**
- ❌ 关闭主体识别：准确率 60%（背景干扰严重）
- ✅ 开启主体识别：准确率 95%（精准定位主体）

### 📁 图库管理

- **跨设备搜索**：支持本地硬盘、NAS、局域网共享
- **智能分类**：AI自动标签和分类
- **批量操作**：批量导出、移动、重命名
- **格式支持**：JPG、PNG、BMP、TIFF、RAW、PSD等

---

## 🚀 快速开始

### 系统要求

| 配置 | 最低要求 | 推荐配置 |
|------|----------|----------|
| **操作系统** | Windows 10 64位 | Windows 11 |
| **处理器** | Intel i3 | Intel i5或更高 |
| **内存** | 4GB | 16GB |
| **硬盘** | 500MB可用空间 | SSD，1GB+ |
| **显卡** | 集成显卡 | 独立显卡，2GB+显存 |

### 安装步骤

1. **下载软件**
   
   访问 [类视搜图官网下载页面](https://flareseek.com/download) 获取最新版本

2. **安装运行**
   - 双击安装包
   - 选择安装路径
   - 完成安装

3. **首次配置**
   - 添加图片库文件夹
   - 等待AI建立索引
   - 开始使用

### 5分钟上手指南

> 📖 [查看首次使用教程](https://flareseek.com/docs/first_init)

---

## 💼 使用场景

### 🎨 设计师
- **素材管理**：15000+设计素材快速检索
- **灵感搜索**：通过相似图片找到设计灵感
- **去重整理**：清理重复素材，节省空间

### 📷 摄影师
- **作品分类**：30000+商业作品智能分类
- **客户交付**：快速找到特定拍摄场景
- **后期筛选**：相似构图批量处理

### 🛍️ 电商运营
- **商品管理**：50000+商品图片秒级搜索
- **找同款**：上传竞品图，找库存同款
- **素材复用**：快速定位可复用的商品图

### 👤 个人用户
- **相册管理**：家庭照片智能整理
- **人脸搜索**：快速找到特定人物照片
- **回忆检索**：通过场景描述找回忆

---

## 🏗️ 技术架构

```
┌─────────────────────────────────────────┐
│            用户界面层                     │
│  (图片搜索 | 结果展示 | 图库管理)          │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│           AI引擎层                        │
│  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │主体识别  │  │特征提取  │  │语义理解│ │
│  └──────────┘  └──────────┘  └────────┘ │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│          索引存储层                       │
│  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │向量索引  │  │元数据库  │  │缓存层  │ │
│  └──────────┘  └──────────┘  └────────┘ │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│          文件系统层                       │
│    本地硬盘 | NAS | 网络共享              │
└─────────────────────────────────────────┘
```

### 核心技术

- **深度学习模型**：基于卷积神经网络(CNN)的图像特征提取
- **主体识别**：yolo技术
- **向量检索**：高性能向量数据库，支持ANN近似最近邻搜索
- **OCR识别**：基于Transformer的文字识别技术
- **语义理解**：多模态模型

---

## 📊 性能指标

| 指标 | 数据 |
|------|------|
| **搜索速度** | < 1秒（10万张图片库） |
| **识别准确率** | 95%+（商品类图片） |
| **支持图片数量** | 无上限（测试环境百万级） |
| **内存占用** | 2-8GB（取决于图库大小） |
| **索引速度** | 1000张/分钟（i5处理器） |

---

## 📚 文档

### 快速开始
- 📥 [软件下载页面](https://flareseek.com/download)
- 📚 [安装指南](https://flareseek.com/docs/installation)
- 🎯 [首次使用教程](https://flareseek.com/docs/first_init)
- 🖥️ [界面功能介绍](https://flareseek.com/docs/interface-introduction)

### 功能详解
- 🔍 [以图搜图使用方法](https://flareseek.com/docs/local-image-search)
- 👁️ [主体识别功能](https://flareseek.com/docs/subject-recognition)
- 📁 [图库管理指南](https://flareseek.com/docs/gallery-management)
- 🧠 [语义搜索功能](https://flareseek.com/docs/semantic-search)
- 📝 [文字搜索功能](https://flareseek.com/docs/text-search)

### 行业应用
- 📷 [摄影师图片管理指南](https://flareseek.com/blog/posts/2025/photographer-image-search-guide)
- 👗 [服装行业搜图指南](https://flareseek.com/blog/posts/2025/clothing-image-search-guide)
- 🪑 [家具图片搜索指南](https://flareseek.com/blog/posts/2025/furniture-image-search-guide)
- 💎 [珠宝图片搜索指南](https://flareseek.com/blog/posts/2025/jewelry-image-search-guide)

---

## 🎯 对比优势

### vs 传统文件管理器

| 特性 | 文件管理器 | 类视搜图 |
|------|-----------|----------|
| **搜索方式** | 仅文件名 | 图片内容、语义、主体 |
| **搜索速度** | 慢（需遍历） | 快（AI索引） |
| **相似图片** | ❌ 不支持 | ✅ 高精度识别 |
| **主体识别** | ❌ 不支持 | ✅ 一图多主体 |
| **智能分类** | ❌ 手动分类 | ✅ AI自动分类 |

### vs 在线搜图工具（百度识图等）

| 特性 | 在线工具 | 类视搜图 |
|------|----------|----------|
| **搜索范围** | 互联网图库 | 本地电脑图片库 |
| **隐私保护** | ⚠️ 需上传图片 | ✅ 本地处理 |
| **离线使用** | ❌ 需要网络 | ✅ 完全离线 |
| **速度** | 受网络影响 | 本地极速 |
| **自定义** | ❌ 固定功能 | ✅ 灵活配置 |

---

## 🎬 功能演示

### 以图搜图效果展示
![以图搜图演示](picture/illustration-design.png)

### AI主体识别演示
![主体识别](picture/phone-case.png)

> 💡 更多功能演示请访问 [类视搜图官网](https://flareseek.com)

---


## ❓ 常见问题

<details>
<summary><b>Q: 需要联网使用吗？</b></summary>

A: 不需要。所有功能完全本地化运行，无需联网，保护隐私。
</details>

<details>
<summary><b>Q: 支持Mac和Linux吗？</b></summary>

A: 目前仅支持Windows 10/11。Mac和Linux版本在规划中。
</details>

<details>
<summary><b>Q: 图片数据会上传到云端吗？</b></summary>

A: 绝不会。所有数据处理都在本地完成，我们无法访问你的图片。
</details>

<details>
<summary><b>Q: 可以搜索多少张图片？</b></summary>
A: 没有数量限制。我们在测试环境中处理过百万级图片库。
</details>

[查看更多问题](https://flareseek.com/docs/faq)

---

## 🤝 社区与支持

### 获取帮助
- 📧 **邮件支持**：support@flareseek.com
- 💬 **微信公众号**：类视搜图
- 📞 **在线客服**：[类视搜图联系页面](https://flareseek.com/contact)

### 反馈建议
- 🐛 [提交Bug反馈](https://flareseek.com/feedback)
- 💡 [提交功能建议](https://flareseek.com/feedback)
- ⭐ 如果喜欢，请给我们Star！

### 关注我们
- 🌐 [类视搜图官方网站](https://flareseek.com)
- 📱 [微信公众号：类视搜图](https://flareseek.com/contact)
- 📝 [类视搜图技术博客](https://flareseek.com/blog)

---

## 📄 软件许可

本软件为专有软件，版权归类视搜图团队所有。

- ❌ 禁止反编译和逆向工程
- ❌ 禁止二次分发

详见 [许可协议](https://flareseek.com/license)

---

## 🎉 致谢

感谢以下开源项目的支持：
- [Electron](https://www.electronjs.org/) - 跨平台桌面应用框架
- [PyTorch](https://pytorch.org/) - 深度学习框架
- [OpenCV](https://opencv.org/) - 计算机视觉库
- [FAISS](https://github.com/facebookresearch/faiss) - 向量检索引擎

---

## 📈 更新日志

### v4.0.0 (2025-10-15)
- ⚡ 搜索速度提升50%
- 🎨 全新UI设计
- 🐛 修复已知问题



[查看完整版本更新日志](https://flareseek.com/blog/posts/2025/version-changelog)

---

<div align="center">

**让AI为你的图片管理带来革命性改变**

[立即下载](https://flareseek.com/download) | [查看完整文档](https://flareseek.com/docs/installation) | [联系我们](https://flareseek.com/contact)

---

Made with ❤️ by 类视搜图团队

Copyright © 2023 类视搜图. All rights reserved.

</div>

