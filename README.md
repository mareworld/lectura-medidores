# Lectura automática de medidores de luz con Teachable Machine

Proyecto final de **Inteligencia Artificial Aplicada (2026-2)** – Facultad de Ingeniería, Universidad de Lima.
Tema 14 del Anexo 01: *Lectura automática de medidores* (leer el consumo desde una foto del medidor).

**Integrantes:** _(completar con los nombres del grupo)_

## Qué hace el proyecto

1. Un modelo de **Teachable Machine** (clasificación de imágenes) reconoce **un dígito por vez** (clases 0–9).
2. El código en Python separa los dígitos de la foto del medidor y los lee de izquierda a derecha, de dos formas:
   - **Método A (cajas del dataset):** recorta cada dígito con las cajas anotadas en `_annotations.coco.json`.
   - **Método B (corte fijo):** recorta el visor completo y lo divide en partes iguales, una por dígito.
3. Se compara la lectura obtenida con la lectura real de cada foto (`lecturas_reales.csv`).

## Resultados obtenidos

| Evaluación | Resultado |
|---|---|
| Dígitos individuales (750 recortes de test) | 70.0 % de acierto |
| Lectura completa, método A (157 fotos) | 26.8 % |
| Lectura completa, método B (157 fotos) | 15.3 % |

Los resultados detallados están en la carpeta `Jupyter - Resultados/`.

## Estructura del repositorio

```
Codigo/                                        <- AQUÍ se ejecuta todo
  Prototipo (1).ipynb                            Notebook con el código
  keras_model.h5, labels.txt                     Modelo exportado de Teachable Machine
  digitos_teachable.zip                          Dígitos recortados (train y test)
  Medidores reales.zip                           Las fotos de los medidores
  _annotations.coco.json                         Cajas de cada dígito (anotaciones COCO)
  lecturas_reales.csv                            Lectura real de las 157 fotos de evaluación
Cortes del Dataset/                            Anotaciones y README original del dataset
Jupyter - Medidores reales/                    Fotos de los medidores (descomprimidas)
Jupyter - Resultados/                          resultados - digitos.csv, resultados - medidores.csv
Teachable Machine - Entrenamiento del modelo/  Dígitos usados para entrenar (carpetas 0–9)
Teachable Machine - Prueba del modelo por digito/  Dígitos usados para el test (carpetas 0–9)
Teachable Machine - Keras/                     Copia del modelo exportado
```

Las carpetas fuera de `Codigo/` son material de apoyo (evidencia del entrenamiento y las pruebas); para ejecutar el código solo se necesita `Codigo/`.

## Requisitos

Entorno usado: **Python 3.12**, con las siguientes librerías (versiones con las que se desarrolló):

| Librería | Versión |
|---|---|
| tensorflow | 2.21.0 |
| tf_keras | 2.21.0 |
| opencv-python | 5.1 |
| numpy | 2.5 |
| pandas | 2.3 |
| matplotlib | 3.10 |

Instalación:

```bash
pip install tensorflow tf_keras opencv-python numpy pandas matplotlib
```

> **Importante:** el modelo de Teachable Machine (`.h5`) se carga con Keras 2. Por eso el código define
> `os.environ["TF_USE_LEGACY_KERAS"] = "1"` **antes** de importar TensorFlow. No cambies ese orden.

## Cómo ejecutarlo

1. Descarga o clona el repositorio.
2. Abre una terminal **dentro de la carpeta `Codigo/`** (el notebook busca los archivos en su propia carpeta).
3. Abre Jupyter y el notebook:
   ```bash
   jupyter notebook "Prototipo (1).ipynb"
   ```
4. Ejecuta las celdas **de arriba hacia abajo**. El notebook descomprime por sí mismo `digitos_teachable.zip` y `Medidores reales.zip` (no hace falta descomprimirlos antes).
5. Orden de lo que hace el notebook:
   1. Carga el modelo (`keras_model.h5`) y las etiquetas (`labels.txt`).
   2. Evalúa los 750 dígitos de test: exactitud total, exactitud por dígito y matriz de confusión (`resultados_digitos.csv`).
   3. Muestra los dígitos donde más se confundió el modelo.
   4. Lee las 157 fotos con los métodos A y B y calcula el porcentaje de lecturas completas correctas (`resultados_lectura.csv`).
   5. Muestra fotos completas que el modelo leyó mal y bien (cajas verdes = acierto, rojas = error).

**Nota sobre rutas:** las fotos quedan en `medidores_reales/Medidores reales` después de descomprimir. Si una celda
usa otra ruta (por ejemplo `fotos/Medidores reales`), es una prueba anterior y debe omitirse.

## Datos y atribución

- **Fotos y anotaciones:** dataset *meter-reading* de Roboflow Universe (usuario *ese-hi*),
  <https://universe.roboflow.com/ese-hi/meter-reading-tdkan>, licencia **CC BY 4.0**.
  El detalle está en `Cortes del Dataset/README.dataset.txt` y `README.roboflow.txt`.
- **Modelo:** entrenado en Teachable Machine (<https://teachablemachine.withgoogle.com/>) con los dígitos de `Teachable Machine - Entrenamiento del modelo/` (3 175 imágenes).

## Uso de inteligencia artificial

El código del notebook fue desarrollado con asistencia de IA (Claude, de Anthropic), tal como se declara en la introducción del informe.
La redacción del informe es de los integrantes del grupo.
