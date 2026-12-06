# freshfreq

[English](README.md) | [简体中文](README.zh-CN.md)

`freshfreq` is a reproducible, source-aware pipeline for building and querying modern English
word-frequency datasets.

It keeps corpus domains and time periods separate instead of mixing Wikipedia, web, news, and
spoken language into a single unexplained score. The current release implements an end-to-end
English Wikipedia pipeline.

## Features

- Discover completed English Wikipedia snapshots.
- Plan and download selected multistream dump parts.
- Resume interrupted downloads and verify file size and SHA-1.
- Stream `.xml.bz2` files without loading an entire dump into memory.
- Extract multiple dump parts concurrently and write a batch manifest.
- Keep main-namespace articles and filter redirects, non-articles, and short pages.
- Remove MediaWiki formatting, image links, and category links.
- Write one cleaned document per line in a gzip-compressed corpus.
- Count unigram, bigram, and trigram occurrences and cross-document frequency.
- Merge bounded in-memory chunks into a temporary SQLite database for large corpora.
- Calculate frequency per million tokens and Zipf frequency.
- Produce a versioned JSON metadata sidecar for every frequency CSV.
- Query a word or phrase in text or JSON format.

## Requirements

- Python 3.11 or later
- [`uv`](https://docs.astral.sh/uv/)
- Enough disk space for the selected Wikimedia dump parts and extracted text

## Installation

```bash
uv sync --locked
uv run freshfreq --help
```

Run the quality checks:

```bash
uv run pytest
uv run ruff check .
```

## Wikipedia workflow

To check the CLI and output format locally, start with the [custom corpus example](#count-a-custom-corpus).
For a Wikipedia build, a dry run fetches snapshot metadata without downloading dump parts or writing
build files.

### One-command reproducible build

The `build` action connects snapshot discovery, verified downloads, parallel extraction,
disk-backed counting, metadata, and a build manifest:

```bash
uv run freshfreq wikipedia build \
  --snapshot 20260701 \
  --parts all \
  --connections 4 \
  --workers 4 \
  --data-dir data
```

Preview the selected parts, download size, heuristic extracted size, peak disk estimate, and
release path without writing files:

```bash
uv run freshfreq wikipedia build \
  --snapshot 20260701 \
  --parts all \
  --dry-run
```

The build is resumable at file boundaries. Verified downloads, atomically completed extraction
outputs, and a frequency CSV with its metadata sidecar are reused. Re-running the same command
continues from the first incomplete stage. The release directory contains a
`*.build-manifest.json` whose `stage` moves through downloading, extracting, counting, and
complete.

By default, the resulting paths are:

```text
data/raw/wikipedia/<snapshot>/
data/processed/wikipedia-<snapshot>/
data/releases/wikipedia-<snapshot>-frequency.csv
data/releases/wikipedia-<snapshot>-frequency.build-manifest.json
```

The extracted-size and peak-disk figures are planning estimates, not quotas. Keep additional
free space because compression ratios and the number of distinct n-grams vary by snapshot and
configuration.

The default release CSV is named by snapshot. Use a distinct `--output` to keep results for different
part selections or `--max-ngram` values. The extraction phase reuses existing part files, so use a
separate `--data-dir` if you change `--min-chars` and need to extract the same snapshot again.

### Low-disk streaming build

Streaming mode parses one verified dump part directly into a persistent SQLite counter. It does
not create the extracted `.txt.gz` corpus. With `--delete-raw`, each raw part is deleted only
after its database transaction and checkpoint commit:

```bash
uv run freshfreq wikipedia build \
  --snapshot 20260701 \
  --parts all \
  --connections 4 \
  --streaming \
  --delete-raw \
  --max-ngram 1
```

The persistent database is stored at
`data/work/wikipedia-<snapshot>-counts.sqlite3`. A completed part is recorded in the same
transaction as its counts. If parsing fails or the process is interrupted, the transaction rolls
back, the raw file remains, and the part is retried without double counting. Re-running a build
skips checkpoints whose filename and SHA-1 still match.

The counter rejects an existing database when `--max-ngram` or `--min-chars` differs from the
stored configuration. Use a separate `--work-dir` to keep both builds resumable.

The streaming dry-run shows a separate disk heuristic:

```bash
uv run freshfreq wikipedia build \
  --snapshot 20260701 \
  --parts all \
  --streaming \
  --delete-raw \
  --dry-run
```

Use unigram mode for a full snapshot on limited storage. Bigram and trigram databases can be many
times larger. Streaming saves disk, but removing raw and extracted corpora means a tokenizer or
cleaning-rule change requires downloading the dump again.

### 1. Plan a download

This resolves the latest completed snapshot and prints the selected files without downloading
them:

```bash
uv run freshfreq wikipedia plan --snapshot latest --parts 1
```

Use an explicit snapshot for a reproducible build:

```bash
uv run freshfreq wikipedia plan --snapshot 20260701 --parts 1
```

### 2. Download dump parts

```bash
uv run freshfreq wikipedia download \
  --snapshot 20260701 \
  --parts 1 \
  --connections 4
```

Each file is split into up to eight byte ranges. The default is four concurrent connections per file.
Retryable network failures, rate limits and selected server errors are retried per range, with up to
12 attempts. Partial ranges are retained for a later resume. Completed files are checked against
the size and SHA-1 published by Wikimedia.

Downloads are stored under:

```text
data/raw/wikipedia/<snapshot>/
```

The directory also contains `manifest.json` with the source URL, size, checksum, and snapshot.

### 3. Extract clean article text

```bash
uv run freshfreq wikipedia extract \
  --input data/raw/wikipedia/20260701/enwiki-20260701-pages-articles-multistream1.xml-p1p41242.bz2 \
  --output data/processed/wikipedia-20260701-part1.txt.gz
```

The output is UTF-8 text compressed with gzip. Each physical line represents one independent
Wikipedia article, allowing document frequency to be calculated correctly.

For multiple dump parts, pass all inputs and use an output directory. `--workers` controls how
many parts are extracted concurrently:

```bash
uv run freshfreq wikipedia extract \
  --input data/raw/wikipedia/20260701/*.xml*.bz2 \
  --output data/processed/wikipedia-20260701 \
  --workers 4
```

Each dump part produces a separate `.txt.gz` corpus. The output directory also contains
`extraction-manifest.json` with per-part and total extraction counters.

### 4. Build a frequency dataset

```bash
uv run freshfreq count \
  data/processed/wikipedia-20260701-part1.txt.gz \
  --output data/processed/wikipedia-20260701-part1-frequency.csv \
  --source wikipedia \
  --snapshot 20260701
```

Counting is disk-backed by default. Documents are processed in batches of 5,000 and merged into
a temporary SQLite database before the final CSV is streamed. Change the memory/disk tradeoff or
place temporary files on a larger volume when necessary:

```bash
uv run freshfreq count corpus.txt.gz \
  --output data/processed/frequency.csv \
  --chunk-documents 2000 \
  --work-dir data/work
```

A smaller chunk uses less peak memory but performs more database merges. Temporary counting data
is deleted after a successful or failed run; only the final CSV and metadata sidecar remain.

This produces two files:

```text
wikipedia-20260701-part1-frequency.csv
wikipedia-20260701-part1-frequency.csv.metadata.json
```

CSV columns:

```text
term,occurrence_count,document_frequency,frequency_per_million,zipf_frequency
```

The metadata sidecar records the source, snapshot, generation time, document count, token count,
term count, n-gram configuration, counting backend, frequency unit, and Zipf definition.

To build one global dataset from all extracted parts, provide multiple input files. They are
processed as one logical corpus and merged through the same disk-backed counter:

```bash
uv run freshfreq count \
  data/processed/wikipedia-20260701/*.txt.gz \
  --output data/releases/wikipedia-20260701-frequency.csv \
  --source wikipedia \
  --snapshot 20260701 \
  --work-dir data/work
```

The metadata sidecar records the ordered input list and input count, in addition to aggregate
document and token totals.

### 5. Query a word

```bash
uv run freshfreq lookup actually \
  --dataset data/processed/wikipedia-20260701-part1-frequency.csv
```

Machine-readable output:

```bash
uv run freshfreq lookup actually \
  --dataset data/processed/wikipedia-20260701-part1-frequency.csv \
  --json
```

### Count and query phrases

Unigram counting remains the default. Use `--max-ngram 2` for words and bigrams, or
`--max-ngram 3` to also include trigrams:

```bash
uv run freshfreq count examples/sample.txt \
  --output data/processed/sample-ngrams.csv \
  --source custom \
  --max-ngram 3

uv run freshfreq lookup "trade and craft" \
  --dataset data/processed/sample-ngrams.csv
```

N-grams are contiguous normalized tokens within one document. Phrase frequency uses the total
corpus token count as its denominator, so word and phrase Zipf values remain comparable. The
selected maximum n-gram size is recorded in the metadata sidecar.

## Count a custom corpus

Input must be UTF-8 text with one document per line:

```bash
uv run freshfreq count examples/sample.txt \
  --output data/processed/sample-frequency.csv \
  --source custom
```

## Metrics

`occurrence_count` is the number of times a surface form occurs. `document_frequency` is the
number of independent documents containing it at least once.

Frequency per million tokens is:

```text
occurrence_count / total_token_count * 1,000,000
```

Zipf frequency is:

```text
log10(occurrences per billion tokens)
```

A Zipf difference of `1.0` represents an approximate tenfold difference in frequency.

## Current limitations

- Only English surface forms are counted; inflections are not merged into lemmas.
- N-grams are limited to contiguous phrases of at most three tokens.
- Counting bigrams and trigrams requires substantially more memory and output space.
- Disk-backed counting is bounded by each chunk, but the temporary SQLite database still needs
  enough disk space for all distinct terms.
- Wikipedia represents encyclopedic written English, not everyday spoken English.
- One dump part is a sample of a snapshot, not the complete English Wikipedia.
- A complete snapshot requires substantial download, extracted-corpus, temporary database, and
  release storage.
- Resume currently happens at file and pipeline-stage boundaries; an interrupted extraction part
  is restarted rather than resumed within the compressed XML stream.
- Streaming checkpoints are per dump part; work inside the currently active part is rolled back
  and restarted after interruption.
- Additional domains must be counted independently before a defensible combined score is built.

## Project structure

```text
configs/          Dataset and release configurations
data/raw/         Downloaded source corpora; ignored by Git
data/processed/   Extracted corpora and statistics; ignored by Git
data/releases/    Publishable release artifacts; ignored by Git
data/work/        Persistent streaming databases and temporary counts; ignored by Git
examples/         Small local examples
src/freshfreq/    CLI, source adapters, extraction, tokenization, and statistics
tests/            Automated tests
```

## Data and licensing

The project code and generated data are separate licensing concerns. Before publishing a dataset,
review every upstream source's attribution, redistribution, and derived-statistics terms. Raw
corpora and generated artifacts are intentionally excluded from Git.

Do not describe a Wikipedia-only result as general or spoken-English frequency. Always expose the
source, snapshot, corpus size, and methodology with the result.
