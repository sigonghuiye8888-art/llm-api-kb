# LLM API 知识库

面向大众的大模型 API 开源知识站，按学习逻辑组织：先入门，再核心概念，再进阶工具，最后常见问题与参考资料。纯静态站点，无构建步骤，克隆后直接打开 `index.html` 或部署到任意静态托管即可。

## 内容结构

| 章节 | 内容 |
| --- | --- |
| 首页 | 总体速览、入口卡、更新日志、推荐文章 |
| 入门指南 | Hermes Agent 介绍、安装配置、基本用法、安全边界 |
| 核心概念 | 主线（子任务 A）Chat Template：同样的 message，为何变成不同 token（四模板实验台 + OpenAI vs Anthropic 两种 API 形式对比） |
| 进阶工具 | Structured Outputs 三模式对比与实用技巧 |
| 常见问题 | Prompt 规格化、踩坑清单、折叠 FAQ |
| 参考资料 | OpenAI / Anthropic / Gemini / Hugging Face 官方文档一手链接 |
| 关于 | 站点地图与说明 |

特色功能：站内搜索、音乐播放器、十组电影胶片渐变配色（默认 Nordic Winter，右下角「配色」按钮切换）、每页面包屑与上一篇/下一篇导航。

> 说明：站内交互 demo 为纯前端模拟，token 数为教学估算，不是真实 tokenizer 的输出；模板写法以各官方文档为准。

## 本地运行

```bash
git clone https://github.com/sigonghuiye8888-art/llm-api-kb.git
cd llm-api-kb
# 直接双击 index.html，或起一个静态服务器：
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000
```

## 在线访问与部署

- 云开发静态托管（大陆可直接打开）：https://cloudbase-ai-d8gwa0lm2dac90b7f-1563957628.tcloudbaseapp.com/llm-api/
- GitHub Pages（仓库 Settings → Pages 开启 main 根目录后生效）：https://sigonghuiye8888-art.github.io/llm-api-kb/
- 开源仓库：https://github.com/sigonghuiye8888-art/llm-api-kb

部署方式：把本目录内容推到仓库 `main` 分支根目录；GitHub Pages 在 Settings → Pages 选 `Deploy from a branch`、分支 `main`、目录 `/ (root)`；云开发静态托管上传本目录文件覆盖即可。

## 目录

```
.
├── index.html        # 全站页面（CSS/JS 内联）
├── assets/
│   └── avatar.gif    # 站点头像
├── AGENTS.md         # 项目规格文件（Task / Constraints / Data / Output）
├── PROMPT_LOG.md     # Prompt 迭代日志
└── README.md
```

## 参考

- Hugging Face Transformers — Chat templating: https://huggingface.co/docs/transformers/main/chat_templating.md
- Google Gemini API — Text generation: https://ai.google.dev/gemini-api/docs/text-generation
- 其余官方文档链接见站内「参考资料」页。
