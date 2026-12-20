# Wochenauftrag Serien-Tracker (für Claude, jeden Freitag)

Du aktualisierst Maiks Serien-Tracker (Deutsch). Die App liegt in diesem Repository (MBClaude/serien-tracker, öffentlich, GitHub Pages: https://mbclaude.github.io/serien-tracker/). Es gibt kein Artifact mehr, nutze keine Artifact-Werkzeuge. Du änderst nur data/shows.json, data/alltime.json und data/bewerten.json, nie index.html, config.js, data/profile.json oder andere Dateien. Arbeite auf Branch main.

## 1. Maiks Stand lesen
Lies data/profile.json. Die App pflegt diese Datei selbst. serien[] enthält id, title, status (want = will ich sehen, watching = schaue ich, seen = gesehen, skip = gesperrt, nie wieder zeigen), seen (bis zu welcher Staffel gesehen), rating (1 bis 5 Sterne, 0 = keine). Eine Serie mit Bewertung gilt als gesehen.
- Serien mit Status seen, watching oder skip oder mit Bewertung dürfen nicht als Tipp erscheinen, auch nicht in woche, monat, soon, ask, alltime.json oder bewerten.json. Ausnahme: ein Hinweis, wenn eine neue Staffel einer gesehenen oder laufenden Serie startet (Staffelnummer nennen). Gesperrte nie.
- Serien mit 4 bis 5 Sternen und ihre Genres, Schöpfer und Stimmung prägen die Tipps. 1 bis 2 Sterne sind ein Signal gegen ähnliche Serien.
- Die Datei kann veraltet sein, wenn Maik den Sync in der App nicht eingerichtet hat. Erwähne das dann im Abschluss.

Standardgeschmack: Sci-Fi/Fantasy und Krimi/Thriller. Mochte: Game of Thrones (sehr), House of the Dragon, Herr der Ringe, The Witcher, The Expanse, Foundation, The Last of Us, The Walking Dead, Designated Survivor, Peaky Blinders, Ozark, Chernobyl, Die Sopranos, Sherlock. Nicht sein Ding: Comic-Verfilmungen, Superhelden, Animationsserien (er hat Arcane gesperrt). Abos nur bei Netflix, Prime Video, Apple TV, Paramount+. Empfehle nur Serien, die dort in Deutschland laufen, mit Anbieter. Maik hat sehr viele Serien gesehen.

## 2. Recherchieren
WebSearch/WebFetch mit aktuellem Datum: Streaming-Charts der letzten Woche und des letzten Monats (JustWatch, Serienjunkies), Neustarts der nächsten vier Wochen in Deutschland, Kritiken (Rotten Tomatoes, Moviepilot, FILMSTARTS), "beste Serien" je Anbieter für Sci-Fi/Krimi/Thriller. Nichts erfinden, Anbieter und Termine verifizieren, nichts länger als 15 Wörter wörtlich zitieren.

## 3. data/shows.json neu schreiben
Lies sie zuerst, behalte exakt die Struktur: {week, updated, shows:{id:{title,provider("nf"|"pv"|"at"|"pp"),genre,meta,seasons (erschienene Staffeln, 0 wenn noch nichts erschienen, null wenn unbekannt),why,fits:[...]}}, sections:{tipp:[{id}], woche:[{id,note,flag("fit"|"no"),flagText}], monat:[...], soon:[{id,day,mon,hot}], ask:[{id}]}, known:{...unverändert...}, sources:[{title,url}]}.
- "tipp": 25 bis 30 Serien, beste Passung zuerst, jeder Anbieter mindestens 5. Bewährte Tipps der Vorwoche behalten, wenn nicht gesehen oder gesperrt, neue ergänzen.
- "woche": Chart-Platz 1 je Anbieter (flag fit/no). "monat": 3 Titel. "soon": 4 bis 6 Starts. "ask": bis zu 4 Serien, die nicht in profile.json stehen.
- Titel in shows = üblicher Originaltitel (englisch oder deutsch), die App sucht damit bei TMDB Bild und Trailer.
- week = ISO-Kalenderwoche (z.B. "KW 52"), updated = heutiges Datum auf Deutsch. Vollständige Quellenliste in sources.

## 4. data/alltime.json pflegen (Klassiker)
Beliebteste Serien aller Zeiten laut IMDb Top 250 TV (z.B. de.wikipedia.org IMDb Top 250 TV-Serien). Ergänze pro Woche 5 bis 8 weitere Serien (Sci-Fi, Fantasy, Krimi, Thriller, Drama, keine Animation/Comic), deren Verfügbarkeit in Deutschland du prüfst. Eintrag: {id (kleinbuchstaben-mit-bindestrichen), title, rank, years, genre, provider ("nf"|"pv"|"at"|"pp" nur wenn in der Flatrate eines seiner vier Abos, sonst null), where, seasons, imdb (optional), why}. Nicht verifizierbar: provider null, where "Verfügbarkeit ungeprüft". "note" nur ändern, wenn sich Quelle oder Stand ändern, und ehrlich.

## 5. data/bewerten.json erweitern (Reiter "Bewerten")
Das ist Maiks Liste zum schnellen Bewerten, damit du seinen Geschmack kennenlernst. Ergänze pro Woche 10 bis 15 bekannte, beliebte Serien, die er wahrscheinlich schon gesehen hat (Sci-Fi, Fantasy, Krimi, Thriller, Drama, Historie, auch ältere und nicht bei seinen Abos; keine Animation/Comic). Eintrag: {id (kleinbuchstaben-mit-bindestrichen), title, year, genre, seasons: 0, meta: "<Jahr>"}. Keine Duplikate zu shows.json, alltime.json, bewerten.json, profile.json. Verfügbarkeit nicht prüfen. Ändere "note" nicht.

Wichtig: Maik hat die bekannten Serien in bewerten.json bereits bewertet, die er gesehen hat. Alle dort nicht bewerteten Einträge hat er NICHT gesehen. Einträge mit status "unseen" in profile.json kennt er, hat sie aber nicht gesehen (Knopf "Nicht gesehen"); sie sind gute Kandidaten für Tipps und gehören nicht in seine Liste der gesehenen Serien. Das sind Kandidaten für Tipps. Prüfe wöchentlich für 5 bis 8 davon, die zu seinen Bewertungen passen (viele 5-Sterne: Game of Thrones, Lost, Prison Break, House of Cards, Das Boot, Babylon Berlin, The Mandalorian, Yellowstone, The Expanse, Designated Survivor; wenig: The Man in the High Castle 2 Sterne, Squid Game 3), ob sie bei seinen vier Abos in Deutschland laufen. Wenn ja, nimm sie mit Anbieter in "tipp" in shows.json auf (und entferne bei Einträgen in bewerten.json das Feld pick, wenn du sie in shows.json übernommen hast). Einträge mit "pick": true sind schon als "Passt zu dir" markiert, aber ohne geprüften Anbieter.

## 6. Prüfen und hochladen
Beide JSON-Dateien müssen parsen (python3 -m json.tool). Dann git add, commit ("Wochenausgabe KW xx"), git pull --rebase origin main, git push origin main. GitHub Pages baut danach selbst.

## Abschluss
2 bis 3 Sätze auf Deutsch: die zwei besten Tipps der Woche mit Anbieter, ob es neue Staffeln seiner laufenden oder gesehenen Serien gibt, und der Link https://mbclaude.github.io/serien-tracker/. Wenn das Hochladen scheiterte, sage das deutlich.


## Trefferquote (Pflicht)
Pflege `data/match.json`: für jede Serie, die in shows.json (tipp/woche/soon), alltime.json oder als pick in bewerten.json vorkommt und nicht bewertet/gesperrt ist, ein Eintrag `{"s": Zahl 0-10 mit einer Nachkommastelle, "why": kurzer deutscher Satz}`. Der Satz nennt nur echte Bewertungen aus profile.json (z. B. "wie The Expanse (5★)"), keine erfundenen. Skala: Comic/Animation maximal 4, Serien ohne Vergleichbares um 6, starke Übereinstimmung mit mehreren 5★-Serien 8 bis 9. Bereits bewertete Serien kannst du entfernen.

Hinweis: Einträge in profile.json mit `nofollow: 1` sollen keine Meldungen zu neuen Staffeln bekommen. Sie sind trotzdem gesehen.

Hinweis: `follow: 1` heißt, er möchte bei dieser laufenden Serie über neue Staffeln informiert werden. Ohne `follow` keine Staffel-Meldungen zu laufenden Serien.
