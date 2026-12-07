# Windows용 BCN Miner

[English](README.md) · [Українська](README.uk.md) · [Español](README.es.md) · [Português](README.pt.md) · [Türkçe](README.tr.md) · [Bahasa Indonesia](README.id.md) · [Tiếng Việt](README.vi.md) · [中文](README.zh.md) · **한국어** · [日本語](README.ja.md) · [Deutsch](README.de.md) · [Français](README.fr.md) · [العربية](README.ar.md) · [हिन्दी](README.hi.md) · [فارسی](README.fa.md) · [Български](README.bg.md) · [Magyar](README.hu.md) · [ไทย](README.th.md) · [اردو](README.ur.md) · [Italiano](README.it.md)

Bytecoin(BCN)용 데스크톱 채굴기로, CPU와 NVIDIA, AMD, Intel Arc 그래픽 카드에서 채굴합니다. 어두운 테마와 밝은 테마가 있고 인터페이스는 20개 언어를 지원합니다.

Bytecoin 커뮤니티의 독립 프로젝트이며 Bytecoin 창립자나 bcndev와 관련이 없습니다.

![채굴 화면](docs/screenshots/mining-dark.png)

## 다운로드와 실행

1. [bytecoin.community](https://bytecoin.community/#downloads)에서 `BCNMiner-<version>-win-portable.zip`을 내려받아 원하는 곳(USB 메모리 포함)에 압축을 풉니다.
2. `BCNMiner.exe`를 실행하고 **엔진 다운로드**를 누릅니다(장치 화면 또는 채굴 화면의 배너). 채굴기는 GitHub에서 [XMRig](https://github.com/xmrig/xmrig) 공식 릴리스를 받아 SHA-256을 확인하고, NVIDIA 카드에는 드라이버에 맞게 빌드된 xmrig-cuda 플러그인을 추가합니다. 명령줄에서는 `powershell -ExecutionPolicy Bypass -File .\get-engine.ps1`로 같은 작업을 할 수 있습니다.

설치할 것은 없습니다. .NET Framework 4.8은 Windows 10과 11에 포함되어 있습니다.

Windows Defender는 채굴기를 “잠재적으로 원치 않는 소프트웨어”로 표시하는 경우가 많습니다. `xmrig.exe`가 사라지면 `engine` 폴더를 Defender 예외에 직접 추가하세요.

### 휴대용 모드

릴리스 zip에는 `data` 폴더가 들어 있습니다. 이 폴더가 `BCNMiner.exe` 옆에 있는 동안 설정, 로그, 조정 캐시가 그곳에 저장되므로 폴더째 다른 PC로 옮길 수 있습니다. `data`를 지우면 설정은 `%APPDATA%\BCN Miner`에 저장됩니다. 어떤 모드인지는 설정 → 정보에 표시됩니다.

“Windows와 함께 시작” 스위치는 레지스트리(`HKCU\...\Run`)에 기록하며, 켰을 때만 기록합니다.

## 동작 방식

- **인터페이스:** `BCNMiner.exe`, .NET Framework 4.8 위의 WPF.
- **엔진:** `cn/0` 알고리즘의 XMRig. `cn/0`은 Bytecoin v3.5(블록 v4)가 아직 쓰는 원래의 CryptoNight입니다. 채굴기는 XMRig를 자식 프로세스로 실행하고 설정을 쓰며 로컬 HTTP API(`127.0.0.1` 전용, 무작위 토큰)에서 통계를 읽습니다. 채굴기가 닫히거나 충돌하면 엔진도 함께 멈춥니다.
- **프로토콜:** Monero 방식 stratum(`login` / `job` / `submit` / `keepalived`). bytecoin-gui와 [bcn-stratum](https://github.com/bytecoinBCN-community/bcn-stratum) 브리지가 쓰는 것과 같습니다. nonce는 blob의 39번째 바이트에 있으며 Antminer X3와 XMRig 모두 그 위치를 기대합니다.

bytecoin-gui에 내장된 채굴기는 CPU 전용입니다. 예비 풀이 있는 풀 목록과 “로그인 시 난이도 지정”은 그쪽에서 가져왔고, GPU 채굴은 XMRig 덕분입니다.

**XMRig의 `cn/0`에 대해.** XMRig 자동 설정은 모든 백엔드에서 `cn/0`을 일부러 끄기 때문에, 단순한 설정은 `incompatible/disabled algorithm "cn/0"` 오류로 실패합니다. 설정을 읽는 시점에는 `cn` 프로필이 아직 없으므로 별칭 `"cn/0": "cn"`도 도움이 되지 않습니다. 그래서 채굴기는 처음 시작할 때 자동 저장을 켜고 엔진을 한 번(최대 30초) 실행합니다. 엔진은 `cn` 프로필을 스스로 조정합니다. 이 프로필은 `cn/0`과 같은 2 MB 스크래치패드와 커널을 쓰며 L3 크기와 각 GPU의 매개변수를 반영합니다. 채굴기는 이 프로필을 `cn/0` 키로 복사해 `probe.json`에 캐시합니다. 장치 → 다시 확인을 누르거나 GPU, 드라이버, 엔진 버전이 바뀌면 조정을 다시 합니다. 끈 GPU는 인덱스로 걸러질 뿐입니다.

## 그래픽 카드

| 제조사 | 백엔드 | 세대 | 참고 |
| --- | --- | --- | --- |
| NVIDIA | CUDA(플러그인 `xmrig-cuda.dll`) | Pascal(GTX 10), Turing(GTX 16, RTX 20), Ampere(RTX 30), Ada(RTX 40), Blackwell(RTX 50), 전문가용 RTX 및 데이터센터 GPU | RTX 50에는 CUDA 12.8 이상으로 빌드한 플러그인이 필요합니다. 채굴기는 드라이버가 실행할 수 있는 가장 새 빌드를 고릅니다(CUDA 12.9는 드라이버 527.41 이상 필요, 더 오래된 드라이버는 11.8이나 10.2). 온도, 전력, 팬 정보는 NVML에서 가져옵니다. |
| AMD | OpenCL | GCN 4(RX 400/500), Vega, RDNA 1–4(RX 5000–9000), Radeon Pro, Instinct | 온도와 전력은 ADL에서 가져옵니다. |
| Intel | OpenCL | Arc A(Alchemist), Arc B(Battlemage) | 실험적. 장치 → OpenCL 플랫폼 → Intel을 고르세요. |
| 내장 그래픽 | — | Intel UHD/Iris, APU의 Radeon | 사용하지 않음: CPU와 메모리와 냉각을 공유합니다. |

XMRig는 한 번에 OpenCL 플랫폼 하나만 지원합니다. 자동 모드에서는 외장 Radeon이 있으면 AMD를, 없으면 Intel Arc를 고릅니다. 카드별로 장치 화면에서 끌 수 있으며, 스위치는 첫 실행 후 엔진이 장치 번호를 알려 주면 나타납니다.

어떤 GPU든 한도(기본 80 °C)에 도달하면 채굴이 일시 중지되고, 카드가 8 °C 식으면 다시 시작합니다.

![장치 화면](docs/screenshots/devices-light.png)

## 풀 또는 솔로

- **풀:** 기본 풀과 최대 두 개 예비 풀의 `host:port`, 그리고 공개 BCN 주소를 입력합니다. 채굴기는 키나 시드가 절대 필요하지 않습니다. 새로 설치하면 커뮤니티 풀 `pool.bytecoin.community:3333`(수수료 0%, PPLNS, <https://pool.bytecoin.community>)으로 시작하며, 풀 및 노드 화면의 “커뮤니티 풀” 버튼으로 언제든 기본 풀로 되돌릴 수 있습니다.
- **내 노드에서 솔로:** bytecoind v3.5에는 채굴기용 stratum이 없어서 노드 옆에서 [bcn-stratum](https://github.com/bytecoinBCN-community/bcn-stratum) 브리지를 실행해야 합니다. 보상은 브리지에 설정한 주소(`BCN_WALLET_ADDRESS`)로 가며, 워커 이름은 브리지 로그에만 나타납니다. 포트 3333과 8081은 LAN 안에 두세요.

풀 및 노드 → 연결 테스트는 `login`을 한 번 보내고 블록 높이, 알고리즘, 셰어 난이도를 보여 줍니다.

**셰어 난이도.** 자동 모드에서 채굴기는 비밀번호에 `d=N`을 넣어 브리지에 보내며, 약 30초마다 셰어 하나를 목표로 합니다. 시작 후 해시레이트를 확인하고 필요하면 새 난이도로 엔진을 다시 시작합니다. 브리지의 최솟값은 1000입니다.

## 부하 프로필

| 프로필 | CPU | NVIDIA |
| --- | --- | --- |
| 절전 | 가장 낮은 우선순위 | bfactor 10, 배치 사이 휴식 |
| 균형 | 보통 이하 우선순위 | bfactor 6 |
| 최대 | 보통 우선순위, 시스템 배려 없음 | bfactor 2 |

CPU 스레드 슬라이더는 상한을 정합니다. CryptoNight는 스레드당 2 MB의 L3가 필요하며, 캐시가 부족하면 엔진이 알아서 스레드 수를 줄입니다.

## 언어

Українська, English, Español, Português, Türkçe, Bahasa Indonesia, Tiếng Việt, 中文, 한국어, 日本語, Deutsch, Français, العربية, हिन्दी, فارسی, Български, Magyar, ไทย, اردو, Italiano, 한국어, 日本語, Deutsch, Français, العربية, हिन्दी, فارسی, Български, Magyar, ไทย, اردو, Italiano — 설정 → 모양 → 언어. 인터페이스는 즉시 바뀌고 채굴, 로그, 그래프는 계속 동작합니다. “시스템”은 Windows 표시 언어를 따르며, 해당 언어가 없으면 영어를 씁니다. 아랍어, 페르시아어, 우르두어는 오른쪽에서 왼쪽으로 표시됩니다.

번역은 `src/lang/<code>.txt`에 `key = text` 형식의 줄로 들어 있고(`{0}`은 자리 표시자, `\n`은 줄 바꿈) 빌드할 때 포함됩니다. 없는 키는 영어로 대체됩니다. 다시 빌드하지 않고 번역을 고치려면 `BCNMiner.exe` 옆의 `lang` 폴더에 `<code>.txt`를 두세요. 그 줄이 내장 번역을 덮어씁니다. 직접 쓴 것은 우크라이나어와 영어뿐이고 나머지는 기계 번역이므로, 원어민의 검토를 환영합니다.

## 기대할 수 있는 것

Bytecoin은 Antminer X3 ASIC(CryptoNight에서 약 220 kH/s)로 채굴됩니다. 최신 GPU도 `cn/0`에서는 몇 kH/s, CPU는 수백 H/s 수준입니다. 여기서 GPU 채굴은 수익보다는 네트워크 탈중앙화를 돕는 의미가 큽니다. 여러 카드를 돌리기 전에 전기 요금과 보상을 비교해 보세요.

XMRig는 시간의 1%를 개발자 수수료로 씁니다. 공식 빌드에서는 이것이 최솟값입니다.

## 빌드

Windows 10/11만 있으면 되고 빌드 도구는 필요 없습니다:
```
powershell -ExecutionPolicy Bypass -File .\build.ps1
```
`dist\`에 `BCNMiner.exe`, `get-engine.ps1`, README, LICENSE가 생깁니다. `.\build.ps1 -Release`는 `release\BCNMiner-<version>-win-portable.zip`도 만듭니다.

코드는 C# 5입니다. .NET Framework에 포함된 컴파일러(`csc.exe`)가 지원하는 언어 버전이므로 `$"..."`, `?.`, 식 본문 멤버를 쓰지 않습니다.

## 파일

- `src/App.cs` — 시작, 단일 인스턴스, 테마와 언어.
- `src/MainWindow.cs` — 창과 다섯 화면(채굴, 풀 및 노드, 장치, 로그, 설정), 알림 영역, 과열 보호, 자동 난이도.
- `src/Engine.cs` — XMRig 설정, `cn/0` 조정, 프로세스, HTTP API, Job Object.
- `src/Gpu.cs` — WMI의 GPU 정보: 제조사, 아키텍처, 레지스트리에서 읽은 실제 VRAM 크기.
- `src/Net.cs` — `host:port` 해석, stratum 테스트, target에서 난이도 계산.
- `src/L.cs`, `src/lang/*.txt` — 번역.
- `src/Theme.cs`, `src/Styles.xaml`, `src/Ui.cs`, `src/Chart.cs` — 디자인 시스템과 그래프.
- `get-engine.ps1` — SHA-256 확인을 거치는 엔진 다운로드.

## 라이선스

BCN Miner는 [GNU LGPL v3.0](LICENSE)([GNU GPL v3.0](COPYING)을 보완하는 라이선스)을 따릅니다. XMRig와 xmrig-cuda는 GPL-3.0이며, 이 저장소에 포함되지 않고 `get-engine.ps1`이 공식 릴리스에서 내려받습니다.
