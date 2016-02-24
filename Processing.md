# Processing
## Transformation - Spark Data Processor

### Funktion
Die Rohdaten werden in HBase überführt. Ferner wird eine CSV-Datei erstellt, welche in Folgeschritten des Workflows, zur Erstellung des Solr-Indexes genutzt wird. Dazu sind folgende Schritte notwendig:  

1. Einlesen der Daten, welche im Stageing Abschnitt des Workflows im HDFS abgelegt wurden  
2. Aufbereitung der Daten  
a. Ablegen der Daten in HBase  
b. Solr CSV-Datei erzeugen  

Zur Umsetzung kommen Apache Spark (vornehmentlich Spark Core & Spark SQL), HDFS, Apache Commons CSV und HBase zum Einsatz.

#### 1. Einlesen der Daten

Die Rohdaten liegen im JSON-Format im Ordner /complete vor.

Zum Einlesen der Daten wird Apache Spark verwendet. Spark ist in der Lage unterschiedliche Daten-Formaten zu lesen und zu schreiben. Dazu zählen unstrukturierte Formate wie Text, semistrukturierte Daten wie JSON und strukturierte Daten wie SequenceFiles.


Mittels Spark SQl können JSON-Dateien einfach eingelesen werden. Ferner wird automatisch das Schema der Daten erkannt.

- **Spark SQL** bietet die Möglichkeit in Spark mit strukturierten Daten zuarbeiten. Spark SQL kombiniert die relationale mit der funktionalen Datenverarbeitung. Anstatt also zwischen relationaler und funktionaler API zu differenzieren, ermöglicht es Spark beide Konzepte gemeinsam parallel zu nutzen.

- **DataFrames** sind eine Sammlung von strukturierten Datensätzen welche mittels der relationalen als auch mit der funktionalen API manipuliert werden können. Abstrahiert bilden sie eine Tabelle mit Zeilen und Spalten ab. Die Daten in einem DataFrame werden standardmäßig spaltenbasiert gespeichert. DataFrames sind _lazy_, was bedeutet, dass jedes DataFrame erstmal nur einen logischen Plan zur Berechnung der Daten darstellt. Erst wenn eine Ausgabeoperation an dem DataFrame aufgerufen wird, wird die Verarbeitung begonnen. Spark SQL ist in der Lage die DataFrame In-Memory zu speichern, d. h. sie werden im Java Heap Space der ausführenden Anwendung gehalten. Zudem unterstützt Spark SQL neben SQL auch HiveQL die Abfragesprache von Apache Hive.


**Code-Beispiel**
```
private SparkConf sparkConf;
private JavaSparkContext javaSparkcontext;
private HiveContext hiveContext;
private String jsonPath = "hdfs://sandbox.hortonworks.com:8020/user/hue/complete/out.json";
private String tempTablename = "songData";

...

this.sparkConf = new SparkConf().setAppName("SparkDataProcessor");
this.javaSparkcontext = new JavaSparkContext(sparkConf);
this.hiveContext = new HiveContext(javaSparkcontext.sc());

...

DataFrame df = this.hiveContext.read().json(this.jsonPath).toDF();
df.registerTempTable(this.tempTablename);
df.cache();

...
```

Dem hiveContext wird mittels _.read().json(this.jsonPath)_ der Pfad zur JSON-Datei übergeben. Durch die _toDF()_ Funktion werden die eingelesenen Daten automatisch in ein DataFrame transformiert. Der HiveContext bietet den Vorteil, dass neben SQL auch HiveQL und somit Hive Funktionalitäten unterstützt werden.
Durch die _registerTempTable()_ und _cache()_ Funktion werden die Daten In-Memory geladen. Die _cache()_ Funktion impliziert, dass für den Fall, dass die Datenmenge den verfügbaren RAM überschreitet, die Daten auf Festplatte ausgelagert werden.

#### 2. Aufbereitung der Daten
##### a. Ablegen der Daten in HBase
Zur Nutzung von HBase wird die native Java API verwendet. In HBase wird zur Speicherung der Daten die folgende Tabelle _songData_ angelegt bzw. verwendet.

**Column Families**
```
COLUMN FAMILIES DESCRIPTION
{NAME => 'acousticData', BLOOMFILTER => 'ROW', VERSIONS => '1', IN_MEMORY => 'false', KEEP_DELETED_CELLS => 'FALSE', DATA_BLOCK_ENCODING => 'NONE', COMPRESSION => 'NONE', TTL => 'FORE
VER', MIN_VERSIONS => '0', BLOCKCACHE => 'true', BLOCKSIZE => '65536', REPLICATION_SCOPE => '0'}

{NAME => 'artistSongMetaData', BLOOMFILTER => 'ROW', VERSIONS => '1', IN_MEMORY => 'false', KEEP_DELETED_CELLS => 'FALSE', DATA_BLOCK_ENCODING => 'NONE', COMPRESSION => 'NONE', TTL =>
 'FOREVER', MIN_VERSIONS => '0', BLOCKCACHE => 'true', BLOCKSIZE => '65536', REPLICATION_SCOPE => '0'}
```
- Column Family: artistSongMetaData
	- Column: artist
	- Column: title
