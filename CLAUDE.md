# CLAUDE.md — taller6-apis

API REST (FastAPI) que sirve el modelo de abandono empaquetado como wheel.
Taller 6 del curso **"Despliegue de soluciones"** (MAIA, Uniandes).

Antes de tocar nada:

1. `docs/PROJECT_STATE.md` — estado verificado y las 3 limitaciones.
2. `docs/DECISIONS.md` — las 4 decisiones vigentes.
3. `docs/NEXT_STEPS.md` — la siguiente tarea, que es una **decisión de Fabián**.

## Lo que te va a morder

- **Este proyecto está anclado a pydantic v1 y no puede subir de FastAPI.** El
  wheel del modelo (`model_abandono-0.0.2`) trae pydantic 1.10.26; cualquier
  FastAPI moderno exige v2 y la app muere con
  `ImportError: cannot import name 'TypeAdapter'`.
- **`fastapi` y `httpx` están fijados a versión exacta, con comentario.** No los
  "actualices" ni conviertas los pines en rangos: los rangos son justo lo que
  rompió el proyecto (D-03). Si quieres subirlos, primero hay que rehacer el
  wheel del modelo para pydantic v2.
- **`pip install` se corre desde la raíz del repo**: la ruta al wheel es
  relativa.
- Las pruebas necesitan `PYTHONPATH=.` (lo pone `tox.ini` en su entorno, no en
  tu shell).

## Verificación antes de dar algo por bueno

```powershell
$env:PYTHONPATH="."
python -m pytest app\tests -q     # 1 prueba esperada
tox                                # test_app + checks (mypy)
```

Solo hay **1 prueba** y cubre `predict`. `health` no está probado: no confundas
"suite en verde" con "está bien".

Sin secretos en el repo, y ninguno debe añadirse.
