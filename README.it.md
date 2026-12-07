# BCN Miner per Windows

[English](README.md) · [Українська](README.uk.md) · [Español](README.es.md) · [Português](README.pt.md) · [Türkçe](README.tr.md) · [Bahasa Indonesia](README.id.md) · [Tiếng Việt](README.vi.md) · [中文](README.zh.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [فارسی](README.fa.md) · [Български](README.bg.md) · [Magyar](README.hu.md) · [ไทย](README.th.md) · [اردو](README.ur.md) · **Italiano**

Un miner desktop per Bytecoin (BCN) che fa mining sulla CPU e sulle schede video NVIDIA, AMD e Intel Arc. Ha un tema scuro e uno chiaro e un’interfaccia in venti lingue.

È un progetto indipendente della community Bytecoin, non legato ai fondatori di Bytecoin né a bcndev.

![Schermata Mining](docs/screenshots/mining-dark.png)

## Scaricare e avviare

1. Scarica `BCNMiner-<version>-win-portable.zip` da [bytecoin.community](https://bytecoin.community/#downloads) ed estrailo dove vuoi, anche su una chiavetta USB.
2. Avvia `BCNMiner.exe` e premi **Scarica il motore** (nella schermata Dispositivi o nel banner della schermata Mining). Il miner scarica da GitHub la release ufficiale di [XMRig](https://github.com/xmrig/xmrig), ne controlla lo SHA-256 e, per le schede NVIDIA, aggiunge il plugin xmrig-cuda compilato per il tuo driver. Da riga di comando fa lo stesso `powershell -ExecutionPolicy Bypass -File .\get-engine.ps1`.

Non serve installare nulla: .NET Framework 4.8 è incluso in Windows 10 e 11.

Windows Defender segnala spesso i miner come «software potenzialmente indesiderato». Se `xmrig.exe` sparisce, aggiungi tu la cartella `engine` alle esclusioni di Defender.

### Modalità portatile

L’archivio contiene una cartella `data`. Finché si trova accanto a `BCNMiner.exe`, impostazioni, registri e cache della regolazione vengono salvati lì, e l’intera cartella si può spostare su un altro PC. Elimina `data` per tenere le impostazioni in `%APPDATA%\BCN Miner`. Impostazioni → Informazioni mostra la modalità attiva.

L’interruttore «Avvia con Windows» scrive nel registro (`HKCU\...\Run`), e solo quando lo attivi.

## Come funziona

- **Interfaccia:** `BCNMiner.exe`, WPF su .NET Framework 4.8.
- **Motore:** XMRig con l’algoritmo `cn/0`, il CryptoNight originale che Bytecoin v3.5 (blocco v4) usa ancora. Il miner avvia XMRig come processo figlio, ne scrive la configurazione e legge le statistiche dalla sua API HTTP locale (solo `127.0.0.1`, token casuale). Se il miner si chiude o va in crash, il motore si ferma con lui.
- **Protocollo:** stratum in stile Monero (`login` / `job` / `submit` / `keepalived`), lo stesso che parlano bytecoin-gui e il bridge [bcn-stratum](https://github.com/bytecoinBCN-community/bcn-stratum). Il nonce è al byte 39 del blob, dove lo aspettano sia Antminer X3 sia XMRig.

Il miner integrato in bytecoin-gui usa solo la CPU. L’elenco dei pool con pool di riserva e la «difficoltà nel login» vengono da lì; il mining su GPU viene da XMRig.

**Su `cn/0` in XMRig.** La configurazione automatica di XMRig disattiva di proposito `cn/0` su ogni backend, quindi una configurazione semplice fallisce con `incompatible/disabled algorithm "cn/0"`. Nemmeno l’alias `"cn/0": "cn"` aiuta, perché quando la configurazione viene letta il profilo `cn` non esiste ancora. Così al primo avvio il miner esegue il motore una volta (fino a 30 s) con salvataggio automatico. Il motore regola da solo il profilo `cn`: ha lo stesso scratchpad da 2 MB e gli stessi kernel di `cn/0` e tiene conto della dimensione della L3 e dei parametri di ogni GPU. Il miner copia questo profilo sotto la chiave `cn/0` e lo memorizza in `probe.json`. La regolazione si ripete quando premi Dispositivi → Controlla di nuovo, o quando cambiano GPU, driver o versione del motore. Le GPU disattivate vengono semplicemente escluse per indice.

## Schede video

| Produttore | Backend | Generazioni | Note |
| --- | --- | --- | --- |
| NVIDIA | CUDA (plugin `xmrig-cuda.dll`) | Pascal (GTX 10), Turing (GTX 16, RTX 20), Ampere (RTX 30), Ada (RTX 40), Blackwell (RTX 50), RTX professionali e GPU per data center | Le RTX 50 richiedono un plugin compilato con CUDA 12.8+; il miner sceglie la build più recente che il tuo driver può eseguire (CUDA 12.9 richiede il driver 527.41+, i driver più vecchi ricevono 11.8 o 10.2). Temperatura, consumo e ventola vengono da NVML. |
| AMD | OpenCL | GCN 4 (RX 400/500), Vega, RDNA 1–4 (RX 5000–9000), Radeon Pro, Instinct | Temperatura e consumo vengono da ADL. |
| Intel | OpenCL | Arc A (Alchemist), Arc B (Battlemage) | Sperimentale. Scegli Dispositivi → Piattaforma OpenCL → Intel. |
| Grafica integrata | — | Intel UHD/Iris, Radeon nelle APU | Non usata: condivide memoria e raffreddamento con la CPU. |

XMRig supporta una sola piattaforma OpenCL alla volta. In modalità Automatica il miner sceglie AMD se c’è una Radeon dedicata, altrimenti Intel Arc. Le singole schede si possono spegnere nella schermata Dispositivi; gli interruttori compaiono dopo il primo avvio, quando il motore riporta i numeri dei dispositivi.

Quando una GPU raggiunge il limite (80 °C di default), il mining va in pausa. Riprende quando la scheda si è raffreddata di 8 °C.

![Schermata Dispositivi](docs/screenshots/devices-light.png)

## Pool o solo

- **Pool:** inserisci `host:port` del pool principale e fino a due pool di riserva, più il tuo indirizzo BCN pubblico. Il miner non ha mai bisogno di chiavi o seed. Le nuove installazioni partono con il pool della community `pool.bytecoin.community:3333` (0 % di commissione, PPLNS, <https://pool.bytecoin.community>); il pulsante «Pool della community» in Pool e nodo lo rimette come principale.
- **Solo sul tuo nodo:** bytecoind v3.5 non ha uno stratum per i miner, quindi accanto al nodo deve girare il bridge [bcn-stratum](https://github.com/bytecoinBCN-community/bcn-stratum). Le ricompense vanno all’indirizzo impostato nel bridge (`BCN_WALLET_ADDRESS`); il nome del worker compare solo nel registro del bridge. Tieni le porte 3333 e 8081 nella tua rete locale.

Pool e nodo → Test di connessione invia un solo `login` e mostra altezza del blocco, algoritmo e difficoltà delle share.

**Difficoltà delle share.** In modalità Automatica il miner invia `d=N` al bridge nella password, puntando a circa una share ogni 30 s. Dopo l’avvio controlla l’hashrate e, se serve, riavvia il motore con una nuova difficoltà. Il minimo del bridge è 1000.

## Profili di carico

| Profilo | CPU | NVIDIA |
| --- | --- | --- |
| Eco | priorità minima | bfactor 10, pause tra i lotti |
| Bilanciato | priorità sotto la norma | bfactor 6 |
| Massimo | priorità normale, nessuna concessione al sistema | bfactor 2 |

Il cursore dei thread CPU fissa un limite massimo. CryptoNight richiede 2 MB di L3 per thread, e il motore riduce da solo i thread se la cache è troppo piccola.

## Lingue

Українська, English, Español, Português, Türkçe, Bahasa Indonesia, Tiếng Việt, 中文, 한국어, 日本語, Deutsch, Français, العربية, हिन्दी, فارسی, Български, Magyar, ไทย, اردو, Italiano, 한국어, 日本語, Deutsch, Français, العربية, हिन्दी, فارسی, Български, Magyar, ไทย, اردو, Italiano — Impostazioni → Aspetto → Lingua. L’interfaccia cambia subito; mining, registro e grafico continuano. «Sistema» segue la lingua di Windows e torna all’inglese. Arabo, persiano e urdu si leggono da destra a sinistra.

Le traduzioni stanno in `src/lang/<code>.txt` come righe `key = text` (`{0}` è un segnaposto, `\n` un a capo) e vengono incorporate in fase di build. Le chiavi mancanti tornano all’inglese. Per correggere una traduzione senza ricompilare, metti `<code>.txt` in una cartella `lang` accanto a `BCNMiner.exe`; le sue righe sostituiscono quelle incorporate. Solo l’ucraino e l’inglese sono stati scritti a mano; le altre sono traduzioni automatiche, e le revisioni di madrelingua sono benvenute.

## Cosa aspettarsi

Bytecoin viene minato da ASIC Antminer X3 (~220 kH/s su CryptoNight). Una GPU moderna dà qualche kH/s su `cn/0`, una CPU qualche centinaio di H/s. Il mining su GPU qui sostiene la decentralizzazione della rete più che il profitto; confronta il prezzo dell’elettricità con la ricompensa prima di far girare più schede.

XMRig dedica l’1 % del tempo ai suoi sviluppatori come commissione; è il minimo nelle build ufficiali.

## Compilare

Serve solo Windows 10/11, senza strumenti di build:
```
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
`dist\` riceve `BCNMiner.exe`, `get-engine.ps1`, README e LICENSE. `.\build.ps1 -Release` crea anche `release\BCNMiner-<version>-win-portable.zip`.

Il codice è in C# 5, la versione del linguaggio supportata dal compilatore incluso in .NET Framework (`csc.exe`): niente `$"..."`, `?.` né membri con corpo di espressione.

## File

- `src/App.cs` — avvio, istanza singola, tema e lingua.
- `src/MainWindow.cs` — la finestra e le cinque schermate (Mining, Pool e nodo, Dispositivi, Registro, Impostazioni), area di notifica, protezione dal surriscaldamento, difficoltà automatica.
- `src/Engine.cs` — configurazione di XMRig, regolazione `cn/0`, processo, API HTTP, Job Object.
- `src/Gpu.cs` — GPU da WMI: produttore, architettura, dimensione reale della VRAM dal registro.
- `src/Net.cs` — lettura di `host:port`, test stratum, difficoltà dal target.
- `src/L.cs`, `src/lang/*.txt` — traduzioni.
- `src/Theme.cs`, `src/Styles.xaml`, `src/Ui.cs`, `src/Chart.cs` — il sistema di design e il grafico.
- `get-engine.ps1` — download del motore con controllo SHA-256.

## Licenza

BCN Miner è distribuito con licenza [GNU LGPL v3.0](LICENSE) (che integra la [GNU GPL v3.0](COPYING)). XMRig e xmrig-cuda sono GPL-3.0; non fanno parte di questo repository e vengono scaricati dalle loro release ufficiali da `get-engine.ps1`.
