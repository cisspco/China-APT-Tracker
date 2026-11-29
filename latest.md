# China State APT Campaign Snapshot — 2026-11-29 UTC

## 수집 상태
- 페치 성공: [GTIG — Disrupting the GRIDTIDE Global Cyber Espionage Campaign](https://cloud.google.com/blog/topics/threat-intelligence/disrupting-gridtide-global-espionage-campaign)(재확인, 2026-02-25); [GTIG — Deception in Depth(UNC6384/Mustang Panda)](https://cloud.google.com/blog/topics/threat-intelligence/prc-nexus-espionage-targets-diplomats)(재확인, 2025-08-25); [GTIG AI Threat Tracker: Agentic Threat Activity Crosses a Significant Threshold](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold)(재확인, 2026-11-16); [GTIG — Beyond the Battlefield: Threats to the Defense Industrial Base](https://cloud.google.com/blog/topics/threat-intelligence/threats-to-defense-industrial-base)(재확인, 2026-02-10); [GTIG — BRICKSTORM Espionage Campaign](https://cloud.google.com/blog/topics/threat-intelligence/brickstorm-espionage-campaign)(재확인, 2025-09-24); [GTIG 블로그 목록 페이지](https://cloud.google.com/blog/topics/threat-intelligence)(신규 게시물 확인용); [Microsoft Security Blog 목록 페이지](https://www.microsoft.com/en-us/security/blog/)(신규 게시물 확인용 — 2026-11-25 ARTEX 방어자 가이드 이후 신규 게시물 없음 확인)
- 페치 차단(ENOTFOUND): www.ic3.gov(QTFY 권고 원문, 신규 시도), www.darktrace.com(Twill Typhoon 태국 왕실경찰 캠페인, 신규 시도), www.bleepingcomputer.com(Volt Typhoon 봇넷 재구축 보도, 신규 시도)
- 검증된 IOC: 신규 0개(누적 도메인 35·IP 42, 변동 없음) / 미검증 IOC: 신규 0개(누적 도메인 0·IP 0) / 신규 CVE: 0건(누적 29건, 검증 13/미검증 16)

6개 정기 WebSearch 쿼리를 수행했으나 모두 기존에 이미 반영된 캠페인(GRIDTIDE/UNC2814, Mustang Panda/UNC6384, Storm-0940/ARTEX, ARMORY CASTLE 계열, LEAKY CASTLE/CAIRN 등)의 재보도이거나, 60일 창 밖의 과거 자료(Twill Typhoon 2025-09~2026-04, Salt Typhoon/Bitdefender 아제르바이잔 2025-12~2026-02, QTFY AA 2026-08-26 등)였습니다. 검색에서 새로 식별된 Volt Typhoon "9월 이후 재부상"(SecurityScorecard)·Salt Typhoon/TernDoor(Cisco Talos)·LapDogs SOHO 백도어 확장(Cisco Talos)은 모두 스니펫 수준에서만 확인되고 1차 출처가 네트워크 정책상 미도달(ic3.gov, darktrace.com, bleepingcomputer.com 전부 ENOTFOUND)이거나 원문을 특정하지 못해 이번 실행에서는 채택하지 않았습니다(다음 실행에서 1차 출처 재탐색 예정).

GTIG 블로그 목록을 재페치해 확인한 결과, 2026-11-16(AI Threat Tracker) 이후 신규 게시물로 보이는 COLD RELIC·The Rise of LLMJacking·Shutting the Door on the XCPE Botnet·Investigating Ephemeral Supply Chain Tampering·Vulnerability Discovery and Exploitation Trends in the AI Era·Citrix NetScaler 방어 가이드·ShinyHunters/PeopleSoft가 색인에 노출되어 있었으나, 전부 과거 실행(2026-11-10, 11-13, 11-21)에서 이미 원문 확인·China 귀속 근거 없음으로 제외 처리된 게시물입니다(COLD RELIC=러시아 FSB/COLDRIVER, XCPE Botnet=China 소재 OEM의 금전적 동기 활동으로 국가배후 기준 미충족, LLMJacking=금전적 동기, 나머지는 비중국). Microsoft 블로그 목록도 재페치했으며 2026-11-25(ARTEX 방어자 가이드) 이후 신규 게시물이 없음을 확인했습니다.

GridTide·Deception in Depth(UNC6384)·AI Threat Tracker·국방산업기반 위협 보고서·BRICKSTORM 5건을 원문 재확인한 결과 모두 기존에 반영된 IOC·귀속·그룹 정보와 전량 일치했으며, 신규 사실은 발견되지 않았습니다.

## 최근 캠페인 (최근 60일)

### Storm-0940(UNC7228) — ARTEX AI 에이전트 기반 ConnectWise 공급망 침해, M365 테넌트 대량 표적화 🔥
- 귀속: 귀속 미확인 — 원문 인용: "China-state aligned actor"(Microsoft, 검증) / "PRC-nexus actor STORM-0940"(GTIG 인용, 검증). Microsoft 2026-11-25 방어자 가이드는 행위자 전반을 "state-sponsored and financially motivated threat actors"로만 일반화 서술. PLA/MSS 명시 없음.
- 대상: 항공우주·국방, 자동차, 화학, 에너지, 금융서비스, 정부, 법률, 제조, 미디어, 군, 반도체, 소프트웨어, 기술, 싱크탱크·비영리단체 등 전 세계 수백 개 조직. ConnectWise Cloud Backup 멀티테넌트 앱 통해 2,250개 이상 M365 테넌트 대상화.
- 초기 침투: ConnectWise Cloud Backup 멀티테넌트 앱 공급망 침해 → 신뢰된 OAuth 앱 경유. 2026-10-10~14 패스워드 스프레이(단일 캠페인에서 실패 로그인 151,000건 이상, 분당 최대 2,900건). CVE 명시 없음
- 주요 도구/멀웨어: ARTEX(오픈소스 멀티에이전트 LLM 펜테스트 프레임워크, Go+Next.js, 2026-07 오픈소스 공개 → 2026-10 원 개발자 소스 삭제 → 중국 소재 ThreatBook이 소유권 주장하며 "ARTEX Pro" 상용판 판매 시작), 웹셸 `cl1217.jsp` 등. Microsoft는 Storm-0940 외에도 Storm-3358, Onyx Sleet, Pearl Sleet, Crystal Typhoon, Salt Typhoon도 ARTEX를 도구체계에 통합했다고 서술(구체 캠페인·CVE·IOC는 미기재)
- 관측 시점: 최소 2026-08말부터, 2026-10-21 Microsoft 공개, 2026-10-30 GTIG/Mandiant 보강 공개, 2026-11-25 Microsoft 방어자 가이드 추가 보강
- 출처: [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/) — 2026-10-21 — fetched(이전 실행); [GTIG/Mandiant](https://cloud.google.com/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks) — 2026-10-30 — fetched(이전 실행); [Microsoft — ARTEX 방어자 가이드](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/) — 2026-11-25 — fetched(이전 실행)

### ARMORY CASTLE(구 UNC5221) — VMware vCenter 제로데이(CVE-2026-123890) 추가 익스플로잇, SLIMSAVAGE·BONESAW·LAZYBONES 등 신규 툴셋
- 귀속: 귀속 미확인 — 원문 인용: "ARMORY CASTLE, a suspected PRC-nexus espionage threat actor (formerly tracked as UNC5221)" (GTIG, 검증). PLA/MSS 명시 없음.
- 대상: 불명 — 원문은 "a high-priority environment"로만 서술, 구체 산업·국가 미기재
- 초기 침투: BeyondTrust Remote Support(구 Bomgar) 제로데이 CVE-2026-102764(2026-10-15 공개) 경유 침투 → 내부 Linux 어플라이언스로 측면이동 → VMware vCenter 제로데이 CVE-2026-123890(인증 없는 SRP-6a 세션키 노출, DCE/RPC 2012포트, administrator@vsphere.local 인증우회) 추가 익스플로잇
- 주요 도구/멀웨어: SLIMSAVAGE(JSP 웹셸 `ActiveSer.jsp`), CAGEMATCH(JSP 파일스테이징 웹셸 `u.jsp`), BEARBONES(백도어 Dropbear SSH `/tmp/dbr`, TCP 53·33992 리슨), BONESAW(Go 익스플로잇 유틸 `/tmp/123`), SAWSNAKE(Go SAML 유틸 `/tmp/sss`, Golden SAML 위조), LAZYBONES(Go 백도어 `/usr/bin/vmtoolscs`, Slack API C2), vmfs_browser.py(VMFS 볼륨 추출)
- 관측 시점: BONESAW 실행 2026년 9월 초, CVE-2026-123890 공개 2026-11-19
- 출처: [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/armory-castle-exploits-vsphere) — 2026-11-19 — fetched(이전 실행)

### LEAKY CASTLE(PRC 계약업체) 및 CAIRN·PentAGI 프레임워크 — AI/LLM 기반 사이버첩보 활동, 미 항공우주 섹터·아시아 전역 표적
- 귀속: 귀속 미확인 — 원문 인용: "a PRC contractor"(LEAKY CASTLE, GTIG, 검증) / "PRC-nexus cyber espionage actors used LLM tools and models for reconnaissance, front-end scanning, researching targets across various sectors and geographies, and weaponizing exploits"(GTIG, 검증). PLA/MSS 명시 없음.
- 대상: LEAKY CASTLE — 원문에 특정 산업·국가 미기재. CAIRN 프레임워크 기반 활동 — 미국 항공우주 섹터. PentAGI 프레임워크 기반 활동 — 아시아 전역 다수 조직("a wide range of organizations in Asia")
- 초기 침투: 불명 — LLM을 정찰, 공격표면 스캐닝, 타겟 리서치, 익스플로잇 무기화에 활용한 것으로만 서술
- 주요 도구/멀웨어: CAIRN(공격용 LLM 프레임워크), LEAKY CASTLE(PRC 계약업체 명칭), PentAGI(공격용 LLM 프레임워크)
- 관측 시점: 2026년 3분기(Q3 2026) 활동, PentAGI 활동은 2026-08말~10월초, 2026-11-16 GTIG 공개
- 출처: [GTIG AI Threat Tracker](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold) — 2026-11-16 — fetched(금일 재확인)

### CopperDragon(추정 공급자) / SilentDelivery·OceanGate·DarkWire — Sparrow 생태계 기반 3개 클러스터 공급망 추정 ⚠️ (미검증)
- 귀속: 귀속 미확인 — 검색 결과 종합: "China-nexus intrusion clusters"(Check Point Research 재보도, 원문 research.checkpoint.com 미확보). "CopperDragon"은 Check Point 추정 공급자 명칭이며 3개 클러스터와의 관계는 "unconfirmed"로 서술됨. PLA/MSS 언급 없음.
- 대상: 통신사, 정부기관, 군, 연구기관, critical infrastructure 등 21개국
- 초기 침투: 불명 — 재보도에 구체 벡터·CVE 미기재
- 주요 도구/멀웨어: SquadC, AnnobinDoor, SparrowShell — Sparrow 프레임워크 기반 코드 유사성으로 FamousSparrow와의 연관성 시사되나 원문 미확보
- 관측 시점: 1년여 조사, 공개 2026-11-10경(Check Point)
- 출처: 검색 결과만 확인 — Check Point Research(미확보), 재보도([Infosecurity Magazine](https://www.infosecurity-magazine.com/news/chinese-malware-tied-three-hacking/), [TheHackerNews](https://thehackernews.com/2026/11/three-china-nexus-espionage-campaigns.html), [Cybernews](https://cybernews.com/security/new-global-china-cyber-espionage-campaign/))

### VAPOR PANDA — ARTEX/DeepSeek AI 에이전트 기반 글로벌 동시다발 침투 캠페인 ⚠️ (미검증)
- 귀속: 귀속 미확인 — "China-based targeted intrusion adversary"(CrowdStrike, 재보도 종합, 원문 미검증), 구 VexatiousTemper
- 대상: 정부부처, 통신사(미국·벨기에·필리핀), 제약·반도체·국방·원자력·금융 등 14개국 200개 이상 조직
- 초기 침투: 불명 — ARTEX를 DeepSeek 등으로 구동한 자동화된 정찰·침투(재보도)
- 주요 도구/멀웨어: ARTEX, BLOODALCHEMY 백도어
- 관측 시점: 캠페인 2026-10-17~10-28, 공개 2026-10-29~30
- 출처: 검색 결과만 확인 — CrowdStrike(DNS 미해석), 재보도(다수)

### UAT-11473(KeyDrift) — Cisco SD-WAN 제로데이, Volt Typhoon "Silent Train" 인프라 중첩 ⚠️ (미검증)
- 귀속: 귀속 미확인 — Talos 원문(재보도 종합)은 UAT-11473 자체에 국가 귀속 표현을 직접 사용하지 않음. "infrastructure overlaps considerably with Volt Typhoon's 'Silent Train'"로만 서술. PLA/MSS 언급 없음.
- 대상: 우주·위성 서비스, 국방·항공우주 기술, 정책 연구기관
- 초기 침투: CVE-2026-20127(Cisco Catalyst SD-WAN Controller, vSmart/vBond 인증 우회, CVSS 10.0)
- 주요 도구/멀웨어: KeyDrift 프레임워크 — PolyFlame(`libdssl.so`), LittleFilch(OpenSSL `SSL_read` 후킹)
- 관측 시점: 활동 "historical", 공개 2026-10-28(Cisco Talos)
- 출처: 검색 결과만 확인 — Cisco Talos(차단), Lumen(차단), 재보도(일부 차단)

### ARMORY CASTLE(구 UNC5221) — BeyondTrust Remote Support 제로데이 익스플로잇, SAWFLY·BARECLAW
- 귀속: 귀속 미확인 — 원문 인용: "ARMORY CASTLE, a suspected PRC-nexus espionage threat actor (formerly tracked as UNC5221)" (GTIG, 검증). PLA/MSS 명시 없음.
- 대상: 불명 — 원문에 특정 산업·국가 미기재
- 초기 침투: BeyondTrust Remote Support(구 Bomgar, 26.2.3 이하) 제로데이 CVE-2026-102764(인증 없는 임의 파일 업로드)
- 주요 도구/멀웨어: SAWFLY(PHP 웹셸 `mangoapi.php`), BARECLAW(SOCKS5-over-WebSocket 터널러 `ingredi_ws`)
- 관측 시점: 제로데이 익스플로잇 2026년 8월 말, 2026-10-15 공개
- 출처: [GTIG](https://cloud.google.com/blog/topics/threat-intelligence/armory-castle-exploits-beyondtrust) — 2026-10-15 — fetched(이전 실행)

### Integrity Technology Group 연계(AA26-281A) — 동남아 정부기관 메일함 대량 복제 및 MicroScan/FishHub 글로벌 봇넷·피싱 인프라 ⚠️ (미검증)
- 귀속: 귀속 미확인 — 1차 출처(AA26-281A, ic3.gov/cisa.gov 전량 세션 네트워크 외부로 재시도 실패) 미확보. 재보도 종합: "actors supported by Integrity Tech use techniques consistent with activity tracked as Flax Typhoon"이며, "techniques overlap with activities publicly tracked as Flax Typhoon, Ethereal Panda, and Red Juliett. However, the agencies note that commercial threat-group labels do not always directly correlate with government attribution"로 서술. "a China-based for-profit company with links to the Chinese government"(재보도 종합, 미검증). PLA/MSS로 승격하지 않음.
- 대상: 동남아시아 정부기관·법집행기관·의료기관·종교단체 M365/Exchange 계정; 미국 사우스캐롤라이나 전력회사, 일본·폴란드 공항, 대만 가스전력 부문도 거론(미검증)
- 초기 침투: 웹 취약점 스캐닝 및 패스워드 스프레이 추정. 정찰 도구 체계(미검증): BBScan, dirsearch, Fscan, ksubdomain, masscan, Nmap, OneForAll, ShuiZe, WPScan
- 주요 도구/멀웨어: MicroScan(IoT 봇넷 기반 스캐너, 미검증), FishHub(피싱 인프라, 미검증)
- 관측 시점: 공동권고(AA26-281A) 공개 2026-10-08
- 출처: 검색 결과만 확인 — AA26-281A(미확보), 재보도(전량 EGRESS_BLOCKED 또는 차단 목록 포함 도메인)

### BPFdoor/Rekoobe/AVERAT — 메일보안장비 위장 통신사 침투 캠페인 ⚠️ (미검증)
- 귀속: 귀속 미확인 — "likely tied to Chinese-linked espionage against telecoms"(재보도, 원문 미검증)
- 대상: 한국·대만 통신사 — SpamSniper·ShareTech 운영사
- 초기 침투: 불명 — 메일보안 게이트웨이 장비에 BPFDoor·Rekoobe 재사용
- 주요 도구/멀웨어: BPFDoor(변종), Rekoobe, AVERAT(신규)
- 관측 시점: 공개 2026-10-05경(추정)
- 출처: 검색 결과만 확인 — Rapid7(차단), 재보도(전량 EGRESS_BLOCKED)

### TA419 — 미국 AI 정책 전문가 대상 자격증명 피싱 ⚠️ (미검증)
- 귀속: 귀속 미확인 — "China-aligned"(재보도, 원문 미검증)
- 대상: 미국 AI 정책 전문가(싱크탱크·대학·법률사무소) 10명 미만
- 초기 침투: AI 정책가·Anthropic 직원 사칭 이메일 → 가짜 OneDrive 로그인 페이지
- 주요 도구/멀웨어: Frameless BitB(브라우저-인-브라우저 피싱 변종)
- 관측 시점: 2026-02·2026-07-08~현재, 공개 2026-10-02경
- 출처: 검색 결과만 확인 — Proofpoint(차단), 재보도(전량 차단)

### UAT-11587 (Antino 백도어) — 아시아 8개국 정부·정책·시민사회 기관 대상 재부상 캠페인 ⚠️ (미검증) — 60일 창 경계, 다음 실행 제외 예정
- 귀속: 귀속 미확인 — "Talos assesses the actor as China-nexus with high confidence"(재보도 종합, 원문 미검증)
- 대상: 대만·인도·필리핀·캄보디아·파키스탄·태국·미얀마·시리아 등 — 약 350개 엔드포인트
- 초기 침투: 대만 학계·시민단체 대상 Gmail 위장 스피어피싱
- 주요 도구/멀웨어: Antino 백도어(Rust), Microsoft Graph API 데드드롭
- 관측 시점: 2025-09~2026-07, 원문 공개 2026-09-30
- 출처: 검색 결과만 확인 — Cisco Talos(차단), 재보도(전량 EGRESS_BLOCKED)

## 그룹 별칭 매핑
전체 누적 그룹 목록(마지막 관측일 포함)은 [`groups.md`](../groups.md) 참조. 금일 신규 그룹 없음.

## 악용 CVE (패치 우선순위)
금일 신규 CVE 없음. 전체 누적 목록은 [`exploited-cves.txt`](../exploited-cves.txt) 참조(29건, 검증 13 / 미검증 16).

## C2 도메인 (35, 누적)
신규 없음. 전체 목록은 [`blocklists/domains.txt`](../blocklists/domains.txt) 참조.

## C2 IP (42, 누적)
신규 없음. 전체 목록은 [`blocklists/ips.txt`](../blocklists/ips.txt) 참조.

## 파일 해시 (61, 누적)
신규 없음. 기존 61건은 이전 스냅샷([`snapshots/2026-08-27.md`](2026-08-27.md), [`snapshots/2026-08-28.md`](2026-08-28.md), [`snapshots/2026-09-03.md`](2026-09-03.md), [`snapshots/2026-09-07.md`](2026-09-07.md), [`snapshots/2026-09-25.md`](2026-09-25.md), [`snapshots/2026-10-01.md`](2026-10-01.md), [`snapshots/2026-10-16.md`](2026-10-16.md)) 참조.

## 호스트 IOC · LOTL 아티팩트
신규 없음. 기존 항목은 [`snapshots/2026-09-07.md`](2026-09-07.md), [`snapshots/2026-10-16.md`](2026-10-16.md), [`snapshots/2026-11-03.md`](2026-11-03.md), [`snapshots/2026-11-21.md`](2026-11-21.md) 참조.

## 이번 실행 변경사항
- 신규 캠페인: 없음
- 신규 IOC: 없음
- 신규 CVE: 없음
- 제거: 없음
- 승격(미검증→검증): 없음
- 귀속 변경: 없음
- 신규 그룹: 없음
- 7일 창(🔥) 변동: Storm-0940/ARTEX(11-25)만 🔥 유지(4일 경과). ARMORY CASTLE/vCenter(11-19)는 10일 경과로 🔥 제외 유지.
- 비고: 60일 창이 2026-09-30~로 이동. UAT-11587(Antino, 원문 공개 2026-09-30)이 창의 마지막 경계일에 위치해 금일까지는 유지되나, 다음 실행(2026-11-30, 창 2026-10-01~)부터는 제외될 예정. 나머지 10건 캠페인은 창 내 유지. WebSearch 6건, WebFetch 10건 수행(성공 7 — GRIDTIDE·Deception in Depth(UNC6384)·AI Threat Tracker·국방산업기반 보고서·BRICKSTORM 5건 원문 재확인(전부 기존 반영 내용과 일치, 신규 없음) + GTIG·Microsoft 블로그 목록 재페치(신규 China 연계 게시물 없음 확인) / 실패 3 — www.ic3.gov, www.darktrace.com, www.bleepingcomputer.com 전부 ENOTFOUND). 검토했으나 채택하지 않은 항목: Volt Typhoon "9월 이후 재부상"(SecurityScorecard, 스니펫 수준, 1차 출처 미도달), Salt Typhoon/TernDoor(Cisco Talos, 스니펫 수준), LapDogs SOHO 백도어 확장(Cisco Talos, 스니펫 수준) — 모두 1차 출처 미확보로 보류, 다음 실행에서 재탐색 예정.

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
116.88.34.184
118.174.128.34
118.174.128.36
118.174.128.38
118.189.188.122
129.126.109.50
130.94.6.228
144.172.64.128
144.172.64.60
144.172.64.99
158.140.135.244
166.88.2.90
176.9.89.66
185.71.15.109
187.15.88.186
187.15.89.186
187.15.90.217
193.149.129.191
195.123.211.70
202.59.10.122
206.188.196.199
220.121.128.41
222.108.77.44
223.25.78.136
23.169.65.49
38.180.205.14
38.54.112.184
38.60.171.242
38.60.194.21
45.77.39.28
61.216.56.127
8.218.240.85
8.222.225.8
81.45.89.43
98.142.138.21
```

## 출처
- [GTIG — Disrupting the GRIDTIDE Global Cyber Espionage Campaign](https://cloud.google.com/blog/topics/threat-intelligence/disrupting-gridtide-global-espionage-campaign) — Google GTIG — 2026-02-25 — fetched(금일 재확인)
- [GTIG — Deception in Depth (UNC6384/Mustang Panda)](https://cloud.google.com/blog/topics/threat-intelligence/prc-nexus-espionage-targets-diplomats) — Google GTIG — 2025-08-25 — fetched(금일 재확인)
- [GTIG AI Threat Tracker: Agentic Threat Activity Crosses a Significant Threshold](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold) — Google GTIG — 2026-11-16 — fetched(금일 재확인)
- [GTIG — Beyond the Battlefield: Threats to the Defense Industrial Base](https://cloud.google.com/blog/topics/threat-intelligence/threats-to-defense-industrial-base) — Google GTIG — 2026-02-10 — fetched(금일 재확인)
- [GTIG — BRICKSTORM Espionage Campaign](https://cloud.google.com/blog/topics/threat-intelligence/brickstorm-espionage-campaign) — Google GTIG/Mandiant — 2025-09-24 — fetched(금일 재확인)
- [GTIG 블로그 목록](https://cloud.google.com/blog/topics/threat-intelligence) — Google GTIG/Mandiant — 상시 갱신 — fetched(금일, 목록 확인용)
- [Microsoft Security Blog 목록](https://www.microsoft.com/en-us/security/blog/) — Microsoft — 상시 갱신 — fetched(금일, 목록 확인용)
- www.ic3.gov — FBI/CNMF QTFY 권고 — 날짜 불명 — blocked(ENOTFOUND, 금일 신규 시도)
- www.darktrace.com — Twill Typhoon 태국 왕실경찰 캠페인 — Darktrace — 날짜 불명 — blocked(ENOTFOUND, 금일 신규 시도)
- www.bleepingcomputer.com — Volt Typhoon 봇넷 재구축 보도 — 날짜 불명 — blocked(ENOTFOUND, 금일 신규 시도)
