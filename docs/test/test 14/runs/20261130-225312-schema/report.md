# 실험 결과 — test_14_questions

> 실행기가 자동으로 만든 문서다. 분석·해석은 test_N_result.md 에 따로 쓴다.

## 실행 조건

| 항목 | 값 |
|---|---|
| 실행 시각 | 2026-11-30T22:53:12 ~ 2026-11-30T23:06:55 |
| 브랜치 / 커밋 | `test/prompt-loop-12` / `debff84 feat(nl2sql): 14차 개선 — 견적 예시 상한을 정렬로, 검증기의 용어 해석 거부 모순 제거, 용어 정의 (13차 26/30)` |
| 커밋 안 된 변경 | ?? "docs/\352\262\260\352\263\274\353\263\264\352\263\240\354\204\234_\354\203\230\355\224\214(1).pdf", ?? "docs/\352\262\260\352\263\274\353\263\264\352\263\240\354\204\234_\354\203\230\355\224\214(2).pdf" |
| 거절 임계값 (컨테이너 env) | 0.65 |
| TypeSafe 키 | 있음 |
| 판정 모델 | jev-1.14.0 |
| SQL 생성 LLM | - |
| LLM 제공사 (nl2sql 기동 로그) | cerebras (gpt-oss-120b) |
| **Prompting 방식** | schema |
| 백엔드 / nl2sql 이미지 생성 | 2026-11-29T14:43:24.625267582Z / 2026-11-30T13:18:34.31428826Z |
| 파일 해시 (sha256 앞 12자) | judge-criteria.yml `8791ddedb6fe`, schema-summary.txt `54c62bc24bcd`, schema_docs.json `a4d04812ccba`, few_shot_examples.json `21a1b215f795`, chroma.sqlite3 `b5c755295e6c` |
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
| 판정 지연 | 평균 193 · 중앙 191 · 최소 179 · 최대 214 ms (n=20) |
| 생성 지연 (nl2sql) | 평균 1873 · 중앙 1499 · 최소 1322 · 최대 3909 ms (n=20) |
| 실행 지연 (MySQL) | 평균 6 · 중앙 2 · 최소 1 · 최대 32 ms (n=20) |
| 생성 시도 횟수 | 평균 1.10 · 최대 2 · 재시도 발생(2회 이상) 2건 (n=20) |
| 총 응답 시간 (전체) | 평균 2100 · 중앙 1723 · 최소 1546 · 최대 4119 ms (n=20) |
| 총 응답 시간 (pass) | 평균 2100 · 중앙 1723 · 최소 1546 · 최대 4119 ms (n=20) |

### 결과 분포

| 결과 | 건수 |
|---|---|
| pass | 20 |

### 판정 분포 (확신도 0.7 미만 포함)

| 판정 | 건수 | 그중 확신도 < 0.7 |
|---|---|---|
| answerable | 15 | 3 |
| missing_data | 1 | 1 |
| recommendation | 4 | 1 |

## 질문별 결과

| ID | 질문 | 예상 판정 | 실제 판정 (확신도) | 판정 ms | 생성 ms (시도) | 실행 ms | 총 ms | HTTP · code | 화면 | 판정 | 결과 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| D11 | 24인치 게이밍 모니터 중 가장 싼 3개 | answerable | answerable (0.99) | 201 | 1777 (1) | 2 | 2022 | 200  | 결과 표 3개 | ✅ | ✅ |
| D12 | 가격 대비 성능이 좋은 그래픽카드 5개 | answerable | answerable (0.91) | 190 | 1521 (1) | 1 | 1730 | 200  | 결과 표 5개 | ✅ | ✅ |
| D13 | 하이엔드급 AM5 메인보드 | answerable | answerable (0.65) | 196 | 1356 (1) | 2 | 1602 | 200  | 결과 표 39개 | ✅ | ✅ |
| D14 | PCIe 5.0급 2TB SSD | answerable | missing_data (0.40) | 188 | 1362 (1) | 1 | 1574 | 200  | 결과 표 20개 | ❌ | ✅ |
| D15 | 내장그래픽 빠진 인텔 F 모델 CPU | answerable | answerable (0.95) | 189 | 2932 (2) | 3 | 3167 | 200  | 결과 표 78개 | ✅ | ✅ |
| D16 | RTX 5060 Ti에 쓸 수 있는 플래티넘 이상 파워 중 싼 5개 | answerable | answerable (0.76) | 185 | 1709 (1) | 4 | 1914 | 200  | 결과 표 5개 | ✅ | ✅ |
| D17 | 1테라 SSD 중 쓰기 6000 이상 | answerable | answerable (0.96) | 197 | 1401 (1) | 1 | 1652 | 200  | 결과 표 54개 | ✅ | ✅ |
| D18 | 울트라와이드 OLED 모니터 | answerable | answerable (0.90) | 202 | 1430 (1) | 1 | 1654 | 200  | 결과 표 19개 | ✅ | ✅ |
| D19 | DP 2.1b 되는 그래픽카드 | answerable | answerable (0.92) | 198 | 1384 (1) | 1 | 1619 | 200  | 결과 표 83개 | ✅ | ✅ |
| D20 | 라이젠9 X3D CPU | answerable | answerable (0.86) | 179 | 1401 (1) | 1 | 1598 | 200  | 결과 표 10개 | ✅ | ✅ |
| D21 | 브론즈 이하 등급 파워 중 600W 이하 | answerable | answerable (0.44) | 214 | 1468 (1) | 1 | 1716 | 200  | 결과 표 46개 | ✅ | ✅ |
| D22 | 라이젠7 9700X랑 맞는 보드 중 경고 없는 것 | answerable | answerable (0.92) | 184 | 1706 (1) | 25 | 1952 | 200  | 결과 표 100개 · 잘림 | ✅ | ✅ |
| D23 | DDR5 32기가 단품 램 | answerable | answerable (0.94) | 191 | 1477 (1) | 1 | 1689 | 200  | 결과 표 17개 | ✅ | ✅ |
| D24 | 4K OLED 모니터 싼 순 | answerable | answerable (0.95) | 190 | 1322 (1) | 1 | 1546 | 200  | 결과 표 22개 | ✅ | ✅ |
| D25 | 지포스 50 시리즈 중 VRAM 16기가 이상 | answerable | answerable (0.41) | 198 | 1769 (1) | 1 | 1994 | 200  | 결과 표 50개 | ✅ | ✅ |
| D26 | 라데온 RX 9070에 충분한 1000W 이상 파워 | answerable | answerable (0.76) | 186 | 1429 (1) | 4 | 1655 | 200  | 결과 표 100개 · 잘림 | ✅ | ✅ |
| D27 | 160만원으로 QHD 게임용 PC 맞춰줘 | recommendation | recommendation (0.98) | 192 | 2676 (1) | 32 | 2916 | 200  | 결과 표 6개 | ✅ | ✅ |
| D28 | 인텔 CPU로 110만원 견적 짜줘 | recommendation | recommendation (0.89) | 183 | 2646 (1) | 20 | 2864 | 200  | 결과 표 6개 | ✅ | ✅ |
| D29 | 60만원 사무용 본체, 내장그래픽으로 | recommendation | recommendation (0.59) | 205 | 2787 (1) | 20 | 3027 | 200  | 결과 표 5개 | ✅ | ✅ |
| D30 | 라이젠 CPU에 라데온 그래픽카드로 170만원 견적 | recommendation | recommendation (0.76) | 191 | 3909 (2) | 5 | 4119 | 200  | 결과 표 6개 | ✅ | ✅ |

