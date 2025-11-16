
# 📌 Breast Cancer TCGA–HPA Expression Integration

## 🔹 📌 Introduction

This project integrates RNA sequencing (RNA-seq) data from The Cancer Genome Atlas (TCGA) with protein expression data from the Human Protein Atlas (HPA) for breast cancer samples. It enables researchers to cross-reference gene expression levels with corresponding protein abundance, facilitating deeper insights into breast cancer biology.

## 🔹 📌 Table of Contents

- [Project Structure](#project-structure)
- [Database Schema](#database-schema)
- [Setup](#setup)
- [SQL Usage Examples](#query-a-join-rna-and-protein-data)
- [Full Query Results](#full-query-results)
- [Dependencies](#dependencies)
- [License](#license)



## Project Structure

```text
brca-hpa-integration/
├── brca_tcga.sqlite
├── brca_tcga.db
├── results_table_tata_setup
├── results_review_querries
├── data/
│   ├── clean_data/
│   │   ├── hpa_protein_expression.tsv
│   │   └── tcga_rna_expression.tsv
│   └── raw_data/              # Reference only — raw files not included or used directly
├── scripts/
│   ├── 00_table_creation.txt
│   ├── 01_data_upload.txt
│   ├── 02_preview_tables.txt
│   ├── 03_example_queries.txt
│   ├── 05_Datacleaning_BashScripts.txt
│   └── preprocess.sh
├── visuals/
├── docs/
│   ├── Database_diagram.pdf
│   ├── Diagram_codes.txt

│   
```

## Database Schema

The database consists of four main tables: `tcga_expression`, `hpa_breast`, `genes`, and `samples`. These tables store RNA-seq metrics, protein expression levels, gene metadata, and sample metadata, respectively. For a visual overview, see:
- 📄 `docs/Database_diagram.pdf`
- 📄 `docs/Diagram_codes.txt`
[`Database_diagram`](visuals/Picture00.png)

## Setup

You have two options to get started:

### Option 1: Use Prebuilt SQLite Database

1. Open SQLite:
   ```bash
   sqlite3 brca_tcga.sqlite
   ```
2. Run queries using:
   ```bash
   .read scripts/03_example_queries.txt
   ```

### Option 2: Build Database from Scratch

1. Install SQLite if not already installed.
2. Create tables:
   ```bash
   sqlite3 brca_tcga.sqlite
   .read scripts/00_table_creation.txt
   ```
3. Import data:
   ```bash
   .read scripts/01_data_upload.txt
   ```
4. Preview data:
   ```bash
   .read scripts/02_preview_tables.txt
   ```

## SQL Usage Examples

- **Preview sample data:**

```sql
SELECT * FROM hpa_breast LIMIT 3;
SELECT * FROM tcga_expression LIMIT 3;
```
[`hpa_breast`](visuals/Picture1.png)
[`tcga_expression`](visuals/Picture2.png)

- **Query A**: Join RNA and protein data
```sql
SELECT t.sample_id, t.gene_id, t.gene_name, h.high, h.medium, h.low
FROM tcga_expression AS t
JOIN hpa_breast AS h ON t.gene_id = h.gene_id
LIMIT 5;
```
📄 [`Querry_A`](visuals/Picture6.png)

- **Query B**: Count high TPM genes per sample
```sql
SELECT sample_id, COUNT(*) AS n_genes_tpm_gt_50
FROM tcga_expression
WHERE tpm_unstranded > 50
GROUP BY sample_id
ORDER BY n_genes_tpm_gt_50 DESC;
```

[`Querry_B](visuals/Picture7.png))


- **Query C**: Top genes with high HPA score and mean TPM
```sql
SELECT t.gene_id, t.gene_name, h.high, ROUND(AVG(t.tpm_unstranded), 3) AS avg_tpm
FROM tcga_expression AS t
JOIN hpa_breast AS h ON t.gene_id = h.gene_id
WHERE h.high >= 1
GROUP BY t.gene_id, t.gene_name, h.high
ORDER BY avg_tpm DESC
LIMIT 10;
```

[`Querry_C`](visuals/Picture8.png)


## Full Query Results

For detailed SQL query execution and their outputs (including terminal previews), refer to:

📄 [`results_review_querries.docx`](results_review_querries.docx)

This document includes:
- `.tables` command results
- Table previews (`LIMIT 3`)
- Example queries (A, B, C) with output rows

> You do not need to run these queries manually unless modifying the database — all results are included for reference.


## Dependencies

- SQLite 3+

## License

This project is licensed under the MIT License.
