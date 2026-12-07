# BCN Miner für Windows

[English](README.md) · [Українська](README.uk.md) · [Español](README.es.md) · [Português](README.pt.md) · [Türkçe](README.tr.md) · [Bahasa Indonesia](README.id.md) · [Tiếng Việt](README.vi.md) · [中文](README.zh.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · **Deutsch** · [Français](README.fr.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [فارسی](README.fa.md) · [Български](README.bg.md) · [Magyar](README.hu.md) · [ไทย](README.th.md) · [اردو](README.ur.md) · [Italiano](README.it.md)

Ein Desktop-Miner für Bytecoin (BCN), der auf der CPU und auf Grafikkarten von NVIDIA, AMD und Intel Arc mint. Er hat ein dunkles und ein helles Design und eine Oberfläche in zwanzig Sprachen.

Dies ist ein unabhängiges Projekt der Bytecoin-Community, nicht verbunden mit den Gründern von Bytecoin oder mit bcndev.

![Mining-Bildschirm](docs/screenshots/mining-dark.png)

## Herunterladen und starten

1. Laden Sie `BCNMiner-<version>-win-portable.zip` von [bytecoin.community](https://bytecoin.community/#downloads) herunter und entpacken Sie es an einen beliebigen Ort, auch auf einen USB-Stick.
2. Starten Sie `BCNMiner.exe` und drücken Sie **Engine herunterladen** (auf dem Bildschirm Geräte oder im Banner auf dem Mining-Bildschirm). Der Miner lädt das offizielle Release von [XMRig](https://github.com/xmrig/xmrig) von GitHub, prüft dessen SHA-256 und fügt für NVIDIA-Karten das passende xmrig-cuda-Plugin für Ihren Treiber hinzu. Auf der Kommandozeile erledigt das `powershell -ExecutionPolicy Bypass -File .\get-engine.ps1`.

Es muss nichts installiert werden: .NET Framework 4.8 ist in Windows 10 und 11 enthalten.

Windows Defender stuft Miner oft als „potenziell unerwünschte Software“ ein. Verschwindet `xmrig.exe`, nehmen Sie den Ordner `engine` selbst in die Ausnahmen von Defender auf.

### Portabler Modus

Das Release-Archiv enthält einen Ordner `data`. Solange er neben `BCNMiner.exe` liegt, werden Einstellungen, Protokolle und der Abstimmungs-Cache dort gespeichert, sodass der ganze Ordner auf einen anderen PC wandern kann. Löschen Sie `data`, um die Einstellungen stattdessen in `%APPDATA%\BCN Miner` zu halten. Einstellungen → Über zeigt, welcher Modus aktiv ist.

Der Schalter „Mit Windows starten“ schreibt in die Registry (`HKCU\...\Run`), und nur wenn Sie ihn einschalten.

## Wie es funktioniert

- **Oberfläche:** `BCNMiner.exe`, WPF auf .NET Framework 4.8.
- **Engine:** XMRig mit dem Algorithmus `cn/0`, dem ursprünglichen CryptoNight, das Bytecoin v3.5 (Block v4) noch verwendet. Der Miner startet XMRig als Kindprozess, schreibt dessen Konfiguration und liest Statistiken über die lokale HTTP-API (nur `127.0.0.1`, zufälliges Token). Schließt oder stürzt der Miner ab, endet die Engine mit ihm.
- **Protokoll:** Stratum im Monero-Stil (`login` / `job` / `submit` / `keepalived`), dasselbe, das bytecoin-gui und die Bridge [bcn-stratum](https://github.com/bytecoinBCN-community/bcn-stratum) sprechen. Die Nonce steht bei Byte 39 des Blobs, wo Antminer X3 und XMRig sie erwarten.

Der in bytecoin-gui eingebaute Miner nutzt nur die CPU. Die Pool-Liste mit Ersatz-Pools und die „Schwierigkeit im Login“ stammen von dort; das GPU-Mining kommt von XMRig.

**Zu `cn/0` in XMRig.** Die Autokonfiguration von XMRig schaltet `cn/0` auf jedem Backend bewusst ab, daher scheitert eine einfache Konfiguration mit `incompatible/disabled algorithm "cn/0"`. Der Alias `"cn/0": "cn"` hilft auch nicht, weil das Profil `cn` beim Lesen der Konfiguration noch nicht existiert. Deshalb startet der Miner die Engine beim ersten Start einmal (bis zu 30 s) mit Autosave. Die Engine stimmt das Profil `cn` selbst ab: Es hat dasselbe 2-MB-Scratchpad und dieselben Kernel wie `cn/0` und berücksichtigt die L3-Größe und die Parameter jeder GPU. Der Miner kopiert dieses Profil unter den Schlüssel `cn/0` und speichert es in `probe.json`. Die Abstimmung läuft erneut, wenn Sie Geräte → Erneut prüfen drücken oder sich GPUs, Treiber oder die Engine-Version ändern. Ausgeschaltete GPUs werden einfach per Index herausgefiltert.

## Grafikkarten

| Hersteller | Backend | Generationen | Hinweise |
| --- | --- | --- | --- |
| NVIDIA | CUDA (Plugin `xmrig-cuda.dll`) | Pascal (GTX 10), Turing (GTX 16, RTX 20), Ampere (RTX 30), Ada (RTX 40), Blackwell (RTX 50), professionelle RTX und Rechenzentrums-GPUs | RTX 50 braucht ein mit CUDA 12.8+ gebautes Plugin; der Miner wählt den neuesten Build, den Ihr Treiber ausführen kann (CUDA 12.9 braucht Treiber 527.41+, ältere Treiber bekommen 11.8 oder 10.2). Temperatur, Leistung und Lüfter kommen von NVML. |
| AMD | OpenCL | GCN 4 (RX 400/500), Vega, RDNA 1–4 (RX 5000–9000), Radeon Pro, Instinct | Temperatur und Leistung kommen von ADL. |
| Intel | OpenCL | Arc A (Alchemist), Arc B (Battlemage) | Experimentell. Wählen Sie Geräte → OpenCL-Plattform → Intel. |
| Integrierte Grafik | — | Intel UHD/Iris, Radeon in APUs | Nicht genutzt: Sie teilt Speicher und Kühlung mit der CPU. |

XMRig unterstützt jeweils nur eine OpenCL-Plattform. Im Modus Automatisch wählt der Miner AMD, wenn eine dedizierte Radeon vorhanden ist, sonst Intel Arc. Einzelne Karten lassen sich auf dem Bildschirm Geräte ausschalten; die Schalter erscheinen nach dem ersten Lauf, sobald die Engine die Gerätenummern meldet.

Erreicht eine GPU die Grenze (standardmäßig 80 °C), pausiert das Mining. Es geht weiter, sobald die Karte um 8 °C abgekühlt ist.

![Bildschirm Geräte](docs/screenshots/devices-light.png)

## Pool oder solo

- **Pool:** Geben Sie `host:port` des Haupt-Pools und bis zu zwei Ersatz-Pools ein, dazu Ihre öffentliche BCN-Adresse. Der Miner braucht nie Schlüssel oder Seed. Neue Installationen starten mit dem Community-Pool `pool.bytecoin.community:3333` (0 % Gebühr, PPLNS, <https://pool.bytecoin.community>); die Schaltfläche „Community-Pool“ unter Pool & Knoten setzt ihn wieder als Haupt-Pool.
- **Solo auf eigenem Knoten:** bytecoind v3.5 hat kein Stratum für Miner, daher muss die Bridge [bcn-stratum](https://github.com/bytecoinBCN-community/bcn-stratum) neben dem Knoten laufen. Belohnungen gehen an die in der Bridge eingestellte Adresse (`BCN_WALLET_ADDRESS`); der Worker-Name erscheint nur im Bridge-Protokoll. Halten Sie die Ports 3333 und 8081 in Ihrem LAN.

Pool & Knoten → Verbindungstest sendet ein einzelnes `login` und zeigt Blockhöhe, Algorithmus und Share-Schwierigkeit.

**Share-Schwierigkeit.** Im Modus Automatisch sendet der Miner `d=N` im Passwort an die Bridge und zielt auf etwa einen Share alle 30 s. Nach dem Start prüft er die Hashrate und startet die Engine bei Bedarf mit neuer Schwierigkeit neu. Das Minimum der Bridge ist 1000.

## Lastprofile

| Profil | CPU | NVIDIA |
| --- | --- | --- |
| Sparsam | niedrigste Priorität | bfactor 10, Pausen zwischen Paketen |
| Ausgewogen | Priorität unter normal | bfactor 6 |
| Maximum | normale Priorität, keine Rücksicht auf das System | bfactor 2 |

Der Regler für CPU-Threads setzt eine Obergrenze. CryptoNight braucht 2 MB L3 pro Thread, und die Engine senkt die Thread-Zahl selbst, wenn der Cache zu klein ist.

## Sprachen

Українська, English, Español, Português, Türkçe, Bahasa Indonesia, Tiếng Việt, 中文, 한국어, 日本語, Deutsch, Français, العربية, हिन्दी, فارسی, Български, Magyar, ไทย, اردو, Italiano, 한국어, 日本語, Deutsch, Français, العربية, हिन्दी, فارسی, Български, Magyar, ไทย, اردو, Italiano — Einstellungen → Darstellung → Sprache. Die Oberfläche wechselt sofort; Mining, Protokoll und Diagramm laufen weiter. „System“ folgt der Sprache von Windows und fällt auf Englisch zurück. Arabisch, Persisch und Urdu werden von rechts nach links dargestellt.

Übersetzungen liegen in `src/lang/<code>.txt` als Zeilen `key = text` (`{0}` ist ein Platzhalter, `\n` ein Zeilenumbruch) und werden beim Bauen eingebettet. Fehlende Schlüssel fallen auf Englisch zurück. Um eine Übersetzung ohne Neubau zu korrigieren, legen Sie `<code>.txt` in einen Ordner `lang` neben `BCNMiner.exe`; seine Zeilen überschreiben die eingebauten. Nur Ukrainisch und Englisch wurden von Hand geschrieben; die übrigen sind maschinelle Übersetzungen, und Korrekturen von Muttersprachlern sind willkommen.

## Was zu erwarten ist

Bytecoin wird von Antminer-X3-ASICs gemint (~220 kH/s auf CryptoNight). Eine moderne GPU schafft auf `cn/0` einige kH/s, eine CPU einige hundert H/s. GPU-Mining unterstützt hier eher die Dezentralisierung des Netzes als den Gewinn; vergleichen Sie Ihren Strompreis mit der Belohnung, bevor Sie mehrere Karten laufen lassen.

XMRig gibt 1 % der Zeit als Gebühr an seine Entwickler; das ist das Minimum in offiziellen Builds.

## Bauen

Es wird nur Windows 10/11 gebraucht, keine Build-Werkzeuge:
```
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
`dist\` erhält `BCNMiner.exe`, `get-engine.ps1`, README und LICENSE. `.\build.ps1 -Release` packt zusätzlich `release\BCNMiner-<version>-win-portable.zip`.

Der Code ist C# 5, die Sprachversion des mit .NET Framework gelieferten Compilers (`csc.exe`): kein `$"..."`, `?.` und keine Member mit Ausdruckskörper.

## Dateien

- `src/App.cs` — Start, einzelne Instanz, Design und Sprache.
- `src/MainWindow.cs` — das Fenster und fünf Bildschirme (Mining, Pool & Knoten, Geräte, Protokoll, Einstellungen), Infobereich, Überhitzungsschutz, automatische Schwierigkeit.
- `src/Engine.cs` — XMRig-Konfiguration, `cn/0`-Abstimmung, Prozess, HTTP-API, Job Object.
- `src/Gpu.cs` — GPUs aus WMI: Hersteller, Architektur, echte VRAM-Größe aus der Registry.
- `src/Net.cs` — Auswertung von `host:port`, Stratum-Test, Schwierigkeit aus dem Target.
- `src/L.cs`, `src/lang/*.txt` — Übersetzungen.
- `src/Theme.cs`, `src/Styles.xaml`, `src/Ui.cs`, `src/Chart.cs` — das Designsystem und das Diagramm.
- `get-engine.ps1` — Download der Engine mit SHA-256-Prüfung.

## Lizenz

BCN Miner steht unter der [GNU LGPL v3.0](LICENSE) (die die [GNU GPL v3.0](COPYING) ergänzt). XMRig und xmrig-cuda stehen unter GPL-3.0; sie sind nicht Teil dieses Repositorys und werden von `get-engine.ps1` aus ihren offiziellen Releases heruntergeladen.
