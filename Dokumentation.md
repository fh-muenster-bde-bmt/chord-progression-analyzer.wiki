
# Einführung
Wem ist das noch nicht passiert: Man hört einen Song im Radio, der einem bekannt vorkommt. Das kann mit unterschiedlichen Aspekten zusammenhängen: Melodie, Rhythmus, Akkordfolgen, usw.

Mit unserem Projekt möchten wir ein prototypisches System entwickeln, mit dem Akkordfolgen populärer Songs miteinander verglichen werden. Da die Anzahl der Akkorde auf 12 beschränkt ist, treten bestimmte Akkordabfolgen häufiger auf. Unser System soll die Akkordmuster eines angegebenen Songs identifizieren und mit allen Akkordmustern aller anderen Songs im System vergleichen. Dadurch soll mit Hilfe eines Score-Wertes eine Auskunft darüber gegeben werden, wie groß die Übereinstimmung zweier Songs (im Hinblick auf Akkordmuster) ist.

# Konzeption und Umsetzung der Toolkette
In der folgenden Abbildung ist die Toolkette der dafür notwendigen Big Data-Infrastruktur skizziert.

[![Toolkette](https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/raw/master/images/architektur.png)](https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/raw/master/images/architektur.png)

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

JSON ist im Vergleich zu XML ein kompakteres Format und lässt sich mit weniger Entwicklungsaufwand auslesen und erzeugen. Der wesentliche Vorteil von JSON im Vergleich zu XML liegt jedoch in der einfachen Handhabung. Da JSON selbst gültiges JavaScript darstellt, kann es direkt ausgeführt und somit in ein JavaScript-Objekt überführt werden. Allerding ist JSON nicht so flexibel wie XML. Diese hohe Flexibilität von XML schlägt sich in einem mächtigen DOM-Befehlssatz nieder. Hingegen ist mit JSON der Datenzugriff schneller und einfacher möglich. Ferner ist JSON sprach- und plattformunabhängig. 

Auch wäre die Nutzung reinen Textes (Plaintext) eine Option gewesen. Plaintext besitzt den Vorteil, dass es unter Umständen schneller verarbeitet werden kann als JSON oder XML. Allerdings ist Plaintext in seiner Flexibilität eingeschränkt. Ferner fehlt ihm die Formalisierung und Standardisierung. Dies hat zur Folge, dass z. B. keine Schema-Validierungen genutzt werden können, um die schematische Korrektheit der ausgetauschten Informationen zu prüfen.

### Mandantenfähigkeit 
Die Mandantenfähigkeit wurde in diesem Projekt nicht umgesetzt. Dieser Abschnitt dient der Diskussion verschiedener
Lösungsansätze zu dieser Problemstellung.
Die Mandantenfähigkeit des Systems wird wie folgt aufgefasst:  
Mandanten teilen sich sowohl das gleiche physische Datenschema. Dies hat zur Folge, dass die Mandanten auf
den identischen Strukturen arbeiten, allerdings auf unterschiedliche physische Daten, also die Informationen in den Tabellen, zugreifen müssen. Dies impliziert, dass sichergestellt werden muss, dass ein Mandant nur auf die zu ihm
gehörigen Daten zugreifen kann und nicht auch auf die Daten anderer Mandanten.

**Mandantenfähigkeit auf Anwendungs-Ebene**  
Auf dieser Ebene erfolgt die Zugriffssteuerung durch das Frontend-System. Hierzu muss es die Möglichkeit geben Berechtigungen für die Nutzer des Systems festzulegen und zu verwalten. Dementsprechend wird ein Konzept zur
Einschränkung der Datenabfrage in der Anwendung benötigt. Dies kann z. B. durch eine Filterbedingung bei der Abfrage von Daten geschehen. Dafür muss in den entsprechenden Tabellen eine zusätzliche Spalte existieren, welche einen Datensatz einem Mandanten zuordnet.

**Mandantenfähigkeit auf Daten-Ebene**  
Da in diesem Projekt ein Hadoop Cluster zum Einsatz kommt, gäbe es die Möglichkeit HDFS-Berechtigungen für Lese- sowie Schreibzugriffe für Benutzer und Gruppen festzulegen. Alternativ wäre auch der Einsatz eines
komponentenübergreifenden Security Frameworks für die Hadoop-Plattform wie _Apache Ranger_ denkbar. Sowie die Nutzung von z.B. Apache Knox. Apache Knox ist ein REST API Gateway für die Interaktion mit Hadoop Clustern. Es dient als Single Access Point für alle REST Interaktionen der Nutzer des Clusters.
Ein weiterer valider Ansatz wäre die Aufteilung der Mandanten in unabhängige bzw. eigenständige Tabellen. Dadurch wäre eine explizite Trennung der Mandanten gegeben. Allerdings hat dies den Nachteil, dass Daten, welche für alle Mandaten identisch sind, mehrfach vorgehalten werden müssten. 

