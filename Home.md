# Modelo de detección de riesgo de ataques cardiacos mediante formulario
**Por:** Darwin Montaño  
**Curso:** Herramientas para Inteligencia Artificial  

<!--- Índice -->
## 📑 Contenidos
1. [Introducción](#1-introducción)  
2. [Marco Teórico](#2-marco-teórico)  
3. [Descripción del Dataset](#3-descripción-del-dataset)  
4. [Pasos Realizados](#4-pasos-realizados)  
5. [Visualizaciones Generadas](#5-visualizaciones-generadas)  
6. [Conclusiones](#6-conclusiones)  
7. [Bibliografía](#7-bibliografía)  
8. [Código Principal](#8-código-principal)  

---

## 1. Introducción

Las enfermedades cardiovasculares son la principal causa de mortalidad a nivel global, y con el envejecimiento de la población su impacto continúa en aumento. En muchos casos, un diagnóstico precoz puede marcar la diferencia entre la vida y la muerte, pero los métodos tradicionales requieren equipos costosos y personal especializado. Esto genera una barrera de acceso para gran parte de la población, especialmente en zonas rurales o de bajos recursos.

Para abordar este reto, hemos desarrollado una aplicación web basada en Flask que emplea técnicas de inteligencia artificial para estimar el riesgo de sufrir un ataque cardíaco. A partir de datos clínicos básicos —género, edad, marcadores bioquímicos como CK-MB y troponina, frecuencia y presión arterial, y nivel de glucosa en sangre— el sistema procesa la información en tiempo real y devuelve una predicción binaria (“Con riesgo” o “Sin riesgo”). Cada predicción queda almacenada en un histórico que permite el seguimiento longitudinal del paciente y el análisis de tendencias mediante visualizaciones interactivas.

---

## 2. Marco Teórico

En este proyecto se han integrado diversas tecnologías y librerías, cada una especializada en una parte del flujo de trabajo:

**Flask**  
Es un micro‐framework de Python para el desarrollo de aplicaciones web. Su simplicidad y flexibilidad permiten definir rutas, manejar formularios y renderizar plantillas HTML con Jinja2, lo que facilita la construcción de una interfaz ligera y altamente personalizable [1].

**pandas**  
Biblioteca para la manipulación y análisis de datos en Python. Con pandas cargamos los archivos CSV en estructuras DataFrame, limpiamos valores faltantes y preprocesamos los datos para entrenamiento o visualización de forma eficiente [2].

**scikit-learn**  
Conjunto de herramientas de Machine Learning en Python. En este proyecto empleamos:
- **StandardScaler** para normalizar variables numéricas (medias cero, varianzas unitarias).  
- **RandomForestClassifier** como algoritmo predictivo, por su robustez ante datos mixtos y su capacidad para capturar interacciones no lineales [3].

**MLflow**  
Plataforma de código abierto para el registro, seguimiento y despliegue de experimentos de ML. Usamos MLflow para guardar parámetros, métricas (accuracy, F1-score) y versiones del modelo, y para cargar el modelo entrenado desde el servidor de tracking en la aplicación Flask [4].

**matplotlib (backend “Agg”)**  
Librería estándar de Python para la creación de gráficos. Configuramos el backend “Agg” para renderizar imágenes en PNG de forma no interactiva en servidor, lo que nos permite generar y guardar los gráficos de resultados sin necesidad de entorno gráfico [5].

**HTML y CSS**  
Lenguajes de marcado y estilos para la interfaz de usuario. Con HTML5 y CSS3 maquetamos el formulario y las páginas de resultados, aplicando gradientes de fondo y contenedores semitransparentes que mejoran la experiencia visual [6].

---

## 7. Bibliografía

1. Pallets Projects. *Flask Documentation*. Disponible en: https://flask.palletsprojects.com/  
2. The Pandas Development Team. *pandas: powerful Python data analysis toolkit*. Disponible en: https://pandas.pydata.org/  
3. Pedregosa F, Varoquaux G, Gramfort A, et al. *Scikit-learn: Machine Learning in Python*. J. Mach. Learn. Res. 12:2825–2830 (2011).  
4. MLflow Contributors. *MLflow Documentation*. Disponible en: https://mlflow.org/  
5. Hunter J. *Matplotlib: A 2D Graphics Environment*. Computing in Science & Engineering, vol. 9, no. 3, 2007, pp. 90–95.  
6. World Wide Web Consortium (W3C). *HTML5* & *CSS3* Specifications. Disponible en: https://www.w3.org/TR/html5/ y https://www.w3.org/Style/CSS/  
