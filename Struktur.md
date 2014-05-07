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
|[google.com](http://www.google.de "http://www.google.de")                          |Movie Library benutzt Google.com, um nach dem bereinigten Dateinamen auf der Seite [imdb.com](http://www.imdb.com "http://www.imdb.com") zu suchen. Aus den ersten 5 Suchergebnissen wird die IMDB ID durch Screenscraping extrahiert.                                                                                                                                                                                                                                                                                                                                |

Nachdem aus den genannten Quellen die IMDB IDs von passenden Filmen gefunden wurden, werden deren weitere Informationen mit Hilfe von [omdbapi.com](http://www.omdbapi.com/ "http://www.omdbapi.com/")  bestimmt.
Dazu liefert Freebase den deutschen Titel und [ofdb.de](http://www.ofdb.de/ "http://www.ofdb.de/") das Poster des Films.

Die Wahrscheinlichkeiten, mit der ein gefundener Film zu der Datei passt, werden wie folgt berechnet.
Abhängig von welcher Quelle ein Film geliefert wird, werden dem Film Punkte gutgeschrieben.
Wird ein Film von mehreren Quellen geliefert, so bekommt er die Punkte aller Quellen.
Die Punkte die eine Quelle an einen Film vergibt, werden mit der Formel berechnet: ![Rating](http://www.sciweavers.org/tex2img.php?eq=%20rating%28movie_i%29%3Dweight%5Ccdot%20posterPenalty%5Ccdot%20levenshteinPenalty%5Ccdot%5Cfrac%7Bscore_i%7D%7Bmax%28score%29%7D&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0)
Die posterPenalty Variable prüft, ob für den Film ein Poster gefunden werden kann.
Wenn ja ist Postercheck=1, andernfalls ist Postercheck=2/3 was zu einer niedrigeren Wahrscheinlichkeit führt.
Auf ähnliche Weise prüft levenshteinPenalty die Ähnlichkeit (Levenshtein Distanz) zu dem bereinigten Dateinamen.
Bei geringer Ähnlichkeit führt demzufolge die levenshteinPenalty zu einer deutlich geringeren Wahrscheinlichkeit, wenn sich Dateiname und Titel sehr ähnlich sind wird die Wahrscheinlichkeit kaum beeinflusst.
Die Levenshtein Ähnlichkeit zweier Zeichenketten *a, b*, wenn *a* die längere der beiden Zeichenketten ist, wird mit der Formel berechnet: ![levenshteinSimilarity](http://www.sciweavers.org/tex2img.php?eq=levenshteinSimilarity%28a%2Cb%29%3D%20%5Cfrac%7Blength%28a%29-levenshteinDistance%28a%2Cb%29%7D%7Blength%28a%29%7D%20&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0) 
Das Gewicht und der Score sind dabei abhängig von den Quellen:

|Quelle                                                                             |Weight|Score                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|:----------------------------------------------------------------------------------|:-----|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|[opensubtitles.org](http://www.opensubtitles.org "http://www.opensubtitles.org")   |3     |Der Score einen Films ist der *SeenCount*, also die Anzahl der Hashes die für diesen Film auf [opensubtitles.org](http://www.opensubtitles.org "http://www.opensubtitles.org") eingereicht wurden. 
|[freebase.com](http://www.freebase.com "http://www.freebase.com")                  |2     |Der Score wird den Suchergebnissen von Freebase zugewiesen. Er setzt sich zusammen aus einer inhärenten Bewertung der Freebase Entität (Ein- und ausgehende Links auf Freebase und Wikipedia) und der Bewertung der Qualität des Text Matchings.
|[google.com](http://www.google.de "http://www.google.de")                          |1     |Das erste Suchergebnis bekommt Score=2, alle anderen Score=1.

Aus den Punktwerten der einzelnen Filme werden schließlich die Wahrscheinlichkeiten berechnet:![Probability](http://www.sciweavers.org/tex2img.php?eq=%20probability%28movie_i%29%3D%5Cfrac%7Brating%28movie_i%29%7D%7B%20%5Csum_%7Bj%3D1%7D%5En%20rating%28movie_j%29%20%7D&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=0). 


##Darstellung von Filmen

Die Suche der Filme im *Search Movie Files Tab* wird durch einen `MultifieldQueryParser` von Lucene realisiert.
Das Ranking der Suchergebnisse bei einer Stichwortsuche geschieht hauptsächlich aus Basis der Übereinstimmung mit dem Filmtitel.

Um die Movie Library im Browser betrachten zu können, wird zuerst der Lucene Index mittels `Gson` im das `JSONP` Format ausgeschrieben.
So kann der Inhalt mit dem `Exhibit Framework` dargestellt werden.