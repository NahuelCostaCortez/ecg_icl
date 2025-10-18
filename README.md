# ICL para ECG

## 🎯 Tarea 1: Contar picos en canal simbólico

### Descripción
- **Secuencias**: 100 caracteres con alfabeto `{.|:_~}`
- **Símbolos**: 
  - `|` = pico estrecho (onda R)
  - `:` = pico ancho (onda T) 
  - `.` = línea base
  - `_` = artefacto
  - `~` = ruido
- **Objetivo**: Clasificar frecuencia cardíaca (FC) en 3 clases en función del número total de picos

### Clases de FC
- **Brady**: 4-7 picos totales (<60 bpm)
- **Normal**: 8-11 picos totales (60-100 bpm)  
- **Taqui**: 12-16 picos totales (>100 bpm)

## 📁 Estructura del repositorio

```
├── data/                        # Datos organizados por tareas
│   ├── task1/                   # Tarea 1: Texto simbólico (contar picos)
│   │   ├── config.json          # Configuración de generación
│   │   ├── icl/                 # Ejemplos para In-Context Learning
│   │   │   └── metadata.csv     # Metadata de ejemplos ICL
│   │   └── test/                # Datasets de evaluación  
│   │       ├── test_metadata.csv# Metadata del test set (balanceado)
│   │       └── test_ood_metadata.csv # Metadata del OOD set
│   ├── task2/                   # Tarea 2: Imagen 1D (señal renderizada) [futuro]
│   └── task3/                   # Tarea 3: ECGs reales [futuro]
├── src/
│   ├── __init__.py
│   ├── data/
│   │   ├── __init__.py
│   │   ├── generate_data.py     # Generador de datos sintéticos
│   │   └── loader.py            # Utilidades para cargar datos
│   ├── prompts/                 # Templates de prompts por tarea
│   │   ├── task1/
│   │   │   ├── regular/         # Clasificación directa
│   │   │   │   ├── system_prompt.txt
│   │   │   │   ├── user_prompt_zero_shot.txt
│   │   │   │   └── user_prompt_few_shot.txt
│   │   │   └── cbm/             # Concept Bottleneck Model
│   │   ├── task2/
│   │   └── task3/
│   └── utils/
│       ├── __init__.py
│       └── prompts.py           # Manejo de prompts y formateo de datos
├── scripts/
│   ├── generate/
│   │   └── generate_task1.py    # Script de generación Task 1
│   ├── eval/
│   │   └── task1_evaluation.py  # Evaluación ICL Task 1
├── notebooks/                   # Jupyter notebooks para exploración
├── README.md                    # Este archivo
└── requirements.txt             # Dependencias del proyecto
```

## 🚀 Uso

### 1. Instalar librerías
```bash
pip install -r requirements.txt
```

### 2. Activar entorno virtual (no necesario si estás en lightning.ai)
```bash
source env/bin/activate
```

### 3. Generar datos
```bash
# Generar controlando el número de samples
python scripts/generate/generate_task1.py --n-test-samples 100 --n-ood-samples 50

# Por defecto
python scripts/generate/generate_task1.py
```

### 4. Probar evaluación ICL
```bash
# Con parámetros personalizados
python scripts/eval/task1_evaluation.py --task 1 --n-shots 8 --model-name "medgemma-4b-it"

# Uso por defecto (task=1, n_shots=4, model="local-model")
python scripts/eval/task1_evaluation.py

# Solo cambiando el número de shots
python scripts/eval/task1_evaluation.py --n-shots 2
```
