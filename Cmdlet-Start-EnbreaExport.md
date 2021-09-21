# Start-EnbreaExport

Exportiert Daten aus ENBREA in eine externe Fachanwendung.

```
Start-EnbreaExport
    -Target <ImportTarget>
    -ConfigFile <String>
    [-SkipEcfExport <Switch>] 
    [-SkipEcfImport <Switch>]
```

## Beschreibung

Das Cmdlet `Start-EnbreaExport` orchestriert den Export aus ENBFREA ins ECF-Format und das anschließende Einspielen der ECF-Dateien in die gewünschte Fachanwendung. Die notwendige Konfiguration befindet sich in einer JSON-Datei. Mit Hilfe des Cmdlet `Initialize-EnbreaExport` kannst Du Dir eine solche Konfigurationsdatei erstellen lassen. Die ebenfalls notwendigen ECF-Tools kannst Du mit Hilfe des Cmdlet `Install-EcfTools` installieren.

Die folgenden Fachanwendungen werden unterstützt:

+ DAVINCI
+ MAGELLAN
+ Reine ECF-Dateien

## Beispiele

### Beispiel 1

Exportiert ENBREA-Daten ins ECF-Format und importiert diese Dateien anschließend nach DAVINCI. Alle benötigten Konfigurationsdaten befinden sich in der Datei `config.json`.

```
Start-EnbreaExport -Target davinci -ConfigFile c:\enbrea\config.json
```

### Beispiel 2

Exportiert ENBREA-Daten ins ECF-Format, importiert diese Dateien aber *NICHT* nach MAGELLAN. Alle benötigten Konfigurationsdaten befinden sich in der Datei `config.json`.

```
Start-EnbreaExport -Target magellan -ConfigFile c:\enbrea\config.json -SkipEcfImport 
```

### Beispiel 3

Die Kurzform von Beispiel 1

```
Start-EnbreaExport davinci c:\enbrea\config.json
```
	
## Parameter

+ ``-Target``
	
    Ein Wert aus dem Mengentyp `ImportTarget`. Mögliche Werte in dieser Liste sind: 
	
	+ `davinci`
	+ `magellan`
	+ `ecf`

+ ``-ConfigFile``
	
    Dateipfad zur JSON-Konfigurationsdatei.

+ ``-StopAfterEcfExport``
	
    Ist dieser Schalter gesetzt, bricht das Cmdlet nach dem Erzeugen der ECF-Dateien ab. Sehr praktisch, wenn man nur die ECF-Dateien haben möchte, aber keinen Import in die jeweilige Fachanwendung durchführen will.

+ ``-SkipEcfExport``
	
    Ist dieser optionale Schalter gesetzt, werden keine ECF-Dateien erzeugt. Sehr praktisch, wenn man nur den Import Import in die jeweilige Fachanwendung durchführen will, aber keine neuen ECF-Dateien erzeugen möchte.

+ ``-SkipEcfImport``
	
    Ist dieser optionale Schalter gesetzt, bricht das Cmdlet nach dem Erzeugen der ECF-Dateien ab. Sehr praktisch, wenn man nur die ECF-Dateien haben möchte, aber keinen Import in die jeweilige Fachanwendung durchführen will.
