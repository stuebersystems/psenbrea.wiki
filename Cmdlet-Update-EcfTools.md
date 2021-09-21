# Update-EcfTools

Aktualisiert ein oder mehrere bereits installierte ECF-Tools.

```
Update-EcfTools
    [-Tools <EcfTool[]>]
    [-Version <string>]
```

## Beschreibung

Das Cmdlet `Update-EcfTools` aktualisiert ECF-Tools, die mit Hilfe des Cmdlets `Install-EcfTools` installiert wurden. Ein Aufruf ohne Parameter aktualisiert automatisch alle bereits installierten ECF-Tools.

## Beispiele

### Beispiel 1

Aktualisiert alle bereits installierten ECF-Tools.

```
Update-EcfTools
```

### Beispiel 2

Aktualisiert das ECF Tool for MAGELLAN.

```
Update-EcfTools -Tools magellan
```

### Beispiel 3

Aktualisiert das ECF Tool for ENBREA und das ECF Tool for MAGELLAN.

```
Update-EcfTools -Tools enbrea,magellan
```

### Beispiel 4

Die Kurzform von Beispiel 2.

```
Update-EcfTools magellan
```

### Beispiel 5

Aktualisiert das ECF Tool for MAGELLAN auf die Version 0.0.2.

```
Update-EcfTools -Tools magellan -Version 0.0.2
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
