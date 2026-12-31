# China State APT Campaign Snapshot — 2026-12-31 UTC

## 수집 상태
- 페치 성공: [GTIG 블로그 목록](https://cloud.google.com/blog/topics/threat-intelligence)(신규 게시물 확인용 — 11건, 전일 대비 변동 없음); [Microsoft Security Blog 목록](https://www.microsoft.com/en-us/security/blog/)(신규 게시물 확인용 — 신규 게시물 1건 확인, 본문 신규 페치); [Microsoft — Turning threat intelligence into action: Strengthening defenses against emerging AI-powered attacks](https://www.microsoft.com/en-us/security/blog/2026/12/30/turning-threat-intelligence-into-action-strengthening-defenses-against-emerging-ai-powered-attacks/)(2026-12-30 공개, 신규 페치 — Storm-3429/Ivanti ITSM 자격증명 탈취·Microsoft Graph 정찰 활동 서술, CVE-2026-143945(Node.js JSON 파싱 결함) 언급되나 China/PRC/PLA/MSS 등 국가 귀속 표현 전혀 없음, IOC 미게시로 미채택)
- 페치 차단(ENOTFOUND, 세션 네트워크 허용 목록 밖): intel471.com(APT41/APT31 1차 출처 확인 시도, 신규 프로브), www.nextgov.com(Volt Typhoon "Silent Train" 봇넷 재건 원문 확인 시도)
- 검증된 IOC: 신규 0개(누적 도메인 35·IP 60) / 미검증 IOC: 신규 0개(누적 도메인 0·IP 0) / 신규 CVE: 0건(누적 30건, 검증 14/미검증 16)

6개 정기 WebSearch 쿼리(IOC, Typhoon 계열, APT31/40/41, Mustang Panda/i-Soon/Chengdu 404, CISA PRC 권고, PLA 사이버공간부대) 및 GTIG(`site:cloud.google.com`)·Microsoft(`site:microsoft.com`) 사이트 한정 검색을 수행했습니다. GTIG 블로그 목록은 2026-12-10 PLUME CASTLE 게시물 이후 신규 게시물 없음(11건, 변동 없음). Microsoft 블로그 목록에서 신규 게시물 1건("Turning threat intelligence into action...", 2026-12-30)을 확인해 본문을 신규로 페치했으나, Storm-3429의 활동(Ivanti ITSM 통합 자격증명 탈취 경유 Microsoft Graph/Entra ID 정찰)을 다룰 뿐 "the actor we track as Storm-3429"로만 서술하고 국가·귀속 표현이 전혀 없어 미채택(이 캠페인은 2026-12-22 최초 게시물 당시에도 공격 인프라 IP가 "all geolocating to Hong Kong"으로만 서술되고 국가 귀속이 없어 기존에 미채택 확정된 바 있음 — IP 지리위치만으로 귀속 추정 금지 원칙 유지).

검토한 다른 후보는 모두 기존에 이미 반영되었거나 반복적으로 미채택 처리된 항목과 동일했습니다: Volt Typhoon "Silent Train" 봇넷 재건(Nextgov/SecurityScorecard/CSO Online/Help Net Security/Washington Times/Deepstrike 재인용, 원문 미확보 — 금일 nextgov.com 신규 프로브도 ENOTFOUND), Salt Typhoon 주방위군 네트워크 침투(SC World, 원문 미확보) 및 아제르바이잔 에너지기업 캠페인(Bitdefender, 60일 창 밖), UAT-11473/Cisco Talos "Silent Train" 오버랩(60일 창 밖), AA26-281A/JCSA-20260826-01 공동권고(기존 Integrity Technology Group 행에 이미 반영, cyber.gov.au·ic3.gov 원문 미확보), APT40/NSA 공동 페이퍼·APT41/Earth Longzhi·ShadowPad 관련 재보도(intel471.com·unit42.paloaltonetworks.com 등 1차 출처 미확보, 금일 intel471.com 신규 프로브도 ENOTFOUND), Mustang Panda 인도 정부·수력발전 섹터(60일 창 밖). 신규 1차 출처나 신규 캠페인은 식별되지 않았습니다.

## 최근 캠페인 (최근 60일, 2026-11-01~)

### PLUME CASTLE(구 UNC6851) — NetScaler·SharePoint 제로데이 경유 FLASHHILL 부트킷 + COLDSTART 메모리상주 프레임워크
- 귀속: 귀속 미확인 — 원문 인용: "a suspected People's Republic of China (PRC)-nexus cyber espionage cluster PLUME CASTLE (formerly tracked as UNC6851)" (GTIG, 검증). PLA/MSS 명시 없음. Microsoft가 추적하는 Storm-2562와 활동 중첩(원문 명시).
- 대상: 통신(telecommunications), 항공우주(aerospace), 기타 조직. 북미(North America) 및 유럽(Europe), 구체 국가명 미기재
- 초기 침투: NetScaler 어플라이언스 — "suspected NetScaler vulnerability"(CVE 미명시) 및 미특정 n-day 경유. SharePoint 서버 — 초기 "suspected vulnerability" 이후 제로데이 인증우회 CVE-2026-56164(`/_layouts/15/addgallery.aspx` + `ToolPane.aspx` Edit Mode 악용, Microsoft 2026-07 패치 이전 익스플로잇, 2026-05 관측)
- 주요 도구/멀웨어: FLASHHILL(부트킷), SMOKEHILL(트로이목마화된 bsdtar 3.4.2), WINDHILL(Apache 모듈 백도어), REGEORG.NEO, PEATWIRE·FLOATWIRE·PHASEWIRE(웹셸), COLDSTART(메모리상주 프레임워크, 다수 모듈)
- 관측 시점: 캠페인 2025-07~2026-07, SharePoint 제로데이 익스플로잇 2026-05, 공개 2026-12-10(GTIG)
- 출처: [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework) — 2026-12-10 — fetched(이전 실행)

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
- 대상: 통신사, 정부기관, 군, 연구기관, critical infrastructure 등 21개국(중남미·아시아·유럽)
- 초기 침투: 불명(SilentDelivery — 인증서 복구 유틸리티 위장 트로이목마화 MSI를 통한 워터링홀)
- 주요 도구/멀웨어: SquadC(SquawkDoor), AnnobinDoor, SparrowShell(Reptile 루트킷 로드), CopperDoor/SparroWocky, CopperDNS
- 관측 시점: 1년여 조사, 공개 2026-11-10(Check Point)
- 출처: 검색 결과만 확인 — Check Point Research(research.checkpoint.com, 과거 실행 재시도 ENOTFOUND), 재보도(다수)

## 그룹 별칭 매핑
전체 누적 그룹 목록(마지막 관측일 포함)은 [`groups.md`](../groups.md) 참조. 금일 신규 그룹 없음.

## 악용 CVE (패치 우선순위)
금일 신규 CVE 없음. 전체 누적 목록은 [`exploited-cves.txt`](../exploited-cves.txt) 참조(30건, 검증 14 / 미검증 16).

## C2 도메인 (35, 누적)
신규 없음. 전체 목록은 [`blocklists/domains.txt`](../blocklists/domains.txt) 참조.

## C2 IP (60, 누적)
신규 없음. 전체 목록은 [`blocklists/ips.txt`](../blocklists/ips.txt) 참조.

## 파일 해시 (61, 누적)
신규 없음. 기존 61건은 이전 스냅샷([`snapshots/2026-09-07.md`](2026-09-07.md), [`snapshots/2026-10-16.md`](2026-10-16.md), [`snapshots/2026-11-03.md`](2026-11-03.md), [`snapshots/2026-11-21.md`](2026-11-21.md), [`snapshots/2026-12-11.md`](2026-12-11.md)) 참조.

## 호스트 IOC · LOTL 아티팩트
신규 없음. 기존 항목은 [`snapshots/2026-09-07.md`](2026-09-07.md), [`snapshots/2026-10-16.md`](2026-10-16.md), [`snapshots/2026-11-03.md`](2026-11-03.md), [`snapshots/2026-11-21.md`](2026-11-21.md), [`snapshots/2026-12-11.md`](2026-12-11.md) 참조.

## 이번 실행 변경사항
- 신규 캠페인: 없음
- 신규 IOC: 없음
- 신규 CVE: 없음
- 제거: 없음(모든 기존 IOC·CVE·그룹은 cumulative 파일에 보존)
- 승격(미검증→검증): 없음(intel471.com·www.nextgov.com 신규 프로브 2건 모두 ENOTFOUND로 미성사)
- 귀속 변경: 없음
- 60일 창 변동: 창이 2026-10-31~에서 2026-11-01~으로 1일 이동. 기존 4건 캠페인(PLUME CASTLE, ARMORY CASTLE, LEAKY CASTLE/CAIRN, CopperDragon 계열)은 모두 60일 창 내 유지, 창 밖으로 이동한 캠페인 없음
- 7일 창(🔥) 변동: 7일 창이 2026-12-24~2026-12-31로 이동. 금일 7일 창 내 캠페인 없음(🔥 해당 없음)
- 비고: GTIG 블로그 목록은 전일 대비 신규 게시물 없음(11건, 변동 없음). Microsoft 블로그 목록에서 신규 게시물 1건(Storm-3429/Ivanti ITSM, 2026-12-30)을 신규 페치했으나 국가 귀속 표현 부재로 미채택. 신규 벤더 도메인 리치버빌리티 프로브 2건(intel471.com, www.nextgov.com) 모두 ENOTFOUND.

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
- [Microsoft Security Blog 목록](https://www.microsoft.com/en-us/security/blog/) — Microsoft — 상시 갱신 — fetched(금일, 목록 확인용 — 신규 게시물 1건 확인)
- [Microsoft — Turning threat intelligence into action: Strengthening defenses against emerging AI-powered attacks](https://www.microsoft.com/en-us/security/blog/2026/12/30/turning-threat-intelligence-into-action-strengthening-defenses-against-emerging-ai-powered-attacks/) — Microsoft — 2026-12-30 — fetched(금일, 국가 귀속 표현 부재로 미채택)
- intel471.com — Intel 471 — blocked(ENOTFOUND, 금일 APT41/APT31 1차 출처 확인 시도)
- www.nextgov.com — Nextgov — blocked(ENOTFOUND, 금일 Volt Typhoon "Silent Train" 원문 확인 시도)
- [GTIG — From Edge Appliances to Fileless Windows Residency: PLUME CASTLE](https://cloud.google.com/blog/topics/threat-intelligence/from-edge-appliances-to-fileless-windows-residency-plume-castle-deploys-flashhill-bootkit-and-coldstart-memory-only-framework) — Google GTIG — 2026-12-10 — fetched(이전 실행)
- [GTIG — ARMORY CASTLE Exploits vSphere](https://cloud.google.com/blog/topics/threat-intelligence/armory-castle-exploits-vsphere) — Google GTIG — 2026-11-19 — fetched(이전 실행)
- [GTIG AI Threat Tracker — Agentic Threat Activity Crosses a Significant Threshold](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold) — Google GTIG — 2026-11-16 — fetched(이전 실행)
