# Modelo de detección de riesgo de ataques cardiacos mediante formulario
**Por:** Darwin Montaño  
**Curso:** Herramientas para Inteligencia Artificial  

---

<!--- Índice -->
## 📑 Contenidos

- [1. Introducción](#1-introducción)  
- [2. Marco Teórico](#2-marco-teórico)  
- [3. Descripción del Dataset](#3-descripción-del-dataset)  
- [4. Descripción de los Pasos Realizados](#4-descripción-de-los-pasos-realizados)  
  - [4.1 Análisis Exploratorio de las Variables](#41-análisis-exploratorio-de-las-variables)  
  - [4.2 Entrenamiento y Selección de Modelo con MLflow](#42-entrenamiento-y-selección-de-modelo-con-mlflow)  
  - [4.3 Desarrollo de la Aplicación Web con Flask](#43-desarrollo-de-la-aplicación-web-con-flask)  
- [5. Visualizaciones Generadas](#5-visualizaciones-generadas)  
  - [5.1 Mapa de Calor de la Matriz de Correlaciones](#51-mapa-de-calor-de-la-matriz-de-correlaciones)  
  - [5.2 Distribución de Ataques Cardíacos](#52-distribución-de-ataques-cardiacos)  
  - [5.3 Distribución de Resultados por Género](#53-distribución-de-resultados-por-género)  
  - [5.4 Casos Positivos y Negativos por Grupo de Edad](#54-casos-positivos-y-negativos-por-grupo-de-edad)  
  - [5.5 Página de Predicción (Vista Principal)](#55-página-de-predicción-vista-principal)  
  - [5.6 Página de Histórico de Predicciones](#56-página-de-histórico-de-predicciones)  
- [6. Conclusiones](#6-conclusiones)  
- [7. Bibliografía](#7-bibliografía)  

---

## 1. Introducción

Las enfermedades cardiovasculares son la principal causa de mortalidad a nivel global, y con el envejecimiento de la población su impacto continúa en aumento. En muchos casos, un diagnóstico precoz puede marcar la diferencia entre la vida y la muerte, pero los métodos tradicionales requieren equipos y sobre todo personal especializado. Esto genera una barrera de acceso para gran parte de la población.

Para abordar este reto, hemos desarrollado una aplicación web basada en Flask que emplea técnicas de inteligencia artificial para estimar el riesgo de sufrir un ataque cardíaco. A partir de datos clínicos básicos —género, edad, marcadores bioquímicos como CK-MB y troponina, frecuencia y presión arterial, y nivel de glucosa en sangre— el sistema procesa la información en tiempo real y devuelve una predicción binaria (“Con riesgo” o “Sin riesgo”). Cada predicción queda almacenada en un histórico que permite el seguimiento longitudinal del paciente y el análisis de tendencias mediante visualizaciones interactivas.

---

## 2. Marco Teórico

En este proyecto se han integrado diversas tecnologías y librerías, cada una especializada en una parte del flujo de trabajo:

**Flask**  
Es un micro‐framework de Python para el desarrollo de aplicaciones web. Su simplicidad y flexibilidad permiten definir rutas, manejar formularios y renderizar plantillas HTML con Jinja2, lo que facilita la construcción de una interfaz ligera y altamente personalizable (Pallets Projects, s.f.).

**Pandas**  
Biblioteca para la manipulación y análisis de datos en Python. Con pandas cargamos los archivos CSV en estructuras DataFrame, limpiamos valores faltantes y preprocesamos los datos de forma eficiente (The pandas development team, 2023).

**Scikit-learn**  
Conjunto de herramientas de Machine Learning en Python. En este proyecto empleamos:
- **StandardScaler** para normalizar variables numéricas (medias cero, varianzas unitarias).  
- **RandomForestClassifier** como algoritmo predictivo, por su robustez ante datos mixtos y su capacidad para capturar interacciones no lineales (Pedregosa et al., 2011).

**MLflow**  
Plataforma de código abierto para el registro, seguimiento y despliegue de experimentos de ML. Usamos MLflow para guardar parámetros, métricas (accuracy, F1-score) y versiones del modelo, y para cargar el modelo entrenado desde el servidor de tracking en la aplicación Flask (MLflow Contributors, s.f.).

**Matplotlib (backend “Agg”)**  
Librería estándar de Python para la creación de gráficos. Configuramos el backend “Agg” para renderizar imágenes en PNG de forma no interactiva en servidor, lo que nos permite generar y guardar los gráficos de resultados sin necesidad de entorno gráfico (Hunter, 2007).

**HTML y CSS**  
Lenguajes de marcado y estilos para la interfaz de usuario. Con HTML5 y CSS3 maquetamos el formulario y las páginas de resultados, aplicando gradientes de fondo y contenedores semitransparentes que mejoran la experiencia visual (World Wide Web Consortium, 2014; 2018).

---

## 3. Descripción del Dataset

Este proyecto utiliza el conjunto de datos “Heart Attack Dataset” disponible en Kaggle, recopilado en el Zheen Hospital de Erbil (Irak) entre enero y mayo de 2019. Consta de 1 319 registros de pacientes, cada uno con las siguientes variables: **Gender** (1=Hombre, 0=Mujer), **Age** (años), **Heart rate** (latidos por minuto), **Systolic blood pressure** y **Diastolic blood pressure** (mmHg), **Blood sugar** (mg/dL), **CK-MB** y **Troponin** (ng/mL), así como la etiqueta **Result** (positive/negative). En el origen del dataset, la glucosa se codificó de forma binaria (1 si >120 mg/dL, 0 si ≤120 mg/dL) y el resultado positivo se asoció a un ataque cardíaco (1) versus ninguno (0) (Mohammadinia, 2025).

Para entrenar nuestro modelo, seleccionamos únicamente las variables numéricas —edad, frecuencia cardíaca, presión sistólica, presión diastólica, glucosa en sangre, CK-MB y troponina— y las normalizamos con **StandardScaler** para garantizar medias cero y varianzas unitarias. A partir de estos atributos, el **RandomForestClassifier** aprende a predecir la etiqueta binaria “Con riesgo” o “Sin riesgo” de sufrir un ataque cardíaco en tiempo real, mientras que todas las predicciones quedan registradas en un histórico para su posterior análisis.

---

## 4. Descripción de los Pasos Realizados

### 4.1 Análisis Exploratorio de las Variables 
 
El primer paso consistió en un Análisis Exploratorio de Datos (EDA) para comprender la estructura y calidad del conjunto original. Para ello cargamos por separado el archivo CSV de variables categóricas y el script SQL que contenía las variables numéricas en una base de datos SQLite en memoria. Tras ejecutar el script, se extraen las dos tablas y se unen por la columna `patient_id` para formar un único DataFrame. A continuación verificamos los tipos de dato de cada columna, detectamos y contabilizamos posibles valores nulos y, una vez limpio, exportamos el DataFrame resultante a un nuevo CSV. Sobre este CSV ya definitivo realizamos diversas visualizaciones —graficas de pastel, gráficos de barras y mapas de calor de correlaciones— que nos permitieron identificar distribuciones atípicas, sesgos y relaciones iniciales con la etiqueta de “ataque” o “no ataque”.

### 4.2 Entrenamiento y Selección de Modelo con MLflow  

Con el conjunto de datos preparado, pasamos a entrenar un modelo de clasificación binaria. Elegimos **RandomForestClassifier** de scikit-learn por su capacidad para manejar variables mixtas y capturar patrones no lineales sin excesiva sintonía de parámetros. Utilizamos `LabelEncoder` para transformar la variable objetivo, `StandardScaler` para normalizar las características numéricas y `train_test_split` (80/20 con estratificación) para evaluar de manera fiable el desempeño. Definimos un diccionario de hiperparámetros (número de árboles, profundidad máxima, mínimo de muestras por división, etc.) y abrimos una corrida en MLflow; allí registramos cada parámetro, calculamos métricas de precisión y F1-score, y almacenamos el modelo entrenado. Este proceso se repitió variando los hiperparámetros hasta maximizar el accuracy en el conjunto de prueba. Finalmente, desde la interfaz de MLflow comparábamos las ejecuciones y seleccionábamos la versión del modelo con mejor desempeño para su posterior despliegue, en este caso se eligio un modelo con una precisión de 98,5%.

| Clase            | Precisión | Recall | F1-score | Support |
|------------------|:---------:|:------:|:--------:|--------:|
| Negative         |   0.98    |  0.98  |   0.98   |   102   |
| Positive         |   0.99    |  0.99  |   0.99   |   162   |
| **Accuracy**     |           |        | **0.98** |   264   |
| **Macro avg**    |   0.98    |  0.98  |   0.98   |   264   |
| **Weighted avg** |   0.98    |  0.98  |   0.98   |   264   |


### 4.3 Desarrollo de la Aplicación Web con Flask  

Con el modelo óptimo ya disponible en el registro de MLflow, creamos una aplicación web ligera en Flask. En la ruta principal desplegamos un formulario que solicita al usuario los valores de cada marcador clínico. Al enviar, Flask carga el modelo mediante `mlflow.sklearn.load_model`, transforma y escala los datos de entrada igual que en entrenamiento, y devuelve la predicción “Con riesgo” o “Sin riesgo”. Cada vez que se realiza una predicción, registramos la entrada y el resultado en un archivo CSV (`Data/records.csv`). En la ruta secundaria (`/registros`) leemos ese histórico, generamos automáticamente un gráfico de barras con el conteo total de casos (verde pastel vs. rojo terracota) y mostramos los últimos cinco registros en una tabla con encabezados en español. Finalmente, iteramos sobre el código CSS/HTML para mejorar la estética, ajustar espacios y garantizar una experiencia de usuario fluida y responsiva.  

---

## 5. Visualizaciones Generadas

A lo largo del proyecto creamos varias gráficas para entender los datos, evaluar el modelo y mostrar resultados en la aplicación:

### 5.1 Mapa de Calor de la Matriz de Correlaciones  

![image](https://github.com/user-attachments/assets/8ee3e4e5-3491-4e0f-9fcb-e74c27edc0e3)

Representa las correlaciones entre todas las variables numéricas (género, CK-MB, troponina, edad, frecuencia cardíaca, presión sistólica, presión diastólica y glucosa). Los valores van de –1 (azul intenso) a +1 (rojo intenso), lo que nos ayuda a detectar relaciones lineales fuertes o débiles antes de entrenar el modelo.

### 5.2 Distribución de Resultados en el Dataset  

![image](https://github.com/user-attachments/assets/655b6d8f-363c-42ac-bbbd-d96d138046ba)

Gráfico de pastel que muestra el porcentaje de registros con resultado “positive” (ataque) y “negative” (sin ataque) en todo el dataset. Permite ver de un vistazo el balance de clases antes del entrenamiento.

### 5.3 Distribución de Resultados por Género   

![image](https://github.com/user-attachments/assets/4fdf7caa-1088-4677-82b9-b0d5ba6a499e)

![image](https://github.com/user-attachments/assets/deca6552-9f59-43b7-b58c-4bd43f1d3817)
 
Dos gráficos de pastel, uno para pacientes mujeres y otro para hombres, que comparan el porcentaje de casos “positive” vs “negative” por sexo. Ayuda a identificar posibles diferencias en riesgo según el género.

### 5.4 Casos Positivos y Negativos por Grupo de Edad 

![image](https://github.com/user-attachments/assets/7801158b-7c06-4cc1-a577-c3d55d5d0a73)

Gráfico de barras agrupadas que muestra, para cada rango de edad (0-9, 10-19, …, 90-99), la cantidad de casos positivos y negativos. Sirve para detectar en qué segmentos de edad hay mayor concentración de ataques.

---

### 5.5 Página de Predicción (Vista Principal)

![image](https://github.com/user-attachments/assets/0704e0b3-96de-470f-b3d9-db53faba4e8b)

Se presenta la **página de predicción**, un formulario cuidadosamente diseñado para introducir los datos clínicos del paciente. Al pulsar “Predecir riesgo”, Flask carga el modelo desde MLflow, ejecuta la predicción y muestra en pantalla un mensaje destacado (“Con riesgo” o “Sin riesgo”)

### 5.6 Página de Histórico de Predicciones

![image](https://github.com/user-attachments/assets/ee0090b2-2bcd-4b98-962e-d24ddb7d042a)

En esta sección se accede al **histórico de predicciones**, donde se visualiza de un vistazo el comportamiento global y reciente de la herramienta. Cada nueva predicción se añade automáticamente a esta pagina, de modo que tanto el gráfico como la tabla reflejan siempre los datos más recientes.

---

## 6. Conclusiones

En este proyecto hemos demostrado que una solución ligera basada en Flask y scikit-learn puede ofrecer predicciones de riesgo de ataque cardíaco con alta precisión, apoyándose en marcadores clínicos. El uso de `RandomForestClassifier` junto con MLflow facilitó la exploración y comparación de distintas configuraciones de hiperparámetros, permitiendo seleccionar la versión del modelo con mejor desempeño de forma reproducible.

El gráfico de “Total de casos” y la tabla de “Últimos casos” proporcionan a profesionales de la salud una visión inmediata del estado de riesgo de su población de pacientes, y los análisis exploratorios iniciales ayudan a identificar patrones relevantes, como mayor incidencia de resultados “positive” en edades medias-altas y diferencias sutiles entre géneros.

---

## 7. Bibliografía

- Pallets Projects. (s. f.). *Flask Documentation*. Recuperado el 29 de mayo de 2025, de https://flask.palletsprojects.com/  
- The pandas development team. (2023). *pandas: powerful Python data analysis toolkit*. Recuperado el 29 de mayo de 2025, de https://pandas.pydata.org/  
- Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., … & Duchesnay, É. (2011). Scikit-learn: Machine Learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830. Recuperado de https://scikit-learn.org/  
- MLflow Contributors. (s. f.). *MLflow documentation*. Recuperado el 29 de mayo de 2025, de https://mlflow.org/  
- Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. Recuperado de https://matplotlib.org/  
- World Wide Web Consortium. (2014). *HTML5: A vocabulary and associated APIs for HTML and XHTML*. Recuperado el 29 de mayo de 2025, de https://www.w3.org/TR/html5/  
- World Wide Web Consortium. (2018). *Cascading Style Sheets (CSS) Snapshot 2018*. Recuperado el 29 de mayo de 2025, de https://www.w3.org/Style/CSS/
- Mohammadinia, F. (2025). Heart Attack Dataset [Conjunto de datos]. Kaggle. Recuperado el 29 de mayo de 2025, de https://www.kaggle.com/datasets/fatemehmohammadinia/heart-attack-dataset-tarik-a-rashid