## 난이도별 정확도

정답 = 정답 SQL 과 결과 키 일치(견적은 칸·호환·예산 검사 모두 통과). 거절·생성 실패·오류도 분모에 넣는다.

| 레벨 | 질문 | 정답 | 실행됐지만 오답 | 거절·실패 | **정답률** |
|---|---|---|---|---|---|
| Level 3 | 20 | 20 | 0 | 0 | **20/20 (100%)** |
| 전체 | 20 | 20 | 0 | 0 | **20/20 (100%)** |

## 쿼리 품질

통과(200)한 질문의 SQL 을 모두 펼쳐 둔다. 질문 파일에 채점 기준(`sql_checks`, `gold`)이 있으면 점수를 매긴다.

| 지표 | 값 |
|---|---|
| 채점한 질문 | 20 |
| 규칙 통과 | 79/79 (100%) |
| 모든 규칙 통과한 질문 | 20/20 (100%) |
| **정답 결과 일치** | 16/16 (100%) |
| 평균 정밀도 / 재현율 | 1.00 / 0.98 (결과 키가 있는 16건) |

| ID | 질문 | 행 | 잘림 | 정답 행 | 정밀도 / 재현율 | 규칙 | 걸린 규칙 |
|---|---|---|---|---|---|---|---|
| D11 | 24인치 게이밍 모니터 중 가장 싼 3개 | 3 | - | 3 | 1.0 / 1.0 | 2/2 | ✅ |
| D12 | 가격 대비 성능이 좋은 그래픽카드 5개 | 5 | - | 5 | 1.0 / 1.0 | 2/2 | ✅ |
| D13 | 하이엔드급 AM5 메인보드 | 39 | - | 39 | 1.0 / 1.0 | 2/2 | ✅ |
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
| D28 | 인텔 CPU로 110만원 견적 짜줘 | 6 | - | - | - | 12/12 | ✅ |
| D29 | 60만원 사무용 본체, 내장그래픽으로 | 5 | - | - | - | 11/11 | ✅ |
| D30 | 라이젠 CPU에 라데온 그래픽카드로 170만원 견적 | 6 | - | - | - | 13/13 | ✅ |

### 통과한 질문의 SQL

#### D11 24인치 게이밍 모니터 중 가장 싼 3개

3행 · 생성 1777 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, mon.screen_size, mon.resolution, mon.panel_type, mon.refresh_rate, mon.aspect_ratio
FROM modules m
JOIN monitors mon ON mon.module_id = m.module_id
WHERE mon.screen_size >= 23.8 AND mon.screen_size < 25
  AND mon.refresh_rate >= 144
ORDER BY m.price ASC
LIMIT 3
```

#### D12 가격 대비 성능이 좋은 그래픽카드 5개

5행 · 생성 1521 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, g.chipset, g.memory_capacity, ROUND(m.performance_score / NULLIF(m.price, 0) * 10000, 2) AS score_per_10k_won
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
ORDER BY (m.performance_score / NULLIF(m.price, 0)) DESC
LIMIT 5
```

#### D13 하이엔드급 AM5 메인보드

39행 · 생성 1356 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, mb.chipset, mb.form_factor, mb.memory_spec, mb.memory_slots, mb.max_memory_gb, mb.has_video_output FROM modules m JOIN main_boards mb ON mb.module_id = m.module_id WHERE mb.socket = 'AM5' AND mb.chipset LIKE 'X%' ORDER BY m.price ASC
```

#### D14 PCIe 5.0급 2TB SSD

20행 · 생성 1362 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url, s.form_factor, s.capacity, s.read_speed, s.write_speed FROM modules m JOIN ssds s ON s.module_id = m.module_id WHERE s.capacity BETWEEN 1920 AND 2048 AND s.read_speed >= 10000 ORDER BY m.price ASC
```

