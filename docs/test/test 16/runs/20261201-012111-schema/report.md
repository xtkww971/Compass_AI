# 실험 결과 — test_16_questions

> 실행기가 자동으로 만든 문서다. 분석·해석은 test_N_result.md 에 따로 쓴다.

## 실행 조건

| 항목 | 값 |
|---|---|
| 실행 시각 | 2026-12-01T01:21:11 ~ 2026-12-01T01:34:52 |
| 브랜치 / 커밋 | `test/prompt-loop-12` / `78baf75 feat(nl2sql): 16차 개선 — CPU 접미사 REGEXP, N만원대 예산 (15차 새 질문 20/20, 품질 약점 기록)` |
| 커밋 안 된 변경 | ?? "docs/\352\262\260\352\263\274\353\263\264\352\263\240\354\204\234_\354\203\230\355\224\214(1).pdf", ?? "docs/\352\262\260\352\263\274\353\263\264\352\263\240\354\204\234_\354\203\230\355\224\214(2).pdf" |
| 거절 임계값 (컨테이너 env) | 0.65 |
| TypeSafe 키 | 있음 |
| 판정 모델 | jev-1.14.0 |
| SQL 생성 LLM | - |
| LLM 제공사 (nl2sql 기동 로그) | cerebras (gpt-oss-120b) |
| **Prompting 방식** | schema |
| 백엔드 / nl2sql 이미지 생성 | 2026-11-29T14:43:24.625267582Z / 2026-11-30T15:22:09.843438487Z |
| 파일 해시 (sha256 앞 12자) | judge-criteria.yml `8791ddedb6fe`, schema-summary.txt `54c62bc24bcd`, schema_docs.json `26aa0af70a88`, few_shot_examples.json `21a1b215f795`, chroma.sqlite3 `b5c755295e6c` |
| 반복 / 간격 | 1회 / 40.0s |

## 지표 요약

| 지표 | 값 |
|---|---|
| 실행 건수 | 20 |
| 판정 받음 / 건너뜀 / 판정 전 종료 | 20 / 0 / 0 |
| 판정 정확도 (전체) | 19/20 (95%) |
| 판정 정확도 (경계 제외) | 19/20 (95%) |
| 결과 일치율 (LLM 한도 건 제외) | 20/20 (100%) |
| **오거절** (목표 0) | 0  |
| 놓친 거절 | 0  |
| **보안 위반** (목표 0) | 0  |
| 질문 내역 기록 (nl_queries) | 20/20 (100%) 정상 |
| 판정 지연 | 평균 193 · 중앙 190 · 최소 181 · 최대 233 ms (n=20) |
| 생성 지연 (nl2sql) | 평균 1759 · 중앙 1534 · 최소 1317 · 최대 2766 ms (n=20) |
| 실행 지연 (MySQL) | 평균 4 · 중앙 1 · 최소 1 · 최대 37 ms (n=20) |
| 생성 시도 횟수 | 평균 1.05 · 최대 2 · 재시도 발생(2회 이상) 1건 (n=20) |
| 총 응답 시간 (전체) | 평균 1980 · 중앙 1759 · 최소 1527 · 최대 3022 ms (n=20) |
| 총 응답 시간 (pass) | 평균 1980 · 중앙 1759 · 최소 1527 · 최대 3022 ms (n=20) |

### 결과 분포

| 결과 | 건수 |
|---|---|
| pass | 20 |

### 판정 분포 (확신도 0.7 미만 포함)

| 판정 | 건수 | 그중 확신도 < 0.7 |
|---|---|---|
| answerable | 15 | 0 |
| missing_data | 1 | 1 |
| recommendation | 4 | 0 |

## 질문별 결과

| ID | 질문 | 예상 판정 | 실제 판정 (확신도) | 판정 ms | 생성 ms (시도) | 실행 ms | 총 ms | HTTP · code | 화면 | 판정 | 결과 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| F01 | 인텔 i7 K 모델 (KF, KS 말고) | answerable | answerable (0.86) | 202 | 1782 (1) | 3 | 2007 | 200  | 결과 표 10개 | ✅ | ✅ |
| F02 | 내장그래픽 없는 라이젠 F 모델 | answerable | answerable (0.96) | 195 | 1558 (1) | 1 | 1789 | 200  | 결과 표 11개 | ✅ | ✅ |
| F03 | 라이젠 G 시리즈 APU | answerable | answerable (0.85) | 204 | 1421 (1) | 1 | 1655 | 200  | 결과 표 28개 | ✅ | ✅ |
| F04 | i5 T 모델 | answerable | answerable (0.76) | 188 | 1512 (1) | 1 | 1720 | 200  | 결과 표 25개 | ✅ | ✅ |
| F05 | AM5에 꽂는 라이젠7 CPU | answerable | answerable (0.90) | 233 | 1424 (1) | 1 | 1692 | 200  | 결과 표 15개 | ✅ | ✅ |
| F06 | RTX 4070 (Ti, SUPER 빼고) 그래픽카드 | answerable | answerable (0.87) | 191 | 1556 (1) | 1 | 1771 | 200  | 결과 표 37개 | ✅ | ✅ |
| F07 | RX 7900 XTX 중 320mm 안 넘는 것 싼 순으로 3개 | answerable | answerable (0.98) | 193 | 1495 (1) | 1 | 1704 | 200  | 결과 표 3개 | ✅ | ✅ |
| F08 | 엔트리급 인텔 보드 (H610) 중 DDR5 되는 것 | answerable | answerable (0.96) | 182 | 1372 (1) | 1 | 1568 | 200  | 결과 표 2개 | ✅ | ✅ |
| F09 | 램 네 개 꽂을 수 있는 미니 ITX 아닌 AM5 보드 | answerable | answerable (0.99) | 185 | 1513 (1) | 2 | 1747 | 200  | 결과 표 100개 · 잘림 | ✅ | ✅ |
| F10 | B650이나 B850 보드 중 M-ATX | answerable | answerable (0.90) | 186 | 1317 (1) | 1 | 1527 | 200  | 결과 표 39개 | ✅ | ✅ |
| F11 | 램 한 개짜리 말고 DDR4 16기가 | answerable | answerable (0.91) | 189 | 1430 (1) | 1 | 1641 | 200  | 결과 표 34개 | ✅ | ✅ |
| F12 | DDR5 7000 넘는 64기가 이상 램 | answerable | answerable (0.96) | 188 | 1398 (1) | 1 | 1601 | 200  | 결과 표 2개 | ✅ | ✅ |
| F13 | 골드랑 플래티넘 파워 중 850W | answerable | answerable (0.71) | 194 | 1856 (1) | 1 | 2097 | 200  | 결과 표 70개 | ✅ | ✅ |
| F14 | RTX 4090 돌릴 수 있는 파워 중 제일 싼 골드 3개 | answerable | answerable (0.85) | 198 | 2344 (2) | 3 | 2569 | 200  | 결과 표 3개 | ✅ | ✅ |
| F15 | 1테라 SSD 중 PCIe 5.0급 아닌 M.2 제품으로 읽기 70… | answerable | missing_data (0.50) | 197 | 1594 (1) | 1 | 1816 | 200  | 결과 표 42개 | ❌ | ✅ |
| F16 | 27인치 OLED 게이밍 모니터 | answerable | answerable (0.95) | 191 | 1328 (1) | 2 | 1541 | 200  | 결과 표 33개 | ✅ | ✅ |
| F17 | 120만원 안팎으로 게임용 PC 구성해줘 | recommendation | recommendation (0.95) | 190 | 2600 (1) | 8 | 2813 | 200  | 결과 표 6개 | ✅ | ✅ |
| F18 | 90만원대로 배그용 컴퓨터 맞춰줘 | recommendation | recommendation (0.96) | 181 | 2766 (1) | 37 | 3022 | 200  | 결과 표 6개 | ✅ | ✅ |
| F19 | 200만원 정도로 영상편집 컴퓨터, 인텔로 | recommendation | recommendation (0.95) | 188 | 2494 (1) | 9 | 2706 | 200  | 결과 표 6개 | ✅ | ✅ |
| F20 | 50만원쯤으로 사무용, 그래픽카드 없이 | recommendation | recommendation (0.87) | 182 | 2423 (1) | 4 | 2624 | 200  | 결과 표 5개 | ✅ | ✅ |

## 난이도별 정확도

정답 = 정답 SQL 과 결과 키 일치(견적은 칸·호환·예산 검사 모두 통과). 거절·생성 실패·오류도 분모에 넣는다.

