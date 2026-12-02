# MINERIA-PROYECTO

## Clasificación de artículos científicos por área de conocimiento del PCIC

Proyecto final de la asignatura **Minería de Datos y sus Aplicaciones**, desarrollado mediante el proceso **KDD**: selección, preprocesamiento, transformación, minería de datos e interpretación y evaluación.

**Pregunta del proyecto:** ¿es posible predecir a qué área de conocimiento del Programa de Posgrado en Ciencia e Ingeniería de la Computación (PCIC) de la UNAM pertenece un artículo científico de computación escrito por académicos con afiliación UNAM al momento de su publicación?

Se compararon **TF-IDF** y **Qwen3-Embedding-4B**, ejecutado localmente con Ollama, como representaciones del texto. Los modelos predicen una de seis etiquetas: **CC, IA, ISBD, RS, SIAV y TC**.

## 1. Revisión rápida

Se pueden consultar las libretas con sus salidas guardadas y los archivos de resultados:

1. **Preparación y decisiones KDD:** libretas 01–03.
2. **Comparación textual, selección de metadatos y optimización:** libretas 04–07.
3. **Evaluación original sobre la actualización:** libreta 08 y [resultados de evaluación](Resultados/08_evaluacion_v1/resultados_finales.json).
4. **Diagnóstico posterior y cierre exploratorio:** libretas 09–10 y [resultados de cierre](Resultados/10_comparacion_cierre/resultados_cierre.json).

Las libretas 08–10 muestran matrices de confusión y curvas ROC.

## 2. Datos y alcance

Se integraron una base histórica de **AnaliTexGra** y una **actualización bibliográfica de 2024–2025**.

| Fuente | Filas originales artículo–autor | Registros del catálogo | Uso experimental |
|---|---:|---:|---|
| AnaliTexGra | 5255 | 3089 | 2620 para desarrollo; 469 excluidos del experimento |
| Actualización | 1151 | 519 | 519 para evaluación|
| **Total** | **6406** | **3608** | **3139 utilizados en desarrollo o evaluación** |

Los 469 registros excluidos pertenecían a grupos con varias etiquetas de área.

### Archivos iniciales

La libreta 01 se necesitan estos **tres archivos**, con sus nombres exactos:

| Archivo | Contenido y función |
|---|---|
| `Datos/UNAM_Completo.csv` | Base histórica de AnaliTexGra, con estructura artículo–autor. |
| `Datos/Canonico_FINAL.csv` | Actualización con estructura artículo–autor. |
| `Datos/Catalogo_articulos.csv` | Catálogo de las 519 publicaciones de la actualización, preparado previamente. |

`Catalogo_articulos.csv` es una entrada del proyecto: la libreta 01 comprueba sus identificadores e integra su contenido.

### Atributos estudiados

- **Objetivo:** `area`.
- **Texto:** `titulo`, `keywords` y `abstract`.
- **Metadatos:** `autores`, `anio`, `afiliacion1`, `afiliacion2` e `issn`.
- **SubArea:** descartada por estar completamente vacía en la actualización, debido al alcance definido para la extracción.
- **ISBN:** candidato inicial, descartado posteriormente al encontrar 303 valores de desarrollo en notación científica.
- **Identificadores, DOI, URL y origen:** se utilizaron para trazabilidad, agrupación o control; no como predictores del área.

`anio` es el nombre interno de la columna **Año**. Los artículos con palabras clave o resumen ausentes no se descartaron.

## 3. Organización del repositorio

Los nombres de las carpetas de datos y resultados respetan las rutas del código:

| Ruta | Contenido |
|---|---|
| `notebooks/` | Libretas 01–10 |
| `Datos/` | Los tres archivos iniciales. |
| `Datos_procesados/` | Catálogos integrados y plan de particiones. |
| `Datos_procesados/Embeddings_Qwen3/` | Cachés locales de embeddings. |
| `Figuras/` | Gráficas de distribución y disponibilidad de atributos. |
| `Resultados/` | Configuraciones, métricas, predicciones y resultados de las etapas 04–10. |

## 4. Preparación del entorno

### Versiones registradas

| Componente | Versión registrada en las libretas |
|---|---|
| Python | 3.11.18 en los metadatos de ejecución |
| scikit-learn | 1.9.1 en la salida de la libreta 03 |
| Ollama | 0.40.19 en la salida de la libreta 04 |
| Modelo de embeddings | `qwen3-embedding:4b` |


### Windows: PowerShell

