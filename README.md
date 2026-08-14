# Welche Engine läuft in deinem Browser?

Eine einzelne HTML-Datei, die dir zeigt, welche Browser-Engine gerade deine Seiten
zeichnet – und warum es fast egal ist, welches Logo auf deinem Browser steht.

**[→ Direkt im Browser öffnen](LINK_EINFÜGEN)** · Begleitseite zum Video *[VIDEOTITEL](LINK_EINFÜGEN)*
auf [Programmieren lernen](https://www.youtube.com/@ProgrammierenLernen).

---

## Worum es geht

Es gibt hunderte Browser, aber nur drei Engines. Die Engine ist der Teil, der aus dem
Code einer Website ein Bild auf deinem Schirm macht. Alles andere – Tabs, Lesezeichen,
Einstellungen, Sync – ist Karosserie um diesen einen Motor.

| Engine | Von | Browser |
|---|---|---|
| **Blink** | Google (Teil von Chromium) | Chrome, Edge, Opera, Brave, Vivaldi, Samsung Internet |
| **Gecko** | Mozilla | Firefox, LibreWolf, Mullvad Browser, Tor Browser |
| **WebKit** | Apple | Safari – und auf dem iPhone praktisch jeder Browser |

Diese Seite macht das sichtbar, statt es nur zu behaupten.

## Ausprobieren

Zwei Wege:

1. **Im Browser öffnen** über den Link oben. Nichts installieren, nichts herunterladen.
2. **Lokal:** `engine-demo.html` herunterladen und doppelklicken. Kein Server nötig,
   keine Abhängigkeiten, kein Build.

Der eigentliche Spaß entsteht beim Vergleichen: Öffne die Seite nacheinander in
Chrome, Edge, Brave und Opera. Vier verschiedene Markennamen, vier verschiedene Logos –
und viermal dieselbe Engine, bis hin zu identischen Bedienelementen. Dann öffne sie in
Firefox. Der Unterschied ist sofort zu sehen.

## Was die Seite anzeigt

- **Die erkannte Engine** – Blink, Gecko oder WebKit, groß und farblich abgesetzt
- **Den Markennamen, den der Browser von sich selbst behauptet** – Edge meldet
  „Microsoft Edge" und im selben Atemzug „Chromium"
- **Native Bedienelemente:** Datumsfeld, Dropdown, Schieberegler, Dateiauswahl,
  Farbwähler, Fortschrittsbalken. Die zeichnet die Engine, nicht die Website –
  deshalb sehen sie in jeder Engine anders aus
- **Den Scrollbalken** – in Chromium breit und grau, in Firefox schmaler, in Safari
  meist unsichtbar, bis du scrollst
- **Eine Fähigkeiten-Tabelle**, die zur Laufzeit über `CSS.supports()` prüft, was die
  jeweilige Engine tatsächlich unterstützt

## Grenzen der Erkennung

Ehrlichkeitshalber, weil das Thema genau davon lebt:

- **Die Erkennung liest aus, was der Browser über sich selbst preisgibt.** Wer das
  bewusst verändert, bekommt ein anderes Ergebnis. Das ist keine Messung, sondern
  eine Selbstauskunft.
- **Brave gibt absichtlich weniger über sich preis.** Der Markenname fällt dort knapper
  aus, die Engine-Erkennung bleibt korrekt.
- **Auf dem iPhone kommt immer WebKit heraus** – auch bei Chrome, auch bei Firefox.
  Das ist kein Fehler der Seite, sondern die Aussage: Apple lässt auf seinen Geräten
  bislang keine anderen Engines zu. Die EU hat das 2024 per Digital Markets Act
  untersagt, ausgeliefert hat es bis heute niemand.
- **Die Bedienelemente sind der verlässlichere Beweis** als die Textanzeige oben.
  Ein Datumsfeld lügt nicht.

## Kleingedrucktes für Entwickler

Was hier „Engine" heißt, ist genau genommen die **Rendering-Engine**: HTML parsen,
DOM aufbauen, CSS berechnen, Layout, Zeichnen. JavaScript läuft in einer eigenen
Engine daneben. Die Paarungen sind in der Praxis fest:

| Rendering | JavaScript |
|---|---|
| Blink | V8 |
| Gecko | SpiderMonkey |
| WebKit | JavaScriptCore |

Es gibt also drei Engines auf beiden Ebenen. Im Video wird das bewusst zu einem
„Motor" zusammengefasst – hier steht die genaue Version.

Zwei Fußnoten, die in den Kommentaren ohnehin kommen: **Blink ist 2013 aus WebKit
hervorgegangen**, die Codebasen haben sich seitdem getrennt entwickelt. Und mit
**Ladybird** entsteht gerade eine wirklich neue Engine von Grund auf, mit eigenem
Rendering und eigenem JavaScript – eine erste Alpha ist für 2026 angekündigt,
benutzbar ist heute noch nichts.

## Datenschutz

Die Seite lädt nichts nach, sendet nichts, speichert nichts und bindet keine fremden
Skripte ein. Alles passiert lokal in deinem Browser. Der Quelltext ist genau eine
Datei – du kannst das in zwei Minuten selbst nachlesen.

## Mitmachen

Fehler in der Erkennung gefunden, oder verhält sich dein Browser anders als erwartet?
Mach ein Issue auf, gern mit Browser, Version und Betriebssystem. Pull Requests sind
willkommen, besonders für Engines und Plattformen, die hier nicht getestet werden
konnten.

## Lizenz

LIZENZ_EINFÜGEN

---

*Gebaut für ein Video der [Developer Akademie](https://developerakademie.com).*
