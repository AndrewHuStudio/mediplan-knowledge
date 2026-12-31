# MediPlan 专业知识库

本仓库保存 2026 年 12 月 31 日从旧项目 `z-MediPlanAgent/knowledge` 核对的本地数据与配套代码。文件未加密。可单独克隆，无需下载论文、实验历史或旧项目运行环境。

## 在 Mac 上接入 MediPlan V2

使用有权访问该仓库的 GitHub 账号，准备好 Git LFS 和项目使用的 Python 3.12。在 `thesis-writing/z-mediplanagent-v2` 目录运行以下命令。如果本机已有其他来源的 `workspace/knowledge-source`，请先保留已有目录，另选空目录克隆并在导入时指定该目录。

```bash
git lfs version
git clone --depth 1 https://github.com/AndrewHuStudio/mediplan-knowledge.git workspace/knowledge-source
git -C workspace/knowledge-source lfs pull
(cd workspace/knowledge-source && shasum -a 256 --check --quiet SHA256SUMS)
python3.12 -I -B -X utf8 . knowledge import workspace/knowledge-source
python3.12 -I -B -X utf8 . knowledge status
python3.12 -I -B -X utf8 . knowledge search '单人诊室'
```

先核对文件校验通过，再执行导入。导入成功会将 V2 本机的活动清单切换到这 8 份资料，共 842 页、3,494 个检索片段。旧版知识库与本机运行库分开放置。今后拉取本仓库的新版本，可在 V2 目录执行 `git -C workspace/knowledge-source pull --ff-only`，再从上面的 `lfs pull` 开始核对并重新导入。

## 数据内容

| 目录或文件 | 内容 |
| --- | --- |
| `documents/` | 8 份原始 PDF，包括两本专业书籍和六份标准、规范 |
| `processed/metadata/inventory.json` | 原件版本、页数、加工质量和活动切片位置 |
| `processed/figures/` | 共 6,089 个 PNG 文件，含不同加工批次的原页、图纸与表格裁切 |
| `processed/vision/` | 图文分析结果、回执和批次记录 |
| `processed/chunks/`、`processed/markdown/`、`processed/tables/` | 知识切片、转录和表格 |
| `processed/metadata/cache/` | 原件快照和 38 个解析包 |
| `indexes/retrieval.sqlite3` | 旧版全文索引、2,922 条知识记录、2,957 条 3,072 维文本向量 |
| `SHA256SUMS` | 9,442 个来源文件的逐项校验值 |

Git LFS 保存 PDF、SQLite 数据库和解析压缩包。网页下载的 ZIP 可能只有大文件指针，请用 Git LFS 拉取并检查校验值。下载目录需要约 4.82 GB 之外的 Git 对象和导入空间。

V2 的 `knowledge import` 使用清单、PDF 和对应的 `units.jsonl` 在 `workspace/knowledge/` 建立检索库。当前 V2 使用本地关键词检索。原向量库与全部图片保留在 `workspace/knowledge-source/`，V2 不会自动调用旧版向量检索器。单纯导入无需模型密钥或重新加工。

旧版 README、检索与加工代码按原样保留，其中的路径以旧项目为准。知识数据不含 Python 字节码或 SQLite 临时文件。