**Mandantenfähigkeit auf Infrastruktur-Ebene**  
Die Blockverteilung der HDFS-Dateien auf die einzelnen DataNodes kann durch eine eigene Block Placement Policy beeinflusst werden. Dadurch können die Daten eines Mandanten auf eine unabhängige Gruppe von DataNodes verteilt werden. Allerding ist eine solche Lösung schlecht wartbar.

## Processing
In diesem Abschnitt wird die Datenverarbeitung näher erläutert. Ziel ist es, aus den eingelesenen Daten (siehe Abschnitt Preparation/Ingest/Staging) Übereinstimmungen zwischen den Musik Titeln zu ermitteln.

Details zur Umsetzung befinden sich auf folgender Wiki-Seite:  
https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/wiki/Processing

Zum Einsatz kommen dabei hauptsächlich:
* Apache Spark: https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/wiki/Apache-Spark
* HBase: https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/wiki/HBase

## Access
Um auf die Daten zugreifen zu können und nach Übereinstimmungen in Songs zu suchen, wird im Folgenden Apache Solr eingesetzt. Im User Interface wird dem Nutzer die Möglichkeit gegeben, einen Künstler und/oder Song seiner Wahl anzugeben, den er mit anderen populären Songs in Hinblick auf Übereinstimmungen in der Akkordfolge untersuchen möchte. Dabei wird der Nutzer durch eine autocomplete-Funktionalität unterstützt, indem er mindestens zwei Zeichen des Künstlers oder Songs eintippt und daraufhin Vorschläge angezeigt bekommt. Diese Funktionalität hat zwei Vorteile: Zum einen werden dadurch Schreibfehler vermieden, zum anderen werden nur die Künstler/Songs dargestellt, die sich auch im System befinden.

Es genügt, wenn der Nutzer nur eines der beiden Felder ausfüllt. Sobald er auf Suchen klickt, werden ihm alle Ergebnisse angezeigt, die zum jeweiligen Künstler oder Song gefunden wurden. In der Übersicht hat der Nutzer dann die Möglichkeit eine konkrete Künstler-Song-Kombination auszuwählen, um diese mit anderen populären Songs zu vergleichen.

[![Chord Search](https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/raw/master/images/screenshot%20search.JPG)]
(https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/raw/master/images/screenshot%20search.JPG)

Die autocomplete-Funktionalität wurde mit Solr umgesetzt. Solr bietet den Vorteil, dass es über eine REST-API angesprochen und dadurch aufgrund der losen Kopplung in unterschiedlichen Kontexten verwendet werden kann. Für dieses Projekt wurde lediglich ein Core zur Indexierung angelegt, da es für den Umfang der Testdaten vollkommen ausreichend ist. Solr bietet mit Solr Cloud jedoch die Möglichkeit eine Verteilung auf mehrere Rechner vorzunehmen und dadurch das System skalierbar zu machen. Das ist auch die Grund, warum wir uns gegen Lucene entschieden haben, da es lediglich für eine Maschine ausgelegt ist. Zusammenfassend lässt sich sagen, dass Solr eine Plattform ist, "die – basierend auf Lucene – Eigenschaften wie Caching, ein Index-Schema sowie Replikation hinzufügt und innerhalb eines Webservers bereitstellt. Sie ergänze die Infrastruktur, die man für Lucene in aller Regel früher oder später benötige." [2]

Sobald man einen konkreten Song ausgewählt hat, wird dessen ID an die Komponente FrontendHBaseAccess übergeben. Diese stellt einen RESTful Webserive bereit, welche vom Frontend genutzt wird um Daten aus HBase abzurufen. Der RESTful Webservice wurde mittels RestLet umgesetzt. Die Komponente FrontendHBaseAccess greift dann für das Frontend auf HBase zu und liefert daraufhin eine Liste mit den 10 ähnlichsten Songs und ihren Score-Werten (absteigend sortiert) zurück. Die Score-Werte wurden im Vorfeld berechnet (vgl. Kapitel Processing) und geben basierend auf dem N-Gramm-Algorithmus die Übereinstimmung mit dem angegebenen Song in Prozent an.

[![Ergebnisse](https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/raw/master/images/screenshot%20result.JPG)]
(https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/raw/master/images/screenshot%20result.JPG)

Details zur Umsetzung mit Solr befinden sich auf folgender Wiki-Seite:

https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/wiki/Solr

## Automation
Zur Automatisierung der Toolkette wird eine Apache Oozie Datapipeline verwendet. 
Oozie ist ein zeit- und ereignisgesteuertes Workflow-Management-System, welches sehr gut in den Apache Hadoop Stack integrierbar ist. Es unterstützt eine Vielzahl von Hadoop Jobs, aber auch systemspezifische Jobs (wie z.B. Shell und Java-Ausführung). Außerdem hat es den Anspruch skalierbar, zuverlässig und erweiterbar zu sein. [1] Alternativen sind Azkaban und Luigi.

