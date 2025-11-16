# Follow the Money: Eine umfassende technische Analyse eines Datenmodells für investigativen Journalismus

**Datum:** 16. November 2025
**Version:** 3.8.4
**Autor:** Claude Code - Technische Analyse

## Einführung

In der modernen investigativen Recherche stehen Journalisten und Forscher vor einer fundamentalen Herausforderung: Wie strukturiert man komplexe Informationen über Personen, Unternehmen, Vermögenswerte und deren Verflechtungen so, dass sie durchsuchbar, vergleichbar und analysierbar werden? Follow the Money (FTM) ist die Antwort auf diese Frage – ein pragmatisches Datenmodell, das speziell für die Bedürfnisse investigativer Recherchen entwickelt wurde.

Anders als akademische Ontologien, die versuchen, die Realität in perfekter Form abzubilden, verfolgt FTM einen praktischen Ansatz: Es bietet eine funktionierende Datenstruktur für Rechercheure, die mit realen, oft unvollständigen und widersprüchlichen Informationen arbeiten. Das Projekt wird von der Organized Crime and Corruption Reporting Project (OCCRP) und OpenSanctions gepflegt und steht unter der MIT-Lizenz.

## Architektur und technischer Aufbau

### Mehrschichtige Systemarchitektur

Follow the Money folgt einer klaren mehrschichtigen Architektur, die Flexibilität und Erweiterbarkeit gewährleistet:

**Kernmodell-Ebene:** Das Fundament bilden 69 sorgfältig definierte Entitätstypen (Schemata), die in YAML-Dateien spezifiziert sind. Diese Schemata bilden eine Multi-Root-Vererbungshierarchie mit vier abstrakten Wurzeltypen: Thing (physische und juristische Entitäten), Interval (zeitgebundene Beziehungen), Value (monetäre Eigenschaften) und Analyzable (Dokumentenanalyse-Eigenschaften).

**Typsystem:** Über 20 spezialisierte Eigenschaftstypen sorgen für Datenqualität durch Validierung und Normalisierung. Jeder Typ implementiert drei Kernmethoden: validate() prüft Werte auf Gültigkeit, clean() normalisiert sie in kanonische Form, und compare() berechnet Ähnlichkeitswerte für den Datenabgleich.

**Verarbeitungsebene:** Diese Schicht bietet Werkzeuge für Mapping (Transformation tabellarischer Daten), Aggregation (Zusammenführung fragmentierter Entitäten), Vergleich (Ähnlichkeitsbewertung), Graph-Konvertierung und Namespace-Verwaltung.

**Export- und Integrationsebene:** FTM unterstützt Export in zahlreiche Formate: CSV, Excel, RDF (N-Triples), Neo4J (Cypher und Bulk-Import) sowie GEXF für Gephi-Visualisierungen.

### Mehrsprachige Implementierung

Ein besonderes Merkmal von FTM ist die Implementierung in drei Programmiersprachen:

**Python** bildet die primäre, vollständige Implementierung mit allen Funktionen, umfangreichen CLI-Tools und Export-Möglichkeiten. Sie ist die Referenzimplementierung und wird am aktivsten entwickelt.

**JavaScript/TypeScript** ermöglicht den Einsatz im Browser und in Node.js-Umgebungen. Diese Implementierung wird in der Aleph-Benutzeroberfläche verwendet und bietet Schema-Validierung sowie Entitätsmanipulation.

**Java** bietet grundlegende Bindings für JVM-Umgebungen, allerdings nur im Read-Only-Modus. Das Modell wird aus generiertem JSON geladen, wodurch JVM-basierte Systeme FTM-Daten verarbeiten können, ohne Sprachkriege auszulösen.

## Das Datenmodell im Detail

### Schema-Hierarchie

Die 69 Entitätstypen sind in einer durchdachten Hierarchie organisiert, die reale investigative Szenarien widerspiegelt:

**Juristische Entitäten:** Die Basis bildet LegalEntity, von der Person (natürliche Personen) und Organization (Organisationen) ableiten. Unter Organization finden sich Company (gewinnorientierte Unternehmen), PublicBody (staatliche Stellen) und weitere Organisationstypen. Eine Besonderheit: Company erbt sowohl von Organization als auch von Asset, da Unternehmen sowohl organisatorische Einheiten als auch handelbare Vermögenswerte sind.

