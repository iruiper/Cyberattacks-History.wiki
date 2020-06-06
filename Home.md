# Cyberattacks-History
A lo largo del presente proyecto, como parte práctica de la asignatura "Tipología y Ciclo de Vida de los Datos", hemos abordado dos sub-proyectos, que de manera conjunta vienen a tratar de resolver todos los problemas a los que nos enfrentamos en el mundo real para la obtenición, limpieza y explotación de datos. En concreto, nuestro proyecto se ha dirigido a obtener inteligencia analítica sobre el volumen y tipología de incidentes de seguridad y ciberataques, de acuerdo a la información que se recoge y publica en el sitio web la página https://www.hackmageddon.com/

El repositorio actual incluye todo el trabajo realizado en ambos sub-proyectos, de manera que permita un seguimiento de todo el ciclo de vida de los datos, y permita replicar el análisis teórico y práctico que recoge toda la documentación que hemos generado. Para ello, separamos los dos proyectos, y su explicación general en cuanto a estructura en dos ficheros README independientes:
- **README_PRA1.md**: Primeras etapas del ciclo de vida de los datos, con especial foco en la captura de datos. Nuestro proyecto se ha dirigido a las tareas de rascado de dato (scraping) para la obtención de los datos en bruto de que hacemos uso en la segunda parte del proyecto.
- **README_PRA2.md**: Tareas de limpieza, acondicionamiento y análisis necesarias para resolver las cuestiones que han motivado el proyecto. El trabajo parte de los set de datos en bruto generados en la PRA1, para avanzar en el tratamiento y explotación de datos, y análisis de resultados y conclusiones.

## Miembros del equipo
La actividad ha sido realizada por **Iván Ruiz** y **Joel Bustos**.

## Contenido
Para mantener un cierto orden, la estructura específica de cada práctica se detalla en ficheros README separados.

 ## Referencias
 [1] https://www.hackmageddon.com/category/security/cyber-attacks-timeline/



==================================================================
# Cyberattacks-History. PRA1
Este proyecto, pretende recopilar datos históricos de ciberataques, con el objetivo de crear una base de datos estructurada. De esta forma, esta base de datos, servirá para poder aplicar modelos predictivos que ayuden a los equipos de seguridad de una empresa.  

Para la obtención de los datos, se ha desarrollado un rasgado web de la página https://www.hackmageddon.com/. A continuación, se detallan los autores del proyecto y su contenido.

## Miembros del equipo
La actividad ha sido realizada por **Iván Ruiz** y **Joel Bustos**.

## Contenido
El proyecto está estructurado en las siguientes carpetas.

### src
Contiene el código del proyecto con el que se realiza el scrapping de la página web www.hackmageddon.com. En la carpeta existen los siguientes scripts:

- **main.py**: punto de entrada del programa. Se inicia el proceso de scraping mediante un objeto de la clase _BeautyScraper_.

- **scrapper.py**: contiene la implementación de la clase _BeautyScraper_ para generar el conjunto de datos a partir de la pagina web de la práctica. Esta clase contiene 4 métodos principales:
    
    - **start_scrapping**. Admite como parámetros de entrada una fecha de inicio (_ini_date_) y una fecha de fin (_fin_date_) para seleccionar el periodo de tiempo sobre el cual se realizará el scrapping. Adicionalmente, permite la opción de escoger entre el driver empleado ('chrome' o 'firefox') mediante el parámetro _driver_name_. En función del periodo de tiempo especificado se realiza el scrapping de las paginas web Timeline [1], Master Table 2018 [2] y Master Table 2017 [3].
    
    - **_scrap_timeline**. Admite como parámetros de entrada una fecha de inicio (_start_date_) y una fecha de fin (_end_date_) para seleccionar el periodo de tiempo sobre el cual se realizará el scrapping. Adicionalmente, permite la opción de escoger entre el driver empleado ('chrome' o 'firefox') mediante el parámetro _driver_name_. Este método permite scrapear las distintas tablas de los reports contenidos en el Timeline de la web. 
    
    - **_scrap_2017**. Admite como parámetros de entrada una fecha de inicio (_start_date_) y una fecha de fin (_end_date_) para seleccionar el periodo de tiempo sobre el cual se realizará el scrapping. Adicionalmente, permite la opción de escoger entre el driver empleado ('chrome' o 'firefox') mediante el parámetro _driver_name_. Este método permite scrapear el historial anual del año 2017. Se basa en la descarga de una archivo almacenado en google docs y un procesado para seleccionar el periodo de tiempo deseado.
    
     - **_scrap_2018**. Admite como parámetros de entrada una fecha de inicio (_start_date_) y una fecha de fin (_end_date_) para seleccionar el periodo de tiempo sobre el cual se realizará el scrapping. Adicionalmente, permite la opción de escoger entre el driver empleado ('chrome' o 'firefox') mediante el parámetro _driver_name_. Este método permite scrapear el historial anual del año 2018. Se basa en la descarga de una archivo csv a través de la interacción con un botón de JavaScript y un procesado para seleccionar el periodo de tiempo deseado.
     
