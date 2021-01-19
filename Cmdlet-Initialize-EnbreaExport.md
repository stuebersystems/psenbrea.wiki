# Initialize-EnbreaExport

Generiert eine neue JSON-Konfigurationsdatei als Vorlage für einen Export aus ENBREA.

```
Initialize-EnbreaExport
    -ConfigFile <String>
```

## Beschreibung

Das Cmdlet `Initialize-EnbreaExport` erstellt eine JSON-Datei, die eine Konfigurationsvorlage für den Import von Daten aus ENBFEA in eine Fachanwendung enthält. Diese JSON-Datei kann anschließend in einem beliebigen Texteditor bearbeitet werden, um Pfade, Urls und andere Parameter an die eigenen Bedürfnisse anzupassen. 

Eine solche JSON-Konfigurationsdatei ist Voraussetzung für das Cmdlet `Start-EnbreaExport`.

## Beispiele

### Beispiel 1

Erstellt eine neue Konfigurationsvorlage im JSON-Format.

```
Initialize-EnbreaExport -ConfigFile c:\enbrea\config.json
```

### Beispiel 2

Die Kurzform von Beispiel 1

```
Initialize-EnbreaExport c:\enbrea\config.json
```
	
## Parameter

+ ``-ConfigFile``
	
    Dateipfad zur JSON-Konfigurationsdatei.