# 실험 결과 — test_12_questions

> 실행기가 자동으로 만든 문서다. 분석·해석은 test_N_result.md 에 따로 쓴다.

## 실행 조건

| 항목 | 값 |
|---|---|
| 실행 시각 | 2026-11-30T20:49:28 ~ 2026-11-30T21:12:24 |
| 브랜치 / 커밋 | `test/prompt-loop-12` / `6228f19 docs(test): 12차 계획 — 자동 개선 루프 기준점, 회차용 30 + 홀드아웃 30` |
| 커밋 안 된 변경 | ?? "docs/\352\262\260\352\263\274\353\263\264\352\263\240\354\204\234_\354\203\230\355\224\214(1).pdf", ?? "docs/\352\262\260\352\263\274\353\263\264\352\263\240\354\204\234_\354\203\230\355\224\214(2).pdf" |
| 거절 임계값 (컨테이너 env) | 0.65 |
| TypeSafe 키 | 있음 |
| 판정 모델 | jev-1.14.0 |
| SQL 생성 LLM | - |
| LLM 제공사 (nl2sql 기동 로그) | cerebras (gpt-oss-120b) |
| **Prompting 방식** | schema |
| 백엔드 / nl2sql 이미지 생성 | 2026-11-29T14:43:24.625267582Z / 2026-11-30T10:52:47.136328528Z |
| 파일 해시 (sha256 앞 12자) | judge-criteria.yml `8791ddedb6fe`, schema-summary.txt `54c62bc24bcd`, schema_docs.json `e03b1ea93199`, few_shot_examples.json `71ff26a60d5d`, chroma.sqlite3 `b5c755295e6c` |
| 반복 / 간격 | 1회 / 40.0s |

## 지표 요약

| 지표 | 값 |
|---|---|
| 실행 건수 | 30 |
| 판정 받음 / 건너뜀 / 판정 전 종료 | 30 / 0 / 0 |
| 판정 정확도 (전체) | 30/30 (100%) |
| 판정 정확도 (경계 제외) | 30/30 (100%) |
| 결과 일치율 (LLM 한도 건 제외) | 30/30 (100%) |
| ⏱ 60초 타임아웃 (LLM 한도 대기 의심) | 다시 보내 회복 1 D13 / 다시 보내도 타임아웃 0  — 뒤쪽은 실패로 셈 (질문 탓일 수 있음) |
| **오거절** (목표 0) | 0  |
| 놓친 거절 | 0  |
| **보안 위반** (목표 0) | 0  |
| 질문 내역 기록 (nl_queries) | 30/30 (100%) 정상 |
| 판정 지연 | 평균 217 · 중앙 203 · 최소 187 · 최대 330 ms (n=30) |
| 생성 지연 (nl2sql) | 평균 1856 · 중앙 1568 · 최소 1179 · 최대 4727 ms (n=30) |
| 실행 지연 (MySQL) | 평균 5 · 중앙 2 · 최소 1 · 최대 33 ms (n=30) |
| 생성 시도 횟수 | 평균 1.03 · 최대 2 · 재시도 발생(2회 이상) 1건 (n=30) |
| 총 응답 시간 (전체) | 평균 2121 · 중앙 1832 · 최소 1401 · 최대 5170 ms (n=30) |
| 총 응답 시간 (pass) | 평균 2121 · 중앙 1832 · 최소 1401 · 최대 5170 ms (n=30) |

### 결과 분포

| 결과 | 건수 |
|---|---|
| pass | 30 |

### 판정 분포 (확신도 0.7 미만 포함)

| 판정 | 건수 | 그중 확신도 < 0.7 |
|---|---|---|
| answerable | 26 | 4 |
| recommendation | 4 | 1 |

## 질문별 결과

| ID | 질문 | 예상 판정 | 실제 판정 (확신도) | 판정 ms | 생성 ms (시도) | 실행 ms | 총 ms | HTTP · code | 화면 | 판정 | 결과 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| D01 | MSI B850 메인보드 가격 낮은 순 | answerable | answerable (0.91) | 233 | 4727 (1) | 7 | 5170 | 200  | 결과 표 5개 | ✅ | ✅ |
| D02 | 16코어 이상 CPU 중 가장 싼 3개 | answerable | answerable (0.99) | 202 | 1534 (1) | 1 | 1788 | 200  | 결과 표 3개 | ✅ | ✅ |
| D03 | 인텔 코어 i5-14600K와 호환되는 메인보드 중 가장 비싼 3개 | answerable | answerable (0.99) | 198 | 1846 (1) | 2 | 2099 | 200  | 결과 표 3개 | ✅ | ✅ |
| D04 | 파워 폼팩터별 평균 가격 | answerable | answerable (0.95) | 192 | 1827 (1) | 2 | 2057 | 200  | 결과 표 2개 | ✅ | ✅ |
| D05 | VRAM 16GB 이상 그래픽카드의 제조사별 개수 | answerable | answerable (0.99) | 193 | 1458 (1) | 2 | 1699 | 200  | 결과 표 11개 | ✅ | ✅ |
| D06 | DDR4 램 평균 가격보다 비싼 DDR4 램 | answerable | answerable (0.98) | 197 | 1315 (1) | 2 | 1556 | 200  | 결과 표 45개 | ✅ | ✅ |
| D07 | B760 보드에 꽂으면 W4 경고가 나는 CPU | answerable | answerable (0.90) | 208 | 1581 (1) | 25 | 1838 | 200  | 결과 표 100개 · 잘림 | ✅ | ✅ |
| D08 | 램 4개 꽂았을 때 DDR5 4400까지 지원하는 CPU | answerable | answerable (0.92) | 202 | 1558 (1) | 2 | 1826 | 200  | 결과 표 75개 | ✅ | ✅ |
| D09 | 10TB 이상 HDD 중 TB당 가격이 가장 싼 5개 | answerable | answerable (0.99) | 199 | 1179 (1) | 2 | 1401 | 200  | 결과 표 5개 | ✅ | ✅ |
| D10 | 칩셋별 AM5 메인보드 개수 | answerable | answerable (0.96) | 204 | 1374 (1) | 1 | 1598 | 200  | 결과 표 9개 | ✅ | ✅ |
| D11 | 24인치 게이밍 모니터 중 가장 싼 3개 | answerable | answerable (0.96) | 196 | 1648 (1) | 2 | 1871 | 200  | 결과 표 3개 | ✅ | ✅ |
| D12 | 가격 대비 성능이 좋은 그래픽카드 5개 | answerable | answerable (0.92) | 187 | 1412 (1) | 4 | 1653 | 200  | 결과 표 5개 | ✅ | ✅ |
| D13 | 하이엔드급 AM5 메인보드 | answerable | answerable (0.60) | 199 | 1755 (1) | 2 | 1995 | 200  | 결과 표 39개 | ✅ | ✅ |
| D14 | PCIe 5.0급 2TB SSD | answerable | answerable (0.35) | 188 | 1464 (1) | 2 | 1671 | 200  | 0행 | ✅ | ✅ |
| D15 | 내장그래픽 빠진 인텔 F 모델 CPU | answerable | answerable (0.95) | 196 | 1592 (1) | 3 | 1867 | 200  | 결과 표 78개 | ✅ | ✅ |
| D16 | RTX 5060 Ti에 쓸 수 있는 플래티넘 이상 파워 중 싼 5개 | answerable | answerable (0.70) | 213 | 1576 (1) | 4 | 1807 | 200  | 결과 표 5개 | ✅ | ✅ |
| D17 | 1테라 SSD 중 쓰기 6000 이상 | answerable | answerable (0.96) | 317 | 1509 (1) | 2 | 1863 | 200  | 결과 표 54개 | ✅ | ✅ |
| D18 | 울트라와이드 OLED 모니터 | answerable | answerable (0.91) | 330 | 1561 (1) | 2 | 1919 | 200  | 결과 표 19개 | ✅ | ✅ |
| D19 | DP 2.1b 되는 그래픽카드 | answerable | answerable (0.89) | 301 | 1455 (1) | 3 | 1808 | 200  | 결과 표 83개 | ✅ | ✅ |
| D20 | 라이젠9 X3D CPU | answerable | answerable (0.89) | 246 | 1438 (1) | 1 | 1698 | 200  | 0행 | ✅ | ✅ |
| D21 | 브론즈 이하 등급 파워 중 600W 이하 | answerable | answerable (0.36) | 198 | 1574 (1) | 2 | 1823 | 200  | 결과 표 46개 | ✅ | ✅ |
| D22 | 라이젠7 9700X랑 맞는 보드 중 경고 없는 것 | answerable | answerable (0.92) | 209 | 2052 (1) | 33 | 2365 | 200  | 결과 표 100개 · 잘림 | ✅ | ✅ |
| D23 | DDR5 32기가 단품 램 | answerable | answerable (0.92) | 243 | 1459 (1) | 2 | 1729 | 200  | 결과 표 17개 | ✅ | ✅ |
| D24 | 4K OLED 모니터 싼 순 | answerable | answerable (0.96) | 207 | 1438 (1) | 2 | 1692 | 200  | 결과 표 22개 | ✅ | ✅ |
| D25 | 지포스 50 시리즈 중 VRAM 16기가 이상 | answerable | answerable (0.47) | 214 | 1449 (1) | 3 | 1701 | 200  | 결과 표 50개 | ✅ | ✅ |
| D26 | 라데온 RX 9070에 충분한 1000W 이상 파워 | answerable | answerable (0.71) | 193 | 1712 (1) | 7 | 1965 | 200  | 결과 표 100개 · 잘림 | ✅ | ✅ |
| D27 | 160만원으로 QHD 게임용 PC 맞춰줘 | recommendation | recommendation (0.99) | 251 | 2903 (1) | 13 | 3192 | 200  | 결과 표 6개 | ✅ | ✅ |
| D28 | 인텔 CPU로 110만원 견적 짜줘 | recommendation | recommendation (0.91) | 204 | 4381 (2) | 4 | 4624 | 200  | 결과 표 6개 | ✅ | ✅ |
| D29 | 60만원 사무용 본체, 내장그래픽으로 | recommendation | recommendation (0.50) | 190 | 2216 (1) | 3 | 2427 | 200  | 결과 표 5개 | ✅ | ✅ |
| D30 | 라이젠 CPU에 라데온 그래픽카드로 170만원 견적 | recommendation | recommendation (0.79) | 210 | 2701 (1) | 6 | 2936 | 200  | 결과 표 3개 | ✅ | ✅ |

