# Angriffsfläche verkleinern / Making the attack surface smaller

> **EN:** Fewer doors means less to protect. This page lists simple habits that keep a Python program's attack surface small (see [`angriffsflaeche.md`](angriffsflaeche.md)).
>
> **DE:** Weniger Türen bedeuten weniger zu schützen. Diese Seite listet einfache Gewohnheiten, die die Angriffsfläche eines Python-Programms klein halten (siehe [`angriffsflaeche.md`](angriffsflaeche.md)).

## Habits | Gewohnheiten

| # | English | Deutsch |
|---|---|---|
| 1 | **Only open the doors you need.** Don't read files, start servers or ask for input "just in case". | **Öffne nur die Türen, die du brauchst.** Lies keine Dateien, starte keine Server und frage nicht nach Eingaben „nur für den Fall“. |
| 2 | **Check everything that comes in.** See [`eingaben-pruefen.md`](eingaben-pruefen.md). | **Prüfe alles, was hereinkommt.** Siehe [`eingaben-pruefen.md`](eingaben-pruefen.md). |
| 3 | **Few libraries.** Every `pip install` adds someone else's code. Use the standard library when it is enough, and install only well-known packages with the exact name. | **Wenige Bibliotheken.** Jedes `pip install` fügt fremden Code hinzu. Nutze die Standardbibliothek, wenn sie reicht, und installiere nur bekannte Pakete mit dem genauen Namen. |
| 4 | **No secrets in code.** Passwords and tokens don't belong in `.py` files or on GitHub. Read them from an environment variable instead. | **Keine Geheimnisse im Code.** Passwörter und Tokens gehören nicht in `.py`-Dateien oder auf GitHub. Lies sie stattdessen aus einer Umgebungsvariable. |
| 5 | **Least privilege.** Don't run your scripts as `root` or with `sudo` unless you really must. | **Minimale Rechte.** Führe deine Skripte nicht als `root` oder mit `sudo` aus, wenn es nicht wirklich sein muss. |
| 6 | **Delete what you don't use.** Old test files, unused functions and debug output are doors nobody watches. | **Lösche, was du nicht benutzt.** Alte Testdateien, ungenutzte Funktionen und Debug-Ausgaben sind Türen, die niemand bewacht. |
| 7 | **Stay up to date.** Use a current Python 3 and update packages now and then. | **Bleib aktuell.** Benutze ein aktuelles Python 3 und aktualisiere Pakete ab und zu. |

## Example: a secret from the environment | Beispiel: ein Geheimnis aus der Umgebung

Bad | Schlecht:

```python
passwort = "hunter2"  # steht jetzt für immer in Git / now in Git forever
```

Better | Besser:

```python
import os

passwort = os.environ.get("MEIN_PASSWORT")  # MY_PASSWORD
if passwort is None:
    print("Bitte MEIN_PASSWORT setzen.")  # Please set MY_PASSWORD.
```

```sh
MEIN_PASSWORT=geheim python3 skript.py
```

| English | Deutsch |
|---|---|
| Add files with secrets (like `.env`) to `.gitignore` so Git never commits them. | Trage Dateien mit Geheimnissen (wie `.env`) in `.gitignore` ein, damit Git sie nie committet. |
| If a secret was pushed by mistake, deleting it is not enough: change the password. | Wurde ein Geheimnis aus Versehen gepusht, reicht Löschen nicht: Ändere das Passwort. |

## Vocabulary | Wortschatz

| English | Deutsch |
|---|---|
| to make smaller | verkleinern |
| habit | Gewohnheit |
| secret | Geheimnis |
| password | Passwort |
| environment variable | Umgebungsvariable |
| privilege, right | Recht |
| standard library | Standardbibliothek |
| to update | aktualisieren |
