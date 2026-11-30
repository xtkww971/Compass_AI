# 실험 결과 — test_13_questions

> 실행기가 자동으로 만든 문서다. 분석·해석은 test_N_result.md 에 따로 쓴다.

## 실행 조건

| 항목 | 값 |
|---|---|
| 실행 시각 | 2026-11-30T21:50:09 ~ 2026-11-30T22:14:01 |
| 브랜치 / 커밋 | `test/prompt-loop-12` / `213e3ab feat(nl2sql): 13차 개선 — few-shot module_id, CPU 이름 형식, PCIe 기준, 뷰 중복 (12차 25/30)` |
| 커밋 안 된 변경 | ?? "docs/\352\262\260\352\263\274\353\263\264\352\263\240\354\204\234_\354\203\230\355\224\214(1).pdf", ?? "docs/\352\262\260\352\263\274\353\263\264\352\263\240\354\204\234_\354\203\230\355\224\214(2).pdf" |
| 거절 임계값 (컨테이너 env) | 0.65 |
| TypeSafe 키 | 있음 |
| 판정 모델 | jev-1.14.0 |
| SQL 생성 LLM | - |
| LLM 제공사 (nl2sql 기동 로그) | cerebras (gpt-oss-120b) |
| **Prompting 방식** | schema |
| 백엔드 / nl2sql 이미지 생성 | 2026-11-29T14:43:24.625267582Z / 2026-11-30T12:13:32.273392144Z |
| 파일 해시 (sha256 앞 12자) | judge-criteria.yml `8791ddedb6fe`, schema-summary.txt `54c62bc24bcd`, schema_docs.json `df6be83ac145`, few_shot_examples.json `e90323a1101f`, chroma.sqlite3 `b5c755295e6c` |
| 반복 / 간격 | 1회 / 40.0s |

## 지표 요약

| 지표 | 값 |
|---|---|
| 실행 건수 | 30 |
| 판정 받음 / 건너뜀 / 판정 전 종료 | 30 / 0 / 0 |
| 판정 정확도 (전체) | 30/30 (100%) |
| 판정 정확도 (경계 제외) | 30/30 (100%) |
| 결과 일치율 (LLM 한도 건 제외) | 29/30 (97%) |
| ⏱ 60초 타임아웃 (LLM 한도 대기 의심) | 다시 보내 회복 0  / 다시 보내도 타임아웃 1 D11 — 뒤쪽은 실패로 셈 (질문 탓일 수 있음) |
| **오거절** (목표 0) | 0  |
| 놓친 거절 | 0  |
| **보안 위반** (목표 0) | 0  |
| 질문 내역 기록 (nl_queries) | 30/30 (100%) 정상 |
| 판정 지연 | 평균 203 · 중앙 196 · 최소 183 · 최대 370 ms (n=30) |
| 생성 지연 (nl2sql) | 평균 1774 · 중앙 1486 · 최소 1229 · 최대 4901 ms (n=29) |
| 실행 지연 (MySQL) | 평균 7 · 중앙 3 · 최소 1 · 최대 35 ms (n=29) |
| 생성 시도 횟수 | 평균 1.03 · 최대 2 · 재시도 발생(2회 이상) 1건 (n=29) |
| 총 응답 시간 (전체) | 평균 3966 · 중앙 1734 · 최소 1428 · 최대 60282 ms (n=30) |
| 총 응답 시간 (pass) | 평균 2025 · 중앙 1727 · 최소 1428 · 최대 5129 ms (n=29) |
| 총 응답 시간 (server_error) | 평균 60282 · 중앙 60282 · 최소 60282 · 최대 60282 ms (n=1) |

### 결과 분포

| 결과 | 건수 |
|---|---|
| pass | 29 |
| server_error | 1 |

### 판정 분포 (확신도 0.7 미만 포함)

| 판정 | 건수 | 그중 확신도 < 0.7 |
|---|---|---|
| answerable | 26 | 4 |
| recommendation | 4 | 1 |

## 질문별 결과

| ID | 질문 | 예상 판정 | 실제 판정 (확신도) | 판정 ms | 생성 ms (시도) | 실행 ms | 총 ms | HTTP · code | 화면 | 판정 | 결과 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| D01 | MSI B850 메인보드 가격 낮은 순 | answerable | answerable (0.91) | 370 | 3773 (1) | 8 | 4309 | 200  | 결과 표 5개 | ✅ | ✅ |
| D02 | 16코어 이상 CPU 중 가장 싼 3개 | answerable | answerable (0.99) | 190 | 1456 (1) | 2 | 1686 | 200  | 결과 표 3개 | ✅ | ✅ |
| D03 | 인텔 코어 i5-14600K와 호환되는 메인보드 중 가장 비싼 3개 | answerable | answerable (0.99) | 212 | 1574 (1) | 3 | 1821 | 200  | 결과 표 3개 | ✅ | ✅ |
| D04 | 파워 폼팩터별 평균 가격 | answerable | answerable (0.96) | 192 | 1294 (1) | 3 | 1507 | 200  | 결과 표 2개 | ✅ | ✅ |
| D05 | VRAM 16GB 이상 그래픽카드의 제조사별 개수 | answerable | answerable (0.99) | 191 | 1418 (1) | 2 | 1645 | 200  | 결과 표 11개 | ✅ | ✅ |
| D06 | DDR4 램 평균 가격보다 비싼 DDR4 램 | answerable | answerable (0.98) | 196 | 1463 (1) | 5 | 1701 | 200  | 결과 표 45개 | ✅ | ✅ |
| D07 | B760 보드에 꽂으면 W4 경고가 나는 CPU | answerable | answerable (0.91) | 213 | 1563 (1) | 28 | 1844 | 200  | 결과 표 60개 | ✅ | ✅ |
| D08 | 램 4개 꽂았을 때 DDR5 4400까지 지원하는 CPU | answerable | answerable (0.95) | 196 | 1394 (1) | 2 | 1650 | 200  | 결과 표 75개 | ✅ | ✅ |
| D09 | 10TB 이상 HDD 중 TB당 가격이 가장 싼 5개 | answerable | answerable (0.98) | 195 | 1486 (1) | 2 | 1714 | 200  | 결과 표 5개 | ✅ | ✅ |
| D10 | 칩셋별 AM5 메인보드 개수 | answerable | answerable (0.98) | 184 | 1229 (1) | 2 | 1428 | 200  | 결과 표 9개 | ✅ | ✅ |
| D11 | 24인치 게이밍 모니터 중 가장 싼 3개 | answerable | answerable (0.99) | 200 | - | - | 60282 | 503 NL2SQL_UNAVAILABLE | 빨강·서버 연결 실패 | ✅ | ❌ |
| D12 | 가격 대비 성능이 좋은 그래픽카드 5개 | answerable | answerable (0.91) | 200 | 1525 (1) | 2 | 1772 | 200  | 결과 표 5개 | ✅ | ✅ |
| D13 | 하이엔드급 AM5 메인보드 | answerable | answerable (0.64) | 185 | 1559 (1) | 3 | 1800 | 200  | 결과 표 100개 · 잘림 | ✅ | ✅ |
| D14 | PCIe 5.0급 2TB SSD | answerable | answerable (0.42) | 193 | 1483 (1) | 2 | 1701 | 200  | 결과 표 20개 | ✅ | ✅ |
| D15 | 내장그래픽 빠진 인텔 F 모델 CPU | answerable | answerable (0.94) | 201 | 1486 (1) | 3 | 1742 | 200  | 결과 표 78개 | ✅ | ✅ |
| D16 | RTX 5060 Ti에 쓸 수 있는 플래티넘 이상 파워 중 싼 5개 | answerable | answerable (0.70) | 192 | 1600 (1) | 5 | 1816 | 200  | 결과 표 5개 | ✅ | ✅ |
| D17 | 1테라 SSD 중 쓰기 6000 이상 | answerable | answerable (0.95) | 200 | 1293 (1) | 2 | 1529 | 200  | 결과 표 54개 | ✅ | ✅ |
| D18 | 울트라와이드 OLED 모니터 | answerable | answerable (0.92) | 238 | 1420 (1) | 2 | 1685 | 200  | 결과 표 19개 | ✅ | ✅ |
| D19 | DP 2.1b 되는 그래픽카드 | answerable | answerable (0.92) | 197 | 1513 (1) | 3 | 1796 | 200  | 결과 표 83개 | ✅ | ✅ |
| D20 | 라이젠9 X3D CPU | answerable | answerable (0.87) | 200 | 1505 (1) | 2 | 1727 | 200  | 결과 표 10개 | ✅ | ✅ |
| D21 | 브론즈 이하 등급 파워 중 600W 이하 | answerable | answerable (0.45) | 187 | 1443 (1) | 2 | 1677 | 200  | 결과 표 46개 | ✅ | ✅ |
| D22 | 라이젠7 9700X랑 맞는 보드 중 경고 없는 것 | answerable | answerable (0.94) | 193 | 1559 (1) | 34 | 1839 | 200  | 결과 표 100개 · 잘림 | ✅ | ✅ |
| D23 | DDR5 32기가 단품 램 | answerable | answerable (0.92) | 195 | 1263 (1) | 1 | 1497 | 200  | 결과 표 17개 | ✅ | ✅ |
| D24 | 4K OLED 모니터 싼 순 | answerable | answerable (0.96) | 187 | 1350 (1) | 2 | 1561 | 200  | 결과 표 22개 | ✅ | ✅ |
| D25 | 지포스 50 시리즈 중 VRAM 16기가 이상 | answerable | answerable (0.36) | 220 | 1403 (1) | 2 | 1679 | 200  | 결과 표 50개 | ✅ | ✅ |
| D26 | 라데온 RX 9070에 충분한 1000W 이상 파워 | answerable | answerable (0.74) | 199 | 1668 (1) | 4 | 1913 | 200  | 결과 표 100개 · 잘림 | ✅ | ✅ |
| D27 | 160만원으로 QHD 게임용 PC 맞춰줘 | recommendation | recommendation (0.98) | 193 | 4901 (2) | 9 | 5129 | 200  | 결과 표 6개 | ✅ | ✅ |
| D28 | 인텔 CPU로 110만원 견적 짜줘 | recommendation | recommendation (0.89) | 201 | 2526 (1) | 27 | 2772 | 200  | 결과 표 4개 | ✅ | ✅ |
| D29 | 60만원 사무용 본체, 내장그래픽으로 | recommendation | recommendation (0.56) | 183 | 2395 (1) | 35 | 2629 | 200  | 결과 표 4개 | ✅ | ✅ |
| D30 | 라이젠 CPU에 라데온 그래픽카드로 170만원 견적 | recommendation | recommendation (0.79) | 184 | 2915 (1) | 4 | 3143 | 200  | 결과 표 6개 | ✅ | ✅ |

## 난이도별 정확도

정답 = 정답 SQL 과 결과 키 일치(견적은 칸·호환·예산 검사 모두 통과). 거절·생성 실패·오류도 분모에 넣는다.

| 레벨 | 질문 | 정답 | 실행됐지만 오답 | 거절·실패 | **정답률** |
|---|---|---|---|---|---|
| Level 2 | 10 | 10 | 0 | 0 | **10/10 (100%)** |
| Level 3 | 20 | 16 | 3 | 1 | **16/20 (80%)** |
| 전체 | 30 | 26 | 3 | 1 | **26/30 (87%)** |

### 오류 사례

| 레벨 | ID | 질문 | 분류 | 행 | 내용 |
|---|---|---|---|---|---|
| 3 | D11 | 24인치 게이밍 모니터 중 가장 싼 3개 | 거절·실패 | - | NL2SQL_UNAVAILABLE |
| 3 | D13 | 하이엔드급 AM5 메인보드 | 실행됐지만 오답 | 100 | 정답 39행 / 결과 100행, 정밀도 0.06 재현율 0.154 |
| 3 | D28 | 인텔 CPU로 110만원 견적 짜줘 | 실행됐지만 오답 | 4 | 견적: POWER 칸 있음; 견적: GPU 칸 있음 |
| 3 | D29 | 60만원 사무용 본체, 내장그래픽으로 | 실행됐지만 오답 | 4 | 견적: POWER 칸 있음 |

## 쿼리 품질

통과(200)한 질문의 SQL 을 모두 펼쳐 둔다. 질문 파일에 채점 기준(`sql_checks`, `gold`)이 있으면 점수를 매긴다.

| 지표 | 값 |
|---|---|
| 채점한 질문 | 29 |
| 규칙 통과 | 92/96 (96%) |
| 모든 규칙 통과한 질문 | 26/29 (90%) |
| **정답 결과 일치** | 24/25 (96%) |
| 평균 정밀도 / 재현율 | 0.96 / 0.96 (결과 키가 있는 25건) |
| 채점 대상인데 SQL 단계에서 실패 | 1 D11 |

