# Windows 版 BCN Miner

[English](README.md) · [Українська](README.uk.md) · [Español](README.es.md) · [Português](README.pt.md) · [Türkçe](README.tr.md) · [Bahasa Indonesia](README.id.md) · [Tiếng Việt](README.vi.md) · [中文](README.zh.md) · [한국어](README.ko.md) · **日本語** · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [فارسی](README.fa.md) · [Български](README.bg.md) · [Magyar](README.hu.md) · [ไทย](README.th.md) · [اردو](README.ur.md) · [Italiano](README.it.md)

Bytecoin (BCN) 用のデスクトップマイナーです。CPU と、NVIDIA・AMD・Intel Arc のグラフィックスカードでマイニングします。ダークテーマとライトテーマがあり、インターフェースは 20 言語に対応しています。

これは Bytecoin コミュニティの独立したプロジェクトで、Bytecoin の創設者や bcndev とは関係ありません。

![マイニング画面](docs/screenshots/mining-dark.png)

## ダウンロードと起動

1. [bytecoin.community](https://bytecoin.community/#downloads) から `BCNMiner-<version>-win-portable.zip` をダウンロードし、好きな場所 (USB メモリでも可) に展開します。
2. `BCNMiner.exe` を起動し、**エンジンをダウンロード** を押します (デバイス画面、またはマイニング画面のバナー)。マイナーは GitHub から [XMRig](https://github.com/xmrig/xmrig) の公式リリースを取得して SHA-256 を検証し、NVIDIA カード用にドライバーに合った xmrig-cuda プラグインを追加します。コマンドラインでは `powershell -ExecutionPolicy Bypass -File .\get-engine.ps1` で同じことができます。

インストールは不要です。.NET Framework 4.8 は Windows 10 と 11 に含まれています。

Windows Defender はマイナーを「望ましくない可能性のあるソフトウェア」と判定することがあります。`xmrig.exe` が消えた場合は、`engine` フォルダーを Defender の除外に追加してください。

### ポータブルモード

リリースの zip には `data` フォルダーが入っています。これが `BCNMiner.exe` の隣にある間は、設定・ログ・調整キャッシュがそこに保存されるので、フォルダーごと別の PC に移せます。`data` を削除すると、設定は `%APPDATA%\BCN Miner` に保存されます。どちらのモードかは 設定 → このアプリについて に表示されます。

「Windows と一緒に起動」スイッチはレジストリ (`HKCU\...\Run`) に書き込みますが、オンにしたときだけです。

## 仕組み

- **インターフェース:** `BCNMiner.exe`、.NET Framework 4.8 上の WPF。
- **エンジン:** アルゴリズム `cn/0` の XMRig。`cn/0` は Bytecoin v3.5 (ブロック v4) が今も使うオリジナルの CryptoNight です。マイナーは XMRig を子プロセスとして起動し、設定を書き込み、ローカル HTTP API (`127.0.0.1` のみ、ランダムトークン) から統計を読み取ります。マイナーが終了またはクラッシュすると、エンジンも一緒に止まります。
- **プロトコル:** Monero 形式の stratum (`login` / `job` / `submit` / `keepalived`)。bytecoin-gui と [bcn-stratum](https://github.com/bytecoinBCN-community/bcn-stratum) ブリッジが使うものと同じです。nonce は blob の 39 バイト目にあり、Antminer X3 と XMRig の両方がそこを想定しています。

bytecoin-gui に内蔵されたマイナーは CPU 専用です。予備プール付きのプール一覧と「ログイン時の難易度指定」はそこから取り入れ、GPU マイニングは XMRig によるものです。

**XMRig の `cn/0` について。** XMRig の自動設定はすべてのバックエンドで `cn/0` を意図的に無効にするため、単純な設定では `incompatible/disabled algorithm "cn/0"` で失敗します。エイリアス `"cn/0": "cn"` も、設定を読む時点では `cn` プロファイルがまだ存在しないため効きません。そこでマイナーは初回起動時に一度だけ (最大 30 秒) 自動保存付きでエンジンを実行します。エンジンは `cn` プロファイルを自分で調整します。これは `cn/0` と同じ 2 MB のスクラッチパッドとカーネルを持ち、L3 のサイズと各 GPU のパラメーターを考慮します。マイナーはこのプロファイルを `cn/0` キーにコピーし、`probe.json` にキャッシュします。デバイス → 再確認 を押したとき、または GPU・ドライバー・エンジンのバージョンが変わったときに、調整がやり直されます。オフにした GPU はインデックスで除外されるだけです。

## グラフィックスカード

| メーカー | バックエンド | 世代 | 備考 |
| --- | --- | --- | --- |
| NVIDIA | CUDA (プラグイン `xmrig-cuda.dll`) | Pascal (GTX 10)、Turing (GTX 16、RTX 20)、Ampere (RTX 30)、Ada (RTX 40)、Blackwell (RTX 50)、プロ向け RTX、データセンター向け GPU | RTX 50 には CUDA 12.8 以降でビルドしたプラグインが必要です。マイナーはドライバーで動く最新のビルドを選びます (CUDA 12.9 はドライバー 527.41 以降が必要、古いドライバーには 11.8 か 10.2)。温度・消費電力・ファンは NVML から取得します。 |
| AMD | OpenCL | GCN 4 (RX 400/500)、Vega、RDNA 1–4 (RX 5000–9000)、Radeon Pro、Instinct | 温度と消費電力は ADL から取得します。 |
| Intel | OpenCL | Arc A (Alchemist)、Arc B (Battlemage) | 試験的対応。デバイス → OpenCL プラットフォーム → Intel を選んでください。 |
| 内蔵グラフィックス | — | Intel UHD/Iris、APU の Radeon | 使用しません。CPU とメモリや冷却を共有するためです。 |

XMRig が同時に扱える OpenCL プラットフォームは 1 つだけです。自動モードでは、単体の Radeon があれば AMD、なければ Intel Arc を選びます。カードごとにデバイス画面でオフにできます。スイッチは初回の実行後、エンジンがデバイス番号を報告すると表示されます。

いずれかの GPU が上限 (既定 80 °C) に達するとマイニングは一時停止し、カードが 8 °C 冷えると再開します。

![デバイス画面](docs/screenshots/devices-light.png)

## プールかソロか

- **プール:** メインプールと最大 2 つの予備プールの `host:port`、そして自分の公開 BCN アドレスを入力します。マイナーが鍵やシードを必要とすることはありません。新規インストールではコミュニティプール `pool.bytecoin.community:3333` (手数料 0%、PPLNS、<https://pool.bytecoin.community>) が設定されています。プールとノード 画面の「コミュニティプール」ボタンで、いつでもメインに戻せます。
- **自分のノードでソロ:** bytecoind v3.5 にはマイナー向けの stratum がないため、ノードの隣で [bcn-stratum](https://github.com/bytecoinBCN-community/bcn-stratum) ブリッジを動かす必要があります。報酬はブリッジに設定したアドレス (`BCN_WALLET_ADDRESS`) に送られ、ワーカー名はブリッジのログにだけ表示されます。ポート 3333 と 8081 は LAN の中に置いてください。

プールとノード → 接続テスト は `login` を 1 回だけ送り、ブロック高、アルゴリズム、シェア難易度を表示します。

**シェア難易度。** 自動モードでは、マイナーはパスワードに `d=N` を入れてブリッジに送り、約 30 秒に 1 シェアを目指します。起動後にハッシュレートを確認し、必要なら新しい難易度でエンジンを再起動します。ブリッジの最小値は 1000 です。

## 負荷プロファイル

| プロファイル | CPU | NVIDIA |
| --- | --- | --- |
| 省電力 | 最低の優先度 | bfactor 10、バッチ間の休止 |
| バランス | 通常以下の優先度 | bfactor 6 |
| 最大 | 通常の優先度、システムへの配慮なし | bfactor 2 |

CPU スレッドのスライダーは上限を決めます。CryptoNight は 1 スレッドあたり 2 MB の L3 を使い、キャッシュが足りなければエンジンが自分でスレッド数を減らします。

## 言語

Українська, English, Español, Português, Türkçe, Bahasa Indonesia, Tiếng Việt, 中文, 한국어, 日本語, Deutsch, Français, العربية, हिन्दी, فارسی, Български, Magyar, ไทย, اردو, Italiano, 한국어, 日本語, Deutsch, Français, العربية, हिन्दी, فارسی, Български, Magyar, ไทย, اردو, Italiano — 設定 → 外観 → 言語。インターフェースはすぐに切り替わり、マイニング・ログ・グラフはそのまま続きます。「システム」は Windows の表示言語に従い、該当がなければ英語になります。アラビア語、ペルシア語、ウルドゥー語は右から左に表示されます。

翻訳は `src/lang/<code>.txt` に `key = text` 形式の行で入っており (`{0}` はプレースホルダー、`\n` は改行)、ビルド時に埋め込まれます。足りないキーは英語になります。再ビルドせずに翻訳を直すには、`BCNMiner.exe` の隣の `lang` フォルダーに `<code>.txt` を置きます。その行が内蔵の翻訳を上書きします。手で書いたのはウクライナ語と英語だけで、ほかは機械翻訳です。ネイティブスピーカーによる校正を歓迎します。

## 期待できること

Bytecoin は Antminer X3 の ASIC (CryptoNight で約 220 kH/s) で採掘されています。最新の GPU でも `cn/0` では数 kH/s、CPU では数百 H/s です。ここでの GPU マイニングは、利益よりもネットワークの分散化を支えるものです。複数のカードを動かす前に、電気代と報酬を比べてください。

XMRig は時間の 1% を開発者手数料にあてます。公式ビルドではこれが最小値です。

## ビルド

必要なのは Windows 10/11 だけで、ビルドツールは不要です:
```
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
`dist\` に `BCNMiner.exe`、`get-engine.ps1`、README、LICENSE ができます。`.\build.ps1 -Release` は `release\BCNMiner-<version>-win-portable.zip` も作ります。

コードは C# 5 です。これは .NET Framework 付属のコンパイラー (`csc.exe`) が対応する言語バージョンで、`$"..."`、`?.`、式形式のメンバーは使えません。

## ファイル

- `src/App.cs` — 起動、単一インスタンス、テーマと言語。
- `src/MainWindow.cs` — ウィンドウと 5 つの画面 (マイニング、プールとノード、デバイス、ログ、設定)、通知領域、過熱保護、自動難易度。
- `src/Engine.cs` — XMRig の設定、`cn/0` の調整、プロセス、HTTP API、Job Object。
- `src/Gpu.cs` — WMI からの GPU 情報: メーカー、アーキテクチャ、レジストリから取得した実際の VRAM 容量。
- `src/Net.cs` — `host:port` の解析、stratum テスト、ターゲットからの難易度。
- `src/L.cs`、`src/lang/*.txt` — 翻訳。
- `src/Theme.cs`、`src/Styles.xaml`、`src/Ui.cs`、`src/Chart.cs` — デザインシステムとグラフ。
- `get-engine.ps1` — SHA-256 検証付きのエンジンのダウンロード。

## ライセンス

BCN Miner のライセンスは [GNU LGPL v3.0](LICENSE) ([GNU GPL v3.0](COPYING) を補うもの) です。XMRig と xmrig-cuda は GPL-3.0 です。これらはこのリポジトリには含まれず、`get-engine.ps1` が公式リリースからダウンロードします。