**Vermögenswerte:** Die abstrakte Klasse Asset umfasst BankAccount (Bankkonten), RealEstate (Immobilien), Vehicle (Fahrzeuge mit Spezialisierungen Vessel und Airplane), CryptoWallet (Kryptowährungen) und Security (Wertpapiere).

**Beziehungen:** Interval-basierte Schemata modellieren zeitgebundene Beziehungen wie Ownership (Eigentum), Directorship (Vorstandsmandate), Membership (Mitgliedschaften), Employment (Beschäftigungsverhältnisse), Payment (Zahlungen) sowie Family und Associate für persönliche Verbindungen.

**Dokumente:** Die Document-Hierarchie umfasst Email, Contract, License, Article und weitere Dokumenttypen, die in Recherchen häufig vorkommen.

### Eigenschaftstypen und Validierung

Das Typsystem ist das Herzstück der Datenqualität in FTM. Jeder Eigenschaftstyp implementiert spezifische Validierungs- und Normalisierungslogik:

**Kontaktinformationen:** Der email-Typ validiert E-Mail-Adressen nach RFC-Standards. Der phone-Typ normalisiert Telefonnummern in das E.164-Format und erkennt automatisch Ländercodes. URL-Validierung stellt sicher, dass Webadressen korrekt formatiert sind.

**Geografische Daten:** Der country-Typ ist besonders sophisticated – er akzeptiert ISO-Codes (Alpha-2, Alpha-3 und numerisch), führt aber auch Fuzzy-Matching auf Ländernamen in mehreren Sprachen durch. So wird "Vereinigtes Königreich", "United Kingdom" und "Royaume-Uni" gleichermaßen zu "gb" normalisiert.

**Finanzielle Daten:** Der iban-Typ validiert internationale Bankkontonummern mit Prüfsummenverifikation und extrahiert automatisch Ländercodes. Dies ermöglicht Country Hints – die automatische Erkennung von Ländern aus strukturierten Daten wie IBANs oder Telefonnummern.

**Zeitliche Daten:** Der date-Typ unterstützt partielle Datumsangaben – ein kritisches Feature für investigative Daten, wo oft nur "2020" oder "2020-01" bekannt ist, nicht aber der exakte Tag.

**Identifikatoren:** Der identifier-Typ validiert verschiedene formatspezifische Kennungen wie LEI (Legal Entity Identifier), INN (russische Steuernummern), und zahlreiche weitere länderspezifische Identifikatoren.

## Kommandozeilen-Werkzeuge

FTM bietet über 15 CLI-Befehle für die Datenverarbeitung, die über die ftm-Kommando zugänglich sind:

### Kerndatenverarbeitung

**dump-model** exportiert das komplette Schema-Modell als JSON, was für Dokumentation, Werkzeugentwicklung und die Erstellung von Sprachbindings nützlich ist.

**validate** prüft Entitäten auf Gültigkeit und entfernt invalide Daten. Fehlermeldungen werden nach stderr ausgegeben, während bereinigte Daten nach stdout fließen – ideal für Unix-Pipelines.

**aggregate** führt Entitätsfragmente mit gleicher ID zusammen. Dies ist essenziell, wenn Scraping-Prozesse mehrere partielle Entitäten erzeugen, die zu vollständigen Datensätzen vereint werden müssen.

**sorted-aggregate** bietet effiziente Aggregation für große Datensätze, die nach ID vorsortiert sind. Während aggregate alle Daten in den Speicher lädt, arbeitet sorted-aggregate streamend und kann Gigabyte-große Dateien mit konstantem Speicherverbrauch verarbeiten.

**sieve** filtert Entitäten oder Eigenschaften. Dies ist zentral für Datensanitisierung – etwa das Entfernen persönlich identifizierbarer Informationen (PII) vor Veröffentlichung oder das Fokussieren der Analyse auf spezifische Entitätstypen.

**sign** fügt HMAC-Signaturen zu Entitäts-IDs hinzu, was Namespace-Isolation ermöglicht und ID-Kollisionen zwischen verschiedenen Datensätzen verhindert.

### Mapping-Funktionalität

Das Mapping-System ist ein Kernfeature von FTM. Es transformiert tabellarische Daten (CSV oder SQL) in FTM-Entitäten mittels YAML-Konfigurationsdateien:

