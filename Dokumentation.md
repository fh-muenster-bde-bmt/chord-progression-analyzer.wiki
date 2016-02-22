
# Einführung
Innerhalb von Musikstücken gibt es Akkordabfolgen, die immer wiederkehrend auftreten. Bisher gibt es keine frei zugängliche Auswertung über in den Charts vorkommenden Akkordfolgen. Dies ist insbesondere deshalb von Relevanz, um Ähnlichkeiten der Melodien verschiedener Lieder zu identifizieren und ggf. Musik-Plagiate aufzudecken.
 
Es sollen sämtliche Lieder auf ähnliche Akkordfolgen untersucht werden. Dafür sollen Muster von Akkordstufen-Sprüngen aus einem Lied identifiziert und gegen alle anderen Lieder geprüft werden. Der Algorithmus bildet dabei aus den Intervallen der Lieder 3er-Fragmente (3-Gramme) und vergleicht diese miteinander. Anschließend wird auf Basis der Schnittmenge das Ähnlichkeitsmaß (Dice-Koeffizient) gebildet.

# Konzeption und Umsetzung der Toolkette
In der folgenden Abbildung ist die Toolkette der dafür notwendigen Big Data-Infrastruktur skizziert.

![Toolkette](https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/raw/master/images/architektur.png)

Die einzelnen Phasen der Verarbeitung werden in den folgenden Unterkapiteln nähern erläutert.

## Preparation
https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/wiki/Preparation-&-Ingest
## Ingest
https://github.com/fh-muenster-bde-bmt/chord-progression-analyzer/wiki/Preparation-&-Ingest

## Staging
## Processing
## Transformation
## Access
## Automation
## Production

# Zusammenfassung
Was haben wir erreicht? Was hat nicht so gut geklappt?

# Ausblick
Was muss noch gemacht werden?