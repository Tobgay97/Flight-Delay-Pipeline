# Flight Delay Prediction — On‑Premises & On‑Cloud (SageMaker)

This repository implements the full data science pipeline (on‑prem and on‑cloud) for predicting flight delays from BTS On‑Time Performance data (2014–2018). It follows the assignment brief and is organised so you can run EDA and modelling locally, then compare against a SageMaker workflow.

## Repo structure
```
.
├── .gitattributes                # Git LFS rules for large files
├── .gitignore                    # Ignore local junk, big raw files, and artifacts
├── LICENSE
├── README.md
├── environment.yml               # Conda environment (recommended)
├── requirements.txt              # pip alternative
├── docs/
│   └── Final_Project_Data_Science_Pipeline.pdf
├── notebooks/
│   ├── onpremises.ipynb          # Your Part A notebook (copied here if provided)
│   └── oncloud.ipynb             # Part B starter notebook (SageMaker)
├── data/                         # Small sample or derived data (kept in git)
│   └── .gitkeep
├── data_compressed/              # Large/original data (tracked with Git LFS)
│   └── .gitkeep
├── scripts/
│   ├── prepare_data.py
│   └── train_onprem.py
└── src/flight_delay/
    ├── __init__.py
    ├── utils.py
    └── models.py
```
> **Tip:** Place large CSV/ZIP files in `data_compressed/` so they are tracked via Git LFS instead of bloating your repo.

## Quickstart (local)
1. Create environment:
   ```bash
   conda env create -f environment.yml
   conda activate flight-delay
   # or: python -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt
   ```
2. Launch Jupyter and open `notebooks/onpremises.ipynb`:
   ```bash
   jupyter lab
   ```

## SageMaker (Part B)
Use `notebooks/oncloud.ipynb` as a guided notebook to spin up a training job and/or a processing job on Amazon SageMaker. It includes placeholder cells to set up the session, role, and estimators. You can copy in code from Part A and adapt to managed training, then compare results.

## Pushing to GitHub
```bash
# inside the repo root
git init
git lfs install
git add .
git commit -m "Initial commit: on-prem & SageMaker pipeline"
git branch -M main
# Replace <YOUR-REPO-URL>.git with your GitHub repo URL
git remote add origin <YOUR-REPO-URL>.git
git push -u origin main
```

## Notes
- Keep raw monthly files and other large binaries in `data_compressed/`. Git LFS rules are provided for `*.csv`, `*.zip`, `*.xlsx`, and `*.parquet`.
- The assignment brief is included in `docs/` for reference.
- For grading, ensure both notebooks are fully executed and outputs saved.

---

© 2025 — MIT License
