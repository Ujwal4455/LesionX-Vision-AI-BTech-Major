# LesionX Vision AI

**LesionX Vision AI: Multimodal Temporal Dermoscopic Phenotype Modeling for Patient-Level Risk Stratification**

A modular, conditional, patient-disjoint research platform for multimodal skin-lesion analysis.

> This system is clinical decision support only. It must not be presented as a confirmed diagnostic or cancer-detection system.

## Status

The repository currently contains the implemented software architecture and conditional experiment interfaces. It does not claim trained model performance, patient statistics, lesion labels, or longitudinal observations because no verified dataset or trained checkpoints were supplied.

## Installation

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Windows: `.venv\\Scripts\\activate`

## Dataset setup

Configure local or Colab paths in `config/dataset_config.yaml`. Raw data should not be committed to GitHub.

```bash
python scripts/run_dataset_audit.py
python scripts/prepare_data.py
python scripts/train_all.py
python scripts/run_evaluation.py
python scripts/run_inference.py
python scripts/generate_report.py
streamlit run app/streamlit_app.py
```

Google Colab: mount Drive and set `SLICE3D_ROOT` or update `dataset_config.yaml`.

## Architecture

EfficientNetV2-S → gated visual/metadata fusion → 256-D phenotype embeddings → patient-specific k-NN outliers → Set Transformer → optional patient risk/ranking heads.

Advanced experimental modules include a LightGBM baseline, GATv2 graph model, and an optional Temporal Transformer. They are active only when appropriate verified data and labels exist.

## Implementation status

- Implemented: dataset discovery/audit, patient-disjoint splitting, preprocessing interfaces, model architectures, explainability interfaces, PDF/report utilities, Streamlit UI, and conditional training/inference scripts.
- Trained: not yet—dataset and checkpoints are required.
- Temporally evaluated: disabled until stable lesion IDs, visit dates, and genuine repeated observations are verified.
- Patient risk/ranking: disabled for inference unless suitable ground-truth labels are supplied.

## Data integrity rules

- Patient-disjoint train/validation/test partitions.
- No predictive use of patient or lesion identifiers.
- Scalers and encoders fitted only on training data.
- Never compare patient-specific outliers across different patients.
- Never infer malignancy, cancer, or progression without valid labels.

## Project directories

See the repository tree for `src`, `app`, `tests`, `scripts`, `config`, `data`, `outputs`, and `models`.

## Known limitations

SLICE-3D availability, crop structure, metadata schema, labels, and longitudinal matching must be verified before scientific conclusions or training. No lesion detector is included unless its annotations and training data are available.
