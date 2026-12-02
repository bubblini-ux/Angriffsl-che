# Angriffsfläche / Attack surface

> **EN:** This repo is named after this word. This page explains what it means, for Python beginners.
>
> **DE:** Dieses Repo ist nach diesem Wort benannt. Diese Seite erklärt, was es bedeutet, für Python-Anfänger.

## What is it? | Was ist das?

| English | Deutsch |
|---|---|
| The **attack surface** of a program is every place where the outside world can reach into it. | Die **Angriffsfläche** eines Programms sind alle Stellen, an denen die Außenwelt hineingreifen kann. |
| Every such place is a door. Most visitors are friendly, but a door can also be used by someone who wants to break something. | Jede solche Stelle ist eine Tür. Die meisten Besucher sind freundlich, aber eine Tür kann auch jemand benutzen, der etwas kaputt machen will. |
| More doors = a bigger attack surface = more to check and protect. | Mehr Türen = größere Angriffsfläche = mehr zu prüfen und zu schützen. |

## Doors in a Python program | Türen in einem Python-Programm

| Door / Tür | Example / Beispiel | English | Deutsch |
|---|---|---|---|
| Keyboard input | `input()` | The user can type anything. | Der Benutzer kann alles eingeben. |
| Files | `open("daten.txt")` | A file can contain unexpected content. | Eine Datei kann unerwarteten Inhalt haben. |
| Command-line arguments | `sys.argv` | Whoever starts the program chooses them. | Wer das Programm startet, wählt sie aus. |
| Network | `urllib`, web servers | Anyone on the network may send data. | Jeder im Netzwerk kann Daten schicken. |
| Libraries | `pip install ...` | Code written by other people runs inside your program. | Code von anderen Leuten läuft in deinem Programm. |

## Our lessons | Unsere Lektionen

| English | Deutsch |
|---|---|
| Lesson 1 (`print()`) has **no** door: it only talks, it never listens. | Lektion 1 (`print()`) hat **keine** Tür: Sie redet nur und hört nie zu. |
| Lesson 2 (`input()`) opens the **first** door: the program now uses text the user typed. | Lektion 2 (`input()`) öffnet die **erste** Tür: Das Programm benutzt jetzt Text, den der Benutzer eingegeben hat. |
| That is fine! Programs need doors. The skill is to know where they are and to check what comes through. | Das ist in Ordnung! Programme brauchen Türen. Die Kunst ist, zu wissen, wo sie sind, und zu prüfen, was hereinkommt. |

See also | Siehe auch: [`eingaben-pruefen.md`](eingaben-pruefen.md), [`angriffsflaeche-verkleinern.md`](angriffsflaeche-verkleinern.md).

## Vocabulary | Wortschatz

| English | Deutsch |
|---|---|
| attack surface | Angriffsfläche |
| attack | Angriff |
| surface | Fläche, Oberfläche |
| door | Tür |
| input | Eingabe |
| network | Netzwerk |
| library | Bibliothek |
| security | Sicherheit |