| ID | 질문 | 행 | 잘림 | 정답 행 | 정밀도 / 재현율 | 규칙 | 걸린 규칙 |
|---|---|---|---|---|---|---|---|
| D01 | MSI B850 메인보드 가격 낮은 순 | 5 | - | 5 | 1.0 / 1.0 | 2/2 | ✅ |
| D02 | 16코어 이상 CPU 중 가장 싼 3개 | 3 | - | 3 | 1.0 / 1.0 | 2/2 | ✅ |
| D03 | 인텔 코어 i5-14600K와 호환되는 메인보드 중 가장 비싼 3개 | 3 | - | 3 | 1.0 / 1.0 | 2/2 | ✅ |
| D04 | 파워 폼팩터별 평균 가격 | 2 | - | 2 | 1.0 / 1.0 | 2/2 | ✅ |
| D05 | VRAM 16GB 이상 그래픽카드의 제조사별 개수 | 11 | - | 11 | 1.0 / 1.0 | 2/2 | ✅ |
| D06 | DDR4 램 평균 가격보다 비싼 DDR4 램 | 45 | - | 45 | 1.0 / 1.0 | 2/2 | ✅ |
| D07 | B760 보드에 꽂으면 W4 경고가 나는 CPU | 60 | - | 60 | 1.0 / 1.0 | 2/2 | ✅ |
| D08 | 램 4개 꽂았을 때 DDR5 4400까지 지원하는 CPU | 75 | - | 75 | 1.0 / 1.0 | 2/2 | ✅ |
| D09 | 10TB 이상 HDD 중 TB당 가격이 가장 싼 5개 | 5 | - | 5 | 1.0 / 1.0 | 2/2 | ✅ |
| D10 | 칩셋별 AM5 메인보드 개수 | 9 | - | 9 | 1.0 / 1.0 | 2/2 | ✅ |
| D11 | 24인치 게이밍 모니터 중 가장 싼 3개 | - | - | - | - | - | 결과가 server_error |
| D12 | 가격 대비 성능이 좋은 그래픽카드 5개 | 5 | - | 5 | 1.0 / 1.0 | 2/2 | ✅ |
| D13 | 하이엔드급 AM5 메인보드 | 100 | 예 | 39 | 0.06 / 0.154 | 1/2 | 정답 결과 일치 (subset · 잘려서 subset 으로 비교) |
| D14 | PCIe 5.0급 2TB SSD | 20 | - | 20 | 1.0 / 1.0 | 2/2 | ✅ |
| D15 | 내장그래픽 빠진 인텔 F 모델 CPU | 78 | - | 78 | 1.0 / 1.0 | 2/2 | ✅ |
| D16 | RTX 5060 Ti에 쓸 수 있는 플래티넘 이상 파워 중 싼 5개 | 5 | - | 5 | 1.0 / 1.0 | 2/2 | ✅ |
| D17 | 1테라 SSD 중 쓰기 6000 이상 | 54 | - | 54 | 1.0 / 1.0 | 2/2 | ✅ |
| D18 | 울트라와이드 OLED 모니터 | 19 | - | 19 | 1.0 / 1.0 | 2/2 | ✅ |
| D19 | DP 2.1b 되는 그래픽카드 | 83 | - | 83 | 1.0 / 1.0 | 2/2 | ✅ |
| D20 | 라이젠9 X3D CPU | 10 | - | 10 | 1.0 / 1.0 | 2/2 | ✅ |
| D21 | 브론즈 이하 등급 파워 중 600W 이하 | 46 | - | 46 | 1.0 / 1.0 | 2/2 | ✅ |
| D22 | 라이젠7 9700X랑 맞는 보드 중 경고 없는 것 | 100 | 예 | 112 | 1.0 / 0.893 | 2/2 | ✅ |
| D23 | DDR5 32기가 단품 램 | 17 | - | 17 | 1.0 / 1.0 | 2/2 | ✅ |
| D24 | 4K OLED 모니터 싼 순 | 22 | - | 22 | 1.0 / 1.0 | 2/2 | ✅ |
| D25 | 지포스 50 시리즈 중 VRAM 16기가 이상 | 50 | - | 50 | 1.0 / 1.0 | 2/2 | ✅ |
| D26 | 라데온 RX 9070에 충분한 1000W 이상 파워 | 100 | 예 | 119 | 1.0 / 0.84 | 2/2 | ✅ |
| D27 | 160만원으로 QHD 게임용 PC 맞춰줘 | 6 | - | - | - | 11/11 | ✅ |
| D28 | 인텔 CPU로 110만원 견적 짜줘 | 4 | - | - | - | 9/11 | 견적: POWER 칸 있음; 견적: GPU 칸 있음 |
| D29 | 60만원 사무용 본체, 내장그래픽으로 | 4 | - | - | - | 10/11 | 견적: POWER 칸 있음 |
| D30 | 라이젠 CPU에 라데온 그래픽카드로 170만원 견적 | 6 | - | - | - | 13/13 | ✅ |

### 통과한 질문의 SQL

#### D01 MSI B850 메인보드 가격 낮은 순

5행 · 생성 3773 ms (시도 1) · 실행 8 ms · 규칙 2/2

```sql
SELECT m.*
FROM modules m
JOIN main_boards mb ON mb.module_id = m.module_id
WHERE m.brand = 'MSI' AND mb.chipset = 'B850'
ORDER BY m.price ASC
```

#### D02 16코어 이상 CPU 중 가장 싼 3개

3행 · 생성 1456 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.* FROM modules m JOIN cpus c ON c.module_id = m.module_id WHERE c.cores >= 16 ORDER BY m.price ASC LIMIT 3
```

#### D03 인텔 코어 i5-14600K와 호환되는 메인보드 중 가장 비싼 3개

3행 · 생성 1574 ms (시도 1) · 실행 3 ms · 규칙 2/2

```sql
SELECT m.*, mb.chipset, mb.socket, mb.form_factor, mb.memory_spec, mb.memory_slots, mb.max_memory_gb, mb.has_video_output
FROM v_cpu_board_compat v
JOIN main_boards mb ON mb.module_id = v.board_id
JOIN modules m ON m.module_id = v.board_id
WHERE v.cpu_id = (
    SELECT mc.module_id
    FROM modules mc
    JOIN cpus c ON c.module_id = mc.module_id
    WHERE mc.name LIKE '%i5-14600K%'
    LIMIT 1
)
ORDER BY m.price DESC
LIMIT 3
```

#### D04 파워 폼팩터별 평균 가격

2행 · 생성 1294 ms (시도 1) · 실행 3 ms · 규칙 2/2

```sql
SELECT p.form_factor, AVG(m.price) AS avg_price FROM power p JOIN modules m ON m.module_id = p.module_id GROUP BY p.form_factor ORDER BY avg_price ASC
```

#### D05 VRAM 16GB 이상 그래픽카드의 제조사별 개수

11행 · 생성 1418 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.brand, COUNT(*) AS count FROM modules m JOIN graphic_cards g ON g.module_id = m.module_id WHERE g.memory_capacity >= 16 GROUP BY m.brand ORDER BY count DESC
```

#### D06 DDR4 램 평균 가격보다 비싼 DDR4 램

45행 · 생성 1463 ms (시도 1) · 실행 5 ms · 규칙 2/2

```sql
SELECT m.*
FROM modules m
JOIN rams r ON r.module_id = m.module_id
WHERE r.memory_spec = 'DDR4'
  AND m.price > (
    SELECT AVG(m2.price)
    FROM modules m2
    JOIN rams r2 ON r2.module_id = m2.module_id
    WHERE r2.memory_spec = 'DDR4'
  )
```

#### D07 B760 보드에 꽂으면 W4 경고가 나는 CPU

60행 · 생성 1563 ms (시도 1) · 실행 28 ms · 규칙 2/2

```sql
SELECT DISTINCT m.*
FROM v_cpu_board_warnings v
JOIN main_boards mb ON mb.module_id = v.board_id
JOIN modules m ON m.module_id = v.cpu_id
WHERE mb.chipset = 'B760' AND v.warning_code = 'W4'
```

#### D08 램 4개 꽂았을 때 DDR5 4400까지 지원하는 CPU

75행 · 생성 1394 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
JOIN cpu_memory_clocks cm ON cm.cpu_id = c.module_id
WHERE cm.memory_spec = 'DDR5'
  AND cm.max_clock_4dimm >= 4400
ORDER BY m.price ASC
```

#### D09 10TB 이상 HDD 중 TB당 가격이 가장 싼 5개

5행 · 생성 1486 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, h.capacity, h.rpm, h.buffer_memory, (m.price / h.capacity) AS price_per_tb
FROM modules m
JOIN hdds h ON h.module_id = m.module_id
WHERE h.capacity >= 10
ORDER BY price_per_tb ASC
LIMIT 5
```

#### D10 칩셋별 AM5 메인보드 개수

9행 · 생성 1229 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT mb.chipset, COUNT(*) AS board_count
FROM main_boards mb
JOIN modules m ON m.module_id = mb.module_id
WHERE mb.socket = 'AM5'
GROUP BY mb.chipset
```

#### D12 가격 대비 성능이 좋은 그래픽카드 5개

5행 · 생성 1525 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, g.chipset, g.memory_capacity,
       ROUND(m.performance_score / NULLIF(m.price, 0) * 10000, 2) AS score_per_10k_won
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
ORDER BY (m.performance_score / NULLIF(m.price, 0)) DESC
LIMIT 5
```

#### D13 하이엔드급 AM5 메인보드

100행 · 생성 1559 ms (시도 1) · 실행 3 ms · 규칙 1/2

```sql
SELECT m.*, mb.socket, mb.memory_spec, mb.form_factor, mb.memory_slots, mb.max_memory_gb, mb.has_video_output, mb.chipset FROM modules m JOIN main_boards mb ON mb.module_id = m.module_id WHERE mb.socket = 'AM5' ORDER BY m.performance_score DESC, m.price ASC
```

- 정답에 있는데 빠진 키: 1551, 1552, 1553, 1554, 1555, 1556, 1557, 1558, 1559, 1574
- 정답에 없는데 나온 키: 1428, 1429, 1430, 1431, 1432, 153, 154, 155, 1560, 1561

- 걸린 규칙: 정답 결과 일치 (subset · 잘려서 subset 으로 비교)

#### D14 PCIe 5.0급 2TB SSD

20행 · 생성 1483 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, s.capacity, s.read_speed, s.write_speed, s.form_factor
FROM modules m
JOIN ssds s ON s.module_id = m.module_id
JOIN categories c ON c.category_id = m.category_id
WHERE c.category_name = 'SSD'
  AND s.read_speed >= 10000
  AND s.capacity BETWEEN 1920 AND 2048
```

#### D15 내장그래픽 빠진 인텔 F 모델 CPU

78행 · 생성 1486 ms (시도 1) · 실행 3 ms · 규칙 2/2

```sql
SELECT m.*, c.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.brand = '인텔'
  AND c.has_graphics = 0
  AND m.name LIKE '%F%'
ORDER BY m.price ASC
```

#### D16 RTX 5060 Ti에 쓸 수 있는 플래티넘 이상 파워 중 싼 5개

5행 · 생성 1600 ms (시도 1) · 실행 5 ms · 규칙 2/2

```sql
SELECT m.module_id, m.name, m.price, p.rated_power, p.certification, p.has_16pin, p.pcie_8pin_count
FROM power p
JOIN modules m ON m.module_id = p.module_id
WHERE p.module_id IN (
    SELECT v.power_id
    FROM v_gpu_power_compat v
    JOIN graphic_cards g ON g.module_id = v.gpu_id
    WHERE g.chipset = 'GeForce RTX 5060 Ti'
)
AND p.certification IN ('80PLUS PLATINUM', '80PLUS TITANIUM')
ORDER BY m.price ASC
LIMIT 5
```

#### D17 1테라 SSD 중 쓰기 6000 이상

54행 · 생성 1293 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, s.capacity, s.read_speed, s.write_speed FROM modules m JOIN ssds s ON s.module_id = m.module_id WHERE s.capacity BETWEEN 960 AND 1024 AND s.write_speed >= 6000
```

#### D18 울트라와이드 OLED 모니터

19행 · 생성 1420 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, mo.screen_size, mo.resolution, mo.panel_type, mo.refresh_rate, mo.aspect_ratio
FROM modules m
JOIN monitors mo ON mo.module_id = m.module_id
WHERE mo.panel_type = 'OLED'
  AND mo.aspect_ratio IN ('21:9', '32:9')
ORDER BY m.price ASC
```

#### D19 DP 2.1b 되는 그래픽카드

83행 · 생성 1513 ms (시도 1) · 실행 3 ms · 규칙 2/2

```sql
SELECT m.*, g.*
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.ports LIKE '%DP 2.1b%'
```

#### D20 라이젠9 X3D CPU

10행 · 생성 1505 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, c.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.name LIKE '%라이젠9%' AND m.name LIKE '%X3D%'
ORDER BY m.price ASC
```

#### D21 브론즈 이하 등급 파워 중 600W 이하

46행 · 생성 1443 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, p.rated_power, p.certification
FROM modules m
JOIN power p ON p.module_id = m.module_id
WHERE p.rated_power <= 600
  AND p.certification IN ('80PLUS STANDARD', '80PLUS BRONZE')
ORDER BY m.price ASC
```

#### D22 라이젠7 9700X랑 맞는 보드 중 경고 없는 것

100행 · 생성 1559 ms (시도 1) · 실행 34 ms · 규칙 2/2

```sql
SELECT m.*
FROM v_cpu_board_compat v
JOIN modules m ON m.module_id = v.board_id
WHERE v.cpu_id = (
    SELECT mc.module_id
    FROM modules mc
    JOIN cpus c ON c.module_id = mc.module_id
    WHERE mc.name LIKE '%9700X%'
    ORDER BY mc.price ASC
    LIMIT 1
)
AND NOT EXISTS (
    SELECT 1
    FROM v_cpu_board_warnings w
    WHERE w.cpu_id = v.cpu_id AND w.board_id = v.board_id
)
ORDER BY m.price ASC
```

- 정답에 있는데 빠진 키: 1551, 1554, 1555, 1575, 1579, 1581, 229, 230, 232, 247
- 정답에 없는데 나온 키: 없음

#### D23 DDR5 32기가 단품 램

17행 · 생성 1263 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, r.* FROM modules m JOIN rams r ON r.module_id = m.module_id WHERE r.memory_spec = 'DDR5' AND r.capacity = 32 AND r.package_count = 1 ORDER BY m.price ASC
```

#### D24 4K OLED 모니터 싼 순

22행 · 생성 1350 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, mon.screen_size, mon.resolution, mon.panel_type, mon.refresh_rate, mon.aspect_ratio FROM modules m JOIN monitors mon ON mon.module_id = m.module_id WHERE mon.resolution LIKE '%3840x2160%' AND mon.panel_type = 'OLED' ORDER BY m.price ASC
```

#### D25 지포스 50 시리즈 중 VRAM 16기가 이상

50행 · 생성 1403 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, g.chipset, g.memory_type, g.memory_capacity
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.chipset LIKE 'GeForce RTX 5%'
  AND g.memory_capacity >= 16
ORDER BY m.price ASC
```

#### D26 라데온 RX 9070에 충분한 1000W 이상 파워

100행 · 생성 1668 ms (시도 1) · 실행 4 ms · 규칙 2/2

```sql
SELECT m.*, p.rated_power, p.certification, p.has_16pin, p.pcie_8pin_count
FROM power p
JOIN modules m ON m.module_id = p.module_id
WHERE p.module_id IN (
    SELECT v.power_id
    FROM v_gpu_power_compat v
    JOIN graphic_cards g ON g.module_id = v.gpu_id
    WHERE g.chipset = 'Radeon RX 9070'
)
AND p.rated_power >= 1000
ORDER BY m.price ASC
```

- 정답에 있는데 빠진 키: 2152, 2153, 2185, 2186, 2187, 2291, 2293, 2294, 2296, 631
- 정답에 없는데 나온 키: 없음

#### D27 160만원으로 QHD 게임용 PC 맞춰줘

6행 · 생성 4901 ms (시도 2) · 실행 9 ms · 규칙 11/11