#### D15 내장그래픽 빠진 인텔 F 모델 CPU

78행 · 생성 2932 ms (시도 2) · 실행 3 ms · 규칙 2/2

```sql
SELECT m.*, c.cores, c.threads, c.socket, c.tdp_watt, c.overclockable, c.has_graphics
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
JOIN categories cat ON cat.category_id = m.category_id
WHERE cat.category_name = 'CPU'
  AND m.brand = '인텔'
  AND c.has_graphics = 0
  AND m.name LIKE '%F%'
ORDER BY m.price ASC
```

#### D16 RTX 5060 Ti에 쓸 수 있는 플래티넘 이상 파워 중 싼 5개

5행 · 생성 1709 ms (시도 1) · 실행 4 ms · 규칙 2/2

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

54행 · 생성 1401 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, s.capacity, s.read_speed, s.write_speed FROM modules m JOIN ssds s ON s.module_id = m.module_id WHERE s.capacity BETWEEN 960 AND 1024 AND s.write_speed >= 6000
```

#### D18 울트라와이드 OLED 모니터

19행 · 생성 1430 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, mo.screen_size, mo.resolution, mo.panel_type, mo.refresh_rate, mo.aspect_ratio
FROM modules m
JOIN monitors mo ON mo.module_id = m.module_id
WHERE mo.panel_type = 'OLED'
  AND mo.aspect_ratio IN ('21:9', '32:9')
ORDER BY m.price ASC
```

#### D19 DP 2.1b 되는 그래픽카드

83행 · 생성 1384 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, g.*
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.ports LIKE '%DP 2.1b%'
```

#### D20 라이젠9 X3D CPU

10행 · 생성 1401 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, c.socket, c.cores, c.threads, c.has_graphics, c.clock_speed, c.tdp_watt, c.overclockable
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
JOIN categories cat ON cat.category_id = m.category_id
WHERE cat.category_name = 'CPU'
  AND m.name LIKE '%라이젠9%'
  AND m.name LIKE '%X3D%'
ORDER BY m.price ASC
```

#### D21 브론즈 이하 등급 파워 중 600W 이하

46행 · 생성 1468 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, p.rated_power, p.certification, p.form_factor FROM modules m JOIN power p ON p.module_id = m.module_id WHERE p.certification IN ('80PLUS STANDARD', '80PLUS BRONZE') AND p.rated_power <= 600 ORDER BY m.price ASC
```

#### D22 라이젠7 9700X랑 맞는 보드 중 경고 없는 것

100행 · 생성 1706 ms (시도 1) · 실행 25 ms · 규칙 2/2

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
    JOIN warning_rules wr ON wr.warning_code = w.warning_code
    WHERE w.cpu_id = v.cpu_id
      AND w.board_id = v.board_id
      AND wr.penalty > 0
)
ORDER BY m.price ASC
```

- 정답에 있는데 빠진 키: 1551, 1554, 1555, 1575, 1579, 1581, 229, 230, 232, 247
- 정답에 없는데 나온 키: 없음

#### D23 DDR5 32기가 단품 램

17행 · 생성 1477 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, r.memory_spec, r.capacity, r.clock, r.package_count FROM modules m JOIN rams r ON r.module_id = m.module_id WHERE r.memory_spec = 'DDR5' AND r.capacity = 32 AND r.package_count = 1
```

#### D24 4K OLED 모니터 싼 순

22행 · 생성 1322 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*
FROM modules m
JOIN monitors mon ON mon.module_id = m.module_id
WHERE mon.resolution LIKE '%3840x2160%'
  AND mon.panel_type = 'OLED'
ORDER BY m.price ASC
```

#### D25 지포스 50 시리즈 중 VRAM 16기가 이상

50행 · 생성 1769 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, g.chipset, g.memory_type, g.memory_capacity FROM modules m JOIN graphic_cards g ON g.module_id = m.module_id WHERE g.chipset LIKE 'GeForce RTX 5%' AND g.memory_capacity >= 16 ORDER BY m.price ASC
```

#### D26 라데온 RX 9070에 충분한 1000W 이상 파워

100행 · 생성 1429 ms (시도 1) · 실행 4 ms · 규칙 2/2

```sql
SELECT m.*, p.rated_power, p.certification, p.has_16pin, p.pcie_8pin_count
FROM power p
JOIN modules m ON m.module_id = p.module_id
WHERE p.rated_power >= 1000
  AND p.module_id IN (
    SELECT v.power_id
    FROM v_gpu_power_compat v
    JOIN graphic_cards g ON g.module_id = v.gpu_id
    WHERE g.chipset = 'Radeon RX 9070'
  )
