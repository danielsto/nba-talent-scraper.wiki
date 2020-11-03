# Descripción
Práctica 1 de la asignatura Tipología y ciclo de vida de los datos 2020-2021 (primer semestre) del Máster en Ciencia de Datos de la Universitat Oberta de Catalunya.

# Miembros del equipo
La actividad ha sido realizada de manera individual por Daniel Sarmiento Rocha

# Ficheros del código fuente
* `src/main.py`: punto de entrada al programa, maneja los argumentos (opcionales)
* `src/scraper.py`: fichero encargado del web scraping propiamente. Funciones para extraer y descargar los datos en un `.csv`
* `src/utils.py`: funciones auxiliares para tratar o ampliar los datos extraídos por el proceso `scraper.py`
* `tests/test_utils.py`: tests para comprobar el correcto funcionamiento de las funciones del fichero `utils.py`
* `data/nba.csv`: fichero de salida con los datos resultantes del web scraping
* `data/teams.json`: fichero de equivalencias de las abreviaturas de los equipos de la NBA