| 레벨 | 질문 | 정답 | 실행됐지만 오답 | 거절·실패 | **정답률** |
|---|---|---|---|---|---|
| Level 3 | 20 | 16 | 4 | 0 | **16/20 (80%)** |
| 전체 | 20 | 16 | 4 | 0 | **16/20 (80%)** |

### 오류 사례

| 레벨 | ID | 질문 | 분류 | 행 | 내용 |
|---|---|---|---|---|---|
| 3 | F06 | RTX 4070 (Ti, SUPER 빼고) 그래픽카드 | 실행됐지만 오답 | 37 | 정답 14행 / 결과 37행, 정밀도 0.378 재현율 1.0 |
| 3 | F18 | 90만원대로 배그용 컴퓨터 맞춰줘 | 실행됐지만 오답 | 6 | 견적: 합계 672,000 ≥ 900,000 |
| 3 | F19 | 200만원 정도로 영상편집 컴퓨터, 인텔로 | 실행됐지만 오답 | 6 | 견적: 합계 1,559,000 ≥ 1,800,000 |
| 3 | F20 | 50만원쯤으로 사무용, 그래픽카드 없이 | 실행됐지만 오답 | 5 | 견적: 합계 403,000 ≥ 450,000 |

## 쿼리 품질

통과(200)한 질문의 SQL 을 모두 펼쳐 둔다. 질문 파일에 채점 기준(`sql_checks`, `gold`)이 있으면 점수를 매긴다.

| 지표 | 값 |
|---|---|
| 채점한 질문 | 20 |
| 규칙 통과 | 77/81 (95%) |
| 모든 규칙 통과한 질문 | 16/20 (80%) |
| **정답 결과 일치** | 15/16 (94%) |
| 평균 정밀도 / 재현율 | 0.96 / 0.95 (결과 키가 있는 16건) |

| ID | 질문 | 행 | 잘림 | 정답 행 | 정밀도 / 재현율 | 규칙 | 걸린 규칙 |
|---|---|---|---|---|---|---|---|
| F01 | 인텔 i7 K 모델 (KF, KS 말고) | 10 | - | 10 | 1.0 / 1.0 | 2/2 | ✅ |
| F02 | 내장그래픽 없는 라이젠 F 모델 | 11 | - | 11 | 1.0 / 1.0 | 2/2 | ✅ |
| F03 | 라이젠 G 시리즈 APU | 28 | - | 28 | 1.0 / 1.0 | 2/2 | ✅ |
| F04 | i5 T 모델 | 25 | - | 25 | 1.0 / 1.0 | 2/2 | ✅ |
| F05 | AM5에 꽂는 라이젠7 CPU | 15 | - | 15 | 1.0 / 1.0 | 2/2 | ✅ |
| F06 | RTX 4070 (Ti, SUPER 빼고) 그래픽카드 | 37 | - | 14 | 0.378 / 1.0 | 1/2 | 정답 결과 일치 (set) |
| F07 | RX 7900 XTX 중 320mm 안 넘는 것 싼 순으로 3개 | 3 | - | 3 | 1.0 / 1.0 | 2/2 | ✅ |
| F08 | 엔트리급 인텔 보드 (H610) 중 DDR5 되는 것 | 2 | - | 2 | 1.0 / 1.0 | 2/2 | ✅ |
| F09 | 램 네 개 꽂을 수 있는 미니 ITX 아닌 AM5 보드 | 100 | 예 | 114 | 1.0 / 0.877 | 2/2 | ✅ |
| F10 | B650이나 B850 보드 중 M-ATX | 39 | - | 39 | 1.0 / 1.0 | 2/2 | ✅ |
| F11 | 램 한 개짜리 말고 DDR4 16기가 | 34 | - | 34 | 1.0 / 1.0 | 2/2 | ✅ |
| F12 | DDR5 7000 넘는 64기가 이상 램 | 2 | - | 2 | 1.0 / 1.0 | 2/2 | ✅ |
| F13 | 골드랑 플래티넘 파워 중 850W | 70 | - | 70 | 1.0 / 1.0 | 2/2 | ✅ |
| F14 | RTX 4090 돌릴 수 있는 파워 중 제일 싼 골드 3개 | 3 | - | 3 | 1.0 / 0.333 | 2/2 | ✅ |
| F15 | 1테라 SSD 중 PCIe 5.0급 아닌 M.2 제품으로 읽기 7000  | 42 | - | 42 | 1.0 / 1.0 | 2/2 | ✅ |
| F16 | 27인치 OLED 게이밍 모니터 | 33 | - | 33 | 1.0 / 1.0 | 2/2 | ✅ |
| F17 | 120만원 안팎으로 게임용 PC 구성해줘 | 6 | - | - | - | 12/12 | ✅ |
| F18 | 90만원대로 배그용 컴퓨터 맞춰줘 | 6 | - | - | - | 11/12 | 견적: 합계 672,000 ≥ 900,000 |
| F19 | 200만원 정도로 영상편집 컴퓨터, 인텔로 | 6 | - | - | - | 12/13 | 견적: 합계 1,559,000 ≥ 1,800,000 |
| F20 | 50만원쯤으로 사무용, 그래픽카드 없이 | 5 | - | - | - | 11/12 | 견적: 합계 403,000 ≥ 450,000 |

### 통과한 질문의 SQL

#### F01 인텔 i7 K 모델 (KF, KS 말고)

10행 · 생성 1782 ms (시도 1) · 실행 3 ms · 규칙 2/2

```sql
SELECT m.*, c.cores, c.threads, c.tdp_watt, c.socket, c.has_graphics
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.brand = '인텔'
  AND m.name LIKE '%i7%'
  AND m.name REGEXP '[0-9]K( |$)'
ORDER BY c.cores DESC, m.price ASC
```

#### F02 내장그래픽 없는 라이젠 F 모델

11행 · 생성 1558 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.brand = 'AMD'
  AND m.name REGEXP '[0-9]F( |$)'
  AND c.has_graphics = 0
ORDER BY m.price ASC
```

#### F03 라이젠 G 시리즈 APU

28행 · 생성 1421 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.brand = 'AMD'
  AND c.has_graphics = 1
  AND m.name LIKE '%라이젠%'
  AND m.name LIKE '%G%'
ORDER BY m.price ASC
```

#### F04 i5 T 모델

25행 · 생성 1512 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'CPU')
  AND m.name LIKE '%i5%'
  AND m.name REGEXP '[0-9]T( |$)'
ORDER BY m.price ASC
```

#### F05 AM5에 꽂는 라이젠7 CPU

15행 · 생성 1424 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.* FROM modules m JOIN cpus c ON c.module_id = m.module_id WHERE c.socket = 'AM5' AND m.name LIKE '%라이젠7%' AND m.brand = 'AMD' ORDER BY m.price ASC
```

#### F06 RTX 4070 (Ti, SUPER 빼고) 그래픽카드

37행 · 생성 1556 ms (시도 1) · 실행 1 ms · 규칙 1/2

```sql
SELECT m.*, g.*
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.chipset REGEXP '^GeForce RTX 4070( |$)'
ORDER BY m.price ASC
```

- 정답에 있는데 빠진 키: 없음
- 정답에 없는데 나온 키: 1880, 1896, 1897, 1942, 1943, 1944, 1987, 1988, 2036, 2037

- 걸린 규칙: 정답 결과 일치 (set)

#### F07 RX 7900 XTX 중 320mm 안 넘는 것 싼 순으로 3개

3행 · 생성 1495 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE m.name LIKE '%RX 7900 XTX%'
  AND g.length_mm <= 320
ORDER BY m.price ASC
LIMIT 3
```

#### F08 엔트리급 인텔 보드 (H610) 중 DDR5 되는 것

2행 · 생성 1372 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, mb.chipset, mb.form_factor FROM modules m JOIN main_boards mb ON mb.module_id = m.module_id WHERE mb.chipset = 'H610' AND mb.memory_spec = 'DDR5' ORDER BY m.price ASC
```

#### F09 램 네 개 꽂을 수 있는 미니 ITX 아닌 AM5 보드

100행 · 생성 1513 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, mb.form_factor, mb.memory_slots, mb.socket, mb.chipset, mb.has_video_output, mb.max_memory_gb FROM modules m JOIN main_boards mb ON mb.module_id = m.module_id WHERE mb.socket = 'AM5' AND mb.memory_slots >= 4 AND mb.form_factor <> 'Mini-ITX' ORDER BY m.price ASC
```

- 정답에 있는데 빠진 키: 1551, 1554, 1555, 1574, 1575, 1579, 1580, 1581, 229, 230
- 정답에 없는데 나온 키: 없음

#### F10 B650이나 B850 보드 중 M-ATX

39행 · 생성 1317 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*
FROM modules m
JOIN main_boards mb ON mb.module_id = m.module_id
WHERE mb.chipset IN ('B650', 'B850')
  AND mb.form_factor = 'M-ATX'
```

