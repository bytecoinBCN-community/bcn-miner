# BCN Miner pour Windows

[English](README.md) · [Українська](README.uk.md) · [Español](README.es.md) · [Português](README.pt.md) · [Türkçe](README.tr.md) · [Bahasa Indonesia](README.id.md) · [Tiếng Việt](README.vi.md) · [中文](README.zh.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · **Français** · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [فارسی](README.fa.md) · [Български](README.bg.md) · [Magyar](README.hu.md) · [ไทย](README.th.md) · [اردو](README.ur.md) · [Italiano](README.it.md)

Un mineur de bureau pour Bytecoin (BCN) qui mine sur le CPU et sur les cartes graphiques NVIDIA, AMD et Intel Arc. Il a un thème sombre et un thème clair, et une interface en vingt langues.

C’est un projet indépendant de la communauté Bytecoin, sans lien avec les fondateurs de Bytecoin ni avec bcndev.

![Écran Minage](docs/screenshots/mining-dark.png)

## Télécharger et lancer

1. Téléchargez `BCNMiner-<version>-win-portable.zip` sur [bytecoin.community](https://bytecoin.community/#downloads) et décompressez-le où vous voulez, y compris sur une clé USB.
2. Lancez `BCNMiner.exe` et appuyez sur **Télécharger le moteur** (sur l’écran Appareils ou dans la bannière de l’écran Minage). Le mineur télécharge la version officielle de [XMRig](https://github.com/xmrig/xmrig) sur GitHub, vérifie son SHA-256 et, pour les cartes NVIDIA, ajoute le plugin xmrig-cuda compilé pour votre pilote. En ligne de commande, `powershell -ExecutionPolicy Bypass -File .\get-engine.ps1` fait la même chose.

Rien à installer : .NET Framework 4.8 est fourni avec Windows 10 et 11.

Windows Defender signale souvent les mineurs comme « logiciels potentiellement indésirables ». Si `xmrig.exe` disparaît, ajoutez vous-même le dossier `engine` aux exclusions de Defender.

### Mode portable

L’archive contient un dossier `data`. Tant qu’il se trouve à côté de `BCNMiner.exe`, les paramètres, les journaux et le cache de réglage y sont enregistrés, et tout le dossier peut être déplacé sur un autre PC. Supprimez `data` pour garder les paramètres dans `%APPDATA%\BCN Miner`. Paramètres → À propos indique le mode actif.

L’interrupteur « Lancer avec Windows » écrit dans le registre (`HKCU\...\Run`), et seulement si vous l’activez.

## Fonctionnement

- **Interface :** `BCNMiner.exe`, WPF sur .NET Framework 4.8.
- **Moteur :** XMRig avec l’algorithme `cn/0`, le CryptoNight d’origine qu’utilise encore Bytecoin v3.5 (bloc v4). Le mineur lance XMRig comme processus enfant, écrit sa configuration et lit les statistiques via son API HTTP locale (`127.0.0.1` uniquement, jeton aléatoire). Si le mineur se ferme ou plante, le moteur s’arrête avec lui.
- **Protocole :** stratum de type Monero (`login` / `job` / `submit` / `keepalived`), le même que parlent bytecoin-gui et le pont [bcn-stratum](https://github.com/bytecoinBCN-community/bcn-stratum). Le nonce est à l’octet 39 du blob, là où l’attendent l’Antminer X3 et XMRig.

Le mineur intégré à bytecoin-gui n’utilise que le CPU. La liste de pools avec pools de secours et la « difficulté dans le login » viennent de là ; le minage GPU vient de XMRig.

**À propos de `cn/0` dans XMRig.** La configuration automatique de XMRig désactive volontairement `cn/0` sur chaque backend, si bien qu’une configuration simple échoue avec `incompatible/disabled algorithm "cn/0"`. L’alias `"cn/0": "cn"` n’aide pas non plus, car le profil `cn` n’existe pas encore quand la configuration est lue. Au premier démarrage, le mineur lance donc le moteur une fois (jusqu’à 30 s) avec sauvegarde automatique. Le moteur règle lui-même le profil `cn` : il a le même scratchpad de 2 Mo et les mêmes noyaux que `cn/0` et tient compte de la taille du cache L3 et des paramètres de chaque GPU. Le mineur copie ce profil sous la clé `cn/0` et le met en cache dans `probe.json`. Le réglage est refait quand vous appuyez sur Appareils → Vérifier à nouveau, ou quand les GPU, les pilotes ou la version du moteur changent. Les GPU désactivés sont simplement filtrés par index.

## Cartes graphiques

| Fabricant | Backend | Générations | Remarques |
| --- | --- | --- | --- |
| NVIDIA | CUDA (plugin `xmrig-cuda.dll`) | Pascal (GTX 10), Turing (GTX 16, RTX 20), Ampere (RTX 30), Ada (RTX 40), Blackwell (RTX 50), RTX professionnelles et GPU de centre de données | Les RTX 50 demandent un plugin compilé avec CUDA 12.8+ ; le mineur choisit la build la plus récente que votre pilote sait exécuter (CUDA 12.9 demande le pilote 527.41+, les pilotes plus anciens reçoivent 11.8 ou 10.2). Température, consommation et ventilateur viennent de NVML. |
| AMD | OpenCL | GCN 4 (RX 400/500), Vega, RDNA 1–4 (RX 5000–9000), Radeon Pro, Instinct | Température et consommation viennent d’ADL. |
| Intel | OpenCL | Arc A (Alchemist), Arc B (Battlemage) | Expérimental. Choisissez Appareils → Plateforme OpenCL → Intel. |
| Graphique intégré | — | Intel UHD/Iris, Radeon des APU | Non utilisé : il partage la mémoire et le refroidissement avec le CPU. |

XMRig ne prend en charge qu’une plateforme OpenCL à la fois. En mode Auto, le mineur choisit AMD si une Radeon dédiée est présente, sinon Intel Arc. Chaque carte peut être désactivée sur l’écran Appareils ; les interrupteurs apparaissent après le premier lancement, quand le moteur indique les numéros des appareils.

Quand un GPU atteint la limite (80 °C par défaut), le minage se met en pause. Il reprend dès que la carte a refroidi de 8 °C.

![Écran Appareils](docs/screenshots/devices-light.png)

## Pool ou solo

- **Pool :** saisissez `host:port` du pool principal et jusqu’à deux pools de secours, ainsi que votre adresse BCN publique. Le mineur n’a jamais besoin de clés ni de seed. Les nouvelles installations démarrent avec le pool communautaire `pool.bytecoin.community:3333` (0 % de frais, PPLNS, <https://pool.bytecoin.community>) ; le bouton « Pool communautaire » dans Pool et nœud le remet en pool principal.
- **Solo sur votre propre nœud :** bytecoind v3.5 n’a pas de stratum pour les mineurs, il faut donc faire tourner le pont [bcn-stratum](https://github.com/bytecoinBCN-community/bcn-stratum) à côté du nœud. Les récompenses vont à l’adresse configurée dans le pont (`BCN_WALLET_ADDRESS`) ; le nom du worker n’apparaît que dans le journal du pont. Gardez les ports 3333 et 8081 dans votre réseau local.

Pool et nœud → Test de connexion envoie un seul `login` et affiche la hauteur de bloc, l’algorithme et la difficulté des shares.

**Difficulté des shares.** En mode Auto, le mineur envoie `d=N` au pont dans le mot de passe, en visant environ une share toutes les 30 s. Après le démarrage, il vérifie le hashrate et, si besoin, relance le moteur avec une nouvelle difficulté. Le minimum du pont est 1000.

## Profils de charge

| Profil | CPU | NVIDIA |
| --- | --- | --- |
| Éco | priorité la plus basse | bfactor 10, pauses entre lots |
| Équilibré | priorité inférieure à la normale | bfactor 6 |
| Maximum | priorité normale, aucune concession au système | bfactor 2 |

Le curseur des threads CPU fixe une limite haute. CryptoNight a besoin de 2 Mo de L3 par thread, et le moteur réduit lui-même le nombre de threads si le cache est trop petit.

## Langues

Українська, English, Español, Português, Türkçe, Bahasa Indonesia, Tiếng Việt, 中文, 한국어, 日本語, Deutsch, Français, العربية, हिन्दी, فارسی, Български, Magyar, ไทย, اردو, Italiano, 한국어, 日本語, Deutsch, Français, العربية, हिन्दी, فارسی, Български, Magyar, ไทย, اردو, Italiano — Paramètres → Apparence → Langue. L’interface change aussitôt ; le minage, le journal et le graphique continuent. « Système » suit la langue de Windows, avec l’anglais par défaut. L’arabe, le persan et l’ourdou s’affichent de droite à gauche.

Les traductions sont dans `src/lang/<code>.txt` sous forme de lignes `key = text` (`{0}` est un paramètre, `\n` un saut de ligne) et sont intégrées à la compilation. Les clés manquantes reviennent à l’anglais. Pour corriger une traduction sans recompiler, placez `<code>.txt` dans un dossier `lang` à côté de `BCNMiner.exe` ; ses lignes remplacent celles intégrées. Seuls l’ukrainien et l’anglais ont été écrits à la main ; les autres sont des traductions automatiques, et les relectures par des locuteurs natifs sont bienvenues.

## À quoi s’attendre

Bytecoin est miné par des ASIC Antminer X3 (~220 kH/s sur CryptoNight). Un GPU moderne donne quelques kH/s sur `cn/0`, un CPU quelques centaines de H/s. Le minage GPU sert ici davantage la décentralisation du réseau que le profit ; comparez votre prix de l’électricité à la récompense avant de faire tourner plusieurs cartes.

XMRig consacre 1 % du temps à ses développeurs ; c’est le minimum dans les builds officielles.

## Compilation

Seul Windows 10/11 est nécessaire, sans outils de compilation :
```
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
`dist\` reçoit `BCNMiner.exe`, `get-engine.ps1`, README et LICENSE. `.\build.ps1 -Release` crée aussi `release\BCNMiner-<version>-win-portable.zip`.

Le code est en C# 5, la version du langage prise en charge par le compilateur fourni avec .NET Framework (`csc.exe`) : pas de `$"..."`, de `?.` ni de membres à corps d’expression.

## Fichiers

- `src/App.cs` — démarrage, instance unique, thème et langue.
- `src/MainWindow.cs` — la fenêtre et les cinq écrans (Minage, Pool et nœud, Appareils, Journal, Paramètres), zone de notification, protection contre la surchauffe, difficulté automatique.
- `src/Engine.cs` — configuration de XMRig, réglage `cn/0`, processus, API HTTP, Job Object.
- `src/Gpu.cs` — GPU depuis WMI : fabricant, architecture, taille réelle de la VRAM depuis le registre.
- `src/Net.cs` — lecture de `host:port`, test stratum, difficulté à partir de la cible.
- `src/L.cs`, `src/lang/*.txt` — traductions.
- `src/Theme.cs`, `src/Styles.xaml`, `src/Ui.cs`, `src/Chart.cs` — le système de design et le graphique.
- `get-engine.ps1` — téléchargement du moteur avec vérification SHA-256.

## Licence

BCN Miner est sous licence [GNU LGPL v3.0](LICENSE) (qui complète la [GNU GPL v3.0](COPYING)). XMRig et xmrig-cuda sont sous GPL-3.0 ; ils ne font pas partie de ce dépôt et sont téléchargés depuis leurs versions officielles par `get-engine.ps1`.
