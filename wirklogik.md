# Wirklogik — die fuenf Mess-Ebenen

Detaillierte Erklaerung der KPI-Architektur. Was jede Ebene misst, mit welchen Methoden, in welcher Frequenz.

## Warum fuenf Ebenen statt drei

Klassische Trainings-Bewertung (z.B. Kirkpatrick) arbeitet meist mit vier Ebenen:
1. Reaktion (Zufriedenheit)
2. Lernen (Wissen)
3. Verhalten (Anwendung)
4. Ergebnis (Wirkung)

Das Modell ist 60 Jahre alt und hat zwei systematische Luecken:

- **Es misst nicht, WARUM Verhalten nicht stattfindet** — nur DASS es nicht stattfindet
- **Es unterscheidet nicht zwischen kurzfristiger Demonstration und dauerhafter Stabilitaet**

Das fuenfstufige Modell schliesst beide Luecken durch zwei zusaetzliche Ebenen: **Hindernisse** und **Stabilitaet**.

## Ebene 1 — Anwendung (Application)

**Leitfrage:** Wird das neue Verhalten genutzt?

**Methode:** Frequenz-Tracking. Pro Woche eine Frage:
> Wie oft hast du diese Woche [Verhalten X] gemacht?
> ☐ 0 ☐ 1-2 ☐ 3-5 ☐ 6-10 ☐ mehr als 10

**Erhebungs-Punkte:** woechentlich in Phase Post (12 Datenpunkte)

**Auswertung:** Verlaufskurve pro Person. Plateau bei 0 = kein Transfer. Steigender Verlauf = Transfer findet statt. Fallende Kurve nach Wochen 3-4 = Stabilitaets-Problem (siehe Ebene 5).

**Anti-Pattern:** Anwendung allein zaehlen, ohne Qualitaets-Pruefung. „Hat 10x gemacht" sagt nichts ueber Wirkung — siehe Ebene 4.

## Ebene 2 — Qualitaet (Quality)

**Leitfrage:** Wird es gut genug angewendet?

**Methode:** Mehrere parallel:
- **Selbstbewertung** (Likert 1-10): „Wie sicher fuehlst du dich bei [Verhalten X]?"
- **Peer-Feedback** (qualitativ + Skala): Wenn Peer-Pairing aktiv, einmal alle 2 Wochen
- **Fuehrungskraft-Bewertung** (qualitativ + Skala): einmal alle 4 Wochen, optional
- **Checkliste** (objektiv, wenn moeglich): Pro Anwendung: 5-7 Qualitaets-Kriterien abhaken

**Erhebungs-Punkte:** 5 Messpunkte minimum (Baseline + Wo 3, 6, 9, 12)

**Auswertung:** Selbstwahrnehmung versus Fremdwahrnehmung als Differenz-Visualisierung. Diskrepanzen sind oft die wichtigsten Daten — sie zeigen Selbstueberschaetzung oder Selbstunterschaetzung.

**Anti-Pattern:** Nur Selbstbewertung verwenden. Sie ist zwar billig und einfach, aber stark biased. Mindestens eine externe Quelle (Peer oder FK) ist Pflicht.

## Ebene 3 — Hindernisse (Obstacle) — NEU

**Leitfrage:** Was blockiert die Umsetzung?

**Methode:** Bei jeder Pulse-Survey eine Multiple-Choice-Frage mit Freitext-Option:
> Was hat dich diese Woche am Anwenden gehindert?
> ☐ Zeitdruck
> ☐ Unsicherheit
> ☐ Fehlende Prioritaet
> ☐ Systemlogik (Tools, Prozesse erlauben es nicht)
> ☐ Kundenreaktion (Pushback)
> ☐ Konflikt mit Fuehrungskraft
> ☐ Ich habe nichts behindert
> ☐ Anderes (Freitext)

**Erhebungs-Punkte:** woechentlich

