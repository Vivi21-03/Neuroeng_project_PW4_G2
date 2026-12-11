# Beyond Accuracy: A Trustworthy ML Pipeline for Breast Cancer Survival Prediction
**PW4 – Neuroengineering / Machine Learning in Medicine (Group 2)**

Progetto di machine learning incentrato sullo sviluppo e sull'analisi critica di una pipeline per la predizione della **sopravvivenza a 5 anni (Overall Survival)** in pazienti con tumore al seno, basata sul dataset clinico **SEER**. Il lavoro segue i principi della **Trustworthy AI** e le linee guida **FUTURE-AI** (Fairness, Universality, Traceability, Usability, Robustness, Explainability).

---

## 📋 Struttura del Repository

```plaintext
├── SEER Breast Cancer Dataset .csv    # Dataset clinico grezzo SEER
├── requirements.txt                   # Dipendenze e versioni dei pacchetti Python
├── common.ipynb                       # Setup condiviso: pulizia, label, split train/test, CV e pre-processing v1
├── PW4_EDA_preprocessing.ipynb        # Parte 1: EDA, giustificazione del pre-processing v1, VIF e correlazioni (6.4, 6.6)
├── PW4_ML_pipeline_final.ipynb        # Parte 2: pipeline finale (LR + Age Spline): baseline, grid search (+ griglia densa 3.6),
│                                      #          selezione, calibrazione e soglia sul training (soglia scelta nei fold della CV), test set, export
├── PW4_class_weights.ipynb            # Analisi di approfondimento: class weights su LR + Age Spline (non usati nel modello finale)
├── PW4_FUTURE_AI.ipynb                # Parte 3: audit FUTURE-AI completo (Fairness, Universality, Traceability,
│                                      #          Usability, Robustness, Explainability)
├── Weekly_report.md                   # Report settimanali per i tutor
├── models/                            # Generata da PW4_ML_pipeline_final.ipynb (+ model_card.json da PW4_FUTURE_AI.ipynb)
│   ├── final_model.joblib             # Pipeline completa (LR + Age Spline)
│   └── final_model_nosens.joblib      # Stessa pipeline senza attributi sensibili (Race, Marital Status)
└── results/                           # Generata da PW4_ML_pipeline_final.ipynb
    ├── oof_predictions.csv            # Predizioni out-of-fold del training set
    └── test_predictions.csv           # Predizioni sul test set
```

**Ordine di esecuzione**: `PW4_EDA_preprocessing.ipynb` → `PW4_ML_pipeline_final.ipynb` → `PW4_FUTURE_AI.ipynb` (`PW4_class_weights.ipynb` è indipendente). Ogni notebook esegue `common.ipynb` con `%run`, e `PW4_FUTURE_AI.ipynb` legge i file in `models/` e `results/` prodotti dalla pipeline finale.

---

## ⚙️ Setup dell'Ambiente di Lavoro

L'ambiente virtuale raccomandato utilizza **Python $\ge$ 3.13** (testato e verificato con **Python 3.15**).

### 1. Clonare la repository e accedere alla cartella
```bash
git clone <URL_REPO>
cd PW4_g2_neuroengineering
```

### 2. Creare l'ambiente virtuale (`.venv`)

Su **macOS / Linux**:
```bash
# Creazione dell'ambiente virtuale
python3 -m venv .venv

# Attivazione dell'ambiente virtuale
source .venv/bin/activate
```

Su **Windows (PowerShell)**:
```powershell
# Creazione dell'ambiente virtuale
python -m venv .venv

# Attivazione dell'ambiente virtuale
.venv\Scripts\Activate.ps1
```

### 3. Aggiornare `pip` e installare le dipendenze
Con l'ambiente virtuale attivo:
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Registrare il Kernel Jupyter
Per consentire a Jupyter Notebook, JupyterLab o VS Code di utilizzare l'ambiente virtuale corretto:
```bash
python -m ipykernel install --user --name pw4_venv --display-name "Python (PW4 venv)"
```

### 5. Avviare Jupyter
```bash
jupyter lab
# oppure:
jupyter notebook
```
> **Nota per VS Code / Jupyter**: quando aprite un notebook (`.ipynb`), assicuratevi di selezionare in alto a destra il kernel denominato **`Python (PW4 venv)`** o l'interprete `.venv/bin/python`.

