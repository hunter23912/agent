# Paper Atlas · 论文阅读与对比工作台

两篇论文都报告了准确率，实验条件真的一样吗？在 Paper Atlas 里选中论文，按数据集、划分方式和实验条件分别找出原文，点击引用页码就能回到 PDF 核对。

默认使用**本地证据模式**，无需 API Key 或额外的向量模型。可以导入文字型 PDF、TXT 和 Markdown，逐篇检索证据。接入兼容工具调用的大模型后，还能生成精读材料和对比报告。

[启动](#启动) · [用两份示例体验](#用两份示例体验) · [检索界面](presentation/search.png) · [项目介绍幻灯片](presentation/Paper_Atlas_项目介绍.pptx)

![Paper Atlas 总览页，展示本地论文库和阅读入口](presentation/overview.png)

## 启动

建议使用 Python 3.12。依赖版本见 [requirements.txt](requirements.txt)。所有命令都从仓库根目录运行。

**Linux / macOS**

```sh
bash start.sh
```

脚本会在需要时创建 `.venv` 并安装依赖。若已有旧环境且缺少新依赖，可运行 `.venv/bin/python -m pip install -r requirements.txt` 更新。

**Windows**

首次运行双击 [install.bat](install.bat) 安装依赖，完成后双击 [start.bat](start.bat)。再次启动时只需运行 `start.bat`。

访问 [127.0.0.1:8501](http://127.0.0.1:8501)，在终端按 Ctrl+C 停止服务。若已激活自己的 Python 环境，也可以手动启动。

```sh
python -m pip install -r requirements.txt
python -m streamlit run app.py --server.address 127.0.0.1 --server.port 8501
```

## 用两份示例体验

仓库自带两份虚构教学文本 [demo_sparse.md](examples/demo_sparse.md) 和 [demo_dense.md](examples/demo_dense.md)。它们用于演示检索，不能作为论文引用。

1. 在 **论文库** 上传这两个文件，点击 **解析并加入论文库**。
2. 切到 **证据检索**，选中两份材料，输入 `实验设置 dataset 关键词匹配 同义改写`，点击 **检索原文证据**。
3. 打开对应页核对。示例 A 用 20 篇合成短文和关键词问题，示例 B 用 40 篇合成短文和同义改写问题。两者的材料规模、问题类型都不同，不能直接由此判断哪种方法更好。
4. 进入 **研究助手 → 论文对比**，选中两份材料和对比维度，生成并下载报告。本地模式按论文列出证据，接入模型后才会生成解释。

## 日常阅读

| 想做什么 | 在哪里操作 |
| --- | --- |
| 问某一篇论文如何设置实验 | 在论文库点「就这篇提问」，或在阅读问答里选择论文范围。追问会沿用相同范围的近期上下文。 |
| 找回原始表格 | 点击证据页码，在「提取文字」和「原始页图」间切换。保存阅读笔记时会记录当前页。 |
| 准备复现 | 在精读工作台选择快速精读、方法拆解、复现清单或自测问答。历史结果可再次打开，也可导出 Markdown。 |
| 对比多篇论文 | 选择 2–6 篇论文和关注维度。每篇独立检索，避免结果都来自同一篇。 |
| 记录阅读进度 | 在研究记录里管理状态、优先级、标签、待办事项、阅读偏好和笔记。模型内容需要手动保存到长期笔记。 |

## 可选的模型连接

在 **设置** 中选择大模型 Agent 模式。先核对服务地址和模型 ID，再填写对应的 API Key，应用设置并测试连接。服务需支持 Chat Completions 和 Function Calling。可通过「查询可用模型」查看该地址的 `/models` 响应。

- 本地 Ollama 的兼容地址可填 `http://localhost:11434/v1`。需要自行启动支持工具调用的模型。
- 可用 `PAPER_AGENT_BASE_URL`、`PAPER_AGENT_MODEL` 和 `PAPER_AGENT_API_KEY` 预设连接。设置 `PAPER_AGENT_MODE=agent` 会更改启动模式。
- 应用模型设置会把地址、模型和密钥写入当前浏览器的站点存储。切回本地模式仍会保留这些设置。共用设备使用后请选择「清除此浏览器的模型配置」。
- 使用远程模型时，相关原文片段、近期对话、问题和匹配到的记忆会发给所选服务。仅在确认材料可以外发时启用。

## 检索和引用如何工作

[按页分块](paper_agent/chunking.py) → [混合检索](paper_agent/retrieval.py) → [工具调用](paper_agent/agent.py) → [引用核对](paper_agent/citations.py)

- 每个片段最多 1,000 字符，优先在段落或句尾切分，相邻片段最多重叠 200 字符。
- BM25 与字符 2–4 gram TF-IDF 分别召回。RRF 融合两路排名，MMR 优先保留内容差异较大的片段。也可单用 BM25 或 TF-IDF。检索依赖词面匹配，遇到跨语言或同义改写时建议补充论文原词。
- Agent 可检索所选论文、读原页、读取笔记、查目录和进行[受限算术计算](paper_agent/calculator.py)。同一论文范围最多带入最近 8 条对话消息，最多召回 8 条相关记忆。
- 「查看分析过程」会展示检索、模型请求、工具结果和引用检查。系统能标出未知引用编号、原文中未找到的数值以及模型复核发现的疑点。重要结论仍应对照原文确认。

## 数据与限制

[本地数据库](paper_agent/store.py) 默认位于 `data/library.sqlite3`，可用 `PAPER_AGENT_DATA` 指定其他目录。停止服务后复制整个数据目录即可备份。启动脚本只监听本机，应用未提供多用户隔离。

- 单文件上限为 30 MB，PDF 最多 600 页。PDF 保留原页码并保存原件和提取文字，旧记录可通过再次上传同一文件补回原件。TXT 和 Markdown 每 4,500 个字符划为一个虚拟页。
- 目前不含扫描件 OCR、图片理解、在线搜论文或 DOI 自动核验。遇到复杂表格和公式请打开原始页图。
- 删除论文会删除原件、提取文字、片段和关联笔记。已有对话和历史报告仍保留生成时的证据摘录。
- 检索索引缓存在当前进程中，最多保留四组，适合个人文献库。

## 开发入口

[app.py](app.py) 组织 Streamlit 页面，[workflows.py](paper_agent/workflows.py) 实现证据检索、精读、对比和阅读计划。激活项目环境后，可运行仓库中的[测试](tests/)。

```sh
python -m unittest discover -s tests -v
```

测试使用模拟模型，无需密钥。实际服务的工具调用能力可在模型设置页检查。
