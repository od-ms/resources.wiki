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
