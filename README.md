# Call-me-Maybe---Operadores-Ineficientes
# Analisis para identificar Operadores Ineficientes de la Operadora Call me Maybe

Poder identificar a los operadores ineficaces es de suma importancia para la 
organización, no solo por prestigio, si no también para reducir costos, quejas de clientes. 
Ya que generar llamadas o la duración de estas genera costos cuando se intenta hacer 
esta conexión, tanto como si sale una llamada para cuando se recibe.

### Herramientas y tipo de proyecto
![Python](https://img.shields.io/badge/python-357ebd?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-%23357ebd.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-357ebd?style=for-the-badge)
![Plotly](https://img.shields.io/badge/Plotly-%23357ebd.svg?style=for-the-badge&logo=plotly&logoColor=white)
![Limpieza de datos](https://img.shields.io/badge/Limpieza_de_datos-295F98?style=for-the-badge)
![Transformación de datos](https://img.shields.io/badge/Transformación_de_datos-295F98?style=for-the-badge)
![Análisis de datos](https://img.shields.io/badge/Análisis_de_datos-295F98?style=for-the-badge)
![Pruebas de hipótesis](https://img.shields.io/badge/Pruebas_de_hipótesis-295F98?style=for-the-badge)
![Visualización de datos](https://img.shields.io/badge/Visualización_de_datos-295F98?style=for-the-badge)

## Preguntas clave
1. ¿Que se consideraria un operador ineficiente?
2. ¿Caules son los parametros para considerar a un operador Ineficiente?
3. ¿Por que es importante identificar a los operadores ineficientes?

## Metodología
- **Preprocesamiento de datos:** Se ajustaron los nombres de las columnas, se eliminaron duplicados y se filtraron registros incompletos.
- **Análisis del embudo de ventas:** Se identificaron eventos clave y la proporción de usuarios que avanzan entre etapas.

## Conclusiones y recomendaciones
### Se consideraran operadores ineficaces los cuales estén dentro de estas 3 métricas:
- Si tiene una gran cantidad de llamadas entrantes perdidas (internas y externas).
- Si tiene un tiempo de espera prolongado para las llamadas entrantes.
- Si tiene un numero de llamadas **salientes** reducido.
### Planteamiento de Hipotesis:
- La duración de espera total vs la duración de espera sin operadores ineficaces es menor.
- Numero llamadas fallidas Total vs llamadas fallidas sin Operadores Ineficaces es menor.
- Numero de llamadas salientes Totales vs llamadas salientes totales sin Operadores 
Ineficaces es menor.
### Resultado:
- Despues de realizar los experimientos separando a los usuarios ineficientes segun las metricas establecidas, no se encontraron mayores cambios.
### Recomendaciones:
- Cambiar las metricas de como un operador se considera ineficiente eh incluir, tiempos de espera salientes y llamadas salientes fallidas para complementar el analisis.