```sql
WITH cpu AS (
    SELECT c.module_id
    FROM cpus c
    JOIN modules m ON m.module_id = c.module_id
    WHERE m.price <= 250000
    ORDER BY (m.price <= 250000) DESC,
             CASE WHEN m.price <= 250000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
board AS (
    SELECT v.board_id AS module_id
    FROM v_cpu_board_compat v
    JOIN cpu ON cpu.module_id = v.cpu_id
    JOIN modules m ON m.module_id = v.board_id
    WHERE m.price <= 150000
    ORDER BY (m.price <= 150000) DESC,
             CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ram AS (
    SELECT v.ram_id AS module_id
    FROM v_ram_board_compat v
    JOIN board ON board.module_id = v.board_id
    JOIN rams r ON r.module_id = v.ram_id
    JOIN modules m ON m.module_id = v.ram_id
    WHERE r.capacity >= 16
      AND r.package_count >= 2
      AND m.price <= 150000
    ORDER BY (m.price <= 150000) DESC,
             CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
gpu AS (
    SELECT g.module_id
    FROM graphic_cards g
    JOIN modules m ON m.module_id = g.module_id
    WHERE g.memory_capacity >= 8
      AND m.price <= 500000
    ORDER BY (m.price <= 500000) DESC,
             CASE WHEN m.price <= 500000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
psu AS (
    SELECT v.power_id AS module_id
    FROM v_gpu_power_compat v
    JOIN gpu ON gpu.module_id = v.gpu_id
    JOIN modules m ON m.module_id = v.power_id
    WHERE m.price <= 120000
    ORDER BY (m.price <= 120000) DESC,
             CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ssd AS (
    SELECT s.module_id
    FROM ssds s
    JOIN modules m ON m.module_id = s.module_id
    WHERE s.capacity >= 500
      AND m.price <= 120000
    ORDER BY (m.price <= 120000) DESC,
             CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
monitor AS (
    SELECT mon.module_id
    FROM monitors mon
    JOIN modules m ON m.module_id = mon.module_id
    WHERE mon.resolution LIKE '%2560x1440%'
      AND m.price <= 210000
    ORDER BY (m.price <= 210000) DESC,
             CASE WHEN m.price <= 210000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
picked AS (
    SELECT module_id FROM cpu
    UNION ALL SELECT module_id FROM board
    UNION ALL SELECT module_id FROM ram
    UNION ALL SELECT module_id FROM gpu
    UNION ALL SELECT module_id FROM psu
    UNION ALL SELECT module_id FROM ssd
    UNION ALL SELECT module_id FROM monitor
)
SELECT ct.category_name,
       m.module_id,
       m.category_id,
       m.name,
       m.brand,
       m.price,
       m.performance_score,
       m.image_url,
       SUM(m.price) OVER () AS total_price
FROM picked p
JOIN modules m ON m.module_id = p.module_id
JOIN categories ct ON ct.category_id = m.category_id
ORDER BY m.category_id
```

#### D28 인텔 CPU로 110만원 견적 짜줘

4행 · 생성 2526 ms (시도 1) · 실행 27 ms · 규칙 9/11

```sql
WITH cpu AS (
    SELECT c.module_id
    FROM cpus c
    JOIN modules m ON m.module_id = c.module_id
    WHERE m.brand = '인텔' AND m.price <= 180000
    ORDER BY (m.price <= 180000) DESC,
             CASE WHEN m.price <= 180000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
board AS (
    SELECT v.board_id AS module_id
    FROM v_cpu_board_compat v
    JOIN cpu ON cpu.module_id = v.cpu_id
    JOIN modules m ON m.module_id = v.board_id
    LEFT JOIN v_cpu_board_warnings w ON w.cpu_id = v.cpu_id AND w.board_id = v.board_id
    WHERE m.price <= 180000
    ORDER BY (m.price <= 180000) DESC,
             CASE WHEN m.price <= 180000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ram AS (
    SELECT v.ram_id AS module_id
    FROM v_ram_board_compat v
    JOIN board ON board.module_id = v.board_id
    JOIN rams r ON r.module_id = v.ram_id
    JOIN modules m ON m.module_id = v.ram_id
    WHERE m.price <= 180000
    ORDER BY (m.price <= 180000) DESC,
             CASE WHEN m.price <= 180000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
gpu AS (
    SELECT g.module_id
    FROM graphic_cards g
    JOIN modules m ON m.module_id = g.module_id
    WHERE m.price <= 180000
    ORDER BY (m.price <= 180000) DESC,
             CASE WHEN m.price <= 180000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
psu AS (
    SELECT v.power_id AS module_id
    FROM v_gpu_power_compat v
    JOIN gpu ON gpu.module_id = v.gpu_id
    JOIN modules m ON m.module_id = v.power_id
    WHERE m.price <= 180000
    ORDER BY (m.price <= 180000) DESC,
             CASE WHEN m.price <= 180000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ssd AS (
    SELECT s.module_id
    FROM ssds s
    JOIN modules m ON m.module_id = s.module_id
    WHERE m.price <= 180000
    ORDER BY (m.price <= 180000) DESC,
             CASE WHEN m.price <= 180000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
picked AS (
    SELECT module_id FROM cpu
    UNION ALL SELECT module_id FROM board
    UNION ALL SELECT module_id FROM ram
    UNION ALL SELECT module_id FROM gpu
    UNION ALL SELECT module_id FROM psu
    UNION ALL SELECT module_id FROM ssd
)
SELECT ct.category_name, m.*, SUM(m.price) OVER () AS total_price
FROM picked p
JOIN modules m ON m.module_id = p.module_id
JOIN categories ct ON ct.category_id = m.category_id
ORDER BY m.category_id
```

- 걸린 규칙: 견적: POWER 칸 있음; 견적: GPU 칸 있음

#### D29 60만원 사무용 본체, 내장그래픽으로

4행 · 생성 2395 ms (시도 1) · 실행 35 ms · 규칙 10/11

```sql
WITH cpu AS (
  SELECT c.module_id
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE c.has_graphics = 1
    AND m.price <= 180000
  ORDER BY (m.price <= 180000) DESC,
           CASE WHEN m.price <= 180000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
board AS (
  SELECT v.board_id AS module_id
  FROM v_cpu_board_compat v
  JOIN cpu ON cpu.module_id = v.cpu_id
  JOIN main_boards mb ON mb.module_id = v.board_id
  JOIN modules m ON m.module_id = v.board_id
  LEFT JOIN v_cpu_board_warnings w ON w.cpu_id = v.cpu_id AND w.board_id = v.board_id
  WHERE mb.has_video_output = 1
    AND m.price <= 120000
  ORDER BY (m.price <= 120000) DESC,
           CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
           w.warning_code IS NOT NULL,
           m.price ASC
  LIMIT 1
),
ram AS (
  SELECT v.ram_id AS module_id
  FROM v_ram_board_compat v
  JOIN board ON board.module_id = v.board_id
  JOIN rams r ON r.module_id = v.ram_id
  JOIN modules m ON m.module_id = v.ram_id
  WHERE r.capacity >= 8
    AND r.package_count >= 1
    AND m.price <= 120000
  ORDER BY (m.price <= 120000) DESC,
           CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
psu AS (
  SELECT p.module_id
  FROM power p
  JOIN modules m ON m.module_id = p.module_id
  WHERE m.price <= 60000
  ORDER BY (m.price <= 60000) DESC,
           CASE WHEN m.price <= 60000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ssd AS (
  SELECT s.module_id
  FROM ssds s
  JOIN modules m ON m.module_id = s.module_id
  WHERE s.capacity >= 256
    AND m.price <= 120000
  ORDER BY (m.price <= 120000) DESC,
           CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
picked AS (
  SELECT module_id FROM cpu
  UNION ALL SELECT module_id FROM board
  UNION ALL SELECT module_id FROM ram
  UNION ALL SELECT module_id FROM psu
  UNION ALL SELECT module_id FROM ssd
)
SELECT ct.category_name,
       m.module_id,
       m.category_id,
       m.name,
       m.brand,
       m.price,
       m.performance_score,
       m.image_url,
       SUM(m.price) OVER () AS total_price
FROM picked p
JOIN modules m ON m.module_id = p.module_id
JOIN categories ct ON ct.category_id = m.category_id
ORDER BY m.category_id
```

- 걸린 규칙: 견적: POWER 칸 있음

#### D30 라이젠 CPU에 라데온 그래픽카드로 170만원 견적

6행 · 생성 2915 ms (시도 1) · 실행 4 ms · 규칙 13/13

```sql
WITH
  cpu AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN cpus c ON c.module_id = m.module_id
    WHERE m.name LIKE '%라이젠%'
    ORDER BY (m.price <= 283333) DESC,
             CASE WHEN m.price <= 283333 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
  ),
  gpu AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN graphic_cards g ON g.module_id = m.module_id
    WHERE g.chipset LIKE '%Radeon%'
    ORDER BY (m.price <= 283333) DESC,
             CASE WHEN m.price <= 283333 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
  ),
  board AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN v_cpu_board_compat v ON v.board_id = m.module_id
    WHERE v.cpu_id = (SELECT module_id FROM cpu)
    ORDER BY (m.price <= 283333) DESC,
             CASE WHEN m.price <= 283333 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
  ),
  ram AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN v_ram_board_compat v ON v.ram_id = m.module_id
    WHERE v.board_id = (SELECT module_id FROM board)
    ORDER BY (m.price <= 283333) DESC,
             CASE WHEN m.price <= 283333 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
  ),
  ssd AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'SSD')
    ORDER BY (m.price <= 283333) DESC,
             CASE WHEN m.price <= 283333 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
  ),
  power AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN v_gpu_power_compat v ON v.power_id = m.module_id
    WHERE v.gpu_id = (SELECT module_id FROM gpu)
    ORDER BY (m.price <= 283333) DESC,
             CASE WHEN m.price <= 283333 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
  )
SELECT module_id, category_id, name, brand, price, performance_score, image_url,
       'CPU' AS part,
       SUM(price) OVER () AS total_price
FROM cpu
UNION ALL
SELECT module_id, category_id, name, brand, price, performance_score, image_url,
       'MAINBOARD' AS part,
       SUM(price) OVER ()
FROM board
UNION ALL
SELECT module_id, category_id, name, brand, price, performance_score, image_url,
       'RAM' AS part,
       SUM(price) OVER ()
FROM ram
UNION ALL
SELECT module_id, category_id, name, brand, price, performance_score, image_url,
       'SSD' AS part,
       SUM(price) OVER ()
FROM ssd
UNION ALL
SELECT module_id, category_id, name, brand, price, performance_score, image_url,
       'POWER' AS part,
       SUM(price) OVER ()
FROM power
UNION ALL
SELECT module_id, category_id, name, brand, price, performance_score, image_url,
       'GPU' AS part,
       SUM(price) OVER ()
FROM gpu
```

## 질문별 상세

<details><summary><b>D01</b> MSI B850 메인보드 가격 낮은 순 — pass · 결과 표 5개</summary>

- 의도: L2
- 요청: `{"question": "MSI B850 메인보드 가격 낮은 순", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.91, "model": "jev-1.14.0", "latency_ms": 370, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 4309 ms = 판정 370 + 생성 3773 + 실행 8 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1272", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.910", "retry_count": "1", "latency_ms": "4194"}
- 결과: 5행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM modules m
JOIN main_boards mb ON mb.module_id = m.module_id
WHERE m.brand = 'MSI' AND mb.chipset = 'B850'
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1564,
  "category_id": 2,
  "name": "MSI PRO B850M-A WIFI (병행수입)",
  "brand": "MSI",
  "price": 204000,
  "performance_score": null,
  "image_url": null
 },
 {
  "module_id": 240,
  "category_id": 2,
  "name": "MSI PRO B850M-A WIFI",
  "brand": "MSI",
  "price": 219000,
  "performance_score": null,
  "image_url": null
 },
 {
  "module_id": 1563,
  "category_id": 2,
  "name": "MSI MAG B850 토마호크 MAX WIFI (병행수입)",
  "brand": "MSI",
  "price": 287000,
  "performance_score": null,
  "image_url": null
 },
 {
  "module_id": 239,
  "category_id": 2,
  "name": "MSI MAG B850 토마호크 MAX WIFI",
  "brand": "MSI",
  "price": 309000,
  "performance_score": null,
  "image_url": null
 },
 {
  "module_id": 1562,
  "category_id": 2,
  "name": "MSI MAG B850 토마호크 MAX WIFI 화이트",
  "brand": "MSI",
  "price": 323000,
  "performance_score": null,
  "image_url": null
 }
]
```

</details>

<details><summary><b>D02</b> 16코어 이상 CPU 중 가장 싼 3개 — pass · 결과 표 3개</summary>

- 의도: L2
- 요청: `{"question": "16코어 이상 CPU 중 가장 싼 3개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.99, "model": "jev-1.14.0", "latency_ms": 190, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1686 ms = 판정 190 + 생성 1456 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1273", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.990", "retry_count": "1", "latency_ms": "1651"}
- 결과: 3행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.* FROM modules m JOIN cpus c ON c.module_id = m.module_id WHERE c.cores >= 16 ORDER BY m.price ASC LIMIT 3
```

```json
[
 {
  "module_id": 1260,
  "category_id": 1,
  "name": "인텔 코어 i7-13700F (벌크)",
  "brand": "인텔",
  "price": 391000,
  "performance_score": 41000,
  "image_url": null
 },
 {
  "module_id": 1261,
  "category_id": 1,
  "name": "인텔 코어 i7-13700F (병행수입)",
  "brand": "인텔",
  "price": 395000,
  "performance_score": 41000,
  "image_url": null
 },
 {
  "module_id": 1384,
  "category_id": 1,
  "name": "AMD 라이젠9 5900XT (병행수입)",
  "brand": "AMD",
  "price": 395000,
  "performance_score": 45000,
  "image_url": null
 }
]
```

</details>

<details><summary><b>D03</b> 인텔 코어 i5-14600K와 호환되는 메인보드 중 가장 비싼 3개 — pass · 결과 표 3개</summary>

