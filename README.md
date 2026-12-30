# 🧬 MutaScan

**MutaScan** is a bioinformatics web application built using Python and Streamlit that performs DNA sequence comparison and mutation detection using classical alignment algorithms.

It provides an interactive interface for analyzing genetic variations between reference and sample DNA sequences.

---

## 🚀 Live Demo

👉 https://mutascan-t7qxhcbe2r9oecsdtfgd4g.streamlit.app/

---

## 📌 Key Features

### 🧬 Sequence Analysis
- FASTA file upload support
- DNA sequence validation
- Multi-sequence processing

### 🔬 Mutation Detection
- Needleman–Wunsch global alignment
- Substitution detection
- Insertion detection
- Deletion detection

### 📊 Biological Analytics
- GC content calculation
- Nucleotide composition analysis
- Sequence length comparison

### 🧪 Molecular Biology Tools
- DNA → Protein translation
- Reverse complement generation
- Codon-level reading frame analysis

### 📈 Visualization
- Mutation distribution charts
- GC content comparison graphs
- Alignment visualization

### 📄 Reporting
- Mutation table generation
- CSV export
- PDF report generation

---

## 🧠 Algorithm Used

### Needleman–Wunsch Global Alignment

Scoring system:
- Match: +1
- Mismatch: -1
- Gap: -1

This algorithm aligns two DNA sequences and identifies optimal global similarity.

---

## 🛠️ Tech Stack

- Python 3
- Streamlit
- BioPython
- Pandas
- Plotly
- ReportLab

---

## Run locally

From the repository root, in a fresh Python environment, run

```sh
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

## Check a single substitution

Save each record in its own FASTA file and upload the first as reference and the second as sample.

```text
>reference
ATGCCA
```

```text
>sample
ATGCTA
```

Count from one. The fifth base changes from C to T. Check the alignment and the mutation table against this example before trying longer inputs. Use short sequences for global alignment. A sequence difference alone cannot establish a clinical effect.
