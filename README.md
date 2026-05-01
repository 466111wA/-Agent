# 🚀 AI Data Analysis & Prediction MVP

一个基于 多 Agent + 机器学习 + 可视化 Dashboard
的智能数据分析与预测系统。\
用户只需上传 CSV
文件，即可自动完成数据分析、建模预测，并生成可视化图表和 AI 分析报告。

## 🧠 项目亮点

-   🤖 多 Agent 协作
-   📊 自动数据分析 + 预测
-   📈 可视化 Dashboard
-   ⚡ 即开即用 MVP

## 🏗️ 技术架构

Frontend (HTML + Chart.js) ↓ FastAPI Backend ↓ ML Model (RandomForest) ↓
OpenAI Agents

## 📂 项目结构

ai_data_mvp_full/ ├── backend/ ├── frontend/ ├── requirements.txt └──
README.md

## 🚀 快速开始

pip install -r requirements.txt

配置 API Key： backend/main.py 中替换 YOUR_OPENAI_API_KEY

启动： cd backend uvicorn main:app --reload

打开 frontend/index.html 即可使用

## 📊 使用流程

1.  上传 CSV
2.  输入目标列
3.  点击分析
4.  查看图表和报告

## ⚠️ 注意事项

-   需要 OpenAI API Key
-   当前为 MVP 示例

## 📜 License

MIT
