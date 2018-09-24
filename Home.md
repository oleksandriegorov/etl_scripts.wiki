Welcome to the etl_scripts wiki!

## Populate CSV file from MySQL database query results:
```bash
from_mysql_to_csv.py
usage: from_mysql_to_csv.py [-h] -c CONFIG -o OUTPUTCSV
from_mysql_to_csv.py: error: argument -c/--config is required
usage: from_mysql_to_csv.py [-h] -c CONFIG -o OUTPUTCSV

Generate csv file from results of a database query

optional arguments:
  -h, --help            show this help message and exit
  -c CONFIG, --config CONFIG
                        path to configuraion file
  -o OUTPUTCSV, --outputcsv OUTPUTCSV
                        path to resulting output configuration file
```