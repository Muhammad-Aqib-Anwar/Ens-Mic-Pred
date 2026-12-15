# Ens-Mic-Pred

**EnsMICPred** is a sequence-based machine learning (ML) model for predicting Minimum Inhibitory Concentrations (MICs) of antimicrobial peptides.

## Overview

EnsMICPred incorporates graphical-, compositional-, and physicochemical-based properties of the peptide sequence:

- **GapDPC** — Gapped Dipeptide Composition
- **CTD** — Composition-Transition-Distribution
- **GSFE** — Graphical and Statistical Feature

Extracted features are fused into a meta-learner and optimized with a soft-voting-based ensemble model.

## Results

| Metric | Value |
|--------|-------|
| MSE    | 0.0207 |
| RMSE   | 0.1446 |
| MAE    | 0.1136 |
| PCC    | 0.7538 |

## Installation

```bash
git clone https://github.com/your-username/Ens-Mic-Pred.git
cd Ens-Mic-Pred
pip install -r requirements.txt
