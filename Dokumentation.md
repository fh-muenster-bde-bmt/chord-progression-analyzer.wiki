
# Einführung
Innerhalb von Musikstücken gibt es Akkordabfolgen, die immer wiederkehrend auftreten. Bisher gibt es keine frei zugängliche Auswertung über in den Charts vorkommenden Akkordfolgen. Dies ist insbesondere deshalb von Relevanz, um Ähnlichkeiten der Melodien verschiedener Lieder zu identifizieren und ggf. Musik-Plagiate aufzudecken.
 
Es sollen sämtliche Lieder auf ähnliche Akkordfolgen untersucht werden. Dafür sollen Muster von Akkordstufen-Sprüngen aus einem Lied identifiziert und gegen alle anderen Lieder geprüft werden. Der Algorithmus bildet dabei aus den Intervallen der Lieder 3er-Fragmente (_3-Gramme_) und vergleicht diese miteinander. Anschließend wird auf Basis der Schnittmenge das Ähnlichkeitsmaß (_Dice-Koeffizient_) gebildet.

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

Es handelt sich dabei um frei zugängliche APIs, die jedoch mit Beschränkungen versehen sind (max. Anzahl von Anfragen je Zeiteinheit). Außerdem können bei der Audioscrobbler-API maximal 1000 Songs auf einmal abgefragt werden. Die Beschränkungen sind für den Prototypen akzeptabel bzw. können umgangen werden.

## Ingest
In diesem Teil wird Datenaufnahme in das HDFS näher erläutert.

Flume und Spark Streaming wurden nicht verwendet, da diese Tools auf Streaming-Daten basieren. Die innerhalb dieses Projektes angesprochenen APIs liefern dagegen keine kontinuierlichen Datenflüsse, sondern beim Aufruf dynamisch generierte Daten (in XML/JSON). Streaming-APIs konnten für den Anwendungsfall nicht gefunden werden.

Stattdessen wurde ein klassisches Java-Programm entwickelt, welches Musikstücke inkl. Künstler und Titel in einer XML-Repräsentation (vgl. Audioscrobbler) liest. Die Musikstücke werden innerhalb des Programms über Aufrufe gegen die MusicGraph-APIs um Akkordstufen-Informationen angereichert und in einem JSON-Format im HDFS abgelegt.

Das Programm wird im Prototypen sequenziell ausgeführt, ist jedoch grundlegend parallelisierbar. Die Charts könnten in einzelne Datenbereiche partitioniert und auf mehrere Worker-Instanzen des Programms aufgeteilt werden.

## Staging
### Informationsarchitektur
Die zu speichernden Daten sollten im HDFS in einer sinnvollen Verzeichnisstruktur angelegt werden, die eine parallelisierte Verarbeitung erlaubt.
Es ist daher in folgende Verzeichnisse unterschieden worden:
* /incoming
* /complete
* /failed

In /incoming wird die XML-Datei mit den aktuellen Charts abgelegt.
In /complete wird eine JSON-Datei abgelegt, in der sämtliche Lieder mit Akkordreihenfolgen gespeichert sind.
In /failed wird eine JSON-Datei mit allen Liedern gespeichert, zu denen keine Akkordreihenfolgen ermittelt werden konnten.
Ein /working-Verzeichnis ist nicht notwendig, da die Zwischenergebnisse im Arbeitsspeicher gehalten werden. Erst bei zu vielen gleichzeitigen Workern auf einer Maschine sollte eine Persistierung erfolgen. 

Auf eine zusätzliche Komprimierung der Daten im HDFS wurde für den Prototyp verzichtet, da das weiter unten beschriebene JSON-Ausgabeformat schon sehr kompakt ist. Eine Komprimierung erfordert zudem eine höhere Rechenleistung. Wenn die Datenmenge später sehr groß wird, kann der Netzwerkverkehr dadurch ggf. stark ausgelastet werden. Da der Ausbau der Netzwerk-Infrastruktur mit besonderes hohen Kosten verbunden ist, ist der Einsatz einer Komprimierung sinnvoll. Einen guten Kompromiss zwischen hoher Rechenleistung und Komprimierungsstärke stellt Snappy dar.

### Datenformat
Als Datenformat wurde eine JSON-Repräsentation gewählt:

{
    "title": "__Musiktitel__",
    "intervals": [ __Integer-Array__ ],
    "key": "__Grundtonart__",
    "mode": __Moll oder Dur (Integer)__,
    "artist": "__Künstler__"
}


**Beispiel**:

