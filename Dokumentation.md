
# Einführung
Innerhalb von Musikstücken gibt es Akkordabfolgen, die immer wiederkehrend auftreten. Bisher gibt es keine frei zugängliche Auswertung über in den Charts vorkommenden Akkordfolgen. Dies ist insbesondere deshalb von Relevanz, um Ähnlichkeiten der Melodien verschiedener Lieder zu identifizieren und ggf. Musik-Plagiate aufzudecken.
 
Es sollen sämtliche Lieder auf ähnliche Akkordfolgen untersucht werden. Dafür sollen Muster von Akkordstufen-Sprüngen aus einem Lied identifiziert und gegen alle anderen Lieder geprüft werden. Der Algorithmus bildet dabei aus den Intervallen der Lieder 3er-Fragmente (3-Gramme) und vergleicht diese miteinander. Anschließend wird auf Basis der Schnittmenge das Ähnlichkeitsmaß (Dice-Koeffizient) gebildet.

# Konzeption und Umsetzung der Toolkette
In der folgenden Abbildung ist die Toolkette der dafür notwendigen Big Data-Infrastruktur skizziert.

![Toolkette](https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/raw/master/images/architektur.png)

Die einzelnen Phasen der Verarbeitung werden in den folgenden Unterkapiteln nähern erläutert.

## Preparation
Es werden zwei unterschiedliche Datenquellen verwendet:

* Audioscrobbler (Last FM)
 * Dort wird eine XML-Datei mit den aktuellen Charts geladen
 * http://ws.audioscrobbler.com/2.0/?method=geo.getTopTracks&api_key=0f7f9f27dfcb1edfab7c5e07615ab9a3&country=germany&limit=100

* MusicGraph
 * Für jeden einzelnen Song werden über diese APIs Akkordstufenabfolgen bezogen. 
 * https://developer.musicgraph.com/api-docs/v2/tracks
 * https://developer.musicgraph.com/api-docs/v2/track-acoustical-features

Es handelt sich dabei um frei zugängliche APIs, die jedoch mit Beschränkungen versehen sind (max. Anzahl von Anfragen je Zeiteinheit). Die Beschränkungen sind für den Prototypen akzeptabel bzw. können umgangen werden.

## Ingest
In diesem Teil wird Datenaufnahme in das HDFS näher erläutert.

Warum kommen Flume, Spark Streaming, Sqoop etc. nicht in Frage? Wie wurde es stattdessen realisiert?

## Staging
Auswahl und Erläuterung von:
- Dateiformate
- Komprimierungsformate

Erläuterung geeigneter Strategien für das Aufteilen der Daten in HDFS.

Access Control Regeln und Organisation der Daten für Mandantenfähigkeit erläutern.

Regeln für Retention/Lifecycle/Data Management erläutern.

## Processing
Transformation, Analytics, Machine Learning

Spark, Spark ML, HBase, Solr
## Access
Spring Boot, JQuery, Bootstrap
## Automation
Oozie
## Production
Beschreibung von Cluster-Umgebung

# Zusammenfassung
Was haben wir erreicht? Was hat nicht so gut geklappt?

# Ausblick
Was muss noch gemacht werden?