## 난이도별 정확도

정답 = 정답 SQL 과 결과 키 일치(견적은 칸·호환·예산 검사 모두 통과). 거절·생성 실패·오류도 분모에 넣는다.

| 레벨 | 질문 | 정답 | 실행됐지만 오답 | 거절·실패 | **정답률** |
|---|---|---|---|---|---|
| Level 2 | 10 | 9 | 1 | 0 | **9/10 (90%)** |
| Level 3 | 20 | 16 | 4 | 0 | **16/20 (80%)** |
| 전체 | 30 | 25 | 5 | 0 | **25/30 (83%)** |

### 오류 사례

| 레벨 | ID | 질문 | 분류 | 행 | 내용 |
|---|---|---|---|---|---|
| 2 | D07 | B760 보드에 꽂으면 W4 경고가 나는 CPU | 실행됐지만 오답 | 100 | 정답 60행 / 결과 2행, 정밀도 1.0 재현율 0.033 |
| 3 | D14 | PCIe 5.0급 2TB SSD | 실행됐지만 오답 | 0 | 정답 20행 / 결과 0행, 정밀도 None 재현율 0.0 |
| 3 | D16 | RTX 5060 Ti에 쓸 수 있는 플래티넘 이상 파워 중 싼 5개 | 실행됐지만 오답 | 5 | 정답 5행 / 결과 None행, 정밀도 None 재현율 None |
| 3 | D20 | 라이젠9 X3D CPU | 실행됐지만 오답 | 0 | 정답 10행 / 결과 0행, 정밀도 None 재현율 0.0 |
| 3 | D30 | 라이젠 CPU에 라데온 그래픽카드로 170만원 견적 | 실행됐지만 오답 | 3 | 견적: CPU 칸 있음; 견적: MAINBOARD 칸 있음; 견적: RAM 칸 있음 |

## 쿼리 품질

통과(200)한 질문의 SQL 을 모두 펼쳐 둔다. 질문 파일에 채점 기준(`sql_checks`, `gold`)이 있으면 점수를 매긴다.

| 지표 | 값 |
|---|---|
| 채점한 질문 | 30 |
| 규칙 통과 | 88/97 (91%) |
| 모든 규칙 통과한 질문 | 25/30 (83%) |
| **정답 결과 일치** | 22/25 (88%) |
| 평균 정밀도 / 재현율 | 1.00 / 0.87 (결과 키가 있는 23건) |

| ID | 질문 | 행 | 잘림 | 정답 행 | 정밀도 / 재현율 | 규칙 | 걸린 규칙 |
|---|---|---|---|---|---|---|---|
| D01 | MSI B850 메인보드 가격 낮은 순 | 5 | - | 5 | 1.0 / 1.0 | 2/2 | ✅ |
| D02 | 16코어 이상 CPU 중 가장 싼 3개 | 3 | - | 3 | 1.0 / 1.0 | 2/2 | ✅ |
| D03 | 인텔 코어 i5-14600K와 호환되는 메인보드 중 가장 비싼 3개 | 3 | - | 3 | 1.0 / 1.0 | 2/2 | ✅ |
| D04 | 파워 폼팩터별 평균 가격 | 2 | - | 2 | 1.0 / 1.0 | 2/2 | ✅ |
| D05 | VRAM 16GB 이상 그래픽카드의 제조사별 개수 | 11 | - | 11 | 1.0 / 1.0 | 2/2 | ✅ |
| D06 | DDR4 램 평균 가격보다 비싼 DDR4 램 | 45 | - | 45 | 1.0 / 1.0 | 2/2 | ✅ |
| D07 | B760 보드에 꽂으면 W4 경고가 나는 CPU | 100 | 예 | 60 | 1.0 / 0.033 | 1/2 | 정답 결과 일치 (subset · 잘려서 subset 으로 비교 · 중복 행 98개 (고유 키 2개)) |
| D08 | 램 4개 꽂았을 때 DDR5 4400까지 지원하는 CPU | 75 | - | 75 | 1.0 / 1.0 | 2/2 | ✅ |
| D09 | 10TB 이상 HDD 중 TB당 가격이 가장 싼 5개 | 5 | - | 5 | 1.0 / 1.0 | 2/2 | ✅ |
| D10 | 칩셋별 AM5 메인보드 개수 | 9 | - | 9 | 1.0 / 1.0 | 2/2 | ✅ |
| D11 | 24인치 게이밍 모니터 중 가장 싼 3개 | 3 | - | 3 | 1.0 / 1.0 | 2/2 | ✅ |
| D12 | 가격 대비 성능이 좋은 그래픽카드 5개 | 5 | - | 5 | 1.0 / 1.0 | 2/2 | ✅ |
| D13 | 하이엔드급 AM5 메인보드 | 39 | - | 39 | 1.0 / 1.0 | 2/2 | ✅ |
| D14 | PCIe 5.0급 2TB SSD | 0 | - | 20 | None / 0.0 | 0/2 | rows nonzero (실제 0); 정답 결과 일치 (set) |
| D15 | 내장그래픽 빠진 인텔 F 모델 CPU | 78 | - | 78 | 1.0 / 1.0 | 2/2 | ✅ |
| D16 | RTX 5060 Ti에 쓸 수 있는 플래티넘 이상 파워 중 싼 5개 | 5 | - | 5 | 결과에 키 컬럼이 없음 (후보: module_id) | 1/2 | 정답 결과 일치 (subset) |
| D17 | 1테라 SSD 중 쓰기 6000 이상 | 54 | - | 54 | 1.0 / 1.0 | 2/2 | ✅ |
| D18 | 울트라와이드 OLED 모니터 | 19 | - | 19 | 1.0 / 1.0 | 2/2 | ✅ |
| D19 | DP 2.1b 되는 그래픽카드 | 83 | - | 83 | 1.0 / 1.0 | 2/2 | ✅ |
| D20 | 라이젠9 X3D CPU | 0 | - | 10 | None / 0.0 | 0/2 | rows nonzero (실제 0); 정답 결과 일치 (set) |
| D21 | 브론즈 이하 등급 파워 중 600W 이하 | 46 | - | 46 | 1.0 / 1.0 | 2/2 | ✅ |
| D22 | 라이젠7 9700X랑 맞는 보드 중 경고 없는 것 | 100 | 예 | 112 | 1.0 / 0.893 | 2/2 | ✅ |
| D23 | DDR5 32기가 단품 램 | 17 | - | 17 | 1.0 / 1.0 | 2/2 | ✅ |
| D24 | 4K OLED 모니터 싼 순 | 22 | - | 22 | 1.0 / 1.0 | 2/2 | ✅ |
| D25 | 지포스 50 시리즈 중 VRAM 16기가 이상 | 50 | - | 50 | 1.0 / 1.0 | 2/2 | ✅ |
| D26 | 라데온 RX 9070에 충분한 1000W 이상 파워 | 100 | 예 | 119 | 1.0 / 0.84 | 2/2 | ✅ |
| D27 | 160만원으로 QHD 게임용 PC 맞춰줘 | 6 | - | - | - | 11/11 | ✅ |
| D28 | 인텔 CPU로 110만원 견적 짜줘 | 6 | - | - | - | 12/12 | ✅ |
| D29 | 60만원 사무용 본체, 내장그래픽으로 | 5 | - | - | - | 11/11 | ✅ |
| D30 | 라이젠 CPU에 라데온 그래픽카드로 170만원 견적 | 3 | - | - | - | 8/11 | 견적: CPU 칸 있음; 견적: MAINBOARD 칸 있음; 견적: RAM 칸 있음 |

### 통과한 질문의 SQL

#### D01 MSI B850 메인보드 가격 낮은 순

5행 · 생성 4727 ms (시도 1) · 실행 7 ms · 규칙 2/2

```sql
SELECT m.* FROM modules m JOIN main_boards mb ON mb.module_id = m.module_id WHERE m.brand = 'MSI' AND mb.chipset = 'B850' ORDER BY m.price ASC
```

#### D02 16코어 이상 CPU 중 가장 싼 3개

