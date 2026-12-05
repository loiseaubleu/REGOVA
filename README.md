# REGOVA

Esta copia de portafolio presenta el estado actual del proyecto Capstone.

REGOVA es un prototipo de Capstone que estima la disponibilidad visible de productos en góndolas a partir de fotografías. El flujo permite delimitar la región evaluable, detectar productos y huecos, y guardar indicadores, alertas y evidencia visual para orientar la reposición.

El piloto opera en un único local ficticio y contempla tres roles: administrador, supervisor y reponedor. Usa React y TypeScript en el frontend, FastAPI y PostgreSQL en el backend, y YOLOv8n para la detección.

## Ejecutar en Windows

1. Instala Python 3.13 x64, PostgreSQL y Node.js con npm.
2. Desde la raíz del repositorio, ejecuta `npm ci` y luego `npm run build`. El lanzador usa la interfaz compilada en `dist/`.
3. Para probar el análisis con YOLO, obtén los pesos y su configuración por separado. La preparación lee `backend/data/training/status.json` y registra el checkpoint indicado allí cuando el archivo existe.
4. Ejecuta [PREPARAR_EQUIPO.bat](ejecutables/PREPARAR_EQUIPO.bat) y sigue las indicaciones para configurar PostgreSQL y la cuenta inicial `ADM-001`.
5. Ejecuta [INICIAR_REGOVA.bat](ejecutables/INICIAR_REGOVA.bat). El lanzador abre la aplicación en `http://127.0.0.1:8011`.

Consulta la [guía de ejecución y mantenimiento](herramientas/README.md) para el modo de desarrollo, el correo y las instalaciones existentes.

## Ejecutar con Docker Compose

1. Copia `docker/.env.example` a `.env` en la raíz. Completa las tres contraseñas con valores propios y usa al menos 10 caracteres para la cuenta `ADM-001`.
2. Para analizar fotos, coloca el checkpoint de Regova en `docker-models/pesos.pt`. Puedes iniciar sesión y recorrer la interfaz antes de incorporar el modelo. Esta configuración ejecuta YOLO en CPU.
3. Ejecuta `powershell -NoProfile -ExecutionPolicy Bypass -File .\docker\start.ps1` y abre `http://localhost:8011`. Si el lanzador de Windows está usando ese puerto, detenlo antes.
4. Para detener el entorno, ejecuta `docker compose -p regova-smoke down`. PostgreSQL y los archivos de análisis quedan en volúmenes de Docker.

Si agregas los pesos después de iniciar, ejecuta `docker compose -p regova-smoke run --rm init` y luego `docker compose -p regova-smoke restart app` para registrar el modelo y precargarlo.

## Recorrer el código

La [muestra técnica y decisiones de desarrollo](docs/REGOVA-muestra-tecnica.md) describe mi aporte personal y recorre el algoritmo, el entrenamiento y la integración del sistema.

- [Frontend](src/features/analysis/AnalysisFlow.tsx). Carga de la fotografía, delimitación de regiones y visualización del resultado.
- [API](backend/app/api/routes.py). Recepción del formulario y consulta del análisis guardado.
- [Servicio de análisis](backend/app/services/analysis.py). Validación, coordinación del procesamiento y persistencia.
- [Procesamiento visual](backend/app/services/vision.py). Detecciones, estimación de disponibilidad y generación de evidencia visual.

La [documentación técnica](docs/README.md) reúne el diseño de la API y la base de datos.

## Pruebas

- Frontend: `npm test`.
- Backend, desde `backend/` y con las dependencias de prueba instaladas: `python -m pytest`.
- Integración con PostgreSQL: desde la raíz, ejecuta [run_backend_qa.py](scripts/run_backend_qa.py) con el Python del backend. El script crea una base temporal para las pruebas.
