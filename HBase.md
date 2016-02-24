# HBase

##Allgemeines
In diesem Big Data Projekt wird HBase in der Version 1.1.1 genutzt.

## Zugriff auf gespeicherte Daten
Um sich die in HBase gespeicherten Daten _nur_ einzusehen kann die **HBase Shell** genutzt werden. Alternativ kann man auch Hive für den Zugriff auf HBase nutzen. Dafür muss eine externe Tabelle in Hive mittels CREATE EXTERNAL TABLE angelegt werden. Durch die Nutzung von **Apache Hive** wird somit ein SQL-Layer über HBase etabliert.

**Beispiel für die Tabelle _scoreData_**
```
CREATE EXTERNAL TABLE hbase_table_scoreData(key string, artistA string, titleA string, keyA string, artistB string, titleB string, keyB string, score string)
STORED BY 'org.apache.hadoop.hive.hbase.HBaseStorageHandler'
WITH SERDEPROPERTIES ("hbase.columns.mapping" = ":key,metaArtistA:artist,metaArtistA:title,metaArtistA:key,metaArtistB:artist,metaArtistB:title,metaArtistB:key,score:score")
TBLPROPERTIES ("hbase.table.name" = "scoreData")
```

Um die konkret mit den Daten in HBase zu arbeiten kann die native **Java API **für HBase verwendet werden (Dies erfolgt auch so in diesem Big Data Projekt).

Als weitere Möglichkeit kann **Apache Phoenix**, ein _High Performance Relational Database Layer_ oberhalb von HBase, genutzt werden. Zum Zugriff auf Phoenix gibt es einen JDBC Treiber.

## Vorteile
HBase besitzt folgende Vorteile:
- HBase ist linear skalierbar
- automatische Ausfall-Unterstützung -> Replikation vorhanden
- Hadoop-Integration
- bietet Datenreplikation
- flexible Daten-Schemas

## Nachteile
HBase besitzt folgende Nachteile:
- nativ keine JOINS, Indexe, GROUP BY, ORDER BY etc. -> muss durch SQL-Layer erfoltgen z.B. Apache Hive, Apache Impala, Apache Phoenix etc.
- keien Referentielle Integrität


## Starten von HBase

```
su - hbase -c "/usr/hdp/current/hbase-master/bin/hbase-daemon.sh start master; sleep 25"
su - hbase -c "/usr/hdp/current/hbase-regionserver/bin/hbase-daemon.sh start regionserver"
```

Prüfem, ob die Prozesse laufen

```
ps -ef | grep -i hmaster
ps -ef | grep -i hregion
```

**Hinweis:** Auf der Maschine ist zwischendurch immer wieder der Status des HBase-Masters und des HBase-Region-Servers und zu prüfen. Laufen diese nicht, bricht der Oozie-Workflow ab.