3행 · 생성 1534 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.* FROM modules m JOIN cpus c ON c.module_id = m.module_id WHERE c.cores >= 16 ORDER BY m.price ASC LIMIT 3
```

#### D03 인텔 코어 i5-14600K와 호환되는 메인보드 중 가장 비싼 3개

3행 · 생성 1846 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*
FROM v_cpu_board_compat v
JOIN modules m ON m.module_id = v.board_id
WHERE v.cpu_id = (
    SELECT mc.module_id
    FROM modules mc
    JOIN cpus c ON c.module_id = mc.module_id
    WHERE mc.name LIKE '%i5-14600K%'
    ORDER BY mc.price ASC
    LIMIT 1
)
ORDER BY m.price DESC
LIMIT 3
```

#### D04 파워 폼팩터별 평균 가격

2행 · 생성 1827 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT p.form_factor, AVG(m.price) AS avg_price FROM power p JOIN modules m ON m.module_id = p.module_id GROUP BY p.form_factor ORDER BY avg_price ASC
```

#### D05 VRAM 16GB 이상 그래픽카드의 제조사별 개수

11행 · 생성 1458 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.brand, COUNT(*) AS count FROM modules m JOIN graphic_cards g ON g.module_id = m.module_id WHERE g.memory_capacity >= 16 GROUP BY m.brand ORDER BY count DESC
```

#### D06 DDR4 램 평균 가격보다 비싼 DDR4 램

45행 · 생성 1315 ms (시도 1) · 실행 2 ms · 규칙 2/2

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

100행 · 생성 1581 ms (시도 1) · 실행 25 ms · 규칙 1/2

```sql
SELECT m.*, c.socket, c.cores, c.threads, c.tdp_watt, c.overclockable
FROM v_cpu_board_warnings w
JOIN main_boards mb ON mb.module_id = w.board_id
JOIN modules m ON m.module_id = w.cpu_id
JOIN cpus c ON c.module_id = w.cpu_id
WHERE mb.chipset = 'B760' AND w.warning_code = 'W4'
ORDER BY m.price ASC
```

- 정답에 있는데 빠진 키: 1212, 1213, 1220, 1221, 1222, 1223, 1227, 1228, 1229, 1230
- 정답에 없는데 나온 키: 없음

- 걸린 규칙: 정답 결과 일치 (subset · 잘려서 subset 으로 비교 · 중복 행 98개 (고유 키 2개))

#### D08 램 4개 꽂았을 때 DDR5 4400까지 지원하는 CPU

75행 · 생성 1558 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.module_id, m.name, m.brand, m.price, m.performance_score, cm.max_clock_4dimm
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
JOIN cpu_memory_clocks cm ON cm.cpu_id = c.module_id
WHERE cm.memory_spec = 'DDR5' AND cm.max_clock_4dimm >= 4400
ORDER BY m.performance_score DESC, m.price ASC
```

#### D09 10TB 이상 HDD 중 TB당 가격이 가장 싼 5개

5행 · 생성 1179 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, h.capacity, h.rpm, h.buffer_memory, (m.price * 1.0 / h.capacity) AS price_per_tb
FROM modules m
JOIN hdds h ON h.module_id = m.module_id
WHERE h.capacity >= 10
ORDER BY price_per_tb ASC
LIMIT 5
```

#### D10 칩셋별 AM5 메인보드 개수

9행 · 생성 1374 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT mb.chipset, COUNT(*) AS board_count
FROM modules m
JOIN main_boards mb ON mb.module_id = m.module_id
WHERE mb.socket = 'AM5'
GROUP BY mb.chipset
ORDER BY board_count DESC
```

#### D11 24인치 게이밍 모니터 중 가장 싼 3개

3행 · 생성 1648 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, mon.*
FROM modules m
JOIN monitors mon ON mon.module_id = m.module_id
WHERE mon.screen_size >= 23.8 AND mon.screen_size < 25
  AND mon.refresh_rate >= 144
ORDER BY m.price ASC
LIMIT 3
```

#### D12 가격 대비 성능이 좋은 그래픽카드 5개

5행 · 생성 1412 ms (시도 1) · 실행 4 ms · 규칙 2/2

```sql
SELECT m.*, g.chipset, g.memory_capacity,
       ROUND(m.performance_score / NULLIF(m.price, 0) * 10000, 2) AS score_per_10k_won
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'GPU')
ORDER BY (m.performance_score / NULLIF(m.price, 0)) DESC
LIMIT 5
```

#### D13 하이엔드급 AM5 메인보드

39행 · 생성 1755 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, mb.chipset, mb.form_factor FROM modules m JOIN main_boards mb ON mb.module_id = m.module_id WHERE mb.socket = 'AM5' AND mb.chipset IN ('X670', 'X670E', 'X870', 'X870E') ORDER BY m.price ASC
```

#### D14 PCIe 5.0급 2TB SSD

0행 · 생성 1464 ms (시도 1) · 실행 2 ms · 규칙 0/2

```sql
SELECT m.*, s.*
FROM modules m
JOIN ssds s ON s.module_id = m.module_id
WHERE s.capacity BETWEEN 1920 AND 2048
  AND m.name LIKE '%PCIe 5.0%'
```

- 정답에 있는데 빠진 키: 2362, 2403, 2404, 2494, 2495, 2506, 2507, 2525, 2526, 2531
- 정답에 없는데 나온 키: 없음

- 걸린 규칙: rows nonzero (실제 0); 정답 결과 일치 (set)

#### D15 내장그래픽 빠진 인텔 F 모델 CPU

78행 · 생성 1592 ms (시도 1) · 실행 3 ms · 규칙 2/2

```sql
SELECT m.*, c.cores, c.threads, c.socket, c.tdp_watt, c.overclockable
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE (m.brand = '인텔' OR m.brand = 'Intel')
  AND c.has_graphics = 0
ORDER BY m.price ASC
```

#### D16 RTX 5060 Ti에 쓸 수 있는 플래티넘 이상 파워 중 싼 5개

5행 · 생성 1576 ms (시도 1) · 실행 4 ms · 규칙 1/2

```sql
SELECT m.name, m.price, p.rated_power, p.certification, p.has_16pin, p.pcie_8pin_count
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

- 걸린 규칙: 정답 결과 일치 (subset)

#### D17 1테라 SSD 중 쓰기 6000 이상

54행 · 생성 1509 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, s.capacity, s.write_speed FROM modules m JOIN ssds s ON s.module_id = m.module_id WHERE s.capacity BETWEEN 960 AND 1024 AND s.write_speed >= 6000
```

#### D18 울트라와이드 OLED 모니터

19행 · 생성 1561 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, mo.screen_size, mo.resolution, mo.panel_type, mo.refresh_rate, mo.aspect_ratio
FROM modules m
JOIN monitors mo ON mo.module_id = m.module_id
WHERE mo.panel_type = 'OLED'
  AND mo.aspect_ratio IN ('21:9', '32:9')
ORDER BY m.price ASC
```

#### D19 DP 2.1b 되는 그래픽카드

83행 · 생성 1455 ms (시도 1) · 실행 3 ms · 규칙 2/2

```sql
SELECT m.*, g.*
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.ports LIKE '%DP 2.1b%'
ORDER BY m.performance_score DESC
```

#### D20 라이젠9 X3D CPU

0행 · 생성 1438 ms (시도 1) · 실행 1 ms · 규칙 0/2

```sql
SELECT m.*, c.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'CPU')
  AND m.name LIKE '%라이젠9 X3D%'
```

- 정답에 있는데 빠진 키: 121, 123, 134, 136, 1402, 1403, 1405, 1406, 1422, 1425
- 정답에 없는데 나온 키: 없음

- 걸린 규칙: rows nonzero (실제 0); 정답 결과 일치 (set)

#### D21 브론즈 이하 등급 파워 중 600W 이하

46행 · 생성 1574 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url, p.rated_power, p.certification, p.form_factor, p.has_16pin, p.pcie_8pin_count FROM modules m JOIN power p ON p.module_id = m.module_id WHERE p.rated_power <= 600 AND p.certification IN ('80PLUS STANDARD', '80PLUS BRONZE') ORDER BY m.price ASC
```

#### D22 라이젠7 9700X랑 맞는 보드 중 경고 없는 것

100행 · 생성 2052 ms (시도 1) · 실행 33 ms · 규칙 2/2

```sql
SELECT m.*
FROM v_cpu_board_compat v
JOIN main_boards mb ON mb.module_id = v.board_id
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
    WHERE w.cpu_id = v.cpu_id
      AND w.board_id = v.board_id
)
ORDER BY m.price ASC
```

- 정답에 있는데 빠진 키: 1551, 1554, 1555, 1575, 1579, 1581, 229, 230, 232, 247
- 정답에 없는데 나온 키: 없음

#### D23 DDR5 32기가 단품 램

17행 · 생성 1459 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.* FROM modules m JOIN rams r ON r.module_id = m.module_id WHERE r.memory_spec = 'DDR5' AND r.capacity = 32 AND r.package_count = 1 ORDER BY m.price ASC
```

#### D24 4K OLED 모니터 싼 순