ORDER BY m.price ASC
```

- 정답에 있는데 빠진 키: 2152, 2153, 2185, 2186, 2187, 2291, 2293, 2294, 2296, 631
- 정답에 없는데 나온 키: 없음

#### D27 160만원으로 QHD 게임용 PC 맞춰줘

6행 · 생성 2676 ms (시도 1) · 실행 32 ms · 규칙 11/11

```sql
WITH
  cpu AS (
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
    LEFT JOIN v_cpu_board_warnings w ON w.cpu_id = v.cpu_id AND w.board_id = v.board_id
    ORDER BY (m.price <= 200000) DESC,
             w.warning_code IS NOT NULL,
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
    ORDER BY (m.price <= 400000) DESC,
             CASE WHEN m.price <= 400000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
  ),
  psu AS (
    SELECT v.power_id AS module_id
    FROM v_gpu_power_compat v
    JOIN gpu ON gpu.module_id = v.gpu_id
    JOIN modules m ON m.module_id = v.power_id
    ORDER BY (m.price <= 150000) DESC,
             CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
  ),
  ssd AS (
    SELECT s.module_id
    FROM ssds s
    JOIN modules m ON m.module_id = s.module_id
    WHERE s.capacity >= 500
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
SELECT
  ct.category_name,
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

6행 · 생성 2646 ms (시도 1) · 실행 20 ms · 규칙 12/12

```sql
WITH cpu AS (
  SELECT c.module_id
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE m.brand = '인텔'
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
  LEFT JOIN v_cpu_board_warnings w ON w.cpu_id = v.cpu_id AND w.board_id = v.board_id
  ORDER BY (m.price <= 200000) DESC,
           w.warning_code IS NOT NULL,
           CASE WHEN m.price <= 200000 THEN m.performance_score END DESC,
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
  ORDER BY (m.price <= 100000) DESC,
           CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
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

5행 · 생성 2787 ms (시도 1) · 실행 20 ms · 규칙 11/11

```sql
WITH cpu AS (
  SELECT c.module_id
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE c.has_graphics = 1
  ORDER BY (m.price <= 200000) DESC,
           CASE WHEN m.price <= 200000 THEN m.performance_score END DESC,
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
  ORDER BY (m.price <= 120000) DESC,
           w.warning_code IS NOT NULL,
           CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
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
  ORDER BY (m.price <= 120000) DESC,
           CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
psu AS (
  SELECT p.module_id
  FROM power p
  JOIN modules m ON m.module_id = p.module_id
  ORDER BY (m.price <= 80000) DESC,
           CASE WHEN m.price <= 80000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ssd AS (
  SELECT s.module_id
  FROM ssds s
  JOIN modules m ON m.module_id = s.module_id
  WHERE s.capacity >= 500
  ORDER BY (m.price <= 80000) DESC,
           CASE WHEN m.price <= 80000 THEN m.performance_score END DESC,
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

#### D30 라이젠 CPU에 라데온 그래픽카드로 170만원 견적

6행 · 생성 3909 ms (시도 2) · 실행 5 ms · 규칙 13/13

```sql
WITH
cpu_opt AS (
  SELECT m.*
  FROM modules m
  JOIN cpus c ON c.module_id = m.module_id
  WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'CPU')
    AND m.name LIKE '%라이젠%'
  ORDER BY (m.price <= 340000) DESC,
           CASE WHEN m.price <= 340000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),

gpu_opt AS (
  SELECT m.*
  FROM modules m
  JOIN graphic_cards g ON g.module_id = m.module_id
  WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'GPU')
    AND g.chipset LIKE '%Radeon%'
  ORDER BY (m.price <= 510000) DESC,
           CASE WHEN m.price <= 510000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),

board_opt AS (
  SELECT m.*
  FROM modules m
  JOIN v_cpu_board_compat v ON v.board_id = m.module_id
  WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'MAINBOARD')
    AND v.cpu_id = (SELECT module_id FROM cpu_opt)
  ORDER BY (m.price <= 255000) DESC,
           CASE WHEN m.price <= 255000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),

ram_opt AS (
  SELECT m.*
  FROM modules m
  JOIN v_ram_board_compat v ON v.ram_id = m.module_id
  WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'RAM')
    AND v.board_id = (SELECT module_id FROM board_opt)
  ORDER BY (m.price <= 170000) DESC,
           CASE WHEN m.price <= 170000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),

ssd_opt AS (
  SELECT m.*
  FROM modules m
  WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'SSD')
  ORDER BY (m.price <= 170000) DESC,
           CASE WHEN m.price <= 170000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),

power_opt AS (
  SELECT m.*
  FROM modules m
  JOIN v_gpu_power_compat v ON v.power_id = m.module_id
  WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'POWER')
    AND v.gpu_id = (SELECT module_id FROM gpu_opt)
  ORDER BY (m.price <= 255000) DESC,
           CASE WHEN m.price <= 255000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
)
SELECT t.*, SUM(t.price) OVER () AS total_price
FROM (
  SELECT * FROM cpu_opt
  UNION ALL
  SELECT * FROM board_opt
  UNION ALL
  SELECT * FROM ram_opt
  UNION ALL
  SELECT * FROM ssd_opt
  UNION ALL
  SELECT * FROM power_opt
  UNION ALL
  SELECT * FROM gpu_opt
) t
```

## 질문별 상세

<details><summary><b>D11</b> 24인치 게이밍 모니터 중 가장 싼 3개 — pass · 결과 표 3개</summary>

- 의도: L3
- 요청: `{"question": "24인치 게이밍 모니터 중 가장 싼 3개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.99, "model": "jev-1.14.0", "latency_ms": 201, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2022 ms = 판정 201 + 생성 1777 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1301", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.990", "retry_count": "1", "latency_ms": "1987"}
- 결과: 3행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, screen_size, resolution, panel_type, refresh_rate, aspect_ratio

```sql
SELECT m.*, mon.screen_size, mon.resolution, mon.panel_type, mon.refresh_rate, mon.aspect_ratio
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.91, "model": "jev-1.14.0", "latency_ms": 190, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1730 ms = 판정 190 + 생성 1521 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1302", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.910", "retry_count": "1", "latency_ms": "1716"}
- 결과: 5행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, memory_capacity, score_per_10k_won

```sql
SELECT m.*, g.chipset, g.memory_capacity, ROUND(m.performance_score / NULLIF(m.price, 0) * 10000, 2) AS score_per_10k_won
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

<details><summary><b>D13</b> 하이엔드급 AM5 메인보드 — pass · 결과 표 39개</summary>

- 의도: L3
- 요청: `{"question": "하이엔드급 AM5 메인보드", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.65, "model": "jev-1.14.0", "latency_ms": 196, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1602 ms = 판정 196 + 생성 1356 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1303", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.650", "retry_count": "1", "latency_ms": "1558"}
- 결과: 39행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, form_factor, memory_spec, memory_slots, max_memory_gb, has_video_output

```sql
SELECT m.*, mb.chipset, mb.form_factor, mb.memory_spec, mb.memory_slots, mb.max_memory_gb, mb.has_video_output FROM modules m JOIN main_boards mb ON mb.module_id = m.module_id WHERE mb.socket = 'AM5' AND mb.chipset LIKE 'X%' ORDER BY m.price ASC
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
  "form_factor": "ATX",
  "memory_spec": "DDR5",
  "memory_slots": 4,
  "max_memory_gb": 192,
  "has_video_output": true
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
  "form_factor": "ATX",
  "memory_spec": "DDR5",
  "memory_slots": 4,
  "max_memory_gb": 192,
  "has_video_output": true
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
  "form_factor": "ATX",
  "memory_spec": "DDR5",
  "memory_slots": 4,
  "max_memory_gb": 192,
  "has_video_output": true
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
  "form_factor": "ATX",
  "memory_spec": "DDR5",
  "memory_slots": 4,
  "max_memory_gb": 192,
  "has_video_output": true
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
  "form_factor": "ATX",
  "memory_spec": "DDR5",
  "memory_slots": 4,
  "max_memory_gb": 192,
  "has_video_output": true
 }
]
```

</details>

<details><summary><b>D14</b> PCIe 5.0급 2TB SSD — pass · 결과 표 20개</summary>

- 의도: L3
- 요청: `{"question": "PCIe 5.0급 2TB SSD", "userId": 2}`
- 판정: {"status": "judged", "verdict": "missing_data", "confidence": 0.4, "model": "jev-1.14.0", "latency_ms": 188, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1574 ms = 판정 188 + 생성 1362 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1304", "user_id": "2", "status": "SUCCESS", "verdict": "missing_data", "verdict_confidence": "0.400", "retry_count": "1", "latency_ms": "1555"}
- 결과: 20행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, form_factor, capacity, read_speed, write_speed

```sql
SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url, s.form_factor, s.capacity, s.read_speed, s.write_speed FROM modules m JOIN ssds s ON s.module_id = m.module_id WHERE s.capacity BETWEEN 1920 AND 2048 AND s.read_speed >= 10000 ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 2547,
  "category_id": 6,
  "name": "Lexar NM990 M.2 NVMe 2TB (벌크)",
  "brand": "Lexar",
  "price": 335000,
  "performance_score": 84682,
  "image_url": null,
  "form_factor": "M.2 2280",
  "capacity": 2000,
  "read_speed": 14000,
  "write_speed": 11000
 },
 {
  "module_id": 891,
  "category_id": 6,
  "name": "ADATA LEGEND 970 M.2 NVMe 2TB",
  "brand": "ADATA",
  "price": 335000,
  "performance_score": 67759,
  "image_url": null,
  "form_factor": "M.2 2280",
  "capacity": 2000,
  "read_speed": 10000,
  "write_speed": 10000
 },
 {
  "module_id": 2404,
  "category_id": 6,
  "name": "Crucial T700 M.2 NVMe 2TB (벌크)",
  "brand": "마이크론",
  "price": 341000,
  "performance_score": 80910,
  "image_url": null,
  "form_factor": "M.2 2280",
  "capacity": 2000,
  "read_speed": 12400,
  "write_speed": 11800
 },
 {
  "module_id": 2403,
  "category_id": 6,
  "name": "Crucial T700 M.2 NVMe 2TB (병행수입)",
  "brand": "마이크론",
  "price": 347000,
  "performance_score": 80910,
  "image_url": null,
  "form_factor": "M.2 2280",
  "capacity": 2000,
  "read_speed": 12400,
  "write_speed": 11800
 },
 {
  "module_id": 2507,
  "category_id": 6,
  "name": "WD Black SN8100 M.2 NVMe 2TB (벌크)",
  "brand": "Western Digital",
  "price": 360000,
  "performance_score": 98002,
  "image_url": null,
  "form_factor": "M.2 2280",
  "capacity": 2000,
  "read_speed": 14900,
  "write_speed": 14000
 }
]
```

</details>

<details><summary><b>D15</b> 내장그래픽 빠진 인텔 F 모델 CPU — pass · 결과 표 78개</summary>

- 의도: L3
- 요청: `{"question": "내장그래픽 빠진 인텔 F 모델 CPU", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.95, "model": "jev-1.14.0", "latency_ms": 189, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 3167 ms = 판정 189 + 생성 2932 + 실행 3 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 2회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1305", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.950", "retry_count": "2", "latency_ms": "3127"}
- 결과: 78행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, cores, threads, socket, tdp_watt, overclockable, has_graphics

```sql
SELECT m.*, c.cores, c.threads, c.socket, c.tdp_watt, c.overclockable, c.has_graphics
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
JOIN categories cat ON cat.category_id = m.category_id
WHERE cat.category_name = 'CPU'
  AND m.brand = '인텔'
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
  "cores": 4,
  "threads": 8,
  "socket": "LGA1700",
  "tdp_watt": 58,
  "overclockable": false,
  "has_graphics": false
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
  "overclockable": false,
  "has_graphics": false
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
  "overclockable": false,
  "has_graphics": false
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
  "overclockable": false,
  "has_graphics": false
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
  "overclockable": false,
  "has_graphics": false
 }
]
```

</details>

<details><summary><b>D16</b> RTX 5060 Ti에 쓸 수 있는 플래티넘 이상 파워 중 싼 5개 — pass · 결과 표 5개</summary>

- 의도: L3
- 요청: `{"question": "RTX 5060 Ti에 쓸 수 있는 플래티넘 이상 파워 중 싼 5개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.76, "model": "jev-1.14.0", "latency_ms": 185, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1914 ms = 판정 185 + 생성 1709 + 실행 4 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1306", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.760", "retry_count": "1", "latency_ms": "1901"}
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.96, "model": "jev-1.14.0", "latency_ms": 197, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1652 ms = 판정 197 + 생성 1401 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1307", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.960", "retry_count": "1", "latency_ms": "1602"}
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.9, "model": "jev-1.14.0", "latency_ms": 202, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1654 ms = 판정 202 + 생성 1430 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1308", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.900", "retry_count": "1", "latency_ms": "1637"}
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.92, "model": "jev-1.14.0", "latency_ms": 198, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1619 ms = 판정 198 + 생성 1384 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1309", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.920", "retry_count": "1", "latency_ms": "1587"}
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.86, "model": "jev-1.14.0", "latency_ms": 179, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1598 ms = 판정 179 + 생성 1401 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1310", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.860", "retry_count": "1", "latency_ms": "1584"}
- 결과: 10행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, socket, cores, threads, has_graphics, clock_speed, tdp_watt, overclockable

