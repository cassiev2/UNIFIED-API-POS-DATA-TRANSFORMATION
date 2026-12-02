# UNIFIED-API-POS-DATA-TRANSFORMATION

INFO U762 Interoperability Â· Module 6, Assignment Â· Llewellyn VanDelinder

## What this app does
When the trigger command is run it pulls the data from the designated source, which gets items in JSON format and gets orders using SOAP, getting XML back. After the data is extracted, it is transformed. The ETL core script normalizes it by transforming values into a standardized format required by the database before it is written. This would be used by different business units, different locations, so that they can have the data extracted in the format, column names, and column types from their system and with defined rules, data normalized and written to a centralized database. This type of pipeline would be used for a centralized data warehouse.

## Requirements
- Python 3.11
- Git
- Packages: flask, flask-sqlalchemy, requests, lxml, schedule, spyne, faker

## Initial Setup


### Clone the repo
- Open a terminal and set the directory to where you keep your projects
- Clone the repo, run: `git clone https://github.com/cassiev2/UNIFIED-API-POS-DATA-TRANSFORMATION.git`
- Change to the new folder: `cd UNIFIED-API-POS-DATA-TRANSFORMATION`

### Create the virtual environment
- Create the "venv" folder with Python's built-in venv package, run: `py -3.11 -m venv venv`
- Enter the virtual environment, run: `.\venv\Scripts\activate`
- Confirm the prompt looks like this: "(venv) PS D:\GitHub\UNIFIED-API-POS-DATA-TRANSFORMATION>"

### Install the packages
- Run: `pip install -r requirements.txt`

## How to run it
- Open a terminal in the repo folder and enter the virtual environment: `.\venv\Scripts\activate`
- Start the app, run: `python app.py`
- Create source data loaded into memory, run: `python trillionaire-pos-api\main.py`

## How it works
- main.py: the script that creates source data loaded in memory for the extract as there isn't an actual source database
- app.py: the API code, the doorway
- config.py: configures the extract sources for items and and orders
- etl_core.py: the transformation of extracted data and return of normalized formatted data
- ingestion.py: the pull functionality activated by the trigger command 
- models.py: defines the database structure and the database creation

## Test results
<!-- Paste each curl command (or test command) and what came back. -->

# Before change in transformation

curl http://localhost:8080/api/unified/records?source_type=items

[{"created_at":"2026-12-02T02:12:12.483018","currency":"USD","id":1,"quantity":34,"sku_id":1,"sku_name":"Wall Game","source_type":"items","status":"available","total_price":995564.1,"transaction_date":"2026-06-23T20:59:38.150625","unit_price":995564.1},

curl http://localhost:8080/api/unified/records?source_type=orders
[{"created_at":"2026-12-02T02:12:12.483018","currency":"USD","id":101,"quantity":1,"sku_id":100,"sku_name":"Treat Week","source_type":"orders","status":"pending","total_price":9829825.38,"transaction_date":"2026-10-10T21:38:27.418180","unit_price":9829825.38},

# After change in transformation

curl http://localhost:8080/api/unified/records?source_type=items

[{"created_at":"2026-12-02T04:07:35.088215","currency":"USD","id":1,"quantity":34,"sku_id":"SPTBG-1","sku_name":"Wall Game","source_type":"items","status":"available","total_price":995564.1,"transaction_date":"2026-06-23T20:59:38.150625","unit_price":995564.1},

curl http://localhost:8080/api/unified/records?source_type=orders

[{"created_at":"2026-12-02T04:07:35.088215","currency":"USD","id":101,"quantity":6,"sku_id":"SPTBG-12","sku_name":"Goal Although","source_type":"orders","status":"pending","total_price":19448996.28,"transaction_date":"2026-11-24T16:21:08.983335","unit_price":3241499.38},

## Reflection
See [REFLECTION.md](REFLECTION.md).

