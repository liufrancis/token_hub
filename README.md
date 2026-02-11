# AI Token 中转站 - 智能市场

## 项目简介

AI Token 中转站是一个智能化的 Token 分类管理与分发平台，定位为「AI 能力在线人才市场」。平台将不同来源、不同体系的 Token 按类别归类，类比为不同类型的"智能劳动力"，实现类别化展示、差异化对比、智能匹配与按需分发。

### 核心特点

- **类别化管理**：以「一类Token=一类员工/一类工种」为核心，不单独管理单个Token
- **中美对比**：突出中美Token类别的差异，帮助用户快速选择适配需求的Token
- **智能匹配**：基于自然语言输入，自动推荐最适合的Token类别
- **负载均衡**：Token分发采用负载均衡策略，避免单个Token被频繁调用

## 功能模块

### 1. 首页（类别卡片列表）
- Token类别卡片展示（默认按稳定性排序）
- 按国家/价格筛选
- 关键词搜索
- 智能匹配入口

### 2. 类别详情页
- 完整字段展示
- 擅长/不擅长场景标签
- 推荐搭配模块
- Token获取入口

### 3. 对比页
- 支持选择多个Token类别横向对比
- 表格形式展示核心指标差异
- 智能使用建议

### 4. 用户中心
- 已获取的Token列表
- 使用记录查看

### 5. 后台管理
- 类别管理（新增/编辑/删除）
- Token池维护
- 分发日志查看

## 技术栈

- **前端**：HTML5 + CSS3 + JavaScript（原生）
- **后端**：Python Flask
- **数据库**：SQLite
- **依赖**：Flask、Flask-CORS

## 快速开始

### 环境要求

- Python 3.8+
- pip（Python包管理器）

### 安装步骤

1. **进入后端目录**
```bash
cd token-hub/backend
```

2. **安装依赖**
```bash
pip install -r requirements.txt
```

3. **启动服务**
```bash
python app.py
```

4. **访问应用**

打开浏览器访问：http://localhost:5000

### 首次启动

首次启动时会自动：
- 初始化数据库表结构
- 填充示例数据（6个Token类别、场景标签、搭配推荐等）

## 项目结构

```
token-hub/
├── backend/
│   ├── app.py              # Flask主应用（API服务）
│   ├── database.py         # 数据库模型与初始化
│   ├── requirements.txt    # Python依赖
│   └── token_hub.db        # SQLite数据库（运行后生成）
├── frontend/
│   ├── index.html          # 主页面
│   ├── css/
│   │   └── style.css       # 样式文件
│   └── js/
│       └── app.js          # 前端交互逻辑
└── README.md               # 项目说明文档
```

## API 接口

### Token类别

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /api/categories | 获取类别列表（支持筛选） |
| GET | /api/categories/:id | 获取类别详情 |
| POST | /api/categories | 创建新类别 |
| PUT | /api/categories/:id | 更新类别 |
| DELETE | /api/categories/:id | 删除类别 |

### 智能匹配

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api/match | 智能匹配Token类别 |

### Token分发

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api/distribute | 分发Token |

### 对比功能

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /api/compare?ids=1,2,3 | 对比多个类别 |

### 用户相关

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /api/user/tokens | 获取用户Token |
| GET | /api/user/logs | 获取使用记录 |

### Token池管理

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /api/tokens | 获取Token池列表 |
| POST | /api/tokens | 添加Token |
| DELETE | /api/tokens/:id | 删除Token |
| POST | /api/tokens/:id/toggle | 切换Token状态 |

## 数据库设计

### 主要表结构

1. **token_categories** - Token类别表
   - 基础信息：名称、国家、模型层级
   - 价格信息：价格档位、计价单位、价格区间
   - 质量信息：质量评级、稳定性评分、响应时间、并发容量
   - 特点信息：核心优势、核心劣势

2. **category_scenarios** - 场景关联表
   - 关联类别与擅长/不擅长场景

3. **category_tags** - 标签关联表
   - 能力等级、质量特点、适用规模等

4. **token_pool** - Token池表
   - 存储实际Token及其状态

5. **distribution_logs** - 分发日志表
   - 记录Token分发历史

6. **user_tokens** - 用户Token表
   - 记录用户获取的Token

7. **category_combinations** - 搭配推荐表
   - 存储类别间的推荐搭配关系

## 使用说明

### 智能匹配

在首页的智能匹配输入框中输入需求描述，例如：
- "便宜、量大、批量跑任务" → 推荐中国低价类别
- "高质量推理、复杂逻辑" → 推荐美国顶尖类别
- "国产、中文能力强" → 推荐中国通用类别

### 中美Token对比

1. 进入「对比」页面
2. 选择2个或多个要对比的Token类别
3. 点击「开始对比」
4. 查看横向对比表格和使用建议

### 获取Token

1. 在类别卡片或详情页点击「获取」按钮
2. 系统自动从该类别Token池中选择可用Token
3. 弹窗展示Token详细信息（Key、Value、Endpoint）

## 部署说明

### 开发环境

```bash
python app.py
```

### 生产环境

推荐使用 gunicorn：

```bash
pip install gunicorn
gunicorn -w 4 -b 0.0.0.0:5000 app:app
```

### Docker部署（可选）

```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY backend/ .
RUN pip install -r requirements.txt
EXPOSE 5000
CMD ["python", "app.py"]
```

## 扩展说明

### 添加新的Token类别

1. 进入「后台管理」→「类别管理」
2. 点击「新增类别」
3. 填写完整信息后保存

### 添加Token到池中

1. 进入「后台管理」→「Token池管理」
2. 点击「添加Token」
3. 选择所属类别，填写Token信息

## 注意事项

1. 本项目默认使用单用户模式（user_id: default_user）
2. Token池中的Token为示例数据，实际使用时需替换为真实Token
3. 数据库文件（token_hub.db）首次运行后自动创建

## 许可证

MIT License
