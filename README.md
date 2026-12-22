# Puntualidad en entregas de transporte de carga

Análisis de viajes de carga en la India (junio - agosto de 2020) para responder tres preguntas de negocio: si los plazos que se prometen son realistas, si se puede saber antes de la salida qué viajes llegarán tarde y qué plazo convendría prometer según la distancia.

**Autor:** Mauricio Zárate Romero

## 1. Resultados principales

El 63% de los viajes del periodo tenía el mismo plazo prometido de 100 horas, sin importar la distancia. El análisis se concentra en esos viajes.

| Distancia | Viajes | Tiempo real típico | Llegan tarde |
|:---|---:|---:|---:|
| Hasta 250 km | 98 | 18 h | 4% |
| 251 a 1,000 km | 243 | 96 h | 47% |
| 1,001 a 2,000 km | 532 | 144 h | 79% |
| Más de 2,000 km | 345 | 169 h | 88% |

**Recomendación:** prometer un plazo según la distancia y dar seguimiento a los viajes de más de 1,000 km. En la prueba final, el cumplimiento habría pasado de 45% a 94%. Esto no acelera los camiones: hace confiable la promesa, a cambio de un plazo promedio más largo, de 100 a 230 horas.

## 2. Método

Primero se revisó qué periodo era confiable. Antes de junio de 2020 los retrasos saltan de casi 0% a casi 100%, lo que apunta a un cambio en la forma de registrar. También se dejaron fuera las últimas semanas, porque faltaban los viajes que seguían en camino. De 6,880 registros se analizan 1,218.

Para avisar del riesgo de retraso se compararon una regla simple, una regresión logística y un bosque aleatorio, con una división por fecha. La regla de marcar los viajes de más de 1,000 km obtuvo el mejor resultado: en la prueba final detectó el 83% de los retrasos y reconoció el 64% de los viajes puntuales.

## 3. Datos

[Delivery truck trips data](https://www.kaggle.com/datasets/ramakrishnanthiyagu/delivery-truck-trips-data), de Ram Thiagu, publicada en Kaggle con licencia CC BY-SA 3.0. Los datos no se incluyen en este repositorio.

La base original contiene nombres y teléfonos de conductores. Este proyecto no los utiliza, y presenta a los clientes con un número.

## 4. Limitaciones

Son menos de tres meses de 2020, un año afectado por la pandemia. La base no incluye el motivo de cada retraso, por lo que no se puede afirmar quién lo causó.

## 5. Cómo ejecutarlo

La forma más sencilla es abrir el [notebook en Kaggle](https://www.kaggle.com/code/mzarom/puntualidad-en-entregas-de-transporte-de-carga), donde los datos ya están conectados.

Para ejecutarlo en una computadora, descarga los datos, instala las dependencias con `pip install -r requirements.txt` y cambia la ruta `/kaggle/input` por la carpeta donde guardaste el archivo.

## 6. Herramientas

Python, pandas, matplotlib, SciPy y scikit-learn.
