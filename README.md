<p align="center">
  <a href="https://adoptsense-marketplace-kryccanm3trrurehrtoykn.streamlit.app/"><img src="assets/banner.svg" alt="AdoptSense banner" width="100%"></a>
</p>

<p align="center">
  <a href="https://adoptsense-marketplace-kryccanm3trrurehrtoykn.streamlit.app/"><img src="https://img.shields.io/badge/%E2%96%B6%20LIVE%20DEMO-Open%20the%20AdoptSense%20MVP-1E2761?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live demo: open the AdoptSense MVP" height="42"></a>
</p>

<p align="center">
  <b><a href="https://adoptsense-marketplace-kryccanm3trrurehrtoykn.streamlit.app/">https://adoptsense-marketplace-kryccanm3trrurehrtoykn.streamlit.app/</a></b><br>
  <sub>Demo logins (password <code>demo1234</code>): shelter <code>vienna_paws</code> · household <code>Household1</code>. AI features (Gemini, FLUX) are disabled in the public demo.</sub>
</p>

# AdoptSense: Pet Adoption Prediction & Marketplace

AdoptSense is an end-to-end machine learning platform that predicts how quickly a shelter pet will be adopted and turns that prediction into concrete listing recommendations. An XGBoost classifier trained on ~15,000 PetFinder.my listings powers a two-sided Streamlit marketplace where shelters publish pets and households browse, filter and chat with them. Gemini- and FLUX-based AI tools (description rewriting, voice memos, text-to-speech, studio photos, natural-language search) help hard-to-place animals get noticed faster.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?logo=xgboost&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?logo=plotly&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-8E75B2?logo=googlegemini&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?logo=huggingface&logoColor=black)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

---

## Features

- **Adoption speed prediction**: XGBoost multi-class model (27 tabular + 4 VADER sentiment features) predicts one of five speed classes, shown to shelters as actionable advice ("Top listing", "Optimize listing", "High priority") with a confidence score.
- **Adoption factor analysis**: ranked positive and negative factors per listing explain what helps or hurts its chances.
- **Three roles**: Shelter Manager (create/edit listings, KPIs), Private Household (browse, watchlist, chat) and Admin (platform dashboard, optional e-mail 2FA).
- **AI listing tools**: Gemini rewrites raw descriptions, transcribes voice memos and reads descriptions aloud (TTS). FLUX.1-Kontext turns pet photos into studio portraits, with a `rembg` fallback. AI-generated content is marked with a ✨ badge.
- **Smart AI Filter**: households describe their ideal pet in plain language; Gemini parses the query and listings are ranked by a deterministic, documented compatibility score.
- **KPI dashboard**: 16 metric tiles and 6 chart tabs (listings over time, speed distribution, species, health & care, welfare KPIs).
- **Marketplace basics**: filters, watchlist, one-thread-per-shelter chat, interactive shelter map (OpenStreetMap via Plotly), profiles and engagement surveys.
- **Responsible AI**: model card, documented limitations (geographic bias, ~40% accuracy on a 5-class task) and no autonomous decisions; all AI output is a suggestion to a human.

<details>
<summary><b>Model details</b></summary>

| Metric (validation, 5 classes) | Value |
|---|---|
| Accuracy | 0.399 (random baseline 0.20) |
| Macro F1 | 0.346 |
| Weighted F1 | 0.388 |

| Speed class | Shown to shelters as | Meaning |
|---|---|---|
| 0 | Top listing | Strong adoption demand expected |
| 1 | List now | Good adoption outlook |
| 2 | Optimize listing | Moderate demand; improve photos or description |
| 3 | Needs attention | Slower outlook; actively improve the listing |
| 4 | High priority | Hard to place; consider fee reduction or AI rewrite |

Top features: `has_photo` (0.129), `Sterilized` (0.050), `age_bin` (0.042), `Age` (0.039), `photo_bin` (0.039).
Training data is Malaysian (PetFinder.my, 2018), so predictions for the European demo shelters are illustrative only.

Smart Filter score: `0.40 × hard filters + 0.30 × soft preferences + 0.20 × description keywords + 0.10 × lifestyle`. Only the query text is sent to Gemini, never listing data.
</details>

---

## Screenshots / Visualization

### Architecture

```mermaid
flowchart LR
    subgraph Training["Offline training (src/)"]
        K[(PetFinder.my<br/>Kaggle data)] --> FE[Feature engineering<br/>tabular + VADER sentiment]
        FE --> XGB[XGBoost classifier]
        XGB --> PKL[[petadoption_pipeline.pkl]]
    end

    subgraph App["Streamlit app (frontend/)"]
        UI[Marketplace UI<br/>browse · listings · chat · KPIs · map]
        PRED[predictions.py<br/>+ recommendations.py]
        DB[(SQLite<br/>adoptsense.db)]
        AI[gemini_utils.py]
    end

    PKL --> PRED
    UI <--> DB
    UI --> PRED
    UI --> AI
    AI --> GEM[Google Gemini<br/>rewrite · STT · TTS · smart filter]
    AI --> HF[Hugging Face<br/>FLUX.1-Kontext studio photos]

    SM([Shelter manager]) --> UI
    HH([Household]) --> UI
    AD([Admin]) --> UI
```

### App

#### Households

