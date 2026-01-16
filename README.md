# Integrador-pfr
# Trabajo de Consulta: EDA, Limpieza de Datos y Herramientas de IA

## Objetivo
Investigar y comprender los conceptos fundamentales del Análisis Exploratorio de Datos (EDA), con un enfoque especial en las fases de limpieza de datos y la integración de herramientas de Inteligencia Artificial para optimizar este proceso.

## Indicaciones
Responde a los siguientes puntos de manera clara y fundamentada. Utiliza ejemplos prácticos y referencias para apoyar tus respuestas.

## Aspectos a Investigar y Desarrollar

1. **Definición del Análisis Exploratorio de Datos (EDA):**
   - Define qué es el EDA y su importancia en el análisis de datos.  
     _Incluye ejemplos breves que resalten su propósito._
     
      Los cientificos de datos utilizan el Analisis de Datos Exploratorio (EDA) para analizar e investigar conjuntos de datos y resumir sus caracteristicas principale, a menudo empleando metodos de visualizacion de datos.
      EDA ayuda a determinar la mejor manera de manipular las fuentes de datos para obtener laas respuestas que necesita, lo que facilita a los cientificos de datos descubrir patrones, detectar anomalias, poner a prueba una        hipotesis o verificar suposiciones.
     
      Es importante ya que ayuda  a analizar los datos antes de hacer suposiciones. Puede ayudar a identificar errores obvio, asi como a comprender mejor los patrones dentro de los datos, detectar valores atipicos o eventos        anomalos y encontrar relaciones interesantes entre las variables.
     
      Los cientificos de datos pueden utilizar el analisis exploratorio para garantizar que los resultados que producen sean validos y aplicables a los resultados y objetivos empresarilaes deseados. EDA tambien ayuda a las         partes interesadas al confirmar que estan haciendo las preguntas correctas. EDA puede ayudar a responder preguntas sobre las desviaciones estandar, las variables categoricas y los intervalos de confianza. Una vez que         se complete el EDA y se extraigan los conocimientos, sus caracteristicas se pueden utilizar para un analisis o modelado de datos mas sofisticados, incluido el machine learning. 

2. **Objetivos del EDA:**
   - Describe los principales objetivos que se persiguen al realizar un EDA.
     
     El objetivo principal del análisis exploratorio es ayudar a analizar en profundidad el conjunto de datos antes de hacer suposiciones, identificar errores obvios, obtener una mejor comprensión de los patrones dentro del       conjunto de datos, descubrir valores atípicos y/o eventos anómalos y, por último, pero no menos importante, para averiguar las relaciones entre las variables.

      El análisis exploratorio de datos es extremadamente importante para el análisis de datos en el ámbito del Data Sciente. Primero, se usa para garantizar que los resultados sean válidos y aplicables a cualquier objetivo        deseado. 

     En segundo lugar, el análisis tipo exploratorio ayuda a las partes interesadas a garantizar que siempre hagan las preguntas correctas. También ayuda a responder las preguntas sobre desviaciones estándar, variables            categóricas e intervalos de confianza. 

      Finalmente, una vez que el análisis exploratorio de datos está completo y se extraen los conocimientos, sus características se pueden usar para un análisis o modelado de datos más sofisticado, incluido el Machine             Learning.


