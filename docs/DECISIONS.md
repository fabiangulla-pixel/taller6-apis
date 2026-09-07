# DECISIONS — taller6-apis

### D-01 — El modelo se consume como wheel, no como código
`model-pkg/model_abandono-0.0.2-py3-none-any.whl`, instalado por ruta relativa
desde `requirements.txt`. Es el punto del taller: la API depende de un artefacto
versionado, no de un `src/` compartido.

### D-02 — `pip install` se corre desde la raíz del repo
Consecuencia de D-01: la ruta al wheel es relativa.

### D-03 — Versiones exactas, no rangos *(7-sep-2026)*
Los rangos originales (`fastapi>=0.88.0,<1.0.0`, `httpx>=0.28.0,<0.30.0`) eran
válidos cuando se escribieron y hoy resuelven a versiones que **rompen el
proyecto**: FastAPI moderno exige pydantic v2 y el wheel trae v1; httpx 0.28
quitó el atajo `app=` que usa el `TestClient`.

Un rango de versiones es una bomba de tiempo en un proyecto que se retoma meses
después. Cada pin lleva comentario explicando qué se rompió, para que nadie los
"limpie" sin saber.

### D-04 — tox como CI local
`tox.ini` define `test_app` y `checks`, con `PYTHONPATH=.` y `PYTHONHASHSEED=0`
para que las corridas sean reproducibles entre sistemas operativos.