```sql
SELECT m.*, c.socket, c.cores, c.threads, c.has_graphics, c.clock_speed, c.tdp_watt, c.overclockable
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
JOIN categories cat ON cat.category_id = m.category_id
WHERE cat.category_name = 'CPU'
  AND m.name LIKE '%라이젠9%'
  AND m.name LIKE '%X3D%'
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.44, "model": "jev-1.14.0", "latency_ms": 214, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1716 ms = 판정 214 + 생성 1468 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1311", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.440", "retry_count": "1", "latency_ms": "1686"}
- 결과: 46행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, rated_power, certification, form_factor

```sql
SELECT m.*, p.rated_power, p.certification, p.form_factor FROM modules m JOIN power p ON p.module_id = m.module_id WHERE p.certification IN ('80PLUS STANDARD', '80PLUS BRONZE') AND p.rated_power <= 600 ORDER BY m.price ASC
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
  "form_factor": "ATX"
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
  "form_factor": "ATX"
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
  "form_factor": "ATX"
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
  "form_factor": "ATX"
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
  "form_factor": "ATX"
 }
]
```

</details>

<details><summary><b>D22</b> 라이젠7 9700X랑 맞는 보드 중 경고 없는 것 — pass · 결과 표 100개 · 잘림</summary>

- 의도: L3
- 요청: `{"question": "라이젠7 9700X랑 맞는 보드 중 경고 없는 것", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.92, "model": "jev-1.14.0", "latency_ms": 184, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1952 ms = 판정 184 + 생성 1706 + 실행 25 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1312", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.920", "retry_count": "1", "latency_ms": "1918"}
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
    JOIN warning_rules wr ON wr.warning_code = w.warning_code
    WHERE w.cpu_id = v.cpu_id
      AND w.board_id = v.board_id
      AND wr.penalty > 0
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.94, "model": "jev-1.14.0", "latency_ms": 191, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1689 ms = 판정 191 + 생성 1477 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1313", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.940", "retry_count": "1", "latency_ms": "1672"}
- 결과: 17행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, memory_spec, capacity, clock, package_count

