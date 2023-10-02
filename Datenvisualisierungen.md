# Open-Source-Software zum Visualisieren von Daten

## Redash
* **Installation:** Sehr einfach (Vorgefertigtes Script mit Docker Compose)
  * Installationsanleitung: https://computingforgeeks.com/install-redash-data-visualization-dashboard-on-ubuntu/?expand_article=1 - Achtung das Skript hat bei mir eine alte Version (8.xx) installiert, ggf. muss man noch die Docker-compose Datei anpassen!
* **Datenquellen**: Man kann externe Datenquellen per HTTP nutzen: JSON, CSV, Excel(!). 
* **Datenkonvertierung**: Falls die Daten nicht das passende Format zur Erstellung einer Visualisierung haben, kann man per neue Datenquelle "Query Results" auch bestehende externe Datenquellen mit SQL konvertieren: https://redash.io/help/user-guide/querying/query-results-data-source
* **Visualisierungen: Sehr umfangreiche** Möglichkeiten
  * Vordefinierte Parameter für die Visualisierungen erstellen: https://redash.io/help/user-guide/querying/query-parameters
  * Filter erstellen: https://redash.io/help/user-guide/querying/query-filters
* Nachteile: 
  * GeoJson lassen sich nicht so gut verarbeiten, da lat und long nicht in getrennten Feldern stehen.

# weitere
Open Source

    Kibana, Grafana => vmtl. zu technisch & speziell?
    Limbas Open Source
    Redash
    Lightdash
    Chartbrew
    Metabase
    Apache Superset
    Jupyter Notebook
    CKAN bekommt bald ein Visualisierungsmodul mit Plotly
