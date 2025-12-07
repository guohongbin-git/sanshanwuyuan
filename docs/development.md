# 三山五园数字人文系统 - 开发指南

## 开发环境配置

### 1. Python 环境

```bash
# 推荐使用 Python 3.10+
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2. PaddleOCR 安装注意

macOS 用户可能需要额外配置：
```bash
pip install paddlepaddle -i https://mirror.baidu.com/pypi/simple
pip install paddleocr
```

### 3. QGIS（可选）

用于古地图的地理配准，下载地址：https://qgis.org/

---

## 模块开发说明

### ETL 模块 (`src/etl/`)

- `pdf_parser.py`: PDF 文档解析入口
- `ocr_engine.py`: 封装 PaddleOCR，处理中文识别
- `image_extractor.py`: 从 PDF 提取历史图片

### AI 模块 (`src/ai/`)

- `llm_extractor.py`: 调用 LLM 进行知识抽取
- `ner_processor.py`: 命名实体识别（地点、时间、人物）

### GIS 模块 (`src/gis/`)

- `georeferencer.py`: 地图配准工具
- `coord_converter.py`: GCJ-02 与 WGS-84 坐标转换

### App 模块 (`src/app/`)

- `streamlit_app.py`: 人机协同校准工具主应用

---

## 坐标系说明

| 坐标系 | 说明 | 使用场景 |
|--------|------|----------|
| WGS-84 | 国际标准坐标系 | 后端存储、GeoJSON |
| GCJ-02 | 中国"火星坐标" | 高德地图显示 |

转换方法见 `src/gis/coord_converter.py`

---

## Git 工作流

```bash
# 功能开发
git checkout -b feature/xxx
git commit -m "feat: 添加xxx功能"
git push origin feature/xxx

# 提交规范
# feat: 新功能
# fix: 修复bug
# docs: 文档更新
# refactor: 重构
```
