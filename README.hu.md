# BCN Miner Windowsra

[English](README.md) · [Українська](README.uk.md) · [Español](README.es.md) · [Português](README.pt.md) · [Türkçe](README.tr.md) · [Bahasa Indonesia](README.id.md) · [Tiếng Việt](README.vi.md) · [中文](README.zh.md) · [한국어](README.ko.md) · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [فارسی](README.fa.md) · [Български](README.bg.md) · **Magyar** · [ไทย](README.th.md) · [اردو](README.ur.md) · [Italiano](README.it.md)

Asztali bányászprogram a Bytecoinhoz (BCN), amely a processzoron és NVIDIA, AMD, Intel Arc videokártyákon bányászik. Sötét és világos témája van, a felülete húsz nyelven érhető el.

Ez a Bytecoin-közösség független projektje, nem kapcsolódik a Bytecoin alapítóihoz és a bcndevhez.

![Bányászat képernyő](docs/screenshots/mining-dark.png)

## Letöltés és indítás

1. Töltse le a `BCNMiner-<version>-win-portable.zip` fájlt a [bytecoin.community](https://bytecoin.community/#downloads) oldalról, és csomagolja ki bárhová, akár pendrive-ra is.
2. Indítsa el a `BCNMiner.exe`-t, és nyomja meg a **Motor letöltése** gombot (az Eszközök képernyőn vagy a Bányászat képernyő sávjában). A program letölti az [XMRig](https://github.com/xmrig/xmrig) hivatalos kiadását a GitHubról, ellenőrzi az SHA-256-ot, és NVIDIA-kártyákhoz hozzáadja az illesztőjéhez fordított xmrig-cuda bővítményt. Parancssorból ugyanezt a `powershell -ExecutionPolicy Bypass -File .\get-engine.ps1` végzi.

Semmit sem kell telepíteni: a .NET Framework 4.8 a Windows 10 és 11 része.

A Windows Defender gyakran „potenciálisan nem kívánt szoftvernek” jelöli a bányászprogramokat. Ha az `xmrig.exe` eltűnik, vegye fel az `engine` mappát a Defender kivételei közé.

### Hordozható mód

A kiadás archívuma tartalmaz egy `data` mappát. Amíg ez a `BCNMiner.exe` mellett van, a beállítások, naplók és a hangolási gyorsítótár oda kerülnek, így az egész mappa átvihető egy másik gépre. Törölje a `data` mappát, ha a beállításokat inkább a `%APPDATA%\BCN Miner` mappában szeretné tartani. A Beállítások → Névjegy mutatja, melyik mód aktív.

Az „Indítás a Windowszal” kapcsoló a rendszerleíró adatbázisba ír (`HKCU\...\Run`), és csak akkor, ha bekapcsolja.

## Hogyan működik

- **Felület:** `BCNMiner.exe`, WPF a .NET Framework 4.8-on.
- **Motor:** XMRig a `cn/0` algoritmussal, az eredeti CryptoNighttal, amelyet a Bytecoin v3.5 (v4 blokk) még használ. A program gyermekfolyamatként indítja az XMRig-et, megírja a konfigurációját, és a helyi HTTP API-ján olvassa a statisztikákat (csak `127.0.0.1`, véletlen token). Ha a program bezárul vagy összeomlik, a motor vele együtt leáll.
- **Protokoll:** Monero-stílusú stratum (`login` / `job` / `submit` / `keepalived`), ugyanaz, amit a bytecoin-gui és a [bcn-stratum](https://github.com/bytecoinBCN-community/bcn-stratum) híd beszél. A nonce a blob 39. bájtján van, ahol az Antminer X3 és az XMRig is várja.

A bytecoin-gui beépített bányászprogramja csak a CPU-t használja. A tartalék poolokat is tartalmazó poollista és a „nehézség a loginban” onnan származik; a GPU-s bányászat az XMRig-től.

**A `cn/0`-ról az XMRig-ben.** Az XMRig automatikus konfigurációja szándékosan kikapcsolja a `cn/0`-t minden háttérrendszeren, ezért egy egyszerű konfiguráció `incompatible/disabled algorithm "cn/0"` hibával áll le. A `"cn/0": "cn"` álnév sem segít, mert a `cn` profil a konfiguráció beolvasásakor még nem létezik. Ezért az első indításkor a program egyszer lefuttatja a motort (legfeljebb 30 mp-ig) automatikus mentéssel. A motor maga hangolja a `cn` profilt: ugyanaz a 2 MB-os scratchpad és ugyanazok a kernelek, mint a `cn/0`-nál, és figyelembe veszi az L3 méretét és minden GPU paramétereit. A program ezt a profilt a `cn/0` kulcs alá másolja, és a `probe.json` fájlba menti. A hangolás újra lefut, ha megnyomja az Eszközök → Újraellenőrzés gombot, vagy ha a GPU-k, az illesztők vagy a motor verziója változik. A kikapcsolt GPU-kat egyszerűen index alapján kiszűri.

## Videokártyák

| Gyártó | Háttérrendszer | Generációk | Megjegyzés |
| --- | --- | --- | --- |
| NVIDIA | CUDA (`xmrig-cuda.dll` bővítmény) | Pascal (GTX 10), Turing (GTX 16, RTX 20), Ampere (RTX 30), Ada (RTX 40), Blackwell (RTX 50), professzionális RTX és adatközponti GPU-k | Az RTX 50-hez CUDA 12.8+ verzióval fordított bővítmény kell; a program a legújabb olyan változatot választja, amelyet az illesztő futtatni tud (a CUDA 12.9 527.41+ illesztőt igényel, a régebbiek 11.8-at vagy 10.2-t kapnak). A hőmérséklet, a teljesítmény és a ventilátor adatai az NVML-ből jönnek. |
| AMD | OpenCL | GCN 4 (RX 400/500), Vega, RDNA 1–4 (RX 5000–9000), Radeon Pro, Instinct | A hőmérséklet és a teljesítmény az ADL-ből jön. |
| Intel | OpenCL | Arc A (Alchemist), Arc B (Battlemage) | Kísérleti. Válassza: Eszközök → OpenCL-platform → Intel. |
| Integrált grafika | — | Intel UHD/Iris, Radeon az APU-kban | Nincs használva: osztozik a memórián és a hűtésen a CPU-val. |

Az XMRig egyszerre csak egy OpenCL-platformot támogat. Automatikus módban a program AMD-t választ, ha van dedikált Radeon, egyébként Intel Arcot. Az egyes kártyák az Eszközök képernyőn kapcsolhatók ki; a kapcsolók az első futtatás után jelennek meg, amikor a motor jelenti az eszközök számát.

Ha bármelyik GPU eléri a határt (alapértelmezés szerint 80 °C), a bányászat szünetel. Akkor folytatódik, amikor a kártya 8 °C-kal lehűlt.

![Eszközök képernyő](docs/screenshots/devices-light.png)

## Pool vagy szóló

- **Pool:** adja meg a fő pool `host:port` címét és legfeljebb két tartalék poolt, valamint a nyilvános BCN-címét. A programnak soha nincs szüksége kulcsokra vagy seedre. Az új telepítések a közösségi poollal indulnak: `pool.bytecoin.community:3333` (0 % díj, PPLNS, <https://pool.bytecoin.community>); a Pool és csomópont oldal „Közösségi pool” gombja visszaállítja fő poolnak.
- **Szóló a saját csomóponton:** a bytecoind v3.5 nem ad stratumot a bányászoknak, ezért a csomópont mellett a [bcn-stratum](https://github.com/bytecoinBCN-community/bcn-stratum) hídnak kell futnia. A jutalom a hídban beállított címre megy (`BCN_WALLET_ADDRESS`); a worker neve csak a híd naplójában látszik. A 3333-as és 8081-es port maradjon a helyi hálózaton.

A Pool és csomópont → Kapcsolatpróba egyetlen `login` kérést küld, és megmutatja a blokkmagasságot, az algoritmust és a share-nehézséget.

**Share-nehézség.** Automatikus módban a program a jelszóban `d=N` értéket küld a hídnak, kb. 30 mp-enként egy share-re célozva. Indítás után ellenőrzi a hashrátát, és szükség esetén új nehézséggel újraindítja a motort. A híd minimuma 1000.

## Terhelési profilok

| Profil | CPU | NVIDIA |
| --- | --- | --- |
| Takarékos | legalacsonyabb prioritás | bfactor 10, szünetek a csomagok között |
| Kiegyensúlyozott | normál alatti prioritás | bfactor 6 |
| Maximális | normál prioritás, nincs engedmény a rendszernek | bfactor 2 |

A CPU-szálak csúszkája felső korlátot állít. A CryptoNightnak szálanként 2 MB L3 kell, és a motor maga csökkenti a szálak számát, ha a gyorsítótár túl kicsi.

## Nyelvek

Українська, English, Español, Português, Türkçe, Bahasa Indonesia, Tiếng Việt, 中文, 한국어, 日本語, Deutsch, Français, العربية, हिन्दी, فارسی, Български, Magyar, ไทย, اردو, Italiano, 한국어, 日本語, Deutsch, Français, العربية, हिन्दी, فارسی, Български, Magyar, ไทย, اردو, Italiano — Beállítások → Megjelenés → Nyelv. A felület azonnal vált; a bányászat, a napló és a grafikon fut tovább. A „Rendszer” a Windows nyelvét követi, alapértelmezésként angol. Az arab, a perzsa és az urdu jobbról balra jelenik meg.

A fordítások a `src/lang/<code>.txt` fájlokban vannak `key = text` sorokként (`{0}` helyőrző, `\n` sortörés), és fordításkor beépülnek. A hiányzó kulcsok angolra esnek vissza. Ha újrafordítás nélkül szeretne javítani egy fordítást, tegye a `<code>.txt` fájlt egy `lang` mappába a `BCNMiner.exe` mellé; a sorai felülírják a beépítetteket. Csak az ukrán és az angol készült kézzel; a többi gépi fordítás, és szívesen fogadjuk az anyanyelvi lektorálást.

## Mire számítson

A Bytecoint Antminer X3 ASIC-ek bányásszák (~220 kH/s CryptoNighton). Egy modern GPU néhány kH/s-ot ad `cn/0`-n, egy CPU néhány száz H/s-ot. A GPU-s bányászat itt inkább a hálózat decentralizációját szolgálja, mint a nyereséget; több kártya futtatása előtt vesse össze az áram árát a jutalommal.

Az XMRig az idő 1 %-át díjként a fejlesztőinek adja; ez a minimum a hivatalos változatokban.

## Fordítás

Csak Windows 10/11 kell, fordítóeszközök nélkül:
```
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
A `dist\` mappába kerül a `BCNMiner.exe`, a `get-engine.ps1`, a README és a LICENSE. A `.\build.ps1 -Release` a `release\BCNMiner-<version>-win-portable.zip` csomagot is elkészíti.

A kód C# 5 nyelvű, ezt támogatja a .NET Frameworkkel érkező fordító (`csc.exe`): nincs `$"..."`, `?.` és kifejezéstörzsű tag.

## Fájlok

- `src/App.cs` — indítás, egyetlen példány, téma és nyelv.
- `src/MainWindow.cs` — az ablak és az öt képernyő (Bányászat, Pool és csomópont, Eszközök, Napló, Beállítások), értesítési terület, túlmelegedés elleni védelem, automatikus nehézség.
- `src/Engine.cs` — XMRig-konfiguráció, `cn/0` hangolás, folyamat, HTTP API, Job Object.
- `src/Gpu.cs` — GPU-k a WMI-ből: gyártó, architektúra, valós VRAM-méret a rendszerleíró adatbázisból.
- `src/Net.cs` — `host:port` feldolgozása, stratum-próba, nehézség a targetből.
- `src/L.cs`, `src/lang/*.txt` — fordítások.
- `src/Theme.cs`, `src/Styles.xaml`, `src/Ui.cs`, `src/Chart.cs` — a dizájnrendszer és a grafikon.
- `get-engine.ps1` — a motor letöltése SHA-256-ellenőrzéssel.

## Licenc

A BCN Miner a [GNU LGPL v3.0](LICENSE) licenc alatt áll (amely kiegészíti a [GNU GPL v3.0](COPYING) licencet). Az XMRig és az xmrig-cuda GPL-3.0 licencű; nem részei ennek a tárolónak, és a `get-engine.ps1` a hivatalos kiadásaikból tölti le őket.