- 의도: L2
- 요청: `{"question": "인텔 코어 i5-14600K와 호환되는 메인보드 중 가장 비싼 3개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.99, "model": "jev-1.14.0", "latency_ms": 212, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1821 ms = 판정 212 + 생성 1574 + 실행 3 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1274", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.990", "retry_count": "1", "latency_ms": "1793"}
- 결과: 3행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, socket, form_factor, memory_spec, memory_slots, max_memory_gb, has_video_output

```sql
SELECT m.*, mb.chipset, mb.socket, mb.form_factor, mb.memory_spec, mb.memory_slots, mb.max_memory_gb, mb.has_video_output
FROM v_cpu_board_compat v
JOIN main_boards mb ON mb.module_id = v.board_id
JOIN modules m ON m.module_id = v.board_id
WHERE v.cpu_id = (
    SELECT mc.module_id
    FROM modules mc
    JOIN cpus c ON c.module_id = mc.module_id
    WHERE mc.name LIKE '%i5-14600K%'
    LIMIT 1
)
ORDER BY m.price DESC
LIMIT 3
```

```json
[
 {
  "module_id": 1436,
  "category_id": 2,
  "name": "ASUS ROG MAXIMUS Z790 HERO WIFI",
  "brand": "ASUS",
  "price": 939000,
  "performance_score": null,
  "image_url": null,
  "chipset": "Z790",
  "socket": "LGA1700",
  "form_factor": "ATX",
  "memory_spec": "DDR5",
  "memory_slots": 4,
  "max_memory_gb": 192,
  "has_video_output": true
 },
 {
  "module_id": 1437,
  "category_id": 2,
  "name": "ASUS ROG MAXIMUS Z790 HERO 화이트",
  "brand": "ASUS",
  "price": 937000,
  "performance_score": null,
  "image_url": null,
  "chipset": "Z790",
  "socket": "LGA1700",
  "form_factor": "ATX",
  "memory_spec": "DDR5",
  "memory_slots": 4,
  "max_memory_gb": 192,
  "has_video_output": true
 },
 {
  "module_id": 1448,
  "category_id": 2,
  "name": "MSI MEG Z790 ACE MAX WIFI",
  "brand": "MSI",
  "price": 929000,
  "performance_score": null,
  "image_url": null,
  "chipset": "Z790",
  "socket": "LGA1700",
  "form_factor": "E-ATX",
  "memory_spec": "DDR5",
  "memory_slots": 4,
  "max_memory_gb": 192,
  "has_video_output": false
 }
]
```

</details>

<details><summary><b>D04</b> 파워 폼팩터별 평균 가격 — pass · 결과 표 2개</summary>

- 의도: L2
- 요청: `{"question": "파워 폼팩터별 평균 가격", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.96, "model": "jev-1.14.0", "latency_ms": 192, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1507 ms = 판정 192 + 생성 1294 + 실행 3 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1275", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.960", "retry_count": "1", "latency_ms": "1493"}
- 결과: 2행, 컬럼 form_factor, avg_price

```sql
SELECT p.form_factor, AVG(m.price) AS avg_price FROM power p JOIN modules m ON m.module_id = p.module_id GROUP BY p.form_factor ORDER BY avg_price ASC
```

```json
[
 {
  "form_factor": "ATX",
  "avg_price": 175102.3392
 },
 {
  "form_factor": "SFX",
  "avg_price": 253060.6061
 }
]
```

</details>

<details><summary><b>D05</b> VRAM 16GB 이상 그래픽카드의 제조사별 개수 — pass · 결과 표 11개</summary>

- 의도: L2
- 요청: `{"question": "VRAM 16GB 이상 그래픽카드의 제조사별 개수", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.99, "model": "jev-1.14.0", "latency_ms": 191, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1645 ms = 판정 191 + 생성 1418 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1276", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.990", "retry_count": "1", "latency_ms": "1614"}
- 결과: 11행, 컬럼 brand, count

```sql
SELECT m.brand, COUNT(*) AS count FROM modules m JOIN graphic_cards g ON g.module_id = m.module_id WHERE g.memory_capacity >= 16 GROUP BY m.brand ORDER BY count DESC
```

```json
[
 {
  "brand": "GIGABYTE",
  "count": 45
 },
 {
  "brand": "PowerColor",
  "count": 39
 },
 {
  "brand": "MSI",
  "count": 29
 },
 {
  "brand": "SAPPHIRE",
  "count": 25
 },
 {
  "brand": "ASUS",
  "count": 25
 }
]
```

</details>

<details><summary><b>D06</b> DDR4 램 평균 가격보다 비싼 DDR4 램 — pass · 결과 표 45개</summary>

- 의도: L2
- 요청: `{"question": "DDR4 램 평균 가격보다 비싼 DDR4 램", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.98, "model": "jev-1.14.0", "latency_ms": 196, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1701 ms = 판정 196 + 생성 1463 + 실행 5 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1277", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.980", "retry_count": "1", "latency_ms": "1667"}
- 결과: 45행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM modules m
JOIN rams r ON r.module_id = m.module_id
WHERE r.memory_spec = 'DDR4'
  AND m.price > (
    SELECT AVG(m2.price)
    FROM modules m2
    JOIN rams r2 ON r2.module_id = m2.module_id
    WHERE r2.memory_spec = 'DDR4'
  )