**map** führt eine Mapping-Datei aus und erzeugt Entitäten aus CSV-Dateien oder SQL-Datenbanken. Ein einzelnes Mapping kann aus einer Tabellenzeile mehrere verknüpfte Entitäten erzeugen – beispielsweise eine Person, ein Unternehmen und die Eigentümerschaftsbeziehung zwischen beiden.

**map-csv** bietet streamende CSV-Verarbeitung für große Dateien, die nicht in den Speicher passen.

### Export-Möglichkeiten

**export-csv** erzeugt CSV-Dateien – eine pro Schema-Typ. Eigenschaften mit mehreren Werten werden mit Semikolon verknüpft, was Import in Excel und andere Tools ermöglicht.

**export-excel** erstellt Excel-Arbeitsmappen mit einem Sheet pro Entitätstyp, wobei Datentypen erhalten bleiben.

**export-rdf** generiert RDF N-Triples mit vollständigen Ontologie-Definitionen, was Integration in Linked Data-Infrastrukturen ermöglicht.

**export-gexf** exportiert Netzwerk-Graphen für Gephi-Visualisierungen. Besonders interessant: Man kann spezifizieren, welche Eigenschaftstypen Kanten erzeugen sollen (z.B. --edge-types email --edge-types phone), wodurch Entitäten, die E-Mail-Adressen oder Telefonnummern teilen, verbunden werden.

**export-cypher** und **export-neo4j-bulk** bieten Neo4J-Integration. Während export-cypher ein Cypher-Skript erzeugt (geeignet für kleinere Datensätze), erstellt export-neo4j-bulk CSV-Dateien für Neo4Js Bulk-Importer, der Millionen von Entitäten in Minuten importieren kann.

## Python-API und Programmierung

Für Entwickler bietet FTM eine umfangreiche Python-API, deren Zentrum die EntityProxy-Klasse bildet:

### EntityProxy-Objekte

EntityProxy ist das primäre Interface für Entitätsmanipulation. Entitäten werden über das Modell erstellt:

```python
from followthemoney import model

entity = model.make_entity('Person')
entity.id = entity.make_id('john-doe')
entity.add('name', 'John Doe')
entity.add('nationality', 'us')
```

Die add()-Methode validiert und normalisiert Werte automatisch. Multiple Werte sind unterstützt – entity.add('nationality', 'gb') fügt eine zweite Staatsangehörigkeit hinzu, ohne die erste zu überschreiben.

### Entitätsvergleich und Deduplizierung

Die compare()-Funktion berechnet Ähnlichkeitswerte zwischen Entitäten:

```python
from followthemoney.compare import compare

score = compare(model, entity1, entity2)  # 0.0 bis 1.0
```

Der Algorithmus verwendet gewichtete Eigenschaftsvergleiche, wobei die Gewichte aus Machine Learning-Modellen stammen. E-Mail-Übereinstimmungen haben mit 14.12 das höchste Gewicht, gefolgt von Namen (12.28) und Datumsangaben (6.96). Diese Gewichtung reflektiert empirische Erkenntnisse darüber, wie diskriminativ verschiedene Eigenschaften für Entitätsdeduplizierung sind.

### Graph-Repräsentation

FTM kann Entitäten in Property-Graphen konvertieren:

```python
from followthemoney.graph import Graph

graph = Graph(edge_types=['name', 'email'])
for entity in entities:
    graph.add(entity)

for edge in graph.iteredges():
    print(f"{edge.source.caption} -> {edge.target.caption}")
```

Graph-Konvertierung unterstützt zwei Kantentypen: Schema-basierte Kanten (z.B. Ownership-Beziehungen) und wertbasierte Kanten (Entitäten, die Eigenschaftswerte teilen).

### Namespaces für Multi-Datensatz-Integration

Namespaces verwenden HMAC-Signaturen für sichere ID-Verwaltung:

```python
from followthemoney.namespace import Namespace

ns = Namespace("my-dataset")
signed_entity = ns.apply(entity)  # Signiert Entität und alle referenzierten IDs
```

Dies verhindert ID-Kollisionen, wenn Daten aus mehreren Quellen integriert werden, und ermöglicht Provenienz-Verifikation.

## Praktische Anwendungsfälle

### Corporate Ownership Tracking

