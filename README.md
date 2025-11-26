# RAG Tutorial

这是一个关于RAG（检索增强生成）的教程，涵盖以下主要步骤：
1. 文档分块
2. 嵌入生成
3. 向量数据库存储
4. 带重排序的相似度搜索
5. 语言模型集成

## 安装
确保安装uv工具：
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```
然后同步项目依赖：
```bash
uv sync
```
设置环境变量：
```bash
cp .env.example .env
```
编辑`.env`文件，添加你的OpenAI API密钥，BASE_URL和模型名称。