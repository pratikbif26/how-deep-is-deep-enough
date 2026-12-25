<p align="center"><img src="docs/img/banner.png" alt="how-deep-is-deep-enough" width="100%"></p>

<h1 align="center">🧫 How Deep Is Deep Enough?</h1>
<p align="center"><b>A Snakemake workflow that subsamples a metagenome from 10% to 100% and measures what sequencing depth does to taxonomic profiles.</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Snakemake-workflow-39a275?logo=snakemake&logoColor=white" alt="Snakemake">
  <img src="https://img.shields.io/badge/Kraken2-%2B%20Bracken-orange" alt="Kraken2 + Bracken">
  <img src="https://img.shields.io/badge/Python-pandas%20%7C%20seaborn-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/sample-SRR1805151-blueviolet" alt="Sample">
  <img src="https://img.shields.io/badge/depths-6-yellow" alt="Depths">
</p>

> **Finding:** on one human stool sample, dominant taxa such as *Bacteroides vulgatus* are well represented at 25% depth (Spearman ρ > 0.9), while rare-species discovery keeps climbing with depth.

---

## 📌 Overview

How much sequencing is "enough"? This workflow subsamples a paired-end metagenome to several depths, classifies each subsample, and compares the resulting community profiles to quantify how sequencing effort changes species detection and abundance stability.

### 🔬 Questions it asks

| Question | Measured by |
|---|---|
| **Diversity:** how does depth change species richness? | Rarefaction curve |
| **Stability:** at what depth do dominant species stabilize? | Correlation across depths, stacked bars |
| **Efficiency:** where do rare species stop being found? | Top-species heatmap, abundance table |

## 🛠 Tools

| Step | Tool |
|---|---|
| Workflow | Snakemake |
| Subsampling | seqtk (seed 111) |
| QC | fastp |
| Classification | Kraken2 (standard-8 database) |
| Abundance estimation | Bracken (species level) |
| Analysis and plots | Python: pandas, matplotlib, seaborn |
| Environment | Conda / Mamba |

## 🚀 Pipeline

```mermaid
flowchart LR
    A[Paired FASTQ] --> B[seqtk subsample<br/>10 / 25 / 50 / 75 / 90 / 100 %]
    B --> C[fastp QC]
    C --> D[Kraken2]
    D --> E[Bracken]
    E --> F[aggregate.py<br/>master abundance table]
    F --> G[plots<br/>rarefaction, correlation,<br/>stacked bar, heatmap]
```

Fan-out per depth, fan-in to one abundance matrix (`master_abundance_table.tsv`, one row per species, one column per depth).

## 📈 Results

| Rarefaction | Depth correlation |
|---|---|
| <img src="docs/img/rarefaction.png" alt="Rarefaction curves"> | <img src="docs/img/correlation.png" alt="Correlation across depths"> |

| Taxonomic composition | Top species |
|---|---|
| <img src="docs/img/taxonomic_stacked_bar.png" alt="Stacked bar by depth"> | <img src="docs/img/top_species_heatmap.png" alt="Top species heatmap"> |

<p align="center"><img src="docs/img/analysis_summary.png" alt="Analysis summary" width="90%"></p>

## 🧬 Biological insight

Using sample SRR1805151 (human stool), dominant taxa such as *Bacteroides vulgatus* are accurately represented at just 25% depth (Spearman ρ > 0.9). Rare-species discovery stays sensitive to sequencing saturation. Core community profiling can use shallower sequencing; pathogen discovery needs deep sequencing.

## ⚠️ Scope

- One sample, one subsampling seed. Results show the pattern for this sample, not a general rule.
- Not tested on other samples or on another system.

## 📁 Repository layout

```text
.
├── Snakefile                    # workflow
├── config.yaml                  # samples, depth fractions, database path, seed
├── scripts/
│   ├── aggregate.py             # merge Bracken outputs into one table
│   ├── plot.py                  # rarefaction and correlation plots
│   ├── stacked_bar.py           # taxonomic composition across depths
│   └── top_species.py           # top-species heatmap
├── master_abundance_table.tsv   # species x depth read counts
├── fastp.json                   # example QC report
└── docs/img/                    # banner and result figures
```

## ⚙️ Usage

```bash
git clone https://github.com/pratikbif26/how-deep-is-deep-enough.git
cd how-deep-is-deep-enough

mamba create -n depth_env snakemake kraken2 bracken seqtk fastp pandas matplotlib seaborn -c bioconda -c conda-forge
conda activate depth_env
```

Put paired reads in `data/raw/` and a Kraken2 database at the path in `config.yaml`, then:

```bash
snakemake -np          # dry run
snakemake --cores 4    # run
```

## 📄 License

See [LICENSE](LICENSE).
