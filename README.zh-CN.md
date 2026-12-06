# freshfreq

[English](README.md) | [简体中文](README.zh-CN.md)

`freshfreq` 是一个可复现、保留数据来源信息的现代英语词频构建与查询工具。

项目不会把 Wikipedia、网页、新闻和口语直接混合成一个无法解释的分数，而是分别保存
语料领域和时间范围。当前版本已经实现英文 Wikipedia 的端到端处理流程。

## 功能

- 发现已经完成的英文 Wikipedia 快照；
- 规划并下载指定数量的 multistream 分块；
- 支持断点续传，并校验文件大小和 SHA-1；
- 流式读取 `.xml.bz2`，不需要把整个 dump 装入内存；
- 支持并行提取多个 dump 分块，并生成批次 manifest；
- 只保留主命名空间文章，过滤重定向、非正文和过短页面；
- 清除 MediaWiki 格式、图片链接和分类链接；
- 输出 gzip 压缩语料，每行一篇独立文章；
- 统计 unigram、bigram、trigram 的出现次数和跨文档覆盖数；
- 将有上限的内存分片归并到临时 SQLite，以支持大型语料；
- 计算每百万 token 频率和 Zipf 词频；
- 为每份词频 CSV 生成版本化 JSON 元数据；
- 以文本或 JSON 格式查询单词或短语。

## 环境要求

