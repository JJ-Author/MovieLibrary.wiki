#Struktur des Gesamtsystems

Die Movie Library ist grundsätzlich in 2 Teilen realisiert: dem Import von Filmen und der Darstellung von Filmen.


##Import von Filmen

Der Import von Filmen ist üblicherweise die erste Aufgabe der Movie Library.
Das Hinzufügen von lokalen Filmdateien im *Import Movie Files Tab* geschieht mit dem `FileBrowserSheet` des Apache Pivot Frameworks.
Für jede Datei werden nun asynchron verschiedene Datenquellen angefragt, um entsprechend passende Filme zu der jeweiligen Datei zu finden.
Die folgenden Datenquellen werden genutzt:

|Quelle                                                                             |Beschreibung                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
|:----------------------------------------------------------------------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[opensubtitles.org](http://www.opensubtitles.org "http://www.opensubtitles.org")   |Opensubtitles.org wurde zum einfachen Uploaden und Downloaden von Untertiteln entwickelt. Um den passenden Untertitel zu einer Datei zu finden nutzt es einen Hash der Datei. Diesen vergleicht es mit bekannten Hashes von Filmen, zu denen von Nutzern zuvor Untertitel hochgeladen wurden. Movie Library nutzt diese Information um den Titel des Filmes zu bestimmen.                                                                                                                                                                                             |
|[freebase.com](http://www.freebase.com "http://www.freebase.com")                  |Freebase.com ist eine offene Wissensbasis, die Daten verschiedener Quellen enthält, u.a. einiger Wikis. An Freebase werden bis zu 3 Anfragen gestellt. Die Erste überprüft, ob es Filme gibt deren Titel alle Wörter des bereinigten Dateinamens enthalten. Sollte dies keine Ergebnisse liefern, wird eine zweite Query gestellt, welche nach Filmen sucht, deren Titel Wortgruppen des bereinigten Dateinames enthalten. Sollten wieder keine Ergebnisse gefunden werden, dann durchsucht die dritte Anfrage alle Felder von Filmen nach dem bereinigten Dateinamen.|
|[google.com](http://www.google.de "http://www.google.de")                          |Movie Library benutzt Google.com, um nach dem bereinigten Dateinamen auf der Seite [imdb.com](http://www.imdb.com "http://www.imdb.com") zu suchen. Aus den ersten 5 Suchergebnissen wird die IMDB ID durch Screenscraping extrahiert.                                                                                                                                                                                                                                                                                                                                                                             |

Nachdem aus den genannten Quellen die IMDB IDs von passenden Filmen gefunden wurden, werden deren weitere Informationen mit Hilfe von [omdbapi.com](http://www.omdbapi.com/ "http://www.omdbapi.com/")  bestimmt.
Dazu liefert Freebase den deutschen Titel und [ofdb.de](http://www.ofdb.de/ "http://www.ofdb.de/") das Poster des Films.


##Darstellung von Filmen

Die Suche der Filme im *Search Movie Files Tab* wird durch einen `MultifieldQueryParser` von Lucene realisiert.
Das Ranking der Suchergebnisse bei einer Stichwortsuche geschieht hauptsächlich aus Basis der Übereinstimmung mit dem Filmtitel.

Um die Movie Library im Browser betrachten zu können, wird zuerst der Lucene Index mittels `Gson` im das `JSONP` Format ausgeschrieben.
So kann der Inhalt mit dem `Exhibit Framework` dargestellt werden.