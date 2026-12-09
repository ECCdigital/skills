# Issue-Tracker: GitHub Portolan, Produkt-Repo

Erzeugt vom Setup der Skills (`/setup-matt-pocock-skills`, Vorlage „GitHub Portolan, Produkt-Repo“), Stand `<tag>`. Nicht von Hand ändern: Die Vorlage liegt im Fork `<fork>`. Nach einem neuen Stand führst du das Setup neu aus.

Dieses Repo enthält Code eines Produkts. Die Tickets dazu liegen nicht hier, sondern als Issues in `<anforderungs-repo>`, zusammen mit Anforderungen, Karten und Klärungen. Issues dieses Repos sind keine Tickets.

- Jeder `gh`-Befehl an Tickets bekommt `-R <anforderungs-repo>`. Ohne ihn meint `gh` dieses Repo.
- Eine Nummer wie `#42`, `<anforderungs-repo>#42` oder die URL `https://github.com/<anforderungs-repo>/issues/42` meint ein Issue in `<anforderungs-repo>`.
- Die Begriffe der Arbeitsweise (Ticket, Zustand, Definition of Ready, Board) stehen in `GLOSSARY.md` von `<anforderungs-repo>`: `gh api repos/<anforderungs-repo>/contents/GLOSSARY.md -H "Accept: application/vnd.github.raw"`.

## Ein Ticket

- Ein Ticket ist ein Issue in `<anforderungs-repo>` mit Issue Type Fehler, Feature oder Aufgabe. Ohne Typ ist es eine Anforderung, eine Karte oder eine Klärung.
- **Lesen**: `gh issue view <n> -R <anforderungs-repo> --comments`. Typ, Assignees und Zustand: `gh issue view <n> -R <anforderungs-repo> --json state,issueType,assignees,projectItems`. Der Zustand ist `status.name` des Eintrags im Board.
- **Vorgabe** ist der Abschnitt `## Definition of Ready` im Ticket-Text, dazu „Was entsteht“ und die Herkunft (Karte und Spec), wenn es sie gibt:
  - Fehler: Schritte zum Reproduzieren und erwartetes Verhalten.
  - Feature: Ziel in einem Satz und Akzeptanzkriterien.
  - Aufgabe: Ergebnis in einem Satz.
  - Dazu die erweiterte Form: **Testfälle**, **Seams und Schnittstellen**, **Nicht-Ziele**, **Prüfung von Ende zu Ende**, **Betroffene Repos**, **Vorbild im Code** und **Weg** (`Agent` oder `lokal`). Die Testfälle schreibst du als Tests, die Seams sind ihr Ort, die Nicht-Ziele baust du nicht, und das Vorbild zeigt, wie es hier gemacht wird.
- **Zustände** im Board, Feld Status: Eingang, In Klärung, Wartet auf Freigabe, Backlog, Bereit, In Arbeit, Review, Erledigt, Verworfen. Einen Zustand hat nur ein Haupteintrag, nie ein Unter-Ticket.

## Board

Das Board ist das Org-Board, das die Repo-Variable `BOARD` von `<anforderungs-repo>` nennt: `gh variable get BOARD -R <anforderungs-repo>`. Im Text heißt die Nummer `<board>`. `gh` braucht dafür den Scope `project`. Scheitert ein Befehl daran, sagst du der Person: `gh auth refresh -s project`.

Einen Zustand setzt du mit `gh project`, jeden Befehl einzeln:

1. Item-Id: `gh project item-add <board> --owner <org> --url https://github.com/<anforderungs-repo>/issues/<n> --format json --jq .id`. Steht das Ticket schon im Board, liefert das denselben Eintrag.
2. Projekt-Id: `gh project view <board> --owner <org> --format json --jq .id`.
3. Feld-Id und Id des Zustands: `gh project field-list <board> --owner <org> --format json --jq '.fields[] | select(.name == "Status") | {id, options: [.options[] | {id, name}]}'`.
4. Setzen: `gh project item-edit --id <item-id> --project-id <projekt-id> --field-id <feld-id> --single-select-option-id <zustand-id>`.
5. Prüfen: `gh issue view <n> -R <anforderungs-repo> --json projectItems`.

Du setzt nur das Feld Status, nur am Ticket, an dem du arbeitest, und nur „In Arbeit“ und „Review“. An einem Unter-Ticket ist das sein Haupteintrag, und dort nur „In Arbeit“. Bereit, Erledigt, Verworfen und alle anderen Felder setzt ein Mensch. `board.sh` gibt es hier nicht, du nimmst die Befehle oben.

