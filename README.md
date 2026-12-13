# Informe de Machine Learning

Comparamos redes neuronales y árboles de decisión para predecir la etiqueta `Depression` del conjunto de datos del curso. La etiqueta indica presencia o ausencia de síntomas depresivos según el estudio.

## Ejecutar los notebooks

1. Usar Python 3.11 o superior y abrir una terminal en esta carpeta.
2. Poner el `depression.csv` suministrado con el enunciado junto a los notebooks. Si se conserva la estructura original con esta carpeta dentro de la carpeta del enunciado, se puede usar el CSV que ya está un nivel arriba.
3. Crear el entorno e iniciar Jupyter.

### Windows (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m notebook
```

### Linux o macOS

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m notebook
```

Abrir cualquiera de los dos notebooks y ejecutar sus celdas de arriba abajo con el kernel de Python del entorno.

## Preparación común

- Ambos notebooks cargan las mismas ocho variables de entrada y separan la etiqueta `Depression`.
- La división aleatoria usa 80 % para entrenamiento y 20 % para prueba, estratificados por la etiqueta, con `random_state=42`. Usar el mismo CSV original en los dos notebooks para conservar la partición.
- El preprocesamiento aplica `StandardScaler` a edad, promedio acumulado y horas de estudio o trabajo. Las cinco variables restantes se codifican con `OneHotEncoder`.
- La sección final de cada notebook muestra cómo incorporar el preprocesamiento al `Pipeline` de cada modelo. El ajuste usa solo entrenamiento y el accuracy se calcula sobre prueba.

## Continuación del trabajo

| Notebook | Experimento inicial | Variaciones |
| --- | --- | --- |
| `01_redes_neuronales.ipynb` | Issue 2 · Cinco topologías de red | Issue 4 · Dos valores de un hiperparámetro de la red ganadora |
| `02_arboles_decision.ipynb` | Issue 3 · Diez árboles con profundidades de 1 a 10 | Issue 5 · Dos valores de un hiperparámetro del árbol ganador y verificación de la entrega |

Los issues 2 y 3 pueden avanzar en paralelo. Los issues 4 y 5 parten de los resultados de su notebook respectivo.