- Column Family: acousticData
	- Column: intervals
	- Column: key
	- Column: mode


**Beispiel für einen erzeugten Datensatz**
```
bb0ecfcdb44d8ce4b7a9c8cd4637fb6e  column=acousticData:intervals, timestamp=1456310811467, value=[6, 9, 7, 5, 7, 7, 2, ...]
bb0ecfcdb44d8ce4b7a9c8cd4637fb6e  column=acousticData:key, timestamp=1456310811469, value=A
bb0ecfcdb44d8ce4b7a9c8cd4637fb6e  column=acousticData:mode, timestamp=1456310811471, value=0
bb0ecfcdb44d8ce4b7a9c8cd4637fb6e  column=artistSongMetaData:artist, timestamp=1456310811460, value=Sia
bb0ecfcdb44d8ce4b7a9c8cd4637fb6e  column=artistSongMetaData:title, timestamp=1456310811463, value=Elastic Heart
```

Als RowKey wird ein MD5 Hashkey, gebildet aus dem Namen des Artist und dem Titel des Songs, verwendet.
- **Vorteile**
	- Key ist reproduzierbar
	- Optimale Verteilung das Daten über die Region-Server -> load balancing
	- Bessere Performance bei lesenden Zugriffen im Vergleich zu Sequential Keys (vor allem bei Random Access)
- **Nachteile**
	- Schlechtere Performance bei schreibenden Zugriffen im Vergleich zu Sequential Keys

##### b. Solr CSV-Datei erzeugen
Damit Solr mit den Index-Daten befüllt werden kann, muss eine CSV-Datei erzeugt werden. Diese besitzt beispielhaft das folgende Muster.

```
id,artist,title
66b6efe92ca316f2d5b760d999f1605d,Major Lazer,Lean On (feat. MØ & DJ Snake)
c4cadec3f02c64db78efe4a9ec5015dc,Calvin Harris,How Deep is your love
...
```
Die CSV-Datei wird mittels Apache Commons CSV erzeugt und anschließend im HDFS abgelegt.

* * *
## Analytics & Machine Learning - Spark Pattern Detector
### Funktion
Aus den gespeicherten Intervallen pro Musik Titel sollen nun die Übereinstimmungen mit allen anderen Titeln der Datenbasis bestimmt werden. Dazu sind folgende Schritte notwendig:  

1. Einlesen der Intervalle für jeden Musik Titel aus der HBase Tabelle
2. Übereinstimmungen ermitteln  
a. Ermittlung der N-Gramme pro Musik Titel  
b. Schnittmenge zwischen den N-Grammen ermitteln und Übereinstimmung berechnen
4. Abspeichern der Ergebnisse in HBase

Zur Umsetzung kommen Apache Spark (vornehmentlich Spark Core, Spark SQL und Spark ML) und HBase zum Einsatz.

#### 1. Einlesen der Intervalle für jeden Musik Titel aus der HBase Tabelle

Aus der Tabelle _songData_ (siehe Transformation) werden die Intervalle der gespeicherten Musik Titel ausgelesen und in ein Apache Spark DataFrame überführt. Dies ist notwendig, um den N-Gram Algorithmus aus Apache Spark ML verwenden zu können (siehe 2. Übereinstimmungen ermitteln).
Für den Zugriff auf HBase wird wird die native Java API verwendet (gleiches gilt auch für 4. Abspeichern der Ergebnisse in HBase).

#### 2. Übereinstimmungen ermitteln
Mittels Apache Spark ML (Machine Learning) wurde der folgende Algorithmus umgesetzt.

Zur Bestimmung der Ähnlichkeit zweier Songs werden N-Gramme zu den jeweiligen Akkord-Intervallen gebildet.
N-Gramme zerteilen die Intervalle in einzelne Fragmente.
Im Rahmen dieses Projektes wurden 3er-Fragmente als geeignete Größe auf Basis stichprobenartiger Intervall-Längen identifiziert. Außerdem beschreibt J. Batke in seiner Dissertation die N-Gramm-Länge von 3 im Melodievergleich als beste Größe. [1]

Für jeden Song werden dabei sämtliche 3-Gramme gebildet. Danach werden diese miteinander verglichen und darüber die Schnittmenge ermittelt. Das Ähnlichkeitsmaß ergibt sich aus dem sogenannten Dice-Koeffizient [2]:

[![Dice-Koeffizient](https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/raw/master/images/DiceFormel.png)]
(https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/raw/master/images/DiceFormel.png)


T(a) und T(b) umfasst dabei die jeweilige Menge der 3-Gramme. Der Koeffizient geht von 0 bis 1, wodurch eine Angabe in Prozent sinnvoll ist.