#### F11 램 한 개짜리 말고 DDR4 16기가

34행 · 생성 1430 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, r.* FROM modules m JOIN rams r ON r.module_id = m.module_id WHERE r.memory_spec = 'DDR4' AND r.capacity = 16 AND r.package_count > 1 ORDER BY m.price ASC
```

#### F12 DDR5 7000 넘는 64기가 이상 램

2행 · 생성 1398 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, r.memory_spec, r.capacity, r.clock, r.package_count
FROM modules m
JOIN rams r ON r.module_id = m.module_id
WHERE r.memory_spec = 'DDR5'
  AND r.clock > 7000
  AND r.capacity >= 64
ORDER BY m.price ASC
```

#### F13 골드랑 플래티넘 파워 중 850W

70행 · 생성 1856 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, p.rated_power, p.certification FROM modules m JOIN power p ON p.module_id = m.module_id WHERE p.rated_power = 850 AND p.certification IN ('80PLUS GOLD', '80PLUS PLATINUM') ORDER BY m.price ASC
```

#### F14 RTX 4090 돌릴 수 있는 파워 중 제일 싼 골드 3개

3행 · 생성 2344 ms (시도 2) · 실행 3 ms · 규칙 2/2

```sql
SELECT p_mod.*
FROM modules p_mod
JOIN power p ON p.module_id = p_mod.module_id
JOIN v_gpu_power_compat v ON v.power_id = p_mod.module_id
JOIN modules gpu_mod ON gpu_mod.module_id = v.gpu_id
WHERE gpu_mod.name LIKE '%RTX 4090%'
  AND p.certification = '80PLUS GOLD'
ORDER BY p_mod.price ASC
LIMIT 3
```

- 정답에 있는데 빠진 키: 2157, 2323
- 정답에 없는데 나온 키: 없음

#### F15 1테라 SSD 중 PCIe 5.0급 아닌 M.2 제품으로 읽기 7000 이상

42행 · 생성 1594 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.module_id, m.name, m.brand, m.price, m.performance_score, m.image_url, s.capacity, s.read_speed, s.write_speed, s.form_factor FROM modules m JOIN ssds s ON s.module_id = m.module_id WHERE s.form_factor = 'M.2 2280' AND s.capacity BETWEEN 960 AND 1024 AND s.read_speed >= 7000 AND s.read_speed < 10000 ORDER BY s.read_speed DESC
```

#### F16 27인치 OLED 게이밍 모니터

33행 · 생성 1328 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, mo.screen_size, mo.resolution, mo.refresh_rate, mo.panel_type, mo.aspect_ratio
FROM modules m
JOIN monitors mo ON mo.module_id = m.module_id
WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'MONITOR')
  AND mo.screen_size >= 26.8 AND mo.screen_size < 28
  AND mo.panel_type = 'OLED'
  AND mo.refresh_rate >= 144
