## Linked Data

* **WebVOWL: Web-based Visualization of Ontologies** - OWL Ontologien visuell als interaktiven Graph darstellen: http://vowl.visualdataweb.org/webvowl.html
* **Semantic Web and Linked Data: Ontologies and Frameworks** - Große Linksammlung zu Linked Data: https://guides.library.ucla.edu/semantic-web/semantic_web_ontologies
* **Protege: Suite of tools to construct domain models and knowledge-based applications with ontologies (Open Source)** - Tool zum Ontologien erstellen, webbasiert oder Desktop: https://protege.stanford.edu/

Tabellarische Daten in RDF umwandeln: 
* **PLASMA: Platform for Auxiliary Semantic Modeling Approaches** - Visuelles Open Source Tool um semantische Modelle zu erstellen, und (CSV)-Daten zu importieren: https://github.com/tmdt-buw/plasma
* **Karma: Data integration tool** - Im Prinzip das gleiche wie Plasma: https://usc-isi-i2.github.io/karma


## Standards

* **Frictionless Data** - https://frictionlessdata.io
  * Der Ansatz erscheint sinnvoll: Die Originaldaten können im CSV-Format bleiben und müssen nicht angepasst werden. Statt dessen werden JSON-Dateien dazugelegt. Durch deren standardisiertes Metadatenformat werden die Inhalte der CSV-Dateien näher beschrieben.
  * Das Format eignet sich in gewisser Weise für Linked Open Data, da auch RDF-Verlinkungen eingebaut werden können: https://specs.frictionlessdata.io/table-schema/#rich-types
  * Es gibt bereits Tools, die beim Erzeugen und beim Anwenden dieses Formats unterstützen, sowie Programmierbibliotheken für gängige Priogrammiersprachen. Beispiele: 
  * Durch den Data Package Creator können die benötigten JSON-Dateien interaktiv erstellt werden: https://create.frictionlessdata.io
  * Auf Dathub.io können bestehende Frictionless Datapackages interaktiv erkundet werden: https://datahub.io/
  * FRAGE: Wie unterscheidet sich Frictionless Data vom W3C "Model for Tabular Data and Metadata on the Web"? Siehe https://www.w3.org/TR/2015/REC-tabular-data-model-2015121 -> Antwort: Es unterscheidet sich nun mal. Rufus Pollock hatte versucht, die Standards näher zusammenzubringen, aber die Frictionless "Group" wollte nicht und hat die Vorschläge in einer Telko abgelehnt: https://github.com/w3c/csvw/issues/702 ("[...]does not have wide support in the Working Group as continuing discussion will threaten eventual success of the group")
* **Smart Data Models** - https://smartdatamodels.org
* **LinkML & Schemasheets** - https://linkml.io/schemasheets
  * Mit LinkML (Modellierungssprache) können Schemata (Modelle) in YAML oder Excel (="Schemasheets") erstellt werden. Es gibt viel Dokumentation, etwas Beispielcode und Tooling.
* "Algorithmregister" definiert einen Standard zur Beschreibung von "algorithmischen Werkzeugen". Diese Liste kann von öffentlichen Einrichtungen ausgefüllt werden, um Transparenz darüber zu schaffen, wo Entscheidungen in Kommunalverwaltungen durch Algorithmen unterstützt/beeinflusst/getroffen werden - https://www.algorithmregister.org/
* **Schema.Org** - DER Standard für Meta-Daten - https://schema.org

## Initiativen der EU-Kommission

* **SEMIC Support Center** will öffentlichen Verwaltungen helfen, ihre Erfahrungen untereinander auszutauschen und sich gegenseitig bei der Verwirklichung des Datenbinnenmarktes zu unterstützen. Es gibt Spezifikationen, Piloten, Toolkits, Knowledge Hub, Vocabularies auf Github, etc - https://joinup.ec.europa.eu/collection/semic-support-centre
* **Data Spaces** Knowledge Base: https://dssc.eu/page/knowledge-base

# DCAT-AP.de

