# MINERIA-PROYECTO

## Clasificación de artículos científicos por área de conocimiento del PCIC

Proyecto final de la asignatura **Minería de Datos y sus Aplicaciones**, desarrollado mediante el proceso **KDD**: selección, preprocesamiento, transformación, minería de datos e interpretación y evaluación.

**Pregunta del proyecto:** ¿es posible predecir a qué área de conocimiento del Programa de Posgrado en Ciencia e Ingeniería de la Computación (PCIC) de la UNAM pertenece un artículo científico de computación escrito por académicos con afiliación UNAM al momento de su publicación?

Se compararon **TF-IDF** y **Qwen3-Embedding-4B**, ejecutado localmente con Ollama, como representaciones del texto. Los modelos predicen una de seis etiquetas: **CC, IA, ISBD, RS, SIAV y TC**.

**Estado:** experimentación concluida. El mejor F1 macro observado en la comparación exploratoria de cierre fue **0.4503**, con **Qwen + título, palabras clave y resumen + regresión logística**. Este resultado debe interpretarse junto con las limitaciones descritas más adelante.

El repositorio es **privado** y conserva los datos bibliográficos y los resultados necesarios para la revisión académica. Los embeddings y los modelos serializados se mantienen fuera del seguimiento de Git y se generan mediante las libretas.

## 1. Revisión rápida

Para revisar el trabajo no es necesario volver a entrenar los modelos ni instalar Ollama. Se pueden consultar las libretas con sus salidas guardadas y los archivos de resultados:

1. **Preparación y decisiones KDD:** libretas 01–03.
2. **Comparación textual, selección de metadatos y optimización:** libretas 04–07.
3. **Evaluación original sobre la actualización:** libreta 08 y [resultados de evaluación](Resultados/08_evaluacion_v1/resultados_finales.json).
4. **Diagnóstico posterior y cierre exploratorio:** libretas 09–10 y [resultados de cierre](Resultados/10_comparacion_cierre/resultados_cierre.json).

Las libretas 08–10 muestran matrices de confusión y curvas ROC. En las versiones ejecutadas, `GUARDAR_FIGURAS = False`: las gráficas quedan visibles en las salidas de Jupyter, pero los PNG externos de esas etapas solo se crean si se activa esa opción.

## 2. Datos y alcance

Se integraron una base histórica de **AnaliTexGra** y una **actualización bibliográfica de 2024–2025**, revisada manualmente durante la preparación del proyecto.

| Fuente | Filas originales artículo–autor | Registros del catálogo | Uso experimental |
|---|---:|---:|---|
| AnaliTexGra | 5255 | 3089 | 2620 para desarrollo; 469 excluidos del experimento |
| Actualización | 1151 | 519 | 519 para evaluación externa |
| **Total** | **6406** | **3608** | **3139 utilizados en desarrollo o evaluación** |

Los 469 registros excluidos pertenecían a grupos con varias etiquetas de área. Se conservaron en el catálogo y se documentó su exclusión en el plan de particiones. La exclusión restringe el experimento a una sola etiqueta por grupo; no demuestra que todos esos registros sean errores.

La separación fue **por fuente**, con diferencias temporales. AnaliTexGra incluye registros de 2024; por ello, no se presenta como una partición temporal estricta.

### Archivos iniciales

Para reproducir desde la libreta 01 se necesitan estos **tres archivos**, con sus nombres exactos:

| Archivo | Contenido y función |
|---|---|
| `Datos/UNAM_Completo.csv` | Base histórica de AnaliTexGra, con estructura artículo–autor. |
| `Datos/Canonico_FINAL.csv` | Actualización con estructura artículo–autor; se utiliza también para recuperar metadatos. |
| `Datos/Catalogo_articulos.csv` | Catálogo de las 519 publicaciones de la actualización, preparado previamente. |

`Catalogo_articulos.csv` es una entrada del proyecto: la libreta 01 comprueba sus identificadores e integra su contenido, pero no lo reconstruye a partir de los otros dos archivos. Una descarga con sufijos como `(1)` debe colocarse con el nombre que espera el código.

### Atributos estudiados

- **Objetivo:** `area`.
- **Texto:** `titulo`, `keywords` y `abstract`.
- **Metadatos evaluados:** `autores`, `anio`, `afiliacion1`, `afiliacion2` e `issn`.
- **SubArea:** descartada por estar completamente vacía en la actualización, debido al alcance definido para la extracción.
- **ISBN:** candidato inicial, descartado posteriormente al encontrar 303 valores de desarrollo en notación científica.
- **Identificadores, DOI, URL y origen:** se utilizaron para trazabilidad, agrupación o control; no como predictores del área.