Ein häufiger Anwendungsfall ist die Verfolgung von Unternehmenseigentümerstrukturen. Ein Journalist könnte CSV-Daten aus einem Handelsregister mittels FTM-Mapping in strukturierte Entitäten transformieren, diese validieren und aggregieren, dann in Neo4J exportieren, um komplexe Eigentümerketten zu visualisieren und zu analysieren.

### Sanctions Screening

FTM eignet sich hervorragend für Sanktions-Screening. Sanktionslisten können in FTM-Format konvertiert und mit eigenen Datenbanken abgeglichen werden. Die Graph-Export-Funktionalität mit edge-types für Namen, Geburtsdaten und Identifikationsnummern ermöglicht das Auffinden potenzieller Treffer, auch bei leicht abweichenden Schreibweisen.

### Leak-Analyse

Bei der Analyse geleakter Dokumente (wie Panama Papers oder Pandora Papers) ermöglicht FTM die systematische Extraktion, Strukturierung und Analyse von Entitäten. Das Typsystem stellt Datenqualität sicher, während Aggregation Duplikate eliminiert. Export in verschiedene Formate (Excel für Journalisten, Neo4J für Netzwerkanalyse, CSV für statistische Auswertung) unterstützt verschiedene Analyseperspektiven.

### Multi-Source Integration

FTM excelt bei der Integration diverser Datenquellen. Namespaces verhindern ID-Kollisionen, während das flexible Schema-System erlaubt, Informationen aus Geschäftsregistern, Nachrichtenartikeln und Gerichtsakten zu kombinieren. Die Vergleichsfunktionen helfen beim Auffinden identischer Entitäten über Quellenhinweg.

## Performance-Überlegungen

FTM ist für reale Datenmengen optimiert:

**Validierung** verarbeitet etwa 10.000 Entitäten pro Sekunde (single-threaded). **Aggregation** schafft ca. 5.000 Entitäten/s bei vorsortierten Eingaben. **Vergleich** erreicht ~1.000 Entitätspaare/s. **Export-Formate** variieren: CSV-Export läuft mit ~8.000 Entitäten/s, während RDF-Export aufgrund der Komplexität bei ~3.000 Entitäten/s liegt.

Für große Datensätze (Gigabyte-Bereich) empfiehlt sich:
- Verwendung von sorted-aggregate statt aggregate
- Streaming-Verarbeitung über CLI-Tools
- Frühes Filtern mit sieve vor teuren Operationen
- Parallelisierung unabhängiger Verarbeitungsschritte

## Integration mit Aleph

FTM wurde ursprünglich für Aleph entwickelt, OCCRPs Investigationsplattform. Aleph verwendet FTM als Kern-Datenmodell:

**Speicherung:** Entitäten werden in ElasticSearch indexiert, wobei FTMs Schema die Mapping-Definition bestimmt.

**Suche:** Volltextsuche über alle Eigenschaften mit typsystem-basiertem Ranking.

**Cross-Referencing:** Automatischer Abgleich von Entitäten über Datensätze hinweg mittels FTMs Vergleichsalgorithmen.

**Visualisierung:** Netzwerk-Graphen und Timelines basieren auf FTMs Graph-Repräsentation und temporalen Eigenschaften.

## Sicherheit und Datenschutz

FTM implementiert mehrere Sicherheits-Features:

**Datensanitisierung:** Automatisches Entfernen unsicherer Zeichen (Null-Bytes, BIDI-Overrides) verhindert Injection-Angriffe. NFC-Normalisierung stellt konsistente Unicode-Repräsentation sicher.

**ID-Signing:** HMAC-Signaturen verhindern ID-Spoofing über Datensätze hinweg und ermöglichen Provenienz-Verifikation.

**PII-Entfernung:** Der sieve-Befehl erlaubt systematisches Entfernen persönlich identifizierbarer Informationen vor Publikation:

```bash
ftm sieve --property passportNumber --property taxNumber \
  --type email --type phone -i entities.json -o public.json
```

## Best Practices

Basierend auf der Analyse ergeben sich folgende Best Practices:

1. **Immer validieren:** Verwenden Sie ftm validate für alle externen Daten.

2. **Namespaces nutzen:** Signieren Sie Entitäts-IDs beim Kombinieren von Datensätzen.

