# 三山五园数字人文历史地理系统
> Digital San Shan Wu Yuan - 连接历史记忆与现代地理的可视化平台

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

## 📖 项目简介

本项目旨在将北京"三山五园"（万寿山/颐和园、香山/静宜园、玉泉山/静明园、畅春园、圆明园）的历史文献资料与影像，转化为结构化的数字地理资产。

**核心特色：**
- 🤖 AI 驱动的历史文献知识提取
- 🗺️ 高精度古地图与现代坐标对齐
- 👥 人机协同校准，结合本地记忆与专业知识
- 📍 历史描述到现代地理坐标的精准映射

## 🏗️ 系统架构

```
┌─────────────────────────────────────────────────────────────┐
│                      交互应用层 (App)                        │
│            Streamlit 人机协同校准工具 / Web展示              │
├─────────────────────────────────────────────────────────────┤
│                     地理信息层 (GIS)                         │
│              古地图配准 / GeoServer / TileServer             │
├─────────────────────────────────────────────────────────────┤
│                    处理层 (ETL & AI)                         │
│           OCR提取 / LLM知识抽取 / 实体识别(NER)              │
├─────────────────────────────────────────────────────────────┤
│                      数据源层 (Data)                         │
│              PDF书籍 / 高清古地图 / 老照片                    │
└─────────────────────────────────────────────────────────────┘
```

## 📁 目录结构

```
sanshanwuyuan/
├── README.md                 # 项目说明文档
├── design.md                 # 详细设计文档
├── requirements.txt          # Python依赖
│
├── books/                    # 原始资料（PDF书籍、古地图）
│   ├── *.pdf                 # 历史文献PDF
│   └── *.tif                 # 高清古地图
│
├── src/                      # 源代码
│   ├── etl/                  # 数据提取模块
│   │   ├── pdf_parser.py     # PDF解析器
│   │   ├── ocr_engine.py     # OCR引擎封装
│   │   └── image_extractor.py # 图像提取
│   │
│   ├── ai/                   # AI处理模块
│   │   ├── llm_extractor.py  # LLM知识提取
│   │   └── ner_processor.py  # 实体识别
│   │
│   ├── gis/                  # 地理信息模块
│   │   ├── georeferencer.py  # 地图配准
│   │   └── coord_converter.py # 坐标转换(GCJ-02/WGS-84)
│   │
│   └── app/                  # 应用模块
│       └── streamlit_app.py  # 人机协同校准工具
│
├── data/                     # 处理后的数据
│   ├── extracted_text/       # OCR提取的文本
│   ├── extracted_images/     # 提取的历史图片
│   ├── poi/                  # 兴趣点数据(GeoJSON)
│   └── tiles/                # 地图瓦片
│
├── assets/                   # 静态资源
│   └── images/               # 处理后的展示图片
│
└── docs/                     # 文档
    └── development.md        # 开发指南
```

## 🚀 快速开始

### 环境要求
- Python 3.10+
- QGIS（用于地图配准，可选）

### 安装依赖

```bash
# 创建虚拟环境
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# 安装依赖
pip install -r requirements.txt
```

### 运行应用

```bash
# 启动人机协同校准工具
streamlit run src/app/streamlit_app.py
```

## 📊 数据格式

系统采用 **GeoJSON** 标准存储兴趣点数据：

```json
{
  "type": "Feature",
  "geometry": {
    "type": "Point",
    "coordinates": [116.27345, 39.99212]
  },
  "properties": {
    "name": "玉峰塔",
    "historical_period": "清·乾隆",
    "status": "Existing",
    "description": "位于玉泉山主峰...",
    "source_ref": {
      "book_name": "三山五园旧影",
      "page_number": 45
    }
  }
}
```

## 🛠️ 开发路线

- [x] Phase 0: 项目初始化
- [ ] Phase 1: 基础设施（地图配准、环境搭建）
- [ ] Phase 2: 数据预处理（OCR、LLM提取）
- [ ] Phase 3: MVP开发（Streamlit工具）
- [ ] Phase 4: 知识库扩充（RAG问答）

## 📝 注意事项

- **坐标系**：后端存储使用 WGS-84，前端如使用高德底图需转换为 GCJ-02
- **古地图配准**：重点对齐山峰和水系骨架，不要求100%严丝合缝
- **模块化**：PDF解析与地图展示模块解耦，便于未来升级

## 📜 许可证

MIT License

---

*三山五园 - 重拾历史记忆，绘制时空地图*