**Unter-Ticket**: Ist das Ticket Sub-Issue eines Tickets, gibt `gh api repos/<anforderungs-repo>/issues/<n>/parent --jq '"\(.number) \(.type.name)"'` dessen Nummer und Typ aus, ohne übergeordnetes Issue endet der Aufruf mit 404. Ist der Typ nicht `null`, ist es ein Unter-Ticket: Es hat keinen Zustand und kommt nie ins Board. Du setzt dort keinen Zustand und nimmst es nicht auf (kein `item-add`). Den Zustand liest du an seinem Haupteintrag, der Nummer aus diesem Aufruf. Bereit am Haupteintrag gilt für alle seine Unter-Tickets. Review am Haupteintrag setzt die Auswertung, sobald das letzte Unter-Ticket geschlossen ist.

## Ein Ticket bearbeiten

Gilt für jede Session, die an einem Ticket arbeitet, etwa `/implement <URL des Tickets>`. Die Schritte ergänzen den Skill.

1. **Prüfen**: Lies das Ticket samt Zustand.
   - Ohne Issue Type ist es kein Ticket. Sag das und ende.
   - Ist es geschlossen, Erledigt oder Verworfen, sag das und ende.
   - Steht es nicht auf Bereit, In Arbeit oder Review, oder fehlt die Definition of Ready oder ein Teil der erweiterten Form, sag das. An einem Unter-Ticket (siehe „Board“) gilt der Zustand seines Haupteintrags. Bereit setzt nur ein Mensch. Du machst nur weiter, wenn die Person es ausdrücklich will.
   - Ist eine andere Person Assignee, nenne sie und frag, bevor du weitermachst.
2. **Übernehmen**, als erste Schreibaktion:
   - Ohne Assignee: `gh issue edit <n> -R <anforderungs-repo> --add-assignee @me`.
   - Zustand „In Arbeit“, wie unter „Board“. Steht er schon dort, bleibt er. An einem Unter-Ticket setzt du dort keinen. Steht sein Haupteintrag auf Bereit, setzt du den Haupteintrag auf „In Arbeit“, wie unter „Board“ mit dessen Nummer. Steht er auf In Arbeit oder Review, bleibt er.
3. **Branch** `<n>-<stichwort>`: das Stichwort aus dem Titel, klein, mit Bindestrichen, ohne Umlaute, etwa `42-csv-export`. Bist du auf dem Standard-Branch, legst du ihn von dort an: `git switch -c <n>-<stichwort>`. Bist du schon auf einem Branch für dieses Ticket, bleibst du dort. Den Standard-Branch nennt `gh repo view --json defaultBranchRef --jq .defaultBranchRef.name`.
4. **Umsetzen** nach dem Skill, auf diesem Branch. Die Definition of Ready ist die Vorgabe.
   - Was sie nicht deckt oder was ihr widerspricht, fragst du nach.
   - **Keine Ticket-Verweise** in dem, was im Repo bleibt: Changelog, Code-Kommentaren, Tests, Migrationen, Workflows, Konfiguration und Doku samt ADRs. Ein Verweis ist eine Issue-Nummer wie `#123` oder `<anforderungs-repo>#<n>`, ebenso Links auf `<anforderungs-repo>`. Erlaubt ist er nur in Commits, PR-Texten und Branch-Namen. Braucht ein Kommentar den Hintergrund, nennt er den Grund selbst, in eigenen Worten. Links auf Pull Requests dieses Repos bleiben im Changelog erlaubt.
   - **Barrierefreiheit**: Jede neue oder geänderte Web-Oberfläche erfüllt WCAG 2.2 AA. Den Bestand rüstest du dabei nicht nach. Mails und PDFs gehören nicht dazu, für sie gelten die Vorgaben des Repos.
   - Neue Arbeit, die sich zeigt, ist eine neue Anforderung. Du nennst sie. Will die Person sie anlegen, dann mit einer Zeile Titel, ohne Label, Typ und Assignee: `gh issue create -R <anforderungs-repo> --title "..." --body "..."`. Die Weiche in `<anforderungs-repo>` ordnet sie ein.
   - An einem Unter-Ticket gilt für Fehler: Verursacht oder verfehlt die Anforderung den Fehler, wird er ein neues Unter-Ticket ihres Haupteintrags, damit er vor Erledigt behoben wird. Du schlägst es vor. Will die Person es, legst du es mit Typ Fehler und Definition of Ready (Schritte zum Reproduzieren, erwartetes Verhalten, dazu die erweiterte Form samt Weg wie unter „Vorgabe“) an und hängst es an: `gh api repos/<anforderungs-repo>/issues -f title="..." -F body=@<datei> -f type=Fehler --jq '"\(.number) \(.id)"'`, dann `gh api --method POST repos/<anforderungs-repo>/issues/<haupteintrag>/sub_issues -F sub_issue_id=<id>` mit der zweiten Zahl, nicht der Nummer. Ein alter Fehler, der nur jetzt auffällt, ist eine neue Anforderung wie oben. Eine Störung ist immer eine neue Anforderung, ein eigener Haupteintrag, nie ein Unter-Ticket.
   - Bei `/code-review` ist der Fixpunkt der Standard-Branch und die Vorgabe das Ticket.
