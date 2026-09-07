# NEXT_STEPS — taller6-apis

Estado al 7-sep-2026.

## Siguiente tarea concreta

**Decidir si los pines exactos se quedan.**

Hoy el proyecto solo corre con `fastapi==0.99.1` y `httpx==0.27.2`; con los
rangos originales del taller ni siquiera importa (ver limitación 1 de
PROJECT_STATE). Hay dos salidas y hay que elegir una:

1. **Quedarse en las versiones fijadas** (lo hecho hoy): el proyecto funciona,
   pero se queda anclado a FastAPI de 2023 y pydantic v1.
2. **Actualizar el wheel del modelo a pydantic v2** y subir FastAPI. Es más
   trabajo y toca `model-pkg`, que viene de otro taller, pero es la salida real:
   pydantic v1 ya no recibe soporte.

Si el taller se califica contra el `requirements.txt` original, esto hay que
consultarlo con el curso antes de entregar.

## Después

2. **Probar el endpoint `health`.** Hoy solo hay 1 prueba y cubre `predict`.
3. Correr `tox` entero (entornos `test_app` y `checks`, con mypy) — en esta
   sesión solo se corrió pytest directamente.

## Al llegar al MSI

- `pip install -r test_requirements.txt` **desde la raíz del repo** (D-02).
- Recrear el venv, nunca copiarlo.
- Verificar con `python -m pytest app\tests -q` y `PYTHONPATH=.`.
