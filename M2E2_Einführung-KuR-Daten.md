<!--
author: Canan Hastik und Gudrun Schwenk
email: soda@sammlungen.io

title: SODa BeratungsCamp - Modul 2, Einheit 2
version: v1.0.0
language: DE

icon:     https://raw.githubusercontent.com/chastik/Beratung_Dateityp_Bild/refs/heads/main/SODa-Logo_full.svg

link: https://raw.githubusercontent.com/soda-collections-objects-data-literacy/SODaBeratungsCamp_Modul2/refs/heads/main/soda.css


comment: Dieses Modul führt in die Analyse und Strukturierung von Konservierungs- und Restaurierungsdaten am Beispiel medienarchäologischer Erschließung ein und wurde als Präsenz-Workshop erprobt. Die Workshopmaterialien wurden als OER veröffentlicht.
-->


# SODa BeratungsCamp 

**Modul 2: Analyse und Strukturierung von Konservierungs- und Restaurierungsdaten am Beispiel medienarchäologischer Erschließung**  

Einheit 2: **Analyse und Strukturierung unstrukturierter Konservierungs- und Restaurierungsdaten an medienarchäologischen Beispielen**  

**Dauer:** ~ 35 Min.

---

## Lernziele

Lernende können...

2\.1  unterschiedliche Formen und Quellen von Dokumentationsdaten im Kontext medienarchäologischer Erschließung benennen. (LZ-ID SODa\_03\_001\_0628)

2\.2  konservierungs- und restaurierungsrelevante Informationen in heterogenen und unstrukturierten Datendokumentationen benennen. (LZ-ID SODa\_03\_001\_0629)

2\.3  eigenständig das Metadatenschema für die Dokumentation von Konservierungs- und Restaurierungsmaßnahmen (KuR-MDS) anwenden. (LZ-ID SODa\_03\_003\_0680)

2\.4  eigenständig unstrukturierte Datendokumentationen auf fehlende, mehrdeutige oder nur implizit dokumentierte Informationen analysieren. (LZ-ID SODa\_03\_001\_0630)

2\.5  Herausforderungen bei der Überführung unstrukturierter Dokumentationen in strukturierte Dokumentationen erläutern. (LZ-ID SODa\_03\_001\_0631)

---

## Voraussetzung

*Die Kenntnis des Metadatenschemas für die Dokumentation von Konservierungs- und Restaurierungsmaßnahmen (KuR-MDS) [1] als Werkzeug zur Strukturierung von Konservierungs- und Restaurierungsdaten aus Einheit 1 (M2E1) und Kenntnis der Inhalte aus BeratungsCamp Modul 1: Arbeiten mit strukturierten Daten in der Konservierungs- und Restaurierungsdokumentation - Von der Theorie in die Praxis - erläutern und analysieren, Einheit 2: Einführung in die Grundlagen der Dokumentation von Konservierungs- und Restaurierungsprozessen in wissenschaftlichen Sammlungen [2] sind von Vorteil.*

---

## 2.1 Von der unstrukturierten Dokumentation zu strukturierten Konservierungs- und Restaurierungsdaten (KuR-Daten)

Bei der konservierungs- und restaurierungsbezogenen Arbeit entstehen kontinuierlich Forschungsdaten. Diese können sich auf die materielle Beschaffenheit, den Erhaltungszustand eines Objekts, auf Untersuchungen, durchgeführte Maßnahmen oder auf die dabei getroffenen Entscheidungen beziehen. (Vgl. dazu Modul 1, Einheit 2 [2])

Gleichzeitig können diese Informationen in sehr unterschiedlichen Dokumentationsformaten vorliegen.

---

### Leitfrage 

> Wie gelangen wir von einer bereits vorhandenen unstrukturierten Dokumentation konservierungs- und restaurierungsbezogener Daten zu strukturierten KuR-Daten?

In bestehenden Dokumentationen sind relevante Informationen häufig nicht bereits als einzelne Datenfelder vorhanden. 

Sie können beispielsweise als 

- Fließtexte,
- Abbildungen,
- technische Beschreibungen,
- Projektwebseiten oder
- unterschiedlichen analogen und digitalen Informationsquellen

vorliegen.

Bevor Informationen strukturiert erfasst und modelliert werden können, müssen daher zunächst die relevanten Informationseinheiten identifiziert, voneinander unterschieden und fachlich eingeordnet werden:

