## Installation
1. Dieses Repository lokal klonen in einen Ordner, dessen absoluter Dateipfad keine Leerzeichen enthält
2. Falls noch nicht vorhanden, Java Runtime Environment 7 oder höher installieren

## Start
### unter Windows
in den geklonten Ordner wechseln und Doppelklick auf `start.bat`
### unter Unix
in den geklonten Ordner wechseln, `start.sh` ausführbar machen und ausführen
## Konfiguration 
in den oben genannten Start-Skripten befinden sich zwei Parameter zur Konfiguration von MovieLibrary
* `--WorkingDirectory="...."` hiermit kann ein absoluter Pfad angegeben werden, in welchem der MovieIndex gespeichert werden soll, standardmäßig ist der Ordner, in dem sich die Start-Skripte befinden eingestellt
* ` --FileExtensions="mkv,iso,avi,mp4,mpg,mpeg,mov,divx,xvid,iso,ts"` hiermit können die Dateiendungen angegeben werden, die für den Import berücksichtigt werden sollen, im Beispiel ist die Standardkonfiguration zu sehen 

