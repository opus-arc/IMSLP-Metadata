# IMSLP Metadata

A dataset of musical works catalogued by IMSLP for AI training and data indexing. It includes work titles, composers, arrangers, and opus or other catalogue numbers.

这是一份用于 AI 训练与数据索引的 IMSLP 作品元数据集，收录作品名称、作曲者、改编者及作品号等目录编号。

The 2026-12-02 snapshot contains **710,903 records** in a UTF-8 CSV with 30 columns. The `record_type` column distinguishes works, arrangements, movements, and other catalogue entries.

[Download the CSV](https://github.com/opus-arc/IMSLP-Metadata/releases/download/2026-12-02/catalog_clean.csv) · [Compressed CSV in this repository](data/catalog_clean.csv.gz)

Each record links to its source page in `source_url`. The CSV adapts catalogue text by IMSLP / Petrucci Music Library contributors under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
