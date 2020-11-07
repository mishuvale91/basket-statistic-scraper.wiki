**# Bienvenidos al proyecto de basket-statistic-scraper wiki!**

![basketball](https://www.google.com/imgres?imgurl=https%3A%2F%2Fi.pinimg.com%2F236x%2Fe6%2Fd3%2Fa0%2Fe6d3a09b3a2904b77e8286450e2e7ac8.jpg&imgrefurl=https%3A%2F%2Fwww.pinterest.com%2Fpin%2F333899759873100004%2F&tbnid=Pzkrwm68M4NIxM&vet=12ahUKEwidh5Came_sAhWR6lMKHXaBBL0QMygCegUIARDHAQ..i&docid=QsRUB-GaDKb6_M&w=236&h=314&q=basquetbol&hl=es-419&ved=2ahUKEwidh5Came_sAhWR6lMKHXaBBL0QMygCegUIARDHAQ)

**Los integrantes son:**

* Juan Manuel Penalta Rodríguez
* Michaelle Estefanía Valenzuela Sangoquiza

**La estructura del proyecto es el siguiente:**

> csv
1. players_acb_2016_2020.csv
2. players_lega_2016_2020.csv
3. players_acb-lega_2016_2020.csv

> doc
`urls_acb.txt`
1. LICENSE
2. README.md

> src
1. ACBStatisticsScraper.py
2. LegaStatisticsScraper.py
3. LeagueScraperFactory.py
4. main.py
5. Utils.py

**Descripción de archivos en Pyhton (py)**

**1. ACBStatisticsScraper.py**

Este fichero se encarga de realizar la extracción de los datos de la liga de baloncesto ACB.
El método principal es _**getSeasonPlaters(season)**_, esta llama al método _**getSeasonTeams**_, para obtener todos los equipos de una temporada. 
Después recorre equipo por equipo a través del método _**getTeamGames**_, que el mismo devuelve una lista de los partidos jugados como local por el equipo. 
Para obtener cada partido se llama al método _**getGamePlayers**_, que se encarga de extraer finalmente las estadísticas de los jugadores que jugaron el partido respectivo.

**2.LegaStatisticsScraper.py**

Este fichero se encarga de realizar la extracción de los datos de la liga de baloncesto Lega. 
El proceso de extracción de la información se lo realiza de igual forma como se detallo en el fichero **“ACBStatisticsScraper.py”**.

**3.LeagueScraperFactory.py**

Es un fichero que siguiendo el patrón **“Factory”**, devuelve una instancia del scraper de la liga que se pida. En la versión actual sólo devuelve scrapers para la liga ACB y Lega.

**4.main.py**

Este fichero es el programa principal, que debe ser ejecutado a través de la línea de comandos. 
Se le utilizan tres parámetros:

**1.startSeason:** la temporada inicial desde la que se va a obtener los datos, para la práctica se toma los datos desde el año 2016.

**2.endSeason:** la temporada final hasta la que se va obtener lo datos, para la práctica se toma los datos hasta el año 2020.

**3.league:** se escoge la liga de donde se quiere obtener los datos.
Para la práctica se ha decidido solo tomar la liga ABC y Lega (“abc-lega”). 
Adicional, cabe mencionar que se pueden solicitar los datos de varias ligas separándolas por **“-“**.

**5.Utils.py**

Es un fichero que contiene métodos de utilidades:

•**getArgs:** devuelve los argumentos pasados por línea de comandos en un objeto args.

•**getLogger:** devuelve una instancia del objeto logger.

•**getfilePath:** devuelve el nombre del fichero donde se va almacenar los datos.

•**writeToCSV:** escribe los datos extraídos al fichero csv.

•**getRequest:** realiza la petición get. Se encarga además de controlar el tiempo que tardan las peticiones y añadir un delay en caso de que excedan en cierto margen. 