- **scrapper_utils.py**. Script que contiene funciones auxiliares empleadas por la clase _BeautyScraper_. 

- **constants.py**. Script que contiene las constantes utilizadas por el programa.

### Logging
Carpeta utilizada para almacenar los distintos logs generados durante el proceso de scrapping. Para poder identificar el archivo con el momento en el que se inicia el proceso de rasgado web, se ha definido la siguiente nomenclatura: _scrapping dd-mm-YYYY HH.MM.SS.csv_. 

Cada uno de estos archivos, contiene la siguiente información:
- **Fecha:** Momento en el que se ha realizado el proceso de scrapping.
- **Title:** Título del report sobre el que se extrae la información.
- **URL:** Dirección URL del report sobre la cual se realiza el rasgado web.
- **Status:** Informa sobre el éxito del scraping (OK); sobre el fracaso (KO) o sobre información adicional (INFO).
- **Scrapping Time**: Tiempo transcurrido entre que se ha realizado la petición y se ha extraído toda la información requerida.
- **Request Time:** Tiempo transcurrido en realizar la petición HTTP. 
- **Info:** Información adicional del proceso. Si el status es KO, este campo contiene el error.

### Drivers
Carpeta que contiene los drivers de Chrome y FireFox necesarios para poder ejecutar selenium. Estos drivers son compatibles con las versiones:
- **CHROME:**  Versión 81 de Google Chrome. Driver utilizado: ChromeDriver 81.0.4044.69 [4]
- **FIREFOX:** Versión > 60 de FireFox. Driver utilizado: GeckoDriver v.0.26 [5]
    
### Data
Carpeta utilizada para almacenar la información extraída por el programa al finalizar el scraping. Los datos obtenidos, son almacenados en formato csv. 

La carpeta data se divide en:
- **00_raw_:** Carpeta destinada a almacenar los datos crudos extraídos del proceso de web scrapping. Estos datos no han sido procesados, limpiados o manipulados. Adicionalmente, al tener 3 fuentes de datos distintas (Timeline, Master Table 2017 y Master Table 2018), los archivos almacenados se dividen en:
     
     - **_scrapping YYYY-mm-dd HH.MM.SS.csv_**: contiene la información extraída del Timeline.
     
     - **_Master Data 2018 YYYY-mm-dd HH.MM.SS.csv_** o **_2018 Master Table.csv_**: contiene la información extraída de Master Data 2018.
     
     - **_Master Data 2017 YYYY-mm-dd HH.MM.SS.csv_** o **_2017 Master Table Sheet1.csv_**: contiene la información extraída de Master data 2017.

    Finalmente, los datos extraídos contienen los siguientes campos
    - **ID**: Identificador de registros de cada campo. No aplica para Master Table 2018.
    - **DATE**: Fecha en la que se ha realizado el ataque.
    - **AUTHOR**: Autor que ha realizado el ataque cibernético.
    - **TARGET**: Empresa o entidad receptora del ataque cibernético.
   - **DESCRIPTION**: Texto descriptivo de lo sucedido en el ataque.
   - **ATTACK**: Ataque realizado.
   - **TARGET_CLASS**:  Clasificación de las empresas o entidades receptoras del ataque cibernético.
   - **ATTACK_CLASS**: Clasificación del ataque cibernético según un conjunto de tipologías acotadas.
   - **COUNTRY**: País receptor del ataque cibernético.
   - **LINK**: URL con información adicional de lo ocurrido y del impacto del ataque.
   - **AUTHOR_REPORT**: Nombre del autor que ha publicado el report en el Timeline. No aplica para Master Table 2018 y 2017.
   - **DATE_REPORT**: Fecha de publicación del report en el Timeline. No aplica para Master Table 2018 y 2017.
   - **VIEWS**: Número de visualizaciones del report en el Timeline. No aplica para Master Table 2018 y 2017.
   - **TAGS**: Conjunto de etiquetas asignadas a un ciberataque que describen características de este.

- **01_clean:** Carpeta destinada a almacenar los datos procesados y limpios procedentes de _00_raw_. Durante la realización de esta practica, no se ha empleado esta carpeta.

### PDF
La carpeta "PRA1" contiene el documento explicativo de la práctica.

 ## Referencias
 [1] https://www.hackmageddon.com/category/security/cyber-attacks-timeline/
 
 [2] https://www.hackmageddon.com/2018-master-table/
 
 [3] https://www.hackmageddon.com/2017-master-table/
 
 [4] https://chromedriver.storage.googleapis.com/index.html?path=81.0.4044.69/
 
 [5] https://github.com/mozilla/geckodriver/releases



