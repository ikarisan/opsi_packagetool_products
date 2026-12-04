# opsi-Produkte

Produktdefinitionen für das **opsi-Paketbau-Framework**
([opsi_packagetool](https://github.com/ikarisan/opsi_packagetool)). Je Programm ein Verzeichnis mit
einer `product.toml`, die beschreibt, wie das Framework daraus ein opsi-Paket für Windows-Clients
baut: Installertyp, Erkennung, Installeraufruf, Versionsprüfung und woher der Installer kommt.

Dieses Repository enthält **keine Installer und keine sonstigen Binärdateien wie z. B. Icons**,
sondern nur die kleinen Textdateien. Die Installer holt das Panel des Frameworks bei Bedarf selbst
vom Hersteller (*Von URL laden*).

## Verwenden

Das Verzeichnis `products/` des Frameworks ist ein eigener Klon dieses Repositorys:

```bash
cd <Framework-Verzeichnis>
git clone <Adresse-dieses-Repositorys> products
```

Das geht nur in einen Ordner, der noch nicht existiert oder leer ist. Danach im Panel *Versionen
prüfen*, *Von URL laden* und *Analysieren* ausführen. Wer einen vorhandenen `products/`-Ordner
umstellen will, findet den Weg in der `howto.md` des Frameworks, Abschnitt „Eigene Produkte“.

Die Datei [`products.toml`](products.toml) nennt die **Framework-Version**, ab der sich diese
Produkte bauen lassen (`requires_framework`). Ist das Framework älter, warnt das Panel beim Start.

## Was in einem Produktverzeichnis liegt

| Datei | Inhalt |
|---|---|
| `product.toml` | die Beschreibung des Pakets von Hand oder aus *Neues Paket anlegen* |
| `probe.json` | Ergebnis der Analyse der Installerdatei: Version, MSI-ProductCode, Features. Enthält Zeitstempel |
| `check.json` | die zuletzt beim Hersteller gefundene Version. Enthält Zeitstempel |
| `version.json` | nur bei Windows-Updates (`msu`): Prüfsumme, Größe, KB-Nummer, CBS-Paketidentität |
| `payload/policies.json` | nur wo nötig (Firefox): handgeschriebene Dateien, die ins Paket gehören |

Alles andere bleibt draußen, siehe [`.gitignore`](.gitignore): der Installer unter `files/`, Icons
und andere Binärdateien sowie der übrige `payload/`. `probe.json` und `check.json` ändern sich bei
jedem Lauf, das ist Rauschen in der Historie und gewollt: Sie sollen auf dem Rechner am opsi-Server
sichtbar sein, der kein Internet hat.

## Die Produkte

Stand 04.12.2026. Die aktuelle Liste ergibt sich aus den Verzeichnissen.

| Verzeichnis | Name | Installertyp | Stand |
|---|---|---|---|
| `7zip` | 7-Zip | `msi` |  |
| `acrobat-reader` | Adobe Acrobat DC | `msi` |  |
| `adoptium-jre21` | Eclipse Temurin JRE with Hotspot | `msi` |  |
| `brother-pt-9700pc-driver` | Brother PT-9700PC | `treiberpaket` |  |
| `brother-ptouch-editor5` | P-touch Editor v5 | `installshield-pftw` |  |
| `brother-ptouch-editor6` | P-touch Editor v6 | `msi` |  |
| `dell-latitude5501-bios` | Dell Latitude 5501 System-BIOS | `delldup` |  |
| `dotnet-runtime-10-cli` | Microsoft .NET Runtime | `generic` |  |
| `dotnet-runtime-10-desktop` | Microsoft Windows Desktop Runtime | `generic` | in Arbeit, noch nicht funktionsfähig |
| `filezilla` | FileZilla | `nsis` |  |
| `firefox` | Mozilla Firefox | `msi` |  |
| `firefox-esr` | Mozilla Firefox ESR | `msi` |  |
| `git-scm` | Git | `inno` |  |
| `google-chrome-enterprise` | Google Chrome | `msi` |  |
| `greenshot` | Greenshot | `inno` |  |
| `inkscape` | Inkscape | `msi` |  |
| `keepassxc` | KeePassXC | `msi` |  |
| `libreoffice` | LibreOffice | `msi` |  |
| `notepadplusplus` | Notepad++ | `msi` |  |
| `notepadplusplus-extensions` | Notepad++ Erweiterungen | `files` |  |
| `paint.net` | Paint.NET | `msi` |  |
| `pdfxchange-v11` | PDF-XChange Editor | `msi` |  |
| `putty` | PuTTY release | `msi` |  |
| `python3-13` | Python 3.13 | `generic` |  |
| `python3-14` | Python 3.14 | `generic` |  |
| `sizer4` | Sizer | `msi` |  |
| `tortoise-git` | TortoiseGit | `msi` |  |
| `usb-network-gate-11` | USB Network Gate | `inno` |  |
| `vcredist-14-x64` | Microsoft Visual C++ v14 Redistributable x64 | `generic` |  |
| `vcredist-14-x86` | Microsoft Visual C++ v14 Redistributable x86 | `generic` |  |
| `veracrypt` | VeraCrypt | `msi` | in Arbeit, noch nicht funktionsfähig |
| `visualstudio-code` | Visual Studio Code | `inno` |  |
| `win11-25h2-cumulative` | Cumulative Update for Windows 11, version 25H2 for x64-based Systems | `msu` |  |
| `win11-defender-platform` | Microsoft Defender Platform | `selfextract` |  |
| `win11-defender-signatures` | Microsoft Defender Antivirus | `selfextract` |  |
| `win11-dotnet-framework-4` | .NET Framework Update (Windows 11 25H2) | `msu` |  |
| `win11-ms-edge-enterprise` | Microsoft Edge | `msi` |  |
| `win11-webview2-runtime` | Microsoft Edge WebView2 Runtime | `generic` |  |
| `xca` | XCA | `msi` |  |
| `zabbix-agent2` | Zabbix Agent 2 | `msi` |  |
| `zabbix-agent2-lts-7` | Zabbix Agent 2 | `msi` |  |

Die Installertypen erklärt das Framework (`howto.md`, Abschnitt 11.2).

## Hinweise

- **Für eine bestimmte Umgebung geschrieben:** Clients ohne Internet, Installation für alle
  Benutzer, ausgewählte Features, eigene Erkennung. Vor dem Einsatz `product.toml` lesen, an die
  eigene Umgebung anpassen und mit einem Testclient prüfen. Eine Gewähr gibt es nicht.
- **Icons fehlen:** Ein Bild, das eine `product.toml` mit `icon = "…"` nennt, liegt nicht in diesem
  Repository. Das Framework bricht den Bau ab, wenn ein eingetragenes Bild fehlt: entweder ein
  eigenes PNG (160 × 160) neben die `product.toml` legen oder `icon` leeren.
- **Marken:** Programm- und Herstellernamen gehören ihren Inhabern und stehen hier nur zur
  Bezeichnung.
- **Herstellerlizenzen:** Ob und wie sich ein Programm verteilen lässt, regelt die Lizenz des
  Herstellers, nicht dieses Repository.

## Eigene Produkte beisteuern

Ein Verzeichnis nach dem Muster der vorhandenen anlegen (am einfachsten über *Neues Paket anlegen*
im Panel oder als Kopie eines ähnlichen Produkts) und die `product.toml` ausfüllen. Fertige,
kommentierte Vorlagen für `msi`, `inno` und `msu` liegen im Framework unter `examples/`.

## Lizenz

**Gemeinfrei:** Jeder darf damit tun, was er will, ohne Auflagen und ohne Namensnennung. Der
Wortlaut steht in [`LICENSE`](LICENSE) („The Unlicense“).

---

## English

Product definitions for the **opsi packaging framework**
([opsi_packagetool](https://github.com/ikarisan/opsi_packagetool)): one folder per program, with a
`product.toml` that tells the framework how to build an opsi package for Windows clients. No
installers and no other binary files (such as icons) are included, only the small text files; the
framework's panel fetches installers from the vendor on demand. A product that names an icon needs
that image next to its `product.toml`, or the build stops: add your own PNG or clear `icon`.

Use it by cloning this repository into the framework's `products/` folder
(`git clone <address> products`, into a folder that doesn't exist yet or is empty).
`products.toml` names the framework version these products need; the panel warns if it's older.
The products were written for one particular environment (clients without internet), so read and
adapt a `product.toml` before using it, and test with a test client. Program and vendor names belong
to their owners. Released into the public domain, see [`LICENSE`](LICENSE).