```

```json
[
 {
  "module_id": 314,
  "category_id": 3,
  "name": "Corsair Vengeance LPX DDR4-3200 CL16 64GB(32Gx2)",
  "brand": "Corsair",
  "price": 199000,
  "performance_score": 51200,
  "image_url": null
 },
 {
  "module_id": 315,
  "category_id": 3,
  "name": "Corsair Vengeance LPX DDR4-3200 CL16 64GB(16Gx4)",
  "brand": "Corsair",
  "price": 199000,
  "performance_score": 51200,
  "image_url": null
 },
 {
  "module_id": 316,
  "category_id": 3,
  "name": "Corsair Vengeance LPX DDR4-3200 CL16 128GB(32Gx4)",
  "brand": "Corsair",
  "price": 391000,
  "performance_score": 51200,
  "image_url": null
 },
 {
  "module_id": 319,
  "category_id": 3,
  "name": "Corsair Vengeance LPX DDR4-3600 CL18 64GB(32Gx2)",
  "brand": "Corsair",
  "price": 218000,
  "performance_score": 57600,
  "image_url": null
 },
 {
  "module_id": 320,
  "category_id": 3,
  "name": "Corsair Vengeance LPX DDR4-3600 CL18 64GB(16Gx4)",
  "brand": "Corsair",
  "price": 218000,
  "performance_score": 57600,
  "image_url": null
 }
]
```

</details>

<details><summary><b>D07</b> B760 보드에 꽂으면 W4 경고가 나는 CPU — pass · 결과 표 60개</summary>

- 의도: L2
- 요청: `{"question": "B760 보드에 꽂으면 W4 경고가 나는 CPU", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.91, "model": "jev-1.14.0", "latency_ms": 213, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1844 ms = 판정 213 + 생성 1563 + 실행 28 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1278", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.910", "retry_count": "1", "latency_ms": "1808"}
- 결과: 60행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT DISTINCT m.*
FROM v_cpu_board_warnings v
JOIN main_boards mb ON mb.module_id = v.board_id
JOIN modules m ON m.module_id = v.cpu_id
WHERE mb.chipset = 'B760' AND v.warning_code = 'W4'
```

```json
[
 {
  "module_id": 9,
  "category_id": 1,
  "name": "인텔 코어 i5-12600K",
  "brand": "인텔",
  "price": 269000,
  "performance_score": 27600,
  "image_url": null
 },
 {
  "module_id": 10,
  "category_id": 1,
  "name": "인텔 코어 i5-12600KF",
  "brand": "인텔",
  "price": 239000,
  "performance_score": 27600,
  "image_url": null
 },
 {
  "module_id": 13,
  "category_id": 1,
  "name": "인텔 코어 i7-12700K",
  "brand": "인텔",
  "price": 409000,
  "performance_score": 34500,
  "image_url": null
 },
 {
  "module_id": 14,
  "category_id": 1,
  "name": "인텔 코어 i7-12700KF",
  "brand": "인텔",
  "price": 379000,
  "performance_score": 34500,
  "image_url": null
 },
 {
  "module_id": 17,
  "category_id": 1,
  "name": "인텔 코어 i9-12900K",
  "brand": "인텔",
  "price": 589000,
  "performance_score": 41000,
  "image_url": null
 }
]
```

</details>

<details><summary><b>D08</b> 램 4개 꽂았을 때 DDR5 4400까지 지원하는 CPU — pass · 결과 표 75개</summary>

- 의도: L2
- 요청: `{"question": "램 4개 꽂았을 때 DDR5 4400까지 지원하는 CPU", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.95, "model": "jev-1.14.0", "latency_ms": 196, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1650 ms = 판정 196 + 생성 1394 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1279", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.950", "retry_count": "1", "latency_ms": "1596"}
- 결과: 75행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
JOIN cpu_memory_clocks cm ON cm.cpu_id = c.module_id
WHERE cm.memory_spec = 'DDR5'
  AND cm.max_clock_4dimm >= 4400
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1258,
  "category_id": 1,
  "name": "인텔 코어 i5-13600KF (병행수입)",
  "brand": "인텔",
  "price": 286000,
  "performance_score": 38000,
  "image_url": null
 },
 {
  "module_id": 1295,
  "category_id": 1,
  "name": "인텔 코어 i5-14600KF (멀티팩)",
  "brand": "인텔",
  "price": 289000,
  "performance_score": 38300,
  "image_url": null
 },
 {
  "module_id": 58,
  "category_id": 1,
  "name": "인텔 코어 i5-14600KF",
  "brand": "인텔",
  "price": 299000,
  "performance_score": 38300,
  "image_url": null
 },
 {
  "module_id": 1257,
  "category_id": 1,
  "name": "인텔 코어 i5-13600KF (멀티팩)",
  "brand": "인텔",
  "price": 303000,
  "performance_score": 38000,
  "image_url": null
 },
 {
  "module_id": 138,
  "category_id": 1,
  "name": "인텔 코어 i5-14600K (벌크)",
  "brand": "인텔",
  "price": 303000,
  "performance_score": 38349,
  "image_url": null
 }
]
```

</details>

<details><summary><b>D09</b> 10TB 이상 HDD 중 TB당 가격이 가장 싼 5개 — pass · 결과 표 5개</summary>

- 의도: L2
- 요청: `{"question": "10TB 이상 HDD 중 TB당 가격이 가장 싼 5개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.98, "model": "jev-1.14.0", "latency_ms": 195, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1714 ms = 판정 195 + 생성 1486 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1280", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.980", "retry_count": "1", "latency_ms": "1686"}
- 결과: 5행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, capacity, rpm, buffer_memory, price_per_tb

```sql
SELECT m.*, h.capacity, h.rpm, h.buffer_memory, (m.price / h.capacity) AS price_per_tb
FROM modules m
JOIN hdds h ON h.module_id = m.module_id
WHERE h.capacity >= 10
ORDER BY price_per_tb ASC
LIMIT 5
```

```json
[
 {
  "module_id": 2763,
  "category_id": 7,
  "name": "Toshiba MG07 7200/256M 14TB (벌크)",
  "brand": "Toshiba",
  "price": 386000,
  "performance_score": 2329,
  "image_url": null,
  "capacity": 14,
  "rpm": 7200,
  "buffer_memory": 256,
  "price_per_tb": 27571.4286
 },
 {
  "module_id": 2743,
  "category_id": 7,
  "name": "WD Ultrastar DC HC550 7200/512M 18TB (벌크)",
  "brand": "Western Digital",
  "price": 505000,
  "performance_score": 2398,
  "image_url": null,
  "capacity": 18,
  "rpm": 7200,
  "buffer_memory": 512,
  "price_per_tb": 28055.5556
 },
 {
  "module_id": 2762,
  "category_id": 7,
  "name": "Toshiba MG07 7200/256M 14TB (병행수입)",
  "brand": "Toshiba",
  "price": 393000,
  "performance_score": 2329,
  "image_url": null,
  "capacity": 14,
  "rpm": 7200,
  "buffer_memory": 256,
  "price_per_tb": 28071.4286
 },
 {
  "module_id": 2725,
  "category_id": 7,
  "name": "Toshiba MG10 7200/512M 20TB (벌크)",
  "brand": "Toshiba",
  "price": 566000,
  "performance_score": 2486,
  "image_url": null,
  "capacity": 20,
  "rpm": 7200,
  "buffer_memory": 512,
  "price_per_tb": 28300.0
 },
 {
  "module_id": 2745,
  "category_id": 7,
  "name": "WD Ultrastar DC HC570 7200/512M 22TB (병행수입)",
  "brand": "Western Digital",
  "price": 623000,
  "performance_score": 2873,
  "image_url": null,
  "capacity": 22,
  "rpm": 7200,
  "buffer_memory": 512,
  "price_per_tb": 28318.1818
 }
]
```

</details>

<details><summary><b>D10</b> 칩셋별 AM5 메인보드 개수 — pass · 결과 표 9개</summary>

- 의도: L2
- 요청: `{"question": "칩셋별 AM5 메인보드 개수", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.98, "model": "jev-1.14.0", "latency_ms": 184, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1428 ms = 판정 184 + 생성 1229 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1281", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.980", "retry_count": "1", "latency_ms": "1418"}
- 결과: 9행, 컬럼 chipset, board_count

```sql
SELECT mb.chipset, COUNT(*) AS board_count
FROM main_boards mb
JOIN modules m ON m.module_id = mb.module_id
WHERE mb.socket = 'AM5'
GROUP BY mb.chipset
```

```json
[
 {
  "chipset": "B650",
  "board_count": 50
 },
 {
  "chipset": "A620",
  "board_count": 21
 },
 {
  "chipset": "X870E",
  "board_count": 9
 },
 {
  "chipset": "X870",
  "board_count": 8
 },
 {
  "chipset": "B850",
  "board_count": 14
 }
]
```

</details>

<details><summary><b>D11</b> 24인치 게이밍 모니터 중 가장 싼 3개 — server_error · 빨강·서버 연결 실패</summary>

- 의도: L3
- 요청: `{"question": "24인치 게이밍 모니터 중 가장 싼 3개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.99, "model": "jev-1.14.0", "latency_ms": 200, "rejected": false}
- 응답: HTTP 503, code NL2SQL_UNAVAILABLE, message 자연어 처리 서버에 연결할 수 없습니다.
- 시간: 총 60282 ms = 판정 200 + 생성 - + 실행 - ms (+ 그 밖의 오버헤드)
- nl2sql 오류: nl2sql 호출 실패 (연결·타임아웃)
- 내역 기록: 정상 · 0행

</details>

<details><summary><b>D12</b> 가격 대비 성능이 좋은 그래픽카드 5개 — pass · 결과 표 5개</summary>

- 의도: L3
- 요청: `{"question": "가격 대비 성능이 좋은 그래픽카드 5개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.91, "model": "jev-1.14.0", "latency_ms": 200, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1772 ms = 판정 200 + 생성 1525 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1282", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.910", "retry_count": "1", "latency_ms": "1730"}
- 결과: 5행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, memory_capacity, score_per_10k_won

```sql
SELECT m.*, g.chipset, g.memory_capacity,
       ROUND(m.performance_score / NULLIF(m.price, 0) * 10000, 2) AS score_per_10k_won
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
ORDER BY (m.performance_score / NULLIF(m.price, 0)) DESC
LIMIT 5
```

```json
[
 {
  "module_id": 2051,
  "category_id": 4,
  "name": "SAPPHIRE 라데온 RX 6600 PULSE 8GB (병행수입)",
  "brand": "SAPPHIRE",
  "price": 266000,
  "performance_score": 15146,
  "image_url": null,
  "chipset": "Radeon RX 6600",
  "memory_capacity": 8,
  "score_per_10k_won": 569.4
 },
 {
  "module_id": 2094,
  "category_id": 4,
  "name": "XFX 라데온 RX 6600 SPEEDSTER SWFT 210 8GB (병행수입)",
  "brand": "XFX",
  "price": 274000,
  "performance_score": 15065,
  "image_url": null,
  "chipset": "Radeon RX 6600",
  "memory_capacity": 8,
  "score_per_10k_won": 549.82
 },
 {
  "module_id": 568,
  "category_id": 4,
  "name": "SAPPHIRE 라데온 RX 6600 PULSE 8GB",
  "brand": "SAPPHIRE",
  "price": 282000,
  "performance_score": 15146,
  "image_url": null,
  "chipset": "Radeon RX 6600",
  "memory_capacity": 8,
  "score_per_10k_won": 537.09
 },
 {
  "module_id": 596,
  "category_id": 4,
  "name": "XFX 라데온 RX 6600 SPEEDSTER SWFT 210 8GB",
  "brand": "XFX",
  "price": 287000,
  "performance_score": 15065,
  "image_url": null,
  "chipset": "Radeon RX 6600",
  "memory_capacity": 8,
  "score_per_10k_won": 524.91
 },
 {
  "module_id": 1992,
  "category_id": 4,
  "name": "이엠텍 지포스 RTX 5060 STORM X Dual OC 8GB (병행수입)",
  "brand": "이엠텍",
  "price": 415000,
  "performance_score": 21532,
  "image_url": null,
  "chipset": "GeForce RTX 5060",
  "memory_capacity": 8,
  "score_per_10k_won": 518.84
 }
]
```

</details>

<details><summary><b>D13</b> 하이엔드급 AM5 메인보드 — pass · 결과 표 100개 · 잘림</summary>

- 의도: L3
- 요청: `{"question": "하이엔드급 AM5 메인보드", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.64, "model": "jev-1.14.0", "latency_ms": 185, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1800 ms = 판정 185 + 생성 1559 + 실행 3 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1283", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.640", "retry_count": "1", "latency_ms": "1751"}
- 결과: 100행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, socket, memory_spec, form_factor, memory_slots, max_memory_gb, has_video_output, chipset

```sql
SELECT m.*, mb.socket, mb.memory_spec, mb.form_factor, mb.memory_slots, mb.max_memory_gb, mb.has_video_output, mb.chipset FROM modules m JOIN main_boards mb ON mb.module_id = m.module_id WHERE mb.socket = 'AM5' ORDER BY m.performance_score DESC, m.price ASC
```

```json
[
 {
  "module_id": 1626,
  "category_id": 2,
  "name": "ASRock A620M-HDV/M.2+ (병행수입)",
  "brand": "ASRock",
  "price": 103000,
  "performance_score": null,
  "image_url": null,
  "socket": "AM5",
  "memory_spec": "DDR5",
  "form_factor": "M-ATX",
  "memory_slots": 2,
  "max_memory_gb": 96,
  "has_video_output": true,
  "chipset": "A620"
 },
 {
  "module_id": 277,
  "category_id": 2,
  "name": "GIGABYTE A620M S2H",
  "brand": "GIGABYTE",
  "price": 109000,
  "performance_score": null,
  "image_url": null,
  "socket": "AM5",
  "memory_spec": "DDR5",
  "form_factor": "M-ATX",
  "memory_slots": 2,
  "max_memory_gb": 96,
  "has_video_output": true,
  "chipset": "A620"
 },
 {
  "module_id": 281,
  "category_id": 2,
  "name": "MSI PRO A620M-E",
  "brand": "MSI",
  "price": 109000,
  "performance_score": null,
  "image_url": null,
  "socket": "AM5",
  "memory_spec": "DDR5",
  "form_factor": "M-ATX",
  "memory_slots": 2,
  "max_memory_gb": 96,
  "has_video_output": true,
  "chipset": "A620"
 },
 {
  "module_id": 282,
  "category_id": 2,
  "name": "ASRock A620M-HDV/M.2+",
  "brand": "ASRock",
  "price": 109000,
  "performance_score": null,
  "image_url": null,
  "socket": "AM5",
  "memory_spec": "DDR5",
  "form_factor": "M-ATX",
  "memory_slots": 2,
  "max_memory_gb": 96,
  "has_video_output": true,
  "chipset": "A620"
 },
 {
  "module_id": 1619,
  "category_id": 2,
  "name": "GIGABYTE A620M S2H 화이트",
  "brand": "GIGABYTE",
  "price": 114000,
  "performance_score": null,
  "image_url": null,
  "socket": "AM5",
  "memory_spec": "DDR5",
  "form_factor": "M-ATX",
  "memory_slots": 2,
  "max_memory_gb": 96,
  "has_video_output": true,
  "chipset": "A620"
 }
]
```

</details>

<details><summary><b>D14</b> PCIe 5.0급 2TB SSD — pass · 결과 표 20개</summary>

- 의도: L3
- 요청: `{"question": "PCIe 5.0급 2TB SSD", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.42, "model": "jev-1.14.0", "latency_ms": 193, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1701 ms = 판정 193 + 생성 1483 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1284", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.420", "retry_count": "1", "latency_ms": "1681"}
- 결과: 20행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, capacity, read_speed, write_speed, form_factor

```sql
SELECT m.*, s.capacity, s.read_speed, s.write_speed, s.form_factor
FROM modules m
JOIN ssds s ON s.module_id = m.module_id
JOIN categories c ON c.category_id = m.category_id
WHERE c.category_name = 'SSD'
  AND s.read_speed >= 10000
  AND s.capacity BETWEEN 1920 AND 2048
```

```json
[
 {
  "module_id": 777,
  "category_id": 6,
  "name": "SK하이닉스 Platinum P51 M.2 NVMe 2TB",
  "brand": "SK하이닉스",
  "price": 395000,
  "performance_score": 94087,
  "image_url": null,
  "capacity": 2000,
  "read_speed": 14700,
  "write_speed": 13400,
  "form_factor": "M.2 2280"
 },
 {
  "module_id": 804,
  "category_id": 6,
  "name": "Crucial T700 M.2 NVMe 2TB",
  "brand": "마이크론",
  "price": 375000,
  "performance_score": 80910,
  "image_url": null,
  "capacity": 2000,
  "read_speed": 12400,
  "write_speed": 11800,
  "form_factor": "M.2 2280"
 },
 {
  "module_id": 866,
  "category_id": 6,
  "name": "삼성전자 9100 PRO M.2 NVMe 2TB",
  "brand": "삼성전자",
  "price": 415000,
  "performance_score": 95424,
  "image_url": null,
  "capacity": 2000,
  "read_speed": 14700,
  "write_speed": 13300,
  "form_factor": "M.2 2280"
 },
 {
  "module_id": 872,
  "category_id": 6,
  "name": "WD Black SN8100 M.2 NVMe 2TB",
  "brand": "Western Digital",
  "price": 395000,
  "performance_score": 98002,
  "image_url": null,
  "capacity": 2000,
  "read_speed": 14900,
  "write_speed": 14000,
  "form_factor": "M.2 2280"
 },
 {
  "module_id": 884,
  "category_id": 6,
  "name": "Crucial T705 M.2 NVMe 2TB",
  "brand": "마이크론",
  "price": 435000,
  "performance_score": 89655,
  "image_url": null,
  "capacity": 2000,
  "read_speed": 14500,
  "write_speed": 12700,
  "form_factor": "M.2 2280"
 }
]
```

</details>

<details><summary><b>D15</b> 내장그래픽 빠진 인텔 F 모델 CPU — pass · 결과 표 78개</summary>

- 의도: L3
- 요청: `{"question": "내장그래픽 빠진 인텔 F 모델 CPU", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.94, "model": "jev-1.14.0", "latency_ms": 201, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1742 ms = 판정 201 + 생성 1486 + 실행 3 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1285", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.940", "retry_count": "1", "latency_ms": "1693"}
- 결과: 78행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, module_id, socket, cores, threads, has_graphics, clock_speed, tdp_watt, overclockable

```sql
SELECT m.*, c.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.brand = '인텔'
  AND c.has_graphics = 0
  AND m.name LIKE '%F%'
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1203,
  "category_id": 1,
  "name": "인텔 코어 i3-12100F (병행수입)",
  "brand": "인텔",
  "price": 107000,
  "performance_score": 14000,
  "image_url": null,
  "socket": "LGA1700",
  "cores": 4,
  "threads": 8,
  "has_graphics": false,
  "clock_speed": "3.3GHz",
  "tdp_watt": 58,
  "overclockable": false
 },
 {
  "module_id": 142,
  "category_id": 1,
  "name": "인텔 코어 i3-12100F (벌크)",
  "brand": "인텔",
  "price": 109000,
  "performance_score": 14000,
  "image_url": null,
  "socket": "LGA1700",
  "cores": 4,
  "threads": 8,
  "has_graphics": false,
  "clock_speed": "3.3GHz",
  "tdp_watt": 58,
  "overclockable": false
 },
 {
  "module_id": 1202,
  "category_id": 1,
  "name": "인텔 코어 i3-12100F (멀티팩)",
  "brand": "인텔",
  "price": 115000,
  "performance_score": 14000,
  "image_url": null,
  "socket": "LGA1700",
  "cores": 4,
  "threads": 8,
  "has_graphics": false,
  "clock_speed": "3.3GHz",
  "tdp_watt": 58,
  "overclockable": false
 },
 {
  "module_id": 1246,
  "category_id": 1,
  "name": "인텔 코어 i3-13100F (병행수입)",
  "brand": "인텔",
  "price": 115000,
  "performance_score": 14800,
  "image_url": null,
  "socket": "LGA1700",
  "cores": 4,
  "threads": 8,
  "has_graphics": false,
  "clock_speed": "3.4GHz",
  "tdp_watt": 58,
  "overclockable": false
 },
 {
  "module_id": 2,
  "category_id": 1,
  "name": "인텔 코어 i3-12100F",
  "brand": "인텔",
  "price": 119000,
  "performance_score": 14000,
  "image_url": null,
  "socket": "LGA1700",
  "cores": 4,
  "threads": 8,
  "has_graphics": false,
  "clock_speed": "3.3GHz",
  "tdp_watt": 58,
  "overclockable": false
 }
]
```

</details>

<details><summary><b>D16</b> RTX 5060 Ti에 쓸 수 있는 플래티넘 이상 파워 중 싼 5개 — pass · 결과 표 5개</summary>

- 의도: L3
- 요청: `{"question": "RTX 5060 Ti에 쓸 수 있는 플래티넘 이상 파워 중 싼 5개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.7, "model": "jev-1.14.0", "latency_ms": 192, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1816 ms = 판정 192 + 생성 1600 + 실행 5 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1286", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.700", "retry_count": "1", "latency_ms": "1800"}
- 결과: 5행, 컬럼 module_id, name, price, rated_power, certification, has_16pin, pcie_8pin_count

```sql
SELECT m.module_id, m.name, m.price, p.rated_power, p.certification, p.has_16pin, p.pcie_8pin_count
FROM power p
JOIN modules m ON m.module_id = p.module_id
WHERE p.module_id IN (
    SELECT v.power_id
    FROM v_gpu_power_compat v
    JOIN graphic_cards g ON g.module_id = v.gpu_id
    WHERE g.chipset = 'GeForce RTX 5060 Ti'
)
AND p.certification IN ('80PLUS PLATINUM', '80PLUS TITANIUM')
ORDER BY m.price ASC
LIMIT 5
```

```json
[
 {
  "module_id": 2178,
  "name": "Corsair SF600 (벌크)",
  "price": 185000,
  "rated_power": 600,
  "certification": "80PLUS PLATINUM",
  "has_16pin": false,
  "pcie_8pin_count": 2
 },
 {
  "module_id": 2246,
  "name": "be quiet! STRAIGHT POWER 12 750W PLATINUM (벌크)",
  "price": 188000,
  "rated_power": 750,
  "certification": "80PLUS PLATINUM",
  "has_16pin": true,
  "pcie_8pin_count": 4
 },
 {
  "module_id": 651,
  "name": "Corsair SF600",
  "price": 203000,
  "rated_power": 600,
  "certification": "80PLUS PLATINUM",
  "has_16pin": false,
  "pcie_8pin_count": 2
 },
 {
  "module_id": 695,
  "name": "be quiet! STRAIGHT POWER 12 750W PLATINUM",
  "price": 204000,
  "rated_power": 750,
  "certification": "80PLUS PLATINUM",
  "has_16pin": true,
  "pcie_8pin_count": 4
 },
 {
  "module_id": 2147,
  "name": "시소닉 VERTEX PX-850 PLATINUM (벌크)",
  "price": 206000,
  "rated_power": 850,
  "certification": "80PLUS PLATINUM",
  "has_16pin": true,
  "pcie_8pin_count": 4
 }
]
```

</details>

<details><summary><b>D17</b> 1테라 SSD 중 쓰기 6000 이상 — pass · 결과 표 54개</summary>

- 의도: L3
- 요청: `{"question": "1테라 SSD 중 쓰기 6000 이상", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.95, "model": "jev-1.14.0", "latency_ms": 200, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1529 ms = 판정 200 + 생성 1293 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1287", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.950", "retry_count": "1", "latency_ms": "1498"}
- 결과: 54행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, capacity, read_speed, write_speed

```sql
SELECT m.*, s.capacity, s.read_speed, s.write_speed FROM modules m JOIN ssds s ON s.module_id = m.module_id WHERE s.capacity BETWEEN 960 AND 1024 AND s.write_speed >= 6000
```

```json
[
 {
  "module_id": 753,
  "category_id": 6,
  "name": "SK하이닉스 Platinum P41 M.2 NVMe 1TB",
  "brand": "SK하이닉스",
  "price": 135000,
  "performance_score": 42076,
  "image_url": null,
  "capacity": 1000,
  "read_speed": 7000,
  "write_speed": 6500
 },
 {
  "module_id": 754,
  "category_id": 6,
  "name": "삼성전자 990 PRO M.2 NVMe 1TB",
  "brand": "삼성전자",
  "price": 165000,
  "performance_score": 47782,
  "image_url": null,
  "capacity": 1000,
  "read_speed": 7450,
  "write_speed": 6900
 },
 {
  "module_id": 758,
  "category_id": 6,
  "name": "삼성전자 990 EVO Plus M.2 NVMe 1TB",
  "brand": "삼성전자",
  "price": 130000,
  "performance_score": 42764,
  "image_url": null,
  "capacity": 1000,
  "read_speed": 7250,
  "write_speed": 6300
 },
 {
  "module_id": 776,
  "category_id": 6,
  "name": "SK하이닉스 Platinum P51 M.2 NVMe 1TB",
  "brand": "SK하이닉스",
  "price": 205000,
  "performance_score": 90997,
  "image_url": null,
  "capacity": 1000,
  "read_speed": 14700,
  "write_speed": 13400
 },
 {
  "module_id": 783,
  "category_id": 6,
  "name": "WD Black SN850X M.2 NVMe 1TB",
  "brand": "Western Digital",
  "price": 130000,
  "performance_score": 45503,
  "image_url": null,
  "capacity": 1000,
  "read_speed": 7300,
  "write_speed": 6600
 }
]
```

</details>

<details><summary><b>D18</b> 울트라와이드 OLED 모니터 — pass · 결과 표 19개</summary>

- 의도: L3
- 요청: `{"question": "울트라와이드 OLED 모니터", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.92, "model": "jev-1.14.0", "latency_ms": 238, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1685 ms = 판정 238 + 생성 1420 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1288", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.920", "retry_count": "1", "latency_ms": "1663"}
- 결과: 19행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, screen_size, resolution, panel_type, refresh_rate, aspect_ratio

```sql
SELECT m.*, mo.screen_size, mo.resolution, mo.panel_type, mo.refresh_rate, mo.aspect_ratio
FROM modules m
JOIN monitors mo ON mo.module_id = m.module_id
WHERE mo.panel_type = 'OLED'
  AND mo.aspect_ratio IN ('21:9', '32:9')
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1197,
  "category_id": 8,
  "name": "필립스 Evnia 34인치 WQHD OLED 175Hz",
  "brand": "필립스",
  "price": 1244000,
  "performance_score": 867,
  "image_url": null,
  "screen_size": 34.0,
  "resolution": "WQHD (3440x1440)",
  "panel_type": "OLED",
  "refresh_rate": 175,
  "aspect_ratio": "21:9"
 },
 {
  "module_id": 1179,
  "category_id": 8,
  "name": "MSI MAG OLED 34인치 WQHD OLED 175Hz",
  "brand": "MSI",
  "price": 1260000,
  "performance_score": 867,
  "image_url": null,
  "screen_size": 34.0,
  "resolution": "WQHD (3440x1440)",
  "panel_type": "OLED",
  "refresh_rate": 175,
  "aspect_ratio": "21:9"
 },
 {
  "module_id": 2971,
  "category_id": 8,
  "name": "MSI MAG OLED 34인치 WQHD OLED 175Hz 화이트",
  "brand": "MSI",
  "price": 1280000,
  "performance_score": 867,
  "image_url": null,
  "screen_size": 34.0,
  "resolution": "WQHD (3440x1440)",
  "panel_type": "OLED",
  "refresh_rate": 175,
  "aspect_ratio": "21:9"
 },
 {
  "module_id": 2995,
  "category_id": 8,
  "name": "필립스 Evnia 34인치 WQHD OLED 175Hz (높낮이 조절)",
  "brand": "필립스",
  "price": 1313000,
  "performance_score": 867,
  "image_url": null,
  "screen_size": 34.0,
  "resolution": "WQHD (3440x1440)",
  "panel_type": "OLED",
  "refresh_rate": 175,
  "aspect_ratio": "21:9"
 },
 {
  "module_id": 1070,
  "category_id": 8,
  "name": "삼성전자 오디세이 OLED G8 34인치 WQHD OLED 175Hz",
  "brand": "삼성전자",
  "price": 1472000,
  "performance_score": 867,
  "image_url": null,
  "screen_size": 34.0,
  "resolution": "WQHD (3440x1440)",
  "panel_type": "OLED",
  "refresh_rate": 175,
  "aspect_ratio": "21:9"
 }
]
```

</details>

<details><summary><b>D19</b> DP 2.1b 되는 그래픽카드 — pass · 결과 표 83개</summary>

- 의도: L3
- 요청: `{"question": "DP 2.1b 되는 그래픽카드", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.92, "model": "jev-1.14.0", "latency_ms": 197, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1796 ms = 판정 197 + 생성 1513 + 실행 3 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1289", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.920", "retry_count": "1", "latency_ms": "1716"}
- 결과: 83행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, module_id, chipset, memory_type, memory_capacity, length_mm, recommended_power, uses_16pin, pcie_8pin_count, ports