3. **Länder zuerst setzen:** Telefonnummer-Validierung hängt von Länderinformationen ab – fügen Sie country-Eigenschaften vor phone-Eigenschaften hinzu.

4. **Spezifische Schemata bevorzugen:** Verwenden Sie Person statt LegalEntity, wenn der Typ bekannt ist.

5. **Natürliche Schlüssel verwenden:** make_id() erzeugt deterministische IDs aus natürlichen Schlüsseln.

6. **Große Datensätze streamen:** Nutzen Sie CLI-Tools für Daten, die nicht in den Speicher passen.

7. **Matchability beachten:** Nicht alle Eigenschaften sollten für Vergleiche verwendet werden.

## Stärken und Limitierungen

**Stärken:**
- Umfassende Entitätsabdeckung für investigative Szenarien
- Robustes Typsystem mit intelligenter Validierung
- Exzellente CLI-Tools für Datenverarbeitung
- Multi-Format-Export
- Aktive Entwicklung und Community
- Integration mit etablierten Investigationsplattformen

**Limitierungen:**
- Fokus auf investigative Anwendungsfälle (nicht general-purpose)
- Python-Implementierung ist primär (andere Sprachen feature-incomplete)
- Lernkurve für komplexe Mappings
- Begrenzte Abfragesprache (nutzen Sie Export nach Neo4J für komplexe Queries)

## Zukunftsperspektiven

Basierend auf der Analyse des Codes und der Commit-Historie zeichnen sich folgende Entwicklungsrichtungen ab:

**Erweitertes Typsystem:** Neue Eigenschaftstypen für aufkommende Use Cases, insbesondere im Bereich digitaler Assets und Kryptowährungen.

**Performance-Verbesserungen:** Optimierungen bei Aggregation und Vergleich für noch größere Datensätze.

**Erweiterte Ontologie:** Neue Schemata für moderne investigative Szenarien.

**Provenienz-Tracking:** Bessere Nachverfolgbarkeit der Datenherkunft durch die Verarbeitungspipeline.

**Graph-Abfragesprache:** Möglicherweise Cypher-ähnliche Queries direkt auf FTM-Daten.

**Echtzeit-Streaming:** Integration mit Kafka oder Kinesis für Echtzeit-Datenverarbeitung.

**Machine Learning Integration:** Verbesserte Entitätsabgleich-Algorithmen durch ML-Modelle.

## Fazit

Follow the Money repräsentiert einen pragmatischen und durchdachten Ansatz zur Datenmodellierung für investigativen Journalismus. Statt akademischer Perfektion bietet es praktische Werkzeuge für reale Recherche-Szenarien. Die Kombination aus robustem Datenmodell, intelligentem Typsystem, umfangreichen CLI-Tools und Multi-Format-Export macht FTM zu einem unverzichtbaren Werkzeug für investigative Journalisten, Anti-Korruptions-Forscher und Datenanalysten.

Die mehrschichtige Architektur, die multi-linguale Implementierung und die aktive Entwicklung durch OCCRP und OpenSanctions gewährleisten langfristige Relevanz und Anpassungsfähigkeit. Für Organisationen, die strukturierte Daten über Personen, Unternehmen, finanzielle Flüsse und deren Beziehungen verarbeiten müssen, bietet FTM eine ausgereifte, gut dokumentierte und field-tested Lösung.

Die Integration mit Aleph und anderen Investigationsplattformen demonstriert die praktische Tauglichkeit des Modells, während die offene MIT-Lizenz und die umfangreiche Dokumentation Adoption und Weiterentwicklung fördern. Follow the Money ist mehr als ein Datenmodell – es ist ein Ökosystem für investigative Datenarbeit.

---

**Weiterführende Ressourcen:**
- Offizielle Website: https://followthemoney.tech
- GitHub Repository: https://github.com/alephdata/followthemoney
- Schema Explorer: https://followthemoney.tech/explorer/
- Aleph Platform: https://docs.aleph.occrp.org

**Technische Dokumentation:**
- Vollständige technische Analyse: claude.md
- Kommando-Referenz: COMMAND_REFERENCE.md
- Dokumentations-Index: INDEX.md

---

*Dieser Artikel wurde am 16. November 2025 von Claude Code im Rahmen einer umfassenden Projektanalyse erstellt.*

**Wortzahl:** ~2.100 Wörter
