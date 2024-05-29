# Universidad Técnica Particular de Loja

### Departamento de Ciencias de la Computación

### Maestría en Inteligencia Artificial Aplicada

#### Tarea: Trabajo Final Escrito

#### Maestrantes: 
* Alvarez Aguilar Antonio Alfredo
* Mogrovejo Loyola Jose Daniel
* Vivanco Gualan Ramiro Israe

##### Objetivo: Generar una aplicación de inteligencia artificial que use librerías de software libre a través de herramientas colaborativas.

## 1. Introducción

En los últimos años el crecimiento acelerado de la inteligencia artificial (IA) y ha transformado diversos sectores de la sociedad, el presente proyecto busca explorar la aplicación de técnicas avanzadas de aprendizaje automático en el ámbito educativo, específicamente en el análisis a nivel mundial del acceso de las personas a internet y a nuevas tecnologías utilizando herramientas colaborativas y librerías de software libre.

## 2. Marco Teórico de las Tecnologías/Librerías Usadas

En nuestro proyecto, hemos recurrido a una serie de tecnologías y librerías que facilitan la manipulación de grandes volúmenes de datos y la representación gráfica. A continuación, se detallan las herramientas utilizadas:

### 2.1 Pandas

Pandas es una librería de código abierto que proporciona estructuras y herramientas de análisis de datos para Python. Pandas facilita tareas como la manipulación de datos, la limpieza, la exploración y el análisis de grandes volúmenes de información. (McKinney, 2010).

### 2.2 NumPy

NumPy es una librería de Python que soporta la creación y manipulación de vectores y matrices ofreciendo una colección de funciones matemáticas para operar con estas estructuras de datos (Harris et al., 2020).

### 2.3 Matplotlib

Matplotlib es una librería que permite crear una gran variedad de gráficos y figuras estadísticas en Python. La librería puede generar diagramas de líneas, barras, errores, dispersión, entre otros (Hunter, J. D., 2007).

### 2.4 Seaborn

Seaborn es otra librería de visualización de datos en Python basada en Matplotlib para la creación de gráficos estadísticos. Además, simplifica la generación de ciertos tipos de gráficos que manejan directamente al ejecutar DataFrames de pandas (Waskom, 2021).

### 2.5 SQLite3

SQLite3 es un módulo que proporciona una base de datos SQL ligera que no requiere un proceso de servidor y permite el acceso a la base de datos utilizando una variante del lenguaje de consulta SQL. (SQLite, 2022).

### 2.6 Skimpy

Skimpy es una herramienta de Python para imprimir resúmenes de DataFrames, está diseñada para proporcionar un resumen rápido de los datos en un formato que sea fácil de leer (Skimpy, 2022).

### 2.7 Google Colab

Google Colab es un entorno de notebook que permite escribir y ejecutar Python en el navegador con configuraciones que facilitan el uso compartido de proyectos y el acceso a recursos de computación sin necesidad de configuración (Bisong, 2019).

### 2.8 Bokeh

Bokeh es una libreria para realizar vizualizaciones interactivas de alta calidad. Los gráficos se generan utilizando HTML, CSS y JavaScript lo que permite que sean interactivos, personalizables y puedan adaptarse a diferentes dispositivos (DataScienTest, 2023).

### 2.9 Pygwalker

Pygwalger es una libreria que permite realizar gráficos por medio de una interfaz de exploración interactiva. Se caracteriza por su agil integración a los notebooks.

## 3. Descripción del Dataset Usado

Los conjuntos de datos descritos a continuación proporcionan información sobre aspectos sociodemográficos, económicos, tecnológicos y ambientales de todas las naciones.

### 3.1 Global Country Information Dataset 2023

Enciclopedia estadística de todos los países, Cubre una variedad de indicadores que van desde la demografía y la economía hasta la salud y la educación, lo que permite una evaluar el desarrollo de cada nación. Global Country Information Dataset 2023. (2023).

- Facilita estudios comparativos entre naciones.
- Proporciona datos para análisis del acceso a Internet de las personas en cada país.

### 3.2 International Telecommunication Union (ITU) Statistics

