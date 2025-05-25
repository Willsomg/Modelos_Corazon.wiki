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
