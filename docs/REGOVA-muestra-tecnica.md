# Regova | Análisis de disponibilidad en góndolas

Regova analiza una imagen de una góndola, estima su disponibilidad y guarda el resultado junto con la evidencia visual para su revisión. La interfaz está hecha en React y TypeScript. La API usa FastAPI y PostgreSQL, y el detector de productos y espacios vacíos usa YOLO.

## Mi aporte

Redacté la propuesta de REGOVA y estuve a cargo del diseño técnico y del desarrollo del código. Mi trabajo abarcó la arquitectura y la integración de la interfaz, el backend y el modelo. Mis compañeros se encargaron de la gestión y su documentación. Reflexión individual sobre mi trabajo en arquitectura e integración.

Primero integré el análisis con el frontend que ya tenía para probar el recorrido completo, desde la carga de la foto hasta la visualización del resultado. Después revisé la estructura del frontend y rediseñé la interfaz.

## El desafío original

Walmart planteó usar imágenes de góndolas para detectar baja disponibilidad y ayudar a priorizar la reposición. El objetivo mínimo era emitir una alerta con un umbral justificado por el equipo. El 30 % era una referencia inicial. El encargo proponía partir de conjuntos de datos abiertos y buscar que la solución generalizara a fotos reales, con cambios de ángulo, iluminación y oclusiones.

Desde el inicio había una distinción operativa importante. Una zona obstruida carece de evidencia visual y un hueco visible puede ser físicamente inutilizable por cómo se apila el producto. La estrategia de visión, el modelo y las métricas quedaban a criterio del equipo. Estimar cantidades exactas y desglosar los resultados por repisa eran objetivos adicionales.

Fuentes iniciales en el ZIP `COMPARTIDO CON ESTUDIANTES`: `Enunciado_Capstone_Deteccion_Espacios_Vacios_Gondolas.pdf`, secciones 1–6, y `Resumen del acta de reunión 1 Walmart.pdf`, pp. 1–2.

## Del problema al algoritmo

El equipo eligió detección de objetos para localizar productos y huecos en la foto. Las cajas permiten mostrar dónde encontró evidencia el modelo y aplicar las reglas a la zona evaluable. La salida del detector se combina con la región de interés, las exclusiones y los umbrales de disponibilidad. Así, un hueco detectado es un dato de entrada para la decisión de reposición.

La defensa documenta la elección de **YOLOv8n** por su tamaño y por el requisito de ejecutar el piloto en hardware accesible. El equipo limitó el detector a dos clases, **producto** y **vacío**, según la información necesaria para orientar la reposición.

### Preparación de datos y entrenamiento

1. **Unificar anotaciones.** Se seleccionaron fuentes de góndolas que anotaban productos y vacíos, entre ellas Retail Shelf Detection y Retail Shelf Object Detection. El script `backend/training/data/build_combined.py` traduce sus distintas etiquetas a las dos clases del proyecto.
2. **Separar entrenamiento, validación y prueba.** La defensa reporta 1.582 imágenes, con 1.203 para entrenamiento, 254 para validación y 125 para prueba. La partición de prueba se reservó para evaluar el detector con imágenes fuera del entrenamiento.
3. **Corregir etiquetas por lotes y ajustar el modelo.** El equipo revisó y corrigió manualmente las anotaciones en CVAT en varios lotes de 60 imágenes, que fue incorporando al conjunto de datos de forma iterativa. Los registros locales muestran que el ajuste de 10 épocas partió del mejor checkpoint de la corrida del 12 de noviembre y usó la partición de 1.203 imágenes del conjunto actualizado. La corrida de control retomó el mejor checkpoint de ese ajuste y lo entrenó 5 épocas más con el mismo conjunto. La composición exacta de los datos usados para generar el checkpoint del 12 de noviembre queda por verificar.
4. **Interpretar el resultado por clase.** La corrida de control del 23 de noviembre reportó mAP50 global de 0,712, AP50 de 0,898 para producto y de 0,526 para vacío. El desempeño en vacíos señala dónde concentrar la validación. Estas métricas evalúan la detección y localización. Evaluar si las alertas sirven para reponer requiere además medir los resultados del flujo completo.

La revisión por lotes se describe según la reconstrucción del desarrollo. Las cifras de la partición y la corrida de control provienen de la defensa del Capstone, diapositivas de datos y resultados.

## Del detector al sistema

### Backend

Separé el procesamiento visual de la coordinación del análisis. El módulo de visión recibe la imagen y las regiones, ejecuta el detector y genera los indicadores y la evidencia visual. El servicio de análisis valida la entrada, registra la ejecución y guarda el resultado. Esto permite ajustar los umbrales de clasificación sin reentrenar el modelo.

Cada análisis guarda la foto original, el contexto de captura, la configuración y la versión del detector. La inferencia se ejecuta entre transacciones cortas de PostgreSQL. Si el procesamiento falla, el análisis queda registrado como fallido. El historial recupera el resultado guardado y su evidencia.

### API

Construí una API en FastAPI para conectar la interfaz con ese servicio. `POST /api/analyze` recibe la foto, el pasillo y las regiones opcionales. Valida la solicitud, delega el procesamiento y devuelve el resultado persistido. `GET /api/analyze/{id}` permite volver a abrir ese análisis desde el historial sin ejecutar otra inferencia. El pasillo se informa con cada fotografía y el local se obtiene de la sesión, de modo que la captura no depende de registrar previamente cada góndola.

