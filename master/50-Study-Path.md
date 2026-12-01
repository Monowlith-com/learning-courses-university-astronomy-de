---
document_id: university_astronomy_de:studienweg
series_id: university_astronomy_de:_index
series_part: 95
document_version: "1.0.4"
created: '2026-11-27'
updated: "2026-12-01"
title: Studienweg – Astronomie
author: Stephan Kühn
document_type: Studienweg
project_name: Learning Courses
course: astronomie
language: de
group: Studienweg
study_level: Bachelor
study_role: Orientierung
categories:
- Bildung/Lernkurse
- Hochschule/Astronomie
keywords:
- Astronomie
website: https://monowlith.com
github: https://github.com/monowlith-com/learning-courses-university-astronomy-de
license: CC BY-NC-SA 4.0 International
---

# Studienweg – Astronomie {#studienweg}

## Vorbereitung {#S1}

Wiederhole trigonometrische Funktionen, logarithmische Skalen, Ableitungen, Integrale, Newtonsche Mechanik und Unsicherheitsrechnung. Nutze SI-Einheiten; schreibe bei jeder Rechnung Modellannahmen und Einheiten auf.

### Eingangskompetenzen: diagnostischer Selbsttest

Bearbeite die folgenden sechs Aufgaben ohne Musterlösung. Kontrolliere nicht nur das Ergebnis, sondern auch Einheiten und Begründung. Die Einstiegsdiagnose prüft Stichproben; vertiefte Physikkenntnisse (Mechanik, Elektrodynamik, Thermodynamik, Quantenmechanik), Analysis, lineare Algebra, Statistik und Programmierung werden für den Master-Teil vorausgesetzt. Sie sind nicht vollständig Gegenstand dieses Astronomiekurses.

1. **Mechanik:** Ein Satellit bewegt sich auf einer Kreisbahn um eine Masse $M$. Wie ändert sich seine Geschwindigkeit $v=\sqrt{GM/r}$ bei vierfachem Radius? Leite die Beziehung aus der Zentripetalbeschleunigung her. Wiederholung: [M1-L3](30-M01-L03.md).
2. **Analysis:** Löse $dy/dt=-2y$ mit $y(0)=3$ (Zeit in Sekunden, Koeffizient in s$^{-1}$). Wiederholung: [M14-L1](30-M14-L01.md).
3. **Lineare Algebra:** Bestimme die Eigenwerte der symmetrischen Matrix mit Zeilen (2, 1) und (1, 2). Warum ist ein Eigenvektor nur bis auf Skalierung festgelegt? Wiederhole Matrixrechnung und Eigenwertprobleme vor [M14](30-M14-L01.md).
4. **Elektrodynamik und Quantenphysik:** Welche Energie in eV hat ein Photon mit 500 nm Wellenlänge? Verwende $E=hc/\lambda$, $h=6.62607015\times10^{-34}$ J s, $c=299792458$ m/s und $1\,\mathrm{eV}=1.602176634\times10^{-19}$ J. Wiederholung: [M2-L2](30-M02-L02.md), [M12-L1](30-M12-L01.md). Maxwell-Gleichungen und quantenmechanische Zustände zusätzlich in einem Physikgrundkurs vertiefen.
5. **Statistik:** Zwei unabhängige Messungen haben Standardunsicherheiten 3 und 4 in derselben Einheit. Wie groß ist die Standardunsicherheit ihrer Summe? Wiederholung: [M3-L3](30-M03-L03.md), [M14-L4](30-M14-L04.md).
6. **Numerik und Programmierung:** Implementiere zwei Euler-Schritte für $dy/dt=-2y$, $y(0)=3$, $\Delta t=0.1$ s. Vergleiche das Ergebnis bei 0.2 s mit der exakten Lösung aus Aufgabe 2. Wiederholung: [M14-L1](30-M14-L01.md). Notiere Eingaben, Rechenweg und Ausgabe in einer reproduzierbaren Datei.

**Lösungskontrolle:** 1. $GM/r^2=v^2/r$, daher halbiert sich $v$. 2. $y=3e^{-2t}$. 3. Eigenwerte 1 und 3; aus Linearität folgt, dass jedes nichtnull Vielfache eines Eigenvektors dieselbe Eigenwertgleichung erfüllt. 4. Etwa 2.48 eV. 5. $\sqrt{3^2+4^2}=5$. 6. $y_1=2.4$, $y_2=1.92$; exakt $3e^{-0.4}\approx2.011$, absoluter Fehler etwa 0.091.

**Auswertung:** Ordne jede Aufgabe als selbstständig gelöst, mit Hilfe gelöst oder noch offen ein. Wiederhole offene Grundlagen vor dem verlinkten Modul; löse danach eine Variante mit anderen Werten. Fehlende Kompetenzen in Elektrodynamik, Quantenmechanik und experimenteller Physik durch geeignete Hochschulgrundkurse und Praktika ergänzen. Die genannten Themen orientieren sich an typischen Eingangsvoraussetzungen (z. B. Potsdam), stellen aber weder eine vollständige Eignungsprüfung noch einen Zulassungs- oder Leistungspunktenachweis dar.

## Empfohlene Reihenfolge {#S2}

