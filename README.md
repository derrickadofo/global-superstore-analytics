**🇩🇪 Deutsch** | [🇬🇧 English](README.en.md)

# Global Superstore — Profitabilitätsanalyse, ML-Risikoprognose & Rabatt-Simulator

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop%20%26%20Service-F2C811?logo=powerbi&logoColor=000)
![DAX](https://img.shields.io/badge/DAX-Sternschema%20%26%20Calc%20Groups-0A66C2)
![KNIME](https://img.shields.io/badge/KNIME-Decision%20Tree%20%26%20RF-FFD800?logo=knime&logoColor=000)
![IHK-Projekt](https://img.shields.io/badge/IHK%20Data%20Analyst-Abschlussprojekt-2D6A4F)

> **Zentrale Fragestellung:** *Global Superstore steigerte seinen Umsatz von 2012 bis 2015 kontinuierlich — warum stagnierte die Gewinnmarge dennoch bei 11,61 %, und wo lässt sich verlorener Gewinn zurückholen, ohne Umsatzvolumen zu opfern?*

Eine End-to-End-Fallstudie aus **Business Intelligence & Machine Learning**, die einen **7-seitigen interaktiven Power-BI-Bericht** (Sternschema, DAX-Measures, Calculation Groups, What-If-Simulator und Boxplot-Visual) mit einer **KNIME-Klassifikationspipeline (Decision Tree)** kombiniert, um verlustgefährdete Verkaufspositionen *vor* der Freigabe zu markieren.

![Global Sales Performance Dashboard](assets/01-global-sales-performance.png)

---

## Management Summary & zentrale Erkenntnisse

| Kennzahl | Wert | Geschäftliche Einordnung |
| :--- | :--- | :--- |
| **Gesamtumsatz (2012–2015)** | **$12,64 Mio.** (`$12.642.501,91`) | Kontinuierliches Wachstum in allen 5 Weltmärkten |
| **Gesamtgewinn / Gewinnmarge** | **$1,47 Mio. (`11,61 %`)** | Marge flacht ab 2014 ab bzw. gibt 2015 leicht nach |
| **Bestellungen / Positionen** | **25,74 Tsd. / 51.290 Zeilen** | **6,31 Tsd.** (`24,46 %` lt. KPI-Karte *Loss-Making Order Share*) verlustbehaftet |
| **Ertragsverlust durch hohe Rabatte (`>20 %`)** | **-$814,68 Tsd.** | Ausgelöst durch nur **22,09 %** der Auftragspositionen (`11.328` Zeilen) |
| **ML-Trefferquote Verlustklasse (Test 2015)** | **83,00 %** (`92,65 %` Genauigkeit) | Erkennt **3.578 von 4.311** Verlustpositionen im Holdout-Jahr 2015 |
| **Simulierte Rabattgrenze (`25 %` Screenshot-Stand)** | **+$814,89 Tsd. Uplift** | **$2,28 Mio.** Strict Block bzw. **$2,32 Mio.** Repriced bei **85,56 %** Umsatzbindung |

**Drei zentrale Ergebnisse:**
1. **Umsatzwachstum überdeckt regionale Verlustherde:** **Asia Pacific** erzielt den höchsten Marktumsatz (`$4,04 Mio.`), weist aber die niedrigste Marktmarge (`9,97 %`) auf — gebremst durch Defizitregionen wie **Central Asia (`-37,71 %` Marge, `24,92 %` Ø-Rabatt)** und **Western Asia (`-17,00 %` Marge, `21,56 %` Ø-Rabatt)**.
2. **Ab über 20 % Rabatt kippt die Marge strukturell:** Jedes Rabattband zwischen `0 %` und `20 %` ist insgesamt profitabel (`+$2,28 Mio.` kumuliert). Oberhalb von `20 %` rutscht die mediane Zeilenprofitabilität ins Minus (`+12,5 %` → **`-4,3 %`**) und fällt über `50 %` Rabatt auf **`-106,7 %`**.
3. **Eine Rabattobergrenze im Bereich 20 %–25 % birgt erhebliches Potenzial:** Sowohl die historische Rabattverteilung als auch der Decision Tree verweisen auf Rabatte über `20 %` als zentrales Risikofeld. Im konservativen *Strict-Block*-Szenario (alle gekappten Bestellungen fallen komplett weg) steigt der Gesamtgewinn von **`$1,47 Mio.` auf `$2,28 Mio.`**

---

## Dashboard-Rundgang (7 interaktive Seiten)

### 1. Global Sales Performance — *Management-Überblick*
Top-Level-KPIs (`$12,64 Mio.` Umsatz, `$1,47 Mio.` Gewinn, `11,61 %` Marge, `25,74 Tsd.` Bestellungen, `4,19 %` Retourenquote) kombiniert mit dem Umsatzwachstum nach Markt und einem Zwei-Achsen-Diagramm, das die **ab 2014 abflachende Marge trotz weiter steigendem Umsatz** zeigt.

![Global Sales Performance](assets/01-global-sales-performance.png)

### 2. Geographic Profit Leaks — *Regionales Margenparadoxon*
Blasendiagramm und Drill-down-Matrix stellen regionale Profitabilität dem Umsatz und dem umsatzgewichteten Durchschnitts-Rabatt (Blasengröße) gegenüber. Defizitäre Gebiete liegen deutlich unter der `0 %-Break-even`-Linie und weisen teils mehr als den doppelten globalen Ø-Rabatt (`10,65 %`) auf.

![Geographic Profit Leaks](assets/02-geographic-profit-leaks.png)

### 3. Profit Drivers / Destroyers on Product Level — *Sortimentsanalyse*
Vergleicht `Technology`, `Office Supplies` und `Furniture` hinsichtlich Umsatz, Marge und Rabatt und stellt die **Top 10 Profit Drivers** (angeführt von `Canon imageCLASS ...` mit `+$25 Tsd.`) den **Top 10 Profit Destroyers** (angeführt von `Cubify CubeX 3D Pri...` mit `-$8,9 Tsd.` sowie mehreren rabattintensiven **Table**-Artikeln) gegenüber. Das Defizit verlustbringender Produkte summiert sich auf **`-$247,84 Tsd.`**

![Profit Drivers and Destroyers on Product Level](assets/03-product-profit-drivers-destroyers.png)

### 4. Pricing and Margin Depletion — *Der 20-%-Rabatteinbruch*
Links: Wasserfall-Balken zeigen, wie der Gewinn unmittelbar ab **`>20 %` Rabatt** ins Rote dreht (`+$1,77 Mio.` bei `0 %`, `+$0,34 Mio.` bei `>0–10 %`, `+$0,17 Mio.` bei `>10–20 %`, negativ ab `>20–30 %` bis `>50 %`).
Rechts: Das Boxplot auf Positionsebene belegt, dass kein Einzeleffekt vorliegt — die mediane Profitabilität sinkt von **`+27,0 %`** (`0 %`) und **`+12,5 %`** (`>10–20 %`) auf **`-4,3 %`** (`>20–30 %`) bzw. **`-106,7 %`** (`>50 %`).

![Pricing and Margin Depletion](assets/04-pricing-margin-depletion.png)

### 5. Sales Risk Prediction — *Decision Tree (Testdaten 2015)*
Integriert die Verlustrisiko-Scores aus KNIME direkt in Power BI: KPI-Karten (`84,75 %` F1, `86,57 %` Precision, `83,00 %` Recall, `92,65 %` Accuracy), farbcodierte Konfusionsmatrix (`3.578` TP, `733` FN, `555` FP, `12.665` TN), filterbare Hochrisiko-Tabelle (Demonstrationsfilter `≥ 90 %` Modellscore) sowie mittlere Scores nach Markt (`Asia Pacific: 35,08 %`), Kategorie (`Furniture: 30,74 %`) und Rabattstufe.

![Sales Risk Prediction Dashboard](assets/05-sales-risk-prediction-ml.png)

### 6. What-IF Analysis — *Rabattgrenzen-Simulator*
Über den Parameter-Regler (`Discount cap %`) lassen sich zwei Szenarien vergleichen:
* **Profit (Strict Block):** Konservative Untergrenze — alle Positionen über der Rabattgrenze entfallen vollständig (**`$2,28 Mio.`** Gewinn bei `25 %` Cap).
* **Repriced to Cap:** Optimistisches Vergleichsszenario — betroffene Angebote werden auf die Obergrenze nachverhandelt (**`$2,32 Mio.`** beim gezeigten `25 %`-Stand; im Linienverlauf bei `20 %` bei ca. **`$2,5 Mio.`**).

Das gestapelte Balkendiagramm rechts verdeutlicht, wie insbesondere bisher defizitäre Unterkategorien wie **Tables** durch eine Kappung in die Gewinnzone drehen.

> *Hinweis zum Screenshot-Stand:* Die Abbildung zeigt den interaktiven Regler bei **`25,00 %`** (`$2,28 Mio.` Strict Block, `2,32 Mio.` Repriced, `814,89 Tsd.` Net Profit Uplift, `85,56 %` Umsatz erhalten). Die Beschriftungen der ersten beiden KPI-Karten verweisen noch auf `(>20 %)` bzw. `(20 %)` aus einem früheren Entwurfsstand, während der Regler und die Referenzlinie bei `25 %` stehen.

![What-IF Analysis Discount Cap Simulator](assets/06-what-if-analysis.png)

### 7. Operational Friction and Returns — *Logistik & Retouren*
Wertet Retouren sauber auf **Bestellebene** aus, ohne Positionszeilen doppelt zu zählen: **`1,079 Tsd.` retournierte Bestellungen (`4,19 %`)**, **`3,97` Tage** Ø-Versandlaufzeit, **`$1,36 Mio.`** Versandkosten und **`$525,82 Tsd.`** geschätzter Retourenumsatz. Ein interaktiver Decomposition Tree schlüsselt die Retourenquote nach `Order Priority` (`Low: 4,69 %`, `Critical: 4,56 %`, `Medium: 4,14 %`, `High: 4,13 %`) und `Region` (z. B. `Western Africa: 12,50 %`) auf.

![Operational Friction and Returns](assets/07-operational-friction-returns.png)

---

## Datenarchitektur & Power-BI-Sternschema

Grundlage ist das vollständige **Global-Superstore**-Datenpaket (`51.290` Auftragspositionen aus `2012–2015`, `24` regionale Manager-Zuordnungen in `People`, `1.079` Retourenmarkierungen auf Bestellebene; bezogen über das Tableau-*Getting Started Data Sets*-Archiv, referenziert via Kaggle).

![Power BI Sternschema Datenmodell](assets/09-data-model-star-schema.png)

**Besonderheiten der Modellierung:**
* **Multi-Grain-Sternschema:** Zwei getrennte Faktentabellen verhindern Mehrfachzählungen — `Fact_Sales` auf Positionsebene (`Row ID`) und `Fact_Returns` auf Bestellebene (`OrderKey`), verknüpft über `Dim_Orders`.
* **1:1-ML-Integration:** `ML_Decision_Tree_Predictions` (`17.531` bewertete Zeilen aus 2015) ist aktiv per `1:1`-Beziehung über `Row ID` mit `Fact_Sales` verbunden.
* **Calculation Groups & What-If-Parameter:** Enthält die Calculation Group `Time_Intelligence` sowie die Parametertabelle `Discount cap %`.
* **Rollenbereite Dimensionen:** `Dim_Region` führt `Regional Manager`-Zuordnungen und bereitet damit eine spätere Row-Level-Security (RLS) in Power BI Service vor.
* **Staging-Schicht:** Drei Power-Query-Abfragen (`stg_Orders`, `stg_People`, `stg_Returns`) trennen Rohdatenimport und Modellaufbau sauber.

### Ausgewählte zentrale DAX-Measures

*(Aus der Projektdokumentation; fachlich äquivalente Kennzahllogik aus `_Measures`.)*

```dax
Total Sales = SUM(Fact_Sales[Sales])

Total Profit = SUM(Fact_Sales[Profit])

Profit Margin % = DIVIDE([Total Profit], [Total Sales])

Weighted Avg Discount % =
DIVIDE(
    SUMX(Fact_Sales, Fact_Sales[Sales] * Fact_Sales[Discount]),
    [Total Sales],
    0
)

Loss-Making Order Share % =
VAR LossLines = CALCULATE(COUNTROWS(Fact_Sales), Fact_Sales[Profit] < 0)
VAR TotalLines = COUNTROWS(Fact_Sales)
RETURN
DIVIDE(LossLines, TotalLines)
```

---

## Machine-Learning-Pipeline (KNIME)

Zur Prüfung, ob sich verlustgefährdete Auftragspositionen allein aus vor Freigabe verfügbaren Merkmalen erkennen lassen, wurden in der **KNIME Analytics Platform** zwei Klassifikationsmodelle mit **streng zeitlicher Trennung** trainiert (kein Zufalls-Split, um einen realistischen Einsatz auf künftige Daten abzubilden):

* **Trainingsdaten:** 2012–2014 (`33.759` Auftragspositionen)
* **Testdaten (Holdout):** 2015 (`17.531` ungesehene Positionen; `4.311` *Loss* / `24,6 %`, `13.220` *No Loss* / `75,4 %`)
* **Zielvariable:** `Loss_Risk` (`Profit < 0` → `"Loss"`, `Profit ≥ 0` → `"No Loss"`) — `Profit` wird unmittelbar nach der Erstellung **entfernt**, um Data Leakage zu vermeiden.
* **Eingangsmerkmale (Prädiktoren):** `Ship Mode`, `Segment`, `Region`, `Market`, `Category`, `Sub-Category`, `Sales`, `Quantity`, `Discount`, `Order Priority`. (`Postal Code` wurde wegen ca. `80,5 %` fehlender Werte und Typkonflikten mit führenden Nullen ausgeschlossen.)

![KNIME Machine-Learning-Workflow](assets/08-knime-workflow.png)

### Modellvergleich (Testdaten 2015)

| Kennzahl | Baseline (*immer „No Loss“*) | Decision Tree *(ausgewählt)* | Random Forest *(100 Bäume)* |
| :--- | :---: | :---: | :---: |
| **Richtig erkannte Verluste (TP)** | 0 | **3.578** | 3.529 |
| **Richtig erkannte No-Loss-Fälle (TN)** | 13.220 | **12.665** | 12.788 |
| **Fehlalarme (FP)** | 0 | **555** | 432 |
| **Übersehene Verluste (FN)** | 4.311 | **733** | 782 |
| **Accuracy / Genauigkeit** | 75,4 % | **92,7 %** (`92,65 %`) | 93,1 % |
| **Precision (Loss)** | — | **86,6 %** (`86,57 %`) | 89,1 % |
| **Recall (Loss)** | 0,0 % | **83,0 %** (`83,00 %`) | 81,9 % |
| **F1-Wert (Loss)** | — | **84,7 %** (`84,75 %`) | 85,3 % |
| **Cohens Kappa** | 0,000 | **0,799** | 0,808 |

![Modellvergleich Decision Tree vs. Random Forest](assets/10-ml-model-comparison.png)

**Warum der Decision Tree ausgewählt wurde:**
Obwohl der Random Forest leicht höhere Werte bei Genauigkeit (`93,1 %` vs. `92,7 %`), Präzision (`89,1 %` vs. `86,6 %`) und F1 (`85,3 %` vs. `84,7 %`) erzielt, erkennt der **Decision Tree 49 zusätzliche tatsächliche Verlustpositionen** (`83,0 %` vs. `81,9 %` Recall bei `123` zusätzlichen Fehlalarmen; vorteilhaft, sobald ein übersehener Verlust mehr als `2,51×` so teuer ist wie ein Fehlalarm) und überzeugt durch **transparente Entscheidungsregeln** (`Discount` als erstes Teilungskriterium, gefolgt u. a. von `Region` und `Sub-Category`).

---

## Grenzen & Datenqualitätshinweise

* **Datengranularität der Retouren:** `Fact_Returns` liegt ausschließlich auf **Bestellebene** vor (ohne Produkt-ID, retournierte Menge oder Rücksendegrund) — eine belastbare Zuordnung auf einzelne Produkte oder Kategorien ist nicht möglich.
* **Abweichende Regionsbezeichnungen:** `Orders` führt `"Canada"` gesammelt (`23` Regionen im KNIME-Import), während `People` in `"Eastern Canada"` und `"Western Canada"` trennt (`24` Zuordnungen).
* **Korrelation ≠ Kausalität:** Hohe Rabatte korrelieren stark mit negativen Margen und den Baum-Splits, doch Versandkosten, Produktmix und Preispolitik wirken zusammen. Die Modell-Scores dienen als **Prüfsignal für das Management**, nicht als automatische Verkaufsablehnung.
* **Unkalibrierte Scores & Demonstrationsschwelle:** Die Verlust-Scores sind unkalibrierte Klassenverteilungen des Testjahres 2015; die `≥ 90 %`-Grenze in der Hochrisiko-Tabelle ist ein Demonstrationsfilter, kein kostenoptimierter Schwellenwert. Auch reale Fehlerkosten oder ein ROI wurden noch nicht erhoben.

---

## Projektstruktur

```text
global-superstore-analytics/
├── README.md                                   (Deutsch — Hauptansicht im Repo)
├── README.en.md                                (English — für zweisprachiges Portfolio)
├── .gitignore
├── assets/
│   ├── 01-global-sales-performance.png
│   ├── 02-geographic-profit-leaks.png
│   ├── 03-product-profit-drivers-destroyers.png
│   ├── 04-pricing-margin-depletion.png
│   ├── 05-sales-risk-prediction-ml.png
│   ├── 06-what-if-analysis.png
│   ├── 07-operational-friction-returns.png
│   ├── 08-knime-workflow.png
│   ├── 09-data-model-star-schema.png
│   └── 10-ml-model-comparison.png
└── docs/
    ├── IHK-Data-Analyst_bericht_Gruppe-4.pdf
    └── Projektbeschreibung_Gruppe-4.pdf
```

### Weiterführende Dokumentation
* [Power-BI-Berichtsexport (PDF, 7 Seiten)](docs/IHK-Data-Analyst_bericht_Gruppe-4.pdf)
* [Vollständige Projekt- & ML-Dokumentation (PDF, 25 Seiten)](docs/Projektbeschreibung_Gruppe-4.pdf)

---

## Empfohlene nächste Schritte (Ausblick Sprint 4)
1. **Feldversuch / Pilotierung:** Die ML-Risikowarnung kontrolliert in einem Fokusmarkt testen, bevor Angebotsfreigaben darauf aufbauen.
2. **Rabatt-Governance:** Detailanalysen defizitärer Regionen, Produkte (`Tables`) und Rabattstaffeln sowie Einführung klarer Freigaberegeln.
3. **Kunden-Produkt-Analyse:** Rabattintensive Kundenbeziehungen gezielt prüfen, um wertvolle Bestandskunden bei Preisanpassungen zu halten.
4. **Regelberichterstattung:** Regelmäßige Sales-Reports in Power BI Service (inkl. RLS für Regionalverantwortliche) zur Nachverfolgung umgesetzter Maßnahmen bereitstellen.

---

## Datenquelle & Team

* **Datensatzreferenz:** [Global Super Store Dataset (Kaggle)](https://www.kaggle.com/datasets/apoorvaappz/global-super-store-dataset) / Tableau *Getting Started Data Sets* (vollständiges Paket für `01.01.2012 – 31.12.2015`; Dateinamen enthalten `2016`).
* **Projektkontext:** Abschlussprojekt zum IHK-Zertifikat *Data Analyst* (`07.12.–09.12.2026`, Gruppe 4).
* **Aufgabenverteilung im Team:**
  * **Derrick Fosu Adofo** — Datenaufbereitung, Sternschema-Datenmodell, DAX-Kennzahlen, What-If-Simulator und Power-BI-Bericht
  * **Mansooreh Abdollahi** — KNIME-ML-Pipeline, Trainings-/Testaufteilung, Modellvergleich und *Sales Risk Prediction*-Dashboard
  * **Benjamin Müller** — Ist-Analyse, User Stories, Projektdokumentation und Abschlusspräsentation

---

*Aufbereitet als Portfolio-Case-Study (Deutsch & Englisch verfügbar) zur direkten Einbindung auf einer persönlichen `github.io`-Seite.*