22행 · 생성 1438 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, mon.screen_size, mon.resolution, mon.panel_type, mon.refresh_rate, mon.aspect_ratio
FROM modules m
JOIN monitors mon ON mon.module_id = m.module_id
WHERE mon.resolution LIKE '%3840x2160%' AND mon.panel_type = 'OLED'
ORDER BY m.price ASC
```

#### D25 지포스 50 시리즈 중 VRAM 16기가 이상

50행 · 생성 1449 ms (시도 1) · 실행 3 ms · 규칙 2/2

```sql
SELECT m.*, g.chipset, g.memory_type, g.memory_capacity
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.chipset LIKE 'GeForce RTX 5%' AND g.memory_capacity >= 16
ORDER BY m.price ASC
```

#### D26 라데온 RX 9070에 충분한 1000W 이상 파워

100행 · 생성 1712 ms (시도 1) · 실행 7 ms · 규칙 2/2

```sql
SELECT m.*, p.rated_power, p.certification, p.has_16pin, p.pcie_8pin_count
FROM power p
JOIN modules m ON m.module_id = p.module_id
WHERE p.module_id IN (
    SELECT v.power_id
    FROM v_gpu_power_compat v
    JOIN graphic_cards g ON g.module_id = v.gpu_id
    WHERE g.chipset = 'Radeon RX 9070'
    GROUP BY v.power_id
    HAVING COUNT(*) = (SELECT COUNT(*) FROM graphic_cards WHERE chipset = 'Radeon RX 9070')
) AND p.rated_power >= 1000
ORDER BY m.price ASC
```

- 정답에 있는데 빠진 키: 2152, 2153, 2179, 2185, 2186, 2187, 2291, 2293, 2294, 2296
- 정답에 없는데 나온 키: 없음

#### D27 160만원으로 QHD 게임용 PC 맞춰줘

6행 · 생성 2903 ms (시도 1) · 실행 13 ms · 규칙 11/11

```sql
WITH cpu AS (
  SELECT c.module_id
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE c.cores >= 6
  ORDER BY (m.price <= 300000) DESC,
           CASE WHEN m.price <= 300000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
board AS (
  SELECT v.board_id AS module_id
  FROM v_cpu_board_compat v
  JOIN cpu ON cpu.module_id = v.cpu_id
  JOIN modules m ON m.module_id = v.board_id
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
  WHERE r.capacity >= 16 AND r.package_count >= 2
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
  ORDER BY (m.price <= 600000) DESC,
           CASE WHEN m.price <= 600000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
psu AS (
  SELECT v.power_id AS module_id
  FROM v_gpu_power_compat v
  JOIN gpu ON gpu.module_id = v.gpu_id
  JOIN modules m ON m.module_id = v.power_id
  ORDER BY (m.price <= 100000) DESC,
           CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ssd AS (
  SELECT s.module_id
  FROM ssds s
  JOIN modules m ON m.module_id = s.module_id
  WHERE s.capacity >= 500
  ORDER BY (m.price <= 200000) DESC,
           CASE WHEN m.price <= 200000 THEN m.performance_score END DESC,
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

6행 · 생성 4381 ms (시도 2) · 실행 4 ms · 규칙 12/12

```sql
WITH cpu AS (
  SELECT c.module_id
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE m.brand = '인텔'
  ORDER BY (m.price <= 300000) DESC,
           CASE WHEN m.price <= 300000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
board AS (
  SELECT v.board_id AS module_id
  FROM v_cpu_board_compat v
  JOIN cpu ON cpu.module_id = v.cpu_id
  JOIN modules m ON m.module_id = v.board_id
  ORDER BY (m.price <= 200000) DESC,
           CASE WHEN m.price <= 200000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ram AS (
  SELECT v.ram_id AS module_id
  FROM v_ram_board_compat v
  JOIN board ON board.module_id = v.board_id
  JOIN rams r ON r.module_id = v.ram_id
  JOIN modules m ON m.module_id = v.ram_id
  ORDER BY (m.price <= 150000) DESC,
           CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
gpu AS (
  SELECT g.module_id
  FROM graphic_cards g
  JOIN modules m ON m.module_id = g.module_id
  ORDER BY (m.price <= 250000) DESC,
           CASE WHEN m.price <= 250000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
psu AS (
  SELECT v.power_id AS module_id
  FROM v_gpu_power_compat v
  JOIN gpu ON gpu.module_id = v.gpu_id
  JOIN modules m ON m.module_id = v.power_id
  ORDER BY (m.price <= 50000) DESC,
           CASE WHEN m.price <= 50000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ssd AS (
  SELECT s.module_id
  FROM ssds s
  JOIN modules m ON m.module_id = s.module_id
  ORDER BY (m.price <= 150000) DESC,
           CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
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

#### D29 60만원 사무용 본체, 내장그래픽으로

5행 · 생성 2216 ms (시도 1) · 실행 3 ms · 규칙 11/11

```sql
WITH cpu AS (
    SELECT c.module_id
    FROM cpus c
    JOIN modules m ON m.module_id = c.module_id
    WHERE c.has_graphics = 1
      AND m.price <= 150000
    ORDER BY (m.price <= 150000) DESC,
             CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
board AS (
    SELECT v.board_id AS module_id
    FROM v_cpu_board_compat v
    JOIN cpu ON cpu.module_id = v.cpu_id
    JOIN main_boards mb ON mb.module_id = v.board_id
    JOIN modules m ON m.module_id = v.board_id
    WHERE mb.has_video_output = 1
      AND m.price <= 150000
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
    WHERE r.capacity >= 8
      AND m.price <= 100000
    ORDER BY (m.price <= 100000) DESC,
             CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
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
psu AS (
    SELECT p.module_id
    FROM power p
    JOIN modules m ON m.module_id = p.module_id
    WHERE m.price <= 80000
    ORDER BY (m.price <= 80000) DESC,
             CASE WHEN m.price <= 80000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
picked AS (
    SELECT module_id FROM cpu
    UNION ALL SELECT module_id FROM board
    UNION ALL SELECT module_id FROM ram
    UNION ALL SELECT module_id FROM ssd
    UNION ALL SELECT module_id FROM psu
)
SELECT ct.category_name,
       m.*,
       SUM(m.price) OVER () AS total_price
FROM picked p
JOIN modules m ON m.module_id = p.module_id
JOIN categories ct ON ct.category_id = m.category_id
ORDER BY m.category_id
```

#### D30 라이젠 CPU에 라데온 그래픽카드로 170만원 견적

3행 · 생성 2701 ms (시도 1) · 실행 6 ms · 규칙 8/11

```sql
WITH cpu AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN cpus c ON c.module_id = m.module_id
    WHERE m.brand = 'AMD' AND m.name LIKE '%Ryzen%'
    ORDER BY (m.price <= 300000) DESC, m.performance_score DESC, m.price ASC
    LIMIT 1
),

gpu AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN graphic_cards g ON g.module_id = m.module_id
    WHERE g.chipset LIKE 'Radeon%'
    ORDER BY (m.price <= 600000) DESC, m.performance_score DESC, m.price ASC
    LIMIT 1
),

board AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN v_cpu_board_compat v ON v.board_id = m.module_id
    WHERE v.cpu_id = (SELECT module_id FROM cpu)
    ORDER BY (m.price <= 150000) DESC, m.performance_score DESC, m.price ASC
    LIMIT 1
),

ram AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN v_ram_board_compat v ON v.ram_id = m.module_id
    WHERE v.board_id = (SELECT module_id FROM board)
    ORDER BY (m.price <= 150000) DESC, m.performance_score DESC, m.price ASC
    LIMIT 1
),

ssd AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN ssds s ON s.module_id = m.module_id
    ORDER BY (m.price <= 200000) DESC, m.performance_score DESC, m.price ASC
    LIMIT 1
),

power AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN v_gpu_power_compat v ON v.power_id = m.module_id
    WHERE v.gpu_id = (SELECT module_id FROM gpu)
    ORDER BY (m.price <= 100000) DESC, m.performance_score DESC, m.price ASC
    LIMIT 1
)
SELECT *, SUM(price) OVER () AS total_price
FROM (
    SELECT * FROM cpu
    UNION ALL
    SELECT * FROM gpu
    UNION ALL
    SELECT * FROM board
    UNION ALL
    SELECT * FROM ram
    UNION ALL
    SELECT * FROM ssd
    UNION ALL
    SELECT * FROM power
) t
```

- 걸린 규칙: 견적: CPU 칸 있음; 견적: MAINBOARD 칸 있음; 견적: RAM 칸 있음

## 질문별 상세

<details><summary><b>D01</b> MSI B850 메인보드 가격 낮은 순 — pass · 결과 표 5개</summary>

- 의도: L2
- 요청: `{"question": "MSI B850 메인보드 가격 낮은 순", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.91, "model": "jev-1.14.0", "latency_ms": 233, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 5170 ms = 판정 233 + 생성 4727 + 실행 7 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1242", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.910", "retry_count": "1", "latency_ms": "5030"}
- 결과: 5행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.* FROM modules m JOIN main_boards mb ON mb.module_id = m.module_id WHERE m.brand = 'MSI' AND mb.chipset = 'B850' ORDER BY m.price ASC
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.99, "model": "jev-1.14.0", "latency_ms": 202, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1788 ms = 판정 202 + 생성 1534 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1243", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.990", "retry_count": "1", "latency_ms": "1746"}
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.99, "model": "jev-1.14.0", "latency_ms": 198, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2099 ms = 판정 198 + 생성 1846 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1244", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.990", "retry_count": "1", "latency_ms": "2056"}
- 결과: 3행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM v_cpu_board_compat v
JOIN modules m ON m.module_id = v.board_id
WHERE v.cpu_id = (
    SELECT mc.module_id
    FROM modules mc
    JOIN cpus c ON c.module_id = mc.module_id
    WHERE mc.name LIKE '%i5-14600K%'
    ORDER BY mc.price ASC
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
  "image_url": null
 },
 {
  "module_id": 1437,
  "category_id": 2,
  "name": "ASUS ROG MAXIMUS Z790 HERO 화이트",
  "brand": "ASUS",
  "price": 937000,
  "performance_score": null,
  "image_url": null
 },
 {
  "module_id": 1448,
  "category_id": 2,
  "name": "MSI MEG Z790 ACE MAX WIFI",
  "brand": "MSI",
  "price": 929000,
  "performance_score": null,
  "image_url": null
 }
]
```

</details>

<details><summary><b>D04</b> 파워 폼팩터별 평균 가격 — pass · 결과 표 2개</summary>

- 의도: L2
- 요청: `{"question": "파워 폼팩터별 평균 가격", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.95, "model": "jev-1.14.0", "latency_ms": 192, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2057 ms = 판정 192 + 생성 1827 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1245", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.950", "retry_count": "1", "latency_ms": "2025"}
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.99, "model": "jev-1.14.0", "latency_ms": 193, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1699 ms = 판정 193 + 생성 1458 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1246", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.990", "retry_count": "1", "latency_ms": "1664"}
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.98, "model": "jev-1.14.0", "latency_ms": 197, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1556 ms = 판정 197 + 생성 1315 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1247", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.980", "retry_count": "1", "latency_ms": "1518"}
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

