---
title: 'MedHackathon-Asia-2026 report: HLA Pangenome Graph across Asian populations'
title_short: 'HLA Pangenome Graph'
tags:
  - Pangenome
  - HLA
  - PGGB
  - minigraph-cactus
  - pgr-tk
  - MHPG
authors:
  - name: First Author
    affiliation: 1
    role: Writing – original draft
  - name: Last Author
    orcid: 0000-0000-0000-0000
    affiliation: 2
    role: Conceptualization, Writing – review & editing
affiliations:
  - name: First Affiliation
    index: 1
  - name: ELIXIR Europe
    ror: 044rwnt51
    index: 2
date: 31 July 2026
cito-bibliography: paper.bib
event: BH23EU
biohackathon_name: "MedHackathon-Asia-2026"
biohackathon_url:   "https://medhackathon.github.io/2026/"
biohackathon_location: "Pasir Ris, Singapore, 2026"
group: Project 26
# URL to project git repo --- should contain the actual paper.md:
git_url: https://github.com/seiksoon/MedHackathon-Asia-2026/
# This is the short authors description that is used at the
# bottom of the generated paper (typically the first two authors):
authors_short: First Author \emph{et al.}
---

# Introduction

The Major Histocompatibility Complex (MHC), encompassing the HLA genes on chromosome 6, is the most polymorphic region of the human genome, with tens of thousands of known alleles. A single linear reference genome represents this region poorly. During MedHackathon 2026 (30 July 2026), a collaboration was formed between partners in Singapore, India, China, Thailand and Japan to build and apply an HLA-region pangenome graph, working name **MHPG (MHC PanGenome)**. This report summarizes the discussion outcomes, the agreed technical approach, and the roadmap to the September 2026 BioHackathon.

# Why start with the HLA region?

The HLA region was chosen as the stage-1 target because it combines extreme polymorphism with a clinically important, tractable structure:

- Class I loci: HLA-A, HLA-B, HLA-C
- Class II loci: HLA-DRB1, HLA-DQB1, HLA-DPB1
- Unlike KIR or LILR, HLA genes have **no copy-number variation** (fixed at two copies per genome), keeping a first-pass graph tractable.
- Target resolution: 2-field to 4-field allele calls.
- KIR, LILR, and other structurally complex, medically relevant loci are planned as later extensions once the HLA pipeline and region-graph recipe are validated.
- Accurate, population-aware HLA typing underpins transplantation matching, pharmacogenomics, and disease association studies.

# Data strategy

A two-stage data strategy separates open, redistributable data from restricted in-country data.

## Stage 1: open data

Published T2T / long-read assemblies form the initial graph-building input: 6 genomes from the Human Pangenome Reference Consortium (2 Indian, 2 Chinese, 2 Malay), candidate cohorts from the Chinese Pangenome Consortium, 6 Thai genomes, and 10,000 Japanese genomes (JaSaPaGe), aggregated on the NIG supercomputer (Japan). Existing HLA sequence collections (~100,000 records, including exon-only entries) and cohorts such as CKB are also under consideration.

## Stage 2: in-country data

Unpublished short- and long-read data (approximately 230 candidate samples from Singapore and 470 from China, under discussion) remain within each partner's jurisdiction and are never transferred.

# Pipeline

The group agreed on a five-step pipeline to build a **region-specific** pangenome graph (rather than a whole-genome graph) and use it to call HLA alleles from sequencing reads:

1. Collect published T2T / long-read assemblies from all partner countries onto the NIG cluster.
2. Extract the chr6 MHC interval from every haplotype, using one agreed coordinate definition.
3. Construct a region-specific pangenome graph (GFA) from the HLA haplotypes.
4. Extract HLA / ALT / unmapped reads from BAM files to FASTQ, then map onto the graph (GAF).
5. Derive HLA alleles from graph alignments and validate against HLA-typed ground truth.

The pipeline is first validated on a simple toy region so that pipeline bugs remain separable from the biological complexity of the MHC.