```sql
SELECT m.*, r.memory_spec, r.capacity, r.clock, r.package_count FROM modules m JOIN rams r ON r.module_id = m.module_id WHERE r.memory_spec = 'DDR5' AND r.capacity = 32 AND r.package_count = 1
```

```json
[
 {
  "module_id": 303,
  "category_id": 3,
  "name": "SK하이닉스 DDR5-5600 32GB",
  "brand": "SK하이닉스",
  "price": 125000,
  "performance_score": 44800,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 32,
  "clock": 5600,
  "package_count": 1
 },
 {
  "module_id": 310,
  "category_id": 3,
  "name": "삼성전자 DDR5-5600 32GB",
  "brand": "삼성전자",
  "price": 135000,
  "performance_score": 44800,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 32,
  "clock": 5600,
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
  "module_id": 340,
  "category_id": 3,
  "name": "마이크론 Crucial DDR5-5600 32GB",
  "brand": "마이크론",
  "price": 135000,
  "performance_score": 44800,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 32,
  "clock": 5600,
  "package_count": 1
 },
 {
  "module_id": 343,
  "category_id": 3,
  "name": "마이크론 Crucial DDR5-4800 32GB",
  "brand": "마이크론",
  "price": 120000,
  "performance_score": 38400,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 32,
  "clock": 4800,
  "package_count": 1
 }
]
```

</details>

<details><summary><b>D24</b> 4K OLED 모니터 싼 순 — pass · 결과 표 22개</summary>

- 의도: L3
- 요청: `{"question": "4K OLED 모니터 싼 순", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.95, "model": "jev-1.14.0", "latency_ms": 190, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1546 ms = 판정 190 + 생성 1322 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1314", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.950", "retry_count": "1", "latency_ms": "1516"}
- 결과: 22행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM modules m
JOIN monitors mon ON mon.module_id = m.module_id
WHERE mon.resolution LIKE '%3840x2160%'
  AND mon.panel_type = 'OLED'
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
  "image_url": null
 },
 {
  "module_id": 2781,
  "category_id": 8,
  "name": "삼성전자 오디세이 OLED G8 G80SD 화이트",
  "brand": "삼성전자",
  "price": 1428000,
  "performance_score": 1991,
  "image_url": null
 },
 {
  "module_id": 2782,
  "category_id": 8,
  "name": "삼성전자 오디세이 OLED G8 G80SD (높낮이 조절)",
  "brand": "삼성전자",
  "price": 1443000,
  "performance_score": 1991,
  "image_url": null
 },
 {
  "module_id": 1069,
  "category_id": 8,
  "name": "삼성전자 오디세이 OLED G8 27인치 4K OLED 240Hz",
  "brand": "삼성전자",
  "price": 1857000,
  "performance_score": 1991,
  "image_url": null
 },
 {
  "module_id": 2800,
  "category_id": 8,
  "name": "삼성전자 오디세이 OLED G8 27인치 4K OLED 240Hz 화이트",
  "brand": "삼성전자",
  "price": 1893000,
  "performance_score": 1991,
  "image_url": null
 }
]
```