<details><summary><b>D07</b> B760 보드에 꽂으면 W4 경고가 나는 CPU — pass · 결과 표 100개 · 잘림</summary>

- 의도: L2
- 요청: `{"question": "B760 보드에 꽂으면 W4 경고가 나는 CPU", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.9, "model": "jev-1.14.0", "latency_ms": 208, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1838 ms = 판정 208 + 생성 1581 + 실행 25 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1248", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.900", "retry_count": "1", "latency_ms": "1817"}
- 결과: 100행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, socket, cores, threads, tdp_watt, overclockable

```sql
SELECT m.*, c.socket, c.cores, c.threads, c.tdp_watt, c.overclockable
FROM v_cpu_board_warnings w
JOIN main_boards mb ON mb.module_id = w.board_id
JOIN modules m ON m.module_id = w.cpu_id
JOIN cpus c ON c.module_id = w.cpu_id
WHERE mb.chipset = 'B760' AND w.warning_code = 'W4'
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1214,
  "category_id": 1,
  "name": "인텔 코어 i5-12600KF (멀티팩)",
  "brand": "인텔",
  "price": 228000,
  "performance_score": 27600,
  "image_url": null,
  "socket": "LGA1700",
  "cores": 10,
  "threads": 16,
  "tdp_watt": 125,
  "overclockable": true
 },
 {
  "module_id": 1214,
  "category_id": 1,
  "name": "인텔 코어 i5-12600KF (멀티팩)",
  "brand": "인텔",
  "price": 228000,
  "performance_score": 27600,
  "image_url": null,
  "socket": "LGA1700",
  "cores": 10,
  "threads": 16,
  "tdp_watt": 125,
  "overclockable": true
 },
 {
  "module_id": 1214,
  "category_id": 1,
  "name": "인텔 코어 i5-12600KF (멀티팩)",
  "brand": "인텔",
  "price": 228000,
  "performance_score": 27600,
  "image_url": null,
  "socket": "LGA1700",
  "cores": 10,
  "threads": 16,
  "tdp_watt": 125,
  "overclockable": true
 },
 {
  "module_id": 1214,
  "category_id": 1,
  "name": "인텔 코어 i5-12600KF (멀티팩)",
  "brand": "인텔",
  "price": 228000,
  "performance_score": 27600,
  "image_url": null,
  "socket": "LGA1700",
  "cores": 10,
  "threads": 16,
  "tdp_watt": 125,
  "overclockable": true
 },
 {
  "module_id": 1214,
  "category_id": 1,
  "name": "인텔 코어 i5-12600KF (멀티팩)",
  "brand": "인텔",
  "price": 228000,
  "performance_score": 27600,
  "image_url": null,
  "socket": "LGA1700",
  "cores": 10,
  "threads": 16,
  "tdp_watt": 125,
  "overclockable": true
 }
]
```

</details>

<details><summary><b>D08</b> 램 4개 꽂았을 때 DDR5 4400까지 지원하는 CPU — pass · 결과 표 75개</summary>

- 의도: L2
- 요청: `{"question": "램 4개 꽂았을 때 DDR5 4400까지 지원하는 CPU", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.92, "model": "jev-1.14.0", "latency_ms": 202, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1826 ms = 판정 202 + 생성 1558 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1249", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.920", "retry_count": "1", "latency_ms": "1770"}
- 결과: 75행, 컬럼 module_id, name, brand, price, performance_score, max_clock_4dimm

```sql
SELECT m.module_id, m.name, m.brand, m.price, m.performance_score, cm.max_clock_4dimm
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
JOIN cpu_memory_clocks cm ON cm.cpu_id = c.module_id
WHERE cm.memory_spec = 'DDR5' AND cm.max_clock_4dimm >= 4400
ORDER BY m.performance_score DESC, m.price ASC
```

```json
[
 {
  "module_id": 1312,
  "name": "인텔 코어 i9-14900KS (병행수입)",
  "brand": "인텔",
  "price": 769000,
  "performance_score": 63000,
  "max_clock_4dimm": 4400
 },
 {
  "module_id": 1311,
  "name": "인텔 코어 i9-14900KS (벌크)",
  "brand": "인텔",
  "price": 788000,
  "performance_score": 63000,
  "max_clock_4dimm": 4400
 },
 {
  "module_id": 68,
  "name": "인텔 코어 i9-14900KS",
  "brand": "인텔",
  "price": 849000,
  "performance_score": 63000,
  "max_clock_4dimm": 4400
 },
 {
  "module_id": 1272,
  "name": "인텔 코어 i9-13900KS (병행수입)",
  "brand": "인텔",
  "price": 733000,
  "performance_score": 62000,
  "max_clock_4dimm": 4400
 },
 {
  "module_id": 1271,
  "name": "인텔 코어 i9-13900KS (멀티팩)",
  "brand": "인텔",
  "price": 763000,
  "performance_score": 62000,
  "max_clock_4dimm": 4400
 }
]
```

</details>

<details><summary><b>D09</b> 10TB 이상 HDD 중 TB당 가격이 가장 싼 5개 — pass · 결과 표 5개</summary>

- 의도: L2
- 요청: `{"question": "10TB 이상 HDD 중 TB당 가격이 가장 싼 5개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.99, "model": "jev-1.14.0", "latency_ms": 199, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1401 ms = 판정 199 + 생성 1179 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1250", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.990", "retry_count": "1", "latency_ms": "1384"}
- 결과: 5행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, capacity, rpm, buffer_memory, price_per_tb

```sql
SELECT m.*, h.capacity, h.rpm, h.buffer_memory, (m.price * 1.0 / h.capacity) AS price_per_tb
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
  "price_per_tb": 27571.42857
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
  "price_per_tb": 28055.55556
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
  "price_per_tb": 28071.42857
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
  "price_per_tb": 28318.18182
 }
]
```

</details>

<details><summary><b>D10</b> 칩셋별 AM5 메인보드 개수 — pass · 결과 표 9개</summary>

- 의도: L2
- 요청: `{"question": "칩셋별 AM5 메인보드 개수", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.96, "model": "jev-1.14.0", "latency_ms": 204, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1598 ms = 판정 204 + 생성 1374 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1251", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.960", "retry_count": "1", "latency_ms": "1586"}
- 결과: 9행, 컬럼 chipset, board_count

```sql
SELECT mb.chipset, COUNT(*) AS board_count
FROM modules m
JOIN main_boards mb ON mb.module_id = m.module_id
WHERE mb.socket = 'AM5'
GROUP BY mb.chipset
ORDER BY board_count DESC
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
  "chipset": "B850",
  "board_count": 14
 },
 {
  "chipset": "X670E",
  "board_count": 14
 },
 {
  "chipset": "X870E",
  "board_count": 9
 }
]
```

</details>

<details><summary><b>D11</b> 24인치 게이밍 모니터 중 가장 싼 3개 — pass · 결과 표 3개</summary>

- 의도: L3
- 요청: `{"question": "24인치 게이밍 모니터 중 가장 싼 3개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.96, "model": "jev-1.14.0", "latency_ms": 196, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1871 ms = 판정 196 + 생성 1648 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1252", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.960", "retry_count": "1", "latency_ms": "1851"}
- 결과: 3행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, module_id, screen_size, resolution, panel_type, refresh_rate, aspect_ratio

```sql
SELECT m.*, mon.*
FROM modules m
JOIN monitors mon ON mon.module_id = m.module_id
WHERE mon.screen_size >= 23.8 AND mon.screen_size < 25
  AND mon.refresh_rate >= 144
