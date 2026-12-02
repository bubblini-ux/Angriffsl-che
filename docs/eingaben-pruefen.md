# Eingaben prüfen / Checking input

> **EN:** `input()` is the first door in our course (see [`angriffsflaeche.md`](angriffsflaeche.md)). This page shows how to check what comes through it.
>
> **DE:** `input()` ist die erste Tür in unserem Kurs (siehe [`angriffsflaeche.md`](angriffsflaeche.md)). Diese Seite zeigt, wie man prüft, was hereinkommt.

## The golden rule | Die goldene Regel

| English | Deutsch |
|---|---|
| **Never trust input.** Expect a number, get `"abc"`. Expect a name, get an empty line. | **Traue keiner Eingabe.** Du erwartest eine Zahl und bekommst `"abc"`. Du erwartest einen Namen und bekommst eine leere Zeile. |
| `input()` always returns a **string** (`str`), even if the user types `42`. | `input()` gibt immer einen **String** (`str`) zurück, auch wenn der Benutzer `42` eingibt. |

## Example: asking for an age | Beispiel: nach dem Alter fragen

Without checking, the program crashes on `"abc"` | Ohne Prüfung stürzt das Programm bei `"abc"` ab:

```python
alter = int(input("Wie alt bist du? "))  # How old are you?
# "abc" -> ValueError: invalid literal for int()
```

With checking | Mit Prüfung:

```python
while True:
    text = input("Wie alt bist du? ").strip()  # Leerzeichen entfernen / remove spaces
    if not text.isdigit():
        print("Bitte nur Ziffern eingeben.")  # Please enter digits only.
        continue
    alter = int(text)
    if alter > 150:
        print("Das glaube ich nicht.")  # I don't believe that.
        continue
    break

print(f"Du bist {alter} Jahre alt.")  # You are ... years old.
```

| English | Deutsch |
|---|---|
| `.strip()` removes spaces at the start and end. | `.strip()` entfernt Leerzeichen am Anfang und Ende. |
| `.isdigit()` is `True` only if every character is a digit, so `-5` and `abc` are refused. | `.isdigit()` ist nur `True`, wenn jedes Zeichen eine Ziffer ist, also werden `-5` und `abc` abgelehnt. |
| The `while` loop asks again until the answer makes sense. | Die `while`-Schleife fragt erneut, bis die Antwort Sinn ergibt. |

## Never run input as code | Eingaben nie als Code ausführen

| English | Deutsch |
|---|---|
| `eval(input())` runs whatever the user types **as Python code**. That is a wide-open door: never do it. | `eval(input())` führt alles, was der Benutzer eingibt, **als Python-Code** aus. Das ist eine weit offene Tür: Mach das nie. |
| Need a number? Use `int()` or `float()`. Need a list of choices? Compare with `in`. | Brauchst du eine Zahl? Nimm `int()` oder `float()`. Brauchst du eine Auswahl? Vergleiche mit `in`. |

```python
farbe = input("Rot oder Blau? ").strip().lower()  # Red or blue?
if farbe in ("rot", "blau"):
    print("Gute Wahl!")  # Good choice!
else:
    print("Unbekannte Farbe.")  # Unknown colour.
```

## Vocabulary | Wortschatz

| English | Deutsch |
|---|---|
| to check | prüfen |
| to trust | vertrauen |
| age | Alter |
| digit | Ziffer |
| loop | Schleife |
| error | Fehler |
| choice | Auswahl |
| to crash | abstürzen |