- [M1 – Himmelsgeometrie und Dynamik](30-M01-L01.md) · 12–18 Stunden; drei Lektionen, Vertiefungslektüre und Selbstkontrolle.
- [M2 – Strahlung und Spektren](30-M02-L01.md) · 12–18 Stunden; drei Lektionen, Vertiefungslektüre und Selbstkontrolle.
- [M3 – Beobachtung und Daten](30-M03-L01.md) · 12–18 Stunden; drei Lektionen, Vertiefungslektüre und Selbstkontrolle.
- [M4 – Planetensysteme](30-M04-L01.md) · 12–18 Stunden; drei Lektionen, Vertiefungslektüre und Selbstkontrolle.
- [M5 – Sterne](30-M05-L01.md) · 12–18 Stunden; drei Lektionen, Vertiefungslektüre und Selbstkontrolle.
- [M6 – Interstellares Medium und Galaxien](30-M06-L01.md) · 12–18 Stunden; drei Lektionen, Vertiefungslektüre und Selbstkontrolle.
- [M7 – Kosmologie](30-M07-L01.md) · 12–18 Stunden; drei Lektionen, Vertiefungslektüre und Selbstkontrolle.
- [M8 – Vertiefung und Synthese](30-M08-L01.md) · 12–18 Stunden; drei Lektionen, Vertiefungslektüre und Selbstkontrolle.

- [M9 – Himmelsmechanik und Planetendynamik](30-M09-L01.md) · Bachelor-Wahlpflicht
- [M10 – Astrobiologie und Habitabilität](30-M10-L01.md) · Bachelor-Wahlpflicht
- [M11 – Beobachtungsdaten und Astroinformatik](30-M11-L01.md) · Bachelor-Wahlpflicht
- [M12 – Strahlungsprozesse und Strahlungstransport](30-M12-L01.md) · Bachelor–Master-Übergang
- [M13 – Astrophysikalische Fluide und Plasmen](30-M13-L01.md) · Bachelor–Master-Übergang
- [M14 – Numerische Methoden und statistische Inferenz](30-M14-L01.md) · Bachelor–Master-Übergang
- [M15 – Sonnen- und Sternphysik](30-M15-L01.md) · Master-Vertiefung
- [M16 – Planetare Physik und Exoplanetenatmosphären](30-M16-L01.md) · Master-Vertiefung
- [M17 – Interstellares Medium und Sternentstehung](30-M17-L01.md) · Master-Vertiefung
- [M18 – Galaxiendynamik und Galaxienentwicklung](30-M18-L01.md) · Master-Vertiefung
- [M19 – Relativistische Kosmologie und Strukturbildung](30-M19-L01.md) · Master-Vertiefung
- [M20 – Fortgeschrittene astronomische Instrumentierung](30-M20-L01.md) · Master-Vertiefung
- [M21 – Kompakte Objekte und Hochenergieastrophysik](30-M21-L01.md) · Master-Vertiefung
- [M22 – Reproduzierbares Forschungsprojekt](30-M22-L01.md) · Forschungsprojekt

## Selbstprüfung und Grenzen {#S3}

Löse Aufgaben zunächst ohne Musterlösung. Wiederhole falsche Antworten mit geänderten Zahlenwerten; kontrolliere Dimensionen und Grenzfälle. Erstelle in M8 einen kurzen Bericht mit Daten, Annahmen, Rechenweg, Unsicherheit und alternativen Erklärungen. Simulationsarbeit ist keine beaufsichtigte Beobachtungspraxis. Weitere Universitätsmodule und Laborarbeit sind für einen vollständigen Studiengang erforderlich.

## Curriculare Orientierung {#S4}

- [Universität Bonn – Modulhandbuch B.Sc. Physik WS 2026/27](https://www.physik-astro.uni-bonn.de/de/studium/downloads/pruefungsordnungen-und-modulhandbuecher/bsphysik2_handbuch.pdf) · S. 3–7 / pp. 3–7; astro121–123; Strukturvergleich, kein Gleichwertigkeitsnachweis · Zuletzt abgerufen: 2026-11-27
- [University of Edinburgh – Astrophysics BSc Hons 2026/27](https://www.drps.ed.ac.uk/26-27/dpt/utasphb.htm) · Years 1, 3, 4; Strukturvergleich, kein Gleichwertigkeitsnachweis · Zuletzt abgerufen: 2026-11-29
- [University of Edinburgh – Observational Astronomy](https://www.drps.ed.ac.uk/26-27/dpt/cxphys09059.htm) · PHYS09059, syllabus/outcomes; Strukturvergleich, kein Gleichwertigkeitsnachweis · Zuletzt abgerufen: 2026-11-29
- [University of Edinburgh – Stars and Planets](https://www.drps.ed.ac.uk/26-27/dpt/cxphys10111.htm) · PHYS10111, summary/outcomes; Strukturvergleich, kein Gleichwertigkeitsnachweis · Zuletzt abgerufen: 2026-11-29
- [University of Edinburgh – Galaxies and Cosmology](https://www.drps.ed.ac.uk/26-27/dpt/cxphys10112.htm) · PHYS10112, description/outcomes; Strukturvergleich, kein Gleichwertigkeitsnachweis · Zuletzt abgerufen: 2026-11-29

- [Astrophysics Network Potsdam – Information for prospective students](https://taurus.astro.physik.uni-potsdam.de/en/information-prospective-students) · Bachelor program in Physics; Master’s program in Astrophysics: prerequisite knowledge and laboratory work · Zuletzt abgerufen: 2026-11-29

[Kursübersicht](20-Overview.md) · [Quellenverzeichnis](60-Sources.md)
