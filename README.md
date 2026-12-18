# Eksperimen_SML_Workflow-CI

Submission **Workflow CI** (Dicoding) — MLProject untuk melatih ulang model klasifikasi
*poker hand* lewat MLflow dan GitHub Actions.

## Isi

- `MLProject/` — proyek MLflow:
  - `MLProject` — entry point `main` dengan parameter `n_estimators` (default 200),
    `max_depth` (15), `min_samples_split` (5), `min-accuracy` (0.70).
  - `modelling.py` — training RandomForest + evaluasi (`mlflow.sklearn`).
  - `conda.yaml` — environment MLflow.
  - `pokerhand_preprocessing/` — data latih/test yang sudah diproses.
  - `Tautan ke Docker Hub.txt` — image: <https://hub.docker.com/r/mytheclipse/pokerhand-model>
- `.github/workflows/retrain.yml` — retraining otomatis via `mlflow run .`:
  - push ke `main` yang menyentuh `MLProject/**`,
  - `repository_dispatch` bertipe `data_updated`,
  - `workflow_dispatch` manual (input `n_estimators`, `max_depth`).

## Menjalankan lokal

```bash
cd MLProject
mlflow run . -P n_estimators=200 -P max_depth=15
```
