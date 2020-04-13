# Cyberattacks-History
Este proyecto, pretende recopilar datos históricos de ciberataques, con el objetivo de crear una base de datos estructurada. De esta forma, esta base de datos, servirá para poder aplicar modelos predictivos que ayuden a los equipos de seguridad de una empresa. 

El proyecto se enmarca dentro de las prácticas de la asignatura "Tipología y ciclo de vida de los datos", del Máster Universitario en Ciencia de Datos, impartido por la Universitat Oberta de Catalunya.

Para la obtención de los datos, se ha desarrollado un rasgado web de la página https://www.hackmageddon.com/. A continuación, se detallan los autores del proyecto y su contenido.

# Miembros del equipo
La actividad ha sido realizada por Iván Ruiz y Joel Bustos.

# Contenido
El proyecto está estructurado en las siguientes carpetas.

## Src
Contiene el código del proyecto con el que se realiza el scrapping de la página web www.hackmageddon.com. En la carpeta existen los siguientes scripts:

**main.py**: punto de entrada del programa. Se inicia el proceso de scraping mediante un objeto de la clase BeautyScraper.

**scrapper.py**: contiene la implementación de la clase BeautyScraper para generar el conjunto de datos a partir de la pagina web de la práctica. Esta clase contiene 4 métodos principales:

* start_scrapping. Admite como parámetros de entrada una fecha de inicio (ini_date) y una fecha de fin (fin_date) para seleccionar el periodo de tiempo sobre el cual se realizará el scrapping. Adicionalmente, permite la opción de escoger entre el driver empleado ('chrome' o 'firefox') mediante el parámetro driver_name. En función del periodo de tiempo especificado se realiza el scrapping de las paginas web Timeline [1], Master Table 2018 [2] y Master Table 2017 [3].

* _scrap_timeline. Adminte como parámetros de entrada una fecha de inicio (start_date) y una fecha de fin (end_date) para seleccionar el periodo de tiempo sobre el cual se realizará el scrapping. Adicionalmente, permite la opción de escoger entre el driver empleado ('chrome' o 'firefox') mediante el parámetro driver_name. Este método permite scrapear las distintas tablas de los reports contenidos en el Timeline de la web.

* _scrap_2017. Adminte como parámetros de entrada una fecha de inicio (start_date) y una fecha de fin (end_date) para seleccionar el periodo de tiempo sobre el cual se realizará el scrapping. Adicionalmente, permite la opción de escoger entre el driver empleado ('chrome' o 'firefox') mediante el parámetro driver_name. Este método permite scrapear el historial anual del año 2017. Se basa en la descarga de una archivo almacenado en google docs y un procesado para seleccionar el periodo de tiempo deseado.

* _scrap_2018. Adminte como parámetros de entrada una fecha de inicio (start_date) y una fecha de fin (end_date) para seleccionar el periodo de tiempo sobre el cual se realizará el scrapping. Adicionalmente, permite la opción de escoger entre el driver empleado ('chrome' o 'firefox') mediante el parámetro driver_name. Este método permite scrapear el historial anual del año 2018. Se basa en la descarga de una archivo csv a través de la interacción con un botón de JavaScript y un procesado para seleccionar el periodo de tiempo deseado.

**scrapper_utils.py**: Script que contiene funciones auxiliares empleadas por la clase BeautyScraper.

**constants.py**: Script que contiene las constantes utilizadas por el programa.

## Logging
Carpeta utilizada para almacenar los distintos logs generados durante el proceso de scrapping. Para poder identificar el archivo con el momento en el que se inicia el proceso de rasgado web, se ha definido la siguiente nomenclatura: scrapping dd-mm-YYYY HH.MM.SS.csv.

Cada uno de estos archivos, contiene la siguiente información:

* Fecha: Momento en el que se ha realizado el proceso de scrapping.
* Title: Título del report sobre el que se extrae la información.
* URL: Dirección URL del report sobre la cual se realiza el rasgado web.
* Status: Informa sobre el éxito del scraping (OK); sobre el fracaso (KO) o sobre información adicional (INFO).
* Scrapping Time: Tiempo transcurrido entre que se ha realizado la petición y se ha extraído toda la información requerida.
* Request Time: Tiempo transcurrido en realizar la petición HTTP.
* Info: Información adicional del proceso. Si el status es KO, este campo contiene el error.

## Drivers
Carpeta que contiene los drivers de Chrome y FireFox necesarios para poder ejecutar selenium. Estos drivers son compatibles con las versiones:

* CHROME: Versión 81 de Google Chrome. Driver utilizado: ChromeDriver 81.0.4044.69 [4]
* FIREFOX: Versión > 60 de FireFox. Driver utilizado: GeckoDriver v.0.26 [5]

## Data
Carpeta utilizada para almacenar la información extraída por el programa al finalizar el scraping. Los datos obtenidos, son almacenados en formato csv.

### 00_raw
Carpeta destinada a almacenar los datos crudos extraídos del proceso de web scrapping. Estos datos no han sido procesados, limpiados o manipulados. Adicionalmente, al tener 3 fuentes de datos distintas (Timeline, Master Table 2017 y Master Table 2018), los archivos almacenados se dividen en:

* scrapping YYYY-mm-dd HH.MM.SS.csv: contiene la información extraída del Timeline.

* Master Data 2018 YYYY-mm-dd HH.MM.SS.csv o 2018 Master Table.csv: contiene la información extraída de Master Data 2018.

* Master Data 2017 YYYY-mm-dd HH.MM.SS.csv o 2017 Master Table Sheet1.csv: contiene la información extraída de Master data 2017.

Finalmente, los datos extraídos contienen los siguientes campos

* ID: Identificador de registros de cada campo. No aplica para Master Table 2018.
* DATE: Fecha en la que se ha realizado el ataque.
* AUTHOR: Autor que ha realizado el ataque cibernético.
* TARGET: Empresa o entidad receptora del ataque cibernético.
* DESCRIPTION: Texto descriptivo de lo sucedido en el ataque.
* ATTACK: Ataque realizado.
* TARGET_CLASS: Clasificación de las empresas o entidades receptoras del ataque cibernético.
* ATTACK_CLASS: Clasificación del ataque cibernético según un conjunto de tipologías acotadas.
* COUNTRY: País receptor del ataque cibernético.
* LINK: URL con información adicional de lo ocurrido y del impacto del ataque.
* AUTHOR_REPORT: Nombre del autor que ha publicado el report en el Timeline. No aplica para Master Table 2018 y 2017.
* DATE_REPORT: Fecha de publicación del report en el Timeline. No aplica para Master Table 2018 y 2017.
* VIEWS: Número de visualizaciones del report en el Timeline. No aplica para Master Table 2018 y 2017.
* TAGS: Conjunto de etiquetas asignadas a un ciberataque que describen características de este.

### 01_clean 
Carpeta destinada a almacenar los datos procesados y limpios procedentes de 00_raw. Durante la realización de esta practica, no se ha empleado esta carpeta. Se utilizará en la segunda práctica de la asignatura, para las labores de limpieza y acondicionamiento de datos.

## PDF
Carpeta que contiene el documento con el desarrollo de las explicaciones teóricas requeridas en la práctica.

## Referencias
[1] https://www.hackmageddon.com/category/security/cyber-attacks-timeline/

[2] https://www.hackmageddon.com/2018-master-table/

[3] https://www.hackmageddon.com/2017-master-table/

[4] https://chromedriver.storage.googleapis.com/index.html?path=81.0.4044.69/

[5] https://github.com/mozilla/geckodriver/releases



<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="Licencia de Creative Commons" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />Este obra está bajo una <a rel="license" href="http://creativecomm  ons.org/licenses/by-nc-sa/4.0/">licencia de Creative Commons Reconocimiento-NoComercial-CompartirIgual 4.0 Internacional</a>