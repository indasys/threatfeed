# workflows

GitHub-Actions-Workflows, die bei jedem Pull Request auf `main` laufen.

## Inhalt

- `validate.yml` - Workflow `threatfeed-validate`, Job `validate` (Pflicht-Check im Ruleset): prüft den Merge-Stand mit `tools/validate.py` aus `main` gegen den aktuellen `main`, berücksichtigt die PR-Labels und führt danach die Selbsttests der Prüflogik aus dem PR aus

- `org-pflicht.yml` - Kopie des zentralen Pflicht-Workflows aus indasys/.github mit den Jobs `gitleaks (org)`, `sast (org)`, `dast-pflicht (org)` und `ci-gate (org)`. Das Original kann für dieses öffentliche Repo nicht als Pflicht gesetzt werden (privates Quell-Repo). threatfeed ist deshalb aus dem Org-Ruleset 28944714 ausgenommen, die vier Jobs sind im Ruleset `main-schutz` Pflicht. Bei Änderungen am Original per PR angleichen.

Einen eigenen Freigabe-Workflow gibt es nicht. Die Freigabe regelt allein das Ruleset `main-schutz`: eine Code-Owner-Freigabe genügt, die Labels `large-net` und `bulk` sind nur Kennzeichnung.

## Pflege

- Actions sind auf einen Commit-SHA festgelegt (mit Versionskommentar); Updates kommen über Dependabot.
- Rechte minimal halten (`permissions`), Checkout ohne gespeicherte Zugangsdaten.
- Wird ein Job umbenannt, den Pflicht-Check im Ruleset `main-schutz` anpassen, sonst bleibt jeder PR blockiert.