{"title":"Lean On (feat. MØ & DJ Snake)","intervals":["4","10","2","3","9","10","2","8","2","2","8","2","2","8","2","2","3","7","2","8","2","2","3","5","2","5","5","2","2","3","5","2","2","10","2","3","7","2","8","2","2","8","2","2","8","2","2","3","5","2","2","8","2","2","3","5","2","2","8","2","2","3","5","2","2","8","2","2","3","5","2","2","8","2","2","3","5","2","2","8","2","2","3","5","2","2","10","2","3","5","2","2","10","2","10","2","10","2","3","7","2"],"artist":"Major Lazer","key":"Gm","mode":1}

Jeder Datensatz wird in dem oben definierten Format hintereinander in einer Datei abgespeichert.

JSON ist im Vergleich zu XML ein kompakteres Format und lässt sich mit weniger Entwicklungsaufwand auslesen und erzeugen. Einzelne XML-Nodes zu adressieren und auszulesen, ist in der Regel aufwendiger.

**@Theresa**: Access Control Regeln und Organisation der Daten für Mandantenfähigkeit erläutern. Evtl. mit in das Kapitel Informationsarchitektur aufnehmen.

**Regeln für Retention/Lifecycle/Data Management erläutern. ?????? (Gibt 10 Punkte)**

## Processing
Transformation, Analytics, Machine Learning

Spark, Spark ML, HBase, Solr

N-Gramm-Algorithmus erläutern

## Access
Spring Boot, JQuery, Bootstrap

**@Tim**: Bitte deine Arbeit dokumentieren! Nimm das was du präsentieren willst und beschreib das hier.

## Automation
Zur Automatisierung der Toolkette wird eine Apache Oozie Datapipeline verwendet. 
Oozie ist ein zeit- und ereignisgesteuertes Workflow-Management-System, welches sehr gut in den Apache Hadoop Stack integrierbar ist. Es unterstützt eine Vielzahl von Hadoop Jobs, aber auch systemspezifische Jobs (wie z.B. Shell und Java-Ausführung). Außerdem hat es den Anspruch skalierbar, zuverlässig und erweiterbar zu sein. [1] Alternativen sind Azkaban und Luigi.

Zur Verwaltung der Oozie Workflows wird das webbasierte Tool _Hue_ verwendet anstatt einer Ausführung auf der Konsole.