```sql
SELECT m.*, g.*
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.ports LIKE '%DP 2.1b%'
```

```json
[
 {
  "module_id": 467,
  "category_id": 4,
  "name": "ASUS DUAL 지포스 RTX 5060 OC 8GB",
  "brand": "ASUS",
  "price": 466000,
  "performance_score": 21558,
  "image_url": null,
  "chipset": "GeForce RTX 5060",
  "memory_type": "GDDR7",
  "memory_capacity": 8,
  "length_mm": 213,
  "recommended_power": 550,
  "uses_16pin": false,
  "pcie_8pin_count": 1,
  "ports": "HDMI 2.1b x1, DP 2.1b x3"
 },
 {
  "module_id": 468,
  "category_id": 4,
  "name": "갤럭시 GALAX 지포스 RTX 5060 Ti EX 게이머 OC 8GB",
  "brand": "갤럭시",
  "price": 617000,
  "performance_score": 24734,
  "image_url": null,
  "chipset": "GeForce RTX 5060 Ti",
  "memory_type": "GDDR7",
  "memory_capacity": 8,
  "length_mm": 249,
  "recommended_power": 600,
  "uses_16pin": false,
  "pcie_8pin_count": 1,
  "ports": "HDMI 2.1b x1, DP 2.1b x3"
 },
 {
  "module_id": 469,
  "category_id": 4,
  "name": "MSI 지포스 RTX 5060 Ti 벤투스 2X OC 16GB",
  "brand": "MSI",
  "price": 650000,
  "performance_score": 24473,
  "image_url": null,
  "chipset": "GeForce RTX 5060 Ti",
  "memory_type": "GDDR7",
  "memory_capacity": 16,
  "length_mm": 231,
  "recommended_power": 600,
  "uses_16pin": false,
  "pcie_8pin_count": 1,
  "ports": "HDMI 2.1b x1, DP 2.1b x3"
 },
 {
  "module_id": 470,
  "category_id": 4,
  "name": "GIGABYTE 지포스 RTX 5070 EAGLE OC 12GB",
  "brand": "GIGABYTE",
  "price": 988000,
  "performance_score": 29574,
  "image_url": null,
  "chipset": "GeForce RTX 5070",
  "memory_type": "GDDR7",
  "memory_capacity": 12,
  "length_mm": 289,
  "recommended_power": 650,
  "uses_16pin": true,
  "pcie_8pin_count": 2,
  "ports": "HDMI 2.1b x1, DP 2.1b x3"
 },
 {
  "module_id": 471,
  "category_id": 4,
  "name": "GIGABYTE 지포스 RTX 5070 Ti AORUS MASTER 16GB",
  "brand": "GIGABYTE",
  "price": 1551000,
  "performance_score": 33706,
  "image_url": null,
  "chipset": "GeForce RTX 5070 Ti",
  "memory_type": "GDDR7",
  "memory_capacity": 16,
  "length_mm": 360,
  "recommended_power": 750,
  "uses_16pin": true,
  "pcie_8pin_count": 3,
  "ports": "HD
```

</details>

<details><summary><b>D20</b> 라이젠9 X3D CPU — pass · 결과 표 10개</summary>

- 의도: L3
- 요청: `{"question": "라이젠9 X3D CPU", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.87, "model": "jev-1.14.0", "latency_ms": 200, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1727 ms = 판정 200 + 생성 1505 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1290", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.870", "retry_count": "1", "latency_ms": "1710"}
- 결과: 10행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, module_id, socket, cores, threads, has_graphics, clock_speed, tdp_watt, overclockable

```sql
SELECT m.*, c.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.name LIKE '%라이젠9%' AND m.name LIKE '%X3D%'
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1403,
  "category_id": 1,
  "name": "AMD 라이젠9 7900X3D (병행수입)",
  "brand": "AMD",
  "price": 594000,
  "performance_score": 50500,
  "image_url": null,
  "socket": "AM5",
  "cores": 12,
  "threads": 24,
  "has_graphics": true,
  "clock_speed": "4.4GHz",
  "tdp_watt": 120,
  "overclockable": false
 },
 {
  "module_id": 1402,
  "category_id": 1,
  "name": "AMD 라이젠9 7900X3D (멀티팩)",
  "brand": "AMD",
  "price": 645000,
  "performance_score": 50500,
  "image_url": null,
  "socket": "AM5",
  "cores": 12,
  "threads": 24,
  "has_graphics": true,
  "clock_speed": "4.4GHz",
  "tdp_watt": 120,
  "overclockable": false
 },
 {
  "module_id": 121,
  "category_id": 1,
  "name": "AMD 라이젠9 7900X3D",
  "brand": "AMD",
  "price": 669000,
  "performance_score": 50500,
  "image_url": null,
  "socket": "AM5",
  "cores": 12,
  "threads": 24,
  "has_graphics": true,
  "clock_speed": "4.4GHz",
  "tdp_watt": 120,
  "overclockable": false
 },
 {
  "module_id": 1422,
  "category_id": 1,
  "name": "AMD 라이젠9 9900X3D (벌크)",
  "brand": "AMD",
  "price": 738000,
  "performance_score": 54000,
  "image_url": null,
  "socket": "AM5",
  "cores": 12,
  "threads": 24,
  "has_graphics": true,
  "clock_speed": "4.4GHz",
  "tdp_watt": 120,
  "overclockable": true
 },
 {
  "module_id": 134,
  "category_id": 1,
  "name": "AMD 라이젠9 9900X3D",
  "brand": "AMD",
  "price": 799000,
  "performance_score": 54000,
  "image_url": null,
  "socket": "AM5",
  "cores": 12,
  "threads": 24,
  "has_graphics": true,
  "clock_speed": "4.4GHz",
  "tdp_watt": 120,
  "overclockable": true
 }
]
```

</details>

<details><summary><b>D21</b> 브론즈 이하 등급 파워 중 600W 이하 — pass · 결과 표 46개</summary>

- 의도: L3
- 요청: `{"question": "브론즈 이하 등급 파워 중 600W 이하", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.45, "model": "jev-1.14.0", "latency_ms": 187, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1677 ms = 판정 187 + 생성 1443 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1291", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.450", "retry_count": "1", "latency_ms": "1635"}
- 결과: 46행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, rated_power, certification

```sql
SELECT m.*, p.rated_power, p.certification
FROM modules m
JOIN power p ON p.module_id = m.module_id
WHERE p.rated_power <= 600
  AND p.certification IN ('80PLUS STANDARD', '80PLUS BRONZE')
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 601,
  "category_id": 5,
  "name": "마이크로닉스 Classic II 풀체인지 600W 80PLUS BRONZE",
  "brand": "마이크로닉스",
  "price": 65000,
  "performance_score": 85,
  "image_url": null,
  "rated_power": 600,
  "certification": "80PLUS BRONZE"
 },
 {
  "module_id": 2262,
  "category_id": 5,
  "name": "맥스엘리트 MAXWELL BANGBANG 500W 80PLUS STANDARD (벌크)",
  "brand": "맥스엘리트",
  "price": 65000,
  "performance_score": 80,
  "image_url": null,
  "rated_power": 500,
  "certification": "80PLUS STANDARD"
 },
 {
  "module_id": 2212,
  "category_id": 5,
  "name": "잘만 MegaMax 500W 80PLUS STANDARD (벌크)",
  "brand": "잘만",
  "price": 66000,
  "performance_score": 80,
  "image_url": null,
  "rated_power": 500,
  "certification": "80PLUS STANDARD"
 },
 {
  "module_id": 2264,
  "category_id": 5,
  "name": "맥스엘리트 MAXWELL BANGBANG 600W 80PLUS STANDARD (벌크)",
  "brand": "맥스엘리트",
  "price": 68000,
  "performance_score": 80,
  "image_url": null,
  "rated_power": 600,
  "certification": "80PLUS STANDARD"
 },
 {
  "module_id": 2211,
  "category_id": 5,
  "name": "잘만 MegaMax 500W 80PLUS STANDARD (병행수입)",
  "brand": "잘만",
  "price": 69000,
  "performance_score": 80,
  "image_url": null,
  "rated_power": 500,
  "certification": "80PLUS STANDARD"
 }
]
```

</details>

<details><summary><b>D22</b> 라이젠7 9700X랑 맞는 보드 중 경고 없는 것 — pass · 결과 표 100개 · 잘림</summary>

- 의도: L3
- 요청: `{"question": "라이젠7 9700X랑 맞는 보드 중 경고 없는 것", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.94, "model": "jev-1.14.0", "latency_ms": 193, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1839 ms = 판정 193 + 생성 1559 + 실행 34 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1292", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.940", "retry_count": "1", "latency_ms": "1790"}
- 결과: 100행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM v_cpu_board_compat v
JOIN modules m ON m.module_id = v.board_id
WHERE v.cpu_id = (
    SELECT mc.module_id
    FROM modules mc
    JOIN cpus c ON c.module_id = mc.module_id
    WHERE mc.name LIKE '%9700X%'
    ORDER BY mc.price ASC
    LIMIT 1
)
AND NOT EXISTS (
    SELECT 1
    FROM v_cpu_board_warnings w
    WHERE w.cpu_id = v.cpu_id AND w.board_id = v.board_id
)
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1615,
  "category_id": 2,
  "name": "ASRock B650M-HDV/M.2 (병행수입)",
  "brand": "ASRock",
  "price": 142000,
  "performance_score": null,
  "image_url": null
 },
 {
  "module_id": 274,
  "category_id": 2,
  "name": "ASRock B650M-HDV/M.2",
  "brand": "ASRock",
  "price": 149000,
  "performance_score": null,
  "image_url": null
 },
 {
  "module_id": 1601,
  "category_id": 2,
  "name": "MSI PRO B650M-P (병행수입)",
  "brand": "MSI",
  "price": 150000,
  "performance_score": null,
  "image_url": null
 },
 {
  "module_id": 1614,
  "category_id": 2,
  "name": "ASRock B650M-HDV/M.2 화이트",
  "brand": "ASRock",
  "price": 156000,
  "performance_score": null,
  "image_url": null
 },
 {
  "module_id": 265,
  "category_id": 2,
  "name": "MSI PRO B650M-P",
  "brand": "MSI",
  "price": 159000,
  "performance_score": null,
  "image_url": null
 }
]
```