`anio` es el nombre interno de la columna **Año**. Los artículos con palabras clave o resumen ausentes no se descartaron por ese motivo ni se completaron con texto inventado.

## 3. Organización del repositorio

Los nombres de las carpetas de datos y resultados respetan las rutas del código:

| Ruta | Contenido |
|---|---|
| `README.md` | Descripción, procedimiento y guía de ejecución. |
| `requirements.txt` | Dependencias de Python. |
| `.gitignore` | Exclusión de entornos, archivos temporales y binarios generados. |
| `.gitattributes` | Tratamiento de saltos de línea; conservación de los bytes de los CSV. |
| `notebooks/` | Libretas 01–10. Puede conservarse otro nombre de carpeta de primer nivel. |
| `Datos/` | Los tres archivos iniciales. |
| `Datos_procesados/` | Catálogos integrados y plan de particiones. |
| `Datos_procesados/Embeddings_Qwen3/` | Cachés locales de embeddings; excluidos de Git. |
| `Figuras/` | Gráficas de distribución y disponibilidad de atributos. |
| `Resultados/` | Configuraciones, métricas, predicciones y resultados de las etapas 04–10. |

**Las libretas usan rutas como `../Datos` y `../Resultados`.** Deben permanecer juntas en una subcarpeta de primer nivel. El directorio de trabajo del kernel debe ser esa carpeta; no se debe ejecutar el código desde la raíz ni anidar las libretas un nivel adicional sin ajustar las rutas.

Para comprobarlo desde una celda:

```python
from pathlib import Path

print("Carpeta de trabajo:", Path.cwd())
print("Carpeta de datos disponible:", Path("../Datos").is_dir())
```

Se deben conservar las mayúsculas de `Datos`, `Datos_procesados`, `Figuras` y `Resultados`.

## 4. Preparación del entorno

### Versiones registradas

| Componente | Versión registrada en las libretas |
|---|---|
| Python | 3.11.18 en los metadatos de ejecución |
| scikit-learn | 1.9.1 en la salida de la libreta 03 |
| Ollama | 0.40.19 en la salida de la libreta 04 |
| Modelo de embeddings | `qwen3-embedding:4b` |

Se recomienda **Python 3.11** para mantener la misma rama del entorno registrado. `requirements.txt` fija la versión observada de scikit-learn; los demás paquetes tienen intervalos de versiones porque no se conservó un inventario completo del entorno original. Por ello, este archivo no constituye un bloqueo exacto de todas las dependencias.

Si ya se conserva el entorno con el que se obtuvieron los resultados, se puede seguir utilizando. Los comandos siguientes permiten crear un entorno nuevo.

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

Estos comandos usan directamente el Python del entorno y no necesitan activar un script de PowerShell. En JupyterLab, abrir la carpeta de libretas y seleccionar el kernel **Python (mineria_pcic)**. Para volver a abrir JupyterLab basta ejecutar la última línea.

### Linux o macOS

Con Python 3.11 instalado, ejecutar desde la raíz:

```bash
python3.11 -m venv .venv
.venv/bin/python -m pip install --upgrade pip
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m pip check
.venv/bin/python -m ipykernel install --user --name mineria_pcic --display-name "Python (mineria_pcic)"
.venv/bin/python -m jupyterlab
```

### Ollama y el modelo

