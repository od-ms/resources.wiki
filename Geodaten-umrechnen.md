Viele der von kommunalen Ämtern verwendete Geodaten haben das Format

```32U UTM-Koordinaten (WGS84) / EPSG 32632```

Damit man das mit den üblichen Web-Standardtools verwenden kann, muss man das umrechnen in 

```Dezimalgrad (WGS84) (Latitude + Longitude) / EPSG 4326```

Das geht z.B. mit folgendem Python Code: 

```python
from pyproj import Transformer
transformer = Transformer.from_crs("EPSG:32632", "EPSG:4326")
print( transformer.transform(405473.403,5750441.498) )
```

Beispiel-Python-Skript in dem die Konvertierung zum Einsatz kommt: https://github.com/od-ms/converter-scripts/blob/master/tischtennisplatten/combine_datasets.py

Mehr Infos findet man unter diesen Links: 
* https://opendata.duesseldorf.de/blog/wgs-utm-etrs-ein-paar-informationen-zu-geobasisdaten-und-georeferenzsystemen
* https://www.koordinaten-umrechner.de
* https://gis.stackexchange.com/questions/78838/converting-projected-coordinates-to-lat-lon-using-python