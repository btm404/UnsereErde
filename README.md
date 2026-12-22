# Unsere Erde

Flaggen sehen, Länder auf der Weltkarte finden – heute mit allen 197 Ländern, damals mit den großen Reichen von Ägypten bis zu den Inka. Ein einzelnes HTML-Dokument, ohne Server, ohne Tracking, ohne Werbung, ohne Popups, ohne externe Abhängigkeiten.

**Live:** https://www.btm404.de/UnsereErde/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Heute: Flaggen** | Flagge sehen, Land auf der Karte antippen, Steckbrief lesen |
| **Heute: Hauptstädte** | Hauptstadt lesen, Land finden |
| **Heute: Reise** | Über Nachbarländer ans Ziel, zum Beispiel von Deutschland nach Griechenland |
| **Damals** | 59 Aufgaben zu alten Reichen, neun Karten von 1250 v. Chr. bis 1520, im Stil einer alten Landkarte |
| **Auswahl** | Ganze Welt oder ein Erdteil, ein Zeitpunkt oder alle, „Leicht“, „Schwer“ oder frei erkunden |
| **Chef kommt!** | Der rote Knopf zeigt sofort eine Tabelle. „Zurück“ oder Esc führt zurück. |

---

## Bedienung

Land antippen. Mit zwei Fingern oder den Knöpfen zoomen, mit einem Finger verschieben. An der Tastatur: Karte ansteuern, Pfeiltasten verschieben, + und – zoomen, Enter wählt die Mitte.
Das Spiel läuft ausschließlich im Browser; es wird nichts gespeichert und nichts übertragen.

---

## Annahmen & Grenzen

- Punkte: 3 beim ersten, 2 beim zweiten, 1 beim dritten Versuch. Verfehltes kommt am Ende einmal wieder, ohne Punkte. Reise: 3 Punkte für den kürzesten Weg ohne Fehler, 2 bei höchstens zwei Umwegen oder Fehlern, sonst 1.
- Länder: 193 Mitglieder der Vereinten Nationen, dazu Vatikanstadt und Palästina (Beobachter) sowie Kosovo und Taiwan, deren Anerkennung umstritten ist. Die Krim ist der Ukraine zugeordnet, die Westsahara keinem Staat. Auswahl und Grenzen sind keine politische Aussage.
- Reise: Es zählen Grenzen an Land. Ferne Gebiete wie Französisch-Guayana, Ceuta und Gibraltar zählen nicht.
- Alte Reiche: Die Gebiete sind selbst gezeichnet und zeigen die ungefähre Ausdehnung. Größen sind an dieser Karte gemessen, Einwohnerzahlen sind Schätzungen. Küsten und Flüsse sind die von heute.
- Zeichen der Reiche: Symbole aus Münzen, Bauten und Bannern, neu gezeichnet. Nationalflaggen gab es damals nicht.
- Zufallsquelle: `crypto.getRandomValues` mit Verwerfungsverfahren.
- Bewusst ohne Bestwerte. Der Punktestand gilt nur, solange die Seite offen ist.
- Ohne Sicht auf die Karte ist das Spiel nicht spielbar.

---

## Datenquellen (fest eingebaut, kein Abruf)

- Karte: Natural Earth, gemeinfrei, vereinfacht.
- Einwohner 2025: Weltbank, World Development Indicators, Population total, CC BY 4.0, gerundet. Taiwan und Vatikanstadt: The World Factbook.
- Flächen und Gründungsdaten: The World Factbook, Stand September 2026, gerundet; Texte eigene.
- Flaggen: country-flag-icons, MIT-Lizenz, Farben teils angepasst, siehe [FLAGGEN-LIZENZ.txt](FLAGGEN-LIZENZ.txt).

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Karte auf einer Zeichenfläche (Canvas); vollständig offline lauffähig.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar).
- `index.html` ist minifiziert.

---

## Schriften

Barlow Condensed – © 2017 The Barlow Project Authors, Cinzel – © 2020 The Cinzel Project Authors, Cormorant Garamond – © 2015 The Cormorant Project Authors, SIL Open Font License 1.1.
Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten – auch an Logo, Favicon, Grafiken, Texten und Gestaltung sowie an den Zeichen „btm404“ und „tangomike“; jede Verwendung, auch auszugsweise oder zum Training von Software, nur mit schriftlicher Genehmigung. Siehe [LICENSE](LICENSE).
Privates, nicht kommerzielles Angebot. Kontakt, Lob und Tadel: operator@btm404.de
[Übersicht & Datenschutz](https://www.btm404.de/)