</details>

<details><summary><b>D25</b> 지포스 50 시리즈 중 VRAM 16기가 이상 — pass · 결과 표 50개</summary>

- 의도: L3
- 요청: `{"question": "지포스 50 시리즈 중 VRAM 16기가 이상", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.41, "model": "jev-1.14.0", "latency_ms": 198, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1994 ms = 판정 198 + 생성 1769 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1315", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.410", "retry_count": "1", "latency_ms": "1971"}
- 결과: 50행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, memory_type, memory_capacity

```sql
SELECT m.*, g.chipset, g.memory_type, g.memory_capacity FROM modules m JOIN graphic_cards g ON g.module_id = m.module_id WHERE g.chipset LIKE 'GeForce RTX 5%' AND g.memory_capacity >= 16 ORDER BY m.price ASC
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
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.76, "model": "jev-1.14.0", "latency_ms": 186, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1655 ms = 판정 186 + 생성 1429 + 실행 4 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1316", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.760", "retry_count": "1", "latency_ms": "1621"}
- 결과: 100행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, rated_power, certification, has_16pin, pcie_8pin_count

```sql
SELECT m.*, p.rated_power, p.certification, p.has_16pin, p.pcie_8pin_count
FROM power p
JOIN modules m ON m.module_id = p.module_id
WHERE p.rated_power >= 1000
  AND p.module_id IN (
    SELECT v.power_id
    FROM v_gpu_power_compat v
    JOIN graphic_cards g ON g.module_id = v.gpu_id
    WHERE g.chipset = 'Radeon RX 9070'
  )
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
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.98, "model": "jev-1.14.0", "latency_ms": 192, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2916 ms = 판정 192 + 생성 2676 + 실행 32 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1317", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.980", "retry_count": "1", "latency_ms": "2903"}
- 결과: 6행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH
  cpu AS (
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
    LEFT JOIN v_cpu_board_warnings w ON w.cpu_id = v.cpu_id AND w.board_id = v.board_id
    ORDER BY (m.price <= 200000) DESC,
             w.warning_code IS NOT NULL,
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
    ORDER BY (m.price <= 400000) DESC,
             CASE WHEN m.price <= 400000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
  ),
  psu AS (
    SELECT v.power_id AS module_id
    FROM v_gpu_power_compat v
    JOIN gpu ON gpu.module_id = v.gpu_id
    JOIN modules m ON m.module_id = v.power_id
    ORDER BY (m.price <= 150000) DESC,
             CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
  ),
  ssd AS (
    SELECT s.module_id
    FROM ssds s
    JOIN modules m ON m.module_id = s.module_id
    WHERE s.capacity >= 500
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
SELECT
  ct.category_name,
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
  "total_price": 1065000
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
  "total_price": 1065000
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
  "total_price": 1065000
 },
 {
  "category_name": "GPU",
  "module_id": 1983,
  "category_id": 4,
  "name": "MSI 지포스 RTX 4060 벤투스 2X OC 8GB (병행수입)",
  "brand": "MSI",
  "price": 383000,
  "performance_score": 19572,
  "image_url": null,
  "total_price": 1065000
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
  "total_price": 1065000
 }
]
```

</details>

<details><summary><b>D28</b> 인텔 CPU로 110만원 견적 짜줘 — pass · 결과 표 6개</summary>

- 의도: L3
- 요청: `{"question": "인텔 CPU로 110만원 견적 짜줘", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.89, "model": "jev-1.14.0", "latency_ms": 183, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2864 ms = 판정 183 + 생성 2646 + 실행 20 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1318", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.890", "retry_count": "1", "latency_ms": "2851"}
- 결과: 6행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH cpu AS (
  SELECT c.module_id
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE m.brand = '인텔'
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
  LEFT JOIN v_cpu_board_warnings w ON w.cpu_id = v.cpu_id AND w.board_id = v.board_id
  ORDER BY (m.price <= 200000) DESC,
           w.warning_code IS NOT NULL,
           CASE WHEN m.price <= 200000 THEN m.performance_score END DESC,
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
  ORDER BY (m.price <= 100000) DESC,
           CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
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
  "module_id": 1214,
  "category_id": 1,
  "name": "인텔 코어 i5-12600KF (멀티팩)",
  "brand": "인텔",
  "price": 228000,
  "performance_score": 27600,
  "image_url": null,
  "total_price": 827000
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
  "total_price": 827000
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
  "total_price": 827000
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
  "total_price": 827000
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
  "total_price": 827000
 }
]
```

</details>

<details><summary><b>D29</b> 60만원 사무용 본체, 내장그래픽으로 — pass · 결과 표 5개</summary>

