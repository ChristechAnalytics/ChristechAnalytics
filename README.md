# Hi, I'm Christopher Onyeneke 👋

**AI Engineer** in Lagos, Nigeria. I build production AI systems around vision-language models and LLMs, and I measure everything.

[LinkedIn](https://www.linkedin.com/in/onyenekechristopher) · [Portfolio](https://datascienceportfol.io/conyeneke1)

## What I'm working on

At **Nobari (Drotax Group)** I own the matching service of a live AI platform that maps products from retail leaflets to a 3.5M-product catalogue.

- Top-1 accuracy: **44.8% → 52.2%**, Top-5: **56.4% → 64.2%** over four releases, measured on a 916-product gold benchmark I built
- Search latency: **22.6 s → 0.3 s** (about 75x) after tracing a hidden type conversion in the database query
- LoRA fine-tuning, distributed inference with vLLM and Ray, FastAPI services and RabbitMQ workers
- Confidence-based review routing, so nothing unverified reaches production

## Recent projects

| Project | What it is |
|---|---|
| [**ClimaSure**](https://github.com/ChristechAnalytics/ClimaSure) · [demo](https://climasure.vercel.app) | Parametric weather insurance engine: rainfall and heat data trigger payouts, and every settlement is sealed with a SHA-256 hash that anyone can re-run. FastAPI, Next.js, 50 tests. v0.1, pre-pilot. |
| [**SpinEdge**](https://github.com/ChristechAnalytics/SpinEdge) | Table tennis match prediction: Elo and LightGBM with calibration, walk-forward backtesting on 7,846 real matches (beats an Elo baseline by 0.0123 log loss), LLM match analysis. FastAPI and Next.js. |
| [**Team Moon: Health Capacity Navigator**](https://github.com/ChristechAnalytics/team-moon-health) · [demo](https://team-moon-health.streamlit.app/?country=GBR) | 10Alytics 2026 Datathon, Health track (team of 3). Strain index, recovery and efficiency models, and a Streamlit decision platform with a resource planner and PDF board report. Synthetic data. |
| [**Weather forecast bias correction**](https://github.com/ChristechAnalytics/weather_bias_prediction) · [demo](https://weather-bias-prediction.onrender.com) | Random Forest correction for ECMWF 2 m temperature forecasts, trained on 5M+ records from about 8,000 stations. About 7% lower MAE and RMSE than the raw forecasts. |
| [**EduSense AI**](https://github.com/ChristechAnalytics/EduSense_AI) · [prototype](https://edu-sense-ai-gold.vercel.app) | Hackathon project: lesson plans, quizzes and flashcards aligned with Nigeria's 2025 curriculum reform, using Gemini and LangChain. Prototype stage. |
| [**Sturum**](https://github.com/ChristechAnalytics/Sturum_main) · [demo](https://sturum-main-new.vercel.app) | Full-stack student social platform: authentication, real-time messaging, friend requests and file sharing (React, Node.js, Socket.IO, MongoDB). |

## Writing

- Retail product matching pipeline ([link to matching article](https://medium.com/@conyeneke1/from-flyer-text-to-catalogue-id-building-a-retail-product-matching-pipeline-34738294aff0)) — retrieval, fuzzy ranking, evaluation-harness design
- VLM fine-tuning sprint ([link to 44-days article](https://medium.com/@conyeneke1/44-days-one-model-the-ai-development-teams-deep-dive-into-vlm-retail-extraction-e90a4bb86dd4)) — Qwen2.5-VL-32B, LoRA, DeepSpeed ZeRO-3

## Stack

**ML/AI:** Python, PyTorch, scikit-learn, LightGBM, LoRA, vLLM, Ray, RAG, LangChain, Gemini API
**Backend:** FastAPI, Node.js, RabbitMQ, SQL Server, MongoDB, Docker
**Frontend:** React, Next.js, TypeScript, Tailwind CSS

## Background

B.Sc. Meteorology and Climate Change (First Class Honours), so I'm comfortable with weather and climate data. Self-taught developer since 2020, production machine learning since 2025.

**Open to remote AI Engineer roles.** The best way to reach me is on [LinkedIn](https://www.linkedin.com/in/onyenekechristopher).
