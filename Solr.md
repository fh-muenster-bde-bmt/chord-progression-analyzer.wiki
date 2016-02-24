##Hinweise
Folgende Tools wurden eingesetzt:
* HDP 2.3.1
* Solr 5.2.1
* Spring Tool Suite 3.7.2.RELEASE
* Spring Boot


##Solr Core anlegen
Zunächst muss ein Core in Solr angelegt werden.

Verzeichnis wechseln: [/opt/lucidworks-hdpsearch/solr/](http://)

Folgenden Befehl in der Konsole ausführen:
`bin/solr create -c bde -d basic_configs`


Erläuterung:

-c < name > : Name des Cores

-d < configdir > : Ordner der Konfiguration


##Schema.xml anpassen
Als nächstes muss die Datein schema.xml angepasst werden.
Das Schema muss dahin angepasst werden, dass es der solr.csv Datei entspricht, die aus HBase generiert wird.
Die schema.xml befindet sich im Ordner */conf* des angelegten Cores.

Verzeichnis wechseln: [/opt/lucidworks-hdpsearch/solr/server/solr/bde/conf](http://)

Folgende Angaben müssen in der Datei ergänzt werden:


**Fields**
(Hinweis zur Position in der Datei: unter uniqueKey)
```
 <field name="title" type="text_general" indexed="true" stored="true"/>
 <field name="artist" type="text_general" indexed="true" stored="true"/>
 <field name="title_ngram" type="text_ngram" indexed="true" stored="true"/>
 <field name="artist_ngram" type="text_ngram" indexed="true" stored="true"/>
```

Erläuterung:

indexed = true: Feld wird in den Index aufgenommen. Man kann danach suchen.

stored = true: Feld wird gespeichert. Es kann später ausgegeben werden.


**CopyField**
(Hinweis zur Position in der Datei: unter den hinzugefügten fields)
```
<copyField source="artist" dest="artist_ngram"/>
<copyField source="title" dest="title_ngram"/>
```

Erläuterung:

Durch copyField werden die Eigenschaften/Informationen eines Feldes auf ein anderes kopiert.

**Field Type**
(Hinweis zur Position in der Datei: am Ende der Datei)

```
<!-- Added for NGram field-->
<fieldType name="text_ngram" class="solr.TextField" positionIncrementGap="100">
      <analyzer type="index">
        <tokenizer class="solr.NGramTokenizerFactory" minGramSize="2" maxGramSize="10"/>
        <filter class="solr.LowerCaseFilterFactory"/>
      </analyzer>
      <analyzer type="query">
        <tokenizer class="solr.EdgeNGramTokenizerFactory" minGramSize="2" maxGramSize="10"/>
        <filter class="solr.LowerCaseFilterFactory"/>
      </analyzer>
</fieldType>
```

Erläuterung:

Definition des N-Gram Feldes. Dabei wurde definiert, dass die autocomplete Funktion für zwischen 2 und 10 Zeichen funktioniert.




##Solr neu starten
Weil die schema.xml Datei geändert wurde, muss Solr neu gestartet werden.
Dafür bitte in der Konsole in folgendes Verzeichnis wechseln: [/opt/lucidworks-hdpsearch/solr/](http://)

Folgende Befehle in der Konsole ausführen:
`bin/solr stop –all`
`bin/solr start`


##Daten indexieren
Das Erzeugen der zu indexierenden Datei erfolgt im Spark Data Processor:

//tbd Link einfügen

Die Daten werden mit Hilfe des Oozie Workflows indexiert:

//tbd Link einfügen

##Solr Web UI

Der Zugriff auf Solr erfolgt über folgende URL:
[localhost:8983/solr](http://)

Der Index lässt sich wie folgt durchsuchen (z.B. nach Künstler):

[localhost:8983/solr/bde/select?q=artist:“*“](http://)


##User Interface erstellen mit Spring Boot

###Spring Starter Project anlegen
In der Sprint Tool Suite (Eclipse) ein neues Projekt anlegen (Spring Starter Project)

###Umsetzung
Das Projekt befindet sich im Repository:

https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/tree/master/chord_project


###Projekt starten
Damit wurden alle notwendigen Schritte vorgenommen und das Projekt kann gestartet werden.
Dazu wird in Eclipse mit einem Rechtsklick auf das Projekt folgendes ausgewählt:

`Run as` -> `Spring Boot App`


##Solr testen
Abschließend lässt sich das Erbenis unter folgendes URL anschauen:

[localhost:8080/search.html](http://)


##Quellen##
[http://projects.spring.io/spring-data-solr/](http://)

[http://examples.javacodegeeks.com/enterprise-java/apache-solr/solr-autocomplete-example/](http://)

[http://www.petrikainulainen.net/spring-data-solr-tutorial/](http://)