- 의도: L3
- 요청: `{"question": "60만원 사무용 본체, 내장그래픽으로", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.59, "model": "jev-1.14.0", "latency_ms": 205, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 3027 ms = 판정 205 + 생성 2787 + 실행 20 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1319", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.590", "retry_count": "1", "latency_ms": "3015"}
- 결과: 5행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH cpu AS (
  SELECT c.module_id
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE c.has_graphics = 1
  ORDER BY (m.price <= 200000) DESC,
           CASE WHEN m.price <= 200000 THEN m.performance_score END DESC,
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
  ORDER BY (m.price <= 120000) DESC,
           w.warning_code IS NOT NULL,
           CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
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
  ORDER BY (m.price <= 120000) DESC,
           CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
psu AS (
  SELECT p.module_id
  FROM power p
  JOIN modules m ON m.module_id = p.module_id
  ORDER BY (m.price <= 80000) DESC,
           CASE WHEN m.price <= 80000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ssd AS (
  SELECT s.module_id
  FROM ssds s
  JOIN modules m ON m.module_id = s.module_id
  WHERE s.capacity >= 500
  ORDER BY (m.price <= 80000) DESC,
           CASE WHEN m.price <= 80000 THEN m.performance_score END DESC,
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
  "module_id": 1369,
  "category_id": 1,
  "name": "AMD 라이젠7 5700G (병행수입)",
  "brand": "AMD",
  "price": 199000,
  "performance_score": 24500,
  "image_url": null,
  "total_price": 480000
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
  "total_price": 480000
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
  "total_price": 480000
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
  "total_price": 480000
 },
 {
  "category_name": "SSD",
  "module_id": 800,
  "category_id": 6,
  "name": "Crucial T500 M.2 NVMe 500GB",
  "brand": "마이크론",
  "price": 78000,
  "performance_score": 37019,
  "image_url": null,
  "total_price": 480000
 }
]
```

</details>

<details><summary><b>D30</b> 라이젠 CPU에 라데온 그래픽카드로 170만원 견적 — pass · 결과 표 6개</summary>

- 의도: L3
- 요청: `{"question": "라이젠 CPU에 라데온 그래픽카드로 170만원 견적", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.76, "model": "jev-1.14.0", "latency_ms": 191, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 4119 ms = 판정 191 + 생성 3909 + 실행 5 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 2회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1320", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.760", "retry_count": "2", "latency_ms": "4107"}
- 결과: 6행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH
cpu_opt AS (
  SELECT m.*
  FROM modules m
  JOIN cpus c ON c.module_id = m.module_id
  WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'CPU')
    AND m.name LIKE '%라이젠%'
  ORDER BY (m.price <= 340000) DESC,
           CASE WHEN m.price <= 340000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),

gpu_opt AS (
  SELECT m.*
  FROM modules m
  JOIN graphic_cards g ON g.module_id = m.module_id
  WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'GPU')
    AND g.chipset LIKE '%Radeon%'
  ORDER BY (m.price <= 510000) DESC,
           CASE WHEN m.price <= 510000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),

board_opt AS (
  SELECT m.*
  FROM modules m
  JOIN v_cpu_board_compat v ON v.board_id = m.module_id
  WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'MAINBOARD')
    AND v.cpu_id = (SELECT module_id FROM cpu_opt)
  ORDER BY (m.price <= 255000) DESC,
           CASE WHEN m.price <= 255000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),

ram_opt AS (
  SELECT m.*
  FROM modules m
  JOIN v_ram_board_compat v ON v.ram_id = m.module_id
  WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'RAM')
    AND v.board_id = (SELECT module_id FROM board_opt)
  ORDER BY (m.price <= 170000) DESC,
           CASE WHEN m.price <= 170000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),

ssd_opt AS (
  SELECT m.*
  FROM modules m
  WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'SSD')
  ORDER BY (m.price <= 170000) DESC,
           CASE WHEN m.price <= 170000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),

power_opt AS (
  SELECT m.*
  FROM modules m
  JOIN v_gpu_power_compat v ON v.power_id = m.module_id
  WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'POWER')
    AND v.gpu_id = (SELECT module_id FROM gpu_opt)
  ORDER BY (m.price <= 255000) DESC,
           CASE WHEN m.price <= 255000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
)
SELECT t.*, SUM(t.price) OVER () AS total_price
FROM (
  SELECT * FROM cpu_opt
  UNION ALL
  SELECT * FROM board_opt
  UNION ALL
  SELECT * FROM ram_opt
  UNION ALL
  SELECT * FROM ssd_opt
  UNION ALL
  SELECT * FROM power_opt
  UNION ALL
  SELECT * FROM gpu_opt
) t
```

```json
[
 {
  "module_id": 1377,
  "category_id": 1,
  "name": "AMD 라이젠9 3900X (멀티팩)",
  "brand": "AMD",
  "price": 325000,
  "performance_score": 32800,
  "image_url": null,
  "total_price": 1274000
 },
 {
  "module_id": 1650,
  "category_id": 2,
  "name": "ASUS PRIME A520M-E (병행수입)",
  "brand": "ASUS",
  "price": 73000,
  "performance_score": null,
  "image_url": null,
  "total_price": 1274000
 },
 {
  "module_id": 1839,
  "category_id": 3,
  "name": "TeamGroup T-Force Vulcan Z DDR4-3600 CL18 16GB(8Gx2) (병행수입)",
  "brand": "TeamGroup",
  "price": 49000,
  "performance_score": 57600,
  "image_url": null,
  "total_price": 1274000
 },
 {
  "module_id": 2536,
  "category_id": 6,
  "name": "ADATA LEGEND 970 M.2 NVMe 1TB (벌크)",
  "brand": "ADATA",
  "price": 154000,
  "performance_score": 62638,
  "image_url": null,
  "total_price": 1274000
 },
 {
  "module_id": 2178,
  "category_id": 5,
  "name": "Corsair SF600 (벌크)",
  "brand": "Corsair",
  "price": 185000,
  "performance_score": 92,
  "image_url": null,
  "total_price": 1274000
 }
]
```

</details>
