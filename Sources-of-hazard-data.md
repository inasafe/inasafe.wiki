# Flood:

Title   | URLS | Data Types | Notes
------- | ---- | ---------- | -----
FEMA to Postgis | [GitHub Page](https://github.com/seabre/fema-nfhl-postgis-load)| PostGIS | A script that will bulk load all data from FEMA (for whole of USA) into a postgis databbase
Dartmouth Flood Observatory | [home page](http://floodobservatory.colorado.edu) and [wfs](http://floodobservatory.colorado.edu/geoserver/wfs) | Flood data for rivers, dams and terrestrial floods | They have a global dataset of ~4500 major flood events with displacement counts. The data are very course. Take note of the naming convention of the published layers - the first part of the names are the north and east location for that layer.
Unosat Floods | [Unosat search](http://floods.unosat.org/geoportal/catalog/search/search.page) | REST, Google Earth, ArcExplorer, ArcGIS, WMS, WFS, GDB | Searchable interface for flood data including Plieades, TerraSARX, Sentinel etc. Derived products. Products seem to be created on an ad-hoc basis.
Deltares | [Deltares notes](http://oss.deltares.nl/web/delft-fews/connecting-with-delft-fews) | | 
Ithacaweb | [Map portal](http://erds.ithacaweb.org/#warnings) | [WMS](http://ithacaweb.org/geoserver/erds/wms) and [WFS](http://ithacaweb.org/geoserver/erds/wfs) | Realtime high precipitation alerts at different time intervals
NASA GPM and TRMM | [PMM Website](http://pmm.nasa.gov/data-access), [GPM Downloads](http://pmm.nasa.gov/data-access/downloads/gpm) | Tiff, HDF | Satellite Microwave based precipitation monitoring. GPM : Microwave Rainfall Detection TRMM : was turned off on April 8, 2015
PEGE | [PEGE Online](https://www.pegelonline.wsv.de/gast/start) | WMS, WFS | Online source of flood data for German
PosokBanjir | [Tabular](http://www.poskobanjirjkt.net) [Map](http://www.poskobanjirjkt.net/ShowMap.aspx)| Website | Online source for floodgate levels in Jakarta
BPBD Jakarta | [BPBD Geonode](http://gis.bpbd.jakarta.go.id) | SHP and all others supported by GeoNode | Many useful datasets for Jakarta (and greater Indonesia?)
FloodTags | [FloodTags](https://www.floodtags.com) [API Signup](https://www.floodtags.com/signup/) | API | The data is available is limited to one month of history and contains only a small number of languages. If you are an academic institute, water manager or other interested party, you can send a request for additional data and processing to info@floodtags.com. Please explain your research or use-case in brief. | 
Pusfatja | [Website](http://pusfatja.lapan.go.id/sawah.php) | WebSite | Flood forecast data for Indonesia - possibly we can extract tiff products. | 
NRT Global Flood Mapping | [Website](https://floodmap.modaps.eosdis.nasa.gov) | Website | MODIS derived flood data globally from NASA. This site is labelled experimental |
Copernicus Flood Sources | [Website](http://globalfloods.jrc.ec.europa.eu/links/) | Website | A range of flood products derived from Copernicus data. Global coverage. |
Global Flood Mapping System | [WebSite](http://flood.umd.edu) and [Product downloads](http://eagle1.umd.edu/flood/download1km/) | Website + Datasets | GeoTiff global flood data at 1km resolution. The downloads are in zipped GeoTiff files. Download links provided by [Dr. Huan Wu](huanwu@umd.edu) - there is no link visible on the web site.
Cloud to street | [WebSite](http://www.cloudtostreet.info) and [Product downloads](http://www.cloudtostreet.info/free-flood-map.html) | Website + Datasets | Format unknown. Appear to have a commercial service offering. State that they have global coverage.
HeVE | [WebSite](http://assess-risk.info/#/) | Website | Format unknown. Databse of hazard and exposure data world wide. GFDRR sponsored site.


# Earthquake:

Title   | URLS | Data Types | Notes
------- | ---- | ---------- | -----
USGS Quakes | [JSON Feed](http://earthquake.usgs.gov/earthquakes/feed/v1.0/summary/all_month.geojson) | GeoJSON | Global feed of quakes from the USGS. Worth checking if they have other feeds too. Easily opening in QGIS using the protocol tab in add vector layer.
Human Induced Quakes | [Article](http://www.nature.com/news/risk-of-human-triggered-earthquakes-laid-out-in-biggest-ever-database-1.22693) [Database](http://inducedearthquakes.org)| Excel | The Human-Induced Earthquake Database (HiQuake) is a database compiled by Miles Wilson, a hydrogeologist at Durham University, and several of his colleagues, containing 728 examples of earthquakes have been identified as being potentially caused by human activity in the last 149 years. Check out the database. (This text from Understanding Risk newsletter)

# Drought:

Title   | URLS | Data Types | Notes
------- | ---- | ---------- | -----
Stream | [Web Site](http://stream.princeton.edu) | NetCDF, ASCII Grid | They use ILWIS for remote sensing work, generating products form MODIS, LANDSAT ?. Coverage is Africa and Latin America.
GeoGlam | [Web site](http://www.geoglam-crop-monitor.org/index.php) | ? | They produce drought based crop risk indexes globally based on MODIS data. It's not clear if  / how to download the data.
US Drought Monitor| [Web Site](http://droughtmonitor.unl.edu/MapsAndData/GISData.aspx) | SHP, KML, XLS etc. | US Specific drought datasets dating back to 2000. Data are provided in hex bins.



Others: This sheet may have many useful sources: https://docs.google.com/spreadsheets/d/1utQRlrX3lJniBjWE3rNjLZeTRsbjH-zdjxNmXhhvO9Q/edit?hl=en_US#gid=46

EMDAT maintains a global database of disasters and their impacts:

https://www.emdat.be/emdat_db/
