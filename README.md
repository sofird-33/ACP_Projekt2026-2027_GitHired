# GitHired

**KI-gestützte Webanwendung, die Unternehmen am Bodensee und Studierende der Fakultät Informatik der HTWG Konstanz vor allem über kurze, bezahlte Praxisprojekte zusammenbringt, ergänzt um Werkstudentenstellen und Praktika.**

ACP-Projekt (Agile Co-Creation-Project) im Modul *Agile Vorgehensmodelle*, WiSe 2026/27, bei Prof. Ralf Schimkat.

## Inhalt

- [Produktvision](#produktvision)
- [Zielgruppen](#zielgruppen)
- [MVP-Umfang](#mvp-umfang)
- [Architektur](#architektur)
- [Repository-Struktur](#repository-struktur)
- [Projekt öffnen und starten](#projekt-öffnen-und-starten)
- [Projektorganisation](#projektorganisation)
- [Datenschutz](#datenschutz)
- [Team und Rollen](#team-und-rollen)

## Produktvision

> Studierende der Fakultät Informatik bringen mehr mit, als ein Lebenslauf zeigt, und Unternehmen am Bodensee haben Ideen, für die ihnen die Leute fehlen. GitHired verbindet beide vor allem über kurze, bezahlte Projekte, aber auch über Werkstudentenstellen und Praktika: Unternehmen sprechen ihr Angebot als Sprachnotiz ein, und eine KI macht daraus einen Steckbrief und findet die Studierenden, die wirklich passen. So sammeln Studierende echte Praxiserfahrung, und Unternehmen sehen auf einen Blick, wer ihr Projektziel erreichen kann.

- Product Vision Board V2 (aktuell): [`docs/GitHired_ProductVision_v2.pdf`](docs/GitHired_ProductVision_v2.pdf)
- Product Vision Board V1: [`docs/GitHired_ProductVision_v1.pdf`](docs/GitHired_ProductVision_v1.pdf)
- Warum wir von V1 zu V2 gewechselt sind: [Pivot-Log im Wiki](../../wiki/Pivot-Log)

## Zielgruppen

**Unternehmen**
- Unternehmen in der Region Bodensee, vor allem KMU und Startups ohne große Recruiting-Abteilung
- Haben Projekte mit klarem Ziel und überschaubarem Budget (4 Wochen bis 6 Monate) und wollen Innovation ohne langes Beschäftigungsverhältnis
- Suchen außerdem Werkstudierende und Praktikant:innen
- Wollen keine weitere Plattform pflegen und Bewerbungen schnell vergleichen

**Studierende**
- Alle Studierenden der Fakultät Informatik der HTWG Konstanz, Bachelor und Master
- Wenig Berufserfahrung, aber viele Studienprojekte; suchen Praxis neben dem Studium (etwa 15 bis 20 Stunden pro Woche), als Projekt, Werkstudentenstelle oder Praktikum
- Wollen zeigen, was sie können, und Projekte finden, die zu ihren Interessen passen

## MVP-Umfang

Der Aufwand ist auf rund 40 Stunden pro Person begrenzt. Umgesetzt wird eine Webanwendung im Browser.

| User Story | Funktion | Sprint |
|---|---|---|
| US-01 | Unternehmen stellt ein Projekt per Sprachnotiz ein, die KI erstellt einen Projektsteckbrief (Titel, Ziel, Dauer, Stunden pro Woche, Budget, Skills) | 1 |
| US-02 | Unternehmen prüft und bestätigt den Steckbrief samt Risiko-Einschätzung; Fallback: Projekt als Text eingeben | 1 |
| US-03 | Studierende laden ihren Lebenslauf als PDF hoch, die KI füllt das Profil aus, Studierende bestätigen | 1 |
| US-04 | Matching in Prozent: Score 0 bis 100 mit Stärken, Lücken und Begründung, Projekte nach Score sortiert | 1 |
| US-05 | Studierende bewerben sich mit ihrem Profil und bis zu 3 Sätzen Motivation auf ein Projekt | 2 |
| US-06 | CEO-Dashboard: alle Bewerbungen zu einem Projekt nach KI-Score sortiert, Detailansicht im Stil einer Fußball-Statistik | 2 |
| US-07 | KI-Absicherung: Ranking mehrfach berechnen, Abweichung anzeigen, Freigabe durch das GitHired-Team („geprüft“) | 2 |
| US-08 | Datenschutz: Profil nur mit Einwilligung für Unternehmen sichtbar | 2 |

Projekte sind der Kern des MVP und unser Alleinstellungsmerkmal. Werkstudentenstellen und Praktika folgen als US-11 (Should), sobald der Projekt-Ablauf steht, und nutzen dasselbe Profil und Matching.

Das Backlog mit allen User Stories und Akzeptanzkriterien liegt in den [Issues](../../issues).

## Architektur

GitHired wird mit [Lovable](https://lovable.dev) gebaut. Lovable erzeugt ein React-Frontend, stellt mit Lovable Cloud Datenbank und Edge Functions bereit und bindet über Lovable AI ein Sprachmodell an. Der Code wird automatisch mit diesem GitHub-Repository synchronisiert.

```mermaid
flowchart LR
    subgraph Browser["Browser"]
        U["Unternehmen"]
        S["Studierende"]
    end

    subgraph FE["Lovable-Frontend (React)"]
        P1["Projekt einstellen<br/>Sprachnotiz oder Text"]
        P2["Steckbrief prüfen"]
        P3["Profil aus Lebenslauf"]
        P4["Projektliste mit Matching"]
        P5["Bewerben"]
        P6["CEO-Dashboard"]
    end

    subgraph Cloud["Lovable Cloud"]
        subgraph EF["Edge Functions"]
            E1["steckbrief"]
            E2["profil"]
            E3["matching"]
            E4["ranking"]
        end
        subgraph DB["Datenbank"]
            T1[("projekte")]
            T2[("profile")]
            T3[("bewerbungen")]
        end
    end

    AI["Lovable AI<br/>(Sprachmodell)"]
    GH["GitHub-Repository"]

    U --> P1 --> P2
    U --> P6
    S --> P3
    S --> P4 --> P5

    P1 --> E1
    P3 --> E2
    P4 --> E3
    P6 --> E4

    E1 & E2 & E3 & E4 -. Prompt .-> AI

    P2 --> T1
    P3 --> T2
    P5 --> T3
    T1 & T2 --> E3
    T3 --> E4

    FE <-. GitHub-Sync .-> GH
```

### Bausteine

| Baustein | Aufgabe |
|---|---|
| **Lovable-Frontend (React)** | Seiten für Unternehmen (Projekt einstellen, Steckbrief prüfen, CEO-Dashboard) und für Studierende (Profil, Projektliste mit Matching, Bewerbung). |
| **Edge Function `steckbrief`** | Nimmt die Sprachnotiz (oder den Text) entgegen und lässt Lovable AI einen Projektsteckbrief als JSON erzeugen: Titel, Ziel, Dauer, Stunden pro Woche, Budget, Skills und eine Risiko-Einschätzung. |
| **Edge Function `profil`** | Liest den Lebenslauf (PDF) aus und gibt Name, Ausbildung, Stationen, Skills und Sprachen als JSON zurück. |
| **Edge Function `matching`** | Vergleicht Profil und Projekt nach einem festen Bewertungsraster (z. B. Fachskills 40 %, Erfahrung und Projekte 30 %, Potenzial 30 %) und liefert `{score, staerken, luecken, begruendung}`. |
| **Edge Function `ranking`** | Sortiert die Bewerbungen zu einem Projekt für das CEO-Dashboard. Berechnet den Score mehrfach und zeigt einen Hinweis, wenn die Ergebnisse um 10 Punkte oder mehr abweichen. |
| **Datenbank (Lovable Cloud)** | Tabellen `projekte`, `profile` und `bewerbungen`. |
| **Lovable AI** | Sprachmodell für Steckbrief, Profil-Extraktion, Matching und Ranking. Zugangsdaten verwaltet Lovable, sie liegen nicht im Repo. |
| **GitHub-Sync** | Jede Änderung in Lovable landet als Commit in diesem Repository und umgekehrt. |

### Rolle der KI im Produkt

- **Strukturieren:** Sprachnotizen und Lebensläufe werden zu strukturierten Steckbriefen und Profilen.
- **Bewerten:** Profil und Projekt werden verglichen, der Score wird begründet (Stärken und Lücken).
- **Absichern:** Menschen behalten die Kontrolle. Unternehmen bestätigen ihren Steckbrief, Studierende ihr Profil, und das GitHired-Team gibt KI-Rankings frei. Das geht auf das Unternehmensinterview zurück: „KI allein wäre abschreckend.“
- **Stabile Ergebnisse:** fester Prompt mit Bewertungsraster und JSON-Schema, damit gleiche Eingaben ähnliche Scores liefern.

Die Prompts liegen versioniert unter [`prompts/`](prompts/).

## Repository-Struktur

```
.
├── README.md
├── docs/       Product Vision Boards (V1, V2), Architekturskizze
├── prompts/    Prompt-Versionen für Steckbrief, Profil, Matching und Ranking
└── ...         Lovable-Projekt (wird per GitHub-Sync ergänzt)
```

## Projekt öffnen und starten

> Wird mit dem Code-Stand per GitHub-Sync fertiggestellt (Aufgabe 40). Bis dahin beschreiben die Schritte den geplanten Ablauf.

**Live-App:** LINK ZUR LOVABLE-APP EINTRAGEN

**In Lovable öffnen:** Das Projekt in Lovable aufrufen (Zugriff über die Projektmitglieder). Änderungen dort werden automatisch ins Repo synchronisiert.

**Lokal starten** (Node.js und npm vorausgesetzt):

```bash
git clone https://github.com/sofird-33/ACP_Projekt2026-2027_GitHired.git
cd ACP_Projekt2026-2027_GitHired
npm install
npm run dev
```

Datenbank, Edge Functions und Lovable AI laufen in Lovable Cloud. Lokal funktioniert daher nur das Frontend gegen die bestehende Cloud-Instanz.

**Testdaten:** Für Demos verwenden wir ausschließlich Testdaten, z. B. Projektideen vom Prof und Lebensläufe von Testpersonen mit Einwilligung.

## Projektorganisation

| Phase | Zeitraum | Inhalt |
|---|---|---|
| Sprint 0 | 07.–13.12.2026 | Kick-off, Interviews mit Studierenden und einem Unternehmen, Pivot zu V2, Backlog |
| Sprint 1 | 14.–22.12.2026 | Projekt per Sprachnotiz, Profil aus Lebenslauf, Matching; Review 1 am 21.12. |
| Sprint 2 | 03.–08.01.2027 | Feedback umsetzen, Bewerbung, CEO-Dashboard, KI-Absicherung, Datenschutz; Review 2 am 08.01. |
| Abschluss | 08.–09.01.2027 | KI-Co-Creation-Bericht, Architektur, Wiki, Abgabe |

- **Backlog und Board:** [Issues](../../issues) und [Projects](../../projects)
- **Wiki:** Vision (V1 und V2), Pivot-Log, Interviews, Sprint-Protokolle, KI-Log, KI-Bericht, Architektur

## Datenschutz

- Profile sind für Unternehmen nur mit ausdrücklicher Einwilligung sichtbar („Mein Profil darf Unternehmen angezeigt werden“).
- Ein kurzer Hinweis erklärt, welche Daten wofür verarbeitet werden.
- In Demos, Screenshots und Doku verwenden wir nur Testdaten.

## Team und Rollen

| Person | Rolle |
|---|---|
| Maria Boxberger | Product Owner, Nutzerforschung, Dokumentation |
| Sofia Roempler Dellien | Tech Lead (Lovable) |

HTWG Konstanz, Fakultät Informatik · Betreuung: Prof. Ralf Schimkat
