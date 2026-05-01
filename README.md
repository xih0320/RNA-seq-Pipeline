# RNA-seq Upstream Processing Pipeline

A reproducible RNA-seq data processing pipeline covering raw data acquisition, quality control, and transcript quantification.

## Dataset
- **Sample:** GSM1375986 — Normal lung tissue (Homo sapiens)
- **Accession:** SRR1265495
- **Source:** NCBI Sequence Read Archive (SRA)
- **Total reads:** 21.6M | **Total bases:** 3.9 Gbp

## Pipeline
### 1. Data Acquisition
```bash
prefetch SRR1265495
fasterq-dump SRR1265495
```

### 2. Quality Control (FastQC)
```bash
fastqc SRR1265495.fastq
```
Key findings: Phred33 encoding, 0 poor-quality reads, GC content 46%


### 3. Transcript Quantification (Salmon)
```bash
salmon quant \
  -i salmon_index \
  -l A \
  -r SRR1265495.fastq \
  -p 4 \
  --validateMappings \
  -o salmon_output
```
- Reference: Human transcriptome (Ensembl, hg38)
- Tool: Salmon v1.10.3
- Mapping rate: 18.97%

## Results
- `results/SRR1265495_fastqc.html` — FastQC quality report
- `results/quant.sf` — Salmon quantification output (251,955 transcripts)

## Tools
- SRA Toolkit
- FastQC v0.12.1
- Salmon v1.10.3