Este conjunto de datos provee métricas sobre la expansión de la tecnología digital y su accesibilidad en diferentes regiones del mundo. Presenta cómo las diferencias en el acceso a la tecnología afectan el desarrollo económico y social y para identificar las brechas digitales que persisten globalmente. International Telecommunication Union. (2023).

- Ofrece estadísticas para evaluar la penetración de las TIC en los mercados emergentes y desarrollados.
- Presenta información sobre el nivel de inclusión digital global.
- Analiza información sobre la relación entre tecnología y varios factores de desarrollo, incluyendo educación, economía y acceso a servicios.

## 4. Descripción de los pasos realizados en el proyecto

Inicialmente, el proyecto fue desarrollado en la plataforma de Google Colab, una herramienta que permite la creación de notebooks interactivos y facilita la colaboración directa entre usuarios con acceso compartido.

### 4.1 Instalación e Importación de Librerías

La primera parte del proyecto consistió en la instalación e importación de librerías esenciales como Pandas, NumPy, Matplotlib, SQLite, entre otras.

### 4.2 Consumo de la Primera Base de Datos

Se realizó el consumo de la primera base de datos utilizando la librería Pandas. Este dataset fue leído directamente en el cuaderno de trabajo.

### 4.3 Lectura del Segundo Dataset

El segundo dataset fue importado a través de una consulta SQL y leído en el cuaderno de trabajo utilizando Pandas.

### 4.4 Acondicionamiento de los Datasets

**Primer Dataset:**
- Limpieza de columnas innecesarias.
- Conversión de indicadores a columnas.
- Eliminación de filas con valores nulos y aquellas con más del 50% de valores faltantes.
- Renombrado de columnas a nombres en español.
- Generación de una muestra con la librería Skimpy.

![Figura 1: Visualización del primer Dataset](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo9/blob/9bf7a1b5c27ba3f9c23cc7d84e12b09ffc3b5bfd/Images/Fig%201.png)

**Segundo Dataset:**
- Eliminación de caracteres específicos y espacios en blanco.
- Asignación de "NaN" a filas con la denominación "None".
- Generación de una muestra del dataset final.

![Figura 2: Presentación del segundo Dataset](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo9/blob/9bf7a1b5c27ba3f9c23cc7d84e12b09ffc3b5bfd/Images/Fig%202.png)

### 4.5 Unión de Datasets

Se realizó la unión de los dos datasets utilizando las columnas “País”. Se corrigieron nombres de ciertos países y se eliminaron columnas innecesarias. Se presentó una muestra del dataset final.

### 4.6 Creación de Nuevas Columnas

Se crearon cinco nuevas columnas en el dataset final:
1. Tasa de penetración de banda ancha (suma de suscripciones activas de banda ancha fija y móvil).
2. Proporción de banda ancha de alta velocidad.
3. Índices de costos de suscripción móvil.
4. Relación de banda ancha con respecto a la población.
5. Porcentajes de población urbana.

## 4.1 Descripción de las visualizaciones generadas

### Primera Visualización

**Librería:** Matplotlib  
**Descripción:** Cuadro de dispersión que relaciona el Índice de costos de suscripción móvil con una proyección logarítmica de la población de diferentes países de la región de América.

![Figura 3: Primera Visualización con Librería Matplotlib](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo9/blob/9bf7a1b5c27ba3f9c23cc7d84e12b09ffc3b5bfd/Images/Fig%203.png)

### Segunda Visualización

**Librería:** Matplotlib  
**Descripción:** Cuadro estadístico de barras que refleja la relación entre banda ancha y la población de diferentes países de la región de América.

![Figura 4: Segunda Visualización con Librería Matplotlib](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo9/blob/9bf7a1b5c27ba3f9c23cc7d84e12b09ffc3b5bfd/Images/Fig%204.png)

### Tercera Visualización

**Librería:** Bokeh  
**Descripción:** Gráfico interactivo que permite descargar, ampliar la imagen y seleccionar zonas específicas. Relación entre la cantidad de individuos que usan internet en una población urbana en diferentes países de América.

