# Französisch-Dobble

Ein Dobble-Spiel für die 5. und 6. Klasse zum Üben von französischem Wortschatz. Es besteht aus einer einzigen HTML-Datei (`index.html`), läuft im Browser auf iPad und Laptop und braucht weder Login noch Server. Es speichert keine Daten.

**Lernziel:** Die Kinder sehen auf den Karten Bilder. Sie suchen das Bild, das auf zwei Karten gleich ist, und sagen das Wort so schnell wie möglich auf Französisch.

Online-Version: https://claude.ai/artifact/21TCGZV1xoGYxmEwjNCarM

---

## Ablauf im Unterricht

1. Die Lehrperson öffnet die App und gibt die Wortliste ein (siehe unten).
2. Sie drückt **«Spiel starten»**. Es erscheint ein grosser QR-Code mit einem 4-stelligen Spiel-Code, ideal zum Projizieren.
3. Die Kinder scannen den QR-Code mit der Kamera des iPads. Das Spiel öffnet sich direkt mit dieser Wortliste, ohne Anmeldung.
4. Die Kinder wählen **«Zu zweit»** oder **«Allein»**, und das Spiel beginnt.
5. Der Spiel-Code dient zur Kontrolle: Steht auf dem iPad dieselbe Zahl wie an der Wandtafel, haben alle die richtige Liste.

Mit «Auf diesem Gerät spielen» kann man auch direkt am Gerät der Lehrperson spielen.

---

## Wörter einstellen

- Pro Zeile ein **deutsches Wort** eingeben (Komma oder Strichpunkt als Trennung geht auch).
- Die App sucht für jedes Wort selbst ein farbiges Bild (Emoji). Das eingebaute Wörterbuch umfasst rund 700 Wörter aus typischen Themen: Tiere, Essen, Schule, Kleider, Körper, Haus, Stadt, Verkehr, Wetter, Natur, Sport, Freizeit, Farben, Zahlen und Gefühle.
- Wörter **ohne gefundenes Bild** sind orange markiert. Sie erscheinen auf der Karte als farbiger Text.
- **Eigenes Bild festlegen:** `Hund = 🐶` (Wort, Gleichheitszeichen, Emoji).
- Wenn zwei Wörter dasselbe Bild bekämen, erhält nur das erste das Bild, damit es keine Verwechslungen gibt.
- Eine neue Wortliste kann jederzeit ins Textfeld kopiert werden. QR-Code und Spiel-Code passen sich automatisch an.

### Wie viele Wörter?

Damit Dobble funktioniert (jede Karte hat mit jeder anderen **genau ein** gemeinsames Bild), braucht es bestimmte Wortzahlen:

| Wörter | Bilder pro Karte | Karten | Karten pro Kind (zu zweit) |
|---:|---:|---:|---:|
| 7 | 3 | 7 | 3 |
| 13 | 4 | 13 | 6 |
| 21 | 5 | 21 | 10 |
| 31 | 6 | 31 | 15 |
| 57 | 8 | 57 | 28 |

Die App wählt automatisch die grösste Stufe, die mit der Liste möglich ist. Überzählige Wörter fallen pro Spiel zufällig weg, wobei Wörter mit Bild Vorrang haben. Es braucht mindestens 7 Wörter.

---

## Spielregeln

### Zu zweit
- Die Kinder sitzen nebeneinander vor einem iPad. Links spielt **Blau**, rechts **Orange**, in der Mitte liegt eine offene Karte.
- Jedes Kind sieht die oberste Karte seines Stapels. Die Karten werden gleichmässig verteilt.
- Wer das gemeinsame Bild mit der Mitte zuerst auf Französisch sagt, drückt **«Ich war zuerst»**.
- Dann wandert die Karte dieses Kindes in die Mitte. Die Karte des anderen Kindes geht unter dessen Stapel, und zwei neue Karten werden aufgedeckt.
- Wer zuerst keine Karten mehr hat, gewinnt. Diese Seite leuchtet grün mit «Gewonnen!».
- Es gibt keine Sperre und keine Strafe. Die Kinder regeln Streitfälle selbst.

