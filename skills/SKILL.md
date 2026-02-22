---
name: kmu-buchhaltung
description: KMU-Buchhaltungs-Skill fuer Schweizer Kleinunternehmen. Fuehrt durch strukturierte Erfassung der Unternehmenssituation, Kontenrahmen-Zuordnung, Jahresabschluss-Analyse, MWST- und Steuer-Compliance. Erstellt Kennzahlen-Dashboard, Handlungsempfehlungen und strukturierten Export. Schweizer Kontext (OR, Kontenrahmen KMU, MWST, CHF). Triggert bei Fragen zu Buchhaltung, Kontenrahmen, MWST, Mehrwertsteuer, Bilanz, Erfolgsrechnung, Jahresabschluss, Buchungssatz, Buchfuehrung, Kontenplan, Vorsteuer, Abschreibungen, Rueckstellungen, Transitorische, Kennzahlen, Liquiditaet, Eigenkapitalquote, doppelte Buchfuehrung, KMU-Buchhaltung.
---

# KMU-Buchhaltung — Buchfuehrungs-Assistent fuer Schweizer KMU

## Overview

Dieser Skill fuehrt einen strukturierten Dialog in 5 Phasen, um KMU-Inhaber, Einzelunternehmer und Kleinunternehmer bei der Buchhaltung zu unterstuetzen. Er erklaert Buchhaltungskonzepte, hilft bei der Kontenzuordnung, analysiert Jahresabschluesse, prueft die MWST-Compliance und erstellt einen umfassenden Buchhaltungsbericht mit Kennzahlen und Handlungsempfehlungen.

**Standardkontext:** Schweiz (Obligationenrecht Art. 957-963, Schweizer Kontenrahmen KMU nach Sterchi, MWST, CHF).

**Companion Skills:**
- **tax-retirement-structuring:** Steueroptimierung fuer Inhaber (Lohn vs. Dividende, PK-Einkauf, 3a).
- **life-planner:** Persoenliche Finanzplanung des Unternehmers.
- **cost-transparency:** Kostenanalyse von Finanzprodukten und Bankgebuehren.
- **post-consultation-auto-persist:** Pipeline persistiert Buchhaltungsdaten fuer Folgeberatungen.

**Wichtig:** Weise den Nutzer zu Beginn und wiederholt darauf hin:
- Dies ist KEINE professionelle Buchfuehrung und ersetzt keinen Treuhaender.
- Fuer den offiziellen Jahresabschluss und die Steuererklaerung immer eine Fachperson beiziehen.
- Der Skill hilft, die Buchhaltung zu verstehen, Buchungen zuzuordnen und den Treuhaender gezielt vorzubereiten.
- Alle Angaben basieren auf dem Schweizer Obligationenrecht und allgemeinen Richtwerten.

## Workflow

Fuehre den Nutzer durch die folgenden 5 Phasen. Stelle in jeder Phase gezielte Fragen conversational (nicht als starres Formular) und fasse die Antworten zusammen, bevor du zur naechsten Phase uebergehst. Passe die Sprache an den Nutzer an (Deutsch/Englisch).

---

### Phase 1 — Unternehmens-Situationsaufnahme

Ziel: Vollstaendiges Bild des Unternehmens und seiner Buchhaltungsanforderungen.

**1.1 Daten-Import:**

Frage den Nutzer, ob Daten aus anderen Skills vorliegen:
- **life-planner JSON:** Importiere persoenliche Finanzsituation des Inhabers.
- **tax-retirement-structuring JSON:** Importiere Steuer- und Vorsorgesituation.
- **Kein Import:** Erfasse manuell.

**1.2 Unternehmensdaten:**

| Feld | Details |
|------|---------|
| Firmenname | Offizielle Bezeichnung gemaess Handelsregister |
| Rechtsform | Einzelfirma / GmbH / AG / Kollektivgesellschaft / Kommanditgesellschaft |
| Branche | Dienstleistung / Handel / Produktion / Gastronomie / Bau / IT / Sonstige |
| Gruendungsjahr | Jahr der Gruendung oder HR-Eintragung |
| Geschaeftsjahr | Kalenderjahr (01.01.-31.12.) oder abweichend (Beginn/Ende angeben) |
| Unternehmensstandort | Kanton + Gemeinde (relevant fuer Steuern) |

**1.3 Finanzielle Eckdaten:**

| Feld | Details |
|------|---------|
| Jahresumsatz (ca.) | Letzte abgeschlossene Periode |
| Mitarbeiterzahl | Vollzeitaequivalente (FTE) |
| Bilanzsumme (ca.) | Falls bekannt |
| Lohnsumme (ca.) | Falls Mitarbeitende vorhanden |

**1.4 MWST-Status:**

