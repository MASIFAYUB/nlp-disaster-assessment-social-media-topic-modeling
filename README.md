# nlp-disaster-assessment-social-media-topic-modeling

Code and notebooks for *An NLP-based Solution for Locating and Better Assessment of Natural Disasters in Social Media*: transformer text classification, topic modeling, and optimization-based fusion (PSO, BFGS, Powell, Nelder–Mead, trust-constr).

This repository is organized to make it easier to understand the pipeline:

- **Data preparation / cleaning**
- **Text classification models** (BERT/DistilBERT/ALBERT/XLM-R)
- **Topic modeling**
- **Fusion + optimization** (weighted fusion, PSO, Nelder–Mead, Powell, BFGS, trust-constr)
- **Final results** (combined outputs in `results/final/Results.csv`)

## Directory structure

- `data/`
  - `raw/`: main train/valid/test splits and raw tweets
  - `processed/`: cleaned/merged datasets used by the “clean” notebooks
  - `interim/`: intermediate artifacts created during experimentation
  - `raw_legacy/`: older/legacy datasets kept for reference
- `notebooks/`
  - `00_eda/`: exploratory analysis
  - `01_data_preparation/`: text/data processing and dataset construction
  - `02_text_classification/`: per-model text classification notebooks
  - `03_topic_modeling/`: topic modeling notebooks (clean + model variants)
  - `04_fusion_optimization/`: fusion and ML optimization notebooks producing final results
  - `90_experiments/`: side experiments (e.g., GPT, FLAN-T5 IMDB)
  - `99_archive/`: older/raw/copy notebooks retained but not “mainline”
- `results/`
  - `final/`: final result tables
  - `intermediate/`: earlier or intermediate result tables

## What to run (suggested order)

1. **Data prep**
   - `notebooks/01_data_preparation/01_data_making_clean.ipynb`
2. **Text classification**
   - `notebooks/02_text_classification/01_bert_base_uncased_textclf.ipynb`
   - `notebooks/02_text_classification/02_distilbert_textclf.ipynb`
   - `notebooks/02_text_classification/03_albert_textclf.ipynb`
   - `notebooks/02_text_classification/04_xlm_roberta_textclf.ipynb`
3. **Topic modeling**
   - `notebooks/03_topic_modeling/01_clean_topic_modeling.ipynb`
4. **Fusion / optimization (final results)**
   - Start with `notebooks/04_fusion_optimization/01_clean_fusion.ipynb`
   - Then the optimizers:
     - `03_opt_trust_constr.ipynb`
     - `04_opt_bfgs.ipynb`
     - `05_opt_powell.ipynb`
     - `06_opt_nelder_mead.ipynb`
     - `07_opt_pso.ipynb`
     - `02_weighted_fusion.ipynb`
   - Evaluation / full run:
     - `08_eval_test_set.ipynb`
     - `09_run_full_dataset.ipynb`

## Key outputs

- **Final combined output table**: `results/final/Results.csv`
- **Main cleaned dataset**: `data/processed/cleanmergeddata.csv`

## Notes

- Many notebooks were originally authored in Google Colab and still include `drive.mount(...)` cells. The key file paths have been rewritten to use the local folder layout above.