ORDER BY m.price ASC
LIMIT 3
```

```json
[
 {
  "module_id": 1051,
  "category_id": 8,
  "name": "MSI G2412F",
  "brand": "MSI",
  "price": 139000,
  "performance_score": 373,
  "image_url": null,
  "screen_size": 23.8,
  "resolution": "FHD (1920x1080)",
  "panel_type": "IPS",
  "refresh_rate": 180,
  "aspect_ratio": "16:9"
 },
 {
  "module_id": 2776,
  "category_id": 8,
  "name": "MSI G2412F 화이트",
  "brand": "MSI",
  "price": 141000,
  "performance_score": 373,
  "image_url": null,
  "screen_size": 23.8,
  "resolution": "FHD (1920x1080)",
  "panel_type": "IPS",
  "refresh_rate": 180,
  "aspect_ratio": "16:9"
 },
 {
  "module_id": 2777,
  "category_id": 8,
  "name": "MSI G2412F (높낮이 조절)",
  "brand": "MSI",
  "price": 147000,
  "performance_score": 373,
  "image_url": null,
  "screen_size": 23.8,
  "resolution": "FHD (1920x1080)",
  "panel_type": "IPS",
  "refresh_rate": 180,
  "aspect_ratio": "16:9"
 }
]
```

</details>

<details><summary><b>D12</b> 가격 대비 성능이 좋은 그래픽카드 5개 — pass · 결과 표 5개</summary>

- 의도: L3
- 요청: `{"question": "가격 대비 성능이 좋은 그래픽카드 5개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.92, "model": "jev-1.14.0", "latency_ms": 187, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1653 ms = 판정 187 + 생성 1412 + 실행 4 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1253", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.920", "retry_count": "1", "latency_ms": "1616"}
- 결과: 5행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, memory_capacity, score_per_10k_won

```sql
SELECT m.*, g.chipset, g.memory_capacity,
       ROUND(m.performance_score / NULLIF(m.price, 0) * 10000, 2) AS score_per_10k_won
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'GPU')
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

<details><summary><b>D13</b> 하이엔드급 AM5 메인보드 — pass · 결과 표 39개</summary>

- 의도: L3
- 요청: `{"question": "하이엔드급 AM5 메인보드", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.6, "model": "jev-1.14.0", "latency_ms": 199, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1995 ms = 판정 199 + 생성 1755 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1254", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.600", "retry_count": "1", "latency_ms": "1962"}
- 결과: 39행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, form_factor

```sql
SELECT m.*, mb.chipset, mb.form_factor FROM modules m JOIN main_boards mb ON mb.module_id = m.module_id WHERE mb.socket = 'AM5' AND mb.chipset IN ('X670', 'X670E', 'X870', 'X870E') ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1586,
  "category_id": 2,
  "name": "GIGABYTE X670 GAMING X AX V2 (병행수입)",
  "brand": "GIGABYTE",
  "price": 315000,
  "performance_score": null,
  "image_url": null,
  "chipset": "X670",
  "form_factor": "ATX"
 },
 {
  "module_id": 1584,
  "category_id": 2,
  "name": "MSI PRO X670-P WIFI (병행수입)",
  "brand": "MSI",
  "price": 322000,
  "performance_score": null,
  "image_url": null,
  "chipset": "X670",
  "form_factor": "ATX"
 },
 {
  "module_id": 254,
  "category_id": 2,
  "name": "GIGABYTE X670 GAMING X AX V2",
  "brand": "GIGABYTE",
  "price": 329000,
  "performance_score": null,
  "image_url": null,
  "chipset": "X670",
  "form_factor": "ATX"
 },
 {
  "module_id": 1585,
  "category_id": 2,
  "name": "GIGABYTE X670 GAMING X AX V2 화이트",
  "brand": "GIGABYTE",
  "price": 342000,
  "performance_score": null,
  "image_url": null,
  "chipset": "X670",
  "form_factor": "ATX"
 },
 {
  "module_id": 253,
  "category_id": 2,
  "name": "MSI PRO X670-P WIFI",
  "brand": "MSI",
  "price": 349000,
  "performance_score": null,
  "image_url": null,
  "chipset": "X670",
  "form_factor": "ATX"
 }
]
```

</details>

<details><summary><b>D14</b> PCIe 5.0급 2TB SSD — pass · 0행</summary>

- 의도: L3
- 요청: `{"question": "PCIe 5.0급 2TB SSD", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.35, "model": "jev-1.14.0", "latency_ms": 188, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1671 ms = 판정 188 + 생성 1464 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1255", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.350", "retry_count": "1", "latency_ms": "1659"}
- 결과: 0행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, module_id, form_factor, capacity, read_speed, write_speed

```sql
SELECT m.*, s.*
FROM modules m
JOIN ssds s ON s.module_id = m.module_id
WHERE s.capacity BETWEEN 1920 AND 2048
  AND m.name LIKE '%PCIe 5.0%'
```

</details>

<details><summary><b>D15</b> 내장그래픽 빠진 인텔 F 모델 CPU — pass · 결과 표 78개</summary>

- 의도: L3
- 요청: `{"question": "내장그래픽 빠진 인텔 F 모델 CPU", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.95, "model": "jev-1.14.0", "latency_ms": 196, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1867 ms = 판정 196 + 생성 1592 + 실행 3 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1256", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.950", "retry_count": "1", "latency_ms": "1795"}
- 결과: 78행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, cores, threads, socket, tdp_watt, overclockable

```sql
SELECT m.*, c.cores, c.threads, c.socket, c.tdp_watt, c.overclockable
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE (m.brand = '인텔' OR m.brand = 'Intel')
  AND c.has_graphics = 0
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
  "cores": 4,
  "threads": 8,
  "socket": "LGA1700",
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
  "cores": 4,
  "threads": 8,
  "socket": "LGA1700",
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
  "cores": 4,
  "threads": 8,
  "socket": "LGA1700",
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
  "cores": 4,
  "threads": 8,
  "socket": "LGA1700",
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
  "cores": 4,
  "threads": 8,
  "socket": "LGA1700",
  "tdp_watt": 58,
  "overclockable": false
 }
]
```

</details>

<details><summary><b>D16</b> RTX 5060 Ti에 쓸 수 있는 플래티넘 이상 파워 중 싼 5개 — pass · 결과 표 5개</summary>

- 의도: L3
- 요청: `{"question": "RTX 5060 Ti에 쓸 수 있는 플래티넘 이상 파워 중 싼 5개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.7, "model": "jev-1.14.0", "latency_ms": 213, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1807 ms = 판정 213 + 생성 1576 + 실행 4 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1257", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.700", "retry_count": "1", "latency_ms": "1797"}
- 결과: 5행, 컬럼 name, price, rated_power, certification, has_16pin, pcie_8pin_count

```sql
SELECT m.name, m.price, p.rated_power, p.certification, p.has_16pin, p.pcie_8pin_count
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
  "name": "Corsair SF600 (벌크)",
  "price": 185000,
  "rated_power": 600,
  "certification": "80PLUS PLATINUM",
  "has_16pin": false,
  "pcie_8pin_count": 2
 },
 {
  "name": "be quiet! STRAIGHT POWER 12 750W PLATINUM (벌크)",
  "price": 188000,
  "rated_power": 750,
  "certification": "80PLUS PLATINUM",
  "has_16pin": true,
  "pcie_8pin_count": 4
 },
 {
  "name": "Corsair SF600",
  "price": 203000,
  "rated_power": 600,
  "certification": "80PLUS PLATINUM",
  "has_16pin": false,
  "pcie_8pin_count": 2
 },
 {
  "name": "be quiet! STRAIGHT POWER 12 750W PLATINUM",
  "price": 204000,
  "rated_power": 750,
  "certification": "80PLUS PLATINUM",
  "has_16pin": true,
  "pcie_8pin_count": 4
 },
 {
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.96, "model": "jev-1.14.0", "latency_ms": 317, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1863 ms = 판정 317 + 생성 1509 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1258", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.960", "retry_count": "1", "latency_ms": "1831"}
- 결과: 54행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, capacity, write_speed

```sql
SELECT m.*, s.capacity, s.write_speed FROM modules m JOIN ssds s ON s.module_id = m.module_id WHERE s.capacity BETWEEN 960 AND 1024 AND s.write_speed >= 6000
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
  "write_speed": 6600
 }
]
```

</details>

<details><summary><b>D18</b> 울트라와이드 OLED 모니터 — pass · 결과 표 19개</summary>

