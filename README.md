# MTS1338-CRISPRi-Model

## Functional Modeling of Trans-Encoded sRNA Repression in *Mycobacterium tuberculosis* Using CRISPRi

This repository contains all code, models, and scripts required to reproduce the computational results from the study:

**“Functional Modelling of Trans-Encoded Small RNA Repression in *Mycobacterium tuberculosis* Using CRISPRi and Promoter Occupancy Simulation.”**

---

## 📌 Overview

MTS1338 is a DosR-regulated, trans-encoded small RNA (sRNA) in *Mycobacterium tuberculosis* that is processed from a longer precursor transcript and plays a key role in stress adaptation and dormancy. This project presents an **in silico CRISPR interference (CRISPRi) framework** to repress MTS1338 transcription by targeting the promoter region of its precursor transcript.

Using **ordinary differential equation (ODE)-based kinetic modeling in COPASI**, the study simulates:

- Competitive binding between **dCas9:gRNA complexes** and **RNA polymerase**
- Promoter occupancy dynamics
- Transcription and degradation of the processed MTS1338 sRNA

Simulations predict **greater than 98% repression** of MTS1338 transcript levels under CRISPRi conditions.

---

## 🧬 Key Features

- CRISPRi guide RNA (gRNA) design targeting ±50 bp around the experimentally validated transcription start site (TSS)
- Off-target screened gRNAs using Benchling and CRISPOR
- COPASI-based kinetic model of promoter occupancy and transcriptional repression
- Simulation of control vs CRISPRi repression states
- Literature-supported downstream target analysis (TargetRNA2 and curated studies)

---

## 📂 Repository Structure

```
├── copasi_models/        # COPASI (.cps) kinetic models
├── gRNA_design/          # gRNA sequences, scores, and off-target analysis
├── scripts/              # Simulation, analysis, and plotting scripts
├── figures/              # Simulation plots and publication-ready figures
└── README.md
```

---

## 🔁 Reproducibility

All simulations were performed using **COPASI** with literature-informed kinetic parameters. The repository enables reproduction of:

- Promoter occupancy dynamics  
- Transcription flux profiles  
- MTS1338 transcript repression curves  

---

## ⚠️ Scope & Limitations

This study is **purely computational** and focuses exclusively on **CRISPRi binding and transcriptional repression efficiency**. No bacterial growth, fitness, or phenotypic outcomes are modeled. Experimental validation is proposed as future work.

---

## 📖 Citation

If you use this repository, please cite the associated manuscript:

> Singh D., Thakur A., Goel G.  
> *Functional Modelling of Trans-Encoded Small RNA Repression in Mycobacterium tuberculosis Using CRISPRi and Promoter Occupancy Simulation.*

---

## 📬 Contact

**Darsh Singh**  
Student, National Public School Whitefield  
📧 darsh.singh@npswhitefield.com