Zur Verwaltung der Oozie Workflows wird das webbasierte Tool _Hue_ verwendet anstatt einer Ausführung auf der Konsole.

Im ersten Schritt wird die Workflow Übersicht in Hue (http://10.60.67.3:8000/oozie/list_workflows/) aufgerufen. Dort muss ein neuer Workflow erstellt werden (Klick auf "Create").

Danach öffnet sich der Workflow Editor. Dort können per Drag&Drop verschiedene Jobs in den Workflow eingebunden und konfiguriert werden. Für das Projekt wurden hauptsächlich Shell- und Java-Jobs verwendet.

[![Workflow](https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/raw/master/images/Workflow.png)]
(https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/raw/master/images/Workflow.png)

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

[![Workflow erfolgreich ausgeführt](https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/raw/master/images/WorkflowSuccessful.png)]
(https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/raw/master/images/WorkflowSuccessful.png)

Die Ausführung des Workflows konnte insgesamt erfolgreich durchlaufen werden (vgl. Abbildung oben).

## Production
### Hadoop Distribution
Für das Hadoop-Cluster wurde HDP 2.3.1 von Hortonworks als Distribution gewählt. Ähnlich wie Cloudera CDH liefert HDP alle relevanten Hadoop-Komponenten bereits Out-Of-The-Box mit. Ein Unterschied ist ein anderes Cluster Management Werkzeug namens Ambari, welches eine komfortable Steuerung des Clusters über eine Weboberfläche ermöglicht. Der Cloudera Manager erwies sich auf virtuellen Maschinen als zu ressourcenintensiv.
Ambari konnte dagegen problemlos parallel zum Hadoop Ökosystem betrieben werden.
Eine weitere Motivation für den Einsatz von HDP war die Erprobung einer Alternative zu Cloudera CDH.
HDP erwies sich im Projekt als geeignet. Eine gute Dokumentation, eine verbreitete Community und eine einfache Bedienung erleichterten den Einstieg.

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
Es konnte innerhalb des Projektes eine vollständige Big Data-Toolkette für die Verarbeitung und Auswertung von Akkordstufenschritten geschaffen und demonstriert werden. 

Während der Umsetzung traten einige Herausforderungen auf, die eine nähere Erläuterung erfordern. Zum Beispiel konnten die MusicGraph-APIs zu Songs teilweise keine Akkordinformationen liefern, sodass nicht alle Lieder aus den Charts abgedeckt sind. HBase ist während der Laufzeit vereinzelt in nicht nachstellbaren Konstellationen abgestürzt. Oozie erkannte nicht die inhaltliche Vollständigkeit der Workflow-Bearbeitung. Der Workflow konnte z.B. erfolgreich durchlaufen und trotzdem sind einzelne Schritte nicht korrekt verarbeitet worden. 

Das System ist im Prototyp durch den Einsatz von Big Data-Komponenten bereits grundlegend skalierbar. Insbesondere beim Einspielen der Daten in das HDFS (Ingest) sollte noch eine Verteilung in verschiedene parallel arbeitende Jobs vorgenommen werden. Bisher erfolgt die Verarbeitung noch sequenziell über eine Instanz eines Java-Programms. Das Programm ließe sich allerdings auch parallel in mehreren Instanzen (Workern) ausführen, sofern die Charts zuvor in Datenblöcke partitioniert werden. Ggf. müssen für eine Parallelverarbeitung auch die MusicGraph-APIs ausgetauscht oder Zugriffsanfragen pro Minute kostenpflichtig ausgedehnt werden. Ebenso sollten für Solr weitere Cores angelegt werden, damit eine Verteilung möglich ist. Spark und HBase skalieren bereits ohne weitere Anpassungen im Prototypen mit.
Um einen Netzwerkoverhead zu vermeiden kann es sinnvoll sein die zu speichernden Daten im HDFS zu komprimieren. Dabei sollte ein Kompromiss zwischen hoher Rechenleistung und Datenmenge gewählt werden, z.B. Snappy.

# Quellen
[1] http://oozie.apache.org/

[2] http://www.heise.de/developer/artikel/Zum-Potenzial-der-Suchtechniken-Lucene-und-Solr-1214998.html

[3] J. Batke, Untersuchung von Melodiesuchsystemen sowie von Verfahren zu ihrer Funktionsprüfung (Dissertation), Berlin 2006, CUVILLIER VERLAG, S. 168

[4] A. Dengel, Semantische Technologien: Grundlagen. Konzepte. Anwendungen., Spektrum Akademischer Verlag Heidelberg 2012, S. 144, https://books.google.de/books?id=n6cuBAAAQBAJ&pg=PA144&dq=Dice-Koeffizient+N-Gramm&hl=de&sa=X&ved=0ahUKEwiLnPCNzJDLAhUEHg8KHWgdAHkQ6AEIHzAA#v=onepage&q=Dice-Koeffizient%20N-Gramm&f=false