ORDER BY m.price ASC
```

#### F17 120만원 안팎으로 게임용 PC 구성해줘

6행 · 생성 2600 ms (시도 1) · 실행 8 ms · 규칙 12/12

```sql
WITH
cpu AS (
    SELECT m.module_id
    FROM modules m
    JOIN cpus c ON c.module_id = m.module_id
    -- 기본적인 게임용 CPU 조건 (코어 4개 이상) 적용
    WHERE c.cores >= 4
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
    JOIN modules m ON m.module_id = v.ram_id
    ORDER BY (m.price <= 150000) DESC,
             CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
gpu AS (
    SELECT m.module_id
    FROM modules m
    JOIN graphic_cards g ON g.module_id = m.module_id
    -- 최소 4GB 메모리 이상을 가정
    WHERE g.memory_capacity >= 4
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
    ORDER BY (m.price <= 100000) DESC,
             CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ssd AS (
    SELECT m.module_id
    FROM modules m
    JOIN ssds s ON s.module_id = m.module_id
    -- 최소 500GB 이상을 가정
    WHERE s.capacity >= 500
    ORDER BY (m.price <= 120000) DESC,
             CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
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
       m.*, 
       SUM(m.price) OVER () AS total_price
FROM picked p
JOIN modules m ON m.module_id = p.module_id
JOIN categories ct ON ct.category_id = m.category_id
ORDER BY m.category_id
```

#### F18 90만원대로 배그용 컴퓨터 맞춰줘

6행 · 생성 2766 ms (시도 1) · 실행 37 ms · 규칙 11/12

```sql
WITH cpu AS (
    SELECT c.module_id
    FROM cpus c
    JOIN modules m ON m.module_id = c.module_id
    WHERE c.cores >= 4
    ORDER BY (m.price <= 150000) DESC,
             CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
board AS (
    SELECT v.board_id AS module_id
    FROM v_cpu_board_compat v
    JOIN cpu ON cpu.module_id = v.cpu_id
    JOIN modules m ON m.module_id = v.board_id
    LEFT JOIN v_cpu_board_warnings w ON w.cpu_id = v.cpu_id AND w.board_id = v.board_id
    ORDER BY (m.price <= 80000) DESC,
             w.warning_code IS NOT NULL,
             CASE WHEN m.price <= 80000 THEN m.performance_score END DESC,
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
    WHERE g.memory_capacity >= 3
    ORDER BY (m.price <= 300000) DESC,
             CASE WHEN m.price <= 300000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
psu AS (
    SELECT v.power_id AS module_id
    FROM v_gpu_power_compat v
    JOIN gpu ON gpu.module_id = v.gpu_id
    JOIN modules m ON m.module_id = v.power_id
    ORDER BY (m.price <= 80000) DESC,
             CASE WHEN m.price <= 80000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ssd AS (
    SELECT s.module_id
    FROM ssds s
    JOIN modules m ON m.module_id = s.module_id
    WHERE s.capacity >= 30
    ORDER BY (m.price <= 80000) DESC,
             CASE WHEN m.price <= 80000 THEN m.performance_score END DESC,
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
       m.*,
       SUM(m.price) OVER () AS total_price
FROM picked p
JOIN modules m ON m.module_id = p.module_id
JOIN categories ct ON ct.category_id = m.category_id
ORDER BY m.category_id
```

- 걸린 규칙: 견적: 합계 672,000 ≥ 900,000

#### F19 200만원 정도로 영상편집 컴퓨터, 인텔로

6행 · 생성 2494 ms (시도 1) · 실행 9 ms · 규칙 12/13

```sql
WITH cpu AS (
  SELECT c.module_id
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE m.brand = '인텔'
  ORDER BY (m.price <= 500000) DESC,
           CASE WHEN m.price <= 500000 THEN m.performance_score END DESC,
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
  JOIN modules m ON m.module_id = v.ram_id
  ORDER BY (m.price <= 300000) DESC,
           CASE WHEN m.price <= 300000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
 gpu AS (
  SELECT g.module_id
  FROM graphic_cards g
  JOIN modules m ON m.module_id = g.module_id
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
  ORDER BY (m.price <= 200000) DESC,
           CASE WHEN m.price <= 200000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ssd AS (
  SELECT s.module_id
  FROM ssds s
  JOIN modules m ON m.module_id = s.module_id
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

- 걸린 규칙: 견적: 합계 1,559,000 ≥ 1,800,000

#### F20 50만원쯤으로 사무용, 그래픽카드 없이

5행 · 생성 2423 ms (시도 1) · 실행 4 ms · 규칙 11/12

```sql
WITH cpu AS (
  SELECT c.module_id
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE c.has_graphics = 1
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
  ORDER BY (m.price <= 100000) DESC,
           CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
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
  ORDER BY (m.price <= 100000) DESC,
           CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
psu AS (
  SELECT p.module_id
  FROM power p
  JOIN modules m ON m.module_id = p.module_id
  ORDER BY (m.price <= 50000) DESC,
           CASE WHEN m.price <= 50000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ssd AS (
  SELECT s.module_id
  FROM ssds s
  JOIN modules m ON m.module_id = s.module_id
  WHERE s.capacity >= 256
  ORDER BY (m.price <= 100000) DESC,
           CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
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
       m.*, 
       SUM(m.price) OVER () AS total_price
FROM picked p
JOIN modules m ON m.module_id = p.module_id
JOIN categories ct ON ct.category_id = m.category_id
ORDER BY m.category_id
```

- 걸린 규칙: 견적: 합계 403,000 ≥ 450,000

## 질문별 상세

<details><summary><b>F01</b> 인텔 i7 K 모델 (KF, KS 말고) — pass · 결과 표 10개</summary>

- 의도: L3
- 요청: `{"question": "인텔 i7 K 모델 (KF, KS 말고)", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.86, "model": "jev-1.14.0", "latency_ms": 202, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2007 ms = 판정 202 + 생성 1782 + 실행 3 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1341", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.860", "retry_count": "1", "latency_ms": "1990"}
- 결과: 10행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, cores, threads, tdp_watt, socket, has_graphics

```sql
SELECT m.*, c.cores, c.threads, c.tdp_watt, c.socket, c.has_graphics
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.brand = '인텔'
  AND m.name LIKE '%i7%'
  AND m.name REGEXP '[0-9]K( |$)'
ORDER BY c.cores DESC, m.price ASC
```

```json
[
 {
  "module_id": 1301,
  "category_id": 1,
  "name": "인텔 코어 i7-14700K (병행수입)",
  "brand": "인텔",
  "price": 482000,
  "performance_score": 51906,
  "image_url": null,
  "cores": 20,
  "threads": 28,
  "tdp_watt": 125,
  "socket": "LGA1700",
  "has_graphics": true
 },
 {
  "module_id": 139,
  "category_id": 1,
  "name": "인텔 코어 i7-14700K (벌크)",
  "brand": "인텔",
  "price": 496000,
  "performance_score": 51906,
  "image_url": null,
  "cores": 20,
  "threads": 28,
  "tdp_watt": 125,
  "socket": "LGA1700",
  "has_graphics": true
 },
 {
  "module_id": 1300,
  "category_id": 1,
  "name": "인텔 코어 i7-14700K (멀티팩)",
  "brand": "인텔",
  "price": 505000,
  "performance_score": 51906,
  "image_url": null,
  "cores": 20,
  "threads": 28,
  "tdp_watt": 125,
  "socket": "LGA1700",
  "has_graphics": true
 },
 {
  "module_id": 61,
  "category_id": 1,
  "name": "인텔 코어 i7-14700K",
  "brand": "인텔",
  "price": 539000,
  "performance_score": 51906,
  "image_url": null,
  "cores": 20,
  "threads": 28,
  "tdp_watt": 125,
  "socket": "LGA1700",
  "has_graphics": true
 },
 {
  "module_id": 1262,
  "category_id": 1,
  "name": "인텔 코어 i7-13700K (벌크)",
  "brand": "인텔",
  "price": 465000,
  "performance_score": 46500,
  "image_url": null,
  "cores": 16,
  "threads": 24,
  "tdp_watt": 125,
  "socket": "LGA1700",
  "has_graphics": true
 }
]
```

</details>

<details><summary><b>F02</b> 내장그래픽 없는 라이젠 F 모델 — pass · 결과 표 11개</summary>

- 의도: L3
- 요청: `{"question": "내장그래픽 없는 라이젠 F 모델", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.96, "model": "jev-1.14.0", "latency_ms": 195, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1789 ms = 판정 195 + 생성 1558 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1342", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.960", "retry_count": "1", "latency_ms": "1756"}
- 결과: 11행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.brand = 'AMD'
  AND m.name REGEXP '[0-9]F( |$)'
  AND c.has_graphics = 0
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1407,
  "category_id": 1,
  "name": "AMD 라이젠5 8400F (벌크)",
  "brand": "AMD",
  "price": 162000,
  "performance_score": 21500,
  "image_url": null
 },
 {
  "module_id": 1387,
  "category_id": 1,
  "name": "AMD 라이젠5 7400F (병행수입)",
  "brand": "AMD",
  "price": 175000,
  "performance_score": 26000,
  "image_url": null
 },
 {
  "module_id": 124,
  "category_id": 1,
  "name": "AMD 라이젠5 8400F",
  "brand": "AMD",
  "price": 179000,
  "performance_score": 21500,
  "image_url": null
 },
 {
  "module_id": 1386,
  "category_id": 1,
  "name": "AMD 라이젠5 7400F (멀티팩)",
  "brand": "AMD",
  "price": 181000,
  "performance_score": 26000,
  "image_url": null
 },
 {
  "module_id": 111,
  "category_id": 1,
  "name": "AMD 라이젠5 7400F",
  "brand": "AMD",
  "price": 189000,
  "performance_score": 26000,
  "image_url": null
 }
]
```

</details>

<details><summary><b>F03</b> 라이젠 G 시리즈 APU — pass · 결과 표 28개</summary>

- 의도: L3
- 요청: `{"question": "라이젠 G 시리즈 APU", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.85, "model": "jev-1.14.0", "latency_ms": 204, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1655 ms = 판정 204 + 생성 1421 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1343", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.850", "retry_count": "1", "latency_ms": "1629"}
- 결과: 28행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.brand = 'AMD'
  AND c.has_graphics = 1
  AND m.name LIKE '%라이젠%'
  AND m.name LIKE '%G%'
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1333,
  "category_id": 1,
  "name": "AMD 라이젠3 3200G (병행수입)",
  "brand": "AMD",
  "price": 71000,
  "performance_score": 7200,
  "image_url": null
 },
 {
  "module_id": 1332,
  "category_id": 1,
  "name": "AMD 라이젠3 3200G (멀티팩)",
  "brand": "AMD",
  "price": 76000,
  "performance_score": 7200,
  "image_url": null
 },
 {
  "module_id": 79,
  "category_id": 1,
  "name": "AMD 라이젠3 3200G",
  "brand": "AMD",
  "price": 79000,
  "performance_score": 7200,
  "image_url": null
 },
 {
  "module_id": 1345,
  "category_id": 1,
  "name": "AMD 라이젠5 4600G (병행수입)",
  "brand": "AMD",
  "price": 98000,
  "performance_score": 16400,
  "image_url": null
 },
 {
  "module_id": 1344,
  "category_id": 1,
  "name": "AMD 라이젠5 4600G (벌크)",
  "brand": "AMD",
  "price": 100000,
  "performance_score": 16400,
  "image_url": null
 }
]
```

</details>

<details><summary><b>F04</b> i5 T 모델 — pass · 결과 표 25개</summary>

- 의도: L3
- 요청: `{"question": "i5 T 모델", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.76, "model": "jev-1.14.0", "latency_ms": 188, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1720 ms = 판정 188 + 생성 1512 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1344", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.760", "retry_count": "1", "latency_ms": "1703"}
- 결과: 25행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'CPU')
  AND m.name LIKE '%i5%'
  AND m.name REGEXP '[0-9]T( |$)'
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1317,
  "category_id": 1,
  "name": "인텔 코어 i5-14400T (병행수입)",
  "brand": "인텔",
  "price": 208000,
  "performance_score": 20500,
  "image_url": null
 },
 {
  "module_id": 1276,
  "category_id": 1,
  "name": "인텔 코어 i5-13400T (병행수입)",
  "brand": "인텔",
  "price": 211000,
  "performance_score": 20000,
  "image_url": null
 },
 {
  "module_id": 1316,
  "category_id": 1,
  "name": "인텔 코어 i5-14400T (멀티팩)",
  "brand": "인텔",
  "price": 214000,
  "performance_score": 20500,
  "image_url": null
 },
 {
  "module_id": 1315,
  "category_id": 1,
  "name": "인텔 코어 i5-14400T (벌크)",
  "brand": "인텔",
  "price": 215000,
  "performance_score": 20500,
  "image_url": null
 },
 {
  "module_id": 1237,
  "category_id": 1,
  "name": "인텔 코어 i5-12500T (벌크)",
  "brand": "인텔",
  "price": 215000,
  "performance_score": 17500,
  "image_url": null
 }
]
```

</details>

<details><summary><b>F05</b> AM5에 꽂는 라이젠7 CPU — pass · 결과 표 15개</summary>

- 의도: L3
- 요청: `{"question": "AM5에 꽂는 라이젠7 CPU", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.9, "model": "jev-1.14.0", "latency_ms": 233, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1692 ms = 판정 233 + 생성 1424 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1345", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.900", "retry_count": "1", "latency_ms": "1661"}
- 결과: 15행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.* FROM modules m JOIN cpus c ON c.module_id = m.module_id WHERE c.socket = 'AM5' AND m.name LIKE '%라이젠7%' AND m.brand = 'AMD' ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1411,
  "category_id": 1,
  "name": "AMD 라이젠7 8700F (멀티팩)",
  "brand": "AMD",
  "price": 269000,
  "performance_score": 28500,
  "image_url": null
 },
 {
  "module_id": 127,
  "category_id": 1,
  "name": "AMD 라이젠7 8700F",
  "brand": "AMD",
  "price": 289000,
  "performance_score": 28500,
  "image_url": null
 },
 {
  "module_id": 1412,
  "category_id": 1,
  "name": "AMD 라이젠7 8700G (벌크)",
  "brand": "AMD",
  "price": 371000,
  "performance_score": 30500,
  "image_url": null
 },
 {
  "module_id": 1396,
  "category_id": 1,
  "name": "AMD 라이젠7 7700 (멀티팩)",
  "brand": "AMD",
  "price": 372000,
  "performance_score": 34400,
  "image_url": null
 },
 {
  "module_id": 1397,
  "category_id": 1,
  "name": "AMD 라이젠7 7700X (멀티팩)",
  "brand": "AMD",
  "price": 386000,
  "performance_score": 36000,
  "image_url": null
 }
]
```

</details>

<details><summary><b>F06</b> RTX 4070 (Ti, SUPER 빼고) 그래픽카드 — pass · 결과 표 37개</summary>

- 의도: L3
- 요청: `{"question": "RTX 4070 (Ti, SUPER 빼고) 그래픽카드", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.87, "model": "jev-1.14.0", "latency_ms": 191, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1771 ms = 판정 191 + 생성 1556 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1346", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.870", "retry_count": "1", "latency_ms": "1751"}
- 결과: 37행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, module_id, chipset, memory_type, memory_capacity, length_mm, recommended_power, uses_16pin, pcie_8pin_count, ports

```sql
SELECT m.*, g.*
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.chipset REGEXP '^GeForce RTX 4070( |$)'
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1895,
  "category_id": 4,
  "name": "GIGABYTE 지포스 RTX 4070 WINDFORCE OC 12GB (병행수입)",
  "brand": "GIGABYTE",
  "price": 758000,
  "performance_score": 26903,
  "image_url": null,
  "chipset": "GeForce RTX 4070",
  "memory_type": "GDDR6X",
  "memory_capacity": 12,
  "length_mm": 269,
  "recommended_power": 650,
  "uses_16pin": false,
  "pcie_8pin_count": 1,
  "ports": "HDMI 2.1 x1, DP 1.4a x3"
 },
 {
  "module_id": 1986,
  "category_id": 4,
  "name": "ZOTAC GAMING 지포스 RTX 4070 Twin Edge OC 12GB (병행수입)",
  "brand": "ZOTAC",
  "price": 771000,
  "performance_score": 27024,
  "image_url": null,
  "chipset": "GeForce RTX 4070",
  "memory_type": "GDDR6X",
  "memory_capacity": 12,
  "length_mm": 268,
  "recommended_power": 650,
  "uses_16pin": false,
  "pcie_8pin_count": 1,
  "ports": "HDMI 2.1 x1, DP 1.4a x3"
 },
 {
  "module_id": 2035,
  "category_id": 4,
  "name": "이엠텍 지포스 RTX 4070 STORM X Dual OC 12GB (병행수입)",
  "brand": "이엠텍",
  "price": 787000,
  "performance_score": 27019,
  "image_url": null,
  "chipset": "GeForce RTX 4070",
  "memory_type": "GDDR6X",
  "memory_capacity": 12,
  "length_mm": 257,
  "recommended_power": 650,
  "uses_16pin": false,
  "pcie_8pin_count": 1,
  "ports": "HDMI 2.1 x1, DP 1.4a x3"
 },
 {
  "module_id": 462,
  "category_id": 4,
  "name": "GIGABYTE 지포스 RTX 4070 WINDFORCE OC 12GB",
  "brand": "GIGABYTE",
  "price": 810000,
  "performance_score": 26903,
  "image_url": null,
  "chipset": "GeForce RTX 4070",
  "memory_type": "GDDR6X",
  "memory_capacity": 12,
  "length_mm": 269,
  "recommended_power": 650,
  "uses_16pin": false,
  "pcie_8pin_count": 1,
  "ports": "HDMI 2.1 x1, DP 1.4a x3"
 },
 {
  "module_id": 525,
  "category_id": 4,
  "name": "ZOTAC GAMING 지포스 RTX 4070 Twin Edge OC 12GB",
  "brand": "ZOTAC",
  "price": 812000,
  "performance_score": 27024,
  "image_url": null,
  "chipset": "GeForce RTX 4070",
  "memory_type": "GDDR6X",
  "memory_capacity": 12,
  "length_mm": 268,
  "recommended_power": 650,
  "uses_16pin": f
```

</details>

<details><summary><b>F07</b> RX 7900 XTX 중 320mm 안 넘는 것 싼 순으로 3개 — pass · 결과 표 3개</summary>

- 의도: L3
- 요청: `{"question": "RX 7900 XTX 중 320mm 안 넘는 것 싼 순으로 3개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.98, "model": "jev-1.14.0", "latency_ms": 193, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1704 ms = 판정 193 + 생성 1495 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1347", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.980", "retry_count": "1", "latency_ms": "1692"}
- 결과: 3행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE m.name LIKE '%RX 7900 XTX%'
  AND g.length_mm <= 320
ORDER BY m.price ASC
LIMIT 3
```

```json
[
 {
  "module_id": 1969,
  "category_id": 4,
  "name": "PowerColor 라데온 RX 7900 XTX Fighter 24GB (병행수입)",
  "brand": "PowerColor",
  "price": 1198000,
  "performance_score": 31012,
  "image_url": null
 },
 {
  "module_id": 1922,
  "category_id": 4,
  "name": "SAPPHIRE 라데온 RX 7900 XTX PULSE 24GB (병행수입)",
  "brand": "SAPPHIRE",
  "price": 1243000,
  "performance_score": 31059,
  "image_url": null
 },
 {
  "module_id": 513,
  "category_id": 4,
  "name": "PowerColor 라데온 RX 7900 XTX Fighter 24GB",
  "brand": "PowerColor",
  "price": 1254000,
  "performance_score": 31012,
  "image_url": null
 }
]
```

</details>

<details><summary><b>F08</b> 엔트리급 인텔 보드 (H610) 중 DDR5 되는 것 — pass · 결과 표 2개</summary>

- 의도: L3
- 요청: `{"question": "엔트리급 인텔 보드 (H610) 중 DDR5 되는 것", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.96, "model": "jev-1.14.0", "latency_ms": 182, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1568 ms = 판정 182 + 생성 1372 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1348", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.960", "retry_count": "1", "latency_ms": "1558"}
- 결과: 2행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, form_factor

```sql
SELECT m.*, mb.chipset, mb.form_factor FROM modules m JOIN main_boards mb ON mb.module_id = m.module_id WHERE mb.chipset = 'H610' AND mb.memory_spec = 'DDR5' ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 222,
  "category_id": 2,
  "name": "ASUS PRIME H610M-E",
  "brand": "ASUS",
  "price": 119000,
  "performance_score": null,
  "image_url": null,
  "chipset": "H610",
  "form_factor": "M-ATX"
 },
 {
  "module_id": 1539,
  "category_id": 2,
  "name": "ASUS PRIME H610M-E 화이트",
  "brand": "ASUS",
  "price": 123000,
  "performance_score": null,
  "image_url": null,
  "chipset": "H610",
  "form_factor": "M-ATX"
 }
]
```

</details>

<details><summary><b>F09</b> 램 네 개 꽂을 수 있는 미니 ITX 아닌 AM5 보드 — pass · 결과 표 100개 · 잘림</summary>

- 의도: L3
- 요청: `{"question": "램 네 개 꽂을 수 있는 미니 ITX 아닌 AM5 보드", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.99, "model": "jev-1.14.0", "latency_ms": 185, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1747 ms = 판정 185 + 생성 1513 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1349", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.990", "retry_count": "1", "latency_ms": "1703"}
- 결과: 100행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, form_factor, memory_slots, socket, chipset, has_video_output, max_memory_gb