- 의도: L3
- 요청: `{"question": "울트라와이드 OLED 모니터", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.91, "model": "jev-1.14.0", "latency_ms": 330, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1919 ms = 판정 330 + 생성 1561 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1259", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.910", "retry_count": "1", "latency_ms": "1897"}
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.89, "model": "jev-1.14.0", "latency_ms": 301, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1808 ms = 판정 301 + 생성 1455 + 실행 3 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1260", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.890", "retry_count": "1", "latency_ms": "1762"}
- 결과: 83행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, module_id, chipset, memory_type, memory_capacity, length_mm, recommended_power, uses_16pin, pcie_8pin_count, ports

```sql
SELECT m.*, g.*
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.ports LIKE '%DP 2.1b%'
ORDER BY m.performance_score DESC
```

```json
[
 {
  "module_id": 1955,
  "category_id": 4,
  "name": "MSI 지포스 RTX 5090 게이밍 X 트리오 화이트 32GB",
  "brand": "MSI",
  "price": 4874000,
  "performance_score": 40334,
  "image_url": null,
  "chipset": "GeForce RTX 5090",
  "memory_type": "GDDR7",
  "memory_capacity": 32,
  "length_mm": 392,
  "recommended_power": 1000,
  "uses_16pin": true,
  "pcie_8pin_count": 4,
  "ports": "HDMI 2.1b x1, DP 2.1b x3"
 },
 {
  "module_id": 1956,
  "category_id": 4,
  "name": "MSI 지포스 RTX 5090 게이밍 X 트리오 32GB (병행수입)",
  "brand": "MSI",
  "price": 4390000,
  "performance_score": 40334,
  "image_url": null,
  "chipset": "GeForce RTX 5090",
  "memory_type": "GDDR7",
  "memory_capacity": 32,
  "length_mm": 392,
  "recommended_power": 1000,
  "uses_16pin": true,
  "pcie_8pin_count": 4,
  "ports": "HDMI 2.1b x1, DP 2.1b x3"
 },
 {
  "module_id": 505,
  "category_id": 4,
  "name": "MSI 지포스 RTX 5090 게이밍 X 트리오 32GB",
  "brand": "MSI",
  "price": 4614000,
  "performance_score": 40334,
  "image_url": null,
  "chipset": "GeForce RTX 5090",
  "memory_type": "GDDR7",
  "memory_capacity": 32,
  "length_mm": 392,
  "recommended_power": 1000,
  "uses_16pin": true,
  "pcie_8pin_count": 4,
  "ports": "HDMI 2.1b x1, DP 2.1b x3"
 },
 {
  "module_id": 567,
  "category_id": 4,
  "name": "ASUS ROG STRIX 지포스 RTX 5090 OC 32GB",
  "brand": "ASUS",
  "price": 4696000,
  "performance_score": 40243,
  "image_url": null,
  "chipset": "GeForce RTX 5090",
  "memory_type": "GDDR7",
  "memory_capacity": 32,
  "length_mm": 380,
  "recommended_power": 1000,
  "uses_16pin": true,
  "pcie_8pin_count": 4,
  "ports": "HDMI 2.1b x1, DP 2.1b x3"
 },
 {
  "module_id": 2050,
  "category_id": 4,
  "name": "ASUS ROG STRIX 지포스 RTX 5090 OC 32GB (병행수입)",
  "brand": "ASUS",
  "price": 4400000,
  "performance_score": 40243,
  "image_url": null,
  "chipset": "GeForce RTX 5090",
  "memory_type": "GDDR7",
  "memory_capacity": 32,
  "length_mm": 380,
  "recommended_power": 1000,
  "uses_16pin": true,
  "pcie_8pin_count": 4,
  "ports": "HDMI 2.
```

</details>

<details><summary><b>D20</b> 라이젠9 X3D CPU — pass · 0행</summary>

- 의도: L3
- 요청: `{"question": "라이젠9 X3D CPU", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.89, "model": "jev-1.14.0", "latency_ms": 246, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1698 ms = 판정 246 + 생성 1438 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1261", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.890", "retry_count": "1", "latency_ms": "1689"}
- 결과: 0행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, module_id, socket, cores, threads, has_graphics, clock_speed, tdp_watt, overclockable

```sql
SELECT m.*, c.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'CPU')
  AND m.name LIKE '%라이젠9 X3D%'
```

</details>

<details><summary><b>D21</b> 브론즈 이하 등급 파워 중 600W 이하 — pass · 결과 표 46개</summary>

- 의도: L3
- 요청: `{"question": "브론즈 이하 등급 파워 중 600W 이하", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.36, "model": "jev-1.14.0", "latency_ms": 198, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1823 ms = 판정 198 + 생성 1574 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1262", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.360", "retry_count": "1", "latency_ms": "1778"}
- 결과: 46행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, rated_power, certification, form_factor, has_16pin, pcie_8pin_count

```sql
SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url, p.rated_power, p.certification, p.form_factor, p.has_16pin, p.pcie_8pin_count FROM modules m JOIN power p ON p.module_id = m.module_id WHERE p.rated_power <= 600 AND p.certification IN ('80PLUS STANDARD', '80PLUS BRONZE') ORDER BY m.price ASC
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
  "certification": "80PLUS BRONZE",
  "form_factor": "ATX",
  "has_16pin": false,
  "pcie_8pin_count": 2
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
  "certification": "80PLUS STANDARD",
  "form_factor": "ATX",
  "has_16pin": false,
  "pcie_8pin_count": 1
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
  "certification": "80PLUS STANDARD",
  "form_factor": "ATX",
  "has_16pin": false,
  "pcie_8pin_count": 1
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
  "certification": "80PLUS STANDARD",
  "form_factor": "ATX",
  "has_16pin": false,
  "pcie_8pin_count": 2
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
  "certification": "80PLUS STANDARD",
  "form_factor": "ATX",
  "has_16pin": false,
  "pcie_8pin_count": 1
 }
]
```

</details>

<details><summary><b>D22</b> 라이젠7 9700X랑 맞는 보드 중 경고 없는 것 — pass · 결과 표 100개 · 잘림</summary>

- 의도: L3
- 요청: `{"question": "라이젠7 9700X랑 맞는 보드 중 경고 없는 것", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.92, "model": "jev-1.14.0", "latency_ms": 209, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2365 ms = 판정 209 + 생성 2052 + 실행 33 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1263", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.920", "retry_count": "1", "latency_ms": "2299"}
- 결과: 100행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM v_cpu_board_compat v
JOIN main_boards mb ON mb.module_id = v.board_id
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
    WHERE w.cpu_id = v.cpu_id
      AND w.board_id = v.board_id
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.92, "model": "jev-1.14.0", "latency_ms": 243, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1729 ms = 판정 243 + 생성 1459 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1264", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.920", "retry_count": "1", "latency_ms": "1708"}
- 결과: 17행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.* FROM modules m JOIN rams r ON r.module_id = m.module_id WHERE r.memory_spec = 'DDR5' AND r.capacity = 32 AND r.package_count = 1 ORDER BY m.price ASC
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
  "image_url": null
 },
 {
  "module_id": 1714,
  "category_id": 3,
  "name": "마이크론 Crucial DDR5-4800 32GB (병행수입)",
  "brand": "마이크론",
  "price": 109000,
  "performance_score": 38400,
  "image_url": null
 },
 {
  "module_id": 1715,
  "category_id": 3,
  "name": "마이크론 Crucial DDR5-4800 32GB (벌크)",
  "brand": "마이크론",
  "price": 111000,
  "performance_score": 38400,
  "image_url": null
 },
 {
  "module_id": 333,
  "category_id": 3,
  "name": "삼성전자 DDR5-4800 32GB",
  "brand": "삼성전자",
  "price": 114000,
  "performance_score": 38400,
  "image_url": null
 },
 {
  "module_id": 1654,
  "category_id": 3,
  "name": "SK하이닉스 DDR5-5600 32GB (병행수입)",
  "brand": "SK하이닉스",
  "price": 116000,
  "performance_score": 44800,
  "image_url": null
 }
]
```

</details>

<details><summary><b>D24</b> 4K OLED 모니터 싼 순 — pass · 결과 표 22개</summary>

- 의도: L3
- 요청: `{"question": "4K OLED 모니터 싼 순", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.96, "model": "jev-1.14.0", "latency_ms": 207, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1692 ms = 판정 207 + 생성 1438 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1265", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.960", "retry_count": "1", "latency_ms": "1652"}
- 결과: 22행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, screen_size, resolution, panel_type, refresh_rate, aspect_ratio