Ollama se instala como una aplicación independiente desde [su sitio oficial](https://ollama.com/download). No se instala con `requirements.txt`.

Con Ollama disponible, ejecutar:

```bash
ollama pull qwen3-embedding:4b
ollama list
```

Las libretas esperan el servicio en **`http://127.0.0.1:11434`**. En Windows debe estar abierta la aplicación. Si no hay un servicio activo, se puede iniciarlo en otra terminal con:

```bash
ollama serve
```

El código consulta la API local con `urllib.request`, que pertenece a Python. No requiere los paquetes Python `ollama`, `requests`, `torch` ni `transformers`.

La libreta 04 comprueba Ollama y el modelo incluso si los embeddings ya están guardados. La libreta 08 consulta Ollama cuando necesita generar o completar los embeddings de prueba. Las libretas 05–07 y 09–10 utilizan los archivos de embeddings existentes.

## 5. Orden de ejecución

Ejecutar cada libreta de arriba abajo, con un kernel reiniciado, y continuar cuando termine sin errores. Los nombres siguientes corresponden a las versiones ejecutadas; se omiten sufijos de descarga como `(1)` o `(2)`.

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

### Archivos intermedios que se reutilizan

La carpeta `Resultados/` también contiene entradas de etapas posteriores. Se deben conservar, en particular:

- **04:** `configuracion.json` y `metricas_folds.csv`.
- **05:** `configuracion.json`, `metricas_folds.csv` y `predicciones_validacion.csv`.
- **06:** `resultados_combinaciones.json` y `finalistas.csv`.
- **07:** `resultados_optimizacion.json`.
- **08:** `predicciones_prueba.csv`.

Los nombres se repiten entre etapas, por lo que sus archivos deben mantenerse dentro de la subcarpeta correspondiente. Los JSON de combinaciones y optimización permiten reutilizar evaluaciones ya calculadas.

### Embeddings locales

La libreta 04 genera en `Datos_procesados/Embeddings_Qwen3/`:

```text
qwen_T.npz
qwen_TK.npz
qwen_TA.npz
qwen_TKA.npz
```

La libreta 08 genera `qwen_TKA_prueba.npz`. Se usan vectores de 2560 dimensiones y una configuración de contexto de 8192. Qwen permanece preentrenado y fijo, sin ajuste fino con las etiquetas del proyecto.

Estos archivos se conservan localmente. Después de clonar el repositorio, la ejecución de las etapas correspondientes los genera de nuevo. La libreta 10 puede ejecutarse directamente solo si ya están disponibles el catálogo analizado, las particiones, la configuración de 04 y los dos cachés TKA compatibles; esto no reproduce por sí solo la selección anterior.

## 6. Diseño experimental

- **Unidad de análisis:** registro de artículo del catálogo. Los registros relacionados se mantienen dentro del mismo grupo experimental.
- **Desarrollo:** 2620 registros históricos; validación con `StratifiedGroupKFold`, cinco folds y semilla 42.
- **Evaluación externa original:** 519 registros de la actualización, reservados hasta la etapa 08.
- **Métrica principal:** F1 macro, acompañada de exactitud, precisión, exhaustividad, matrices de confusión y AUC ROC de una clase frente al resto.
- **Variantes textuales:** T = título; TK = título y palabras clave; TA = título y resumen; TKA = título, palabras clave y resumen.
- **Transformaciones aprendidas:** TF-IDF, codificadores categóricos y escalador del año se ajustan solo con el entrenamiento de cada fold; después se aplican a validación.
- **Selección de metadatos:** primero se estudia su aporte individual y después los 32 subconjuntos posibles. Se reutilizan resultados para evitar repetir ajustes.

En la comparación inicial se utilizaron regresión logística, Naive Bayes, KNN, árbol y SVM. Naive Bayes fue multinomial para TF-IDF y gaussiano para Qwen. En el cierre se compararon SVM, regresión logística, Random Forest, Extra Trees y MLP con TKA.

## 7. Resultados principales

### Validación interna y evaluación original

Los finalistas de 07 utilizaron TKA, autores, año, afiliación 1, afiliación 2 e ISSN, con SVM lineal, `C=1` y peso de metadatos igual a 1.

| Representación | F1 macro de validación interna | F1 macro externo en 08 | Exactitud externa |
|---|---:|---:|---:|
| TF-IDF | 0.7285 | 0.2973 | 38.15 % |
| Qwen | 0.7302 | 0.3095 | 40.46 % |

Fuentes: [optimización](Resultados/07_optimizacion_v1/resultados_optimizacion.json) y [evaluación original](Resultados/08_evaluacion_v1/resultados_finales.json).

Los valores internos proceden de validación cruzada, no de evaluar las mismas filas usadas para ajustar cada modelo. El descenso externo evidencia una dificultad de generalización entre fuentes. Después de observarlo, retirar los metadatos elevó el F1 macro externo de SVM a 0.3794 con TF-IDF y a 0.3724 con Qwen.

### Comparación exploratoria de cierre

F1 macro sobre los mismos 519 registros de la actualización, utilizando TKA:

| Clasificador | TF-IDF | Qwen |
|---|---:|---:|
| SVM lineal | 0.3794 | 0.3724 |
| Regresión logística | **0.4232** | **0.4503** |
| Random Forest | 0.3494 | 0.4337 |
| Extra Trees | 0.3265 | 0.4124 |
| MLP | 0.3823 | 0.3725 |

Fuente: [resultados de cierre](Resultados/10_comparacion_cierre/resultados_cierre.json). Las [predicciones por artículo](Resultados/10_comparacion_cierre/predicciones_cierre.csv) permiten comprobar los aciertos y errores.

**Qwen + TKA + regresión logística** obtuvo el mayor F1 macro observado: **0.4503**, con **254 aciertos de 519**, **48.94 % de exactitud** y **0.7765 de AUC macro**. Qwen con Random Forest logró más aciertos —265—, pero menor F1 macro —0.4337—. Se conservó F1 macro como criterio principal.

El AUC de 0.7765 no significa un 77.65 % de artículos correctamente clasificados. El desempeño por área y las matrices de confusión se encuentran en la libreta y en el JSON de cierre.

### Alcance de las conclusiones

La evaluación de **08** corresponde a los finalistas seleccionados hasta ese momento sobre una fuente inicialmente reservada. Las etapas **09 y 10 son exploratorias**, porque sus decisiones se tomaron después de conocer esa evaluación, aunque el ajuste de los modelos siguió utilizando el conjunto de desarrollo.

La selección reutilizó los mismos folds y no empleó validación cruzada anidada. Las fuentes difieren en periodos, proporciones de áreas y cobertura de metadatos. La caída de desempeño no demuestra por sí sola que el sobreajuste sea su única causa. El candidato de cierre es el mejor observado en estos experimentos; su F1 no constituye una nueva estimación independiente de rendimiento futuro.

## 8. Conservación y reproducción

Se mantienen en el repositorio privado las libretas con las salidas de la entrega, los CSV de datos, las particiones, las configuraciones, las predicciones y los resultados. Así se puede revisar el procedimiento sin regenerar todos los cálculos.

El `.gitignore` excluye entornos virtuales, archivos temporales, embeddings (`.npz`, `.npy`), modelos serializados (`.joblib`, `.pkl`) y pesos de modelos locales. No excluye de forma general los CSV, JSON, libretas, figuras o documentos. No elimina archivos que ya estén rastreados por Git.

A partir de su incorporación, `.gitattributes` evita que Git convierta automáticamente los saltos de línea de los CSV. Esto es pertinente porque el plan de particiones registra una huella SHA-256 de los bytes del catálogo analizado. La regla conserva los archivos; no reconstruye versiones previamente alteradas.

Para mantener la correspondencia de los experimentos:

- Conservar juntos el catálogo analizado, sus particiones y los resultados de la misma ejecución.
- Mantener los embeddings asociados a esos mismos identificadores y textos; no mezclar cachés de otras versiones.
- Conservar los resultados de entrega antes de repetir experimentos: las libretas pueden reutilizar o sobrescribir archivos con los mismos nombres.
- Registrar el entorno completo, si todavía se dispone del que produjo los resultados.

Para este último punto, desde la raíz y usando **ese mismo entorno** en PowerShell:

```powershell
.\.venv\Scripts\python.exe -m pip freeze | Set-Content -Encoding UTF8 requirements.lock.txt
```

`requirements.lock.txt` es opcional y debe generarse a partir de las versiones realmente instaladas. Si se obtiene de un entorno nuevo, documenta ese entorno nuevo, no reconstruye el original. No es necesario volver a entrenar los modelos para exportar esta información.

En la libreta 08, `GUARDAR_MODELOS = False`. El archivo opcional `modelos_finales.joblib`, si se activa su guardado, corresponde a los finalistas SVM de esa etapa; no representa al candidato Qwen con regresión logística de 10. El proyecto entrega el experimento y sus resultados; no incluye una API o interfaz de predicción independiente.

## 9. Referencias técnicas

- Fayyad, U., Piatetsky-Shapiro, G. y Smyth, P. (1996). [Knowledge Discovery and Data Mining: Towards a Unifying Framework](https://cdn.aaai.org/KDD/1996/KDD96-014.pdf).
- [Python: creación de entornos virtuales](https://docs.python.org/3.11/library/venv.html).
- [IPython: instalación de kernels](https://ipython.readthedocs.io/en/stable/install/kernel_install.html).
- [Scikit-learn 1.9.1 en PyPI](https://pypi.org/project/scikit-learn/1.9.1/) y [recomendaciones sobre evaluación y fuga de información](https://scikit-learn.org/stable/common_pitfalls.html).
- [Qwen3-Embedding-4B: ficha del modelo](https://huggingface.co/Qwen/Qwen3-Embedding-4B).
- [Ollama: modelo local](https://ollama.com/library/qwen3-embedding:4b) y [API de embeddings](https://docs.ollama.com/api/embed).
- [Git: archivos ignorados](https://git-scm.com/docs/gitignore) y [atributos y saltos de línea](https://git-scm.com/docs/gitattributes).