**Vereinfachtes Beispiel**:

Song 1: Akkord-Intervall [1,2,3,4,5]

Song 2: Akkord-Intervall [2,3,4,5,6]

1. 3-Gramme bilden (Song 1)

[1,2,3], [2,3,4], [3,4,5]

2. 3-Gramme bilden (Song 2)

[2,3,4], [3,4,5], [4,5,6]

3. Schnittmenge aus 3-Grammen bilden 

[2,3,4], [3,4,5] = 2 Treffer

4. Dice-Koeffizient bestimmen

d(a,b) = 2*2 Treffer / 6 = 0,667 (66,7% Übereinstimmung)



#### 4. Abspeichern der Ergebnisse in HBase
Für die Abspeicherung der Übereinstimmungen (Score) wurde folgendes Schema für die Tabelle _scoreData_ gewählt.

```
COLUMN FAMILIES DESCRIPTION
{NAME => 'metaArtistA', BLOOMFILTER => 'ROW', VERSIONS => '1', IN_MEMORY => 'false', KEEP_DELETED_CELLS => 'FALSE', DATA_BLOCK_ENCODING => 'NONE', COMPRESSION => 'NONE', TTL => 'FOREVER', MIN_VE
RSIONS => '0', BLOCKCACHE => 'true', BLOCKSIZE => '65536', REPLICATION_SCOPE => '0'}
{NAME => 'metaArtistB', BLOOMFILTER => 'ROW', VERSIONS => '1', IN_MEMORY => 'false', KEEP_DELETED_CELLS => 'FALSE', DATA_BLOCK_ENCODING => 'NONE', COMPRESSION => 'NONE', TTL => 'FOREVER', MIN_VE
RSIONS => '0', BLOCKCACHE => 'true', BLOCKSIZE => '65536', REPLICATION_SCOPE => '0'}
{NAME => 'score', BLOOMFILTER => 'ROW', VERSIONS => '1', IN_MEMORY => 'false', KEEP_DELETED_CELLS => 'FALSE', DATA_BLOCK_ENCODING => 'NONE', COMPRESSION => 'NONE', TTL => 'FOREVER', MIN_VERSIONS
 => '0', BLOCKCACHE => 'true', BLOCKSIZE => '65536', REPLICATION_SCOPE => '0'}
```

- Column Family: metaArtistA
	- Column: artist
	- Column: title
	- Column: key
- Column Family: metaArtistB
	- Column: artist
	- Column: title
	- Column: key
- Column Family: score
	- Column: score

Als RowKey wird ebenfalls ein MD5 Hashkey, geblidet aus den MD5-Keys der beiden Artists (metaArtistA:key & metaArtistB.key), verwendet.

**Beispiel für einen erzeugten Datensatz**
```

72bf0cff2b2c4688897d84963866b184 column=metaArtistA:artist, timestamp=1456310875012, value=Bring Me the Horizon
72bf0cff2b2c4688897d84963866b184  column=metaArtistA:key, timestamp=1456310875014, value=4f43f1d03bba866f734e4a593f5eb50f
72bf0cff2b2c4688897d84963866b184  column=metaArtistA:title, timestamp=1456310875013, value=Follow You
72bf0cff2b2c4688897d84963866b184  column=metaArtistB:artist, timestamp=1456310875015, value=Bring Me the Horizon
72bf0cff2b2c4688897d84963866b184  column=metaArtistB:key, timestamp=1456310875017, value=ed6f8668a93327bc1302d4782567f862
72bf0cff2b2c4688897d84963866b184  column=metaArtistB:title, timestamp=1456310875016, value=True Friends
72bf0cff2b2c4688897d84963866b184  column=score:score, timestamp=1456310875019, value=0.136986301369863
```

**Hinweis:** Es wurden bewusst Redundanzen zur Tabelle _songData_ (siehe Transformation) in Kauf genommen, damit manuell keine JOINs etc. umgesetzt werden mussten. Ferner wurden die Daten denormalisiert abgespeichert (gilt gleichermaßen für die Tabelle songData). Durch diese beiden Maßnahmen kann der Lesezugirff auf die Daten schneller erfolgen, was zu einer besseren Performance führt.

#Quellen
[1] J. Batke, Untersuchung von Melodiesuchsystemen sowie von Verfahren zu ihrer Funktionsprüfung (Dissertation), Berlin 2006, CUVILLIER VERLAG, S. 168

[2] A. Dengel, Semantische Technologien: Grundlagen. Konzepte. Anwendungen., Spektrum Akademischer Verlag Heidelberg 2012, S. 144, https://books.google.de/books?id=n6cuBAAAQBAJ&pg=PA144&dq=Dice-Koeffizient+N-Gramm&hl=de&sa=X&ved=0ahUKEwiLnPCNzJDLAhUEHg8KHWgdAHkQ6AEIHzAA#v=onepage&q=Dice-Koeffizient%20N-Gramm&f=false