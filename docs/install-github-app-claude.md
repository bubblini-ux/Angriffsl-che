# `/install-github-app`: Claude auf GitHub einrichten | Set up Claude on GitHub

> **DE:** Diese Seite erklärt, wie du mit dem Befehl `/install-github-app` in Claude Code die **Claude GitHub App** für ein Repository einrichtest. Danach kannst du in Issues und Pull Requests einfach `@claude` schreiben.
>
> **EN:** This page explains how to use the `/install-github-app` command in Claude Code to set up the **Claude GitHub App** for a repository. Afterwards you can simply write `@claude` in issues and pull requests.

## Was ist das? | What is it?

| Deutsch | English |
|---|---|
| `/install-github-app` ist ein **Slash-Befehl** in Claude Code (der CLI im Terminal). | `/install-github-app` is a **slash command** in Claude Code (the terminal CLI). |
| Er führt dich Schritt für Schritt durch die Einrichtung von **Claude Code GitHub Actions**. | It walks you step by step through setting up **Claude Code GitHub Actions**. |
| Am Ende antwortet Claude auf `@claude`-Erwähnungen in Issues, PRs und Kommentaren, direkt auf GitHub. | In the end, Claude answers `@claude` mentions in issues, PRs and comments, right on GitHub. |

## Voraussetzungen | Requirements

| Deutsch | English |
|---|---|
| Claude Code ist installiert und du bist angemeldet (`claude` startet). | Claude Code is installed and you are logged in (`claude` starts). |
| Du bist **Admin** des Repositorys (nötig, um Apps zu installieren und Secrets anzulegen). | You are an **admin** of the repository (needed to install apps and add secrets). |
| Die GitHub CLI `gh` ist installiert und angemeldet (`gh auth login`). | The GitHub CLI `gh` is installed and logged in (`gh auth login`). |
| Das Repository liegt auf GitHub (hier: `origin` → `github.com/.../Angriffsl-che`). | The repository lives on GitHub (here: `origin` → `github.com/.../Angriffsl-che`). |

## Schritt für Schritt | Step by step

### 1. Claude Code im Repo starten | Start Claude Code in the repo

```sh
cd Angriffsl-che
claude
```

### 2. Befehl eingeben | Type the command

```
/install-github-app
```

### 3. Dem Assistenten folgen | Follow the wizard

| Deutsch | English |
|---|---|
| **Repository wählen:** meist wird das aktuelle Repo vorgeschlagen. Bestätigen. | **Choose the repository:** usually the current repo is suggested. Confirm it. |
| **App installieren:** ein Browserfenster öffnet [github.com/apps/claude](https://github.com/apps/claude). Wähle dein Konto und das Repo aus und klicke auf *Install*. | **Install the app:** a browser window opens [github.com/apps/claude](https://github.com/apps/claude). Pick your account and the repo, then click *Install*. |
| **Workflows wählen:** z. B. *@Claude Code* (reagiert auf `@claude`) und optional *Claude Code Review* (prüft jeden PR automatisch). | **Choose workflows:** e.g. *@Claude Code* (reacts to `@claude`) and optionally *Claude Code Review* (reviews every PR automatically). |
| **Schlüssel hinterlegen:** entweder dein Claude-Abo (OAuth-Token) oder ein Anthropic-API-Schlüssel. Claude Code speichert ihn als **Repository-Secret** (`CLAUDE_CODE_OAUTH_TOKEN` bzw. `ANTHROPIC_API_KEY`). | **Add a key:** either your Claude subscription (OAuth token) or an Anthropic API key. Claude Code stores it as a **repository secret** (`CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY`). |
| **Pull Request:** Claude Code öffnet einen PR mit der Workflow-Datei `.github/workflows/claude.yml`. | **Pull request:** Claude Code opens a PR with the workflow file `.github/workflows/claude.yml`. |

### 4. PR mergen | Merge the PR

| Deutsch | English |
|---|---|
| Schau dir den PR auf GitHub an und **merge** ihn. Erst dann ist der Workflow aktiv. | Look at the PR on GitHub and **merge** it. Only then is the workflow active. |

## Benutzen | Using it

Schreibe in einem Issue oder PR-Kommentar zum Beispiel: / Write in an issue or PR comment, for example:

```
@claude Bitte schreibe Lektion 3 über if/else, im Stil von Lektion 1 und 2.
```

```
@claude Please review this lesson: are the English comments correct?
```

| Deutsch | English |
|---|---|
| Claude startet einen GitHub-Actions-Lauf (Tab *Actions*), liest das Repo und antwortet im Kommentar. | Claude starts a GitHub Actions run (*Actions* tab), reads the repo and answers in the comment. |
| Bei Code-Änderungen erstellt Claude einen Branch und verlinkt einen PR, den du prüfen kannst. | For code changes, Claude creates a branch and links a PR for you to review. |
| Claude liest auch `CLAUDE.md`, hält sich also an die Lektionsregeln dieses Repos. | Claude also reads `CLAUDE.md`, so it follows this repo's lesson conventions. |

## Manuelle Einrichtung | Manual setup

Falls `/install-github-app` nicht klappt, geht es auch von Hand: / If `/install-github-app` doesn't work, you can do it by hand:

| Deutsch | English |
|---|---|
| 1. App installieren: [github.com/apps/claude](https://github.com/apps/claude). | 1. Install the app: [github.com/apps/claude](https://github.com/apps/claude). |
| 2. Secret anlegen: *Settings → Secrets and variables → Actions → New repository secret*, Name `ANTHROPIC_API_KEY`. | 2. Add a secret: *Settings → Secrets and variables → Actions → New repository secret*, name `ANTHROPIC_API_KEY`. |
| 3. Workflow-Datei `.github/workflows/claude.yml` anlegen (Beispiel unten). | 3. Create the workflow file `.github/workflows/claude.yml` (example below). |

```yaml
name: Claude Code

on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]
  issues:
    types: [opened, assigned]

jobs:
  claude:
    if: contains(github.event.comment.body, '@claude') || contains(github.event.issue.body, '@claude')
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
      issues: write
      id-token: write
    steps:
      - uses: actions/checkout@v4
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
```

Mehr Beispiele / more examples: [github.com/anthropics/claude-code-action](https://github.com/anthropics/claude-code-action)

## Häufige Probleme | Common problems

| Deutsch | English |
|---|---|
| **Keine Antwort auf `@claude`:** Ist der PR mit dem Workflow gemergt? Ist das Secret gesetzt? Sieh im Tab *Actions* nach. | **No reply to `@claude`:** Is the workflow PR merged? Is the secret set? Check the *Actions* tab. |
| **Keine Rechte:** Nur Repo-Admins dürfen Apps installieren und Secrets anlegen. | **No permission:** Only repo admins can install apps and add secrets. |
| **`gh` nicht angemeldet:** `gh auth login` ausführen und den Befehl wiederholen. | **`gh` not logged in:** run `gh auth login` and repeat the command. |
| **Schlüssel nie in Dateien schreiben!** Immer nur als GitHub-Secret speichern. | **Never write keys into files!** Always store them only as a GitHub secret. |

## Wortschatz | Vocabulary

| Deutsch | English |
|---|---|
| Befehl | command |
| Einrichtung | setup |
| Schlüssel | key |
| Geheimnis (Secret) | secret |
| Erwähnung | mention |
| Voraussetzung | requirement |
| Arbeitsablauf (Workflow) | workflow |
| zusammenführen (mergen) | to merge |
