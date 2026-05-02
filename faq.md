# FAQ

Haeufige Fragen zur Anwendung der Transferarchitektur.

## Konzept

### Worin unterscheidet sich das Konzept vom Kirkpatrick-Modell?

Drei Punkte:

1. **Zwei zusaetzliche Mess-Ebenen:** Hindernisse (warum findet Verhalten nicht statt) und Stabilitaet (bleibt es ueber Zeit). Kirkpatrick deckt das nicht ab.
2. **Acht Phasen statt vier Ebenen:** das Konzept ist ein Zeit-Modell, nicht ein Bewertungs-Modell. Es sagt, was zu welchem Zeitpunkt passieren soll.
3. **Rollenmodell:** Fuehrungskraft und Peer sind systematische Rollen mit konkreten Skripten — nicht „Stakeholder" als abstrakte Kategorie.

### Ist das nicht zu aufwaendig fuer kleine Trainings?

Ja, fuer ein Eintages-Training ohne Transfer-Anspruch waere es Overkill. Die Architektur ist fuer Programme mit ≥2 Modulen und ≥4 Wochen Begleitungs-Anspruch designed.

Fuer einzelne Workshops reichen die Pflichtbausteine:
1. Baseline vor dem Workshop
2. Persoenlicher Ziel-KPI
3. Anwendungsexperiment nach dem Workshop
4. Ein KPI-Review nach 30 Tagen

Das ist die Minimal-Architektur.

### Kann ich das auch ohne KI-Tool umsetzen?

Ja. Die Architektur ist tool-agnostisch. Sie laesst sich umsetzen mit:
- Excel + Email-Vorlagen + Calendar-Reminder
- Notion / Airtable + Automation-Tools
- Klassischen LMS-Systemen
- KI-Agent-basierten Plattformen

KI bringt Effizienzgewinn (Mail-Personalisierung, Anomalie-Erkennung), aber sie ist nicht Voraussetzung fuer das Konzept.

## Anwendung

### Wie identifiziere ich den richtigen Praxisfall pro Teilnehmer?

Der Praxisfall sollte:
- **Konkret** sein — eine einzelne wiederkehrende Situation, nicht „verbessere meine Kommunikation"
- **In den naechsten 4 Wochen mehrfach auftreten** — sonst keine Anwendungs-Frequenz moeglich
- **Im Kontroll-Bereich des Teilnehmers liegen** — keine Faelle, die organisatorisch blockiert sind
- **Vom Trainer absegnet werden** — nicht jeder vorgeschlagene Fall taugt

Erhebung: in der Vorstart-Phase via Reflexions-Agent oder 1:1-Gespraech mit Trainer.

### Was tun, wenn eine Fuehrungskraft nicht mitmachen will?

Drei Optionen:

1. **Programm trotzdem starten**, aber Wirkungspotenzial offen kommunizieren (typischerweise -40% Wirkung ohne FK-Beteiligung)
2. **Peer-Strukturen verstaerken** — wenn FK fehlt, kann Peer-Verbindlichkeit kompensieren (nicht voll, aber teilweise)
3. **Programm verschieben** — wenn FK-Beteiligung wirklich Voraussetzung war (z.B. bei Fuehrungs-Trainings)

Option 1 ist am haeufigsten. Wichtig: die Erwartung an den Auftraggeber konkretisieren, nicht nur „wir versuchen es".

### Wie lange dauert ein vollstaendiger Programm-Lauf?

Standard: 104 Tage = 14 Tage Pre + Modul + Inter-Modul + Modul + 90 Tage Post.

Variationen:
- Bei einem einzigen Modul: Pre 14 Tage + Post 90 Tage = 104 Tage
- Bei drei Modulen: Pre 14 + 2x Inter-Modul (je 28 Tage) + Post 90 = ~160 Tage
- Bei sehr kurzen Workshops mit langem Post: Pre 7 + Workshop + Post 60 = 70 Tage

Die 90-Tage-Post-Phase ist nicht-verhandelbar fuer echten Transfer-Nachweis — kuerzere Post-Phasen liefern keine Stabilitaets-Daten.

### Was ist die kleinste sinnvolle Gruppengroesse?

3 Personen — darunter funktionieren Peer-Mechanismen nicht.

Optimum: 6-12 Personen. Bei groesseren Gruppen wird Trainer-Cockpit-Aufwand spuerbar; bei mehr als 16 Personen pro Programm ist die Trainer-im-Loop-Logik in der Praxis nicht mehr sauber haltbar (zu viele Alerts, zu wenig Tiefe pro Person).

## Daten und Datenschutz

### Wer sieht welche Daten?

| Datentyp | Teilnehmer | Trainer | Fuehrungskraft | Auftraggeber |
|---|---|---|---|---|
| Eigene Antworten | ja | ja | nein | nein |
| Aggregierte KPI-Daten | nur eigene | ja | ja (eigenes Team) | ja (anonymisiert) |
| Freitext-Reflexionen | ja | ja (mit Consent) | nein | nein |
| Krisen-Signale | ja | ja (Sofort-Alert) | nein | nein |
| Reifegrad-Verlauf | ja | ja | nein | aggregiert ja |

