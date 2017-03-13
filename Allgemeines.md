# Für wen ist dieses Modul?

Sie betreiben eine Webseite und stellen Ihren Kunden/Interessenten eine Seite zur Verfügung, auf der man sich registrieren kann und dabei auch die Namen und Anschriften erfasst werden? Dann kennen Sie das Problem, dass diese Angaben durch den Anwender oft versehentlich unvollständig, falsch oder gar bewusst fehlerhaft eingegeben werden. Auch sogenannte Fake-Adressen sind ein Problem mit zwar gelegentlich phantasievollen aber nicht existenten Namen und Adressen.

# Die Problematik

Die erste Kategorie der o.g. Fehlerquellen ist vermutlich die häufigste. Dabei handelt es sich um die Dateneingabe tatsächlich interessierter Personen oder Kunden, die eigentlich ein Interesse daran haben, ihre Daten korrekt zu hinterlegen, weil sie vielleicht etwas bestellen und die Lieferung ja auch ankommen soll. Aber wie schnell hat man sich vertippt und statt "Andreas" "Anrdeas" eingegeben oder "Rlf" statt "Ralf". Auch das Platzieren von Namenselementen in die falschen Felder kommt vor, z.B. das Vertauschen von Vor- und Nachnamen oder der Titel wird irgendwo im Namen abgelegt - nur nicht im dafür vorgesehenen Titelfeld. Eine andere, nicht selten auftretende und unangenehme Fehlerquelle ist die falsche Auswahl einer Anrede bzw. des Gender-Kennzeichens. Unangenehm ist es deshalb, weil Sie Ihren Kunden künftig mit "Herr" statt "Frau" ansprechen bzw. umgekehrt. Dies sieht wohl kein Kunde gerne. Vermutlich hat jeder diese Erfahrung selbst schon einmal gemacht. Nicht zuletzt ist aber auch die korrekte Schreibweise eines Namens nicht unbedeutend. Gerade im Zeitalter der mobilen Web-Clients wie Smartphones oder Tablets wird der Name und/oder die Anschrift durch den Benutzer oft nicht in sorgfältiger Groß-/Kleinschreibung eingetragen oder Umlaute werden falsch erfasst, etc. Angeschrieben werden möchte man als Kunde aber dennoch in einer landes-/kulturüblich korrekten Weise. Schließlich ist man Kunde und der Anbieter sollte einem ja die gebührende Aufmerksamkeit zukommen lassen. Bei den bisher beschriebenen Problemfällen und Beispielen haben wir uns auf die Namensfelder bezogen. Gleiches gilt natürlich auch für die postalischen Elemente, wie PLZ, Ort, Straße und Hausnummer. Deren korrekte Erfassung ist besonders dann von enormer Wichtigkeit, wenn neben der digitalen Anbieter-Kunde-Beziehung auch der traditionelle Postweg seinen Adressaten finden soll.   

Schauen Sie sich folgendes Beispiel an:

![Beispiel schlechte Adressqualität vs gute Adressqualität](https://github.com/addresssolutions/as-address-solutions-validator/blob/master/doc/adr-v-n.png)

Welcher Adress-Tabelle würden Sie ad-hoc mehr Vertrauen schenken? Richtig! Der zweiten. Ohne die Datenqualität inhaltlich schon genau geprüft zu haben, erweckt die zweite Tabelle schon rein optisch den Eindruck einer verlässlicheren Datenlage. Alle Felder sind homogen gefüllt und standardisiert. Der zweite Blick auf die durchgeführten Korrekturen offenbart dann das tatsächliche Qualitätsproblem der ersten Auflistung, wenn man die Veränderungen markiert.

![Beispiel korrigierte Adressdaten](https://github.com/addresssolutions/as-address-solutions-validator/blob/master/doc/adr-korr.png)

# Wie schafft man das?

Es gibt verschiedene Wege zur Datenqualität, die hier kurz angerissen werden
* Bereinigung/Korrektur der Daten im Backend-System.
* Syntaktische Prüfungen bei der Erfassung
* Semantische Prüfungen bei der Erfassung

Die erste Methode bedeutet eine nachträgliche Bereinigung der Stammdaten, nachdem der Kunde sich erfolgreich angemeldet hat. Dafür müssen Methoden, Ressourcen und auch Manpower aktiviert werden, die mangelhafte Daten identifizieren und korrigieren. Nicht alles geht automatisch, daher ist oft der manuelle Eingriff erforderlich. Auch muss wahrscheinlich Kontakt zum Kunden aufgenommen werden, da man die von ihm autorisierten Daten verändert, was rechtlich oft nicht unproblematisch ist. Darüber hinaus muss man dafür sorgen, dass die (fehlerhaften) Daten in nachgelagerten Systemen korrigiert werden, falls sie vorab schon automatisch weitergeleitet wurden. Insgesamt ist diese Methode daher so weit wie möglich zu vermeiden und auf ein Minimum zu reduzieren. Sich auf dieses Verfahren als alleiniges Datenqualitäts-Werkzeug zu beschränken ist zwar besser als Nichts, aber die aufwendigste und kostenintensivste Vorgehensweise.

Die zweitgenannte Maßnahme, syntaktische Prüfungen bei der Erfassung durchzuführen, scheint naheliegend. Es existiert eine Vielzahl verschiedener Validierungskomponenten für die unterschiedlichsten Technologien, die recht einfach implementiert werden können. Dabei werden meist Funtionalitäten zur Verfügung gestellt, mit denen die (syntaktischen) Inhalte bestimmter Felder geprüft werden, also z.B. kann die Mindestlänge eines Textfeldes geprüft werden oder die Eingabe auf "normale" Buchstaben (z.B. für die Namenseingabe) eingegrenzt werden. Für Postleitzahlen beispielsweise würde man in Deutschland nur Ziffern zulassen. Ebenso werden meist Möglichkeiten geboten, per Regulären Ausdrücken den Aufbau einer Email-Adresse o.ä. wohl strukturierte Daten zu validieren.
Im Falle des serverseitigen Javascripts seien hier exemplarisch folgenden Module genannt:
 




 