| Landing page | Browse with filters and match badges |
|---|---|
| ![Landing page](assets/screenshots/01_home.png) | ![Browse](assets/screenshots/02_browse.png) |
| **Pet detail page** | **Interactive shelter map** |
| ![Pet detail](assets/screenshots/03_pet_detail.png) | ![Shelter map](assets/screenshots/08_shelter_map.png) |

#### Shelter managers

| My listings with model recommendations | Listing insights: prediction, confidence and adoption factors |
|---|---|
| ![My listings](assets/screenshots/04_my_listings.png) | ![Listing insights](assets/screenshots/05_listing_insights.png) |
| **Create listing with AI tools** | **KPI dashboard** |
| ![Create listing](assets/screenshots/06_create_listing.png) | ![KPI dashboard](assets/screenshots/07_kpis.png) |

#### Platform

| About: model card, ethics and disclaimers | Admin dashboard |
|---|---|
| ![About and ethics](assets/screenshots/09_about_ethics.png) | ![Admin dashboard](assets/screenshots/10_admin_dashboard.png) |

> All screenshots use demo data: pets from the public PetFinder.my dataset and fictional shelters and accounts.

---

## Getting Started

**Prerequisites:** Python 3.10+.

```bash
git clone <repository-url>
cd AdoptSense-Marketplace

python -m venv .venv
source .venv/bin/activate          # Windows: .\.venv\Scripts\Activate.ps1

pip install -r frontend/requirements.txt   # app
pip install -r requirements.txt            # optional: notebook / EDA extras
```

**Optional: API keys.** The app runs without them; AI features degrade gracefully. To enable them, copy `frontend/.streamlit/secrets.example.toml` to `frontend/.streamlit/secrets.toml` and fill in:

```toml
GEMINI_API_KEY = "your-gemini-key"   # https://aistudio.google.com/app/apikey
HF_TOKEN = "hf_your-token"           # https://huggingface.co/settings/tokens (needs Inference Providers permission)

[admin]
password = "your_secure_admin_password"   # creates the Admin account on start

[smtp]                                    # optional: admin 2FA by e-mail
host = "smtp.gmail.com"
port = 587
user = "you@example.com"
password = "your_app_password"
```

**Run the app** (from the repository root):

```bash
streamlit run frontend/app.py
```

Open http://localhost:8501. The bundled demo database contains fictional shelters and households; every demo account uses the password `demo1234` (e.g. shelter `vienna_paws`, household `Household1`). Delete `frontend/adoptsense.db` to start from a freshly seeded database.

**Retrain the model (optional):** download the [PetFinder.my Kaggle data](https://www.kaggle.com/c/petfinder-adoption-prediction) to `data/train/train.csv`, then run `jupyter notebook src/petadoption_run.ipynb`.

---

## Project Structure

```
AdoptSense-Marketplace/
├── assets/                         # README banner and screenshots
├── src/                            # Model training
│   ├── config.py                   # Paths, feature lists and model settings
│   ├── features_tabular.py         # Tabular feature engineering
│   ├── features_sentiment.py       # Sentiment features from descriptions
│   ├── petadoption_run.ipynb       # EDA, training and evaluation notebook
│   └── model/
│       ├── petadoption_pipeline.pkl  # Trained XGBoost pipeline used by the app
│       └── pipeline_summary.txt      # Feature list and validation metrics
├── frontend/                       # Streamlit marketplace
│   ├── app.py                      # Entry point: routing, pages and layout
│   ├── styles.py                   # Shared CSS and colour constants
│   ├── adoptsense.db               # SQLite demo database (fictional data)
│   ├── requirements.txt            # App dependencies
│   ├── run_app.sh / run_app.bat    # Convenience launch scripts
│   ├── .streamlit/
│   │   └── secrets.example.toml    # Template for API keys (copy to secrets.toml)
│   ├── components/
│   │   ├── header.py               # Top navbar with navigation and user menu
│   │   ├── auth_overlay.py         # Login / registration overlay
│   │   └── pet_card.py             # Pet card for the browse grid
│   ├── utils/
│   │   ├── db.py                   # SQLite schema, migrations and queries
│   │   ├── auth.py                 # Password hashing, login and admin 2FA
│   │   ├── model_loader.py         # Loads the pickled pipeline
│   │   ├── predictions.py          # Feature preparation and predictions
│   │   ├── recommendations.py      # Positive / negative adoption factors
│   │   ├── gemini_utils.py         # Gemini + FLUX AI features
│   │   ├── matching_platform.py    # Marketplace constants and helpers
│   │   ├── matching_platform_ui.py # Marketplace pages (browse, listings, KPIs, map, chat)
│   │   ├── admin_ui.py             # Admin dashboard
│   │   ├── seed_data.py            # Demo data seeding and admin bootstrap
│   │   └── tools_legacy.py         # Batch CSV upload and single-pet form
│   └── assets/                     # Logo, hero image, seed/uploaded photos, locations
├── requirements.txt                # Full requirements incl. notebook extras
└── LICENSE
```

---

## License

Proprietary. Copyright (c) 2026. All rights reserved. See [LICENSE](LICENSE).

Built as a university course project. Dataset: [PetFinder.my Adoption Prediction](https://www.kaggle.com/c/petfinder-adoption-prediction) (Kaggle).
