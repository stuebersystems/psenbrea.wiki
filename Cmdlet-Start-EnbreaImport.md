# Start-EnbreaImport

Importiert Daten aus einer externen Fachanwendung nach ENBREA.

```
Start-EnbreaImport
    -Source <ImportSource>
    -ConfigFile <String>
    [-SkipEcfExport <Switch>] 
    [-SkipEcfImport <Switch>]
```

## Beschreibung

Das Cmdlet `Start-EnbreaImport` orchestriert den Export aus einer Fachanwendung ins ECF-Format und das anschließende Hochladen und Einmischen der ECF-Dateien nach ENBREA. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Cmdlet `Initialize-EnbreaImport` kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. Die ebenfalls notwendigen ECF-Tools kannst Du mit Hilfe des Cmdlet `Install-EcfTools` installieren.

Die folgenden Fachanwendungen werden unterstützt:

+ DAVINCI
+ MAGELLAN
+ Untis
+ edoo.sys
+ Schild-NRW
+ BBS-Planung
+ Einfache Exceltabellen (XLSX oder CSV)
+ Reine ECF-Dateien

## Beispiele

### Beispiel 1

Exportiert DAVINCI-Daten ins ECF-Format und importiert diese Dateien anschließend nach ENBREA. Alle benötigten Konfigurationsdaten befinden sich in der Datei `config.json`.

```
Start-EnbreaImport -Source davinci -ConfigFile c:\enbrea\config.json
```

### Beispiel 2

Exportiert MAGELLAN-Daten ins ECF-Format, importiert diese Dateien aber *NICHT* nach ENBREA. Alle benötigten Konfigurationsdaten befinden sich in der Datei `config.json`.

```
Start-EnbreaImport -Source magellan -ConfigFile c:\enbrea\config.json -SkipEcfImport
```

### Beispiel 3

Die Kurzform von Beispiel 1

```
Start-EnbreaImport davinci c:\enbrea\config.json
```
	
## Parameter

+ ``-Source``
	
    Ein Wert aus dem Mengentyp `ImportSource`. Mögliche Werte in dieser Liste sind: 
	
	+ `davinci`
	+ `magellan`
	+ `untis`
	+ `edoosys`
	+ `schildnrw`
	+ `bbsplanung`
	+ `excel`
	+ `ecf`

+ ``-ConfigFile``
	
    Dateipfad zur JSON-Konfigurationsdatei.

+ ``-SkipEcfExport``
	
    Ist dieser optionale Schalter gesetzt, werden keine ECF-Dateien erzeugt. Sehr praktisch, wenn man nur den Import nach ENBREA durchführen will, aber keine neuen ECF-Dateien erzeugen möchte.

+ ``-SkipEcfImport``
	
    Ist dieser optionale Schalter gesetzt, bricht das Cmdlet nach dem Erzeugen der ECF-Dateien ab. Sehr praktisch, wenn man nur die ECF-Dateien haben möchte, aber keinen Import nach ENBREA durchführen will.
