##Hinzufügen von Filmen

Um Filme zur Movie Library hinzuzufügen steht der *Import Movie Files Tab* zur Verfügung.
Der Button *Import Files* öffnet ein Fenster, in dem eine oder mehrere unterstützte Filmdateien für den Import gewählt werden können.
Unterstützt werden .mkv, .mp4 und .avi Dateien.

Alternativ können mit *Import Directories* alle unterstützen Filmdateien aus einem gewählten Verzeichnis und allen Unterverzeichnissen hinzugefügt werden.
Zu jeder Filmdatei wird eine Liste von möglichen Filmen gesucht, die zu der Datei passen könnten.
Die Liste ist nach der Wahrscheinlichkeit sortiert, mit welcher der Film mit der Datei übereinstimmt.

Mit einem Klick auf *Confirm* kann der jeweilige Film bestätigt und die Information in der Datenbank abgelegt werden.
Sollte der korrekte Film nicht in der Liste enthalten sein, kann dieser manuell durch Angabe der IMDb ID des Films mit dem *Add Movie* Button hinzugefügt werden.

![Import von Filmen in die Movie Library](https://cloud.githubusercontent.com/assets/6517259/2819393/04bb5b9c-ceee-11e3-872a-1e3e6be61b55.png)

##Suchen von Filmen 

Es gibt verschiedene Möglichkeiten um den Inhalt der Movie Library zu durchsuchen.
Eine Möglichkeit ist es, im *Search Movie Files Tab* eine Anfrage an die zugrunde liegende Datenbank zu stelllen.
Im Folgenden wird eine Übersicht über einige mögliche Anfragen gegeben (die vollständige Auflistung der Anfragkonstrukte ist [hier](http://lucene.apache.org/core/4_6_0/queryparser/org/apache/lucene/queryparser/classic/package-summary.html#Overview) einzusehen).

|Query                |Bedeutung                                                                                                                                                                                                                                                                                                                  |Beispiele                                                                                                                      |
|:--------------------|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|:---------------------------------------------------------------|
|Stichwortsuche       |Suche in allen Feldern der Filme nach den Stichworten. Die Ergebnisse enthalten min. eines der Wörter (Oder Verknüpfung).                                                                                                                                                                                                  |`Inception`, `comedy drama`                                     |
|Verknüpfung mit *AND*|Die Ergebnisse entsprechen beiden Kriterien.                                                                                                                                                                                                                                                                               |`Drama AND Facebook`, `tarantino AND christoph waltz`           |
|Anfragen auf Felder  |Die Ergebnisse haben in dem angegebenen Feld einen bestimmten Wert. Durchsuchbare Felder sind: Movie:Title, Movie:Title:De, Movie:Year, Movie:Plot, Movie:Genres, Movie:Directors, Movie:Writers, Movie:Actors, Movie:ImdbId, Movie:ImdbRating, Movie:Rating, Movie:Duration (der Doppelpunkt muss mit `\:` escapt werden).|`Movie\:Directors:"David Fincher"`, `Movie\:Year:2012 AND Drama`|
|Wildcards            |Es werden Wildcards für ein oder mehrere Zeichen unterstützt. Wildcards sind allerdings nur innerhalb eines Wortes möglich, nicht in Wortgruppen. Der Operator für 1 Zeichen ist `?`,für mehrere Zeichen wird `*` genutzt.                                                                                                 |`9? Hours`, `comedy AND Zach Gali*`                             |
|Ähnlichkeitssuche            |Wenn die genaue Schreibweise z.B. eines Schauspielers nicht genau bekannt ist, kann eine Anzahl von bis zu 2 Schreibfehlern pro Wort toleriert werden, indem direkt danach eine Tilde `~` angehängt wird. werden.                                                                                                 |`jasson~ AND statthamm~`                             |


Nach Eingabe der Anfrage kann diese mit dem *Search Movies* Button ausgewertet werden.
Wurde keine Anfrage eingegeben wird der gesamte Inhalt der Movie Library angezeigt.
Bei der Ansicht im *Search Movie Files Tab* können Filme mit einer individuellen Bewertung versehen und aus der Movie Library entfernt werden.

![Suche von Filmen im Search Movie Files Tab](https://cloud.githubusercontent.com/assets/6517259/2819401/19ded99a-ceee-11e3-9476-a241288fd863.png)


Zusätzlich zum Durchsuchen der Datenbank kann der Inhalt der Movie Library übersichtlich im Browser angezeigt werden.
Dafür steht der Button *Browser View* zur Verfügung.
Neben einer Stichwortsuche in der oberen linken Ecke können hier zusätzliche Filter genutzt werden, um die dargestellten Filme einzugrenzen.
Die Filtermöglichkeiten umfassen:

- Schauspieler
- Individueller Bewertung
- Regisseuer
- IMDB Bewertung
- Dauer
- Genre
- Erscheinungsjahr
- Freitextsuche

Weiterhin lassen sich die Filme neben der Standartansicht durch Vorschaubilder noch in einer Zeitleiste oder tabellarisch anzeigen.

![Darstellung des Movie Library Index im Browser](https://cloud.githubusercontent.com/assets/6517259/2819405/230f8b2c-ceee-11e3-90e8-376fc8150d9a.png)