# ML Zoomcamp 2026 - Homework 5: Deploying Machine Learning Models

Lead-scoring model (`DictVectorizer` + `LogisticRegression(solver="liblinear", C=1.0)`)
served with FastAPI, using the frozen 2026 release.


All commands were run from this folder using the project's locked environment
(`uv` created a project `.venv`; my other active virtualenv was ignored).

**Setup and model check**

```bash
uv sync --locked
sha256sum pipeline.bin
# 1646bbdcd38d4f044da6b630c5b332c93a314245a8c21929011c42de51f629f1  pipeline.bin 
uv run python smoke_test.py
# {'conversion_probability': 0.769799, 'conversion': True}
```


```bash
uv run uvicorn predict:app --host 0.0.0.0 --port 9696
python q6_test.py
# {'conversion_probability': 0.769799, 'conversion': True}
```

`GET /health` returns `status: ok` and the model checksum from `model_metadata.json`:

```bash
curl -s http://localhost:9696/health
```


## Notes

- The model file is checked against the published SHA-256 before loading, since unpickling
  a file can execute code.
- A port-9696 conflict from a leftover background server caused one failed start-up; I
  stopped the old process and restarted the server.
- `uv` downloaded a managed Python 3.11.x for the project; the Docker image pins 3.11.15.

## Files

- `homework5_deployment.ipynb` - notebook with each question
- `model.py`, `predict.py`, `train.py` - release code
- `pipeline.bin`, `feature_defaults.json`, `model_metadata.json` - frozen model artifacts
- `pyproject.toml`, `uv.lock`, `Dockerfile` - environment and container definitions
- `smoke_test.py`, `q6_test.py` - test scripts
- `screenshots/` - terminal output for the steps above
