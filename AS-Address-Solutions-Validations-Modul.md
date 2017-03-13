Das Modul **_as-address-solutions-validator_** ist zur Verwendung mit serverseitigem JavaScript entwickelt und lässt sich auf einfache Art und Weise in Webseiten integrieren, die diese Technik verwenden, vorzugsweise in Node JS.

Es werden Funktionen für das Prüfen und Korrigieren von Adressdaten bereitgestellt, die in Webseiten zur Erfassung von sogenannten Kunden-Stammdaten eingebaut werden können. Somit kann sichergestellt werden, dass schon bei der Erfassung der Stammdaten, wie Vor- und Nachname, Titel, Anrede, PLZ, Ort, Straße und Hausnummer (um die wichtigsten zu nennen), diese korrekt und in einer standardisierten Art in das hinter der Webseite liegende System gelangen.

Um einen direkten Eindruck eines möglichen Einsatzszenarios zu bieten, haben wir unter https://manandtime.de:9002/address_validation_mask einmal ein Beispiel einer typischen Erfassungsmaske bereitgestellt, bei der das Modul zum Einsatz kommt und einen möglichen Anwendungsfall zeigt. 

Dieses Modul bietet Schnittstellen zum Aufruf verschiedener Validierungsfunktionen für Namen und Adressen. In der ersten Version werden die folgenden Funktionalitäten unterstützt:

## Features
* Validierung von Namenselementen (Anrede, Titel, Vorname, Nachname) auf Feldebene (z.B.: enthält ein Vornamensfeld tatsächlich einen gültigen Vornamen)
* Strukturierung von Namen und Verteilung von Namenselementen auf die vorgesehenen Felder
* Anredegenerierung und -korrektur
* Prüfung der postalischen Daten und Korrektur/Autoergänzung bei zweifelsfreier Rerferenz (z.B. "52223 Stollberg, Keiserplatz 6" korrigieren nach "52222 Stolberg, Kaiserplatz 6"
* Generieren von Auswahllisten für PLZ, Ort und Straßenname


## Installation
Zur Installation Clonen Sie das Repository https://github.com/addresssolutions/as-address-solutions-validator.git oder laden Sie das ZIP-File per Download herunter und entpacken es. Legen Sie das Verzeichnis 


***


Neben der Einsatzmöglichkeit als Online-Prüfmodul innerhalb von Eingabemasken kann die Schnittstelle natürlich auch als Prüffunktion für bereits vorhandene Bestandsdaten genutzt werden. Für Massenabfragen mit mehreren tausend Datensätzen ist es aber aufgrund des hohen Overheads an Metadaten, die bei den Abfragen als Request und Response hin- und hergeschickt werden, aus Performancegründen nicht zu empfehlen. Hierfür bieten wir andere Techniken. Sprechen Sie uns an.


***

