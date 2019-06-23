Welcome to the OHDMImportTool wiki!

This tool allows you to import Shapefiles into a cache database. The user can access the cached data to update the meta data of shapes like valid dates, the name or the classification of the shape.

Currently it is in a alpha stage, tested with [shapefiles from OHM](https://github.com/OpenHistoricalMap/data).

# Requirements

To let it run on your system you need following things configured/installed:

1. TomCat 9.X
2. PGPASSWORD environment variable for the corresponding database
3. MAVEN
4. PostGIS

Shapefiles which are desired to be imported need the following files:
1. Shapefile (.shp)
2. (.shx)
3. (.dbf)

# HowTo Import

1. Start the application (you can set it up manually or using your IDE by creating a configuration and letting it run)
2. Call "localhost:8080" in your preferred browser.
3. Zip the Shapefiles and its data, upload it using the UI.
4. After a successful import the page will display a JSON containing a key (copy this!)
5. Now go to localhost:8080/ShapeUpdate.html and insert the key into the textfield titled "key"
6. Press "Get Shapes"

Now all shapes belonging to the key are displayed with their corresponding data, which can be updated using the "update" button beneath the map.

# The internal process

## Data model

To store the imported data 2 Databases are used.

### Temp

This database contains all the information of a uploaded ZIP-file containing the shapefile and its meta information. Each imported shapefile will have its own table. The key is 

### ImportedCache

This database contains the necessary data from the uploaded ZIP-file. It is transferred from the Temp-database.

## Classes

* Logger: designed to log (WIP)
* Config: desired to load config files (WIP)
* ImportResult: Is serialized and sent back to the client with the imported shapes from the cache


## The Import tool

Related classes:

## The Update tool