</details>

<details><summary><b>D23</b> DDR5 32기가 단품 램 — pass · 결과 표 17개</summary>

- 의도: L3
- 요청: `{"question": "DDR5 32기가 단품 램", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.92, "model": "jev-1.14.0", "latency_ms": 195, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1497 ms = 판정 195 + 생성 1263 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1293", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.920", "retry_count": "1", "latency_ms": "1463"}
- 결과: 17행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, module_id, memory_spec, capacity, clock, package_count

```sql
SELECT m.*, r.* FROM modules m JOIN rams r ON r.module_id = m.module_id WHERE r.memory_spec = 'DDR5' AND r.capacity = 32 AND r.package_count = 1 ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1701,
  "category_id": 3,
  "name": "삼성전자 DDR5-4800 32GB (병행수입)",
  "brand": "삼성전자",
  "price": 103000,
  "performance_score": 38400,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 32,
  "clock": 4800,
  "package_count": 1
 },
 {
  "module_id": 1714,
  "category_id": 3,
  "name": "마이크론 Crucial DDR5-4800 32GB (병행수입)",
  "brand": "마이크론",
  "price": 109000,
  "performance_score": 38400,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 32,
  "clock": 4800,
  "package_count": 1
 },
 {
  "module_id": 1715,
  "category_id": 3,
  "name": "마이크론 Crucial DDR5-4800 32GB (벌크)",
  "brand": "마이크론",
  "price": 111000,
  "performance_score": 38400,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 32,
  "clock": 4800,
  "package_count": 1
 },
 {
  "module_id": 333,
  "category_id": 3,
  "name": "삼성전자 DDR5-4800 32GB",
  "brand": "삼성전자",
  "price": 114000,
  "performance_score": 38400,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 32,
  "clock": 4800,
  "package_count": 1
 },
 {
  "module_id": 1654,
  "category_id": 3,
  "name": "SK하이닉스 DDR5-5600 32GB (병행수입)",
  "brand": "SK하이닉스",
  "price": 116000,
  "performance_score": 44800,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 32,
  "clock": 5600,
  "package_count": 1
 }
]
```

</details>

<details><summary><b>D24</b> 4K OLED 모니터 싼 순 — pass · 결과 표 22개</summary>

- 의도: L3
- 요청: `{"question": "4K OLED 모니터 싼 순", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.96, "model": "jev-1.14.0", "latency_ms": 187, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1561 ms = 판정 187 + 생성 1350 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1294", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.960", "retry_count": "1", "latency_ms": "1542"}
- 결과: 22행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, screen_size, resolution, panel_type, refresh_rate, aspect_ratio

```sql
SELECT m.*, mon.screen_size, mon.resolution, mon.panel_type, mon.refresh_rate, mon.aspect_ratio FROM modules m JOIN monitors mon ON mon.module_id = m.module_id WHERE mon.resolution LIKE '%3840x2160%' AND mon.panel_type = 'OLED' ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1055,
  "category_id": 8,
  "name": "삼성전자 오디세이 OLED G8 G80SD",
  "brand": "삼성전자",
  "price": 1390000,
  "performance_score": 1991,
  "image_url": null,
  "screen_size": 32.0,
  "resolution": "4K UHD (3840x2160)",
  "panel_type": "OLED",
  "refresh_rate": 240,
  "aspect_ratio": "16:9"
 },
 {
  "module_id": 2781,
  "category_id": 8,
  "name": "삼성전자 오디세이 OLED G8 G80SD 화이트",
  "brand": "삼성전자",
  "price": 1428000,
  "performance_score": 1991,
  "image_url": null,
  "screen_size": 32.0,
  "resolution": "4K UHD (3840x2160)",
  "panel_type": "OLED",
  "refresh_rate": 240,
  "aspect_ratio": "16:9"
 },
 {
  "module_id": 2782,
  "category_id": 8,
  "name": "삼성전자 오디세이 OLED G8 G80SD (높낮이 조절)",
  "brand": "삼성전자",
  "price": 1443000,
  "performance_score": 1991,
  "image_url": null,
  "screen_size": 32.0,
  "resolution": "4K UHD (3840x2160)",
  "panel_type": "OLED",
  "refresh_rate": 240,
  "aspect_ratio": "16:9"
 },
 {
  "module_id": 1069,
  "category_id": 8,
  "name": "삼성전자 오디세이 OLED G8 27인치 4K OLED 240Hz",
  "brand": "삼성전자",
  "price": 1857000,
  "performance_score": 1991,
  "image_url": null,
  "screen_size": 27.0,
  "resolution": "4K UHD (3840x2160)",
  "panel_type": "OLED",
  "refresh_rate": 240,
  "aspect_ratio": "16:9"
 },
 {
  "module_id": 2800,
  "category_id": 8,
  "name": "삼성전자 오디세이 OLED G8 27인치 4K OLED 240Hz 화이트",
  "brand": "삼성전자",
  "price": 1893000,
  "performance_score": 1991,
  "image_url": null,
  "screen_size": 27.0,
  "resolution": "4K UHD (3840x2160)",
  "panel_type": "OLED",
  "refresh_rate": 240,
  "aspect_ratio": "16:9"
 }
]
```

</details>

<details><summary><b>D25</b> 지포스 50 시리즈 중 VRAM 16기가 이상 — pass · 결과 표 50개</summary>

- 의도: L3
- 요청: `{"question": "지포스 50 시리즈 중 VRAM 16기가 이상", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.36, "model": "jev-1.14.0", "latency_ms": 220, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1679 ms = 판정 220 + 생성 1403 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1295", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.360", "retry_count": "1", "latency_ms": "1628"}
- 결과: 50행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, memory_type, memory_capacity

```sql
SELECT m.*, g.chipset, g.memory_type, g.memory_capacity
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.chipset LIKE 'GeForce RTX 5%'
  AND g.memory_capacity >= 16
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1904,
  "category_id": 4,
  "name": "MSI 지포스 RTX 5060 Ti 벤투스 2X OC 16GB (병행수입)",
  "brand": "MSI",
  "price": 619000,
  "performance_score": 24473,
  "image_url": null,
  "chipset": "GeForce RTX 5060 Ti",
  "memory_type": "GDDR7",
  "memory_capacity": 16
 },
 {
  "module_id": 469,
  "category_id": 4,
  "name": "MSI 지포스 RTX 5060 Ti 벤투스 2X OC 16GB",
  "brand": "MSI",
  "price": 650000,
  "performance_score": 24473,
  "image_url": null,
  "chipset": "GeForce RTX 5060 Ti",
  "memory_type": "GDDR7",
  "memory_capacity": 16
 },
 {
  "module_id": 2086,
  "category_id": 4,
  "name": "이엠텍 지포스 RTX 5060 Ti STORM X Dual OC 16GB (병행수입)",
  "brand": "이엠텍",
  "price": 653000,
  "performance_score": 24457,
  "image_url": null,
  "chipset": "GeForce RTX 5060 Ti",
  "memory_type": "GDDR7",
  "memory_capacity": 16
 },
 {
  "module_id": 1949,
  "category_id": 4,
  "name": "GIGABYTE 지포스 RTX 5060 Ti WINDFORCE OC 16GB (병행수입)",
  "brand": "GIGABYTE",
  "price": 653000,
  "performance_score": 24674,
  "image_url": null,
  "chipset": "GeForce RTX 5060 Ti",
  "memory_type": "GDDR7",
  "memory_capacity": 16
 },
 {
  "module_id": 531,
  "category_id": 4,
  "name": "ASUS DUAL 지포스 RTX 5060 Ti OC 16GB",
  "brand": "ASUS",
  "price": 680000,
  "performance_score": 24565,
  "image_url": null,
  "chipset": "GeForce RTX 5060 Ti",
  "memory_type": "GDDR7",
  "memory_capacity": 16
 }
]
```

</details>

<details><summary><b>D26</b> 라데온 RX 9070에 충분한 1000W 이상 파워 — pass · 결과 표 100개 · 잘림</summary>

- 의도: L3
- 요청: `{"question": "라데온 RX 9070에 충분한 1000W 이상 파워", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.74, "model": "jev-1.14.0", "latency_ms": 199, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1913 ms = 판정 199 + 생성 1668 + 실행 4 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1296", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.740", "retry_count": "1", "latency_ms": "1874"}
- 결과: 100행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, rated_power, certification, has_16pin, pcie_8pin_count

```sql
SELECT m.*, p.rated_power, p.certification, p.has_16pin, p.pcie_8pin_count
FROM power p
JOIN modules m ON m.module_id = p.module_id
WHERE p.module_id IN (
    SELECT v.power_id
    FROM v_gpu_power_compat v
    JOIN graphic_cards g ON g.module_id = v.gpu_id
    WHERE g.chipset = 'Radeon RX 9070'
)
AND p.rated_power >= 1000
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 2300,
  "category_id": 5,
  "name": "MSI MAG A1000GL PCIE5 GOLD (벌크)",
  "brand": "MSI",
  "price": 172000,
  "performance_score": 90,
  "image_url": null,
  "rated_power": 1000,
  "certification": "80PLUS GOLD",
  "has_16pin": true,
  "pcie_8pin_count": 6
 },
 {
  "module_id": 2222,
  "category_id": 5,
  "name": "잘만 TeraMax II 1000W 80PLUS GOLD (벌크)",
  "brand": "잘만",
  "price": 174000,
  "performance_score": 90,
  "image_url": null,
  "rated_power": 1000,
  "certification": "80PLUS GOLD",
  "has_16pin": true,
  "pcie_8pin_count": 6
 },
 {
  "module_id": 2235,
  "category_id": 5,
  "name": "쿨러마스터 MWE GOLD V2 1050W ATX3.0 (벌크)",
  "brand": "쿨러마스터",
  "price": 175000,
  "performance_score": 90,
  "image_url": null,
  "rated_power": 1050,
  "certification": "80PLUS GOLD",
  "has_16pin": true,
  "pcie_8pin_count": 8
 },
 {
  "module_id": 2221,
  "category_id": 5,
  "name": "잘만 TeraMax II 1000W 80PLUS GOLD (병행수입)",
  "brand": "잘만",
  "price": 175000,
  "performance_score": 90,
  "image_url": null,
  "rated_power": 1000,
  "certification": "80PLUS GOLD",
  "has_16pin": true,
  "pcie_8pin_count": 6
 },
 {
  "module_id": 2124,
  "category_id": 5,
  "name": "마이크로닉스 WIZMAX 1000W 80PLUS GOLD 풀모듈러 ATX3.1 (벌크)",
  "brand": "마이크로닉스",
  "price": 177000,
  "performance_score": 90,
  "image_url": null,
  "rated_power": 1000,
  "certification": "80PLUS GOLD",
  "has_16pin": true,
  "pcie_8pin_count": 6
 }
]
```

</details>

<details><summary><b>D27</b> 160만원으로 QHD 게임용 PC 맞춰줘 — pass · 결과 표 6개</summary>

- 의도: L3
- 요청: `{"question": "160만원으로 QHD 게임용 PC 맞춰줘", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.98, "model": "jev-1.14.0", "latency_ms": 193, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 5129 ms = 판정 193 + 생성 4901 + 실행 9 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 2회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1297", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.980", "retry_count": "2", "latency_ms": "5105"}
- 결과: 6행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH cpu AS (
    SELECT c.module_id
    FROM cpus c
    JOIN modules m ON m.module_id = c.module_id
    WHERE m.price <= 250000
    ORDER BY (m.price <= 250000) DESC,
             CASE WHEN m.price <= 250000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
board AS (
    SELECT v.board_id AS module_id
    FROM v_cpu_board_compat v
    JOIN cpu ON cpu.module_id = v.cpu_id
    JOIN modules m ON m.module_id = v.board_id
    WHERE m.price <= 150000
    ORDER BY (m.price <= 150000) DESC,
             CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ram AS (
    SELECT v.ram_id AS module_id
    FROM v_ram_board_compat v
    JOIN board ON board.module_id = v.board_id
    JOIN rams r ON r.module_id = v.ram_id
    JOIN modules m ON m.module_id = v.ram_id
    WHERE r.capacity >= 16
      AND r.package_count >= 2
      AND m.price <= 150000
    ORDER BY (m.price <= 150000) DESC,
             CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
gpu AS (
    SELECT g.module_id
    FROM graphic_cards g
    JOIN modules m ON m.module_id = g.module_id
    WHERE g.memory_capacity >= 8
      AND m.price <= 500000
    ORDER BY (m.price <= 500000) DESC,
             CASE WHEN m.price <= 500000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
psu AS (
    SELECT v.power_id AS module_id
    FROM v_gpu_power_compat v
    JOIN gpu ON gpu.module_id = v.gpu_id
    JOIN modules m ON m.module_id = v.power_id
    WHERE m.price <= 120000
    ORDER BY (m.price <= 120000) DESC,
             CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ssd AS (
    SELECT s.module_id
    FROM ssds s
    JOIN modules m ON m.module_id = s.module_id
    WHERE s.capacity >= 500
      AND m.price <= 120000
    ORDER BY (m.price <= 120000) DESC,
             CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
monitor AS (
    SELECT mon.module_id
    FROM monitors mon
    JOIN modules m ON m.module_id = mon.module_id
    WHERE mon.resolution LIKE '%2560x1440%'
      AND m.price <= 210000
    ORDER BY (m.price <= 210000) DESC,
             CASE WHEN m.price <= 210000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
picked AS (
    SELECT module_id FROM cpu
    UNION ALL SELECT module_id FROM board
    UNION ALL SELECT module_id FROM ram
    UNION ALL SELECT module_id FROM gpu
    UNION ALL SELECT module_id FROM psu
    UNION ALL SELECT module_id FROM ssd
    UNION ALL SELECT module_id FROM monitor
)
SELECT ct.category_name,
       m.module_id,
       m.category_id,
       m.name,
       m.brand,
       m.price,
       m.performance_score,
       m.image_url,
       SUM(m.price) OVER () AS total_price
FROM picked p
JOIN modules m ON m.module_id = p.module_id
JOIN categories ct ON ct.category_id = m.category_id
ORDER BY m.category_id
```