3. **Fases del EDA: Enfoque en Limpieza de Datos:**
   - Describe brevemente el flujo general del EDA, pero **centra tu investigación y documentación detallada** en la etapa de **Limpieza de Datos**.

      Es un proceso itarativo y flexible para entender los datos a fondo, que incluye examinar la estructura, limpiar valores faltantes, resumir caracteristicas con estadisticasy visualizar patrones para descubrir                  relacioness, detectar anomalias y guiar modelizacion, transformando datos brutos en informacion valiosa para la toma de dcisiones.
   - Utiliza herramientas de IA (como Gemini o Julius) para investigar y explicar cómo se ejecutan los siguientes procesos, documentando cada uno:
  
     1. **Detectar y manejar valores faltantes:**
         - ***Deteccion:***
            Estrategias de imputación o eliminación: Uso de funciones con isnull() o isna() combinadas con sum() para cuantificar el vacio por columna.
         - ***Eliminacion:***
            - Listwise: Eliminar toda la fila si contiene al menos un valor nulo.
            - Pairwise: eliminar la fila solo si el valor faltante es critico para un analisis especifico.
         - ***Imputacion:***
            - Medidas de tendencia central: Rellenar con la media, mediana o moda
            - Imputacion Predictiva: Uso de algoritmos como K-Nearest Neighboors o regresiones para estimar el valor basado en otras variables.
            - Constantes: Asignar un valor fijo como "Desconocido" o 0

     2. **Eliminar duplicados:** Importancia de la unicidad de los registros.
         - ***Identificacion:*** Comparacion de registros basados en una clave primaria o en la combinacion de todas las columnas mediante funciones como duplicated()
         - ***Ejecucion:*** Uso de drop_duplicates(), seleccionando si se conserva la primera aparicio, la ultima o ninguna.
         - ***Importancia:*** Evita el sesgo estadistico y garantiza la integridad referencial en base de datos.
    
     3. **Corregir tipos de datos:** Asegurar que números sean números, fechas sean fechas, etc.
         - ***Casteo:*** Conversion explicita de tipos mediante astype().
         - ***Parsing de fechas:*** Transformacion de cadenas de texto a objetos datetime para permitir calculos temporales y extraccion de componentes.
         - ***Validacion:*** Identificacion de errores de entradaque impiden la conversion automatica.
        
     4. **Normalizar y limpiar texto:** Unificación de formatos, mayúsculas/minúsculas, eliminación de espacios extra.
         - ***Case folding:*** Conversion a minusculas o mayusculas para evitar que "Python" y "python" se traten como categorias distintas.
         - ***Triming:*** Eliminacion de espacios en blanco al inicio y al final de las cadenas strip().
         - ***Remocion de caracteres especiales:*** Uso de expresiones regulares para quitar signos de puntuacion, emojis o caracteres no ASCII.
         - ***Estandarizacion:*** Reemplazo de sinonimos o variantes por un termino unico.
        
     5. **Manejo de valores atípicos (outliers):** Identificación y decisión sobre su tratamiento.
         - ***Identificacion:***
            - Metodo Z-Score: Valores que se alejan mas de 3 desviaciones estandar de la media.
            - Rango Intercuartilico (IQR): Valores fuera del intervalo [Q1 - 1.5 x IQR, Q3 + 1.5 x IQR]
         - ***Tratamiento:***
            - Recorte: Eliminar los mregistros extremos.
            - Winsorizacion: Reemplazar los valores extremos por los valores maximos o minimos permitidos dentro del rango aceptable.
            - Transformacion: Aplicar logaritmos para reducir la dispercion. 
    
     6. **Renombrar columnas:** Estandarización de nombres para facilitar el análisis.
         - ***Mapeo:*** Uso de diccionarios para cambiar nombres ambiguos (ej. "Col1") por descriptivos (el. "ingresoMensual")
         - ***Estandarizacion (Snake Case/ Camel Case):*** Conversion de todos los nombres a un formato consistente,eliminando espacios y tildes para evitar errores de sintaxis del codigo (ej. "fecha de nacimiento" a                    "fechaNacimiento")

4. **Herramientas del EDA (Estadística Descriptiva y Visualización):**
   - Explica el papel de la Estadística Descriptiva en el EDA. Incluye las medidas de:
     - **Tendencia central:** media, mediana, moda.
          Indica el punto central de un conjunto de datos.
             - ***Media:*** Es el promedio aritmetico. Es sensible a valores extremos
             - ***Mediana:*** Es el valor central cuando los datos estan ordenados. Divide la muestra en dos partes iguales.Es una medida robusta frente a valores atipicos.
             - ***Moda:*** Es el valor que aparece con mayor frecuencia en el conjunto de datos. Utilpara variables cualitativos o categorias.
            
     - **Dispersión:** desviación estándar, varianza, rango intercuartílico.
   - Describe el uso de visualizaciones gráficas (ej.: histogramas, diagramas de caja, gráficos de dispersión...).
     
        Describen que tan alejados estan los datos respecto al centro, permitiendo entender la variabilidad.
        - ***Varianza:*** Promedio de los cuadrados de las desviaciones respecto a la media. Mide la dispersión global en unidades al cuadrado.
        - ***Desvicaion estandar:*** Es la raiz cuadrada de la varianza. Expresa la dispersion de las mismas unidades originales de los datos, facilitando su interpretacion.
        - ***Rango intercuartilico(IQR):*** Diferencia entere el tercer cuartil(Q3) y el primer cuartil(Q1). Mide la dispersion del 50% central de los datos y se utiliza para identificar valores atipicos en diagrams de caja            (IQR = Q3 - Q1). 