**Grundprinzip:** Auftraggeber sehen aggregierte Berichte. Teilnehmer-Antworten bleiben individuell vertraulich, ausser bei expliziter Freigabe pro Datentyp.

### Was passiert mit den Daten nach Programm-Ende?

Drei Optionen, vom Auftraggeber zu waehlen:
1. **Vollstaendige Loeschung** nach 6 Monaten (DSGVO-Standard)
2. **Anonymisierte Aggregation** fuer Programm-Verbesserung, individuelle Daten geloescht
3. **Aufbewahrung mit Teilnehmer-Consent** fuer Folge-Programme oder Langzeit-Studien

Default: Option 1, ausser anders vereinbart.

### Reicht ein Standard-Auftragsverarbeitungs-Vertrag (AVV)?

Nein, nicht ohne Anpassung. Pruef-Punkte:
- KI-Verarbeitung muss explizit aufgefuehrt sein (Anthropic, OpenAI als Sub-Auftragsverarbeiter)
- Standard Contractual Clauses (SCC) fuer USA-Datentransfer
- Loeschpflichten und Aufbewahrungsfristen explizit

Empfehlung: AVV-Mustervorlage durch Anwalt fuer KI-Kontext anpassen lassen. Einmalaufwand, dann wiederverwendbar.

## Wirkungsnachweis

### Wie zeige ich Auftraggebern, dass das Programm gewirkt hat?

Drei-Sichten-Bericht:

1. **Zahlen-Vergleich**: Baseline vs. Schluss auf KPI-Ebene 1 (Anwendung) und Ebene 4 (Wirkung) — wenn Ebene-4-Daten verfuegbar
2. **Verlaufskurven**: Anwendungs-Frequenz und Reifegrad ueber Zeit, aggregiert auf Gruppen-Ebene
3. **Qualitatives**: Top-Quotes aus freien Reflexionen (mit Consent), 3-5 anonymisierte Fall-Beispiele

Vermeiden: reine Selbst-Bewertung als Wirkungsnachweis. Auftraggeber durchschauen das.

### Was ist ein realistischer Wirkungs-Effekt?

Aus Studien und Erfahrung:
- **30-50% Anwendungs-Quote** in Wo 4-8 nach Programm — gut
- **15-30% messbare KPI-Verbesserung** auf Ebene 4 — gut bis sehr gut
- **40-60% Stabilitaet** nach 90 Tagen — gut
- **Reifegrad-Aufstieg von 1-2 auf 3-4 bei der Mehrheit** — Programm-Standard

Hoehere Werte (>70% Anwendung, >40% Wirkung) sind in der Praxis selten und sollten Anlass zu Skepsis sein — meistens entweder Selbstbewertungs-Verzerrung oder zu kleine, hochmotivierte Pilotgruppe.

### Was ist ein realistisches Drop-out-Risiko?

10-25% ueber 90 Tage ist normal. Hoeher heisst meist:
- Fuehrungskraft-Beteiligung fehlt (-40% Wirkung, +Drop-out)
- Aufgaben zu gross (Ueberforderung)
- KPIs unpassend (Teilnehmer sieht keinen Sinn)

Niedriger als 10% ist auch verdaechtig — meist Selbstselektions-Effekt durch sehr motivierte Gruppe.

## Wirtschaftliches

### Was kostet die Umsetzung mit Plattform vs. ohne?

Ohne Plattform (manuell mit Excel + Email):
- Setup pro Programm: 8-12 Stunden
- Laufende Begleitung pro Person und Woche: 30-45 Min Trainer-Zeit
- Bei 12 Teilnehmern, 12 Wochen: ca. 80-110 Stunden ueber die gesamte Laufzeit

Mit Plattform (KI-gestuetzt):
- Setup pro Programm: 3-5 Stunden (Konfigurator-Wizard)
- Laufende Begleitung pro Person und Woche: 5-10 Min Trainer-Zeit
- Bei 12 Teilnehmern, 12 Wochen: ca. 25-40 Stunden gesamt

Plattform-Kosten extra: typisch 25-100 EUR/Monat fuer SaaS-Loesungen, oder Eigenentwicklung.

### Wann lohnt sich Plattform vs. manuell?

Faustregel: ab dem dritten parallelen Programm pro Trainer:in. Darunter ueberwiegt der Setup-Aufwand der Plattform die Zeitersparnis.

### Kann ich das auch als Solo-Trainer:in betreiben?

Ja, aber mit Einschraenkungen:
- Maximum 2 parallele Programme (Cockpit-Belastung)
- Maximum 8-10 Teilnehmer pro Programm
- Wirkungs-Berichte (Ebene 4) brauchen Auftraggeber-Daten — nicht selbst herstellbar
