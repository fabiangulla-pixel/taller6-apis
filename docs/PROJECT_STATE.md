# PROJECT_STATE — taller6-apis

Última verificación: **7-sep-2026**, antes de migrar del PC Lenovo a un MSI.

## Estado funcional

API REST (FastAPI) que sirve el modelo de predicción de abandono empaquetado
como wheel. Taller 6 del curso **"Despliegue de soluciones"** (MAIA, Uniandes).

- `pytest app/tests -q` → **1 pasa, 0 falla** (0,4 s), con las dependencias
  fijadas hoy. **Antes de arreglarlas, el proyecto ni siquiera importaba.**
- Modelo servido: `model_abandono-0.0.2` (wheel local en `model-pkg/`).
- Despliegue previsto por `Procfile`.

## Arquitectura

- `app/main.py` — arranque de la aplicación
- `app/api.py` — endpoints (`health`, `predict`)
- `app/config.py` — configuración y logging
- `app/schemas/` — contratos de entrada y salida (`health.py`, `predict.py`)
- `app/tests/test_api.py` — 1 prueba de extremo a extremo sobre `predict`
- `model-pkg/model_abandono-0.0.2-py3-none-any.whl` — el modelo, versionado
  como wheel (v0.0.1 se reemplazó por v0.0.2 el 23-ago-2026)
- `tox.ini` — automatiza pruebas y chequeos; `mypy.ini` para tipado

## Comandos

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r test_requirements.txt      # incluye requirements.txt y el wheel

$env:PYTHONPATH="."
python -m pytest app\tests -q             # 1 prueba

pip install tox                            # tox >= 4
tox                                        # entornos: test_app, checks

uvicorn app.main:app --reload              # levantar la API
```

## Dependencias externas

El wheel del modelo se instala desde una **ruta relativa**
(`./model-pkg/model_abandono-0.0.2-py3-none-any.whl`), así que `pip install` hay
que correrlo desde la raíz del repo.

## Variables de entorno

`PYTHONPATH=.` para correr las pruebas (lo fija `tox.ini` en su entorno). Sin
secretos en el repo.

## Errores y limitaciones conocidas

1. **Los rangos de versiones caducaron y rompieron el proyecto.** Diagnosticado
   y corregido el 7-sep-2026:
   - `fastapi>=0.88.0,<1.0.0` resolvía hoy a **0.125.0**, que exige pydantic v2,
     mientras el wheel del modelo trae **pydantic 1.10.26**. Resultado:
     `ImportError: cannot import name 'TypeAdapter' from 'pydantic'`. La app no
     arrancaba. → fijado a `fastapi==0.99.1`.
   - `httpx>=0.28.0,<0.30.0`: httpx 0.28 eliminó el atajo `app=` del cliente y
     el `TestClient` de starlette 0.27 falla con
     `TypeError: Client.__init__`. → fijado a `httpx==0.27.2`.

   **Si el taller exige los rangos originales, revertir estos dos pines** — pero
   entonces el proyecto no corre en una instalación nueva.
2. **Solo hay 1 prueba.** Cubre `predict`; `health` no está probado.
3. El wheel del modelo (8,5 MB) está versionado en Git. Funciona para el taller,
   pero no es lo que se haría en un proyecto real.

## Último trabajo realizado

Commit `1800b43` (23-ago-2026): actualización del paquete del modelo a v0.0.2.
Llevaba **15 días sin subir**, existiendo solo en este disco.
