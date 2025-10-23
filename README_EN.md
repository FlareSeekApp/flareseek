# FlareSeek - Local AI Image Search Engine

<div align="center">

![FlareSeek Logo](picture/favicon.png)

**Redefining Local Image Search with AI**

[![Downloads](https://img.shields.io/badge/Downloads-10K+-blue)](https://flareseek.com/en/download)
[![Version](https://img.shields.io/badge/Version-v4.0-green)](https://flareseek.com/en/download)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11-blue)](https://flareseek.com/en/docs/installation)
[![License](https://img.shields.io/badge/License-Proprietary-red)](https://flareseek.com/en/license)

[Website](https://flareseek.com/en) • [Documentation](https://flareseek.com/en/docs/installation) • [Download](https://flareseek.com/en/download) • [Blog](https://flareseek.com/en/blog)

English | [简体中文](./README.md)

</div>

---

## 📖 About

[**FlareSeek**](https://flareseek.com/en) is a professional local AI image search software that uses advanced deep learning technology to help you quickly and accurately search for images on your computer. **Runs completely locally, no internet required, privacy protected**.

### 💡 Why Choose FlareSeek?

- 🔍 **Powerful Image Search**: Upload an image and quickly find all similar images
- 🧠 **AI Subject Recognition**: Intelligently identifies multiple subjects in images for separate searches
- 🔒 **Privacy Protection**: All data processed locally, never uploaded
- ⚡ **Lightning Fast**: AI indexing technology, results in seconds
- 🎨 **Professional Accuracy**: 95%+ recognition accuracy in vertical domains like products, clothing, furniture

---

## ✨ Core Features

### 🔍 Image Search - Core Feature

**Image Search** is the core capability of this software, achieving high-precision image similarity matching through AI deep learning technology:

| Feature | Description | Use Cases |
|---------|-------------|-----------|
| **Similar Image Search** | Upload any image to find all similar images | Find matching products, similar design materials, duplicate photos |
| **Subject Recognition Search** | Auto-detect multiple subjects and search separately | Separate tops, pants, shoes from outfit photos for individual searches |
| **Precision Control** | Adjustable similarity threshold for search accuracy | Fuzzy or exact matching |
| **Batch Comparison** | Support simultaneous search with multiple images | Quickly find the most similar results |

**Other Intelligent Search Features:**
- 🧠 **Semantic Search**: Search images using natural language descriptions ("blue sky", "happy children")
- 📝 **Text Search**: OCR recognition of text content in images
- 🔄 **Duplicate Detection**: Intelligently identify and clean duplicate images

### 🎯 Subject Recognition Technology (Core Advantage)

Traditional search tools cannot handle complex backgrounds. FlareSeek's AI subject recognition can:

```
Example Scenario: An Outfit Photo
┌─────────────────────────────────┐
│  👤 Model                         │
│  ┌────┐  ┌────┐  ┌────┐         │
│  │Hat │  │Top │  │Pants│  ← AI auto-detects 4 subjects
│  └────┘  └────┘  └────┘         │
│           ┌────┐                 │
│           │Shoes│                │
│           └────┘                 │
└─────────────────────────────────┘
```

**Performance Comparison:**
- ❌ Subject Recognition OFF: 60% accuracy (severe background interference)
- ✅ Subject Recognition ON: 95% accuracy (precise subject targeting)

### 📁 Library Management

- **Cross-Device Search**: Supports local drives, NAS, network shares
- **Smart Classification**: AI auto-tagging and categorization
- **Batch Operations**: Batch export, move, rename
- **Format Support**: JPG, PNG, BMP, TIFF, RAW, PSD, etc.

---

## 🚀 Quick Start

### System Requirements

| Config | Minimum | Recommended |
|--------|---------|-------------|
| **OS** | Windows 10 64-bit | Windows 11 |
| **CPU** | Intel i3 | Intel i5 or higher |
| **RAM** | 4GB | 16GB |
| **Storage** | 500MB free space | SSD, 1GB+ |
| **GPU** | Integrated | Dedicated, 2GB+ VRAM |

### Installation Steps

1. **Download Software**
   
   Visit [FlareSeek Official Download Page](https://flareseek.com/en/download) to get the latest version

2. **Install & Run**
   - Double-click installer
   - Choose installation path
   - Complete installation

3. **Initial Setup**
   - Add image library folders
   - Wait for AI indexing
   - Start using

### 5-Minute Quick Guide

> 📖 [View First-Time Tutorial](https://flareseek.com/en/docs/first_init)

---

## 💼 Use Cases

### 🎨 Designers
- **Material Management**: Quick retrieval of 15,000+ design assets
- **Inspiration Search**: Find design inspiration through similar images
- **Deduplication**: Clean duplicate materials, save space

### 📷 Photographers
- **Work Classification**: Smart categorization of 30,000+ commercial works
- **Client Delivery**: Quickly find specific shooting scenes
- **Post-Processing**: Batch processing of similar compositions

### 🛍️ E-commerce Operators
- **Product Management**: Search 50,000+ product images in seconds
- **Find Duplicates**: Upload competitor images, find matching inventory
- **Material Reuse**: Quickly locate reusable product images

### 👤 Personal Users
- **Album Management**: Smart organization of family photos
- **Face Search**: Quickly find photos of specific people
- **Memory Retrieval**: Find memories through scene descriptions

---

## 🏗️ Technical Architecture

```
┌─────────────────────────────────────────┐
│           User Interface Layer           │
│  (Image Search | Results | Management)   │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│             AI Engine Layer              │
│  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │ Subject  │  │ Feature  │  │Semantic│ │
│  │Recognition│  │Extraction│  │  NLP   │ │
│  └──────────┘  └──────────┘  └────────┘ │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│          Index Storage Layer             │
│  ┌──────────┐  ┌──────────┐  ┌────────┐ │
│  │  Vector  │  │ Metadata │  │ Cache  │ │
│  │  Index   │  │    DB    │  │ Layer  │ │
│  └──────────┘  └──────────┘  └────────┘ │
└─────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────┐
│          File System Layer               │
│    Local Drive | NAS | Network Share     │
└─────────────────────────────────────────┘
```

### Core Technologies

- **Deep Learning Models**: CNN-based image feature extraction
- **Subject Recognition**: YOLO technology
- **Vector Retrieval**: High-performance vector database with ANN search
- **OCR Recognition**: Transformer-based text recognition
- **Semantic Understanding**: multimodal model

---

## 📊 Performance Metrics

| Metric | Data |
|--------|------|
| **Search Speed** | < 1s (100K images) |
| **Recognition Accuracy** | 95%+ (product images) |
| **Supported Images** | Unlimited (tested with millions) |
| **Memory Usage** | 2-8GB (depends on library size) |
| **Indexing Speed** | 1000 images/min (i5 processor) |

---

## 📚 Documentation

### Getting Started
- 📥 [Download Page](https://flareseek.com/en/download)
- 📚 [Installation Guide](https://flareseek.com/en/docs/installation)
- 🎯 [First-Time Tutorial](https://flareseek.com/en/docs/first_init)
- 🖥️ [Interface Introduction](https://flareseek.com/en/docs/interface-introduction)

### Feature Guides
- 🔍 [Image Search Guide](https://flareseek.com/en/docs/local-image-search)
- 👁️ [Subject Recognition](https://flareseek.com/en/docs/subject-recognition)
- 📁 [Library Management](https://flareseek.com/en/docs/gallery-management)
- 🧠 [Semantic Search](https://flareseek.com/en/docs/semantic-search)
- 📝 [Text Search](https://flareseek.com/en/docs/text-search)

### Industry Applications
- 📷 [Photographer's Guide](https://flareseek.com/blog/posts/2025/photographer-image-search-guide)
- 👗 [Fashion Industry Guide](https://flareseek.com/blog/posts/2025/clothing-image-search-guide)
- 🪑 [Furniture Search Guide](https://flareseek.com/blog/posts/2025/furniture-image-search-guide)
- 💎 [Jewelry Industry Guide](https://flareseek.com/blog/posts/2025/jewelry-image-search-guide)

---

## 🎯 Competitive Advantages

### vs Traditional File Manager

| Feature | File Manager | FlareSeek |
|---------|-------------|-------------|
| **Search Method** | Filename only | Content, semantic, subject |
| **Search Speed** | Slow (traversal) | Fast (AI indexing) |
| **Similar Images** | ❌ Not supported | ✅ High precision |
| **Subject Recognition** | ❌ Not supported | ✅ Multi-subject |
| **Smart Classification** | ❌ Manual | ✅ AI automatic |

### vs Online Image Search (Google Images, etc.)

| Feature | Online Tools | FlareSeek |
|---------|-------------|-------------|
| **Search Scope** | Internet | Local computer image library |
| **Privacy** | ⚠️ Upload required | ✅ Local processing |
| **Offline Use** | ❌ Network required | ✅ Fully offline |
| **Speed** | Network-dependent | Local ultra-fast |
| **Customization** | ❌ Fixed features | ✅ Flexible config |

---

## 🎬 Feature Demonstrations

### Image Search Results Display
![Image Search Demo](picture/illustration-design.png)

### AI Subject Recognition Demo
![Subject Recognition](picture/phone-case.png)

> 💡 More feature demonstrations at [FlareSeek Official Website](https://flareseek.com/en)

---


## ❓ FAQ

<details>
<summary><b>Q: Does it require internet connection?</b></summary>
A: No. All features run completely locally without internet, protecting your privacy.
</details>

<details>
<summary><b>Q: Does it support Mac and Linux?</b></summary>

A: Currently only supports Windows 10/11. Mac and Linux versions are planned.
</details>

<details>
<summary><b>Q: Will my images be uploaded to the cloud?</b></summary>

A: Never. All processing is done locally, and we have no access to your images.
</details>

<details>
<summary><b>Q: How many images can I search?</b></summary>

A: No limit. We've tested with millions of images in our test environment.
</details>

[View More Questions](https://flareseek.com/en/docs/faq)

---

## 🤝 Community & Support

### Get Help
- 📧 **Email Support**: support@flareseek.com
- 💬 **WeChat**: FlareSeek
- 📞 **Online Support**: [FlareSeek Contact Page](https://flareseek.com/en/contact)

### Feedback
- 🐛 [Submit Bug Report](https://flareseek.com/en/feedback)
- 💡 [Submit Feature Request](https://flareseek.com/en/feedback)
- ⭐ Star us if you like it!

### Follow Us
- 🌐 [FlareSeek Official Website](https://flareseek.com/en)
- 📱 [WeChat Official Account](https://flareseek.com/en/contact)
- 📝 [FlareSeek Tech Blog](https://flareseek.com/en/blog)

---

## 📄 License

This software is proprietary software, copyright © FlareSeek Team.

- ❌ No decompilation or reverse engineering
- ❌ No redistribution

See [License Agreement](https://flareseek.com/en/license)

---

## 🎉 Acknowledgments

Thanks to these open source projects:
- [Electron](https://www.electronjs.org/) - Cross-platform desktop framework
- [PyTorch](https://pytorch.org/) - Deep learning framework
- [OpenCV](https://opencv.org/) - Computer vision library
- [FAISS](https://github.com/facebookresearch/faiss) - Vector retrieval engine

---

## 📈 Changelog

### v4.0.0 (2025-01-15)
- ⚡ 50% faster search speed
- 🎨 New UI design
- 🐛 Bug fixes

[View Complete Version Changelog](https://flareseek.com/en/blog/posts/2025/version-changelog)

---

<div align="center">

**Let AI Revolutionize Your Image Management**

[Download Now](https://flareseek.com/en/download) | [Full Documentation](https://flareseek.com/en/docs/installation) | [Contact Us](https://flareseek.com/en/contact)

---

Made with ❤️ by FlareSeek Team

Copyright © 2023 FlareSeek. All rights reserved.

</div>