Insbesondere **computerbasierte Medien** weisen aufgrund ihrer technischen Komplexität eine große Vielfalt an Informationen und damit verbundenen Informationsquellen auf. 

Informationen zu einem Objekt können sich beispielsweise auf **Hardware, Software, technische Funktionen, Nutzung, Veränderungen, Reparaturen oder Rekonstruktionen** beziehen und über unterschiedliche **analoge und digitale Quellen** verteilt sein.

Hinzu kommt, dass computerbasierte Medien häufig nicht allein durch ihre materielle Substanz bestimmt werden. Für ihr Verständnis und ihre Erhaltung sind ebenso funktionale Zusammenhänge, Software, technische Dokumentationen sowie Wissen über Bedienung und Nutzung relevant. 

Die für eine konservierungs- und restaurierungsbezogene Erschließung benötigten Informationen müssen daher häufig aus verschiedenen Quellen zusammengeführt und in ihrem jeweiligen Zusammenhang bewertet werden.

Das **Beispiel MEGA65** verdeutlicht, wie stark relevante Informationen über unterschiedliche Dokumentationsformate und Plattformen verteilt sein können:

---

### Beispiel: MEGA65 [3]

![MEGA65](assets/mega65.JPG)

> **Abbildung:** © 2015-2025 MEGA Museum of Electronic Games & Art e.V.

---