Im ersten Schritt wird die Workflow Übersicht in Hue (http://10.60.67.3:8000/oozie/list_workflows/) aufgerufen. Dort muss ein neuer Workflow erstellt werden (Klick auf "Create").

Danach öffnet sich der Workflow Editor. Dort können per Drag&Drop verschiedene Jobs in den Workflow eingebunden und konfiguriert werden. Für das Projekt wurden hauptsächlich Shell- und Java-Jobs verwendet.

![Workflow](https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/raw/master/images/Workflow.png)

In der Abbildung ist der Workflow grob ersichtlich. Zuerst wird eine XML-Datei mit den Charts von Audioscrobbler eingelesen und im HDFS gespeichert. Danach werden für jeden Song zusätzlich Akkordinformationen ermittelt und als JSON-Datei im HDFS persistiert. Im Anschluss daran liest der Spark Data Processor die Daten ein und speichert sie in HBase sowie als CSV-Datei für Solr. Die beiden letzten Schritte werden parallel abgearbeitet. Einmal wird aus der vormals erzeugten CSV-Datei der Solr Index aktualisiert. Ansonsten wird für die Songs der N-Gramm-Algorithmus ausgeführt und die Ähnlichkeitswerte berechnet sowie gespeichert. 
 
Für jeden einzelnen Job gibt es eine Bearbeitungsansicht, wo spezifische Einstellungen dafür hinterlegt werden können (z.B. Name, Speicherort, etc.). Im Projekt wurden für jeden Job folgende Einstellungen gesetzt:


Shell Action 
>
Name: "Charts_einlesen"
>
Shell Command: "%Verweis auf Hue-Workspace%/getCharts.sh"
>
Files: "%Verweis auf Hue-Workspace%/getCharts.sh"

Java Action

> Name: "Daten_konsolidieren"

> Jar Name: "%Verweis auf Hue-Workspace%/fetcher.jar"

> Main class: "de.fh_muenster.fetcher.App"

Shell Action

> Name: "Spark_Data_Processor"

> Shell command: "%Verweis auf Hue-Workspace%/sparkDataProcessor.sh"

> Files: "%Verweis auf Hue-Workspace%/sparkDataProcessor.sh"

Shell Action

> Name: "Solr_Index_generieren"

> Shell Command: "%Verweis auf Hue-Workspace%/solrIndexGenerator.sh"

> Files: 

> "%Verweis auf Hue-Workspace%/solrIndexGenerator.sh"

> "/tmp/songData/solr.csv"

Shell Action

> Name: "Spark_Pattern_Detector"

> Shell Command: "%Verweis auf Hue-Workspace%/sparkPatternDetector.sh"

> Files: "%Verweis auf Hue-Workspace%/sparkPatternDetector.sh"

Der Hue-Workspace für den Workflow kann über das Ordner-Symbol im Workflow Editor erreicht werden. Die einzelnen hochzuladenden Shell-Skripte werden im Repository unter /oozie hinterlegt. Je nach Ausführungsumgebung müssen in den Shell-Skripten evtl. Pfade angepasst werden (z.B. Speicherorte für JARs). Die runnable JARs können aus den Java-Projekten im Repository erzeugt werden.

Der letzte Schritt ist die Anlage eines Coordinator, um die Datapipeline zeitgesteuert starten zu können. Auch das kann über Hue erfolgen. Dafür wird die Coordinator Übersicht geöffnet (http://10.60.67.3:8000/oozie/list_coordinators/) und mit einem Klick auf "Create" ein neuer Coordinator erzeugt.

Dort muss ein Name für den Coordinator angegeben werden sowie der auszuführende Workflow ausgewählt werden.
Danach kann der Zeitraum definiert werden, in welchem der Coordinator laufen soll.
Neben der Zeitzone kann dort eingestellt werden, zu welcher Uhrzeit der Workflow periodisch ausgeführt werden soll (z.B. 2 Uhr nachts).
Im Anschluss die restlichen Einstellungen bestätigen und den Coordinator speichern.
Per Klick auf "Submit" wird der Coordinator aktiviert.

![Workflow erfolgreich ausgeführt](https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/raw/master/images/WorkflowSuccessful.png)

Die Ausführung des Workflows konnte insgesamt erfolgreich durchlaufen werden (vgl. Abbildung oben).

## Production
### Big Data Distribution
Beschreibung von Cluster-Umgebung

Was nutzen wir? Warum nutzen wir das? Vor- und Nachteile

### Continuous Integration
Es ist im Rahmen des Projekts die Continuous Integration Plattform Jenkins aufgesetzt worden. Ebenso ist ein Git Plugin dafür installiert und konfiguriert worden. Die Builds konnten jedoch nicht erfolgreich durchgeführt werden, da der Jenkins keine Verbindung zu Github herstellen konnte (Connection Timeout). 

Die Installation des Jenkins wurde nach folgender Anleitung durchgeführt:

http://pkg.jenkins-ci.org/redhat/

Bei der Ausführung von yum gab es einen Connection Timeout, sodass dafür ein Proxy konfiguriert werden musste.
Dafür wurde in den Dateien /etc/profile und /etc/yum.conf jeweils "export http_proxy=..." und "export no_proxy=..." gesetzt. Nach einem Neustart der Shell konnte der Befehl danach ausgeführt werden.

Aufgrund einer Portkollision mit Ambari wurde in der Datei /etc/sysconfig/jenkins der Parameter JENKINS_PORT auf "9998" geändert. Danach wurde Jenkins mit dem Konsolen-Befehl "service jenkins start" gestartet.

Nach einem Aufruf des Jenkins im Browser konnte man über "Jenkins verwalten" zu "Plugins verwalten" gelangen. Dort musste in der Lasche "Erweiterte Einstellungen" ebenfalls ein Proxy konfiguriert werden, damit die Plugins "Git plugin" und "GitHub plugin" installiert werden konnten.
Über "Jenkins verwalten" und "System konfigurieren" muss danach noch eine Maven Version hinzugefügt werden, die anschließend automatisch installiert wird.

Im nächsten Schritt wurde ein Jenkins-Job für ein Maven Projekt angelegt und auf das Repository "git@github.com:fh-muenster-bde-bmt/chord-progression-analyzer.git" verwiesen. Ebenso wurde ein SSH-Public-Key auf der Maschine erzeugt, welcher auf GitHub in den Settings hinzugefügt wurde.

Eine Ausführung des Jobs lieferte einen Connection Timeout.


# Zusammenfassung
Was haben wir erreicht? Was hat nicht so gut geklappt?

MusicGraph-API liefert nicht zu jedem Song Akkordinformationen (unvollständig)

# Ausblick
Was muss noch gemacht werden?

# Quellen
[1] http://oozie.apache.org/