![Figura 5: Primera visualización con Librería Bokeh](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo9/blob/528f0665cae9c80518f154515fa3b6a56208fac4/Images/Fig%205.png)

### Cuarta Visualización

**Librería:** Bokeh  
**Descripción:** Relación entre el porcentaje de matriculación bruta en educación terciaria y la tasa de penetración de banda ancha en diferentes países de América.

![Figura 6: Segunda visualización con Librería Bokeh](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo9/blob/528f0665cae9c80518f154515fa3b6a56208fac4/Images/Fig%206.png)

### Quinta Visualización

**Librería:** Pygwalker  
**Descripción:** Gráfico que representa diferentes métricas a través de la longitud y latitud en un mapa mundial.

![Figura 7: Primera visualización con Librería Pygwalker](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo9/blob/528f0665cae9c80518f154515fa3b6a56208fac4/Images/Fig%207.png)

### Sexta Visualización

**Librería:** Pygwalker  
**Descripción:** Gráfico similar al anterior, que permite visualizar diferentes características y métricas en un punto específico del mapa mundial.

![Figura 8: Segunda visualización con Librería Pygwalker](https://github.com/herramientas-ia-maestria-aa2024/trabajo-final-grupo9/blob/528f0665cae9c80518f154515fa3b6a56208fac4/Images/Fig%208.png)

## 5. Conclusiones

Las conclusiones de este proyecto destacan el uso de metodologías de investigación aplicadas a bases de datos con información demográfica y tecnológica. Estas bases de datos no solo son útiles en contextos educativos, sino también en ámbitos profesionales para determinar estadísticas y predecir comportamientos futuros.

El proyecto demostró la importancia de herramientas y librerías de IA que simplifican la codificación y permiten obtener resultados adecuados. Además, el uso de diversas librerías de visualización mostró cómo cada una puede ofrecer distintas perspectivas y funcionalidades para el análisis de datos.

En resumen, el proyecto permitió la interacción entre varias tecnologías, librerías, códigos y plataformas, lo que resulta esencial para el desarrollo adecuado de aplicaciones de IA. Este enfoque práctico y aplicado facilita el estudio y la implementación de futuras tecnologías de IA en diversos contextos profesionales.


## 6. Bibliografía

1. Reback, J., McKinney, W., et al., (2020). pandas-dev/pandas: Pandas. Zenodo. https://doi.org/10.5281/zenodo.3509134
2. Harris, C. R., Millman, K. J., van der Walt, S. J., et al., (2020). Array programming with NumPy. Nature, 585(7825), 357–362. https://doi.org/10.1038/s41586-020-2649-2
3. Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. Computing in Science & Engineering, 9(3), 90-95. https://doi.org/10.1109/MCSE.2007.55
4. Waskom, M. (2021). seaborn: statistical data visualization. Journal of Open Source Software, 6(60), 3021. https://doi.org/10.21105/joss.03021
5. SQLite. (2022). SQLite Home Page. https://www.sqlite.org/index.html
6. Skimpy. (2022). PyPI. https://pypi.org/project/skimpy/
7. Bisong, E. (2019). Building machine learning and deep learning models on Google Cloud Platform: A comprehensive guide for beginners. Apress. https://doi.org/10.1007/978-1-4842-4470-8
8. Global Country Information Dataset 2023: Datahub. (2023). Global Country Information Dataset 2023. Recuperado de https://datahub.io/global-country-information-2023
9. International Telecommunication Union (ITU) Statistics: International Telecommunication Union. (2023). ITU Statistics. Recuperado de https://www.itu.int/en/ITU-D/Statistics/Pages/stat/default.aspx
10. DataScienTest (2023). Bokeh: la biblioteca de visualización Python de nueva generación. https://datascientest.com/es/bokeh-la-biblioteca-de-visualizacion-python
11. Nicolás Urrego (2023). Visualización avanzada de datos en Python: Guía para configurar y ejecutar PyGWalker. Medium. https://nicolasurrego.medium.com/visualización-avanzada-de-datos-descubre-el-poder-de-pygwalker-en-python-9d708724ddfb
