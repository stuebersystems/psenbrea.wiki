# Initialize-EnbreaImport

Generiert eine neue JSON-Konfigurationsdatei als Vorlage für einen Import nach ENBREA.

```
Initialize-EnbreaImport
    -ConfigFile <String>
```

## Beschreibung

Das Cmdlet `Initialize-EnbreaImport` erstellt eine JSON-Datei, die eine Konfigurationsvorlage für den Import von Daten aus einer Fachanwendung nach ENBFEA enthält. Diese JSON-Datei kann anschließend in einem beliebigen Texteditor bearbeitet werden, um Pfade, Urls und andere Parameter an die eigenen Bedürfnisse anzupassen. 

Eine solche JSON-Konfigurationsdatei ist Voraussetzung für das Cmdlet `Start-EnbreaImport`.

## Beispiele

### Beispiel 1

Erstellt eine neue Konfigurationsvorlage im JSON-Format.

```
Initialize-EnbreaImport -ConfigFile c:\enbrea\config.json
```

### Beispiel 2

Die Kurzform von Beispiel 1

```
Initialize-EnbreaImport c:\enbrea\config.json
```
	
## Parameter

+ ``-ConfigFile``
	
    Dateipfad zur JSON-Konfigurationsdatei.