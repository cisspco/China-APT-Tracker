# China State APT Campaign Snapshot — 2026-12-09 UTC

## 수집 상태
- 페치 성공: [GTIG 블로그 목록 페이지](https://cloud.google.com/blog/topics/threat-intelligence)(신규 게시물 확인용, 금일); [Microsoft Security Blog 목록 페이지](https://www.microsoft.com/en-us/security/blog/)(신규 게시물 확인용, 금일); [GTIG — Shutting the Door on the XCPE Botnet](https://cloud.google.com/blog/topics/threat-intelligence/shutting-the-door-on-the-xcpe-botnet)(China 귀속 여부 확인, 금일 신규); [Microsoft — Threat actors use AI-assisted framework to target Linux systems (CyberStrikeAI)](https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/)(China 귀속 여부 확인, 금일 신규); [GTIG — COLD RELIC: A Case Study in Impersonation and Compromise](https://cloud.google.com/blog/topics/threat-intelligence/cold-relic-a-case-study-in-impersonation-and-compromise)(China 귀속 여부 확인, 금일 신규); [GTIG/Mandiant — Defending Against Active Exploitation of Citrix NetScaler ADC and Gateway Appliances](https://cloud.google.com/blog/topics/threat-intelligence/defending-against-active-exploitation-of-citrix-netscaler-adc-and-gateway-appliances)(China 귀속 여부 확인, 금일 신규)
- 페치 차단(ENOTFOUND): www.nextgov.com(Volt Typhoon "Silent Train" 네트워크 후속 보도 보강 시도, 신규 시도), documents.trendmicro.com(APT Activity Roundup 2026 PDF 보강 시도, 신규 시도)
- 검증된 IOC: 신규 0개(누적 도메인 35·IP 42, 변동 없음) / 미검증 IOC: 신규 0개(누적 도메인 0·IP 0) / 신규 CVE: 0건(누적 29건, 검증 13/미검증 16)

6개 정기 WebSearch 쿼리(IOC, Typhoon 계열, APT31/40/41, Mustang Panda/i-Soon/Chengdu 404, CISA PRC 권고, PLA SSF/Cyberspace Force)를 수행했습니다. 검색 결과는 전부 60일 창 밖의 과거 자료(Salt Typhoon/Azerbaijan 2025-12~2026-02, Mustang Panda PlugX Diplomacy 2025-12~2026-01 및 2026-06 India 캠페인, CISA/NCSC 공동권고 2026-04-23, QTFY 권고 2026-08-26, Haidian/PLA Cyberspace Force 보도 2026-08-18 등)이거나 기존에 이미 반영된 캠페인(Storm-0940/ARTEX, ARMORY CASTLE, UAT-11473/KeyDrift, Volt Typhoon "Silent Train" 등)의 재보도였습니다.

GTIG·Microsoft 블로그 목록을 재확인해 전일(2026-12-08) 이후 신규 게시물을 확인했습니다. Microsoft 목록에서 신규 게시물 1건 발견 — "ClickFix campaign targets crypto users with AI coding agent"(2026-12-08). 제목·요약에 중국·국가배후 서술이 없어 본문 페치는 수행하지 않았습니다(예산 소진). GTIG 목록에서는 발행일 표기가 없어 신규 여부를 제목만으로 판단할 수 없었으나, 목록에 노출된 항목 중 기존 미반영 4건(XCPE Botnet, CyberStrikeAI Linux 프레임워크, COLD RELIC, Citrix NetScaler 공동이용 방어)의 China 귀속 여부를 1차 출처에서 직접 확인했습니다.

**신규 확인 결과 — 전부 China 귀속 아님, 본문에서 제외**:
- **XCPE Botnet**(GTIG, 2026-11-02 공개): 원문 인용 "We assess with high confidence that the backdoor and botnet were intentionally developed, deployed, and operated for financial gain by Videostrong Technology Co., an Android OEM/ODM." — 금전적 동기의 OEM 공급망 백도어로, 국가배후 서술 없음. China 캠페인 기준 미충족으로 제외.
- **CyberStrikeAI Linux 프레임워크 악용**(Microsoft, 2026-12-01 공개): 원문은 공격자를 "threat actor–controlled CyberStrikeAI instance"로만 서술, 국가·그룹 귀속 전무. 제외.
- **COLD RELIC**(GTIG): 원문 "a Russian state-sponsored threat group"으로 서술, 미 DOJ는 러시아 FSB 소속으로 평가 — China 무관. 제외.
- **Citrix NetScaler ADC/Gateway 공동이용 방어**(GTIG/Mandiant): 원문에 그룹명·국가귀속 전무("the threat actor"로만 서술). 제외.

보강 시도로 www.nextgov.com(Volt Typhoon "Silent Train" 신규 인프라 보도, 2026-10)과 documents.trendmicro.com(APT Activity Roundup 2026 PDF) 접근을 시도했으나 전부 ENOTFOUND로 차단되어 미확보했습니다.

## 최근 캐페인 (최근 60일, 2026-10-10~)

### Storm-0940(UNC7228) — ARTEX AI 에이전트 기반 ConnectWise 공급망 침해, M365 테넌트 대량 표적화 + ARTEX 금융권 확산 동향
- 귀속: 귀속 미확인 — 원문 인용: "China-state aligned actor"(Microsoft, 검증) / "PRC-nexus actor STORM-0940"(GTIG 인용, 검증). PLA/MSS 명시 없음.
- 대상: 항공우주·국방, 자동차, 화학, 에너지, 금융서비스, 정부, 법률, 제조, 미디어, 군, 반도체, 소프트웨어, 기술, 싱크탱크·비영리단체 등 전 세계 수백 개 조직. ConnectWise Cloud Backup 멀티테넌트 앱 통해 2,250개 이상 M365 테넌트 대상화.
- 초기 침투: ConnectWise Cloud Backup 멀티테넌트 앱 공급망 침해 → 신뢰된 OAuth 앱 경유. 2026-10-10~14 패스워드 스프레이(단일 캠페인에서 실패 로그인 151,000건 이상, 분당 최대 2,900건). CVE 명시 없음
- 주요 도구/멀웨어: ARTEX(오픈소스 멀티에이전트 LLM 펜테스트 프레임워크, Go+Next.js), 웹셸 `cl1217.jsp` 등. Microsoft는 Storm-0940 외에도 Storm-3358(금전적 동기, 국가귀속 없음), Onyx Sleet, Pearl Sleet, Crystal Typhoon, Salt Typhoon도 ARTEX를 도구체계에 통합했다고 서술
- 관측 시점: 최소 2026-08말부터, 2026-10-21 Microsoft 공개, 2026-11-25/11-29 Microsoft 방어자 가이드 보강
- 출처: [Microsoft](https://www.microsoft.com/en-us/security/blog/2026/10/21/storm-0940-uses-artex-agentic-ai-connectwise-supply-chain-compromise/) — 2026-10-21 — fetched(이전 실행); [GTIG/Mandiant](https://cloud.google.com/topics/threat-intelligence/artex-and-friends-enter-agentic-offensive-frameworks) — 2026-10-30 — fetched(이전 실행); [Microsoft — ARTEX 방어자 가이드](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/) — 2026-11-25 — fetched(이전 실행); [Microsoft — Defending Against ARTEX with Microsoft Perception](https://www.microsoft.com/en-us/security/blog/2026/11/29/defending-against-artex-with-microsoft-perception/) — 2026-11-29 — fetched(이전 실행)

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
- 출처: [GTIG AI Threat Tracker](https://cloud.google.com/blog/topics/threat-intelligence/agentic-threat-activity-crosses-a-significant-threshold) — 2026-11-16 — fetched(이전 실행)

### CopperDragon(추정 공급자) / SilentDelivery·OceanGate·DarkWire — Sparrow 생태계 기반 3개 클러스터 공급망 추정 ⚠️ (미검증)
- 귀속: 귀속 미확인 — 검색 결과 종합: "China-nexus intrusion clusters"(Check Point Research 재보도, 원문 미확보). "CopperDragon"은 Check Point 추정 공급자 명칭이며 3개 클러스터와의 관계는 "unconfirmed"로 서술됨. PLA/MSS 언급 없음.
- 대상: 통신사, 정부기관, 군, 연구기관, critical infrastructure 등 21개국
- 초기 침투: 불명 — 재보도에 구체 벡터·CVE 미기재
- 주요 도구/멀웨어: SquadC, AnnobinDoor, SparrowShell — Sparrow 프레임워크 기반 코드 유사성으로 FamousSparrow와의 연관성 시사되나 원문 미확보
- 관측 시점: 1년여 조사, 공개 2026-11-10경(Check Point)
- 출처: 검색 결과만 확인 — Check Point Research(미확보), 재보도([TheHackerNews](https://thehackernews.com/2026/11/three-china-nexus-espionage-campaigns.html), [Cybernews](https://cybernews.com/security/new-global-china-cyber-espionage-campaign/))

### VAPOR PANDA — ARTEX/DeepSeek AI 에이전트 기반 글로벌 동시다발 침투 캠페인 ⚠️ (미검증)
- 귀속: 귀속 미확인 — "China-based targeted intrusion adversary"(CrowdStrike, 재보도 종합, 원문 미검증), 구 VexatiousTemper
- 대상: 정부부처, 통신사(미국·벨기에·필리핀), 제약·반도체·국방·원자력·금융 등 14개국 200개 이상 조직
- 초기 침투: 불명 — ARTEX를 DeepSeek 등으로 구동한 자동화된 정찰·침투(재보도)
- 주요 도구/멀웨어: ARTEX, BLOODALCHEMY 백도어
- 관측 시점: 캠페인 2026-10-17~10-28, 공개 2026-10-29~30
- 출처: 검색 결과만 확인 — CrowdStrike(차단), 재보도(다수)

### UAT-11473(KeyDrift) — Cisco SD-WAN 제로데이, Volt Typhoon "Silent Train" 인프라 중첩 ⚠️ (미검증)
- 귀속: 귀속 미확인 — Talos 원문(재보도 종합)은 UAT-11473 자체에 국가 귀속 표현을 직접 사용하지 않음. "infrastructure overlaps considerably with Volt Typhoon's 'Silent Train'"로만 서술. PLA/MSS 언급 없음.
- 대상: 우주·위성 서비스, 국방·항공우주 기술, 정책 연구기관
- 초기 침투: CVE-2026-20127(Cisco Catalyst SD-WAN Controller, vSmart/vBond 인증 우회, CVSS 10.0)
- 주요 도구/멀웨어: KeyDrift 프레임워크 — PolyFlame(`libdssl.so`), LittleFilch(OpenSSL `SSL_read` 후킹)
- 관측 시점: 활동 "historical", 공개 2026-10-28(Cisco Talos). 금일 www.nextgov.com(Volt Typhoon "Silent Train" 신규 인프라 보도) 보강 시도했으나 ENOTFOUND로 미확보
- 출처: 검색 결과만 확인 — Cisco Talos(차단), Lumen(차단), 재보도(일부 차단)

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
- 제거: 없음(모든 기존 IOC·CVE·그룹은 cumulative 파일에 보존)
- 승격(미검증→검증): 없음
- 귀속 변경: 없음
- 신규 그룹: 없음
- 60일 창 변동: 창이 2026-10-09~에서 2026-10-10~로 1일 이동. 현재 반영된 7건 캠페인 모두 2026-10-17 이후 공개·관측이므로 창 내 유지, 제외되는 캠페인 없음
- 7일 창(🔥) 변동: 7일 창이 2026-12-02~2026-12-09로 이동. 창 내에 공개·관측된 China 귀속 캠페인 없음(가장 최근 1차 출처는 Storm-0940/ARTEX의 2026-11-29). 🔥 표시 캠페인 없음
- 비고: GTIG·Microsoft 블로그 목록 재확인 결과, Microsoft 목록에서 신규 게시물 1건("ClickFix campaign targets crypto users with AI coding agent", 2026-12-08) 발견했으나 제목·요약상 중국 귀속 서술 없어 본문 미페치. GTIG 목록에 노출된 기존 미검토 4건(XCPE Botnet, CyberStrikeAI Linux 프레임워크, COLD RELIC, Citrix NetScaler 공동방어)을 1차 출처에서 직접 확인한 결과 전부 China 귀속 아님(각각 금전적 동기 OEM 백도어, 귀속 미기재, 러시아 FSB, 귀속 미기재)으로 확인되어 본문에서 제외. www.nextgov.com(Volt Typhoon "Silent Train" 후속 보도), documents.trendmicro.com(APT Activity Roundup 2026 PDF) 신규 접근을 시도했으나 전부 ENOTFOUND로 차단되어 미확보. WebSearch 8건(정기 6건 + 블로그 목록 탐색 2건) 수행, WebFetch 8건(성공 6 — GTIG·Microsoft 블로그 목록, XCPE Botnet, CyberStrikeAI, COLD RELIC, Citrix NetScaler / 실패 2 — www.nextgov.com, documents.trendmicro.com) 수행.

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
- [GTIG 블로그 목록](https://cloud.google.com/blog/topics/threat-intelligence) — Google GTIG/Mandiant — 상시 갱신 — fetched(금일, 목록 확인용)
- [Microsoft Security Blog 목록](https://www.microsoft.com/en-us/security/blog/) — Microsoft — 상시 갱신 — fetched(금일, 목록 확인용 — 신규 게시물 1건 확인, China 무관)
- [GTIG — Shutting the Door on the XCPE Botnet](https://cloud.google.com/blog/topics/threat-intelligence/shutting-the-door-on-the-xcpe-botnet) — GTIG — 2026-11-02 — fetched(금일, China 귀속 아님으로 확인 — 제외)
- [Microsoft — Threat actors use AI-assisted framework to target Linux systems](https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/) — Microsoft — 2026-12-01 — fetched(금일, 귀속 미기재로 확인 — 제외)
- [GTIG — COLD RELIC: A Case Study in Impersonation and Compromise](https://cloud.google.com/blog/topics/threat-intelligence/cold-relic-a-case-study-in-impersonation-and-compromise) — GTIG — 2026 — fetched(금일, 러시아 귀속으로 확인 — 제외)
- [GTIG/Mandiant — Defending Against Active Exploitation of Citrix NetScaler ADC and Gateway Appliances](https://cloud.google.com/blog/topics/threat-intelligence/defending-against-active-exploitation-of-citrix-netscaler-adc-and-gateway-appliances) — Mandiant — 2026 — fetched(금일, 귀속 미기재로 확인 — 제외)
- www.nextgov.com — "China's 'Volt Typhoon' quietly built another hacking network following US crackdown, new findings say" — Nextgov — 2026-10 — blocked(ENOTFOUND, 금일 신규 시도)
- documents.trendmicro.com — "APT Activity Roundup 2026" — Trend Micro — 2026 — blocked(ENOTFOUND, 금일 신규 시도)
</content>