### Frontend

Primero conecté la API al frontend existente para probar el recorrido completo. Después rediseñé la interfaz en React y TypeScript alrededor de la tarea de análisis. La persona carga la foto, indica el pasillo y puede delimitar la región de interés, las exclusiones y las estructuras sobre la imagen. El resultado reúne el indicador y la evidencia visual para que pueda revisar qué se tuvo en cuenta.

```mermaid
flowchart LR
    A[Foto y pasillo] --> B[Delimitar regiones opcionales]
    B --> C[Enviar a la API]
    C --> D[Validar y registrar]
    D --> E[Detectar y calcular disponibilidad]
    E --> F[Guardar resultado y evidencia]
    F --> G[Mostrar resultado]
    F --> H[Consultar desde el historial]
```

Código de referencia: [servicio de análisis](../backend/app/services/analysis.py), [procesamiento visual](../backend/app/services/vision.py), [rutas de la API](../backend/app/api/routes.py), [cliente de la API](../src/features/analysis/api.ts) y [flujo de análisis](../src/features/analysis/AnalysisFlow.tsx).

## Resumen de decisiones del Capstone

| Etapa | Decisión documentada | Cómo se llevó al sistema |
| --- | --- | --- |
| Alcance del piloto | Implementar el encargo como análisis de fotografías fijas con dos clases de detección, producto y vacío. | Integrar las detecciones en una aplicación que estima disponibilidad visible y orienta la revisión de góndolas. |
| Diseño del análisis | Distinguir la superficie evaluable y el espacio vacío del espacio útil para reposición. | Delimitar regiones, estructuras y exclusiones por captura. Mostrar la evidencia y distinguir superficie de posiciones útiles estimadas. |
| Diseño operativo | Mantener el umbral configurable y la decisión de reposición en manos del personal. | Separar las detecciones del modelo de las reglas de clasificación y conservar la evidencia vinculada con la alerta. |
| Implementación | Ejecutar el piloto localmente y separar interfaz, API, persistencia y detector. | Integrar React y TypeScript con FastAPI, PostgreSQL y YOLO. Registrar con cada análisis la imagen, la configuración y la versión del modelo. |

Fuentes del Capstone. Definición del proyecto, historias de usuario, arquitectura local, defensa final.

## Mejora posterior al Capstone

Después del cierre del proyecto, moví la primera inferencia de YOLO al arranque del servidor para que el primer análisis de un usuario pudiera reutilizar el modelo ya cargado. El flujo siguiente describe esa versión local posterior.

### Flujo de arranque y análisis

```mermaid
flowchart TD
    A[Arranca FastAPI] --> B[Consultar el modelo YOLO registrado]
    B --> C{¿Hay un modelo registrado?}
    C -->|Sí| D[Verificar los pesos y ejecutar una inferencia de prueba]
    D --> M{¿Se completó la precarga?}
    M -->|Sí| E[Conservar el proceso del detector]
    M -->|No| F[El servidor completa el arranque]
    C -->|No| F
    E --> F
    F --> G[Recibir una foto para analizar]
    G --> H[Validar la entrada y registrar el inicio]
    H --> I[Procesar con el detector solicitado]
    I --> J{¿Se completó el análisis?}
    J -->|Sí| K[Guardar resultado y evidencia visual]
    J -->|No| L[Registrar el fallo]
```

### Decisiones técnicas de la versión local

| Decisión | Motivo y efecto |
| --- | --- |
| Ejecutar una inferencia de prueba en el arranque | Traslada el costo de inicializar el detector al inicio del servidor. El primer análisis puede reutilizar el proceso si sigue disponible y usa la misma configuración. |
| Verificar los pesos contra el registro de modelos | Vincula el análisis con una versión concreta y comprueba que el archivo coincide con el hash registrado. |
| Continuar el arranque ante errores previstos de precarga | Permite que la API inicie. Un análisis posterior vuelve a intentar usar el detector y puede informar si sigue indisponible. |
| Registrar el inicio antes de procesar la imagen | La inferencia ocurre entre transacciones. Una transacción posterior guarda el resultado y la evidencia o registra el fallo. |

## Código para revisar

| Archivo | Qué muestra |
| --- | --- |
| `backend/app/main.py` | Cuándo se ejecuta la precarga y cuándo se detiene el detector. |
| `backend/app/services/analysis.py` | Selección del modelo, verificación de pesos y registro del análisis. |
| `backend/app/vision/yolo_detector.py` | Inferencia de prueba y reutilización del proceso de YOLO. |
| `backend/app/services/vision.py` | Procesamiento de la imagen, cálculo de disponibilidad y generación de la evidencia visual. |

## Cómo medir la mejora

Medir por separado el tiempo de arranque, el primer análisis después de cada reinicio y la mediana de los análisis siguientes. Para comparar con y sin precarga, usar la misma máquina, modelo, configuración e imágenes y repetir los reinicios. La métrica interna de visión incluye el procesamiento y la generación de la superposición, mientras que el tiempo total de la petición también incluye validación y persistencia. Conviene etiquetar cada métrica al presentar resultados.