5. **Pull Request**, wenn die Person ihn will: den Branch pushen, dann `gh pr create --base <standard-branch> --title "..." --body-file <datei>`.
   - Der Text endet immer mit `Refs <anforderungs-repo>#<n>`, nie mit `Closes`, auch in den Standard-Branch, bei mehreren Pull Requests und auch an einem Ticket ohne Haupteintrag, etwa einem Fehler: Erledigt setzt und schließt dort ein Mensch nach dem Merge.
   - **An einem Unter-Ticket** schließt die Auswertung das Unter-Ticket, sobald seine Definition of Done erfüllt ist: `ci-ok` grün, Approval eines anderen Menschen, Vorwärts-Merge in jedes neuere `version/…` und den Standard-Branch, die Kästchen der PR-Vorlage gehakt. Fehlt etwas, nennt der Kasten des Haupteintrags die Lücke.
   - **Kästchen der PR-Vorlage**: Hat das Repo eine (`.github/pull_request_template.md`, `.github/PULL_REQUEST_TEMPLATE.md`, `docs/pull_request_template.md` oder `pull_request_template.md` auf der Basis), übernimmst du ihre Kästchen samt Überschrift leer in den Text, denn `--body-file` umgeht die Vorlage. Abhaken tut die Person, nie du. Sag ihr, dass sie Doku und Migrationshinweis und die offenen Punkte vor dem Merge abhakt.
6. **Review**: Am Ticket ohne Haupteintrag setzt du „Review“, sobald sein Pull Request steht, mit mehreren erst mit dem letzten. An einem Unter-Ticket setzt du keinen, auch nicht am Haupteintrag.

Danach arbeiten Menschen weiter: Eine andere Person prüft den Pull Request, ein Mensch merged, und ein Mensch schließt das Ticket und setzt Erledigt. Das Ticket schließt du nicht selbst. Ein Unter-Ticket schließt die Auswertung nach seiner Definition of Done (siehe „Pull Request“), es bekommt kein Erledigt. Ist das letzte Unter-Ticket geschlossen, prüft eine Hauptentwickler:in außer der treibenden den Haupteintrag gegen Spec und Akzeptanzkriterien, und ein Mensch schließt ihn.

## Pull requests as a triage surface

**PRs as a request surface: no.** Anforderungen kommen als Issues in `<anforderungs-repo>` herein.

## When a skill says "publish to the issue tracker"

Hier entstehen keine Specs und keine Tickets. Specs und Tickets entstehen aus einer Karte in `<anforderungs-repo>`, lokal in einem Klon davon mit `/to-spec` und `/to-tickets`. Läuft so ein Skill hier, sag das und frag, ob stattdessen eine Anforderung entstehen soll (siehe „Umsetzen“).

## When a skill says "fetch the relevant ticket"

`gh issue view <n> -R <anforderungs-repo> --comments`. Bei `/code-review` steht die Nummer im Text des Pull Requests oder in Commits als `<anforderungs-repo>#<n>`.

## Wayfinding operations

Karten und Klärungen liegen in `<anforderungs-repo>`. `/wayfinder` läuft in einem Klon von `<anforderungs-repo>` nach dessen `docs/agents/issue-tracker.md`. Hier liest du Karten und Klärungen nur: `gh issue view <n> -R <anforderungs-repo> --comments`.

## Triage

Triage-Labels gibt es nicht. Die Weiche in `<anforderungs-repo>` ersetzt `/triage`. Verlangt ein Skill ein Triage-Label, setzt du keins.
