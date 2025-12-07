这是一个为你准备的完整 **项目需求与技术架构文档 (PRD/Technical Spec)**。

该文档采用标准的软件工程格式编写，整合了我们刚才讨论的数据处理流程（ETL）、GIS 空间校准、AI 知识提取以及“人机回环”（Human-in-the-Loop）的交互逻辑。

你可以直接将此文档发送给 **Antigravity**（开发团队/Agent）作为开发蓝图。

-----

# 项目架构文档：三山五园数字人文历史地理系统 (Digital San Shan Wu Yuan)

## 1\. 项目背景与目标 (Project Vision)

本项目旨在将北京“三山五园”（万寿山/颐和园、香山/静宜园、玉泉山/静明园、畅春园、圆明园）的历史文献资料与影像，转化为结构化的数字地理资产。

**核心目标：**
利用 AI 技术处理非结构化数据（PDF 书籍），结合高精度的历史古地图，通过“人机协同”的方式，构建一个连接历史描述与现代地理坐标的可视化系统。

**关键资产 (Assets)：**

1.  **非结构化文本/图像**：多卷本关于三山五园的 PDF 图书（含文字描述、老照片）。
2.  **核心地理底图**：高清历史古地图（Raster Image）。
3.  **领域专家 (Domain Expert)**：拥有本地居住记忆与软件架构背景的用户（负责 Ground Truth 校准）。

-----

## 2\. 总体系统架构 (System Architecture)

系统分为四个层级：**数据源层**、**处理层 (ETL & AI)**、**地理信息层 (GIS)**、**交互应用层 (App)**。

### 2.1 架构图示

```mermaid
graph TD
    A[PDF 数据源] --> B(OCR & 图像提取)
    C[高清古地图] --> D(GIS 地理配准/Georeferencing)
    
    B --> E[LLM 知识提取/NER]
    D --> F[GeoServer/TileServer]
    
    E --> G{数据结构化 JSON}
    G --> H[专家校验工具/Streamlit]
    F --> H
    
    I[现代卫星地图 API] --> H
    
    H -- 人工修正坐标 --> J[(PostGIS 数据库)]
    
    J --> K[最终前端展示页面]
    F --> K
```

-----

## 3\. 核心功能模块 (Core Modules)

### 模块一：地理空间校准 (The Map Warping)

**目标**：将高清古地图与现代坐标系对齐，作为可视化的“中间层”。

  * **输入**：高清历史地图文件 (JPG/PNG)。
  * **工具**：QGIS 或 GDAL。
  * **操作**：选取控制点（Control Points），如玉峰塔、昆明湖堤岸、古桥等，进行地理配准。
  * **输出**：带有空间参考的 GeoTIFF 文件，或切片后的瓦片地图 (Tiles)。

### 模块二：数据原子化与提取 (ETL & Extraction)

**目标**：从 PDF 中解构出可用的图文素材。

  * **OCR 引擎**：推荐使用 **PaddleOCR**（针对中文优化）。
  * **图像提取**：使用 `PyMuPDF` 提取插图，并保留页码索引。
  * **LLM 处理 (Prompt Engineering)**：
      * 对 OCR 后的文本进行实体识别 (NER)。
      * 提取字段：`地点名称`、`始建年代`、`空间方位描述`、`现状`。
      * **难点处理**：LLM 需根据文本描述（如“位于万寿山后山”）生成一个**推测经纬度**（Initial Guess）。

### 模块三：人机回环校准工具 (Human-in-the-Loop Tool)

**目标**：利用用户的本地记忆，修正 AI 推测的坐标。

  * **技术栈**：Python + **Streamlit** (快速构建 MVP)。
  * **界面布局**：
      * **左栏 (Context)**：显示 PDF 原文片段、提取的老照片。
      * **右栏 (Map)**：三层叠加地图（底层卫星图 + 中层半透明古地图 + 顶层数据点）。
  * **交互逻辑**：
    1.  系统高亮一个地点（如“海岳开襟”）。
    2.  地图自动跳转到 AI 推测的位置。
    3.  用户结合古地图图层和记忆，拖拽图标到准确位置。
    4.  点击“确认/Save”，数据写入数据库。

-----

## 4\. 数据结构设计 (Schema Design)

系统核心数据采用 **GeoJSON** 标准扩展，确保兼容性。

```json
{
  "type": "FeatureCollection",
  "features": [
    {
      "type": "Feature",
      "geometry": {
        "type": "Point",
        "coordinates": [116.27345, 39.99212]  // 经专家修正后的坐标
      },
      "properties": {
        "id": "poi_001",
        "name": "玉峰塔",
        "historical_period": "清·乾隆",
        "status": "Existing", // 枚举: Existing, Ruin, Disappeared
        "description": "位于玉泉山主峰，为八角七级仿木构楼阁式石塔...",
        "source_ref": {
          "book_name": "三山五园旧影",
          "page_number": 45,
          "raw_text_snippet": "..."
        },
        "media": [
          {
            "type": "image",
            "url": "/assets/images/yufengta_1920.jpg",
            "caption": "1920年影像"
          }
        ],
        "expert_note": "小时候在山脚下能看到，目前为军事管理区。"
      }
    }
  ]
}
```

-----

## 5\. 开发路线图 (Implementation Roadmap)

### Phase 1: 基础设施 (Infrastructure)

1.  **地图配准**：使用 QGIS 将高清古地图转换为 GeoTIFF，并生成 XYZ Tiles 供前端调用。
2.  **环境搭建**：配置 Python 环境，安装 `streamlit`, `folium` (或 `pydeck`), `pandas`, `paddleocr`。

### Phase 2: 数据预处理 (Data Prep)

1.  编写 Python 脚本，批量读取 PDF。
2.  运行 OCR 提取文本。
3.  运行 LLM 提取 10-20 个样本 POI（兴趣点）作为测试数据，生成初始 JSON。

### Phase 3: MVP 开发 (The Tool)

1.  开发 Streamlit 应用。
2.  实现 `folium` 地图加载：
      * Layer 1: 高德/Google 卫星底图。
      * Layer 2: 叠加 Phase 1 生成的古地图瓦片（设置 Opacity 0.5）。
3.  实现数据点编辑功能：读取 JSON -\> 地图打点 -\> 拖拽 -\> 保存 JSON。

### Phase 4: 知识库扩充

1.  批量处理所有 PDF 资料。
2.  引入向量数据库 (RAG)，允许用户针对某个地点提问（“这里发生过什么历史事件？”）。

-----

## 6\. 给开发者的特别说明 (Notes for Developer)

  * **坐标系问题**：中国地图请注意 **GCJ-02** (火星坐标) 与 **WGS-84** (真实坐标) 的转换。后端存储建议统一使用 WGS-84，前端显示如使用高德底图需转换。
  * **图像配准**：古地图的配准不要求 100% 严丝合缝（因为古人绘画透视不同），重点对齐**山峰**和**水系**骨架。
  * **模块化**：请将 PDF 解析模块与地图展示模块解耦，以便未来更换更先进的 LLM 模型。