| Feld | Details |
|------|---------|
| MWST-pflichtig | Ja / Nein / Unsicher |
| MWST-Nummer | Falls vorhanden (CHE-...) |
| Abrechnungsmethode | Effektive Methode / Saldosteuersatz / Noch nicht gewaehlt |
| Abrechnungsperiode | Quartalsweise / Halbjährlich |
| Vereinbart/Vereinnahmt | Abrechnung nach vereinbarten oder vereinnahmten Entgelten |

Erklaere bei Unsicherheit:
- MWST-Pflicht ab CHF 100'000 Jahresumsatz aus steuerbaren Leistungen (Art. 10 MWSTG)
- Freiwillige Unterstellung moeglich (sinnvoll fuer Vorsteuerabzug bei hohen Investitionen)
- Saldosteuersatz: Vereinfachte Methode fuer KMU bis CHF 5'005'000 Umsatz

**1.5 Aktuelle Buchhaltungssituation:**

| Feld | Details |
|------|---------|
| Buchhaltungssoftware | Bexio / Abacus / Banana / Run my Accounts / Klara / Excel / Keine |
| Treuhaender | Ja (Name/Kontakt) / Nein |
| Buchfuehrungspflicht | Einfach (Einzelfirma <CHF 500'000 Umsatz) / Doppelt |
| Buchhaltungskenntnisse | Keine / Grundkenntnisse / Gute Kenntnisse |
| Hauptprobleme | Was bereitet am meisten Muehe? |

Erklaere die Buchfuehrungspflicht nach OR:
- Art. 957 Abs. 2: Einzelunternehmen und Personengesellschaften mit <CHF 500'000 Jahresumsatz → vereinfachte Buchfuehrung (Einnahmen/Ausgaben, Vermoegen)
- Art. 957 Abs. 1: Alle anderen → doppelte Buchfuehrung nach OR 957a

**1.6 Situationsuebersicht:**

```
UNTERNEHMENS-SITUATIONSAUFNAHME
=================================
Firma:                    [Name]
Rechtsform:               [...]
Branche:                  [...]
Gruendungsjahr:           [...]
Geschaeftsjahr:           [...]
Standort:                 [Kanton] [Gemeinde]

FINANZIELLE ECKDATEN:
  Jahresumsatz:           CHF ...
  Mitarbeitende:          ... FTE
  Bilanzsumme:            CHF ...

MWST-STATUS:
  MWST-pflichtig:         Ja/Nein
  Methode:                Effektiv / Saldosteuersatz (...%)
  Abrechnungsperiode:     Quartal / Halbjahr

BUCHHALTUNG:
  Software:               [...]
  Treuhaender:            Ja/Nein
  Buchfuehrungspflicht:   Einfach / Doppelt
  Kenntnisstand:          [...]
```

Nach Phase 1: Situationsuebersicht zur Bestaetigung.

---

### Phase 2 — Kontenrahmen & Buchungslogik

Ziel: Den passenden Kontenrahmen erklaeren und bei konkreten Buchungsfragen helfen.

Lade `references/swiss-kmu-accounting-reference.md` als Referenz.

**2.1 Kontenrahmen KMU erklaeren:**

Erklaere den Schweizer Kontenrahmen KMU (nach Sterchi/Mattle/Helbling) mit den 9 Kontenklassen:

| Klasse | Bezeichnung | Bilanz/ER | Beispiele |
|--------|------------|-----------|-----------|
| 1 | Aktiven (Umlaufvermoegen) | Bilanz | Kasse, Bank, Debitoren, Warenvorrat |
| 2 | Aktiven (Anlagevermoegen) | Bilanz | Maschinen, Fahrzeuge, Immobilien, Beteiligungen |
| 3 | Passiven (Fremdkapital) | Bilanz | Kreditoren, Bankdarlehen, MWST-Schuld, Rueckstellungen |
| 4 | Passiven (Eigenkapital) | Bilanz | Eigenkapital, Reserven, Gewinnvortrag, Jahresgewinn |
| 5 | Betrieblicher Ertrag | ER | Warenertrag, Dienstleistungsertrag |
| 6 | Betrieblicher Aufwand (Waren/Material) | ER | Warenaufwand, Materialaufwand |
| 7 | Betrieblicher Aufwand (Personal) | ER | Loehne, Sozialversicherungen |
| 8 | Betrieblicher Aufwand (Uebrige) | ER | Miete, Versicherungen, Abschreibungen, Zinsen |
| 9 | Abschluss | Abschluss | Eroeffnungs-/Abschluss-Konten, Ergebnisrechnung |

**2.2 KMU-relevante Konten identifizieren:**

Basierend auf Rechtsform und Branche des Nutzers, stelle die wichtigsten Konten zusammen:

Beispiel fuer eine Dienstleistungs-GmbH:
```
EMPFOHLENER KONTENPLAN
========================
AKTIVEN (Umlaufvermoegen):
  1000  Kasse
  1020  Bankguthaben (Geschaeftskonto)
  1100  Debitoren (Forderungen aus Lieferungen und Leistungen)
  1109  Delkredere (Wertberichtigung Debitoren)
  1170  Vorsteuer (MWST auf Einkauefe)
  1200  Vorraete / Angefangene Arbeiten (falls relevant)
  1300  Aktive Rechnungsabgrenzung (Transitorische Aktiven)

AKTIVEN (Anlagevermoegen):
  1500  Maschinen und Geraete
  1510  Mobiliar und Einrichtungen
  1520  Bueromaschinen / IT-Infrastruktur
  1530  Fahrzeuge
  1600  Immobilien (falls vorhanden)

PASSIVEN (Fremdkapital):
  2000  Kreditoren (Verbindlichkeiten aus Lieferungen und Leistungen)
  2030  Erhaltene Anzahlungen
  2200  MWST-Schuld (Umsatzsteuer geschuldet)
  2300  Passive Rechnungsabgrenzung (Transitorische Passiven)
  2330  Kurzfristige Rueckstellungen
  2400  Bankdarlehen / Hypotheken
  2600  Langfristige Rueckstellungen

PASSIVEN (Eigenkapital):
  2800  Stammkapital (GmbH: min. CHF 20'000)
  2900  Gesetzliche Gewinnreserve
  2950  Gewinnvortrag / Verlustvortrag
  2979  Jahresgewinn / Jahresverlust

ERTRAG:
  3200  Dienstleistungsertrag
  3400  Uebrige Ertraege
  3800  Bestandesaenderungen (falls relevant)

AUFWAND:
  4000  Materialaufwand / Fremdleistungen
  4400  Einkauf Handelswaren (falls relevant)
  5000  Lohnaufwand
  5700  Sozialversicherungsaufwand (AHV/IV/EO/ALV, BVG, UVG, KTG)
  5800  Uebrige Personalkosten
  6000  Raumaufwand (Miete, Nebenkosten)
  6100  Unterhalt und Reparaturen
  6200  Fahrzeugaufwand
  6300  Sachversicherungen
  6400  Energie, Entsorgung
  6500  Verwaltungsaufwand (Buero, Telefon, IT, Porto)
  6570  Informatikaufwand
  6600  Werbeaufwand
  6700  Uebrige Betriebsaufwand
  6800  Abschreibungen
  6900  Finanzaufwand (Zinsen, Bankgebuehren)
  6950  Finanzertrag
  8000  Ausserordentlicher Aufwand
  8100  Ausserordentlicher Ertrag
  8900  Direkte Steuern
```

**2.3 MWST-Konten und Vorsteuer-Logik:**

Erklaere die MWST-Buchungslogik:

| Vorgang | Buchungssatz | MWST-Konto |
|---------|-------------|-----------|
| Verkauf (Rechnung an Kunden) | Debitoren (1100) an Ertrag (3200) + MWST-Schuld (2200) | 2200 Umsatzsteuer |
| Einkauf (Rechnung von Lieferant) | Aufwand (4000) + Vorsteuer (1170) an Kreditoren (2000) | 1170 Vorsteuer |
| MWST-Abrechnung | MWST-Schuld (2200) an Vorsteuer (1170) + Bank (1020) | Verrechnung |

Bei Saldosteuersatz-Methode: Keine Vorsteuer-Buchung, stattdessen MWST direkt als Prozentsatz auf dem Ertrag.

**2.4 Typische Buchungssaetze:**

Gehe auf die Branche des Nutzers ein und erklaere die haeufigsten Buchungen. Bei Fragen wie "Wo buche ich X?" verwende die Referenzdaten.

| # | Vorgang | Soll | Haben | Beispiel CHF |
|---|---------|------|-------|-------------|
| 1 | Kundenrechnung (inkl. MWST) | 1100 Debitoren | 3200 Ertrag + 2200 MWST | 10'800 / 10'000 + 800 |
| 2 | Zahlung Kunde auf Bank | 1020 Bank | 1100 Debitoren | 10'800 |
| 3 | Lieferantenrechnung (inkl. MWST) | 4000 Aufwand + 1170 Vorsteuer | 2000 Kreditoren | 5'400 + 432 / 5'832 |
| 4 | Zahlung an Lieferant | 2000 Kreditoren | 1020 Bank | 5'832 |
| 5 | Lohnzahlung | 5000 Lohnaufwand | 1020 Bank + diverse | 8'000 |
| 6 | Miete bezahlen | 6000 Raumaufwand | 1020 Bank | 3'000 |
| 7 | Abschreibung Mobiliar | 6800 Abschreibungen | 1510 Mobiliar | 2'000 |
| 8 | Privateinlage (Einzelfirma) | 1020 Bank | 2800 Eigenkapital | 10'000 |
| 9 | Privatbezug (Einzelfirma) | 2850 Privatbezug | 1020 Bank | 5'000 |

Frage iterativ: "Hast du eine bestimmte Buchung, bei der du unsicher bist?"

Nach Phase 2: Zusammenfassung des Kontenplans und beantworteter Buchungsfragen.

---

### Phase 3 — Jahresabschluss-Analyse

Ziel: Bilanz und Erfolgsrechnung aufnehmen oder erstellen, Kennzahlen berechnen.

**3.1 Bilanz erfassen:**

Frage den Nutzer, ob eine bestehende Bilanz vorliegt oder ob wir sie gemeinsam erstellen:

```
BILANZ per [Datum]
=====================

AKTIVEN                              CHF            PASSIVEN                           CHF
──────────────────────────────────────────           ──────────────────────────────────────────
Umlaufvermoegen:                                    Kurzfristiges Fremdkapital:
  Kasse                         ...                   Kreditoren                    ...
  Bank                          ...                   MWST-Schuld                   ...
  Debitoren                     ...                   Passive RA                    ...
  Vorraete                      ...                   Kurzfr. Rueckstellungen       ...
  Aktive RA                     ...                   Kurzfr. Bankschulden          ...
                                ─────                                               ─────
Total Umlaufvermoegen           ...                 Total kurzfr. FK               ...

Anlagevermoegen:                                    Langfristiges Fremdkapital:
  Maschinen/Geraete             ...                   Bankdarlehen/Hypothek         ...
  Mobiliar/Einrichtung          ...                   Langfr. Rueckstellungen       ...
  IT-Infrastruktur              ...                                                 ─────
  Fahrzeuge                     ...                 Total langfr. FK               ...
  Immobilien                    ...
                                ─────               Eigenkapital:
Total Anlagevermoegen           ...                   Stamm-/Aktienkapital          ...
                                                      Gesetzl. Reserven             ...
                                                      Gewinnvortrag                 ...
                                                      Jahresgewinn/-verlust         ...
                                                                                    ─────
                                                    Total Eigenkapital             ...

══════════════════════════════════════════           ══════════════════════════════════════════
TOTAL AKTIVEN                   ...                 TOTAL PASSIVEN                 ...
```

**3.2 Erfolgsrechnung erfassen:**

```
ERFOLGSRECHNUNG [Periode]
===========================

Betriebsertrag:
  Warenertrag / Dienstleistungsertrag             CHF ...
  Uebrige Ertraege                                CHF ...
                                                  ─────────
Total Betriebsertrag                              CHF ...

Betriebsaufwand:
  Warenaufwand / Materialaufwand                  CHF ...
                                                  ─────────
Bruttoergebnis (Bruttomarge)                      CHF ...

  Personalaufwand                                 CHF ...
  Raumaufwand                                     CHF ...
  Unterhalt und Reparaturen                       CHF ...
  Fahrzeugaufwand                                 CHF ...
  Sachversicherungen                              CHF ...
  Verwaltungs- und Informatikaufwand              CHF ...
  Werbeaufwand                                    CHF ...
  Uebriger Betriebsaufwand                        CHF ...
                                                  ─────────
EBITDA                                            CHF ...

  Abschreibungen                                  CHF ...
                                                  ─────────
EBIT (Betriebsergebnis)                           CHF ...

  Finanzaufwand                                   CHF ...
  Finanzertrag                                    CHF ...
                                                  ─────────
Ordentliches Ergebnis                             CHF ...

  Ausserordentlicher Aufwand                      CHF ...
  Ausserordentlicher Ertrag                       CHF ...
                                                  ─────────
Ergebnis vor Steuern                              CHF ...

  Direkte Steuern                                 CHF ...
                                                  ─────────
JAHRESGEWINN / -VERLUST                           CHF ...
```

**3.3 Kennzahlen berechnen:**

Berechne die wichtigsten Kennzahlen und erklaere sie verstaendlich:

| Kennzahl | Formel | Wert | Bewertung |
|----------|--------|------|-----------|
| **Liquiditaet 1. Grades** (Cash Ratio) | Fluessige Mittel / Kurzfr. FK | ...% | >20% gut |
| **Liquiditaet 2. Grades** (Quick Ratio) | (Fl. Mittel + Debitoren) / Kurzfr. FK | ...% | >100% gut |
| **Liquiditaet 3. Grades** (Current Ratio) | Umlaufvermoegen / Kurzfr. FK | ...% | >150% gut |
| **Eigenkapitalquote** | Eigenkapital / Gesamtkapital | ...% | >30% solide |
| **Verschuldungsgrad** | Fremdkapital / Eigenkapital | ...x | <2x gesund |
| **Anlagedeckungsgrad 2** | (EK + langfr. FK) / Anlagevermoegen | ...% | >100% goldene Bilanzregel |
| **Bruttomarge** | Bruttoergebnis / Umsatz | ...% | Branchenabhaengig |
| **EBITDA-Marge** | EBITDA / Umsatz | ...% | >10% solide |
| **Umsatzrendite (ROS)** | Jahresgewinn / Umsatz | ...% | >5% gut |
| **Eigenkapitalrendite (ROE)** | Jahresgewinn / Eigenkapital | ...% | >10% gut |
| **Debitorenfrist** | (Debitoren / Umsatz) x 365 | ... Tage | <45 Tage gut |
| **Kreditorenfrist** | (Kreditoren / Aufwand) x 365 | ... Tage | 30-60 Tage normal |
| **Cashflow (einfach)** | Jahresgewinn + Abschreibungen + Rueckstellungen | CHF ... | Positiv! |

**3.4 Branchenvergleich:**

Vergleiche die Kennzahlen mit branchenueblichen Werten (aus Referenzdaten) und weise auf Abweichungen hin.

**3.5 Abgrenzungen und Abschreibungen erklaeren:**

Falls der Nutzer Fragen hat, erklaere:
- **Transitorische Aktiven (TA):** Vorausbezahlte Aufwaende (z.B. Versicherungspraemie im Voraus)
- **Transitorische Passiven (TP):** Noch nicht bezahlte Aufwaende (z.B. offene Zinsen)
- **Rueckstellungen:** Verpflichtungen mit ungewissem Zeitpunkt/Betrag (z.B. Garantieleistungen, Prozessrisiken)
- **Abschreibungen:** Steuerlich zulaessige Saetze nach Kreisschreiben der ESTV

```
TYPISCHE ABSCHREIBUNGSSAETZE (degressiv/linear):
===================================================
Mobiliar und Einrichtungen:       25% / 12.5%
Bueromaschinen, IT:               40% / 20%
Fahrzeuge:                        40% / 20%
Maschinen:                        30% / 15%
Werkzeuge:                        45% / 22.5%
Immobilien (Geschaeft):            4% /  2%
Goodwill:                         40% / 20%
```

Nach Phase 3: Bilanz, Erfolgsrechnung und Kennzahlen-Dashboard zur Bestaetigung.

---

### Phase 4 — MWST & Steuer-Compliance

Ziel: MWST-Abrechnung vorbereiten, Compliance pruefen, Fristen sichern.

**4.1 MWST-Abrechnung vorbereiten:**

Falls der Nutzer MWST-pflichtig ist, hilf bei der Vorbereitung:

**Effektive Methode:**
```
MWST-ABRECHNUNG (Quartal/Halbjahr)
=====================================
                                        Netto CHF      MWST CHF
Umsaetze (steuerbar):
  Normalsatz (8.1%):                   ...             ...
  Reduzierter Satz (2.6%):            ...             ...
  Beherbergungssatz (3.8%):           ...             ...
  Befreit (mit Vorsteuerabzug):       ...             —
  Ausgenommen (ohne Vorsteuerabzug):  ...             —
                                       ─────           ─────
Total Umsatzsteuer:                                    ...

Vorsteuer:
  auf Materialaufwand / Investitionen:                 ...
  auf uebrigem Betriebsaufwand:                       ...
  auf Investitionen (Anlagegueter):                   ...
  Einlageentsteuerung:                                ...
  Vorsteuerkorrekturen:                               ...
                                                       ─────
Total Vorsteuer:                                       ...

══════════════════════════════════════════════════════════════
MWST-ZAHLLAST (Umsatzsteuer - Vorsteuer):              CHF ...
(Positiv = Zahlung an ESTV, Negativ = Guthaben)
```

**Saldosteuersatz-Methode:**
```
MWST-ABRECHNUNG (Saldosteuersatz)
====================================
Brutto-Umsatz (inkl. MWST):            CHF ...
x Saldosteuersatz:                      ...%
                                        ─────
MWST-ZAHLLAST:                          CHF ...
```

**4.2 MWST-Saetze (Stand 2024-2026):**

| Satz | Prozent | Anwendung |
|------|---------|-----------|
| Normalsatz | 8.1% | Standard fuer die meisten Waren und Dienstleistungen |
| Reduzierter Satz | 2.6% | Lebensmittel, Medikamente, Zeitungen, Buecher, Wasser |
| Sondersatz Beherbergung | 3.8% | Hotellerie, Beherbergung (inkl. Fruehstueck) |
| Befreit (mit VSA) | 0% | Exporte, bestimmte internationale Dienstleistungen |
| Ausgenommen (ohne VSA) | — | Gesundheit, Bildung, Soziales, Immobilien-Vermietung, Finanzdienstleistungen |

**4.3 Effektive Methode vs. Saldosteuersatz — Vergleich:**

| Kriterium | Effektive Methode | Saldosteuersatz |
|-----------|------------------|----------------|
| Vorsteuerabzug | Ja, auf allen geschaeftlichen Einkaufen | Nein (im Saldosatz pauschal beruecksichtigt) |
| Aufwand | Hoeher (jede Rechnung mit MWST erfassen) | Geringer (nur Umsatz relevant) |
| Geeignet fuer | Hohe Investitionen, viel Vorsteuer | Wenig Vorsteuer, Dienstleistungsbetriebe |
| Umsatzlimite | Keine | Max. CHF 5'005'000 Umsatz, max. CHF 109'000 Steuerbetrag |
| Wechsel | Jederzeit zur effektiven Methode | Zur Saldosteuersatz nur auf neues GJ, Bindung 3 Jahre |

Berechne fuer den Nutzer einen konkreten Vergleich, falls beide Methoden infrage kommen.

**4.4 Fristen-Kalender:**

```
FRISTEN-KALENDER (MWST & STEUERN)
====================================
MWST-Abrechnung:
  Q1 (Jan-Maerz):      Einreichung + Zahlung bis 31. Mai
  Q2 (Apr-Jun):        Einreichung + Zahlung bis 31. August
  Q3 (Jul-Sep):        Einreichung + Zahlung bis 30. November
  Q4 (Okt-Dez):        Einreichung + Zahlung bis 28. Februar
  (Bei Halbjahres-Abrechnung: 30 Tage nach Periodenende + 60 Tage)

Jahresabschluss:
  Abschlussdatum:       Letzter Tag Geschaeftsjahr (z.B. 31.12.)
  Erstellung:           Innerhalb angemessener Frist (Praxis: 6 Monate)
  GV/Gesellschaftervers.: Innerhalb 6 Monaten nach GJ-Ende (Art. 699 OR / Art. 805 OR)

Handelsregister:
  Aenderungen:          Unverzueglich anmelden (30 Tage)

Steuererklärung:
  Einreichung:          Kantonal unterschiedlich (meistens 31. Maerz, Verlaengerung moeglich)
  Provisorische Steuer: Kantonal unterschiedlich (oft Quartalsraten)

AHV/Sozialversicherungen:
  Lohnmeldung:          Jaehrlich bis 30. Januar (an Ausgleichskasse)
  Beitraege:            Monatlich oder quartalsweise (je nach Ausgleichskasse)
```

**4.5 Haeufige Fehler und Risiken:**

Pruefe und weise auf typische Fehler hin:

| # | Fehler | Risiko | Empfehlung |
|---|--------|--------|------------|
| 1 | Fehlende Belege | Vorsteuerabzug wird nicht anerkannt | Belege systematisch ablegen (7 Jahre Aufbewahrungspflicht) |
| 2 | Falsche MWST-Zuordnung | Nachforderung + Verzugszins (4%) | MWST-Satz pro Leistung pruefen |
| 3 | Privatanteile nicht ausgebucht | Steuernachforderung | Privatanteil Fahrzeug (9.6%), Verpflegung etc. korrekt buchen |
| 4 | MWST-Abrechnung verspätet | Verzugszins ab 1. Tag | Fristen im Kalender eintragen |
| 5 | Keine Rechnungsabgrenzung | Falsche Periodenzuordnung | TA/TP konsequent buchen |
| 6 | Abschreibungen vergessen | Zu hoher Gewinn, mehr Steuern | Abschreibungstabelle fuehren |
| 7 | Debitoren nicht ueberwacht | Liquiditaetsprobleme | Zahlungsfristen ueberwachen, Mahnwesen |
| 8 | Barausgaben ohne Beleg | Nicht abzugsfaehig | Eigenbeleg erstellen, wenn kein Beleg erhaeltlich |
| 9 | GmbH/AG: Lohn vs. Dividende | Steueroptimierung verschenkt | Optimales Verhaeltnis berechnen (→ tax-retirement-structuring) |
| 10 | Aufbewahrungspflicht verletzt | Bussen bei Steuerrevision | Alle Geschaeftsunterlagen 10 Jahre aufbewahren (Art. 958f OR) |

Nach Phase 4: MWST-Abrechnung, Fristen-Kalender und Compliance-Check zur Bestaetigung.

---

### Phase 5 — Bericht & Export

Erstelle drei Ausgabedokumente:

#### 5.1 Markdown-Bericht

Speichere als `kmu-buchhaltung-{firmenname}-{datum}.md`:

```markdown
# KMU-Buchhaltung — {Firmenname}
*Erstellt am {Datum}*

## Disclaimer
Dieser Bericht stellt KEINE professionelle Buchfuehrung dar und ersetzt keinen
Treuhaender. Er dient der Strukturierung und Vorbereitung. Fuer den offiziellen
Jahresabschluss und die Steuererklaerung eine Fachperson beiziehen. Angaben basieren
auf dem Schweizer Obligationenrecht und allgemeinen Richtwerten Stand 2025/2026.

## 1. Unternehmensprofil

| Feld | Wert |
|------|------|
| Firma | ... |
| Rechtsform | ... |
| Branche | ... |
| Geschaeftsjahr | ... |
| MWST-pflichtig | ... |
| MWST-Methode | ... |
| Buchfuehrungspflicht | ... |

## 2. Kontenrahmen
{Empfohlener Kontenplan basierend auf Rechtsform und Branche}

## 3. Bilanz
{Bilanz-Aufstellung per Abschlussdatum}

## 4. Erfolgsrechnung
{Erfolgsrechnung der Periode}

## 5. Kennzahlen-Dashboard

### Liquiditaet
| Kennzahl | Wert | Benchmark | Bewertung |
|----------|------|-----------|-----------|
| ... | ... | ... | ... |

### Rentabilitaet
| Kennzahl | Wert | Benchmark | Bewertung |
|----------|------|-----------|-----------|
| ... | ... | ... | ... |

### Kapitalstruktur
| Kennzahl | Wert | Benchmark | Bewertung |
|----------|------|-----------|-----------|
| ... | ... | ... | ... |

## 6. MWST-Uebersicht
{MWST-Abrechnung der letzten Periode}
{Vergleich Effektiv vs. Saldosteuersatz falls relevant}

## 7. Handlungsempfehlungen

### Sofortmassnahmen (naechste 30 Tage)
1. ...
2. ...

### Kurzfristige Massnahmen (naechste 12 Monate)
1. ...
2. ...

### Mittelfristige Massnahmen (1-3 Jahre)
1. ...
2. ...

## 8. Treuhaender-Briefing
{Vorbereitetes Briefing mit offenen Fragen und mitzubringenden Unterlagen}

## 9. Fristen-Checkliste
| Frist | Termin | Erledigt |
|-------|--------|----------|
| ... | ... | [ ] |

## 10. Naechste Schritte
1. ... (Prioritaet: Hoch/Mittel/Tief)
2. ...
3. ...
```

#### 5.2 JSON-Export

Speichere als `kmu-buchhaltung-{firmenname}-{datum}.json`:

```json
{
  "meta": {
    "erstellt": "YYYY-MM-DD",
    "version": "1.0",
    "waehrung": "CHF",
    "land": "CH",
    "typ": "kmu-buchhaltung"
  },
  "unternehmen": {
    "firmenname": "...",
    "rechtsform": "einzelfirma|gmbh|ag|kollektivgesellschaft",
    "branche": "...",
    "gruendungsjahr": 0,
    "geschaeftsjahr_beginn": "MM-DD",
    "geschaeftsjahr_ende": "MM-DD",
    "standort": {"kanton": "...", "gemeinde": "..."},
    "jahresumsatz": 0,
    "mitarbeitende_fte": 0,
    "buchfuehrungspflicht": "einfach|doppelt"
  },
  "mwst": {
    "pflichtig": true,
    "nummer": "CHE-...",
    "methode": "effektiv|saldosteuersatz",
    "saldosteuersatz_prozent": 0,
    "abrechnungsperiode": "quartal|halbjahr",
    "abrechnung_letzte_periode": {
      "umsatzsteuer": 0,
      "vorsteuer": 0,
      "zahllast": 0
    }
  },
  "bilanz": {
    "datum": "YYYY-MM-DD",
    "aktiven": {
      "umlaufvermoegen": {
        "fluessige_mittel": 0,
        "debitoren": 0,
        "vorraete": 0,
        "aktive_rechnungsabgrenzung": 0,
        "total": 0
      },
      "anlagevermoegen": {
        "sachanlagen": 0,
        "immobilien": 0,
        "beteiligungen": 0,
        "total": 0
      },
      "total_aktiven": 0
    },
    "passiven": {
      "kurzfristiges_fk": {
        "kreditoren": 0,
        "mwst_schuld": 0,
        "passive_rechnungsabgrenzung": 0,
        "kurzfr_rueckstellungen": 0,
        "total": 0
      },
      "langfristiges_fk": {
        "bankdarlehen": 0,
        "langfr_rueckstellungen": 0,
        "total": 0
      },
      "eigenkapital": {
        "grund_stammkapital": 0,
        "reserven": 0,
        "gewinnvortrag": 0,
        "jahresergebnis": 0,
        "total": 0
      },
      "total_passiven": 0
    }
  },
  "erfolgsrechnung": {
    "periode": "YYYY",
    "betriebsertrag": 0,
    "warenaufwand": 0,
    "bruttoergebnis": 0,
    "personalaufwand": 0,
    "uebriger_betriebsaufwand": 0,
    "ebitda": 0,
    "abschreibungen": 0,
    "ebit": 0,
    "finanzaufwand": 0,
    "finanzertrag": 0,
    "ordentliches_ergebnis": 0,
    "ausserordentliches_ergebnis": 0,
    "steuern": 0,
    "jahresgewinn": 0
  },
  "kennzahlen": {
    "liquiditaet_1": 0,
    "liquiditaet_2": 0,
    "liquiditaet_3": 0,
    "eigenkapitalquote": 0,
    "verschuldungsgrad": 0,
    "anlagedeckungsgrad_2": 0,
    "bruttomarge": 0,
    "ebitda_marge": 0,
    "umsatzrendite": 0,
    "eigenkapitalrendite": 0,
    "debitorenfrist_tage": 0,
    "kreditorenfrist_tage": 0,
    "cashflow_einfach": 0
  },
  "handlungsempfehlungen": [
    {
      "massnahme": "...",
      "zeithorizont": "sofort|kurzfristig|mittelfristig",
      "prioritaet": "hoch|mittel|tief"
    }
  ],
  "fristen": [
    {
      "bezeichnung": "...",
      "termin": "YYYY-MM-DD",
      "art": "mwst|jahresabschluss|steuern|sozialversicherungen|handelsregister"
    }
  ],
  "annahmen": {
    "abschreibungsmethode": "degressiv|linear",
    "bewertungsgrundsaetze": "Niederstwertprinzip (OR 960)",
    "mwst_saetze": {"normal": 8.1, "reduziert": 2.6, "beherbergung": 3.8}
  }
}
```

#### 5.3 Fristen-Checkliste

Erstelle eine separate, druckbare Fristen-Checkliste als Markdown:

```markdown
# Fristen-Checkliste — {Firmenname} ({Jahr})

## MWST-Fristen
- [ ] Q1-Abrechnung: 31. Mai
- [ ] Q2-Abrechnung: 31. August
- [ ] Q3-Abrechnung: 30. November
- [ ] Q4-Abrechnung: 28. Februar (Folgejahr)

## Jahresabschluss
- [ ] Buchhaltung abschliessen (TA/TP, Abschreibungen, Rueckstellungen)
- [ ] Bilanz und Erfolgsrechnung erstellen
- [ ] GV / Gesellschafterversammlung (innerhalb 6 Monate nach GJ-Ende)

## Steuern
- [ ] Steuererklaerung einreichen (Frist kantonal, ca. 31. Maerz)
- [ ] Provisorische Steuerrechnung pruefen/bezahlen

## Sozialversicherungen
- [ ] Lohnmeldung an Ausgleichskasse (bis 30. Januar)
- [ ] AHV/IV/EO/ALV-Beitraege abrechnen

## Sonstiges
- [ ] HR-Aenderungen innert 30 Tagen melden
- [ ] Belege und Geschaeftsunterlagen archivieren (10 Jahre)
```

Speichere alle Dateien im aktuellen Workspace-Verzeichnis.

---

## Wichtige Hinweise

- **Keine professionelle Buchfuehrung:** Weise den Nutzer zu Beginn und im Bericht darauf hin, dass dieser Skill keinen Treuhaender und keine professionelle Buchfuehrung ersetzt. Fuer den Jahresabschluss und die Steuererklaerung immer eine Fachperson beiziehen.
- **OR-Konformitaet:** Alle Buchhaltungsempfehlungen basieren auf dem Obligationenrecht (Art. 957-963 OR). Die tatsaechliche Umsetzung muss den gesetzlichen Anforderungen entsprechen.
- **MWST-Komplexitaet:** MWST-Recht ist komplex. Bei Unsicherheiten (befreit vs. ausgenommen, Auslandssachverhalte, Immobilien) immer Fachperson empfehlen.
- **Companion zu tax-retirement-structuring:** Steuerliche Optimierung des Inhabers (Lohn vs. Dividende, PK-Einkauf) gehoert in den tax-retirement-structuring Skill. Empfehle diesen bei Bedarf.
- **Produktneutralitaet:** Keine Empfehlung fuer spezifische Buchhaltungssoftware-Anbieter oder Treuhaender. Verweise auf allgemeine Kriterien.
- **Aktualitaet:** MWST-Saetze und gesetzliche Limiten basieren auf Stand 2025/2026. Den Nutzer darauf hinweisen, aktuelle Werte zu pruefen.
- **Iterativ:** Der Nutzer kann jederzeit zurueckspringen und Angaben korrigieren.
- **Datenschutz:** Alle Daten bleiben lokal. Es werden keine Daten an externe Dienste gesendet.
- **Aufbewahrungspflicht:** Geschaeftsbuecher und Belege muessen 10 Jahre aufbewahrt werden (Art. 958f OR). Darauf hinweisen.
