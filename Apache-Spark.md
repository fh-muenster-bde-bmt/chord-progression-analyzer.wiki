# Apache Spark

## Allgemeines
Bei Apache Spark handelt es sich um ein „general-purpose cluster computing system“ für die verteilt-parallele Verarbeitung von Massendaten. Spark ermöglicht es Daten In-Memory auf dezentralen Cluster-Nodes zu speichern, zu verwalten und zu verarbeiten.

In diesem Big Data Projekt wird Apache Spark in der Version 1.6.0 verwendet.

## Vorteile
- Ausgelegt für interaktive Datenanalysen
- Datenmenge kann horizontal skalieren (Scale-out Ansatz)
- Abfragen per SQL (Spark SQL) möglich
- Enge Kopplung mit Apache Hadoop und dem Hadoop Ökosystem
	- Apache YARN
	- Apache Hive
	- HDFS
- Gezieltes laden der Daten in den Arbeitsspeicher
- Direkte Verarbeitung im Arbeitsspeicher
- Automatische Auslagerung von Daten auf Festplatte, falls Arbeitsspeicher nicht ausreichend
- Weitere Daten können bei Bedarf aus anderen Systemen z. B. Apache Hive nachgeladen werden
- Spaltenorientierte Speicherung der Daten (Column Storage)
- Kompression der gespeicherten Daten möglich (Mehr Daten können In-Memory vorgehalten werden, allerdings sinkt dadurch die Verarbeitungsgeschwindigkeit des Systems)

## Nachteile
- Noch relativ junges Projekt (entstand 2008 durch ein Promotionsprojekt) -> noch stark in der Entwicklung -> viele Bugs -> aktuell noch nur bedingt für den produktiver Einsatz geeignet

##Installation & Einrichtung
In diesem Projekt wird die im Moment (Februar 2016) aktuellste Spark Version 1.6.0 verwendet.

In der verwendeten Hadoop-Distribution HDP 2.3.1 liegt Apache Spark allerding nur in der Version 1.3.1 vor. Aus diesem Grund wurde die in die Hadoop-Distribution die Version 1.6.0 eingerichtet. Dazu waren die folgenden Schritte notwendig.

- Spark-Dateien von der Apache Spark Webseite (http://spark.apache.org/downloads.html)herunterladen und an einem beliebigen Ort entpacken.

- YARN_CONF_DIR festlegen  
```export YARN_CONF_DIR=/etc/hadoop/conf```

- Überprüfen, ob die folgenden Dateien im YARN_CONF_DIR vorhanden sind:
	- 	yarn-site.xml
	- 	core-site.xml
	- 	hdf-site.xml
	- 	mapred-site.xml
	- 	topology_script.py

- Im SPARK_HOME/conf Ordner die Datei java-opts anlegen und die ebntsprechende HDP Version eintragen:  
		```-Dhdp.version=2.3.0.0-2557```
	- Die -Dhdp.version des Cluster kann mit folgendem Befehl herausgefunden werden  
			```hdp-select status hadoop-client```

- Im SPARK_HOME/conf Ordner die Datei spark-defaults.conf anlegen und mit folgenden Werten befüllen
```
		spark.yarn.max_executor.failures         3
		spark.yarn.am.waitTime                   10
		spark.history.kerberos.keytab            none
		spark.yarn.preserve.staging.files        False
		spark.yarn.submit.file.replication       3
		spark.history.kerberos.principal         none
		spark.yarn.scheduler.heartbeat.interval-ms       5000
		spark.yarn.queue                         default
		spark.yarn.containerLauncherMaxThreads   25
		spark.yarn.driver.memoryOverhead         384
		spark.history.ui.port                    18080
		spark.yarn.max.executor.failures         3
		spark.driver.extraJavaOptions            -Dhdp.version=2.3.0.0-2557
		spark.yarn.am.extraJavaOptions           -Dhdp.version=2.3.0.0-2557
		spark.yarn.executor.memoryOverhead       384
```  
Hinweis: Für die Properties spark.driver.extraJavaOptions & spark.yarn.am.extraJavaOptions muss auch die entsprechende -Dhdp.version des Cluster eingetragen werden.

Weitere Konfigurationsmöglichkeiten können der Spark-Dokumentation entnommen werden: http://spark.apache.org/docs/latest/configuration.html

- Falls Hive-Funktionalitöen genutzt werden sollen, muss ferner die folgende Datei in den Ordner SPARK_HOME/conf kopiert werden
	- hive-site.xml

## Monitoring der Anwendung mittels Spark UI
Spark UI  ist eine Web-Applikation, welche Zusatzinformationen über die laufende Spark Anwendung zur Verfügung stellt z.B.
- Status laufender Jobs sowie historische Daten
- Detaillierte Beschreibung, welche Schritte für die Ausführung eines Jobs nötig sind bzw. waren
- Informationen über die persistierten Daten
- Welcher Knoten hält welche Daten
- Konfiguration des Frameworks
- Verfügbare und genutzte Ressourcen je Cluster Node