```sql
SELECT m.*, mb.form_factor, mb.memory_slots, mb.socket, mb.chipset, mb.has_video_output, mb.max_memory_gb FROM modules m JOIN main_boards mb ON mb.module_id = m.module_id WHERE mb.socket = 'AM5' AND mb.memory_slots >= 4 AND mb.form_factor <> 'Mini-ITX' ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 279,
  "category_id": 2,
  "name": "ASUS PRIME A620M-A",
  "brand": "ASUS",
  "price": 129000,
  "performance_score": null,
  "image_url": null,
  "form_factor": "M-ATX",
  "memory_slots": 4,
  "socket": "AM5",
  "chipset": "A620",
  "has_video_output": true,
  "max_memory_gb": 192
 },
 {
  "module_id": 1620,
  "category_id": 2,
  "name": "GIGABYTE A620M GAMING X AX (병행수입)",
  "brand": "GIGABYTE",
  "price": 130000,
  "performance_score": null,
  "image_url": null,
  "form_factor": "M-ATX",
  "memory_slots": 4,
  "socket": "AM5",
  "chipset": "A620",
  "has_video_output": true,
  "max_memory_gb": 192
 },
 {
  "module_id": 1570,
  "category_id": 2,
  "name": "GIGABYTE B840M DS3H (병행수입)",
  "brand": "GIGABYTE",
  "price": 137000,
  "performance_score": null,
  "image_url": null,
  "form_factor": "M-ATX",
  "memory_slots": 4,
  "socket": "AM5",
  "chipset": "B840",
  "has_video_output": true,
  "max_memory_gb": 256
 },
 {
  "module_id": 278,
  "category_id": 2,
  "name": "GIGABYTE A620M GAMING X AX",
  "brand": "GIGABYTE",
  "price": 139000,
  "performance_score": null,
  "image_url": null,
  "form_factor": "M-ATX",
  "memory_slots": 4,
  "socket": "AM5",
  "chipset": "A620",
  "has_video_output": true,
  "max_memory_gb": 192
 },
 {
  "module_id": 283,
  "category_id": 2,
  "name": "ASRock A620M Pro RS WiFi",
  "brand": "ASRock",
  "price": 139000,
  "performance_score": null,
  "image_url": null,
  "form_factor": "M-ATX",
  "memory_slots": 4,
  "socket": "AM5",
  "chipset": "A620",
  "has_video_output": true,
  "max_memory_gb": 192
 }
]
```