> - Projektwebseite: [MEGA65 - 8-Bit Computer](https://mega65.org)
>
> - Projektwiki: [MEGA65 Wiki](https://mega65.atlassian.net/wiki/spaces/MEGA65/overview) mit Einführungen in die Grundlagen, Anleitungen, Tutorials, Hilfsprogrammen, Beschreibung der Hardware, Systementwicklung und Archivseiten.
>
> - File Server: [File Host](https://files.mega65.org) für Software Releases aber auch dem [Kompendium](https://files.mega65.org/?id=d668168c-1fef-4560-a530-77e9e237536d)
>
> - Youtube Kanal: [@MEGA65retro](https://www.youtube.com/@MEGA65retro) für Community Videos uvm.
>
> - Discord Server [MEGA65@Discord](https://mega65.org/chat) für Alpha Releases, Diskussionen und Kollaboration
>
> - Forum: [Official MEGA65 support forum @ Forum64](https://mega65.net) das deutschsprachige Community Forum
>
> - GitHub-Repositories: [MEGA65 Open-Source](https://github.com/MEGA65) und [XEMU](https://github.lgb.hu/xemu) für VHDL des MEGA65-Cores, Tools, Emulator usw.
>
> - Alternative Computer / Arcade / Konsolen-Cores kostenlos auf https://cores.mega65.org

---

Stand: 26.11.2026

---

### Eine Dokumentation ist nicht automatisch ein strukturierter Datensatz

Die strukturierte Erschließung beginnt mit der Analyse vorhandener relevanter Informationen, die...

- an unterschiedlichen Orten liegen,
- in unterschiedlichen Formaten vorliegen,
- unterschiedlich detailliert beschrieben sind,
- mehrfach vorkommen,
- nur indirekt aus dem Kontext hervorgehen oder vollständig fehlen.

Die Überführung einer bestehenden Dokumentation in strukturierte KuR-Daten ist daher keine rein formale Übertragung von Informationen in vorgegebene Datenfelder. 
Sie erfordert fachliche Entscheidungen darüber, welche Informationen relevant sind, wie sie voneinander abgegrenzt werden und in welchen Zusammenhängen sie stehen.

---

## 2.2 Weitere medienarchäologische Beispiele

Für die folgende Analyse werden zwei Beispiele aus dem Bereich medienarchäologischer Erschließung betrachtet:

- Circuit Lab – Rave Racer [4] [5] [7]
- MEGA e. V. – T42 / Tennis for Two [6] [9]

Beide Beispiele verdeutlichen, wie unterschiedlich eine medienarchäologische Arbeit und die entsprechende Dokumentation zur Wiederherstellung eines Objektes sein kann.

---

### Beispiel: Rave Racer

Das [Rave Racer Projekt](https://racerprojekt.de/) dokumentiert die historische Aufarbeitung eines zweisitzigen Arcade-Fahrsimulators des japanischen Herstellers Namco aus dem Jahr 1995. Das Gerät wurde dem Circuit Lab 2025 vom Computerspielemuseum als Leihgabe zur Verfügung gestellt und wird im Zusammenhang mit einer technischen Restaurierung an der Burg Giebichenstein Kunsthochschule Halle untersucht und bearbeitet. [4] [5] [7]

**Projektdokumentationen:**

- [Historische Projektdokumentation – Das Rave Racer Projekt](https://racerprojekt.de/) [4]
- [Technische Restaurierungsdokumentation – BURG ARCADE](https://burg-halle.de/burg-arcade/doku.php?id=rave_racer) [7]

**Begleitmaterial:**

- [Rave Racer – Historische und technische Projektdokumentation (PDF)](Begleitmaterialien/M2E2_Begleitmaterial_Rave-Racer.pdf) [8]

Das Beispiel enthält damit Informationen zu unterschiedlichen Bereichen:

- zum Objekt selbst,
- zu seiner Geschichte,
- zu beteiligten Personen und Institutionen,
- zu technischen Eigenschaften,
- zu Untersuchungen,
- zum Restaurierungsprozess,
- sowie zu verschiedenen Formen der Dokumentation.

---

### Beispiel: T42 / Tennis for Two

Beim [Projekt T42 / Tennis for Two](https://www.m-e-g-a.org/research-education/research/t42-tennis-for-two) ging es darum, eine Rekonstruktion (re-creation) aus fragmentarischer Quellenlage herzuleiten. Es lag weder eine umfassende technische Dokumentation vor noch war das Original vorhanden. Aus wenigen heterogenen Informationen mussten technische Funktion, Spiellogik und konkrete Umsetzung erschlossen werden. [6] [9]

**Projektdokumentationen:**

- [T42 – Tennis for Two – Projektdokumentation](https://www.m-e-g-a.org/research-education/research/t42-tennis-for-two) [9]
- [T42 – Tennis for Two – Ausstellung auf der gamescom 2012](https://www.m-e-g-a.org/exhibition/t42-tennis-for-two-with-new-media-gamescom-2012/) [6]

**Begleitmaterial:**

- [T42 – Tennis for Two – Projektdokumentation (PDF)](Begleitmaterialien/M2E2_Begleitmaterial_T42.pdf) [10]

Zur Verfügung standen unter anderem:

- Informationen zur Spiellogik,
- ein Schaltplan des an einem Analogcomputer „gesteckten“ Spiels,
- das Handbuch des verwendeten Analogcomputers sowie
- eine Darstellung beziehungsweise Dokumentation des damaligen Aufbaus am Tag der offenen Tür.

Eine Rekonstruktion (re-creation) schließt Dokumentationslücken nicht dadurch, dass fehlende Informationen einfach ergänzt werden. Sie erzeugt neue Aussagen auf Grundlage vorhandener Quellen, technischer Zusammenhänge und fachspezifischer Interpretation. 

Für eine nachvollziehbare Dokumentation muss deshalb erkennbar bleiben, was überliefert und was rekonstruiert wurde – und worauf die Rekonstruktion beruht.

---

### Fazit: Entstehungs- und Erkenntniskontexte

Die beiden Beispiele zeigen unterschiedliche Ausgangssituationen medienarchäologischer Erschließung:

- Bei **Rave Racer** ist ein materielles Objekt vorhanden, das untersucht und bearbeitet werden kann. Im Verlauf der Arbeit können sich Bauteile und der Zustand des Objekts verändern. Gleichzeitig entstehen neue Informationen zum Objekt, seiner technischen Funktionsweise und zu den durchgeführten Maßnahmen.
 - Bei **T42 / Tennis for Two** ist das ursprüngliche Objekt beziehungsweise der historische Aufbau nicht mehr vorhanden. Die Rekonstruktion basiert deshalb auf fragmentarisch überlieferten Quellen und Interviews, aus denen technische und funktionale Zusammenhänge erschlossen und fehlende Informationen teilweise hergeleitet werden müssen.

Damit unterscheiden sich nicht nur die vorhandenen Informationen, sondern auch deren Entstehungs- und Erkenntniskontexte.

Eine Information kann beispielsweise am vorhandenen Objekt beobachtet, einer historischen Quelle entnommen, während einer Untersuchung erzeugt oder im Zuge einer Rekonstruktion aus anderen Informationen hergeleitet worden sein.

Dabei ist zwischen dem Inhalt einer Information, ihrer Quelle und der Art ihrer Erschließung zu unterscheiden. Auch Unsicherheiten und nicht dokumentierte Informationen müssen als solche erkennbar bleiben.

Für eine strukturierte Konservierungs- und Restaurierungsdokumentation reicht es daher nicht aus, lediglich festzuhalten, welche Information vorliegt. Ebenso relevant ist, woher sie stammt, in welchem Zusammenhang sie entstanden ist und wie sie erschlossen wurde.

> **Strukturierung bedeutet deshalb in diesem Kontext nicht nur, vorhandene Informationen zu ordnen, sondern auch ihre Zusammenhänge und Entstehungskontexte nachvollziehbar zu machen.**

---

## 2.3 Übung: Dokumentation lesen und annotieren

> **Übung: Gruppenarbeit**
>
> **Gruppe 1 und 2: Circuit Lab – Rave Racer**
>
> **Gruppe 3 und 4: MEGA e. V. – T42 / Tennis for Two**
>
> In den beiden vorgestellten Beispielen liegen Informationen zur medienarchäologischen Erschließung in Form von Projektdokumentationen vor.
>
> In der folgenden Übung wird untersucht, welche konservierungs- und restaurierungsrelevanten Informationen in diesen Dokumentationen enthalten sind und wie sie mithilfe des KuR-MDS strukturiert erschlossen werden können.
>
> Jede Gruppe erhält eine kuratierte Zusammenstellung von Website-Screenshots der jeweiligen Projektdokumentationen als Begleitmaterial (PDF) sowie das KuR-MDS [1] als Referenz.
>
> **Begleitmaterialien:**
>
> - Gruppe 1 und 2: [Rave Racer – Historische und technische Projektdokumentation (PDF)](Begleitmaterialien/M2E2_Begleitmaterial_Rave-Racer.pdf) [8]
> - Gruppe 3 und 4: [T42 – Tennis for Two – Projektdokumentation (PDF)](Begleitmaterialien/M2E2_Begleitmaterial_T42.pdf) [10]
>
> Die Quellen-, Rechte- und Lizenzangaben sind den Deckblättern der Begleitmaterialien zu entnehmen.
>
> **Arbeitsauftrag:**>
> **Arbeitsauftrag:**
>
> - Identifiziert ausgewählte konservierungs- und restaurierungsrelevante Informationen in der Dokumentation.
>
> - Ordnet diese Informationen geeigneten Metadatenelementen des KuR-MDS [1] zu.
>
> - Haltet die jeweilige Quellenstelle sowie fehlende, mehrdeutige oder nur implizit dokumentierte Informationen fest.
>
> - Identifiziert mindestens eine dokumentierte Maßnahme oder einen für die Erschließung relevanten Vorgang, der in Einheit 3 weiterbearbeitet werden kann.
>
> **Leitfragen:**
>
> - Welche Aussagen stammen unmittelbar aus einer Quelle – und welche Aussagen entstehen erst durch fachliche Interpretation und Rekonstruktion?
>
> - Welche Informationen sind vorhanden und wie können wir sie mithilfe des KuR-MDS strukturieren?
>
> - Welche Informationen fehlen oder lassen sich nicht eindeutig zuordnen?
>
> - Welche Zusammenhänge zwischen den Informationen lassen sich erkennen?
>
> Haltet eure Annotationsergebnisse für die anschließende gemeinsame Auswertung und die Weiterbearbeitung in Einheit 3 fest.
>
> Dauer: ca. 20 Min.

---

## 2.4 Vergleich und gemeinsame Auswertung

Nach der Annotation werden die Ergebnisse der vier Gruppen gemeinsam betrachtet. Dabei geht es nicht darum, eine „richtige“ Annotation festzulegen, sondern unterschiedliche Zuordnungen, Informationslagen und Interpretationen sichtbar zu machen.

Zunächst vergleichen jeweils die beiden Gruppen, die dasselbe Beispiel bearbeitet haben, ihre Ergebnisse.

>
> Gemeinsame Auswertung:
>
> - Welche Informationen habt ihr identifiziert und welchen Elementen des KuR-MDS [1] habt ihr sie zugeordnet?
> 
> - Wo unterscheiden sich die Annotationen der beiden Gruppen?
> 
> Dauer: ca. 5 Min.


---

> Anschließend werden die beiden Beispiele miteinander verglichen.
>
> Diskussion und Vergleich im Plenum:
>
> - Welche Informationen ließen sich unmittelbar aus der Dokumentation entnehmen?
>
> - Wo war fachliche Interpretation notwendig?
>
> - Wo wurden Informationen aus anderen Informationen oder Quellen hergeleitet bzw. rekonstruiert?
>
> - Welche Informationen ließen sich mit dem KuR-MDS eindeutig strukturieren und wo entstanden Schwierigkeiten?
>
> - Welche für eine strukturierte Dokumentation relevanten Informationen fehlten?
>
> - Welche Beziehungen zwischen Objekten, Personen, Maßnahmen und weiteren Vorgängen wurden in den Dokumentationen sichtbar?
> 
> Dauer: ca. 5 Min.

---

**Fazit:**

> Strukturierung bedeutet nicht nur, Informationen Kategorien zuzuordnen. Sie erfordert auch, den Kontext der Informationen, ihre Herkunft und die Beziehungen zwischen den Informationen nachvollziehbar zu machen.
>
> Die Zuordnung zu Metadatenelementen stellt dabei einen ersten Schritt der strukturierten Erschließung dar.
>
> In Einheit 3 wird darauf aufbauend untersucht, wie die identifizierten Informationen und ihre Beziehungen in einem ereignisorientierten Datenmodell erfasst und miteinander verknüpft werden können.
>
> Die Annotationsergebnisse aus Einheit 2 bilden hierfür die Arbeitsgrundlage.
 
---

## Quellenangaben

[1] NFDI4Objects. (o. D.). Metadatenschema für die Dokumentation von Konservierungs- und Restaurierungsmaßnahmen (Conservation Metadata Schema oder kurz KuR-MDS), Version 1.0. Conservation Data Framework Online Portal. https://nfdi4objects.github.io/n4o_conservation_data_framework/conservation-metadataschema/ (Stand: 26.11.2026)

[2] Hastik, C., & Schwenk, G. A. (2025, Dezember 5). SODaBeratungsCamp: Modul 1. Zenodo. https://doi.org/10.5281/zenodo.17832837

[3] MEGA Museum of Electronic Games & Art e. V. (2025). MEGA65 – 8-Bit Computer. https://mega65.org/ (Stand: 26.11.2026)

[4] Vonderau, P. (2026). Das Rave Racer Projekt (Version 1) [Projektseite]. Circuit Lab, Martin-Luther-Universität Halle-Wittenberg. https://racerprojekt.de/ (Stand: 26.11.2026)

[5] Vonderau, P. (2026). Das Rave Racer-Projekt [PDF-Dokument]. https://freight.cargo.site/m/U2830101419319042979569528337755/Rave-Racer-Web-Vonderau.pdf (Stand: 26.11.2026)

[6] MEGA Museum of Electronic Games & Art e. V. (o. D.). T42: Tennis For Two with New Media @ gamescom 2012 [Ausstellungsseite]. https://www.m-e-g-a.org/exhibition/t42-tennis-for-two-with-new-media-gamescom-2012/ (Stand: 26.11.2026)

[7] Burg Giebichenstein Kunsthochschule Halle. (2026). Rave Racer (Namco, 1995) [Technische Restaurierungsdokumentation]. BURG ARCADE. https://burg-halle.de/burg-arcade/doku.php?id=rave_racer (Stand: 30.11.2026)

[8] SODa. (2026). Das Rave Racer Projekt – Historische und technische Projektdokumentation [Kuratierte Zusammenstellung von Website-Screenshots]. Begleitmaterial zum SODa BeratungsCamp, Modul 2, Einheit 2. [PDF](Begleitmaterialien/M2E2_Begleitmaterial_Rave-Racer.pdf)

[9] MEGA Museum of Electronic Games & Art e. V. (o. D.). T42 – Tennis for Two [Projektdokumentation]. https://www.m-e-g-a.org/research-education/research/t42-tennis-for-two (Stand: 30.11.2026)

[10] SODa. (2026). T42 – Tennis for Two – Historische und technische Projektdokumentation [Kuratierte Zusammenstellung von Website-Screenshots]. Begleitmaterial zum SODa BeratungsCamp, Modul 2, Einheit 2. [PDF](Begleitmaterialien/M2E2_Begleitmaterial_T42.pdf)

---

### Metadaten

author: Canan Hastik

orcid: https://orcid.org/0000-0003-1729-4642

email: c.hastik@igsd-ev.de

author: Gudrun Schwenk

orcid: https://orcid.org/0009-0002-3156-8339

email: g.schwenk@igsd-ev.de

sessiontitle: Analyse und Strukturierung von Konservierungs- und Restaurierungsdaten am Beispiel medienarchäologischer Erschließung

sessionnumber: 2

unittitle: Analyse und Strukturierung unstrukturierter Konservierungs- und Restaurierungsdaten an medienarchäologischen Beispielen

unitnumber: 2  

duration unit: 35 Minuten (PT35M)

rights: CC-BY 4.0

rights description: Dieses Material steht, sofern nicht anders angegeben, unter der Lizenz Creative Commons Attribution 4.0 International. Inhalte Dritter und die in den Begleitmaterialien wiedergegebenen Originalinhalte sind von dieser Lizenz ausgenommen und unterliegen den jeweils ausgewiesenen Rechte- und Lizenzbestimmungen.

rights link: https://creativecommons.org/licenses/by/4.0/

SODaformat: SODa Workshop

SODagestaltungsprinzip: Forschendes Lernen

classification: Forschende, Sammlungsleitende und -betreuende. Technisches admin Personal, Hilfskräfte, Interessierte

classification description: basierend auf SODaPersonas-Beschreibungen, Reichert R., Hastik, C., Gnyp, A., Markert, M., & Tharandt, L. (2025). SODa Personas. Zenodo. https://doi.org/10.5281/zenodo.15574575

mediatype: Text (mit referenzierten Multimedia-Inhalten)

additional mediatype: Still Image

technical format: Markdown mit LiaScript-Erweiterungen

additional technical format: jpeg (eingebettete Grafik)

file format: .md | MIME: text/markdown, image/jpeg

software: LiaScript

runtime environment: https://liascript.github.io

keywords: sammlungsbezogenes Forschungsdatenmanagement; Konservierung; Restaurierung; Dokumentation

references:

type: Image

title: mega65.JPG

url: https://github.com/soda-collections-objects-data-literacy/SODaBeratungsCamp_Modul2/blob/main/assets/mega65.JPG

format: image/jpg

type: Webseite

title: MEGA65 - 8-Bit Computer

url: https://mega65.org/

format: text/html

type: Wiki (Webseite)

title: MEGA65 Wiki

url: https://mega65.atlassian.net/wiki/spaces/MEGA65/overview

format: text/html

type: Webseite (Plattform / Dateiarchiv) 

title: MEGA65 Filehost

url: https://files.mega65.org/html/main.php

format: text/html

type: Buch / Handbuch (Dateieintrag im Filehost)

title: MEGA65-Book

url: https://files.mega65.org/html/main.php?id=d668168c-1fef-4560-a530-77e9e237536d

format: text/html

type: Videokanal (YouTube-Kanal)

title: MEGA65

url: https://www.youtube.com/@MEGA65retro

format: text/html

type: Community-Plattform (Discord-Server)

title: MEGA65 Discord Server

url: https://discord.com/invite/5DNvESf

format: text/html

type: Forenbereich (Board)

title: MEGA65 (Forum64, Bereich „MEGA65“)

url: https://www.forum64.de/index.php?board/457-mega65/&l=2

format: text/html

type: Software-Organisation (GitHub-Organisation mit Repositories)

title: MEGA65 (MEGA65 Open-Source Retro Computer)

url: https://github.com/MEGA65

format: text/html

type: Software (Downloadseite eines Emulators)

title: Xemu Download Page

url: https://github.lgb.hu/xemu/

format: text/html

type: Webseite (Übersichtsliste)

title: Computer Core Overview

url: https://kugelblitz360.github.io/m65-altcores/

format: text/html

type: Webseite (Historische Projektdokumentation)

title: Das Rave Racer Projekt

url: https://racerprojekt.de

format: text/html

type: Wiki (Technische Projektdokumentation)

title: Rave Racer (Namco, 1995) – BURG ARCADE

url: https://burg-halle.de/burg-arcade/doku.php?id=rave_racer

format: text/html

type: Webseite (Online-Projektdokumentation)

title: T42 – Tennis for Two

url: https://www.m-e-g-a.org/research-education/research/t42-tennis-for-two

format: text/html

type: PDF-Dokument (Didaktisches Begleitmaterial)

title: Rave Racer – Historische und technische Projektdokumentation

url: https://github.com/soda-collections-objects-data-literacy/SODaBeratungsCamp_Modul2/blob/main/Begleitmaterialien/M2E2_Begleitmaterial_Rave-Racer.pdf

format: application/pdf

type: PDF-Dokument (Didaktisches Begleitmaterial)

title: T42 – Tennis for Two – Historische und technische Projektdokumentation

url: https://github.com/soda-collections-objects-data-literacy/SODaBeratungsCamp_Modul2/blob/main/Begleitmaterialien/M2E2_Begleitmaterial_T42.pdf

format: application/pdf
