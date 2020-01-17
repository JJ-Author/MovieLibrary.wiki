# Movie Library

## Allgemeines

Wie der Name vermuten lässt, ist es Ziel des Projekts eine lokale Filmdatenbank zu erstellen.
Das Besondere dabei ist, dass die Movie Library hauptsächlich zur Verwaltung von lokalen Filmdateien gedacht ist.
Zu den lokalen Filmdateien werden Semi-automatisch die entsprechenden Filmtitel bestimmt und zusammen mit weiteren Informationen in einer Datenbank abgelegt.
Die Filmdatei selbst wird nicht in der Datenbank gespeichert.
Die Movie Library lässt sich über die Benutzeroberfläche nach Filmen durchsuchen.
Alternativ lässt sich ihr Inhalt auch übersichtlich im Browser darstellen.

## Übersicht

Der erste Schritt ist der Import von lokalen Filmdateien in die Movie Library.
Dazu stehen im *Import Movie Files Tab* zwei Buttons zur Verfügung.
Mit *Import Files* können einzelne oder mehrere Dateien hinzugefügt werden.
*Import Directories* importiert alle Filmdateien eines Verzeichnisses, einschließlich der Unterverzeichnisse.

Für jede Datei werden nun möglichst passende Filme aus verschiedenen Quellen gesucht und angezeigt.
Die gefundenen Filme sind nach der Wahrscheinlichkeit sortiert, mit der es sich bei der gegebenen Datei um diesen Film handelt.
Der Nutzer kann nun mit einem Klick auf *Confirm* den passenden Film wählen und diese Informationen in der Datenbank abzulegen.
Sollte der passende Film nicht gefunden worden sein, kann dieser mit seiner entsprechenden IMDb ID mit den *Add Movie* Button hinzugefügt werden.

Die Movie Library kann dann im *Search Movie Files Tab* nach Filmen durchsucht werden.
Dafür kann eine Anfrage direkt and die zugrunde liegende Datenbank gestellt werden.
Hier kann die lokale Filmdatei direkt mit einem Klick auf den Dateipfad geöffnet werden.
Zusätzlich kann der Nutzer Filme bewerten und Einträge aus der Movie Library Löschen
Alternativ kann auch der gesamte Inhalt der Mobie Library im Browser betrachtet und durchsucht werden.
Dafür stehen zusätzliche Filter zur Verfügung um den Inhalt der Filmdatenbank bspw. nach Filmdauer, IMDb Bewertungen oder Genres zu sortieren.