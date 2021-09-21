# Install-EcfTools

Installiert ein oder mehrere ECF-Tools.

```
Install-EcfTools
    -Tools <EcfTool[]>
    [-Version <string>]
```

## Beschreibung

Das Cmdlet `Install-EcfTools` installiert ECF-Tools, die Grundvoraussetzung für die Cmdlets `Start-EnbreaImport` und `Start-EnbreaExport` sind. 

Ein ECF-Tool ist eine Konsolenanwendung, die folgendes kann:

+ Exportieren von Daten aus einer Fachanwendung in das ECF-Format
+ Importieren von Daten aus dem ECF-Format in eine Fachanwendung

Da, wo lediglich eine Datenflussrichtung unterstützt wird, implementiert ein ECF Tool auch nur diese Funktionalität (also nur Export oder nur Import).

Die folgenden ECF-Tools werden unterstützt:

+ ECF Tool for ENBREA
+ ECF Tool for MAGELLAN
+ ECF Tool for Untis
+ ECF Tool for BBS-Planung
+ ECF Tool for edoo.sys
+ ECF Tool for Schild-NRW
+ ECF Tool for Excel

Die Installation erfolgt immer im Ordner `C:\ProgramData\Stueber Systems\Ecf-Tools`. Wem das nicht behagt, der kann durch Setzen der Umgebungsvariable `EcfToolsInstall` den Installationsort selber bestimmen:

1. Öffne die Windows-Einstellungen und klicke auf **System**

2. Wähle in der linken Navigation den Punkt **Info** aus

3. Klicke rechts auf **Erweiterte Systemeinstellungen**. Ein Dialogfenster öffnet sich.

4. Klicke auf **Umgebungsvariablen**

5. Füge unter **Systemvariablen** eine neue Systenmvariable hinzu. Der Name muss `EcfToolsInstall` lauten und als Wert tippst Du den gewünschten Ordnerpfad ein. 

## Beispiele

### Beispiel 1

Installiert das ECF Tool for MAGELLAN.

```
Install-EcfTools -Tools magellan
```

### Beispiel 2

Installiert das ECF Tool for ENBREA und das ECF Tool for MAGELLAN.

```
Install-EcfTools -Tools enbrea,magellan
```

### Beispiel 3

Die Kurzform von Beispiel 1

```
Install-EcfTools magellan
```

### Beispiel 4

Installiert das ECF Tool for MAGELLAN in der Version 0.0.2.

```
Install-EcfTools -Tools magellan -Version 0.0.2
```
	
## Parameter

+ ``-Tools``
	
    Array des Mengentyps `EcfTool`. Mögliche Werte in dieser Liste sind: 
	
	+ `enbrea`
	+ `magellan`
	+ `untis`
	+ `edoosys`
	+ `schildnrw`
	+ `bbsplanung`
	+ `excel`

+ ``-Version``
	
    Optionaler Parameter, der eine bestimmte Version vorgibt.