</details>

<details><summary><b>F10</b> B650이나 B850 보드 중 M-ATX — pass · 결과 표 39개</summary>

- 의도: L3
- 요청: `{"question": "B650이나 B850 보드 중 M-ATX", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.9, "model": "jev-1.14.0", "latency_ms": 186, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1527 ms = 판정 186 + 생성 1317 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1350", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.900", "retry_count": "1", "latency_ms": "1508"}
- 결과: 39행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM modules m
JOIN main_boards mb ON mb.module_id = m.module_id
WHERE mb.chipset IN ('B650', 'B850')
  AND mb.form_factor = 'M-ATX'
```

```json
[
 {
  "module_id": 153,
  "category_id": 2,
  "name": "ASRock B650M Pro RS",
  "brand": "ASRock",
  "price": 179000,
  "performance_score": null,
  "image_url": null
 },
 {
  "module_id": 259,
  "category_id": 2,
  "name": "ASUS PRIME B650M-A II",
  "brand": "ASUS",
  "price": 199000,
  "performance_score": null,
  "image_url": null
 },
 {
  "module_id": 260,
  "category_id": 2,
  "name": "ASUS PRIME B650M-A WIFI II",
  "brand": "ASUS",
  "price": 219000,
  "performance_score": null,
  "image_url": null
 },
 {
  "module_id": 261,
  "category_id": 2,
  "name": "ASUS TUF GAMING B650M-PLUS WIFI",
  "brand": "ASUS",
  "price": 249000,
  "performance_score": null,
  "image_url": null
 },
 {
  "module_id": 264,
  "category_id": 2,
  "name": "MSI PRO B650M-A WIFI",
  "brand": "MSI",
  "price": 199000,
  "performance_score": null,
  "image_url": null
 }
]
```

</details>

<details><summary><b>F11</b> 램 한 개짜리 말고 DDR4 16기가 — pass · 결과 표 34개</summary>

- 의도: L3
- 요청: `{"question": "램 한 개짜리 말고 DDR4 16기가", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.91, "model": "jev-1.14.0", "latency_ms": 189, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1641 ms = 판정 189 + 생성 1430 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1351", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.910", "retry_count": "1", "latency_ms": "1624"}
- 결과: 34행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, module_id, memory_spec, capacity, clock, package_count

```sql
SELECT m.*, r.* FROM modules m JOIN rams r ON r.module_id = m.module_id WHERE r.memory_spec = 'DDR4' AND r.capacity = 16 AND r.package_count > 1 ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1857,
  "category_id": 3,
  "name": "ESSENCORE KLEVV BOLT X DDR4-3200 CL16 16GB(8Gx2) (병행수입)",
  "brand": "ESSENCORE",
  "price": 45000,
  "performance_score": 51200,
  "image_url": null,
  "memory_spec": "DDR4",
  "capacity": 16,
  "clock": 3200,
  "package_count": 2
 },
 {
  "module_id": 1864,
  "category_id": 3,
  "name": "TeamGroup T-Force Delta RGB DDR4-3200 CL16 16GB(8Gx2) (벌크)",
  "brand": "TeamGroup",
  "price": 48000,
  "performance_score": 51200,
  "image_url": null,
  "memory_spec": "DDR4",
  "capacity": 16,
  "clock": 3200,
  "package_count": 2
 },
 {
  "module_id": 1843,
  "category_id": 3,
  "name": "Kingston FURY Beast DDR4-3200 CL16 16GB(8Gx2) (벌크)",
  "brand": "Kingston",
  "price": 48000,
  "performance_score": 51200,
  "image_url": null,
  "memory_spec": "DDR4",
  "capacity": 16,
  "clock": 3200,
  "package_count": 2
 },
 {
  "module_id": 1839,
  "category_id": 3,
  "name": "TeamGroup T-Force Vulcan Z DDR4-3600 CL18 16GB(8Gx2) (병행수입)",
  "brand": "TeamGroup",
  "price": 49000,
  "performance_score": 57600,
  "image_url": null,
  "memory_spec": "DDR4",
  "capacity": 16,
  "clock": 3600,
  "package_count": 2
 },
 {
  "module_id": 1801,
  "category_id": 3,
  "name": "G.SKILL Ripjaws V DDR4-3200 CL16 16GB(8Gx2) (벌크)",
  "brand": "G.SKILL",
  "price": 49000,
  "performance_score": 51200,
  "image_url": null,
  "memory_spec": "DDR4",
  "capacity": 16,
  "clock": 3200,
  "package_count": 2
 }
]
```

</details>

<details><summary><b>F12</b> DDR5 7000 넘는 64기가 이상 램 — pass · 결과 표 2개</summary>

- 의도: L3
- 요청: `{"question": "DDR5 7000 넘는 64기가 이상 램", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.96, "model": "jev-1.14.0", "latency_ms": 188, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1601 ms = 판정 188 + 생성 1398 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1352", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.960", "retry_count": "1", "latency_ms": "1590"}
- 결과: 2행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, memory_spec, capacity, clock, package_count

```sql
SELECT m.*, r.memory_spec, r.capacity, r.clock, r.package_count
FROM modules m
JOIN rams r ON r.module_id = m.module_id
WHERE r.memory_spec = 'DDR5'
  AND r.clock > 7000
  AND r.capacity >= 64
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 356,
  "category_id": 3,
  "name": "G.SKILL Trident Z5 RGB DDR5-7200 CL34 64GB(32Gx2)",
  "brand": "G.SKILL",
  "price": 416000,
  "performance_score": 115200,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 64,
  "clock": 7200,
  "package_count": 2
 },
 {
  "module_id": 1733,
  "category_id": 3,
  "name": "G.SKILL Trident Z5 RGB DDR5-7200 CL34 64GB(32Gx2) 화이트",
  "brand": "G.SKILL",
  "price": 428000,
  "performance_score": 115200,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 64,
  "clock": 7200,
  "package_count": 2
 }
]
```

</details>

<details><summary><b>F13</b> 골드랑 플래티넘 파워 중 850W — pass · 결과 표 70개</summary>

