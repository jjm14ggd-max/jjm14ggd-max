# 미니데이터

**데이터 인프라(DBA) 전문성을 기반으로, 현장 운영 문제를 AI·자동화로 해결합니다.**

금융권 IT 시스템 운영 DBA 3년차. Oracle / Tibero / Exadata / GoldenGate 미션 크리티컬 DB 운영이 본업입니다.
폐쇄망·로컬 환경이라는 제약 안에서 경량 LLM과 RAG, 자동화 스크립트를 실제 운영 워크플로우에 붙여 쓰는 일을 합니다.
전 산업은행 디지털전략부 데이터분석팀 인턴. 정보통계학 전공.

### minidata

**Database reliability & performance engineering** — Oracle · PostgreSQL · MySQL · AWS · Kubernetes

I make database incidents shorter. Most of the work is the unglamorous part: measure the
failure instead of quoting someone else's number, keep the raw evidence, and write the
runbook before the alert ever fires.

---

## Tech Stack

### AI / LLM & Automation

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![llama.cpp](https://img.shields.io/badge/llama.cpp-000000?style=flat-square)
![Gemma](https://img.shields.io/badge/Gemma-4285F4?style=flat-square&logo=google&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-2E7D32?style=flat-square)
![FAISS](https://img.shields.io/badge/FAISS-0099FF?style=flat-square&logo=meta&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-6C4CF1?style=flat-square)
![Agentic Workflows](https://img.shields.io/badge/Agentic_Workflows-FF6F00?style=flat-square)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)
![PyCaret](https://img.shields.io/badge/PyCaret-5A4FCF?style=flat-square)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=flat-square&logo=duckdb&logoColor=black)

### Data Infrastructure & Backend

![Oracle](https://img.shields.io/badge/Oracle-C74634?style=flat-square&logo=oracle&logoColor=white)
![Tibero](https://img.shields.io/badge/Tibero-1B4F72?style=flat-square)
![Exadata](https://img.shields.io/badge/Exadata-C74634?style=flat-square)
![GoldenGate](https://img.shields.io/badge/GoldenGate-7A1FA2?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MSSQL](https://img.shields.io/badge/MSSQL-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-003B57?style=flat-square)
![NetBox](https://img.shields.io/badge/NetBox-0066CC?style=flat-square)

### 운영 중인 시스템·DB

- **운영 DB:** Oracle, Tibero, PostgreSQL, MySQL, MSSQL. DB 관리 도구로 Orange를 사용합니다.
- **운영 시스템:**
  - ZFS — 스토리지 파일시스템
  - Informatica — ETL·데이터 통합 플랫폼
  - TDM — 테스트 데이터 관리
  - SafeDB — 이니텍 DB암호화 솔루션 (DB 암호화 + 접근 제어)
  - RemoteSQL — 엔코아 원격 DB관리 솔루션 (망분리 환경, 이기종 DB 동시 지원)

그 외: `MySQL` `InnoDB` `AWS (RDS · Aurora · DMS)` `Kubernetes` `CloudNativePG` `Prometheus` `Grafana` `Alertmanager` `Terraform` `Bash` `AWR` `pgvector`

---

## Featured Projects

### 1. H-ERO — DDL 사전 검증 플랫폼

금융권 DB 운영 환경의 DDL 변경 리스크와 수동 검증 병목을 해결하는 플랫폼.

- **문제:** DDL 변경 전 검증이 수동으로 이뤄져 병목이 생기고, 변경 리스크를 사전에 걸러내기 어려웠다.
- **선택:** 폐쇄망 환경이라 외부 API를 쓸 수 없다. 로컬에서 구동 가능한 경량 LLM(`llama.cpp` + `Gemma`)과 RAG를 결합해, 내부 기준과 사례를 참조하는 사전 검증 구조를 택했다.
- **구현:** DDL 사전 검증 및 자동화 플랫폼 구축. RAG 파이프라인으로 관련 기준·사례를 검색해 검증 근거로 제시한다.
- **성과:** [구체적 수치 입력: 예) 검증 건수, 건당 검증 시간 단축률, 사전에 차단한 위험 변경 건수]

### 2. Standalone NetBox 기반 DCIM/IPAM 통합 관리 시스템 및 운영 대시보드

수작업으로 관리되던 서버·DB 인프라 자산과 IP 현황을 자동화한 시스템.

- **문제:** 자산·IP 현황이 수작업으로 관리돼 누락과 불일치가 생기고, 운영 중 휴먼 에러로 이어졌다.
- **선택:** 폐쇄망 독립 구동이 가능한 Standalone NetBox를 DCIM/IPAM 기반으로 택하고, Python 동기화 스크립트로 현황을 자동 반영했다.
- **구현:** NetBox 기반 DCIM/IPAM 구축 및 Python 동기화 스크립트 개발. GoldenGate 운영 대시보드와 Tablespace/ASM 용량 임계치 자동 알림 체계를 구현했다.
- **성과:** [구체적 수치 입력: 예) 동기화 대상 자산 수, 수작업 대비 갱신 주기 단축, 알림 후 조치까지 걸린 시간]

### 3. 금융권 RAG 기반 LLM 챗봇 프로토타입 (산업은행 디지털전략부 데이터분석팀 인턴)

비정형 문서 검색과 질의응답을 효율화하기 위한 챗봇 프로토타입.

- **문제:** 비정형 문서에서 필요한 내용을 찾는 데 시간이 걸리고, 질의응답이 사람에게 의존했다.
- **선택:** Vector DB(`FAISS`)와 RAG 파이프라인을 결합해, 문서 근거 기반의 답변 구조를 택했다.
- **구현:** RAG 파이프라인 설계 및 LLM 챗봇 구현.
- **성과:** [구체적 수치 입력: 예) 대상 문서 수, 질의 응답 시간, 검색 정확도 평가 방식과 결과]

## 그 외

- **Oracle 11g → 19c 대규모 금융 운영 DB 마이그레이션 완수.** 고신뢰성 데이터 아키텍처에 대한 이해가 기반이다.
- **SQL 데이터 추출·분석 교육 진행.** 현업 비개발자·실무자 대상 기술 커뮤니케이션 경험.
- **개인 프로젝트:** AI 기반 워크플로우 및 자산/투자 트래킹 앱 개발, 생성형 AI 기반 오디오·비주얼 프로덕션 파이프라인 운영. 빠른 프로토타이핑이 강점이다.
- **[cdc-zero-downtime-lab](https://github.com/jjm14ggd-max/cdc-zero-downtime-lab):** PostgreSQL 16.2 논리 복제 CDC 랩. 무중단 컷오버 5회 검증, p50 761ms, 유실 0행.

---

## minidata_life — AI 부업, 숫자로 기록합니다

AI side hustle, recorded in numbers. Time spent, money earned, money spent — settled every week. If it's 0 won, it's 0 won.

쓴 시간·번 돈·쓴 돈, 매주 결산. 0원이면 0원입니다.

### 지금 하고 있는 것
- 결산 표 v1.0을 매일 1행씩 쌓습니다. (날짜 | 쓴 시간 | 번 돈 | 쓴 돈 | 순수익 | 비고)
- AI 뉴스 1개를 골라, 점수·비용·출처까지 정리합니다. 벤치마크는 내 결과가 아닙니다.
- 인스타그램: [@minidata_life](https://www.instagram.com/minidata_life)

### 만든 것
- 결산 표 템플릿 1장 — 빈 표 v1.0. Day 13 주간 결산에서 처음 채웁니다.
- AI 뉴스 요약 — GitHub Copilot Fusion 정식 출시 + 코딩 에이전트 비용 비교 (2026-12-07 / 2026-12-04 기준), Claude Duet 대기자 해제 (2026-12-10)
- [minidata-life](https://github.com/jjm14ggd-max/minidata-life) — 결산 표 템플릿 + 원장 레포
- [ai-news-notes](https://github.com/jjm14ggd-max/ai-news-notes) — AI 뉴스 요약 레포

### 아직 없는 것
- 7일치 누적 결산: 아직 없음. Day 13에 처음 만듭니다.
- 실제 도구명 + 실제 월 가격: 아직 없음.
- 실제 실패 경험의 금액·시간: 아직 없음.
- 수익 모델: 아직 없음.

---

## What I build

| Project | What it is | Verified on real systems | CI |
|---|---|---|---|
| **[db-doctor](https://github.com/jjm14ggd-max/db-doctor)** | Read-only diagnostic CLI for PostgreSQL and MySQL: lock chains, long transactions, index hygiene, bloat, cache hit ratio, sequential-scan hotspots. Six checks, plain `SELECT`s, zero runtime dependencies, terminal / Markdown / JSON / self-contained HTML output, exit codes made for CI gates. | PostgreSQL **16.2** and MySQL **8.0.43**; 144 tests (122 unit + 12 + 10 integration), every exported statement executed against the live server. The MySQL run found four documented-8.0 behaviours that 8.0.43 does not have — all fixed in v0.1.1. | [![ci](https://github.com/jjm14ggd-max/db-doctor/actions/workflows/ci.yml/badge.svg)](https://github.com/jjm14ggd-max/db-doctor/actions/workflows/ci.yml) |
| **[ha-failover-lab](https://github.com/jjm14ggd-max/ha-failover-lab)** | A failover harness, not a diagram: two-node PostgreSQL streaming replication under load, primary killed with `SIGQUIT` mid-transaction, standby promoted, then the time to the first acknowledged commit and the exact set of lost commits are computed from each worker's ack ledger. Plus RDS Multi-AZ Terraform for the managed comparison. | **23 runs** across five scenarios. RTO p50 **150–245 ms** (promote is 80% of it), async lost **171 of 287,759** acknowledged commits (0.06%), sync lost **0 of 66,547** — at 1/6 to 1/9 of the throughput on a 20 ms link. One run exposed a **5.1 s promote tail** on `wal_retrieve_retry_interval`, kept as raw evidence. | — |
| **[k8s-db-monitoring-lab](https://github.com/jjm14ggd-max/k8s-db-monitoring-lab)** | CloudNativePG 3-node HA declared as code (required anti-affinity, split WAL volume, standby backups), 10 DBA alerts with a runbook each, a 27-panel Grafana dashboard, and a validator that fails CI when the alert rules and the dashboard stop agreeing on a metric name. | Manifest, alert and dashboard contract checked on every push: 10 alerts (3 critical), 27 panels. Cluster bring-up is documented but was **not** executed in the sandbox — the README says so. | [![validate](https://github.com/jjm14ggd-max/k8s-db-monitoring-lab/actions/workflows/validate.yml/badge.svg)](https://github.com/jjm14ggd-max/k8s-db-monitoring-lab/actions/workflows/validate.yml) |
| **[cdc-zero-downtime-lab](https://github.com/jjm14ggd-max/cdc-zero-downtime-lab)** | PostgreSQL 16.2 logical replication CDC lab: measured replication lag, replication-slot WAL bloat and max_slot_wal_keep_size defense, a zero-downtime cutover checklist verified 5 times, plus failover (D1) and parallel apply (D2) experiments. | Cutover 5 runs, total 759–868 ms, p50 761 ms, 0 rows lost/duplicated. Experiment D scripts added (PR #1 merged); D measurements pending. | — |

## Tools

### 피클(Pickle) — 개인 AI 비서

말로 시키고, 다음에 앱을 열 때 결과를 읽는 방식으로 씁니다. 이 계정의 랩 3종과
기술 블로그 글 59편, `db-doctor` 테스트 275개가 그렇게 밤사이에 쌓였습니다.
결과는 말풍선이 아니라 파일과 커밋으로 남습니다.

초대 링크: https://pickle.com/i/8558R5LFKW5W
*(초대 링크로 가입을 마치면 나와 친구 양쪽에 사용 한도 초기화 티켓이 들어옵니다. 한도는 매일 새벽 4시 초기화.)*

### 뮤즈(Muse) — 메타의 개인 AI 에이전트

생활 잡무(쇼핑·예약·일정·메일 정리)는 이쪽에 나눠 맡깁니다. 사람마다 격리된 리눅스 가상머신과 브라우저가
배정되고, 11번가·올리브영·무신사·요기요·쏘카 같은 국내 앱과 연결됩니다.

초대 링크: https://muse.ai/join · 초대 코드: **GFS97W**
*(가입 후 48시간 이내 설정에서 코드를 입력하면 나와 친구 양쪽에 Muse 토큰 10억 개가 들어옵니다.)*

무엇을 맡기면 끝나고 어디서 내가 눌러야 하는지(쿠팡·캐치테이블 차단, 네이버 로그인 단계, 코레일 조회까지만, 결제·발송은 승인) 정리한 글:
[Muse로 일상·부업 자동화 시작하기](https://jjm14ggd-max.github.io/posts/2026-12-17-muse-daily-sidework-automation/)

### 버드(Bird) — 네이버의 개인형 AI 에이전트

국내 예약·쇼핑·일정처럼 네이버 서비스에 붙은 일은 버드에 나눠 맡깁니다.
링크로 들어가면 대기 없이 시작합니다(만 19세 이상, 본인인증된 네이버 계정).

초대 링크(1회용, 새 링크): https://bird.naver.com/invite/BIRD-H2P3R764

초대 링크(1회용, 이전 링크): https://bird.naver.com/invite/BIRD-N3SNJBWG
*(이 링크로 가입이 완료되면 저도 이용량 초기화 혜택을 받습니다. 대가성 고지입니다.)*

## Writing

**[미니데이터 — DB & AI Engineering Notes](https://jjm14ggd-max.github.io/)** · 61 posts on the failures behind the tools above:

- [AI 비서에게 부업을 맡긴 12일 — 돌아온 것, 내가 누른 것, 못 하는 것](https://jjm14ggd-max.github.io/posts/2026-12-18-pickle-sidework-12days/)

- [db-doctor: a read-only health check you can run during an incident](https://jjm14ggd-max.github.io/posts/2026-12-11-db-doctor-cli/)
- [PostgreSQL failover RTO, measured 23 times](https://jjm14ggd-max.github.io/posts/2026-12-11-pg-failover-rto/)
- [CloudNativePG on Kubernetes: what to declare and what to watch](https://jjm14ggd-max.github.io/posts/2026-12-11-k8s-cnpg-monitoring/)
- [InnoDB gap locks and the deadlock that only happens at 3 a.m.](https://jjm14ggd-max.github.io/posts/2026-12-11-innodb-gap-lock-deadlock/)

## How I work

1. **Measure, then quote.** A number I did not produce on a system I can point at is a
   rumour. Every figure in the repositories above has a run directory, a CSV and a log
   behind it — and where something was not executed (the kind cluster, the Terraform
   `apply`), the README says that too.
2. **Leave the evidence.** Raw logs, per-run folders, the script that turns them into the
   summary, and the chart generated from that CSV. If a claim cannot be re-derived from the
   repository, it is not a result yet.
3. **An alert without a runbook is decoration.** Every alert ships with what to look at
   first, what to change, and the condition that closes the page — otherwise it is noise
   that teaches people to ignore the next one.

---

<sub>Repositories here are personal engineering work under the pen name **minidata**.</sub>