**Auswertung:** 
- Auf Personen-Ebene: zeigt der Person selbst, wo wiederkehrende Blockaden liegen
- Auf Gruppen-Ebene: identifiziert systemische Hindernisse (z.B. „6 von 12 nennen 'Systemlogik'" → Hinweis an Auftraggeber)

**Warum diese Ebene fehlt im klassischen Modell:** weil Kirkpatrick-Stil nur den Output misst (Verhalten ja/nein), nicht den Kontext. Aber wenn Verhalten nicht stattfindet, ist die Frage „warum nicht?" diagnostisch entscheidend.

**Anti-Pattern:** Ueberbewerten der Selbst-Diagnose. Eine Person, die immer „Zeitdruck" nennt, hat moeglicherweise eher ein Prioritaetenproblem oder ein Sicherheitsproblem. Pattern in Hindernissen erkennen, nicht einzelne Antworten 1:1 nehmen.

## Ebene 4 — Wirkung (Impact)

**Leitfrage:** Veraendert sich ein Ergebnis?

**Methode:** Externe Datenpunkte. KPI-spezifisch:
- Sales-Training: Abschlussquote, Pipeline-Volumen, Cycle-Time
- Fuehrungs-Training: Eskalationsrate, Mitarbeiter-Zufriedenheit (Pulse), Fluktuation
- Service-Training: Kundenzufriedenheit (NPS), Wiederkaufrate, Eskalations-Anteil
- Resilienz-Training: Krankheitstage, Engagement-Score, freiwillige Kuendigungen

**Erhebungs-Punkte:** Baseline (Pre) + Schluss (Wo 11) — minimum. Wenn Daten verfuegbar: monatliche Trend-Daten.

**Wer erhebt:** Externe Quelle, nicht der Teilnehmer selbst. Idealerweise Fuehrungskraft, HR-System, CRM-System. Macht externe Stakeholder-Beteiligung notwendig — das ist aufwaendig, aber alternativlos fuer echten Wirkungsnachweis.

**Auswertung:** Vergleich Baseline vs. Schluss. Trend-Visualisierung wenn verfuegbar.

**Anti-Pattern:** Eine schwer-messbare KPI nehmen, weil sie politisch attraktiv klingt. Lieber eine eindeutige KPI mit weniger Glamour als eine vielversprechende KPI ohne Mess-Möglichkeit.

## Ebene 5 — Stabilitaet (Stability) — NEU

**Leitfrage:** Bleibt das Verhalten bestehen?

**Methode:** Wiederholung der Anwendungs-Frequenz-Frage zu spezifischen Zeitpunkten:
- Nach 30 Tagen
- Nach 60 Tagen
- Nach 90 Tagen
- (Optional: nach 6 Monaten / 12 Monaten — fuer Langzeit-Studien)

Vergleich: Wie hoch war die Anwendungs-Frequenz in Wochen 1-4 (kurz nach Programm) vs. Wochen 9-12 (am Ende der Strecke)?

**Auswertung:** Plateau = Stabilitaet erreicht. Sinkender Verlauf = Stabilitaets-Problem. Anstieg in Wochen 9-12 = Verstetigung gelungen (das ist das Ziel).

**Warum diese Ebene fehlt im klassischen Modell:** Verhaltens-Messung in Kirkpatrick-Stil ist Snapshot-haft. Ob das gemessene Verhalten 6 Monate spaeter noch da ist, bleibt offen. Stabilitaets-Messung schliesst diese Luecke.

**Anti-Pattern:** Kurzfristige Demonstration mit dauerhafter Veraenderung verwechseln. Eine Person, die in Wochen 1-2 stark performt und dann auf Vor-Programm-Niveau zurueckfaellt, hat NICHT gelernt — sie hat motiviert reagiert. Ohne Stabilitaets-Daten merkt das Programm-Design das nicht.

## Aggregation — der Transferindex

Wenn man eine Eine-Zahl-Sicht braucht (z.B. fuer Auftraggeber-Bericht), kann ein **Transferindex** aggregiert werden:

```
Transferindex = (Anwendung_norm + Qualitaet_norm + Stabilitaet_norm + (1 - Hindernisse_norm)) × Wirkung_faktor / 4
```

Wobei:
- `_norm` = normalisierte Werte (0-1)
- `Wirkung_faktor` = 1, wenn Ebene 4 Daten gleich oder besser als Baseline; <1 bei Verschlechterung
- Hindernisse als Inverse (mehr Hindernisse = niedrigerer Index)

**Wichtig:** Der Transferindex ist eine Hilfsgroesse fuer Visualisierung und Vergleich. Er ersetzt nicht die Einzel-Ebenen-Daten. Auftraggeber sollten beides sehen: den Index UND die Ebenen-Profile.

**Anti-Pattern:** Den Transferindex als Single-Truth verkaufen. Er ist eine grobe Naeherung. Ohne Ebenen-Detail erlaubt er keine sinnvollen Interventionen.

## Welche Ebenen wann ausreichen

Nicht jedes Programm braucht alle fuenf Ebenen. Faustregeln:

| Programm-Typ | Pflicht-Ebenen | Optional |
|---|---|---|
| Kurz-Training (1 Tag, kein Transfer) | 1, 2 | 3 |
| Standard-Programm (12 Wochen) | 1, 2, 3, 5 | 4 |
| Premium-Programm mit Wirkungsnachweis | 1, 2, 3, 4, 5 | – |
| Forschungs-/Pilotprojekt | alle 5 + qualitative Interviews | – |
| Compliance-Pflichttraining | 1 (Anwendung), nichts weiter sinnvoll | 2 |

Ebene 4 (Wirkung) ist die teuerste — sie erfordert externe Daten-Anbindung. Wenn Auftraggeber das nicht ermoeglicht, ist es konsistenter, sie wegzulassen, als sie schwach zu erheben.