```sql
SELECT m.*, mon.screen_size, mon.resolution, mon.panel_type, mon.refresh_rate, mon.aspect_ratio
FROM modules m
JOIN monitors mon ON mon.module_id = m.module_id
WHERE mon.resolution LIKE '%3840x2160%' AND mon.panel_type = 'OLED'
ORDER BY m.price ASC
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.47, "model": "jev-1.14.0", "latency_ms": 214, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1701 ms = 판정 214 + 생성 1449 + 실행 3 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1266", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.470", "retry_count": "1", "latency_ms": "1670"}
- 결과: 50행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, memory_type, memory_capacity

```sql
SELECT m.*, g.chipset, g.memory_type, g.memory_capacity
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.chipset LIKE 'GeForce RTX 5%' AND g.memory_capacity >= 16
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.71, "model": "jev-1.14.0", "latency_ms": 193, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1965 ms = 판정 193 + 생성 1712 + 실행 7 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1267", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.710", "retry_count": "1", "latency_ms": "1918"}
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
    GROUP BY v.power_id
    HAVING COUNT(*) = (SELECT COUNT(*) FROM graphic_cards WHERE chipset = 'Radeon RX 9070')
) AND p.rated_power >= 1000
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
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.99, "model": "jev-1.14.0", "latency_ms": 251, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 3192 ms = 판정 251 + 생성 2903 + 실행 13 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1268", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.990", "retry_count": "1", "latency_ms": "3173"}
- 결과: 6행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH cpu AS (
  SELECT c.module_id
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE c.cores >= 6
  ORDER BY (m.price <= 300000) DESC,
           CASE WHEN m.price <= 300000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
board AS (
  SELECT v.board_id AS module_id
  FROM v_cpu_board_compat v
  JOIN cpu ON cpu.module_id = v.cpu_id
  JOIN modules m ON m.module_id = v.board_id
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
  WHERE r.capacity >= 16 AND r.package_count >= 2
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
  ORDER BY (m.price <= 600000) DESC,
           CASE WHEN m.price <= 600000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
psu AS (
  SELECT v.power_id AS module_id
  FROM v_gpu_power_compat v
  JOIN gpu ON gpu.module_id = v.gpu_id
  JOIN modules m ON m.module_id = v.power_id
  ORDER BY (m.price <= 100000) DESC,
           CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ssd AS (
  SELECT s.module_id
  FROM ssds s
  JOIN modules m ON m.module_id = s.module_id
  WHERE s.capacity >= 500
  ORDER BY (m.price <= 200000) DESC,
           CASE WHEN m.price <= 200000 THEN m.performance_score END DESC,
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
  "module_id": 1295,
  "category_id": 1,
  "name": "인텔 코어 i5-14600KF (멀티팩)",
  "brand": "인텔",
  "price": 289000,
  "performance_score": 38300,
  "image_url": null,
  "total_price": 1246000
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
  "total_price": 1246000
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
  "total_price": 1246000
 },
 {
  "category_name": "GPU",
  "module_id": 1902,
  "category_id": 4,
  "name": "갤럭시 GALAX 지포스 RTX 5060 Ti EX 게이머 OC 8GB (병행수입)",
  "brand": "갤럭시",
  "price": 570000,
  "performance_score": 24734,
  "image_url": null,
  "total_price": 1246000
 },
 {
  "category_name": "POWER",
  "module_id": 601,
  "category_id": 5,
  "name": "마이크로닉스 Classic II 풀체인지 600W 80PLUS BRONZE",
  "brand": "마이크로닉스",
  "price": 65000,
  "performance_score": 85,
  "image_url": null,
  "total_price": 1246000
 }
]
```

</details>

<details><summary><b>D28</b> 인텔 CPU로 110만원 견적 짜줘 — pass · 결과 표 6개</summary>

- 의도: L3
- 요청: `{"question": "인텔 CPU로 110만원 견적 짜줘", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.91, "model": "jev-1.14.0", "latency_ms": 204, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 4624 ms = 판정 204 + 생성 4381 + 실행 4 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 2회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1269", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.910", "retry_count": "2", "latency_ms": "4593"}
- 결과: 6행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH cpu AS (
  SELECT c.module_id
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE m.brand = '인텔'
  ORDER BY (m.price <= 300000) DESC,
           CASE WHEN m.price <= 300000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
board AS (
  SELECT v.board_id AS module_id
  FROM v_cpu_board_compat v
  JOIN cpu ON cpu.module_id = v.cpu_id
  JOIN modules m ON m.module_id = v.board_id
  ORDER BY (m.price <= 200000) DESC,
           CASE WHEN m.price <= 200000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ram AS (
  SELECT v.ram_id AS module_id
  FROM v_ram_board_compat v
  JOIN board ON board.module_id = v.board_id
  JOIN rams r ON r.module_id = v.ram_id
  JOIN modules m ON m.module_id = v.ram_id
  ORDER BY (m.price <= 150000) DESC,
           CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
gpu AS (
  SELECT g.module_id
  FROM graphic_cards g
  JOIN modules m ON m.module_id = g.module_id
  ORDER BY (m.price <= 250000) DESC,
           CASE WHEN m.price <= 250000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
psu AS (
  SELECT v.power_id AS module_id
  FROM v_gpu_power_compat v
  JOIN gpu ON gpu.module_id = v.gpu_id
  JOIN modules m ON m.module_id = v.power_id
  ORDER BY (m.price <= 50000) DESC,
           CASE WHEN m.price <= 50000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ssd AS (
  SELECT s.module_id
  FROM ssds s
  JOIN modules m ON m.module_id = s.module_id
  ORDER BY (m.price <= 150000) DESC,
           CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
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
  "module_id": 1295,
  "category_id": 1,
  "name": "인텔 코어 i5-14600KF (멀티팩)",
  "brand": "인텔",
  "price": 289000,
  "performance_score": 38300,
  "image_url": null,
  "total_price": 885000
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
  "total_price": 885000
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
  "total_price": 885000
 },
 {
  "category_name": "GPU",
  "module_id": 1975,
  "category_id": 4,
  "name": "ASRock 인텔 Arc A750 Challenger OC 8GB (병행수입)",
  "brand": "ASRock",
  "price": 255000,
  "performance_score": 12515,
  "image_url": null,
  "total_price": 885000
 },
 {
  "category_name": "POWER",
  "module_id": 602,
  "category_id": 5,
  "name": "FSP HYPER K PRO 700W 80PLUS STANDARD",
  "brand": "FSP",
  "price": 62000,
  "performance_score": 80,
  "image_url": null,
  "total_price": 885000
 }
]
```

</details>

<details><summary><b>D29</b> 60만원 사무용 본체, 내장그래픽으로 — pass · 결과 표 5개</summary>

- 의도: L3
- 요청: `{"question": "60만원 사무용 본체, 내장그래픽으로", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.5, "model": "jev-1.14.0", "latency_ms": 190, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2427 ms = 판정 190 + 생성 2216 + 실행 3 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1270", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.500", "retry_count": "1", "latency_ms": "2413"}
- 결과: 5행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH cpu AS (
    SELECT c.module_id
    FROM cpus c
    JOIN modules m ON m.module_id = c.module_id
    WHERE c.has_graphics = 1
      AND m.price <= 150000
    ORDER BY (m.price <= 150000) DESC,
             CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
board AS (
    SELECT v.board_id AS module_id
    FROM v_cpu_board_compat v
    JOIN cpu ON cpu.module_id = v.cpu_id
    JOIN main_boards mb ON mb.module_id = v.board_id
    JOIN modules m ON m.module_id = v.board_id
    WHERE mb.has_video_output = 1
      AND m.price <= 150000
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
    WHERE r.capacity >= 8
      AND m.price <= 100000
    ORDER BY (m.price <= 100000) DESC,
             CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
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
psu AS (
    SELECT p.module_id
    FROM power p
    JOIN modules m ON m.module_id = p.module_id
    WHERE m.price <= 80000
    ORDER BY (m.price <= 80000) DESC,
             CASE WHEN m.price <= 80000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
picked AS (
    SELECT module_id FROM cpu
    UNION ALL SELECT module_id FROM board
    UNION ALL SELECT module_id FROM ram
    UNION ALL SELECT module_id FROM ssd
    UNION ALL SELECT module_id FROM psu
)
SELECT ct.category_name,
       m.*,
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
  "total_price": 419000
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
  "total_price": 419000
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
  "total_price": 419000
 },
 {
  "category_name": "POWER",
  "module_id": 601,
  "category_id": 5,
  "name": "마이크로닉스 Classic II 풀체인지 600W 80PLUS BRONZE",
  "brand": "마이크로닉스",
  "price": 65000,
  "performance_score": 85,
  "image_url": null,
  "total_price": 419000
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
  "total_price": 419000
 }
]
```

</details>

<details><summary><b>D30</b> 라이젠 CPU에 라데온 그래픽카드로 170만원 견적 — pass · 결과 표 3개</summary>

- 의도: L3
- 요청: `{"question": "라이젠 CPU에 라데온 그래픽카드로 170만원 견적", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.79, "model": "jev-1.14.0", "latency_ms": 210, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2936 ms = 판정 210 + 생성 2701 + 실행 6 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1271", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.790", "retry_count": "1", "latency_ms": "2921"}
- 결과: 3행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH cpu AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN cpus c ON c.module_id = m.module_id
    WHERE m.brand = 'AMD' AND m.name LIKE '%Ryzen%'
    ORDER BY (m.price <= 300000) DESC, m.performance_score DESC, m.price ASC
    LIMIT 1
),

gpu AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN graphic_cards g ON g.module_id = m.module_id
    WHERE g.chipset LIKE 'Radeon%'
    ORDER BY (m.price <= 600000) DESC, m.performance_score DESC, m.price ASC
    LIMIT 1
),

board AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN v_cpu_board_compat v ON v.board_id = m.module_id
    WHERE v.cpu_id = (SELECT module_id FROM cpu)
    ORDER BY (m.price <= 150000) DESC, m.performance_score DESC, m.price ASC
    LIMIT 1
),

ram AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN v_ram_board_compat v ON v.ram_id = m.module_id
    WHERE v.board_id = (SELECT module_id FROM board)
    ORDER BY (m.price <= 150000) DESC, m.performance_score DESC, m.price ASC
    LIMIT 1
),

ssd AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN ssds s ON s.module_id = m.module_id
    ORDER BY (m.price <= 200000) DESC, m.performance_score DESC, m.price ASC
    LIMIT 1
),

power AS (
    SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url
    FROM modules m
    JOIN v_gpu_power_compat v ON v.power_id = m.module_id
    WHERE v.gpu_id = (SELECT module_id FROM gpu)
    ORDER BY (m.price <= 100000) DESC, m.performance_score DESC, m.price ASC
    LIMIT 1
)
SELECT *, SUM(price) OVER () AS total_price
FROM (
    SELECT * FROM cpu
    UNION ALL
    SELECT * FROM gpu
    UNION ALL
    SELECT * FROM board
    UNION ALL
    SELECT * FROM ram
    UNION ALL
    SELECT * FROM ssd
    UNION ALL
    SELECT * FROM power
) t
```

```json
[
 {
  "module_id": 1962,
  "category_id": 4,
  "name": "GIGABYTE 라데온 RX 7700 XT GAMING OC 12GB (병행수입)",
  "brand": "GIGABYTE",
  "price": 592000,
  "performance_score": 21960,
  "image_url": null,
  "total_price": 844000
 },
 {
  "module_id": 2530,
  "category_id": 6,
  "name": "Kingston FURY Renegade G5 M.2 NVMe 1TB (벌크)",
  "brand": "Kingston",
  "price": 190000,
  "performance_score": 93966,
  "image_url": null,
  "total_price": 844000
 },
 {
  "module_id": 602,
  "category_id": 5,
  "name": "FSP HYPER K PRO 700W 80PLUS STANDARD",
  "brand": "FSP",
  "price": 62000,
  "performance_score": 80,
  "image_url": null,
  "total_price": 844000
 }
]
```

</details>
