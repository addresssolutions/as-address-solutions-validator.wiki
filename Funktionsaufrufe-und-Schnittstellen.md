# Funktionen
In der vorliegenden Version bieten wir folgende Funktionen

## Validierung Namenselemente
* ASValidateSalutation
* ASValidateTitle
* ASValidateFirstname
* ASValidateLastname

## Konvertierung/Strukturierung des Namens
* ASConvertName

## Korrektur/Vorschlagsliste Postalische Anschrift 
* ASPostBoxCheck
* ASPostBoxList

***

### ASValidateSalutation
Die Funktion wird benutzt, um den Inhalt eines Anredefelds zu prüfen. Der Funktionsufruf lautet:

`as_address_solutions_validator.ASValidateFirstname(req, <callbackfunction>);`

Als Request-Parameter wird dabei ein Objekt der Struktur **as_address_solutions_validator.ASValidateNameRequest** übergeben, das folgende Elemente besitzt:
* VersionInput (z.Zt. immer "1")
* Countrycode ("de", "nl", "gb") wenn unsicher/mehrsprachig, dann "de"
* Namenselement (hier: Anrede), das validiert werden soll, z.B. "Herr", "Mrs"

Die Rückgabe erfolgt in einem Objekt **as_address_solutions_validator.ASValidateNameResponse**, das die folgende Struktur aufweist:
* ReleaseInfo (z.Zt. "3.1")
* GeneralStatus ("0" bei erfolgreichem Funktionsaufruf und erfolgreicher Ausführung, <> 0 sonst)
* ValidationCode
 - "1": Feldinhalt korrekt
 - "2": Feldinhalt enthält keine Anrede, aber eindeutig andere Bedeutung, z.B. Titel bei Eingabe "Dr."
 - "3": Feldinhalt enthält keine Anrede, hat aber mehrere andere Bedeutungen, z.B. Vor- und Nachname bei Eingabe "Frank"
 - "4": Feldinhalt ist ein unbekanntes Wort, z.B. "wrscsf" 
* ValidationMessage
 - z.B. "Dr" ist ein Titel bei ValidationCode 2

**Implementierung**


***
`asda
asdas
asd `
***