Ejecutar desde la raíz del repositorio:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m ipykernel install --user --name mineria_pcic --display-name "Python (mineria_pcic)"
.\.venv\Scripts\python.exe -m jupyterlab
```

### Ollama y el modelo

Ollama se instala como una aplicación independiente desde [su sitio oficial](https://ollama.com/download). 

Con Ollama disponible, ejecutar:

```bash
ollama pull qwen3-embedding:4b
ollama list
```

La libreta 04 comprueba Ollama y el modelo incluso si los embeddings ya están guardados. La libreta 08 consulta Ollama cuando necesita generar o completar los embeddings de prueba. Las libretas 05–07 y 09–10 utilizan los archivos de embeddings existentes.

## 5. Orden de ejecución


| Orden | Libreta | Propósito | Salida principal |
|---:|---|---|---|
| 01 | `01_integracion.ipynb` | Integrar las estructuras artículo–autor y catálogo. | `Datos_procesados/Catalogo_integrado.csv` y `Catalogo_AnaliTexGra.csv` |
| 02 | `02_analisis_y_seleccion.ipynb` | Perfilado, análisis de atributos y grupos experimentales. | `Datos_procesados/Catalogo_analizado.csv` |
| 03 | `03_preparacion_experimento.ipynb` | Definir exclusiones, desarrollo, prueba y cinco folds. | `Datos_procesados/Particiones_experimento.csv` |
| 04 | `04_comparacion_textual.ipynb` | Comparar T, TK, TA y TKA con TF-IDF y Qwen. | `Resultados/04_texto_v1/` y embeddings de desarrollo |
| 05 | `05_seleccion_metadatos.ipynb` | Medir el aporte individual de los metadatos. | `Resultados/05_metadatos_v1/` |
| 06 | `06_combinacion_atributos.ipynb` | Comparar los 32 subconjuntos de cinco metadatos. | `Resultados/06_combinaciones_v1/` |
| 07 | `07_optimizacion_finalistas.ipynb` | Optimizar C de SVM y el peso de metadatos. | `Resultados/07_optimizacion_v1/` |
| 08 | `08_evaluacion_final.ipynb` | Evaluar los finalistas sobre la actualización; métricas y ROC. | `Resultados/08_evaluacion_v1/` y embeddings de prueba |
| 09 | `09_generalizacion.ipynb` | Diagnosticar la caída de generalización y retirar metadatos. | `Resultados/09_generalizacion_v1/` |
| 10 | `10_comparacion_final.ipynb` | Comparar SVM, logística, Random Forest, Extra Trees y MLP. | `Resultados/10_comparacion_cierre/` |


### Embeddings locales

La libreta 04 genera en `Datos_procesados/Embeddings_Qwen3/`:

```text
qwen_T.npz
qwen_TK.npz
qwen_TA.npz
qwen_TKA.npz
```

La libreta 08 genera `qwen_TKA_prueba.npz`. Se usan vectores de 2560 dimensiones y una configuración de contexto de 8192. 

## 6. Diseño experimental

- **Unidad de análisis:** registro de artículo del catálogo. Los registros relacionados se mantienen dentro del mismo grupo experimental.
- **Desarrollo:** 2620 registros históricos; validación con `StratifiedGroupKFold`, cinco folds y semilla 42.
- **Evaluación externa original:** 519 registros de la actualización, reservados hasta la etapa 08.
- **Métrica principal:** F1 macro, acompañada de exactitud, precisión, exhaustividad, matrices de confusión y AUC ROC de una clase frente al resto.
- **Variantes textuales:** T = título; TK = título y palabras clave; TA = título y resumen; TKA = título, palabras clave y resumen.

En la comparación inicial se utilizaron regresión logística, Naive Bayes, KNN, árbol y SVM. Naive Bayes fue multinomial para TF-IDF y gaussiano para Qwen. En el cierre se compararon SVM, regresión logística, Random Forest, Extra Trees y MLP con TKA.

## 7. Resultados principales

### Validación interna y evaluación original

Los finalistas de 07 utilizaron TKA, autores, año, afiliación 1, afiliación 2 e ISSN, con SVM lineal, `C=1` y peso de metadatos igual a 1.

| Representación | F1 macro de validación interna | F1 macro externo en 08 | Exactitud externa |
|---|---:|---:|---:|
| TF-IDF | 0.7285 | 0.2973 | 38.15 % |
| Qwen | 0.7302 | 0.3095 | 40.46 % |

### Comparación exploratoria de cierre

F1 macro sobre los mismos 519 registros de la actualización, utilizando TKA:

| Clasificador | TF-IDF | Qwen |
|---|---:|---:|
| SVM lineal | 0.3794 | 0.3724 |
| Regresión logística | **0.4232** | **0.4503** |
| Random Forest | 0.3494 | 0.4337 |
| Extra Trees | 0.3265 | 0.4124 |
| MLP | 0.3823 | 0.3725 |


**Qwen + TKA + regresión logística** obtuvo el mayor F1 macro observado: **0.4503**, con **254 aciertos de 519**, **48.94 % de exactitud** y **0.7765 de AUC macro**. Qwen con Random Forest logró más aciertos —265—, pero menor F1 macro —0.4337—. Se conservó F1 macro como criterio principal.

El AUC de 0.7765 no significa un 77.65 % de artículos correctamente clasificados.

### Alcance de las conclusiones

La evaluación de **08** corresponde a los finalistas seleccionados hasta ese momento. Las etapas **09 y 10 son exploratorias**, porque sus decisiones se tomaron después de conocer esa evaluación, aunque el ajuste de los modelos siguió utilizando el conjunto de desarrollo.

La selección reutilizó los mismos folds y no empleó validación cruzada anidada. Las fuentes difieren en periodos, proporciones de áreas y cobertura de metadatos. La caída de desempeño no demuestra por sí sola que el sobreajuste sea su única causa. 