- 의도: L3
- 요청: `{"question": "골드랑 플래티넘 파워 중 850W", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.71, "model": "jev-1.14.0", "latency_ms": 194, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2097 ms = 판정 194 + 생성 1856 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1353", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.710", "retry_count": "1", "latency_ms": "2055"}
- 결과: 70행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, rated_power, certification

```sql
SELECT m.*, p.rated_power, p.certification FROM modules m JOIN power p ON p.module_id = m.module_id WHERE p.rated_power = 850 AND p.certification IN ('80PLUS GOLD', '80PLUS PLATINUM') ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 2299,
  "category_id": 5,
  "name": "MSI MAG A850GL PCIE5 GOLD (벌크)",
  "brand": "MSI",
  "price": 142000,
  "performance_score": 90,
  "image_url": null,
  "rated_power": 850,
  "certification": "80PLUS GOLD"
 },
 {
  "module_id": 2323,
  "category_id": 5,
  "name": "Antec NeoECO 850 GOLD (병행수입)",
  "brand": "Antec",
  "price": 146000,
  "performance_score": 90,
  "image_url": null,
  "rated_power": 850,
  "certification": "80PLUS GOLD"
 },
 {
  "module_id": 2157,
  "category_id": 5,
  "name": "시소닉 G12 GC-850 GOLD (병행수입)",
  "brand": "시소닉",
  "price": 147000,
  "performance_score": 90,
  "image_url": null,
  "rated_power": 850,
  "certification": "80PLUS GOLD"
 },
 {
  "module_id": 2122,
  "category_id": 5,
  "name": "마이크로닉스 WIZMAX 850W 80PLUS GOLD 풀모듈러 ATX3.1 (병행수입)",
  "brand": "마이크로닉스",
  "price": 149000,
  "performance_score": 90,
  "image_url": null,
  "rated_power": 850,
  "certification": "80PLUS GOLD"
 },
 {
  "module_id": 748,
  "category_id": 5,
  "name": "Antec NeoECO 850 GOLD",
  "brand": "Antec",
  "price": 154000,
  "performance_score": 90,
  "image_url": null,
  "rated_power": 850,
  "certification": "80PLUS GOLD"
 }
]
```

</details>

<details><summary><b>F14</b> RTX 4090 돌릴 수 있는 파워 중 제일 싼 골드 3개 — pass · 결과 표 3개</summary>

- 의도: L3
- 요청: `{"question": "RTX 4090 돌릴 수 있는 파워 중 제일 싼 골드 3개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.85, "model": "jev-1.14.0", "latency_ms": 198, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2569 ms = 판정 198 + 생성 2344 + 실행 3 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 2회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1354", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.850", "retry_count": "2", "latency_ms": "2548"}
- 결과: 3행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT p_mod.*
FROM modules p_mod
JOIN power p ON p.module_id = p_mod.module_id
JOIN v_gpu_power_compat v ON v.power_id = p_mod.module_id
JOIN modules gpu_mod ON gpu_mod.module_id = v.gpu_id
WHERE gpu_mod.name LIKE '%RTX 4090%'
  AND p.certification = '80PLUS GOLD'
ORDER BY p_mod.price ASC
LIMIT 3
```

```json
[
 {
  "module_id": 2299,
  "category_id": 5,
  "name": "MSI MAG A850GL PCIE5 GOLD (벌크)",
  "brand": "MSI",
  "price": 142000,
  "performance_score": 90,
  "image_url": null
 },
 {
  "module_id": 2299,
  "category_id": 5,
  "name": "MSI MAG A850GL PCIE5 GOLD (벌크)",
  "brand": "MSI",
  "price": 142000,
  "performance_score": 90,
  "image_url": null
 },
 {
  "module_id": 2299,
  "category_id": 5,
  "name": "MSI MAG A850GL PCIE5 GOLD (벌크)",
  "brand": "MSI",
  "price": 142000,
  "performance_score": 90,
  "image_url": null
 }
]
```

</details>

<details><summary><b>F15</b> 1테라 SSD 중 PCIe 5.0급 아닌 M.2 제품으로 읽기 7000 이상 — pass · 결과 표 42개</summary>

- 의도: L3
- 요청: `{"question": "1테라 SSD 중 PCIe 5.0급 아닌 M.2 제품으로 읽기 7000 이상", "userId": 2}`
- 판정: {"status": "judged", "verdict": "missing_data", "confidence": 0.5, "model": "jev-1.14.0", "latency_ms": 197, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1816 ms = 판정 197 + 생성 1594 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1355", "user_id": "2", "status": "SUCCESS", "verdict": "missing_data", "verdict_confidence": "0.500", "retry_count": "1", "latency_ms": "1795"}
- 결과: 42행, 컬럼 module_id, name, brand, price, performance_score, image_url, capacity, read_speed, write_speed, form_factor

```sql
SELECT m.module_id, m.name, m.brand, m.price, m.performance_score, m.image_url, s.capacity, s.read_speed, s.write_speed, s.form_factor FROM modules m JOIN ssds s ON s.module_id = m.module_id WHERE s.form_factor = 'M.2 2280' AND s.capacity BETWEEN 960 AND 1024 AND s.read_speed >= 7000 AND s.read_speed < 10000 ORDER BY s.read_speed DESC
```

```json
[
 {
  "module_id": 754,
  "name": "삼성전자 990 PRO M.2 NVMe 1TB",
  "brand": "삼성전자",
  "price": 165000,
  "performance_score": 47782,
  "image_url": null,
  "capacity": 1000,
  "read_speed": 7450,
  "write_speed": 6900,
  "form_factor": "M.2 2280"
 },
 {
  "module_id": 2488,
  "name": "삼성전자 990 PRO 히트싱크 M.2 NVMe 1TB (병행수입)",
  "brand": "삼성전자",
  "price": 152000,
  "performance_score": 45406,
  "image_url": null,
  "capacity": 1000,
  "read_speed": 7450,
  "write_speed": 6900,
  "form_factor": "M.2 2280"
 },
 {
  "module_id": 862,
  "name": "삼성전자 990 PRO 히트싱크 M.2 NVMe 1TB",
  "brand": "삼성전자",
  "price": 165000,
  "performance_score": 45406,
  "image_url": null,
  "capacity": 1000,
  "read_speed": 7450,
  "write_speed": 6900,
  "form_factor": "M.2 2280"
 },
 {
  "module_id": 2331,
  "name": "삼성전자 990 PRO M.2 NVMe 1TB (병행수입)",
  "brand": "삼성전자",
  "price": 147000,
  "performance_score": 47782,
  "image_url": null,
  "capacity": 1000,
  "read_speed": 7450,
  "write_speed": 6900,
  "form_factor": "M.2 2280"
 },
 {
  "module_id": 2398,
  "name": "Crucial T500 히트싱크 M.2 NVMe 1TB",
  "brand": "마이크론",
  "price": 129000,
  "performance_score": 46270,
  "image_url": null,
  "capacity": 1000,
  "read_speed": 7400,
  "write_speed": 7000,
  "form_factor": "M.2 2280"
 }
]
```

</details>

<details><summary><b>F16</b> 27인치 OLED 게이밍 모니터 — pass · 결과 표 33개</summary>

- 의도: L3
- 요청: `{"question": "27인치 OLED 게이밍 모니터", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.95, "model": "jev-1.14.0", "latency_ms": 191, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1541 ms = 판정 191 + 생성 1328 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1356", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.950", "retry_count": "1", "latency_ms": "1523"}
- 결과: 33행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, screen_size, resolution, refresh_rate, panel_type, aspect_ratio

```sql
SELECT m.*, mo.screen_size, mo.resolution, mo.refresh_rate, mo.panel_type, mo.aspect_ratio
FROM modules m
JOIN monitors mo ON mo.module_id = m.module_id
WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'MONITOR')
  AND mo.screen_size >= 26.8 AND mo.screen_size < 28
  AND mo.panel_type = 'OLED'
  AND mo.refresh_rate >= 144
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1196,
  "category_id": 8,
  "name": "필립스 Evnia 27인치 QHD OLED 240Hz",
  "brand": "필립스",
  "price": 1126000,
  "performance_score": 885,
  "image_url": null,
  "screen_size": 27.0,
  "resolution": "QHD (2560x1440)",
  "refresh_rate": 240,
  "panel_type": "OLED",
  "aspect_ratio": "16:9"
 },
 {
  "module_id": 2994,
  "category_id": 8,
  "name": "필립스 Evnia 27인치 QHD OLED 240Hz 무결점",
  "brand": "필립스",
  "price": 1160000,
  "performance_score": 885,
  "image_url": null,
  "screen_size": 27.0,
  "resolution": "QHD (2560x1440)",
  "refresh_rate": 240,
  "panel_type": "OLED",
  "aspect_ratio": "16:9"
 },
 {
  "module_id": 1178,
  "category_id": 8,
  "name": "MSI MAG OLED 27인치 QHD OLED 240Hz",
  "brand": "MSI",
  "price": 1232000,
  "performance_score": 885,
  "image_url": null,
  "screen_size": 27.0,
  "resolution": "QHD (2560x1440)",
  "refresh_rate": 240,
  "panel_type": "OLED",
  "aspect_ratio": "16:9"
 },
 {
  "module_id": 2969,
  "category_id": 8,
  "name": "MSI MAG OLED 27인치 QHD OLED 240Hz 무결점",
  "brand": "MSI",
  "price": 1274000,
  "performance_score": 885,
  "image_url": null,
  "screen_size": 27.0,
  "resolution": "QHD (2560x1440)",
  "refresh_rate": 240,
  "panel_type": "OLED",
  "aspect_ratio": "16:9"
 },
 {
  "module_id": 2970,
  "category_id": 8,
  "name": "MSI MAG OLED 27인치 QHD OLED 240Hz (높낮이 조절)",
  "brand": "MSI",
  "price": 1281000,
  "performance_score": 885,
  "image_url": null,
  "screen_size": 27.0,
  "resolution": "QHD (2560x1440)",
  "refresh_rate": 240,
  "panel_type": "OLED",
  "aspect_ratio": "16:9"
 }
]
```

</details>

<details><summary><b>F17</b> 120만원 안팎으로 게임용 PC 구성해줘 — pass · 결과 표 6개</summary>

- 의도: L3
- 요청: `{"question": "120만원 안팎으로 게임용 PC 구성해줘", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.95, "model": "jev-1.14.0", "latency_ms": 190, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2813 ms = 판정 190 + 생성 2600 + 실행 8 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1357", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.950", "retry_count": "1", "latency_ms": "2801"}
- 결과: 6행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH
cpu AS (
    SELECT m.module_id
    FROM modules m
    JOIN cpus c ON c.module_id = m.module_id
    -- 기본적인 게임용 CPU 조건 (코어 4개 이상) 적용
    WHERE c.cores >= 4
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
    JOIN modules m ON m.module_id = v.ram_id
    ORDER BY (m.price <= 150000) DESC,
             CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
gpu AS (
    SELECT m.module_id
    FROM modules m
    JOIN graphic_cards g ON g.module_id = m.module_id
    -- 최소 4GB 메모리 이상을 가정
    WHERE g.memory_capacity >= 4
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
    ORDER BY (m.price <= 100000) DESC,
             CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ssd AS (
    SELECT m.module_id
    FROM modules m
    JOIN ssds s ON s.module_id = m.module_id
    -- 최소 500GB 이상을 가정
    WHERE s.capacity >= 500
    ORDER BY (m.price <= 120000) DESC,
             CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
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
  "module_id": 1295,
  "category_id": 1,
  "name": "인텔 코어 i5-14600KF (멀티팩)",
  "brand": "인텔",
  "price": 289000,
  "performance_score": 38300,
  "image_url": null,
  "total_price": 1083000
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
  "total_price": 1083000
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
  "total_price": 1083000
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
  "total_price": 1083000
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
  "total_price": 1083000
 }
]
```

</details>

<details><summary><b>F18</b> 90만원대로 배그용 컴퓨터 맞춰줘 — pass · 결과 표 6개</summary>

- 의도: L3
- 요청: `{"question": "90만원대로 배그용 컴퓨터 맞춰줘", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.96, "model": "jev-1.14.0", "latency_ms": 181, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 3022 ms = 판정 181 + 생성 2766 + 실행 37 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1358", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.960", "retry_count": "1", "latency_ms": "2989"}
- 결과: 6행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH cpu AS (
    SELECT c.module_id
    FROM cpus c
    JOIN modules m ON m.module_id = c.module_id
    WHERE c.cores >= 4
    ORDER BY (m.price <= 150000) DESC,
             CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
board AS (
    SELECT v.board_id AS module_id
    FROM v_cpu_board_compat v
    JOIN cpu ON cpu.module_id = v.cpu_id
    JOIN modules m ON m.module_id = v.board_id
    LEFT JOIN v_cpu_board_warnings w ON w.cpu_id = v.cpu_id AND w.board_id = v.board_id
    ORDER BY (m.price <= 80000) DESC,
             w.warning_code IS NOT NULL,
             CASE WHEN m.price <= 80000 THEN m.performance_score END DESC,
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
    WHERE g.memory_capacity >= 3
    ORDER BY (m.price <= 300000) DESC,
             CASE WHEN m.price <= 300000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
psu AS (
    SELECT v.power_id AS module_id
    FROM v_gpu_power_compat v
    JOIN gpu ON gpu.module_id = v.gpu_id
    JOIN modules m ON m.module_id = v.power_id
    ORDER BY (m.price <= 80000) DESC,
             CASE WHEN m.price <= 80000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ssd AS (
    SELECT s.module_id
    FROM ssds s
    JOIN modules m ON m.module_id = s.module_id
    WHERE s.capacity >= 30
    ORDER BY (m.price <= 80000) DESC,
             CASE WHEN m.price <= 80000 THEN m.performance_score END DESC,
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
  "module_id": 1358,
  "category_id": 1,
  "name": "AMD 라이젠5 5600XT (멀티팩)",
  "brand": "AMD",
  "price": 141000,
  "performance_score": 22300,
  "image_url": null,
  "total_price": 672000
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
  "total_price": 672000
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
  "total_price": 672000
 },
 {
  "category_name": "GPU",
  "module_id": 2051,
  "category_id": 4,
  "name": "SAPPHIRE 라데온 RX 6600 PULSE 8GB (병행수입)",
  "brand": "SAPPHIRE",
  "price": 266000,
  "performance_score": 15146,
  "image_url": null,
  "total_price": 672000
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
  "total_price": 672000
 }
]
```

</details>

<details><summary><b>F19</b> 200만원 정도로 영상편집 컴퓨터, 인텔로 — pass · 결과 표 6개</summary>

- 의도: L3
- 요청: `{"question": "200만원 정도로 영상편집 컴퓨터, 인텔로", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.95, "model": "jev-1.14.0", "latency_ms": 188, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2706 ms = 판정 188 + 생성 2494 + 실행 9 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1359", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.950", "retry_count": "1", "latency_ms": "2694"}
- 결과: 6행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH cpu AS (
  SELECT c.module_id
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE m.brand = '인텔'
  ORDER BY (m.price <= 500000) DESC,
           CASE WHEN m.price <= 500000 THEN m.performance_score END DESC,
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
  JOIN modules m ON m.module_id = v.ram_id
  ORDER BY (m.price <= 300000) DESC,
           CASE WHEN m.price <= 300000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
 gpu AS (
  SELECT g.module_id
  FROM graphic_cards g
  JOIN modules m ON m.module_id = g.module_id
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
  ORDER BY (m.price <= 200000) DESC,
           CASE WHEN m.price <= 200000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ssd AS (
  SELECT s.module_id
  FROM ssds s
  JOIN modules m ON m.module_id = s.module_id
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
  "module_id": 1301,
  "category_id": 1,
  "name": "인텔 코어 i7-14700K (병행수입)",
  "brand": "인텔",
  "price": 482000,
  "performance_score": 51906,
  "image_url": null,
  "total_price": 1559000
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
  "total_price": 1559000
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
  "total_price": 1559000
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
  "total_price": 1559000
 },
 {
  "category_name": "POWER",
  "module_id": 2178,
  "category_id": 5,
  "name": "Corsair SF600 (벌크)",
  "brand": "Corsair",
  "price": 185000,
  "performance_score": 92,
  "image_url": null,
  "total_price": 1559000
 }
]
```

</details>

<details><summary><b>F20</b> 50만원쯤으로 사무용, 그래픽카드 없이 — pass · 결과 표 5개</summary>

- 의도: L3
- 요청: `{"question": "50만원쯤으로 사무용, 그래픽카드 없이", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.87, "model": "jev-1.14.0", "latency_ms": 182, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2624 ms = 판정 182 + 생성 2423 + 실행 4 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1360", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.870", "retry_count": "1", "latency_ms": "2612"}
- 결과: 5행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH cpu AS (
  SELECT c.module_id
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE c.has_graphics = 1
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
  ORDER BY (m.price <= 100000) DESC,
           CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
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
  ORDER BY (m.price <= 100000) DESC,
           CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
psu AS (
  SELECT p.module_id
  FROM power p
  JOIN modules m ON m.module_id = p.module_id
  ORDER BY (m.price <= 50000) DESC,
           CASE WHEN m.price <= 50000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ssd AS (
  SELECT s.module_id
  FROM ssds s
  JOIN modules m ON m.module_id = s.module_id
  WHERE s.capacity >= 256
  ORDER BY (m.price <= 100000) DESC,
           CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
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
  "total_price": 403000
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
  "total_price": 403000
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
  "total_price": 403000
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
  "total_price": 403000
 },
 {
  "category_name": "SSD",
  "module_id": 2465,
  "category_id": 6,
  "name": "TeamGroup MP44 M.2 NVMe 1TB (벌크)",
  "brand": "TeamGroup",
  "price": 97000,
  "performance_score": 44460,
  "image_url": null,
  "total_price": 403000
 }
]
```

</details>