5. **Caso Práctico con IA (Ejecución por Fases):**
   - **Herramientas IA:** Investiga y utiliza herramientas como **Julius AI**, **Gemini**, para realizar este ejercicio.
   - **Dataset:** Utiliza el siguiente archivo de datos de **películas (Movies)** para tu análisis:
     - [Enlace al Dataset (Google Drive)](https://drive.google.com/file/d/1uHvGXxrcULwZM0QiKZeCpu94GGlcHhiG/view?usp=drive_link)
     - *Columnas disponibles:* `adult`, `belongs_to_collection`, `budget`, `genres`, `homepage`, `id`, `imdb_id`, `original_language`, `original_title`, `overview`, `popularity`, `poster_path`, `production_companies`, `production_countries`, `release_date`, `revenue`, `runtime`, `spoken_languages`, `status`, `tagline`, `title`, `video`, `vote_average`, `vote_count`, `keywords`, `cast`, `crew`, `ratings`.
   
   - **Actividad - Realiza el EDA en las siguientes 3 Fases:**

     **Fase 1: Resumen y Limpieza (Vista General) - *Punto Principal***
     - Carga los datos en la IA y solicita un resumen general (`info`, `head`).
     - **Ejecuta y documenta** obligatoriamente los 6 pasos de limpieza definidos en la sección 3:
       1. Detección de nulos.
       2. Eliminación de duplicados.
       3. Corrección de tipos de datos (ej. fechas o números guardados como texto).
       4. Limpieza de texto.
       5. Detección de Outliers.
       6. Renombrado de columnas (si es necesario).
     - *Entregable:* Capturas o descripción de cómo la IA resolvió cada uno de estos problemas de calidad de datos.
       
       ***Prompt Fase 1:***
       
       "Actúa como un experto en análisis de datos. Carga el dataset del archivo https://drive.google.com/file/d/1uHvGXxrcULwZM0QiKZeCpu94GGlcHhiG/view y genera un resumen inicial con info() y head(). Luego, ejecuta y                documenta los siguientes 6 pasos de limpieza:
       - Detección de nulos: Identifica faltantes en columnas como budget, revenue o genres y aplica una estrategia de limpieza.
       - Eliminación de duplicados: Busca y elimina registros repetidos basados en el id.
       - Corrección de tipos de datos: Convierte release_date a formato fecha y asegúrate de que budget y revenue sean numéricos.
       - Limpieza de texto: Normaliza las columnas title y tagline (quitar espacios innecesarios).
       - Detección de Outliers: Identifica valores atípicos en runtime y vote_count usando diagramas de caja o el método IQR.
       - Renombrado de columnas: Asegúrate de que todos los nombres de las columnas sigan un formato consistente (ej. snake_case).Describe detalladamente cómo resolviste cada punto."
       <img width="1576" height="952" alt="image" src="https://github.com/user-attachments/assets/88a83dad-a6dc-49ec-b68f-4a156eabdace" />
      

     **Fase 2: Análisis Univariable (Caso de Estudio)**
      - Elige variables de interés (ej. `budget`, `revenue`, `vote_average`, `runtime`).
      - **Caso de Estudio:** Realiza un análisis profundo de **una** variable o un grupo pequeño de variables individuales.
      - Pide a la IA estadísticas descriptivas y gráficos de distribución (histogramas/boxplots) para esa variable.
      - *Entregable:* Interpretación de la distribución de la variable elegida.
    
      ***Prompt Fase 2:***
       
      "Con el dataset ya limpio, realiza un análisis profundo de la variable vote_average (calificación promedio).
      - Calcula las estadísticas descriptivas (media, mediana, desviación estándar, valores máximos y mínimos).
      - Genera un histograma para observar la distribución de las calificaciones y un boxplot para identificar la concentración de los datos.
      - Interpreta los resultados explicando qué nos dicen estos gráficos sobre la tendencia de las calificaciones en las películas analizadas."
      <img width="1569" height="954" alt="image" src="https://github.com/user-attachments/assets/a7f7cf2a-7a3f-419c-84fd-81cab9e82763" /> 
   
     **Fase 3: Análisis Bivariable / Multivariable (Relaciones)**
     - Solicita a la IA que explore relaciones entre variables (ej. *Budget vs Revenue*, *Vote Average vs Popularity*).
     - *Entregable:* Un gráfico de dispersión o matriz de correlación generado por la IA con su interpretación.
       
     ***Prompt Fase 3:***
   
     "Realiza un análisis de relaciones entre las variables del dataset de películas.
     - Crea un gráfico de dispersión (scatter plot) para analizar la relación entre budget (presupuesto) y revenue (ingresos).
     - Genera una matriz de correlación (heatmap) que incluya las variables popularity, budget, revenue y vote_average.
     - Proporciona una interpretación de los gráficos indicando si existe una relación clara entre el presupuesto invertido y el éxito financiero o la popularidad obtenida."
     <img width="1566" height="954" alt="image" src="https://github.com/user-attachments/assets/bf3bd152-72cf-4836-9694-14baba64df1a" />


7. **Referencias:**
   - Agregar fuentes confiables que respalden la información proporcionada. _(Formato APA 7 Edición)._
     
     https://www.ibm.com/mx-es/think/topics/exploratory-data-analysis
     
     https://gravitar.biz/bi/eda/
     
     https://www.questionpro.com/blog/es/analisis-exploratorio-de-datos/
     
     https://hacertfg.com/cuartiles-como-calcularlos-e-interpretarlos/
     
     https://gemini.google.com/app?hl=es

---

## Formato de Entrega 
- **Formato:** Documento tipo Wiki sobre este archivo README.md
- **Fecha de Entrega:** 18 de diciembre 2025.  
- **Evaluación:** Se priorizará la calidad y detalle en la **Fase 1 (Limpieza)**, la correcta ejecución del caso de estudio univariable y la evidencia del uso de IA.

---

## Nota
Este trabajo será discutido en clase. Prepárate para mostrar cómo las herramientas de IA te ayudaron a limpiar y entender los datos del caso práctico de películas.