==================================================================
# Cyberattacks-History. PRA2
Partiendo de la motivación expuesta en la primera parte de la práctica, a continuación describimos la estructura de carpetas y de ficheros que permiten hacer seguimiento del trabajo de tratamiento y análisis que hemos abordado en la segunda parte de la práctica. 

Tal y como referimos en README.md, esta segunda parte del proyecto, trata de resolver los problemas de calidad de datos (valores ausentes, extremos, errores en la generación de ficheros, etc.) que tenían los ficheros en bruto, así como las agregaciones y procesamiento necesarios para disponer de ficheros útiles para el análisis.

Para ello, podemos hablar de 4 grandes tareas, cuya documentación y código soporte se presentan en la sección "Contenido":
- Análisis exploratorio preliminar en R para identificacar los problemas de Calidad del Dato.
- Corrección en los csv y mejora de las tareas previas de acondicionamiento, directamente mediante Python, con el objetivo de mitigar los problemas de valores ausentes por errores, o outliers.
- Planteamiento, análisis estadístico y obtención de conclusiones, a través de R.
- Aplicación de técnicas de visualización, para aportar conclusiones gráficas y explicaciones adicionales, a través de jupyter notebooks en python.

## Miembros del equipo
La actividad ha sido realizada por **Iván Ruiz** y **Joel Bustos**.

## Contenido
El proyecto está estructurado en las siguientes carpetas.

### src
Contiene el código en Python adicional al desarrollado en la PRA1. Este, se encuentra bajo el nombre **data_processing.py**, y realiza las tareas de preprocesamiento y corrección de errores detectados a través de los procesos de procesos de control de calidad.

### R_Analysis
- **M2.851_20192_JoelBustos_IvanRuiz-PRA2.rmd**: Archivo con markdown que recoge las tareas de análisis explotatorio y análisis estadístico que hemos llevado a cabo para la obtención de respuestas a las preguntas que nos planteábamos, y que hemos descrito y analizado en el documento explicativo de la práctica.

### Visual
Contiene el código de las representaciónes gráficas que hemos llevado a cabo en las etapas de interpretación y obtención de conclusiones para nuestro trabajo. La carpeta contiene los siguientes jupyters notebooks.
- **_attack_viz.ipynb_**: visualizaciones de las distribuciones de ataques.

- **_region_viz.ipynb_**: visualizaciones de las distribuciones de ataque a lo largo de los distintos continentes.

- **_sankey_viz.ipynb_**: visualizaciones de los parallel sets que relacionan el tipo de autor causante del ataque cibernetico, con el tipo de ataque realizado y el sector afectado.

### Data
Carpeta con los distintos ficheros fuente y tratados que hemos utilizado a lo largo de la práctica. 

La carpeta data se divide en:
- **00_raw_:** Carpeta con archivos en bruto, descritos en README_PRA1.md. Adicionalmente, para la segunda parte del análisis hemos añadido el siguiente fichero:
     
     - **_DatosAtaques_2017_2020_RAW_**: Información en bruto, agregada a partir de las extracciones individuales de la PRA1, con el único objetivo de poder llevar a cabo un análisis preliminar de algunas variables.
        
- **01_clean:** Carpeta destinada a almacenar los datos procesados y limpios procedentes de _00_raw_. En concreto, a través de los distintos procesos de acondicionamiento y limpieza de datos, hemos creado los siguientes ficheros:

     - **_EstadisticasAtaques2017_2020_Input.csv_**: Archivo con la información de ataques en el periodo 2017-2020, con las tareas de acondicionamiento que nos han permitido crear variables cuantitativas y diversas tareas de limpieza de datos, que describimos en el informe.
     - **_EstadisticasAtaques2017_2020_Input_Visualization.csv_**: Archivo utilizado para generar visualizaciones.
     - **_datos_test.csv_**: Nuevo archivo, con los datos más actualizados posibles (abril 2020), para uso como set de test para análisis de algunas de las medidas de precisión de los modelos implementados y descritos en la memoria.

- **99_aditional:** Carpeta con información complementaria que hemos necesitado utilizar en nuestro análisis. En concreto, contiene el siguiente fichero:

     - **_continent_country.xlsx_**: Relación de "Código de país"-"Continente" utilizado para el mapping de la información geográfica contenida en el dataset.


### PDF
La carpeta "PRA2" contiene el documento explicativo de la práctica.

 ## Referencias
 [1] https://www.hackmageddon.com/category/security/cyber-attacks-timeline/
 




<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="Licencia de Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />Este obra está bajo una <a rel="license" href="http://creativecomm  ons.org/licenses/by-nc-sa/4.0/">licencia de Creative Commons Reconocimiento-NoComercial-CompartirIgual 4.0 Internacional</a>