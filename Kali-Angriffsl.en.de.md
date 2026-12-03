# Angriffsfläche / Attack Surface

> 🐱 **Gato Rojo / the Red Cat says:** *"Everything the outside world can touch is a door. Fewer doors, fewer break-ins."*
> — your friendly red-team mascot

A bilingual lesson. **Deutsch** first, *English* after. Only touch systems you **own** or are **explicitly allowed** to test — that is the whole game. / Fass nur Systeme an, die dir **gehören** oder die du **ausdrücklich** testen darfst.

---

## Lektion 0: Was ist eine Angriffsfläche? / What is an attack surface?

**DE:** Die *Angriffsfläche* ist die Summe aller Stellen, an denen ein Angreifer mit deinem System reden kann: offene Ports, laufende Dienste, Eingabefelder, Benutzerkonten, Bibliotheken von Dritten. Jede Stelle ist eine Tür.

*EN:* The *attack surface* is the sum of every place an attacker can talk to your system: open ports, running services, input fields, user accounts, third-party libraries. Each one is a door.

> 🐱 **Gato Rojo:** A door you forgot about is the one that gets used.

---

## Die vier Flächen / The four surfaces

| # | Fläche / Surface | Beispiel / Example | Frage / Ask yourself |
|---|---|---|---|
| 1 | **Netzwerk / Network** | offene Ports, SSH, Webserver | Welcher Port *muss* offen sein? |
| 2 | **Software** | Dienste, Abhängigkeiten (`pip`), alte Versionen | Brauche ich dieses Paket noch? |
| 3 | **Mensch / Human** | Phishing, schwache Passwörter, Social Engineering | Wer kann mich reinlegen? |
| 4 | **Physisch / Physical** | USB-Ports, offene Laptops, Bluetooth | Wer steht neben der Hardware? |

---

## Lektion 1: Sieh deine eigene Fläche / See your own surface

**DE:** Du kannst die Fläche nicht verkleinern, wenn du sie nicht kennst. Auf **deinem eigenen** Rechner darfst du schauen. Kali Linux bringt die Werkzeuge mit.

*EN:* You cannot shrink what you cannot see. On **your own** machine you may look. Kali Linux ships the tools.

```sh
# Welche Ports horchen lokal? / Which ports are listening locally?
ss -tulpn

# Scanne NUR deinen eigenen Rechner / scan ONLY your own machine
nmap -sT 127.0.0.1

# Dein eigenes Heimnetz, das dir gehoert / your own home LAN that you own
nmap -sn 192.168.0.0/24
```

> 🐱 **Gato Rojo:** `127.0.0.1` ist immer deins. Alles andere braucht eine Erlaubnis — schriftlich. / `127.0.0.1` is always yours. Everything else needs permission — in writing.

---

## Lektion 2: Verkleinern / Shrink it

**DE:** Jede geschlossene Tür ist ein Angriff, der nie passiert.

*EN:* Every closed door is an attack that never happens.

1. **Dienste abschalten / turn off services** die du nicht brauchst (`systemctl disable ...`).
2. **Pakete entfernen / remove packages** die niemand nutzt (kleinere `pip`-Liste = kleinere Fläche).
3. **Updates einspielen / patch** — ein alter Dienst ist eine offene Tür mit kaputtem Schloss.
4. **Least privilege** — laufe nicht als `root`, wenn ein normaler Benutzer reicht.
5. **Firewall** — standardmäßig alles zu, nur das Nötige auf (`ufw default deny`).

> 🐱 **Gato Rojo:** Minimalismus ist Sicherheit. / Minimalism *is* security.

---

## Lektion 3: Die Ethik-Tür / The ethics door

**DE:** Dieselben Werkzeuge finden *und* schließen Türen. Der Unterschied ist die **Erlaubnis**. Kein Scan, kein Test, kein „nur mal gucken" auf fremder Hardware ohne klares Ja.

*EN:* The same tools *find* and *close* doors. The difference is **authorization**. No scan, no test, no "just peeking" on hardware that isn't yours without a clear yes.

- ✅ Dein Laptop, deine Server, dein Heimnetz. / Your laptop, your servers, your home LAN.
- ✅ Ein Lab/CTF, das genau dafür da ist. / A lab or CTF built for this.
- ✅ Ein Kunde mit unterschriebenem Scope. / A client with a signed scope.
- ❌ Alles andere. / Everything else.

---

## Wortschatz / Vocabulary

| Deutsch | English |
|---|---|
| Angriffsfläche | attack surface |
| Tür / Türen | door / doors |
| offener Port | open port |
| Dienst | service |
| Erlaubnis | permission / authorization |
| verkleinern | to shrink / reduce |
| Firewall | firewall |
| Berechtigung (least privilege) | least privilege |
| die rote Katze / der rote Kater | the red cat |

---

## Mach weiter / Keep going

- `lektionen/` — die Python-Lektionen / the Python lessons.
- [`MULTI-AGENT.md`](MULTI-AGENT.md) — wo „Kali Opus" für Netz-Diagnose lebt / where "Kali Opus" lives for network diagnostics.
- **Übung / exercise:** schreibe eine kleine Python-Datei, die `ss -tulpn` ausführt und die offenen Ports zählt. / write a tiny Python file that runs `ss -tulpn` and counts the open ports.

> 🐱 *Gato Rojo signing off. Weniger Türen. / Fewer doors.*