### Allein
- Eine Stoppuhr läuft. Das Kind tippt auf seiner Karte auf das Bild, das auch in der Mitte liegt (und sagt das Wort dabei auf Französisch).
- Ein falscher Tipp kostet 2 Sekunden.
- Am Ende erscheint die Zeit. Die **Bestzeit** bleibt erhalten, solange die Seite offen ist, damit das Kind sich selbst übertreffen kann. Beim Schliessen wird sie gelöscht.

---

## Hosting: die App für die iPads erreichbar machen

Der QR-Code führt zu einer Webadresse, an die die Wortliste angehängt wird (`…#dobble-…`). Diese Adresse muss für die iPads **ohne Anmeldung** erreichbar sein. Es gibt zwei Wege:

### A) Claude-Link (aktuell eingerichtet)
Die Online-Version ist öffentlich geteilt («Share» → «Anyone with the link»). Der QR-Code zeigt bereits auf diese Adresse. Am besten einmal mit einem iPad testen, auf dem niemand bei Claude angemeldet ist.

### B) GitHub Pages (kostenlos, unabhängig von Claude)
1. Auf GitHub ein neues, **öffentliches** Repository anlegen, zum Beispiel `franzoesisch-dobble`.
2. `index.html` und `README.md` hochladen («Add file» → «Upload files» → «Commit changes»).
3. Unter **Settings → Pages** bei «Source» die Option «Deploy from a branch» wählen, Branch `main` und Ordner `/ (root)`, dann «Save».
4. Nach ein bis zwei Minuten ist die App erreichbar unter `https://BENUTZERNAME.github.io/franzoesisch-dobble/`.
5. Diese Adresse öffnen: Die App übernimmt sie automatisch für den QR-Code. Die Kinder scannen dann den QR-Code und landen auf GitHub Pages, ganz ohne Anmeldung.

### C) Andere Webseite
1. Die Datei `index.html` auf eine beliebige Webseite hochladen, zum Beispiel die Schul-Webseite, ein Lernportal oder GitHub Pages. Es genügt diese eine Datei.
2. Die Seite im Browser öffnen. Läuft sie dort direkt (nicht in einem Rahmen), übernimmt die App ihre eigene Adresse automatisch.
3. Sonst die Adresse unter **«Adresse der App für den QR-Code»** (aufklappbar bei «Wörter mit Bild») eintragen.

Die Datei `index.html` lässt sich auch lokal per Doppelklick öffnen, zum Beispiel zum Ausprobieren auf dem Laptop. Der QR-Code funktioniert aber nur mit einer Webadresse.

---

## Technisches

- Eine einzige HTML-Datei mit HTML, CSS und JavaScript, ohne externe Bibliotheken, Schriften oder Bilder.
- **Keine Datenübertragung:** Die Wortliste steckt im Teil hinter dem `#` der Adresse. Dieser Teil wird nicht an den Server geschickt.
- **Keine Speicherung:** kein localStorage, keine Cookies, keine Namen.
- Den QR-Code erzeugt die App selbst (eigener Generator im Code).
- Die Karten basieren auf einer endlichen projektiven Ebene der Ordnung 2, 3, 4, 5 oder 7. Dadurch teilt jede Karte mit jeder anderen genau ein Bild.
- Funktioniert im Hoch- und Querformat sowie im hellen und dunklen Modus.

### Anpassen
- **Weitere Bilder ins Wörterbuch:** Im Code den Block `DICT_SRC` erweitern (Format `wort🐶`, kleingeschrieben, durch Leerzeichen getrennt).
- **Beispielliste beim Öffnen:** Konstante `SAMPLE` ändern.
- **Standard-Adresse für den QR-Code:** Konstante `APP_URL` ändern.