DCAT-AP.de ist der Metadatenstandard für alle Open-Data-Veröffentlichungen von deutschen Behörden. Bei der Datenpflege sieht man davon primär eine unübersichtliche und wenig selbsterklärende Menge an kryptischen Input-Feldern. Orientierung im Datenfeld-Dschungel gibt zum Glück das [DCAT-AP.de-Konventionenhandbuch von govdata.de](https://www.govdata.de/informationen/metadatenschema)

Wichtige Auszüge daraus: 
* Unter `dct:publisher` MUSS die Organisation eingetragen werden, die den Datensatz (im rechtlichen, nicht technischen Sinne) veröffentlicht.

Felder im DKAN der Stadt Köln: 

| Feld    | DCAT Entsprechung | Beschreibung |
| ------- | -------- | ------- |
| Author | dct:publisher  | unter dct:publisher MUSS die Organisation eingetragen werden, die den Datensatz (im rechtlichen, nicht technischen Sinne) veröffentlicht |
| Herausgeber (dct:publisher) | dct:publisher |  Überschreibt das Feld "Author"..? |
| Urheber (dcatde:originator)  | dcatde:originator | Urheber = Personen, die Urheberrechte an den Daten besitzen |
| Maintainer | dcatde:maintainer | Stellen oder Personen, die Verantwortung und Rechenschaftspflicht für die Daten und ihre angemessene Pflege übernehmen. |
| Bearbeiter | dct:contributor | Stellen oder Personen, die die Daten bearbeitet haben. |
| Autor | dct:creator  | Stellen oder Personen, die die Daten erstellt haben.|



```xml
<dcat:Catalog>
  <dct:description>Offizieller Open Data-Katalog der Stadt Münster</dct:description>
  <dct:publisher>
    <foaf:Organization>
    <foaf:name>Stadt Münster</foaf:name>
    <dct:type>foaf:Organization</dct:type>
    </foaf:Organization>
  </dct:publisher>
  <dct:title>opendata.stadt-muenster.de</dct:title>
  <dct:license rdf:resource="https://www.dcat-ap.de/def/licenses/20210721#dl-by-de/2.0"/>
  <foaf:homepage rdf:resource="https://opendata.stadt-muenster.de/welcome"/>
  <dct:language rdf:resource="http://publications.europa.eu/resource/authority/language/DEU"/>
  <dct:issued rdf:datatype="http://www.w3.org/2001/XMLSchema#dateTime">2021-09-30T18:25:55</dct:issued>
  <dcat:themeTaxonomy rdf:resource="http://publications.europa.eu/resource/authority/data-theme"/>
  <dct:modified rdf:datatype="http://www.w3.org/2001/XMLSchema#dateTime">2024-09-25T11:17:11</dct:modified>
  <dct:rights rdf:resource="https://opendata.stadt-muenster.de/nutzungsbedingungen"/>
  <dct:spatial rdf:resource="http://publications.europa.eu/resource/authority/place/DEU_MSR"/>

<dcat:dataset>
  <dcat:Dataset rdf:about="https://opendata.stadt-muenster.de/dataset/luftqualit%C3%A4tsindex-m%C3%BCnster-aktuell-und-historisch">
  <dct:description>  ...  </dct:description>
  <dct:title>Luftqualitätsindex Münster (aktuell und historisch)</dct:title>
  <dcatde:contributorID rdf:resource="https://opendata.stadt-muenster.de/"/>
  <dcat:contactPoint>
    <vcard:Kind>
      <vcard:fn>Open Data Koordination Münster</vcard:fn>
      <vcard:hasEmail>opendata@citeq.de</vcard:hasEmail>
      <dct:type>vcard:Kind</dct:type>
    </vcard:Kind>
  </dcat:contactPoint>
  <dcat:keyword>Umwelt und Klima</dcat:keyword>
  <dcat:keyword/>
  <dcat:theme rdf:resource="http://publications.europa.eu/resource/authority/data-theme/ENVI"/>
  <dct:accessRights>Public </dct:accessRights>
  <foaf:page>
    https://opendata.stadt-muenster.de/dataset/luftqualit%C3%A4tsindex-m%C3%BCnster-aktuell-und-historisch
  </foaf:page>
  <dct:identifier>30754712-3670-4d57-84bd-41c9d9e16aae</dct:identifier>
  <dct:language rdf:resource="http://publications.europa.eu/resource/authority/language/DEU"/>
  <dct:issued rdf:datatype="http://www.w3.org/2001/XMLSchema#dateTime">2024-10-02T10:13:06+02:00</dct:issued>
  <dct:modified rdf:datatype="http://www.w3.org/2001/XMLSchema#dateTime">2024-09-05T14:32:36+02:00</dct:modified>
  <dcatde:politicalGeocodingLevelURI rdf:resource="http://dcat-ap.de/def/politicalGeocoding/Level/municipality"/>
  <dcatde:politicalGeocodingURI rdf:resource="http://dcat-ap.de/def/politicalGeocoding/districtKey/05515"/>
  <dcat:distribution rdf:resource="https://opendata.stadt-muenster.de/dataset/luftqualit%C3%A4tsindex-m%C3%BCnster-aktuell-und-historisch/resource/d8546d24-e7e6-4b6f-a3c4"/>
  <dcat:distribution rdf:resource="https://opendata.stadt-muenster.de/dataset/luftqualit%C3%A4tsindex-m%C3%BCnster-aktuell-und-historisch/resource/de2d3040-ba76-4dd7-9bbe"/>
  </dcat:Dataset>
</dcat:dataset>
```
