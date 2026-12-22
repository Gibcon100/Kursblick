# Kursblick

Persönliches Charting-Terminal als Ersatz für TradingView.

- Kerzencharts von 15 Minuten bis Monat, Tickersuche
- Layout-Vorlagen: Indikatoren, Einstellungen und Zeitrahmen unter einem Namen speichern und mit einem Klick wechseln ("Mein Standard (30m)" ist vorinstalliert)
- Mehrere Watchlists mit Abschnitten, Kurs und Tagesänderung; Import aus TradingView (.txt-Export) und aus IBKR-Watchlists, Export zurück ins TradingView-Format
- Echte Indizes (NDX, SPX, Dow, RUT, VIX) und fortlaufende Futures (NQ1!, ES1!, CL1!, GC1!, SI1! …) über Interactive Brokers, mit automatischem Kontraktwechsel
- Klassische Indikatoren: SMA, EMA, VWAP, Volumen, RSI, MACD, Stochastik, SuperTrend, Ichimoku, Keltner, Donchian, ATR, ADX/DMI, OBV
- Eigene Indikatoren, nachgebaut aus TradingView:
  - CM_Ult_MacD_MTF (ChrisMoody)
  - SQZMOM_LB – Squeeze Momentum (LazyBear)
  - CM_Ultimate_MA_MTF_V2 (ChrisMoody)
  - Bollinger Bänder mit Füllung
- Zeichenwerkzeuge: horizontale Linie, Trendlinie, Fibonacci-Retracement, Rechteck, Text, Rückgängig
- Preisalarme: Preis im Chart anklicken; Hinweis mit Ton, solange die Seite offen ist
- Chart aktualisiert sich jede Minute
- Firmen-Panel mit Profil, Bewertung und Fundamentaldaten

## Daten

Kurse und Firmendaten kommen über den Twelve-Data-Connector von claude.ai. Die Seite läuft als claude.ai-Artifact und fragt die Daten mit dem Konto des Betrachters ab, es liegt kein API-Schlüssel im Code. Ohne Connector zeigt sie Beispieldaten.

Twelve Data kennt keine echten Indizes (dafür ETFs wie QQQ, SPY, IWM, VIXY); WTI-Öl gibt es erst ab dem Grow-Tarif. Deshalb kommen Indizes, Futures und die Kurse in der Watchlist über den Interactive-Brokers-Connector (ohne Echtzeit-Abo 10 bis 15 Minuten verzögert). Watchlists, Zeichnungen und Alarme liegen im Browser (localStorage).

## Technik

Eine einzelne Datei: `index.html`. Charts mit [TradingView Lightweight Charts](https://github.com/tradingview/lightweight-charts) 4.2.0 (Apache-2.0); das TradingView-Logo im Chart ist die von der Lizenz verlangte Namensnennung.
- Mehrfach-Charts: oben rechts im Chart-Kopf 1, 2 oder 4 Charts wählen. Neben dem Hauptchart (mit allen Indikatoren) erscheinen 1 bzw. 3 kompakte Charts, jeweils mit eigenem Wert (aus der aktuellen Watchlist) und eigenem Zeitrahmen. Der Pfeil lädt den Wert in den Hauptchart. Die Auswahl bleibt im Browser gespeichert.
- Messen: Werkzeug „Messen“ in der Zeichenleiste. Start- und Endpunkt anklicken, es erscheinen Kursänderung, Prozent, Anzahl Kerzen und Dauer.
- Parallelkanal: Werkzeug „Kanal“. Zwei Klicks setzen die Grundlinie, der dritte Klick die Kanalbreite; Mittellinie gestrichelt.
- Crosshair-Sync: bei 2 oder 4 Ansichten erscheint der Fadenkreuz-Zeitpunkt in allen Charts gleichzeitig.
- Preisskala: Schalter über dem Chart wechselt Lin → Log → % (wird gemerkt).
- Tastenkürzel: Alt+H/T/F/R/C/M/X/A wählt das Zeichenwerkzeug (Linie, Trend, Fib, Box, Kanal, Messen, Text, Alarm), Esc zurück zum Zeiger.
- Strahl: Werkzeug „Strahl“ (Alt+S). Zwei Klicks, die Linie läuft nach rechts weiter.
- Strg/Cmd+Z nimmt die letzte Zeichnung zurück (wie der ↶-Knopf).
- Zeitrahmen per Taste: 1 bis 7 wählt 15m, 30m, 1h, 4h, 1T, 1W, 1M (nicht in Eingabefeldern).
- Vergleich: Button „Vergleich“ im Chart-Kopf legt einen zweiten Wert aus deinen Watchlists als orange Linie über den Chart. Er ist am Anfang der sichtbaren Ansicht auf den Kurs des Hauptcharts normiert, die Auswahl bleibt gespeichert.
- Volumenprofil: Button „Profil“ im Chart-Kopf zeigt am rechten Rand, auf welchen Preisen im sichtbaren Bereich am meisten gehandelt wurde, inklusive POC (Preis mit dem höchsten Volumen). Passt sich beim Zoomen und Verschieben an.
- FMP-Connector (Financial Modeling Prep): Quartalszahlen im Firmenpanel (nächster Termin, erwartetes EPS, letzte Überraschung) und im ⋯-Menü der Watchlist „Earnings der Liste (14 Tage)…“. Für Indizes (S&P 500, Dow, Russell 2000, VIX) springt FMP ein, wenn IBKR keine Daten liefert (Tagesschlusskurse). NDX und DAX gibt der aktuelle FMP-Tarif nicht her.
- Earnings-Marker im Chart: Bei US-Aktien setzt FMP einen Punkt „E“ über die Kerze jedes gemeldeten Quartals (grün = EPS über Erwartung, rot = darunter).
- Dividenden-Marker: Bei US-Aktien steht unter der Kerze des Ex-Dividenden-Tages ein blauer Punkt „D“ (FMP).
- Split-Marker: Aktiensplits erscheinen als oranges Quadrat „S 4:1“ über der Kerze (FMP).
- ICE-Futures: Kakao (CC1!), Kaffee (KC1!) und Nikkei-225-Future in USD (NKD1!) als IBKR-Presets; TradingView-Import (ICEUS:CC1!, CME:NKD1!) und Export werden zugeordnet.
- Rohstoff-Futures: Kupfer (HG1!), Zucker (SB1!), Baumwolle (CT1!), Mais/Soja/Weizen (ZC1!, ZS1!, ZW1!) als IBKR-Presets (Frontmonat).
- Zacks: Zacks Rank, Empfehlung, Kursziel und Style-Scores im Info-Panel für US-Aktien (Zacks-Connector).