- Python 3.11 或更高版本；
- [`uv`](https://docs.astral.sh/uv/)；
- 足够存放 Wikipedia 分块和提取文本的磁盘空间。

## 安装

```bash
uv sync --locked
uv run freshfreq --help
```

运行质量检查：

```bash
uv run pytest
uv run ruff check .
```

## Wikipedia 完整流程

本地试跑可先用仓库自带的小样本验证命令和输出格式。Wikipedia 构建的 `--dry-run` 会查询
快照元数据，跳过分块下载与构建文件写入。 [自定义语料示例](#统计自定义语料)

### 一条命令完成可复现构建

`build` 会串联快照发现、校验下载、并行提取、磁盘统计、元数据以及构建 manifest：

```bash
uv run freshfreq wikipedia build \
  --snapshot 20260701 \
  --parts all \
  --connections 4 \
  --workers 4 \
  --data-dir data
```

在不写入文件的情况下，预览所选分块、下载大小、提取大小估算、峰值磁盘估算和发布路径：

```bash
uv run freshfreq wikipedia build \
  --snapshot 20260701 \
  --parts all \
  --dry-run
```

构建支持文件边界级别的恢复。已经验证的下载文件、原子完成的提取文件，以及同时具有元数据
sidecar 的词频 CSV 会被复用。重新执行同一命令时，会从第一个未完成阶段继续。发布目录中的
`*.build-manifest.json` 会依次记录 downloading、extracting、counting 和 complete 状态。

默认生成路径为：

```text
data/raw/wikipedia/<snapshot>/
data/processed/wikipedia-<snapshot>/
data/releases/wikipedia-<snapshot>-frequency.csv
data/releases/wikipedia-<snapshot>-frequency.build-manifest.json
```

提取大小和峰值磁盘数字只是规划估算，不是硬性上限。不同快照和 n-gram 配置的压缩率、
不同词条数量会变化，因此应保留额外可用空间。

默认发布 CSV 按快照命名。需要保留不同分块范围或 `--max-ngram` 的结果时，分别指定
`--output`。提取阶段会复用已有分块文件。修改 `--min-chars` 后要重新提取同一快照时，
使用单独的 `--data-dir`。

### 低磁盘流式构建

流式模式会把每个已校验 dump 分块直接解析并累计到持久化 SQLite，不生成提取后的
`.txt.gz` 语料。使用 `--delete-raw` 时，只有数据库事务和 checkpoint 提交成功后，才会
删除对应原始分块：

```bash
uv run freshfreq wikipedia build \
  --snapshot 20260701 \
  --parts all \
  --connections 4 \
  --streaming \
  --delete-raw \
  --max-ngram 1
```

持久化数据库位于 `data/work/wikipedia-<snapshot>-counts.sqlite3`。分块完成记录和词频累计
处于同一个事务中。如果解析失败或进程中断，事务会回滚、原始文件会保留，重新运行时不会
重复累计。再次构建时，文件名和 SHA-1 仍然匹配的 checkpoint 会被跳过。

流式 dry-run 会显示独立的磁盘估算：

```bash
uv run freshfreq wikipedia build \
  --snapshot 20260701 \
  --parts all \
  --streaming \
  --delete-raw \
  --dry-run
```

磁盘有限时，完整快照应使用 unigram。bigram 和 trigram 数据库可能大出数倍。流式模式
节省空间，但删除原始和提取语料后，如果以后修改分词或清洗规则，就需要重新下载 dump。

流式统计会拒绝 `--max-ngram` 或 `--min-chars` 不同的既有数据库。使用单独的
`--work-dir`，两组配置都能保持续跑。

### 1. 查看下载计划

解析最新完成的快照并显示文件，但不执行下载：

```bash
uv run freshfreq wikipedia plan --snapshot latest --parts 1
```

为了保证构建可复现，正式构建应指定快照：

```bash
uv run freshfreq wikipedia plan --snapshot 20260701 --parts 1
```

### 2. 下载分块

```bash
uv run freshfreq wikipedia download \
  --snapshot 20260701 \
  --parts 1 \
  --connections 4
```

每个文件最多划分为八个字节区间，默认每个文件并行四条连接。可恢复的网络故障、限流和
部分服务端错误按区间重试，每段最多尝试 12 次。未完成的分段会保留，后续运行可以
继续下载。完成后会使用 Wikimedia 公布的文件大小和 SHA-1 进行校验。

文件保存在：

```text
data/raw/wikipedia/<snapshot>/
```

目录中的 `manifest.json` 记录来源 URL、大小、校验值和快照。

### 3. 提取和清洗文章正文

```bash
uv run freshfreq wikipedia extract \
  --input data/raw/wikipedia/20260701/enwiki-20260701-pages-articles-multistream1.xml-p1p41242.bz2 \
  --output data/processed/wikipedia-20260701-part1.txt.gz
```

输出是 gzip 压缩的 UTF-8 文本，每一物理行代表一篇独立 Wikipedia 文章，从而可以正确
计算文档覆盖数。

处理多个 dump 分块时，可以一次传入所有文件，并将 `--output` 指向输出目录。
`--workers` 控制同时提取的分块数量：

```bash
uv run freshfreq wikipedia extract \
  --input data/raw/wikipedia/20260701/*.xml*.bz2 \
  --output data/processed/wikipedia-20260701 \
  --workers 4
```

每个 dump 分块会生成一份独立的 `.txt.gz` 语料。输出目录还会生成
`extraction-manifest.json`，记录每个分块及全部分块的提取计数。

### 4. 构建词频数据集

```bash
uv run freshfreq count \
  data/processed/wikipedia-20260701-part1.txt.gz \
  --output data/processed/wikipedia-20260701-part1-frequency.csv \
  --source wikipedia \
  --snapshot 20260701
```

统计默认使用磁盘后端。程序每次在内存处理 5,000 篇文档，然后归并到临时 SQLite，最后
流式导出 CSV。需要调整内存与磁盘的取舍，或把临时文件放到空间更大的磁盘时，可以使用：

```bash
uv run freshfreq count corpus.txt.gz \
  --output data/processed/frequency.csv \
  --chunk-documents 2000 \
  --work-dir data/work
```

分片越小，峰值内存越低，但数据库归并次数越多。运行成功或失败后都会删除临时统计数据，
最终只保留 CSV 和元数据文件。

该命令生成两个文件：

```text
wikipedia-20260701-part1-frequency.csv
wikipedia-20260701-part1-frequency.csv.metadata.json
```

CSV 字段：

```text
term,occurrence_count,document_frequency,frequency_per_million,zipf_frequency
```

元数据文件记录来源、快照、生成时间、文档数、token 数、词条数、n-gram 配置、统计后端、
频率单位和 Zipf 定义。

构建完整快照的全局数据集时，可以传入所有已提取文件。它们会被视为一个逻辑语料库，
并通过相同的磁盘统计后端完成全局归并：

```bash
uv run freshfreq count \
  data/processed/wikipedia-20260701/*.txt.gz \
  --output data/releases/wikipedia-20260701-frequency.csv \
  --source wikipedia \
  --snapshot 20260701 \
  --work-dir data/work
```

元数据除了保存汇总文档数和 token 数，还会记录有序输入文件列表和输入文件数量。

### 5. 查询单词

```bash
uv run freshfreq lookup actually \
  --dataset data/processed/wikipedia-20260701-part1-frequency.csv
```

机器可读的 JSON 输出：

```bash
uv run freshfreq lookup actually \
  --dataset data/processed/wikipedia-20260701-part1-frequency.csv \
  --json
```

### 统计和查询短语

默认仍然只统计 unigram。使用 `--max-ngram 2` 同时统计单词与二元短语；使用
`--max-ngram 3` 还会加入三元短语：

```bash
uv run freshfreq count examples/sample.txt \
  --output data/processed/sample-ngrams.csv \
  --source custom \
  --max-ngram 3

uv run freshfreq lookup "trade and craft" \
  --dataset data/processed/sample-ngrams.csv
```

n-gram 是同一篇文档内连续出现并经过归一化的 token。短语频率仍以整个语料的 token 总数
作为分母，因此单词和短语的 Zipf 值可以横向比较。所选最大 n-gram 长度会写入元数据文件。

## 统计自定义语料

输入必须是 UTF-8 文本，每行代表一篇独立文档：

```bash
uv run freshfreq count examples/sample.txt \
  --output data/processed/sample-frequency.csv \
  --source custom
```

## 指标说明

`occurrence_count` 是表面词形的总出现次数；`document_frequency` 是至少包含一次该词的独立
文档数量。

每百万 token 频率：

```text
occurrence_count / total_token_count * 1,000,000
```

Zipf 词频：

```text
log10（每十亿 token 的预计出现次数）
```

Zipf 相差 `1.0`，代表频率大约相差十倍。

## 当前限制

- 当前只统计英文表面词形，不会把不同变形合并为 lemma；
- n-gram 目前仅支持最多三个 token 的连续短语；
- bigram 和 trigram 会显著增加内存与输出空间需求；
- 磁盘统计的内存受单个分片限制，但临时 SQLite 仍需足够空间保存所有不同词条；
- Wikipedia 代表百科书面英语，不代表日常口语；
- 一个 dump 分块只是某次快照的样本，不是完整英文 Wikipedia；
- 完整快照需要充足的下载空间、提取语料空间、临时数据库空间和发布文件空间；
- 当前恢复粒度是文件和流水线阶段；如果单个提取任务中断，该压缩 XML 分块会重新提取，
  不会从文件内部继续；
- 流式 checkpoint 以 dump 分块为单位；中断时，当前分块内尚未提交的工作会回滚并重做；
- 在生成可信综合分数前，其他领域必须独立统计并保留来源结果。

## 项目结构

```text
configs/          数据集和发布配置
data/raw/         下载的原始语料，不提交 Git
data/processed/   提取语料和统计结果，不提交 Git
data/releases/    可发布的数据产物，不提交 Git
data/work/        持久化流式数据库和临时统计，不提交 Git
examples/         本地微型示例
src/freshfreq/    CLI、数据源、提取、分词和统计实现
tests/            自动化测试
```

## 数据与许可证

项目代码和生成数据是两个不同的许可证问题。发布数据集之前，必须逐一核对上游来源的署名、
再分发和派生统计条款。原始语料和生成产物默认排除在 Git 之外。

不能把 Wikipedia 单一来源的结果描述为通用英语或口语词频。对外提供结果时应同时公开来源、
快照、语料规模和统计方法。
