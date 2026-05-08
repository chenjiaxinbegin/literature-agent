# Literature Agent

**科研文献调研与摘要自动化系统**

## 项目简介

Literature Agent 是一个完整的科研文献自动化处理系统，旨在解决科研人员在文献检索、摘要整理和团队信息共享方面的痛点：

- 自动抓取指定关键词的文献（支持 arXiv 等数据源）
- AI 自动生成简明摘要
- 多任务异步处理，提高效率
- 完整前后端可视化展示
- 任务完成自动推送到飞书，保证团队信息同步

系统采用 **多 Agent 协作 + 异步任务队列 + 前后端可视化** 的全栈架构，实现科研文献自动化闭环。

## 核心痛点

1. 文献检索效率低，手动搜索、筛选和阅读耗费大量时间
2. 摘要整理困难，大量文献信息难以快速提炼
3. 团队协作信息不对称，最新文献难以及时共享
4. 任务管理复杂，异步抓取与摘要生成任务状态难以跟踪

## 系统架构

用户输入关键词 → FetchAgent (抓取文献) → 存数据库 (pending) → SummarizeAgent (GPT生成摘要) → 更新数据库 (summarized) → NotifyAgent (飞书通知) → 前端实时显示文献状态与摘要

- FetchAgent：抓取文献并存入数据库
- SummarizeAgent：调用 GPT 生成摘要
- NotifyAgent：任务完成时推送飞书通知
- 异步任务队列：Celery + Redis
- 数据库：PostgreSQL 持久化存储
- 前端：React 实时展示任务状态和文献摘要

## 文件结构

literature-agent/
├─ backend/              # 后端 FastAPI + Celery
├─ frontend/             # 前端 React
├─ docker-compose.yml    # Docker Compose 配置
└─ .env                  # 环境变量配置

## 安装与运行

1. 克隆项目到本地
2. 配置 `.env` 文件（OpenAI Key + 飞书 Webhook）
3. 使用 Docker Compose 启动整个系统：
   ```bash
   docker-compose up --build
   ```
4. 前端访问：http://localhost:3000
5. 后端 API 文档：http://localhost:8000/docs

## 使用说明

1. 前端输入关键词，点击 **开始任务**
2. FetchAgent 自动抓取文献并存入数据库
3. SummarizeAgent 自动生成摘要并更新数据库
4. NotifyAgent 自动发送飞书通知
5. 前端 TaskList 自动刷新，显示论文列表、摘要和状态

## 技术栈

- 前端：React
- 后端：FastAPI
- 异步任务：Celery + Redis
- 数据库：PostgreSQL
- AI 模型：OpenAI GPT-4
- 通知：飞书 Webhook
- 容器化：Docker + Docker Compose
