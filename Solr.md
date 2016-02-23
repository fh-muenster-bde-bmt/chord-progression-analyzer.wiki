# Übung 4 - Solr


[TOC]

##Hinweise
Es wird HDP 2.3 verwendet
Spring Boot
Solr 5.2.1
Java JDK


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

++Erläuterung: ++
Definition des N-Gram Feldes. Dabei wurde definiert, dass die autocomplete Funktion für zwischen 2 und 10 Zeichen funktioniert.




##Solr neu starten
Weil die schema.xml Datei geändert wurde, muss Solr neu gestartet werden.
Dafür bitte in der Konsole in folgendes Verzeichnis wechseln: [/opt/lucidworks-hdpsearch/solr/](http://)

Folgende Befehle in der Konsole ausführen:
`bin/solr stop –all`
`bin/solr start`


##Daten indexieren
Zum indexieren wird eine csv-Datei mit folgenden Muster ausgewählt:


Verzeichnis: z.B. /opt/lucidworks-hdpsearch/solr/example/exampledocs
Befehl:
java -Dtype=text/csv -Durl=http://localhost:8983/solr/bde/update -jar post.jar  songs.csv

Erläuterung:
-Dtype: Typ der Datei
-Durl: URL des Cores


##Solr Web UI

Der Zugriff auf Solr erfolgt über folgende URL:
[localhost:8983/solr](http://)

Der Index lässt sich wie folgt durchsuchen (z.B. nach Künstler):
[localhost:8983/solr/bde/select?q=artist:“*“](http://)


##User Interface erstellen mit Spring Boot

###Spring Starter Project anlegen
In der Sprint Tool Suite (Eclipse) ein neues Projekt anlegen (Spring Starter Project)

###Umsetzung
Es müssen folgende Dateien erstellt werden:


####search.html
```
<!DOCTYPE html>
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />

<title>Chord Search Project</title>

<link
	href="http://cdn.jsdelivr.net/webjars/bootstrap/3.3.4/css/bootstrap.min.css"
	th:href="@{/webjars/bootstrap/3.3.4/css/bootstrap.min.css}"
	rel="stylesheet" media="screen" />

<script src="http://cdn.jsdelivr.net/webjars/jquery/2.1.4/jquery.min.js"
	th:src="@{/webjars/jquery/2.1.4/jquery.min.js}"></script>

<link
	href="http://code.jquery.com/ui/1.10.4/themes/ui-lightness/jquery-ui.css"
	rel="stylesheet"></link>

<link href="../static/css/bootstrap.css" th:href="@{/css/bootstrap.css}"
	rel="stylesheet" media="screen" />


<script src="http://code.jquery.com/jquery-1.10.2.js"></script>
<script src="http://code.jquery.com/ui/1.10.4/jquery-ui.js"></script>

<script>
	$(function() {
		var URL_PREFIX = "http://10.60.67.3:8983/solr/bde/select?q=title:";
		var URL_MIDDLE = "OR title_ngram:";
		var URL_SUFFIX = "&wt=json";
		$("#ngramBoxTitle").autocomplete(
				{
					source : function(request, response) {
						var searchString = "\"" + $("#ngramBoxTitle").val()
								+ "\"";
						var URL = URL_PREFIX + searchString + URL_MIDDLE
								+ searchString + URL_SUFFIX;
						$.ajax({
							url : URL,
							success : function(data) {
								var docs = JSON.stringify(data.response.docs);
								var jsonData = JSON.parse(docs);
								response($.map(jsonData, function(value, key) {
									return {
										label : value.title
									}
								}));
							},
							dataType : 'jsonp',
							jsonp : 'json.wrf'
						});
					},
					minLength : 1
				})
	});

	$(function() {
		var URL_PREFIX = "http://10.60.67.3:8983/solr/bde/select?q=artist:";
		var URL_MIDDLE = "OR artist_ngram:";
		var URL_SUFFIX = "&wt=json";
		$("#ngramBoxArtist").autocomplete(
				{
					source : function(request, response) {
						var searchString = "\"" + $("#ngramBoxArtist").val()
								+ "\"";
						var URL = URL_PREFIX + searchString + URL_MIDDLE
								+ searchString + URL_SUFFIX;
						$.ajax({
							url : URL,
							success : function(data) {
								var docs = JSON.stringify(data.response.docs);
								var jsonData = JSON.parse(docs);
								response($.map(jsonData, function(value, key) {
									return {
										label : value.artist
									}
								}));
							},
							dataType : 'jsonp',
							jsonp : 'json.wrf'
						});
					},
					minLength : 1
				})
	});

	function on_data(data) {
		$('#results').empty();
		var docs = data.response.docs;

		$
				.each(
						docs,
						function(i, item) {
							$('#results')
									.prepend(
											$('<tr> <td>'
													+ item.artist
													+ '</td><td>'
													+ item.title
													+ '</td><td><a href="\http://localhost:8080/result.html?id='
													+ item.id
													+ '&artist='
													+ item.artist
													+ '&title='
													+ item.title
													+ ' "\>Auswählen<\a></button></td></tr>'));
						});

		if (docs.length > 0) {

			$('#results')
					.prepend(
							$('<thead> <tr> <th>Künstler</th> <th>Titel</th> </tr> </thead>'));

			$(document).ready(on_ready);
		} else {
			$('#results').prepend(
					$('<tr><td>Keine Ergebnisse gefunden.</td></tr>'));
		}
	}

	function on_search() {

		var queryArtist = $('#ngramBoxArtist').val();
		if (queryArtist.length == 0) {
			queryArtist = "*";
		}

		var queryTitle = $('#ngramBoxTitle').val();
		if (queryTitle.length == 0) {
			queryTitle = "*";
		}

		var url = 'http://10.60.67.3:8983/solr/bde/select?q=artist:"'
				+ queryArtist
				+ '" + AND + title:"'
				+ queryTitle
				+ '"&version=2.2&start=0&rows=50&indent=on&wt=json&callback=?&json.wrf=on_data';
		$.getJSON(url);
	}

	function on_ready() {
		$('#search').click(on_search);
		/* Hook enter to search */
		$('body').keypress(function(e) {
			if (e.keyCode == '13') {
				on_search();
			}
		});

	}

	$('#select').click(
			function() {
				console.log("Test");
				$('#results').empty();
				$('#results').prepend(
						$('<tr><td>Keine Ergebnisse gefunden.</td></tr>'));
			});

	$(document).ready(on_ready);
</script>
</head>

<body>
	<div class="container">
		<div class="jumbotron">
			<h1>Chord Search</h1>
			<p>Welche Songs haben die größte Übereinstimmung?</p>
		</div>
		<div class="row">
			<div class="col-sm-4">
				<h3>1. Künstler</h3>
				<p>Geben Sie bitte hier den Künstler des Songs ein.</p>
				<input id="ngramBoxArtist" class="form-control"></input>
			</div>
			<div class="col-sm-4">
				<h3>2. Titel</h3>
				<p>Geben Sie bitte hier den Titel des Songs ein.</p>
				<input id="ngramBoxTitle" class="form-control"></input>
			</div>
			<div class="col-sm-4">
				<h3>3. Los geht's!</h3>
				<p style="color: white;">.</p>
				<button id="search" class="btn btn-primary">Suchen</button>
			</div>
		</div>
		<hr />
		<table class="table table-striped" id="results">
		</table>
	</div>
</body>
</html>
```

####result.html
```
<!DOCTYPE html>
<html xmlns:th="http://www.thymeleaf.org">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
<title>Chord Search Project</title>
<link
	href="http://cdn.jsdelivr.net/webjars/bootstrap/3.3.4/css/bootstrap.min.css"
	th:href="@{/webjars/bootstrap/3.3.4/css/bootstrap.min.css}"
	rel="stylesheet" media="screen" />
<script src="http://cdn.jsdelivr.net/webjars/jquery/2.1.4/jquery.min.js"
	th:src="@{/webjars/jquery/2.1.4/jquery.min.js}"></script>
<link
	href="http://code.jquery.com/ui/1.10.4/themes/ui-lightness/jquery-ui.css"
	rel="stylesheet"></link>
<link href="../static/css/bootstrap.css" th:href="@{/css/bootstrap.css}"
	rel="stylesheet" media="screen" />
<script src="http://code.jquery.com/jquery-1.10.2.js"></script>
<script src="http://code.jquery.com/ui/1.10.4/jquery-ui.js"></script>

</head>
<body>
	<div class="container">
		<div class="jumbotron">
			<h1>Chord Search</h1>
			<p>Welche Songs haben die größte Übereinstimmung?</p>
		</div>
		<div class="row">
			<div class="col-sm-4">
				<h3>Künstler</h3>
				<p>Sie haben folgenden Künstler ausgewählt:</p>
				<h4 th:text="${artist}"></h4>
			</div>
			<div class="col-sm-4">
				<h3>Titel</h3>
				<p>Sie haben folgenden Song ausgewählt:</p>
				<h4 th:text="${title}"></h4>
			</div>
			<div class="col-sm-4">
				<h3>Neue Suche</h3>
				<p style="color: white;">.</p>
				<a href="/search.html" class="btn btn-primary">Zurück</a>
			</div>
		</div>
		<hr />
		<h3>Ergebnisse</h3>
		<p>Der Score-Wert zeigt, wie groß die Übereinstimmung der Songs mit dem ausgewählten Song ist (in Prozent).</p>
		<table id="myTableId" dt:theme="bootstrap3"
			class=" table table-striped table-bordered" dt:table="true">
			<thead>
				<tr>
					<th th:each="headerfield : ${header}">
						<p th:text="${headerfield}"></p>
					</th>
				</tr>
			</thead>
			<tbody>
				<tr th:each="entry : ${rows}">
					<td th:each="field : ${entry}">
						<p th:text="${field}"></p>
					</td>
				</tr>
			</tbody>
		</table>
	</div>
</body>
</html>
```

####RestLet.java
```
package org.bde;

import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

import org.json.JSONArray;
import org.json.JSONException;
import org.json.JSONObject;
import org.restlet.Client;
import org.restlet.Context;
import org.restlet.data.Protocol;
import org.restlet.representation.Representation;
import org.restlet.resource.ClientResource;

public class RestLet {

	private static String address = "http://10.60.67.2:9999/HBase/";

	private static Client initializeClient() {
		Client client = new Client(new Context(), Protocol.HTTP);
		client.getContext().getParameters().add("socketTimeout", "1000000000");
		client.getContext().getParameters().add("maxIdleTimeout", "1000000000");
		client.getContext().getParameters().add("idleTimeout", "1000000000");
		client.getContext().getParameters().add("connectionTimeout", "1000000000");
		client.getContext().getParameters().add("maxIoIdleTimeMs", "0");
		client.getContext().getParameters().add("ioMaxIdleTimeMs", "0");
		client.getContext().getParameters().add("readTimeout", "1000000000");
		return client;
	}

	public static ArrayList<List<String>> getScore(String id) {

		ClientResource resource = new ClientResource(address + "getScore");
		resource.setNext(initializeClient());
		resource.setRetryOnError(false);

		Representation reply = resource.post(id);

		ArrayList<List<String>> returnValue = new ArrayList<List<String>>();

		try {

			JSONArray jsonArray = new JSONArray(reply.getText());

			for (int i = 0; i < jsonArray.length(); i++) {

				ArrayList<String> entry = new ArrayList<String>();
				JSONObject jsonObject = (JSONObject) jsonArray.get(i);

//				entry.add(jsonObject.getString("id"));
				entry.add(jsonObject.getString("artist"));
				entry.add(jsonObject.getString("title"));
				entry.add(jsonObject.getString("score"));

				System.out.println(jsonObject.toString());

				returnValue.add(entry);
			}

		} catch (JSONException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}

		return returnValue;
	}

}
```

####ResultController.java
```
package org.bde;

import java.util.ArrayList;
import java.util.List;

import org.springframework.stereotype.Controller;
import org.springframework.ui.Model;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;

@Controller
public class ResultController {

	@RequestMapping("/result")
	String result(Model model, @RequestParam(value = "id") String id, @RequestParam(value = "artist") String artist, @RequestParam(value = "title") String title) {
		
		System.out.println("id: " + id);

		ArrayList<List<String>> rows = RestLet.getScore(id);

		for (List<String> list : rows) {
			for (int i = 0; i < list.size(); i++) {
				System.out.println(list.get(i));
			}
		}

		ArrayList<String> header = new ArrayList<String>();

		header.add("Künstler");
		header.add("Titel");
		header.add("Score-Wert");

		model.addAttribute("header", header);
		model.addAttribute("rows", rows);
		model.addAttribute("artist", artist);
		model.addAttribute("title", title);

		return "result";
	}
}
```

####hbase-site.xml
```
<configuration>

	<property>
		<name>dfs.domain.socket.path</name>
		<value>/var/lib/hadoop-hdfs/dn_socket</value>
	</property>

	<property>
		<name>hbase.bucketcache.ioengine</name>
		<value></value>
	</property>

	<property>
		<name>hbase.bucketcache.percentage.in.combinedcache</name>
		<value></value>
	</property>

	<property>
		<name>hbase.bucketcache.size</name>
		<value></value>
	</property>

	<property>
		<name>hbase.bulkload.staging.dir</name>
		<value>/apps/hbase/staging</value>
	</property>

	<property>
		<name>hbase.client.keyvalue.maxsize</name>
		<value>1048576</value>
	</property>

	<property>
		<name>hbase.client.retries.number</name>
		<value>35</value>
	</property>

	<property>
		<name>hbase.client.scanner.caching</name>
		<value>100</value>
	</property>

	<property>
		<name>hbase.cluster.distributed</name>
		<value>true</value>
	</property>

	<property>
		<name>hbase.coprocessor.master.classes</name>
		<value>org.apache.ranger.authorization.hbase.RangerAuthorizationCoprocessor
		</value>
	</property>

	<property>
		<name>hbase.coprocessor.region.classes</name>
		<value>org.apache.ranger.authorization.hbase.RangerAuthorizationCoprocessor
		</value>
	</property>

	<property>
		<name>hbase.coprocessor.regionserver.classes</name>
		<value></value>
	</property>

	<property>
		<name>hbase.defaults.for.version.skip</name>
		<value>true</value>
	</property>

	<property>
		<name>hbase.hregion.majorcompaction</name>
		<value>604800000</value>
	</property>

	<property>
		<name>hbase.hregion.majorcompaction.jitter</name>
		<value>0.50</value>
	</property>

	<property>
		<name>hbase.hregion.max.filesize</name>
		<value>10737418240</value>
	</property>

	<property>
		<name>hbase.hregion.memstore.block.multiplier</name>
		<value>4</value>
	</property>

	<property>
		<name>hbase.hregion.memstore.flush.size</name>
		<value>134217728</value>
	</property>

	<property>
		<name>hbase.hregion.memstore.mslab.enabled</name>
		<value>true</value>
	</property>

	<property>
		<name>hbase.hstore.blockingStoreFiles</name>
		<value>10</value>
	</property>

	<property>
		<name>hbase.hstore.compaction.max</name>
		<value>10</value>
	</property>

	<property>
		<name>hbase.hstore.compactionThreshold</name>
		<value>3</value>
	</property>

	<property>
		<name>hbase.local.dir</name>
		<value>${hbase.tmp.dir}/local</value>
	</property>

	<property>
		<name>hbase.master.info.bindAddress</name>
		<value>10.60.67.2</value>
	</property>

	<property>
		<name>hbase.master.info.port</name>
		<value>16010</value>
	</property>

	<property>
		<name>hbase.master</name>
		<value>10.60.67.2'</value>
	</property>

	<property>
		<name>hbase.master.port</name>
		<value>16000</value>
	</property>

	<property>
		<name>hbase.region.server.rpc.scheduler.factory.class</name>
		<value></value>
	</property>

	<property>
		<name>hbase.regionserver.global.memstore.size</name>
		<value>0.4</value>
	</property>

	<property>
		<name>hbase.regionserver.handler.count</name>
		<value>30</value>
	</property>

	<property>
		<name>hbase.regionserver.info.port</name>
		<value>16030</value>
	</property>

	<property>
		<name>hbase.regionserver.port</name>
		<value>16020</value>
	</property>

	<property>
		<name>hbase.regionserver.wal.codec</name>
		<value>org.apache.hadoop.hbase.regionserver.wal.WALCellCodec</value>
	</property>

	<property>
		<name>hbase.rootdir</name>
		<value>hdfs://sandbox.hortonworks.com:8020/apps/hbase/data</value>
	</property>

	<property>
		<name>hbase.rpc.controllerfactory.class</name>
		<value></value>
	</property>

	<property>
		<name>hbase.rpc.engine</name>
		<value>org.apache.hadoop.hbase.ipc.SecureRpcEngine</value>
	</property>

	<property>
		<name>hbase.rpc.protection</name>
		<value>PRIVACY</value>
	</property>

	<property>
		<name>hbase.rpc.timeout</name>
		<value>90000</value>
	</property>

	<property>
		<name>hbase.security.authentication</name>
		<value>simple</value>
	</property>

	<property>
		<name>hbase.security.authorization</name>
		<value>true</value>
	</property>

	<property>
		<name>hbase.superuser</name>
		<value>hbase</value>
	</property>

	<property>
		<name>hbase.tmp.dir</name>
		<value>/tmp/hbase-${user.name}</value>
	</property>

	<property>
		<name>hbase.zookeeper.property.clientPort</name>
		<value>2181</value>
	</property>

	<property>
		<name>hbase.zookeeper.quorum</name>
		<value>sandbox.hortonworks.com</value>
	</property>

	<property>
		<name>hbase.zookeeper.useMulti</name>
		<value>true</value>
	</property>

	<property>
		<name>hfile.block.cache.size</name>
		<value>0.40</value>
	</property>

	<property>
		<name>phoenix.functions.allowUserDefinedFunctions</name>
		<value>
		</value>
	</property>

	<property>
		<name>phoenix.query.timeoutMs</name>
		<value>60000</value>
	</property>

	<property>
		<name>zookeeper.session.timeout</name>
		<value>60000</value>
	</property>

	<property>
		<name>zookeeper.znode.parent</name>
		<value>/hbase-unsecure</value>
	</property>

	<property>
		<name>hbase.zookeeper.property.dataDir</name>
		<value>/home/hbase/zookeeper</value>
	</property>

</configuration>
```

####pom.xml
Die pom.xml Datei muss um folgenden Dependencies erweitert werden:

```
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
	<modelVersion>4.0.0</modelVersion>

	<groupId>org.bde</groupId>
	<artifactId>chord_project</artifactId>
	<version>0.0.1-SNAPSHOT</version>
	<packaging>jar</packaging>

	<name>chord_project</name>
	<description>Chord Project</description>

	<parent>
		<groupId>org.springframework.boot</groupId>
		<artifactId>spring-boot-starter-parent</artifactId>
		<version>1.3.2.RELEASE</version>
		<relativePath /> <!-- lookup parent from repository -->
	</parent>

	<properties>
		<project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
		<java.version>1.8</java.version>
		<restlet-version>2.3.4</restlet-version>
	</properties>

	<repositories>
		<repository>
			<id>maven-restlet</id>
			<name>Restlet repository</name>
			<url>http://maven.restlet.com</url>
		</repository>
	</repositories>

	<dependencies>
		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-web</artifactId>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-thymeleaf</artifactId>
		</dependency>

		<dependency>
			<groupId>org.springframework.boot</groupId>
			<artifactId>spring-boot-starter-test</artifactId>
			<scope>test</scope>
		</dependency>

		<!--WebJars -->
		<dependency>
			<groupId>org.webjars</groupId>
			<artifactId>bootstrap</artifactId>
			<version>3.3.4</version>
		</dependency>

		<dependency>
			<groupId>org.webjars</groupId>
			<artifactId>jquery</artifactId>
			<version>2.1.4</version>
		</dependency>

		<!-- RestLet Dependencies -->
		<!-- Restlet for Java Standard Edition -->
		<dependency>
			<groupId>org.restlet.jse</groupId>
			<artifactId>org.restlet</artifactId>
			<version>${restlet-version}</version>
		</dependency>

		<dependency>
			<groupId>org.restlet.jse</groupId>
			<artifactId>org.restlet.ext.json</artifactId>
			<version>${restlet-version}</version>
		</dependency>

		<dependency>
			<groupId>org.json</groupId>
			<artifactId>json</artifactId>
			<version>20151123</version>
		</dependency>
	</dependencies>

	<build>
		<plugins>
			<plugin>
				<groupId>org.springframework.boot</groupId>
				<artifactId>spring-boot-maven-plugin</artifactId>
			</plugin>
		</plugins>
	</build>
</project>

```


##Projekt starten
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