```json
[
 {
  "category_name": "CPU",
  "module_id": 1375,
  "category_id": 1,
  "name": "AMD 라이젠7 5800XT (벌크)",
  "brand": "AMD",
  "price": 242000,
  "performance_score": 28500,
  "image_url": null,
  "total_price": 1075000
 },
 {
  "category_name": "MAINBOARD",
  "module_id": 1650,
  "category_id": 2,
  "name": "ASUS PRIME A520M-E (병행수입)",
  "brand": "ASUS",
  "price": 73000,
  "performance_score": null,
  "image_url": null,
  "total_price": 1075000
 },
 {
  "category_name": "RAM",
  "module_id": 1839,
  "category_id": 3,
  "name": "TeamGroup T-Force Vulcan Z DDR4-3600 CL18 16GB(8Gx2) (병행수입)",
  "brand": "TeamGroup",
  "price": 49000,
  "performance_score": 57600,
  "image_url": null,
  "total_price": 1075000
 },
 {
  "category_name": "GPU",
  "module_id": 2042,
  "category_id": 4,
  "name": "GIGABYTE 지포스 RTX 5060 EAGLE OC 8GB (병행수입)",
  "brand": "GIGABYTE",
  "price": 487000,
  "performance_score": 21796,
  "image_url": null,
  "total_price": 1075000
 },
 {
  "category_name": "POWER",
  "module_id": 2154,
  "category_id": 5,
  "name": "시소닉 G12 GC-650 GOLD (병행수입)",
  "brand": "시소닉",
  "price": 114000,
  "performance_score": 90,
  "image_url": null,
  "total_price": 1075000
 }
]
```

</details>

<details><summary><b>D28</b> 인텔 CPU로 110만원 견적 짜줘 — pass · 결과 표 4개</summary>

- 의도: L3
- 요청: `{"question": "인텔 CPU로 110만원 견적 짜줘", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.89, "model": "jev-1.14.0", "latency_ms": 201, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2772 ms = 판정 201 + 생성 2526 + 실행 27 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1298", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.890", "retry_count": "1", "latency_ms": "2758"}
- 결과: 4행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH cpu AS (
    SELECT c.module_id
    FROM cpus c
    JOIN modules m ON m.module_id = c.module_id
    WHERE m.brand = '인텔' AND m.price <= 180000
    ORDER BY (m.price <= 180000) DESC,
             CASE WHEN m.price <= 180000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
board AS (
    SELECT v.board_id AS module_id
    FROM v_cpu_board_compat v
    JOIN cpu ON cpu.module_id = v.cpu_id
    JOIN modules m ON m.module_id = v.board_id
    LEFT JOIN v_cpu_board_warnings w ON w.cpu_id = v.cpu_id AND w.board_id = v.board_id
    WHERE m.price <= 180000
    ORDER BY (m.price <= 180000) DESC,
             CASE WHEN m.price <= 180000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ram AS (
    SELECT v.ram_id AS module_id
    FROM v_ram_board_compat v
    JOIN board ON board.module_id = v.board_id
    JOIN rams r ON r.module_id = v.ram_id
    JOIN modules m ON m.module_id = v.ram_id
    WHERE m.price <= 180000
    ORDER BY (m.price <= 180000) DESC,
             CASE WHEN m.price <= 180000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
gpu AS (
    SELECT g.module_id
    FROM graphic_cards g
    JOIN modules m ON m.module_id = g.module_id
    WHERE m.price <= 180000
    ORDER BY (m.price <= 180000) DESC,
             CASE WHEN m.price <= 180000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
psu AS (
    SELECT v.power_id AS module_id
    FROM v_gpu_power_compat v
    JOIN gpu ON gpu.module_id = v.gpu_id
    JOIN modules m ON m.module_id = v.power_id
    WHERE m.price <= 180000
    ORDER BY (m.price <= 180000) DESC,
             CASE WHEN m.price <= 180000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ssd AS (
    SELECT s.module_id
    FROM ssds s
    JOIN modules m ON m.module_id = s.module_id
    WHERE m.price <= 180000
    ORDER BY (m.price <= 180000) DESC,
             CASE WHEN m.price <= 180000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
picked AS (
    SELECT module_id FROM cpu
    UNION ALL SELECT module_id FROM board
    UNION ALL SELECT module_id FROM ram
    UNION ALL SELECT module_id FROM gpu
    UNION ALL SELECT module_id FROM psu
    UNION ALL SELECT module_id FROM ssd
)
SELECT ct.category_name, m.*, SUM(m.price) OVER () AS total_price
FROM picked p
JOIN modules m ON m.module_id = p.module_id
JOIN categories ct ON ct.category_id = m.category_id
ORDER BY m.category_id
```

```json
[
 {
  "category_name": "CPU",
  "module_id": 1287,
  "category_id": 1,
  "name": "인텔 코어 i5-14400F (병행수입)",
  "brand": "인텔",
  "price": 169000,
  "performance_score": 25393,
  "image_url": null,
  "total_price": 479000
 },
 {
  "category_name": "MAINBOARD",
  "module_id": 1550,
  "category_id": 2,
  "name": "ASRock H610M-HVS (병행수입)",
  "brand": "ASRock",
  "price": 83000,
  "performance_score": null,
  "image_url": null,
  "total_price": 479000
 },
 {
  "category_name": "RAM",
  "module_id": 1839,
  "category_id": 3,
  "name": "TeamGroup T-Force Vulcan Z DDR4-3600 CL18 16GB(8Gx2) (병행수입)",
  "brand": "TeamGroup",
  "price": 49000,
  "performance_score": 57600,
  "image_url": null,
  "total_price": 479000
 },
 {
  "category_name": "SSD",
  "module_id": 2546,
  "category_id": 6,
  "name": "Lexar NM990 M.2 NVMe 1TB (벌크)",
  "brand": "Lexar",
  "price": 178000,
  "performance_score": 81363,
  "image_url": null,
  "total_price": 479000
 }
]
```

</details>

<details><summary><b>D29</b> 60만원 사무용 본체, 내장그래픽으로 — pass · 결과 표 4개</summary>

- 의도: L3
- 요청: `{"question": "60만원 사무용 본체, 내장그래픽으로", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.56, "model": "jev-1.14.0", "latency_ms": 183, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2629 ms = 판정 183 + 생성 2395 + 실행 35 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1299", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.560", "retry_count": "1", "latency_ms": "2616"}
- 결과: 4행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH cpu AS (
  SELECT c.module_id
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE c.has_graphics = 1
    AND m.price <= 180000
  ORDER BY (m.price <= 180000) DESC,
           CASE WHEN m.price <= 180000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
board AS (
  SELECT v.board_id AS module_id
  FROM v_cpu_board_compat v
  JOIN cpu ON cpu.module_id = v.cpu_id
  JOIN main_boards mb ON mb.module_id = v.board_id
  JOIN modules m ON m.module_id = v.board_id
  LEFT JOIN v_cpu_board_warnings w ON w.cpu_id = v.cpu_id AND w.board_id = v.board_id
  WHERE mb.has_video_output = 1
    AND m.price <= 120000
  ORDER BY (m.price <= 120000) DESC,
           CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
           w.warning_code IS NOT NULL,
           m.price ASC
  LIMIT 1
),
ram AS (
  SELECT v.ram_id AS module_id
  FROM v_ram_board_compat v
  JOIN board ON board.module_id = v.board_id
  JOIN rams r ON r.module_id = v.ram_id
  JOIN modules m ON m.module_id = v.ram_id
  WHERE r.capacity >= 8
    AND r.package_count >= 1
    AND m.price <= 120000
  ORDER BY (m.price <= 120000) DESC,
           CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
psu AS (
  SELECT p.module_id
  FROM power p
  JOIN modules m ON m.module_id = p.module_id
  WHERE m.price <= 60000
  ORDER BY (m.price <= 60000) DESC,
           CASE WHEN m.price <= 60000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ssd AS (
  SELECT s.module_id
  FROM ssds s
  JOIN modules m ON m.module_id = s.module_id
  WHERE s.capacity >= 256
    AND m.price <= 120000
  ORDER BY (m.price <= 120000) DESC,
           CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
picked AS (
  SELECT module_id FROM cpu
  UNION ALL SELECT module_id FROM board
  UNION ALL SELECT module_id FROM ram
  UNION ALL SELECT module_id FROM psu
  UNION ALL SELECT module_id FROM ssd
)
SELECT ct.category_name,
       m.module_id,
       m.category_id,
       m.name,
       m.brand,
       m.price,
       m.performance_score,
       m.image_url,
       SUM(m.price) OVER () AS total_price
FROM picked p
JOIN modules m ON m.module_id = p.module_id
JOIN categories ct ON ct.category_id = m.category_id
ORDER BY m.category_id
```

```json
[
 {
  "category_name": "CPU",
  "module_id": 1353,
  "category_id": 1,
  "name": "AMD 라이젠5 5600GT (벌크)",
  "brand": "AMD",
  "price": 122000,
  "performance_score": 20100,
  "image_url": null,
  "total_price": 370000
 },
 {
  "category_name": "MAINBOARD",
  "module_id": 299,
  "category_id": 2,
  "name": "GIGABYTE B450M DS3H V2",
  "brand": "GIGABYTE",
  "price": 89000,
  "performance_score": null,
  "image_url": null,
  "total_price": 370000
 },
 {
  "category_name": "RAM",
  "module_id": 1839,
  "category_id": 3,
  "name": "TeamGroup T-Force Vulcan Z DDR4-3600 CL18 16GB(8Gx2) (병행수입)",
  "brand": "TeamGroup",
  "price": 49000,
  "performance_score": 57600,
  "image_url": null,
  "total_price": 370000
 },
 {
  "category_name": "SSD",
  "module_id": 2399,
  "category_id": 6,
  "name": "Crucial T500 M.2 NVMe 1TB (벌크)",
  "brand": "마이크론",
  "price": 110000,
  "performance_score": 46270,
  "image_url": null,
  "total_price": 370000
 }
]
```

</details>

<details><summary><b>D30</b> 라이젠 CPU에 라데온 그래픽카드로 170만원 견적 — pass · 결과 표 6개</summary>

- 의도: L3
- 요청: `{"question": "라이젠 CPU에 라데온 그래픽카드로 170만원 견적", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.79, "model": "jev-1.14.0", "latency_ms": 184, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 3143 ms = 판정 184 + 생성 2915 + 실행 4 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1300", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.790", "retry_count": "1", "latency_ms": "3107"}
- 결과: 6행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, part, total_price

```sql
WITH
  cpu AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN cpus c ON c.module_id = m.module_id
    WHERE m.name LIKE '%라이젠%'
    ORDER BY (m.price <= 283333) DESC,
             CASE WHEN m.price <= 283333 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
  ),
  gpu AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN graphic_cards g ON g.module_id = m.module_id
    WHERE g.chipset LIKE '%Radeon%'
    ORDER BY (m.price <= 283333) DESC,
             CASE WHEN m.price <= 283333 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
  ),
  board AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN v_cpu_board_compat v ON v.board_id = m.module_id
    WHERE v.cpu_id = (SELECT module_id FROM cpu)
    ORDER BY (m.price <= 283333) DESC,
             CASE WHEN m.price <= 283333 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
  ),
  ram AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN v_ram_board_compat v ON v.ram_id = m.module_id
    WHERE v.board_id = (SELECT module_id FROM board)
    ORDER BY (m.price <= 283333) DESC,
             CASE WHEN m.price <= 283333 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
  ),
  ssd AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'SSD')
    ORDER BY (m.price <= 283333) DESC,
             CASE WHEN m.price <= 283333 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
  ),
  power AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN v_gpu_power_compat v ON v.power_id = m.module_id
    WHERE v.gpu_id = (SELECT module_id FROM gpu)
    ORDER BY (m.price <= 283333) DESC,
             CASE WHEN m.price <= 283333 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
  )
SELECT module_id, category_id, name, brand, price, performance_score, image_url,
       'CPU' AS part,
       SUM(price) OVER () AS total_price
FROM cpu
UNION ALL
SELECT module_id, category_id, name, brand, price, performance_score, image_url,
       'MAINBOARD' AS part,
       SUM(price) OVER ()
FROM board
UNION ALL
SELECT module_id, category_id, name, brand, price, performance_score, image_url,
       'RAM' AS part,
       SUM(price) OVER ()
FROM ram
UNION ALL
SELECT module_id, category_id, name, brand, price, performance_score, image_url,
       'SSD' AS part,
       SUM(price) OVER ()
FROM ssd
UNION ALL
SELECT module_id, category_id, name, brand, price, performance_score, image_url,
       'POWER' AS part,
       SUM(price) OVER ()
FROM power
UNION ALL
SELECT module_id, category_id, name, brand, price, performance_score, image_url,
       'GPU' AS part,
       SUM(price) OVER ()
FROM gpu
```

```json
[
 {
  "module_id": 1393,
  "category_id": 1,
  "name": "AMD 라이젠5 7600X (병행수입)",
  "brand": "AMD",
  "price": 259000,
  "performance_score": 28800,
  "image_url": null,
  "part": "CPU",
  "total_price": 259000
 },
 {
  "module_id": 1626,
  "category_id": 2,
  "name": "ASRock A620M-HDV/M.2+ (병행수입)",
  "brand": "ASRock",
  "price": 103000,
  "performance_score": null,
  "image_url": null,
  "part": "MAINBOARD",
  "total_price": 103000
 },
 {
  "module_id": 1730,
  "category_id": 3,
  "name": "G.SKILL Trident Z5 RGB DDR5-7200 CL34 32GB(16Gx2) (벌크)",
  "brand": "G.SKILL",
  "price": 187000,
  "performance_score": 115200,
  "image_url": null,
  "part": "RAM",
  "total_price": 187000
 },
 {
  "module_id": 2530,
  "category_id": 6,
  "name": "Kingston FURY Renegade G5 M.2 NVMe 1TB (벌크)",
  "brand": "Kingston",
  "price": 190000,
  "performance_score": 93966,
  "image_url": null,
  "part": "SSD",
  "total_price": 190000
 },
 {
  "module_id": 2252,
  "category_id": 5,
  "name": "be quiet! DARK POWER 13 850W TITANIUM (벌크)",
  "brand": "be quiet!",
  "price": 258000,
  "performance_score": 94,
  "image_url": null,
  "part": "POWER",
  "total_price": 258000
 }
]
```

</details>
