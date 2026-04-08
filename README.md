# Shopping-assistant-env-
---
title: Shopping Assistant Env
emoji: 🛒
colorFrom: blue
colorTo: green
sdk: docker
pinned: false
app_port: 7860
---

# Intelligent Shopping Assistant OpenEnv

This project implements an OpenEnv-style RL environment for a smart shopping assistant. The agent receives a shopping request with budget and preferences, then recommends products, platforms, and the best sale timing with reasoning.

## Tasks

| Level | Task | Scoring focus |
| --- | --- | --- |
| Easy | Budget Fit Recommender | Product-budget fit and basic attribute match |
| Medium | Platform & Offer Analyzer | Product fit plus best simulated discount/cashback platform |
| Hard | Deal Timing Predictor | Product fit, platform selection, historical sale timing, and reasoning |

## API

Run locally:

```bash
pip install -r requirements.txt
uvicorn server.app:app --host 0.0.0.0 --port 7860
```

Endpoints:

```text
GET  /health
POST /reset?difficulty=easy|medium|hard&task_index=0
POST /step
GET  /state
```

Example action payload:

```json
{
  "recommended_products": ["ASUS TUF Gaming F15 RTX 4060", "Lenovo LOQ RTX 4050"],
  "platform_suggestions": ["Flipkart"],
  "predicted_buy_time": "Big Billion Days",
  "reasoning": "Both products fit the 90000 budget and RTX/16GB RAM preferences. Flipkart has the strongest discount plus Axis cashback, and Big Billion Days has the highest historical discount."
}
```

## Baseline

```bash
python inference.py --base-url http://localhost:7860 --difficulty hard --steps 3
```

The baseline prints structured logs:

```text
[START] difficulty=hard query_id=hard-gaming-laptop-001 budget=90000.0
[STEP] step=1 reward=...
[END] final_reward=... done=True
```

To enable an OpenAI-backed policy, set `OPENAI_API_KEY` and pass `--use-openai`. Without an API key, the script uses a deterministic fallback policy so local validation remains reproducible.

## Docker

```bash
docker build -t shopping-env .
docker run -p 7860:7860 shopping-env
```

## Validation Checklist

- `/reset`, `/step`, and `/state` endpoints are implemented.
- Three deterministic task difficulties are in `data/easy.json`, `data/medium.json`, and `data/hard.json`.
- Reward shaping returns a `0.0` to `1.0` score with component breakdowns.
- `openenv.yaml`, `Dockerfile`, `requirements.txt`, and `inference.py` are included.
- Baseline logs use `[START]`, `[STEP]`, and `[END]`.

## Sources

The implementation follows the OpenEnv convention of `reset()`, `step()`, and `state()` APIs described in the official OpenEnv docs: https://meta-pytorch.org/OpenEnv/


<img width="1880" height="668" alt="image" src="https://github.com/user-attachments/assets/6571eb8f-d602-45bc-b753-467fd0165d1b" />

<img width="1838" height="869" alt="image" src="https://github.com/user-attachments/assets/43363068-080e-43aa-9225-0f730a430266" />