# Tools

Three graph builders are being run in parallel on identical input and evaluation criteria, deliberately deferring a commitment to any one tool:

- **PGGB** (vg-based, all-to-all): reference-free, symmetric graph construction, offering the best chance of representing divergent HLA haplotypes without reference bias.
- **minigraph-cactus** (reference-guided): produces a coordinate-anchored graph and is the current de facto standard for HPRC-style releases.
- **pgr-tk** (k-mer / MAP-graph): a lightweight, region-scale graph toolkit suited to complex, highly variable loci.

Supporting tools include `odgi` and PanGenome-TK for graph handling and visualization, with GFA as the shared exchange format across sites. The choice of reference backbone (CHM13, GRCh38, or an Asian sample-based backbone) is an open decision that determines coordinates and downstream interoperability.

# Federated design

A core structural principle of MHPG is that **the graph travels, raw data does not**. Stage 1 is centralized: only public assemblies are aggregated and processed on the NIG supercomputer, requiring no IRB approval. Stage 2 is distributed: each site analyzes its private reads locally, under its own consent and legal framework, using an identical containerized pipeline; only allele calls and summary statistics are shared outward. Because Stage 1 depends only on public data, work can begin immediately — the critical dependency for Stage 2 is a reproducible, containerized pipeline distribution, not data transfer agreements.

# Multi-party private join demonstration

A live demonstration showed a multi-party private join over variant graphs, in which each party holds its own pangenome graph containing private information, and only variant information common to *every* party's dataset is revealed after the join — applied both to a general demo dataset and to the HLA-A region using variant data from five 1000 Genomes super-populations. The join protocol elects a Helper and a Receiver: each party hashes its keys and encrypts values with the receiver's public key; the Helper shuffles the encrypted rows without seeing keys or values; the Receiver groups rows representing the same hidden key; and values are revealed only when that key is present in every party's dataset [@mppj2025].

# Planned outputs

The collaboration plans to report:

1. **Benchmark**: graph-derived alleles vs. laboratory HLA typing, with precision and recall per locus and per tool.
2. **Visualisation**: interpretable views of the HLA graph, including bubbles, haplotype paths, and per-locus structure.
3. **Annotation**: gene and allele annotation carried onto graph nodes and paths, with population-specific diversity statistics.
4. **Concordance**: allele and haplotype frequencies per population (2-field resolution) compared against published HLA frequency data.

Ground truth is drawn from existing HLA-typed samples, including 1000 Genomes samples with published typing. The publication target is the first HLA pangenome graph benchmarked across four Asian populations, compared head-to-head with existing typing methods and prior studies.

# Roadmap to the September BioHackathon

**August (prepare)** — owners: NIG plus one lead per country: agree the chr6 HLA region definition and reference backbone; inventory and download open assemblies to the NIG cluster; stand up compute accounts for every partner site; run the toy-region pipeline end to end; nominate one contact per country.

**September (BioHackathon week)** — owners: all partners, on site: build HLA graphs with PGGB, minigraph-cactus, and pgr-tk; map public reads and call alleles; benchmark against HLA-typed samples; freeze the containerized release for Stage 2.

**Q4 (extend and write)** — owners: per-country leads and writing group: each site runs the pipeline on its own private data; pool allele calls and summary statistics; conduct population-specific diversity analysis; draft the manuscript.

# Open questions

Several decisions remain before September: the exact chr6 interval and reference backbone defining "the HLA region"; who receives NIG cluster accounts and how the pipeline is packaged for identical execution at each site; which specific cohorts India and China will contribute and whether Thailand formally joins; the composition of a population-balanced golden validation set from 1000 Genomes HLA-typed samples; whether to fold in the ~100,000 curated HLA sequence records (and how to handle exon-only entries); and how contributions will be credited, and whether the resulting graph is released as open, standalone software or an online server.

# Acknowledgements

We thank all participants of MedHackathon 2026 for the discussion summarized in this report.

# References
