# China State APT Campaign Snapshot — 2026-12-14 UTC

## 수집 상태
- 페치 성공: [GTIG 블로그 목록 페이지](https://cloud.google.com/blog/topics/threat-intelligence)(신규 게시물 확인용, 금일); [Microsoft Security Blog 목록 페이지](https://www.microsoft.com/en-us/security/blog/)(신규 게시물 확인용, 금일); [Microsoft — Critical ASP.NET and IIS vulnerabilities: Exploitation, mitigation, and Microsoft Defender guidance](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/)(2026-12-11 신규 게시물, 금일 확인 — CVE-2026-142748(NemesIIS)·CVE-2026-105519·ARTEX 다루나 China/PRC/Typhoon 등 귀속·명칭 전혀 없이 "threat actors"로만 일반화, 반영 제외)
- 페치 차단(ENOTFOUND): unit42.paloaltonetworks.com(신규 시도, Volt Typhoon 태그 페이지 — 세션 네트워크 허용 목록 밖으로 확인, 반영 보류)
- 검증된 IOC: 신규 0개(누적 도메인 35·IP 60) / 미검증 IOC: 신규 0개(누적 도메인 0·IP 0) / 신규 CVE: 0건(누적 30건, 검증 14/미검증 16)

6개 정기 WebSearch 쿼리(IOC, Typhoon 계열, APT31/40/41, Mustang Panda/i-Soon/Chengdu 404, CISA PRC 권고, PLA 사이버공간부대)를 수행했습니다. 검색 결과는 전부 60일 창 밖의 과거 자료(Salt Typhoon/Azerbaijan 2025-12~2026-02, Mustang Panda PlugX Diplomacy 2025-12~2026-01, CISA AA26-281A 2026-10-08, JCSA-20260826-01 2026-08-26, Unit42 CL-STA-1087 2025-11~12, GTIG UNC6508/UNC2814 2026-02~06, Trend Micro H1 2026 APT Report 등)이거나 기존에 이미 반영된 캠페인(PLUME CASTLE, Storm-0940/ARTEX, ARMORY CASTLE, LEAKY CASTLE/CAIRN, UAT-11473/KeyDrift/Silent Train, VAPOR PANDA, CopperDragon/Sparrow 생태계)의 재보도였습니다. 신규 China-nexus 캠페인은 확인되지 않았습니다.

GTIG·Microsoft 블로그 목록을 재확인해 전일(2026-12-13) 확인 이후 신규/미검토 게시물을 확인했습니다. GTIG 목록에는 2026-12-10 PLUME CASTLE 게시물 이후 신규 게시물이 없었습니다(목록 11건, 변동 없음 — AI Threat Tracker, PLUME CASTLE, ARMORY CASTLE×2, COLD RELIC, LLMJacking, XCPE Botnet, ARTEX and Friends, Ephemeral Supply Chain Tampering, Vulnerability Discovery AI Era, NetScaler 방어). Microsoft 목록에서 신규 게시물 1건 확인 — "Critical ASP.NET and IIS vulnerabilities"(2026-12-11, 전일 실행에서 미확인·미검토 상태였던 게시물). 본문을 직접 확인한 결과 CVE-2026-142748(NemesIIS)·CVE-2026-105519·ARTEX를 다루지만 "threat actors"/"operators"로만 서술하고 China/PRC/Typhoon 등 어떤 국가 귀속·명칭도 명시하지 않아 반영 제외(귀속 규율 적용). 같은 날짜 Microsoft 게시물 "ShadowWraith & FrostyMorph: Reverse engineering Secret Blizzard's .NET arsenal"은 Russian state actor로 명시되어 중국 귀속 대상 아님, 반영 대상에서 제외.

신규 벤더 도메인 리치버빌리티 프로브 1건(unit42.paloaltonetworks.com) 수행 — ENOTFOUND로 세션 네트워크 허용 목록 밖임을 확인(신규 차단 아닌, 애초에 미허용 도메인으로 판명). 다음 실행에서 재시도하지 않음.

## 최근 캠페인 (최근 60일, 2026-10-15~)

### PLUME CASTLE(구 UNC6851) — NetScaler·SharePoint 제로데이 경유 FLASHHILL 부트킷 + COLDSTART 메모리상주 프레임워크 🔥
- 귀속: 귀속 미확인 — 원문 인용: "a suspected People's Republic of China (PRC)-nexus cyber espionage cluster PLUME CASTLE (formerly tracked as UNC6851)" (GTIG, 검증). PLA/MSS 명시 없음. Microsoft가 추적하는 Storm-2562와 활동 중첩(원문 명시).
- 대상: 통신(telecommunications), 항공우주(aerospace), 기타 조직. 북미(North America) 및 유럽(Europe), 구체 국가명 미기재
- 초기 침투: NetScaler 어플라이언스 — "suspected NetScaler vulnerability"(CVE 미명시) 및 미특정 n-day 경유. SharePoint 서버 — 초기 "suspected vulnerability" 이후 제로데이 인증우회 CVE-2026-56164(`/_layouts/15/addgallery.aspx` + `ToolPane.aspx` Edit Mode 악용, Microsoft 2026-07 패치 이전 익스플로잇, 2026-05 관측)
- 주요 도구/멀웨어: FLASHHILL(부트킷), SMOKEHILL(트로이목마화된 bsdtar 3.4.2), WINDHILL(Apache 모듈 백도어), REGEORG.NEO, PEATWIRE·FLOATWIRE·PHASEWIRE(웹셸), COLDSTART(메모리상주 프레임워크, 다수 모듈)
- 관측 시점: 캠페인 2025-07~2026-07, SharePoint 제로데이 익스플로잇 2026-05, 공개 2026-12-10(GTIG)
- 출처: [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework) — 2026-12-10 — fetched(이전 실행)

### Storm-0940(UNC7228) — ARTEX AI 에이전트 기반 ConnectWise 공급망 침해, M365 테넌트 대량 표적화
- 귀속: 귀속 미확인 — 원문 인용: "China-state aligned actor"(Microsoft, 검증) / "PRC-nexus actor STORM-0940"(GTIG 인용, 검증). PLA/MSS 명시 없음.
- 대상: 항공우주·국방, 자동차, 화학, 에너지, 금융서비스, 정부, 법률, 제조, 미디어, 군, 반도체, 소프트웨어, 기술, 싱크탱크·비영리단체 등 전 세계 수백 개 조직. ConnectWise Cloud Backup 멀티테넌트 앱 통해 2,250개 이상 M365 테넌트 대상화.
- 초기 침투: ConnectWise Cloud Backup 멀티테넌트 앱 공급망 침해 → 신뢰된 OAuth 앱 경유. 2026-10-10~14 패스워드 스프레이. CVE 명시 없음
- 주요 도구/멀웨어: ARTEX(오픈소스 멀티에이전트 LLM 펜테스트 프레임워크, Go+Next.js), 웹셸 `cl1217.jsp` 등
- 관측 시점: 최소 2026-08말부터, 2026-10-21 Microsoft 공개
- 출처: [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/) — 2026-10-21 — fetched(이전 실행); [GTIG/Mandiant](https://cloud.google.com/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks) — 2026-10-30 — fetched(이전 실행)

### ARMORY CASTLE(구 UNC5221) — VMware vCenter 제로데이(CVE-2026-123890) 추가 익스플로잇
- 귀속: 귀속 미확인 — 원문 인용: "ARMORY CASTLE, a suspected PRC-nexus espionage threat actor (formerly tracked as UNC5221)" (GTIG, 검증). PLA/MSS 명시 없음.
- 대상: 불명 — 원문은 "a high-priority environment"로만 서술
- 초기 침투: BeyondTrust Remote Support 제로데이 CVE-2026-102764(2026-10-15 공개) → 내부 Linux 어플라이언스 측면이동 → VMware vCenter 제로데이 CVE-2026-123890 추가 익스플로잇
- 주요 도구/멀웨어: SLIMSAVAGE, CAGEMATCH, BEARBONES, BONESAW, SAWSNAKE, LAZYBONES, vmfs_browser.py
- 관측 시점: BONESAW 실행 2026년 9월 초, CVE-2026-123890 공개 2026-11-19
- 출처: [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/armory-castle-exploits-vsphere) — 2026-11-19 — fetched(이전 실행)

### LEAKY CASTLE(PRC 계약업체) 및 CAIRN·PentAGI 프레임워크 — AI/LLM 기반 사이버첩보 활동
- 귀속: 귀속 미확인 — 원문 인용: "a PRC contractor"(LEAKY CASTLE, GTIG, 검증) / "PRC-nexus cyber espionage actors used LLM tools and models..."(GTIG, 검증). PLA/MSS 명시 없음.
- 대상: LEAKY CASTLE — 특정 산업·국가 미기재. CAIRN 기반 활동 — 미국 항공우주 섹터. PentAGI 기반 활동 — 아시아 전역
- 초기 침투: 불명
- 주요 도구/멀웨어: CAIRN, LEAKY CASTLE, PentAGI
- 관측 시점: 2026 Q3, 공개 2026-11-16
- 출처: [GTIG AI Threat Tracker](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold) — 2026-11-16 — fetched(이전 실행)

### CopperDragon(추정 공급자) / SilentDelivery·OceanGate·DarkWire — Sparrow 생태계 기반 3개 클러스터 공급망 추정 ⚠️ (미검증)
- 귀속: 귀속 미확인 — 검색 결과 종합: "China-nexus intrusion clusters"(재보도, 원문 미확보). PLA/MSS 언급 없음.
- 대상: 통신사, 정부기관, 군, 연구기관, critical infrastructure 등 21개국
- 초기 침투: 불명
- 주요 도구/멀웨어: SquadC, AnnobinDoor, SparrowShell
- 관측 시점: 1년여 조사, 공개 2026-11-10경(Check Point)
- 출처: 검색 결과만 확인 — Check Point Research(미확보), 재보도(다수)

### VAPOR PANDA — ARTEX/DeepSeek AI 에이전트 기반 글로벌 동시다발 침투 캠페인 ⚠️ (미검증)
- 귀속: 귀속 미확인 — "China-based targeted intrusion adversary"(CrowdStrike, 재보도 종합, 원문 미검증), 구 VexatiousTemper
- 대상: 정부부처, 통신사(미국·벨기에·필리핀), 제약·반도체·국방·원자력·금융 등 14개국 200개 이상 조직
- 초기 침투: 불명
- 주요 도구/멀웨어: ARTEX, BLOODALCHEMY 백도어
- 관측 시점: 캠페인 2026-10-17~10-28, 공개 2026-10-29~30
- 출처: 검색 결과만 확인 — CrowdStrike(차단), 재보도(다수)

### UAT-11473(KeyDrift) — Cisco SD-WAN 제로데이, Volt Typhoon "Silent Train" 인프라 중첩 ⚠️ (미검증)
- 귀속: 귀속 미확인 — "infrastructure overlaps considerably with Volt Typhoon's 'Silent Train'"(재보도 종합). PLA/MSS 언급 없음.
- 대상: 우주·위성 서비스, 국방·항공우주 기술, 정책 연구기관
- 초기 침투: CVE-2026-20127(Cisco Catalyst SD-WAN Controller, 인증 우회, CVSS 10.0)
- 주요 도구/멀웨어: KeyDrift 프레임워크 — PolyFlame, LittleFilch
- 관측 시점: 활동 "historical", 공개 2026-10-28(Cisco Talos)
- 출처: 검색 결과만 확인 — Cisco Talos(차단), Lumen(차단), 재보도(일부 차단). 금일 Nextgov 재보도(2026-10, Silent Train 3년 캠페인 — 정부·통신·국방·위성·대학·중요인프라 대상 서술)도 검색 스니펫으로만 확인, 원문 미확보로 미검증 유지

## 그룹 별칭 매핑
전체 누적 그룹 목록(마지막 관측일 포함)은 [`groups.md`](../groups.md) 참조. 금일 신규 그룹 없음.

## 악용 CVE (패치 우선순위)
금일 신규 CVE 없음. 전체 누적 목록은 [`exploited-cves.txt`](../exploited-cves.txt) 참조(30건, 검증 14 / 미검증 16).

## C2 도메인 (35, 누적)
신규 없음. 전체 목록은 [`blocklists/domains.txt`](../blocklists/domains.txt) 참조.

## C2 IP (60, 누적)
신규 없음. 전체 목록은 [`blocklists/ips.txt`](../blocklists/ips.txt) 참조.

## 파일 해시 (61, 누적)
신규 없음. 기존 61건은 이전 스냅샷 참조.

## 호스트 IOC · LOTL 아티팩트
신규 없음. 기존 항목은 [`snapshots/2026-09-07.md`](2026-09-07.md), [`snapshots/2026-10-16.md`](2026-10-16.md), [`snapshots/2026-11-03.md`](2026-11-03.md), [`snapshots/2026-11-21.md`](2026-11-21.md), [`snapshots/2026-12-11.md`](2026-12-11.md) 참조.

## 이번 실행 변경사항
- 신규 캠페인: 없음
- 신규 IOC: 없음
- 신규 CVE: 없음
- 제거: 없음(모든 기존 IOC·CVE·그룹은 cumulative 파일에 보존)
- 승격(미검증→검증): 없음
- 귀속 변경: 없음
- 60일 창 변동: 창이 2026-10-14~에서 2026-10-15~로 1일 이동. 현재 반영된 7건 캠페인 모두 2026-10-21 이후 공개·관측이므로 창 내 유지, 제외되는 캠페인 없음
- 7일 창(🔥) 변동: 7일 창이 2026-12-07~2026-12-14로 이동. PLUME CASTLE(GTIG, 2026-12-10 공개)이 창 내 유지 — 🔥 유지
- 비고: GTIG 블로그 목록은 전일 대비 신규 게시물 없음(11건, 변동 없음). Microsoft 블로그 목록에서 신규 게시물 1건 확인 — "Critical ASP.NET and IIS vulnerabilities"(2026-12-11, 본문 확인 결과 China/PRC/Typhoon 등 귀속·명칭 전혀 없이 "threat actors"로만 서술되어 반영 제외). 같은 날짜 게시물 "ShadowWraith & FrostyMorph"은 Russian state actor(Secret Blizzard)로 명시되어 중국 귀속 대상 아님. 신규 벤더 도메인 리치버빌리티 프로브 1건(unit42.paloaltonetworks.com)은 세션 네트워크 허용 목록 밖(ENOTFOUND)으로 확인, 재시도 보류. 6개 정기 WebSearch 쿼리 모두 60일 창 밖 과거 자료 또는 기존 반영 캠페인의 재보도만 확인. WebSearch 8건(정기 6건 + 블로그 목록 탐색 2건) 수행, WebFetch 4건(성공 3 — GTIG 블로그 목록, Microsoft 블로그 목록, Microsoft ASP.NET/IIS 게시물 본문 / 실패 1 — unit42.paloaltonetworks.com, ENOTFOUND) 수행.

## 차단 운영 포맷 (복붙용)

### Domain blocklist (un-defanged, one per line)
```
1cv2f3d5s6a9w.ddnsfree.com
admina.freeddns.org
afsaces.accesscam.org
akapush.us.to
applebox.camdvr.org
bggs.giize.com
camcampkes.ddnsfree.com
clients.brendns.workers.dev
closed.theworkpc.com
corp.tripswithengine.com
cpanel.netbar.org
evilginx2.loseyourip.com
googles.accesscam.org
googles.ddnsfree.com
jarzoda.net
jsdelivrs.com
mediareleaseupdates.com
oast.fun
opra1.oprawh.workers.dev
pan.xj.hk
roller.johallow.workers.dev
taiwantradoshows.com
tradostw.com
trcloudflare.com
vmtools.camdvr.org
vmtools.loseyourip.com
wispy.geneva.workers.dev
www.availableextens.com
www.brighyt.com
www.cundis.com
www.decathlonm.com
www.gerikinage.com
www.growhth.com
www.p9-car.com
www.twisinbeth.com
```

### IP blocklist (un-defanged, one per line)
```
101.100.182.122
103.13.28.40
103.147.251.5
103.190.38.3
103.27.110.83
103.73.66.37
103.79.120.72
104.175.8.179
104.190.218.248
104.195.140.74
104.33.27.217
104.34.182.166
108.204.95.81
116.88.34.184
118.174.128.34
118.174.128.36
118.174.128.38
118.189.188.122
129.126.109.50
130.94.6.228
134.215.20.85
136.25.55.216
136.30.3.71
141.134.17.224
142.196.99.19
144.172.64.128
144.172.64.60
144.172.64.99
149.75.160.10
158.140.135.244
162.221.31.13
166.88.2.90
176.9.89.66
185.71.15.109
187.15.88.186
187.15.89.186
187.15.90.217
193.149.129.191
195.123.211.70
2.249.119.198
202.59.10.122
204.57.248.246
206.188.196.199
220.121.128.41
222.108.77.44
223.25.78.136
23.169.65.49
24.113.137.50
38.180.205.14
38.54.112.184
38.60.171.242
38.60.194.21
45.77.39.28
50.246.30.1
61.216.56.127
76.132.44.17
8.218.240.85
8.222.225.8
81.45.89.43
98.142.138.21
```

## 출처
- [GTIG 블로그 목록](https://cloud.google.com/blog/topics/threat-intelligence) — Google GTIG/Mandiant — 상시 갱신 — fetched(금일, 목록 확인용 — 신규 게시물 없음)
- [Microsoft Security Blog 목록](https://www.microsoft.com/en-us/security/blog/) — Microsoft — 상시 갱신 — fetched(금일, 목록 확인용 — 신규 게시물 2건 확인, 모두 China 무관으로 확인)
- [Microsoft — Critical ASP.NET and IIS vulnerabilities: Exploitation, mitigation, and Microsoft Defender guidance](https://www.microsoft.com/en-us/security/blog/2026/12/11/critical-asp-net-iis-vulnerabilities-exploitation-mitigation-microsoft-defender-guidance/) — Microsoft — 2026-12-11 — fetched(금일, China 귀속 없음 확인)
- [GTIG — From Edge Appliances to Fileless Windows Residency: PLUME CASTLE](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework) — Google GTIG — 2026-12-10 — fetched(이전 실행)
- [Microsoft — Storm-0940 uses ARTEX agentic AI, ConnectWise supply chain compromise](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/) — Microsoft — 2026-10-21 — fetched(이전 실행)
- [GTIG/Mandiant — ARTEX and Friends: Enter Agentic Offensive Frameworks](https://cloud.google.com/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks) — Google GTIG/Mandiant — 2026-10-30 — fetched(이전 실행)
- [GTIG — ARMORY CASTLE Exploits vSphere](https://cloud.google.com/blog/topics/threat-intelligence/armory-castle-exploits-vsphere) — Google GTIG — 2026-11-19 — fetched(이전 실행)
- [GTIG AI Threat Tracker — Agentic Threat Activity Crosses a Significant Threshold](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold) — Google GTIG — 2026-11-16 — fetched(이전 실행)
