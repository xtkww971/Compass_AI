# 실험 결과 — test_17_questions

> 실행기가 자동으로 만든 문서다. 분석·해석은 test_N_result.md 에 따로 쓴다.

## 실행 조건

| 항목 | 값 |
|---|---|
| 실행 시각 | 2026-12-01T02:36:11 ~ 2026-12-01T02:49:53 |
| 브랜치 / 커밋 | `test/prompt-loop-12` / `7563cb5 feat(nl2sql): 17차 개선 — 예산 하한 견적은 남은 돈으로 마지막 칸, 칩셋은 = (16차 16/20)` |
| 커밋 안 된 변경 | ?? "docs/\352\262\260\352\263\274\353\263\264\352\263\240\354\204\234_\354\203\230\355\224\214(1).pdf", ?? "docs/\352\262\260\352\263\274\353\263\264\352\263\240\354\204\234_\354\203\230\355\224\214(2).pdf" |
| 거절 임계값 (컨테이너 env) | 0.65 |
| TypeSafe 키 | 있음 |
| 판정 모델 | jev-1.14.0 |
| SQL 생성 LLM | - |
| LLM 제공사 (nl2sql 기동 로그) | cerebras (gpt-oss-120b) |
| **Prompting 방식** | schema |
| 백엔드 / nl2sql 이미지 생성 | 2026-11-29T14:43:24.625267582Z / 2026-11-30T16:36:44.642638807Z |
| 파일 해시 (sha256 앞 12자) | judge-criteria.yml `8791ddedb6fe`, schema-summary.txt `54c62bc24bcd`, schema_docs.json `99f8b998d3e9`, few_shot_examples.json `3d31eb24a517`, chroma.sqlite3 `b5c755295e6c` |
| 반복 / 간격 | 1회 / 40.0s |

## 지표 요약

| 지표 | 값 |
|---|---|
| 실행 건수 | 20 |
| 판정 받음 / 건너뜀 / 판정 전 종료 | 20 / 0 / 0 |
| 판정 정확도 (전체) | 18/20 (90%) |
| 판정 정확도 (경계 제외) | 18/20 (90%) |
| 결과 일치율 (LLM 한도 건 제외) | 19/20 (95%) |
| **오거절** (목표 0) | 1 G05 |
| 놓친 거절 | 0  |
| **보안 위반** (목표 0) | 0  |
| 질문 내역 기록 (nl_queries) | 20/20 (100%) 정상 |
| 판정 지연 | 평균 202 · 중앙 196 · 최소 184 · 최대 266 ms (n=20) |
| 생성 지연 (nl2sql) | 평균 1976 · 중앙 1585 · 최소 1364 · 최대 3928 ms (n=19) |
| 실행 지연 (MySQL) | 평균 3 · 중앙 2 · 최소 1 · 최대 20 ms (n=19) |
| 생성 시도 횟수 | 평균 1.05 · 최대 2 · 재시도 발생(2회 이상) 1건 (n=19) |
| 총 응답 시간 (전체) | 평균 2102 · 중앙 1802 · 최소 200 · 최대 4133 ms (n=20) |
| 총 응답 시간 (reject) | 평균 200 · 중앙 200 · 최소 200 · 최대 200 ms (n=1) |
| 총 응답 시간 (pass) | 평균 2202 · 중앙 1826 · 최소 1590 · 최대 4133 ms (n=19) |

### 결과 분포

| 결과 | 건수 |
|---|---|
| pass | 19 |
| reject | 1 |

### 판정 분포 (확신도 0.7 미만 포함)

| 판정 | 건수 | 그중 확신도 < 0.7 |
|---|---|---|
| answerable | 14 | 1 |
| missing_data | 2 | 1 |
| recommendation | 4 | 1 |

## 질문별 결과

| ID | 질문 | 예상 판정 | 실제 판정 (확신도) | 판정 ms | 생성 ms (시도) | 실행 ms | 총 ms | HTTP · code | 화면 | 판정 | 결과 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| G01 | RTX 4060 (Ti 말고) 그래픽카드 | answerable | answerable (0.91) | 266 | 1867 (1) | 2 | 2172 | 200  | 결과 표 14개 | ✅ | ✅ |
| G02 | RX 9070 XT 말고 그냥 RX 9070 | answerable | answerable (0.84) | 203 | 1483 (1) | 1 | 1703 | 200  | 결과 표 12개 | ✅ | ✅ |
| G03 | 라이젠 X 모델 (X3D, XT 말고) 중 AM5 | answerable | answerable (0.62) | 196 | 1506 (1) | 2 | 1722 | 200  | 결과 표 22개 | ✅ | ✅ |
| G04 | i9 KF 프로세서 | answerable | answerable (0.92) | 205 | 1377 (1) | 1 | 1600 | 200  | 결과 표 9개 | ✅ | ✅ |
| G05 | 인텔 13세대 i5 중 제일 싼 3개 | answerable | missing_data (0.76) 거절 | 189 | - | - | 200 | 422 NL2SQL_MISSING_DATA | 안내·DB | ❌ | ❌ ⚠️오거절 |
| G06 | 라이젠 7000번대 중 8코어 이상 | answerable | missing_data (0.42) | 193 | 1525 (1) | 8 | 1756 | 200  | 결과 표 20개 | ❌ | ✅ |
| G07 | i7-13700K랑 맞는 Z790 보드 | answerable | answerable (0.94) | 184 | 1501 (1) | 2 | 1714 | 200  | 결과 표 55개 | ✅ | ✅ |
| G08 | 라이젠5 9600X랑 맞는 보드 중 경고 없고 싼 5개 | answerable | answerable (0.90) | 184 | 1717 (1) | 20 | 1935 | 200  | 결과 표 5개 | ✅ | ✅ |
| G09 | 라이젠7 7800X3D에 쓸 수 있는 DDR5 32기가 듀얼 킷 | answerable | answerable (0.87) | 194 | 3141 (2) | 2 | 3367 | 200  | 결과 표 62개 | ✅ | ✅ |
| G10 | RTX 5070에 쓸 수 있는 티타늄 파워 중 싼 3개 | answerable | answerable (0.77) | 195 | 1538 (1) | 2 | 1750 | 200  | 결과 표 3개 | ✅ | ✅ |
| G11 | 보급형 DDR4 8기가 램 | answerable | answerable (0.79) | 193 | 1620 (1) | 1 | 1830 | 200  | 결과 표 14개 | ✅ | ✅ |
| G12 | 골드 이하 등급 SFX 파워 | answerable | answerable (0.75) | 196 | 1490 (1) | 1 | 1704 | 200  | 결과 표 12개 | ✅ | ✅ |
| G13 | 2테라 M.2 중 쓰기 6500 넘는 것 | answerable | answerable (0.95) | 234 | 1742 (1) | 1 | 2005 | 200  | 결과 표 37개 | ✅ | ✅ |
| G14 | WQHD 게이밍 모니터 | answerable | answerable (0.87) | 206 | 1364 (1) | 1 | 1590 | 200  | 결과 표 28개 | ✅ | ✅ |
| G15 | 가성비 CPU 10개 | answerable | answerable (0.77) | 203 | 1560 (1) | 1 | 1779 | 200  | 결과 표 10개 | ✅ | ✅ |
| G16 | 하이엔드 AM4 보드 (X 칩셋) 중 ATX | answerable | answerable (0.89) | 226 | 1585 (1) | 1 | 1826 | 200  | 결과 표 9개 | ✅ | ✅ |
| G17 | 110만원대 게임용 컴퓨터 견적 | recommendation | recommendation (0.98) | 201 | 2858 (1) | 7 | 3082 | 200  | 결과 표 6개 | ✅ | ✅ |
| G18 | 160만원쯤으로 라이젠 게임 컴퓨터 | recommendation | recommendation (0.98) | 190 | 3018 (1) | 6 | 3231 | 200  | 결과 표 6개 | ✅ | ✅ |
| G19 | 250만원 안팎 영상편집 PC, 램 64기가 | recommendation | recommendation (0.95) | 187 | 3928 (1) | 4 | 4133 | 200  | 결과 표 6개 | ✅ | ✅ |
| G20 | 60만원 정도 사무용, 내장그래픽 | recommendation | recommendation (0.59) | 202 | 2726 (1) | 3 | 2945 | 200  | 결과 표 5개 | ✅ | ✅ |

## 난이도별 정확도

정답 = 정답 SQL 과 결과 키 일치(견적은 칸·호환·예산 검사 모두 통과). 거절·생성 실패·오류도 분모에 넣는다.

| 레벨 | 질문 | 정답 | 실행됐지만 오답 | 거절·실패 | **정답률** |
|---|---|---|---|---|---|
| Level 3 | 20 | 17 | 2 | 1 | **17/20 (85%)** |
| 전체 | 20 | 17 | 2 | 1 | **17/20 (85%)** |

### 오류 사례

| 레벨 | ID | 질문 | 분류 | 행 | 내용 |
|---|---|---|---|---|---|
| 3 | G05 | 인텔 13세대 i5 중 제일 싼 3개 | 거절·실패 | - | NL2SQL_MISSING_DATA |
| 3 | G17 | 110만원대 게임용 컴퓨터 견적 | 실행됐지만 오답 | 6 | 견적: 합계 1,269,000 ≤ 1,199,999 |
| 3 | G19 | 250만원 안팎 영상편집 PC, 램 64기가 | 실행됐지만 오답 | 6 | 견적: 합계 3,008,000 ≤ 2,750,000 |

## 쿼리 품질

통과(200)한 질문의 SQL 을 모두 펼쳐 둔다. 질문 파일에 채점 기준(`sql_checks`, `gold`)이 있으면 점수를 매긴다.

| 지표 | 값 |
|---|---|
| 채점한 질문 | 19 |
| 규칙 통과 | 78/80 (98%) |
| 모든 규칙 통과한 질문 | 17/19 (89%) |
| **정답 결과 일치** | 15/15 (100%) |
| 평균 정밀도 / 재현율 | 1.00 / 1.00 (결과 키가 있는 15건) |
| 채점 대상인데 SQL 단계에서 실패 | 1 G05 |

| ID | 질문 | 행 | 잘림 | 정답 행 | 정밀도 / 재현율 | 규칙 | 걸린 규칙 |
|---|---|---|---|---|---|---|---|
| G01 | RTX 4060 (Ti 말고) 그래픽카드 | 14 | - | 14 | 1.0 / 1.0 | 2/2 | ✅ |
| G02 | RX 9070 XT 말고 그냥 RX 9070 | 12 | - | 12 | 1.0 / 1.0 | 2/2 | ✅ |
| G03 | 라이젠 X 모델 (X3D, XT 말고) 중 AM5 | 22 | - | 22 | 1.0 / 1.0 | 2/2 | ✅ |
| G04 | i9 KF 프로세서 | 9 | - | 9 | 1.0 / 1.0 | 2/2 | ✅ |
| G05 | 인텔 13세대 i5 중 제일 싼 3개 | - | - | - | - | - | 결과가 reject |
| G06 | 라이젠 7000번대 중 8코어 이상 | 20 | - | 20 | 1.0 / 1.0 | 2/2 | ✅ |
| G07 | i7-13700K랑 맞는 Z790 보드 | 55 | - | 55 | 1.0 / 1.0 | 2/2 | ✅ |
| G08 | 라이젠5 9600X랑 맞는 보드 중 경고 없고 싼 5개 | 5 | - | 5 | 1.0 / 1.0 | 2/2 | ✅ |
| G09 | 라이젠7 7800X3D에 쓸 수 있는 DDR5 32기가 듀얼 킷 | 62 | - | 62 | 1.0 / 1.0 | 2/2 | ✅ |
| G10 | RTX 5070에 쓸 수 있는 티타늄 파워 중 싼 3개 | 3 | - | 3 | 1.0 / 1.0 | 2/2 | ✅ |
| G11 | 보급형 DDR4 8기가 램 | 14 | - | 14 | 1.0 / 1.0 | 2/2 | ✅ |
| G12 | 골드 이하 등급 SFX 파워 | 12 | - | 12 | 1.0 / 1.0 | 2/2 | ✅ |
| G13 | 2테라 M.2 중 쓰기 6500 넘는 것 | 37 | - | 37 | 1.0 / 1.0 | 2/2 | ✅ |
| G14 | WQHD 게이밍 모니터 | 28 | - | 28 | 1.0 / 1.0 | 2/2 | ✅ |
| G15 | 가성비 CPU 10개 | 10 | - | 10 | 1.0 / 1.0 | 2/2 | ✅ |
| G16 | 하이엔드 AM4 보드 (X 칩셋) 중 ATX | 9 | - | 9 | 1.0 / 1.0 | 2/2 | ✅ |
| G17 | 110만원대 게임용 컴퓨터 견적 | 6 | - | - | - | 11/12 | 견적: 합계 1,269,000 ≤ 1,199,999 |
| G18 | 160만원쯤으로 라이젠 게임 컴퓨터 | 6 | - | - | - | 13/13 | ✅ |
| G19 | 250만원 안팎 영상편집 PC, 램 64기가 | 6 | - | - | - | 12/13 | 견적: 합계 3,008,000 ≤ 2,750,000 |
| G20 | 60만원 정도 사무용, 내장그래픽 | 5 | - | - | - | 12/12 | ✅ |

### 통과한 질문의 SQL

#### G01 RTX 4060 (Ti 말고) 그래픽카드

14행 · 생성 1867 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.chipset LIKE '%RTX 4060%'
  AND g.chipset NOT LIKE '%Ti%'
ORDER BY m.price ASC
```

#### G02 RX 9070 XT 말고 그냥 RX 9070

12행 · 생성 1483 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*
FROM graphic_cards g
JOIN modules m ON m.module_id = g.module_id
WHERE g.chipset = 'Radeon RX 9070'
```

#### G03 라이젠 X 모델 (X3D, XT 말고) 중 AM5

22행 · 생성 1506 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.name LIKE '%라이젠%'
  AND m.name LIKE '%X%'
  AND m.name NOT LIKE '%X3D%'
  AND m.name NOT LIKE '%XT%'
  AND c.socket = 'AM5'
ORDER BY m.price ASC
```

#### G04 i9 KF 프로세서

9행 · 생성 1377 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, c.cores, c.threads, c.tdp_watt, c.has_graphics, c.overclockable
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.brand = '인텔'
  AND m.name LIKE '%i9%'
  AND m.name REGEXP '[0-9]KF( |$)'
ORDER BY m.price ASC
```

#### G06 라이젠 7000번대 중 8코어 이상

20행 · 생성 1525 ms (시도 1) · 실행 8 ms · 규칙 2/2

```sql
SELECT m.*, c.cores, c.threads
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.name LIKE '%라이젠%'
  AND m.name REGEXP '7[0-9]{3}'
  AND c.cores >= 8
ORDER BY c.cores DESC, m.price ASC
```

#### G07 i7-13700K랑 맞는 Z790 보드

55행 · 생성 1501 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, mb.chipset, mb.form_factor, mb.socket, mb.memory_spec, mb.memory_slots, mb.max_memory_gb, mb.has_video_output
FROM v_cpu_board_compat v
JOIN main_boards mb ON mb.module_id = v.board_id
JOIN modules m ON m.module_id = v.board_id
WHERE v.cpu_id = (
    SELECT mc.module_id
    FROM modules mc
    JOIN cpus c ON c.module_id = mc.module_id
    WHERE mc.name LIKE '%i7-13700K%'
    LIMIT 1
) AND mb.chipset = 'Z790'
ORDER BY m.price ASC
```

#### G08 라이젠5 9600X랑 맞는 보드 중 경고 없고 싼 5개

5행 · 생성 1717 ms (시도 1) · 실행 20 ms · 규칙 2/2

```sql
SELECT m.*
FROM v_cpu_board_compat v
JOIN modules m ON m.module_id = v.board_id
LEFT JOIN v_cpu_board_warnings w ON w.cpu_id = v.cpu_id AND w.board_id = v.board_id
WHERE v.cpu_id = (
    SELECT mc.module_id
    FROM modules mc
    JOIN cpus c ON c.module_id = mc.module_id
    WHERE mc.name LIKE '%9600X%'
    LIMIT 1
)
AND w.warning_code IS NULL
ORDER BY m.price ASC
LIMIT 5
```

#### G09 라이젠7 7800X3D에 쓸 수 있는 DDR5 32기가 듀얼 킷

62행 · 생성 3141 ms (시도 2) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*, r.memory_spec, r.capacity, r.clock, r.package_count
FROM v_cpu_ram_compat v
JOIN modules m ON m.module_id = v.ram_id
JOIN rams r ON r.module_id = v.ram_id
WHERE v.cpu_id = (
    SELECT mc.module_id
    FROM modules mc
    JOIN cpus c ON c.module_id = mc.module_id
    WHERE mc.name LIKE '%7800X3D%'
    ORDER BY mc.price ASC
    LIMIT 1
)
  AND r.memory_spec = 'DDR5'
  AND r.capacity = 32
  AND r.package_count = 2
ORDER BY m.price ASC
```

#### G10 RTX 5070에 쓸 수 있는 티타늄 파워 중 싼 3개

3행 · 생성 1538 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*
FROM power p
JOIN modules m ON m.module_id = p.module_id
WHERE p.certification = '80PLUS TITANIUM'
  AND p.module_id IN (
    SELECT v.power_id
    FROM v_gpu_power_compat v
    JOIN graphic_cards g ON g.module_id = v.gpu_id
    WHERE g.chipset = 'GeForce RTX 5070'
  )
ORDER BY m.price ASC
LIMIT 3
```

#### G11 보급형 DDR4 8기가 램

14행 · 생성 1620 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, r.memory_spec, r.capacity, r.clock, r.package_count
FROM modules m
JOIN rams r ON r.module_id = m.module_id
WHERE r.memory_spec = 'DDR4' AND r.capacity = 8
ORDER BY m.price ASC, m.performance_score ASC
```

#### G12 골드 이하 등급 SFX 파워

12행 · 생성 1490 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, p.rated_power, p.certification, p.form_factor
FROM modules m
JOIN power p ON p.module_id = m.module_id
WHERE p.form_factor = 'SFX'
  AND p.certification IN ('80PLUS STANDARD', '80PLUS BRONZE', '80PLUS GOLD')
ORDER BY m.price ASC
```

#### G13 2테라 M.2 중 쓰기 6500 넘는 것

37행 · 생성 1742 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.module_id, m.name, m.brand, m.price, m.performance_score, m.image_url, s.form_factor, s.capacity, s.read_speed, s.write_speed FROM modules m JOIN ssds s ON s.module_id = m.module_id WHERE s.form_factor = 'M.2 2280' AND s.capacity BETWEEN 1920 AND 2048 AND s.write_speed > 6500 ORDER BY m.price ASC
```

#### G14 WQHD 게이밍 모니터

28행 · 생성 1364 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, mo.screen_size, mo.resolution, mo.panel_type, mo.refresh_rate, mo.aspect_ratio
FROM modules m
JOIN monitors mo ON mo.module_id = m.module_id
WHERE mo.resolution LIKE '%3440x1440%' AND mo.refresh_rate >= 144
ORDER BY m.price ASC
```

#### G15 가성비 CPU 10개

10행 · 생성 1560 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
ORDER BY (m.performance_score / NULLIF(m.price, 0)) DESC, m.price ASC
LIMIT 10
```

#### G16 하이엔드 AM4 보드 (X 칩셋) 중 ATX

9행 · 생성 1585 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, mb.chipset, mb.form_factor, mb.socket, mb.memory_spec FROM modules m JOIN main_boards mb ON mb.module_id = m.module_id WHERE mb.socket = 'AM4' AND mb.chipset LIKE 'X%' AND mb.form_factor = 'ATX' ORDER BY m.price ASC
```

#### G17 110만원대 게임용 컴퓨터 견적

6행 · 생성 2858 ms (시도 1) · 실행 7 ms · 규칙 11/12

```sql
WITH cpu AS (
    SELECT c.module_id, m.price
    FROM cpus c
    JOIN modules m ON m.module_id = c.module_id
    ORDER BY (m.price <= 300000) DESC,
             CASE WHEN m.price <= 300000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
board AS (
    SELECT v.board_id AS module_id, m.price
    FROM v_cpu_board_compat v
    JOIN cpu ON cpu.module_id = v.cpu_id
    JOIN modules m ON m.module_id = v.board_id
    ORDER BY (m.price <= 150000) DESC,
             CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ram AS (
    SELECT v.ram_id AS module_id, m.price
    FROM v_ram_board_compat v
    JOIN board ON board.module_id = v.board_id
    JOIN rams r ON r.module_id = v.ram_id
    JOIN modules m ON m.module_id = v.ram_id
    WHERE r.capacity >= 16
    ORDER BY (m.price <= 120000) DESC,
             CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ssd AS (
    SELECT s.module_id, m.price
    FROM ssds s
    JOIN modules m ON m.module_id = s.module_id
    WHERE s.capacity >= 500
    ORDER BY (m.price <= 120000) DESC,
             CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
rest AS (
    SELECT 1200000 - SUM(price) AS won
    FROM (
        SELECT price FROM cpu
        UNION ALL SELECT price FROM board
        UNION ALL SELECT price FROM ram
        UNION ALL SELECT price FROM ssd
    ) t
),
gpu AS (
    SELECT g.module_id, m.price
    FROM graphic_cards g
    JOIN modules m ON m.module_id = g.module_id
    CROSS JOIN rest
    ORDER BY (m.price <= rest.won) DESC,
             CASE WHEN m.price <= rest.won THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
psu AS (
    SELECT p.module_id, m.price
    FROM v_gpu_power_compat v
    JOIN gpu ON gpu.module_id = v.gpu_id
    JOIN power p ON p.module_id = v.power_id
    JOIN modules m ON m.module_id = p.module_id
    ORDER BY (m.price <= 120000) DESC,
             CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
picked AS (
    SELECT module_id FROM cpu
    UNION ALL SELECT module_id FROM board
    UNION ALL SELECT module_id FROM ram
    UNION ALL SELECT module_id FROM ssd
    UNION ALL SELECT module_id FROM gpu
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

- 걸린 규칙: 견적: 합계 1,269,000 ≤ 1,199,999

#### G18 160만원쯤으로 라이젠 게임 컴퓨터

6행 · 생성 3018 ms (시도 1) · 실행 6 ms · 규칙 13/13

```sql
WITH
cpu AS (
  SELECT c.module_id, m.price
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE m.brand = 'AMD'
  ORDER BY (m.price <= 350000) DESC,
           CASE WHEN m.price <= 350000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
board AS (
  SELECT v.board_id AS module_id, m.price
  FROM v_cpu_board_compat v
  JOIN cpu ON cpu.module_id = v.cpu_id
  JOIN modules m ON m.module_id = v.board_id
  ORDER BY (m.price <= 200000) DESC,
           CASE WHEN m.price <= 200000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ram AS (
  SELECT v.ram_id AS module_id, m.price
  FROM v_ram_board_compat v
  JOIN board ON board.module_id = v.board_id
  JOIN rams r ON r.module_id = v.ram_id
  JOIN modules m ON m.module_id = v.ram_id
  WHERE r.capacity >= 16
  ORDER BY (m.price <= 150000) DESC,
           CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ssd AS (
  SELECT s.module_id, m.price
  FROM ssds s
  JOIN modules m ON m.module_id = s.module_id
  WHERE s.capacity >= 500
  ORDER BY (m.price <= 150000) DESC,
           CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
rest AS (
  SELECT 1760000 - 120000 - SUM(price) AS won
  FROM (SELECT price FROM cpu
        UNION ALL SELECT price FROM board
        UNION ALL SELECT price FROM ram
        UNION ALL SELECT price FROM ssd) t
),
gpu AS (
  SELECT g.module_id
  FROM graphic_cards g
  JOIN modules m ON m.module_id = g.module_id
  CROSS JOIN rest
  ORDER BY (m.price <= rest.won) DESC,
           CASE WHEN m.price <= rest.won THEN m.price END DESC,
           m.price ASC
  LIMIT 1
),
psu AS (
  SELECT v.power_id AS module_id, m.price
  FROM v_gpu_power_compat v
  JOIN gpu ON gpu.module_id = v.gpu_id
  JOIN modules m ON m.module_id = v.power_id
  ORDER BY (m.price <= 120000) DESC,
           CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
picked AS (
  SELECT module_id FROM cpu
  UNION ALL SELECT module_id FROM board
  UNION ALL SELECT module_id FROM ram
  UNION ALL SELECT module_id FROM ssd
  UNION ALL SELECT module_id FROM gpu
  UNION ALL SELECT module_id FROM psu
)
SELECT ct.category_name, m.*, SUM(m.price) OVER () AS total_price
FROM picked p
JOIN modules m ON m.module_id = p.module_id
JOIN categories ct ON ct.category_id = m.category_id
ORDER BY m.category_id
```

#### G19 250만원 안팎 영상편집 PC, 램 64기가

6행 · 생성 3928 ms (시도 1) · 실행 4 ms · 규칙 12/13

```sql
WITH
-- 1. Choose CPU (no specific constraints, just best performance within overall budget)
cpu AS (
    SELECT m.module_id
    FROM cpus c
    JOIN modules m ON m.module_id = c.module_id
    ORDER BY (m.price <= 2750000) DESC,
             m.performance_score DESC,
             m.price ASC
    LIMIT 1
),
-- 2. Choose a compatible mainboard for the selected CPU
board AS (
    SELECT v.board_id AS module_id
    FROM v_cpu_board_compat v
    JOIN cpu ON cpu.module_id = v.cpu_id
    JOIN modules m ON m.module_id = v.board_id
    ORDER BY (m.price <= 2750000) DESC,
             m.performance_score DESC,
             m.price ASC
    LIMIT 1
),
-- 3. Choose RAM (64GB or more) compatible with the selected board
ram AS (
    SELECT r.module_id
    FROM v_ram_board_compat v
    JOIN board ON board.module_id = v.board_id
    JOIN rams r ON r.module_id = v.ram_id
    JOIN modules m ON m.module_id = r.module_id
    WHERE r.capacity >= 64
    ORDER BY (m.price <= 2750000) DESC,
             m.performance_score DESC,
             m.price ASC
    LIMIT 1
),
-- 4. Choose an SSD (no extra constraints)
ssd AS (
    SELECT s.module_id
    FROM ssds s
    JOIN modules m ON m.module_id = s.module_id
    ORDER BY (m.price <= 2750000) DESC,
             m.performance_score DESC,
             m.price ASC
    LIMIT 1
),
-- 5. Calculate remaining budget after picking CPU, board, RAM and SSD
budget_rest AS (
    SELECT 2750000 - SUM(m.price) AS won
    FROM (
        SELECT module_id FROM cpu
        UNION ALL SELECT module_id FROM board
        UNION ALL SELECT module_id FROM ram
        UNION ALL SELECT module_id FROM ssd
    ) p
    JOIN modules m ON m.module_id = p.module_id
),
-- 6. Choose GPU using the remaining money (price <= remaining)
--    Prioritize GPUs that fit into the remaining budget, then the most expensive one within that budget
gpu AS (
    SELECT g.module_id
    FROM graphic_cards g
    JOIN modules m ON m.module_id = g.module_id
    CROSS JOIN budget_rest br
    ORDER BY (m.price <= br.won) DESC,
             CASE WHEN m.price <= br.won THEN m.price END DESC,
             m.price ASC
    LIMIT 1
),
-- 7. Choose a power supply compatible with the selected GPU
psu AS (
    SELECT v.power_id AS module_id
    FROM v_gpu_power_compat v
    JOIN gpu ON gpu.module_id = v.gpu_id
    JOIN modules m ON m.module_id = v.power_id
    ORDER BY (m.price <= 2750000) DESC,
             m.performance_score DESC,
             m.price ASC
    LIMIT 1
),
-- 8. Gather all selected component IDs
picked AS (
    SELECT module_id FROM cpu
    UNION ALL SELECT module_id FROM board
    UNION ALL SELECT module_id FROM ram
    UNION ALL SELECT module_id FROM ssd
    UNION ALL SELECT module_id FROM psu
    UNION ALL SELECT module_id FROM gpu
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

- 걸린 규칙: 견적: 합계 3,008,000 ≤ 2,750,000

#### G20 60만원 정도 사무용, 내장그래픽

5행 · 생성 2726 ms (시도 1) · 실행 3 ms · 규칙 12/12

```sql
WITH cpu AS (
  SELECT c.module_id, m.price
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE c.has_graphics = 1
  ORDER BY (m.price <= 250000) DESC,
           CASE WHEN m.price <= 250000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
board AS (
  SELECT v.board_id AS module_id, m.price
  FROM v_cpu_board_compat v
  JOIN cpu ON cpu.module_id = v.cpu_id
  JOIN main_boards mb ON mb.module_id = v.board_id
  JOIN modules m ON m.module_id = v.board_id
  WHERE mb.has_video_output = 1
  ORDER BY (m.price <= 150000) DESC,
           CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ram AS (
  SELECT v.ram_id AS module_id, m.price
  FROM v_ram_board_compat v
  JOIN board ON board.module_id = v.board_id
  JOIN rams r ON r.module_id = v.ram_id
  JOIN modules m ON m.module_id = v.ram_id
  WHERE r.capacity >= 16
  ORDER BY (m.price <= 120000) DESC,
           CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
psu AS (
  SELECT p.module_id, m.price
  FROM power p
  JOIN modules m ON m.module_id = p.module_id
  ORDER BY (m.price <= 80000) DESC,
           CASE WHEN m.price <= 80000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
rest AS (
  SELECT 600000 - SUM(price) AS won
  FROM (SELECT price FROM cpu UNION ALL SELECT price FROM board UNION ALL SELECT price FROM ram UNION ALL SELECT price FROM psu) t
),
ssd AS (
  SELECT s.module_id, m.price
  FROM ssds s
  JOIN modules m ON m.module_id = s.module_id
  CROSS JOIN rest
  ORDER BY (m.price <= rest.won) DESC,
           CASE WHEN m.price <= rest.won THEN m.price END DESC,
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
SELECT ct.category_name, m.*, SUM(m.price) OVER () AS total_price
FROM picked p
JOIN modules m ON m.module_id = p.module_id
JOIN categories ct ON ct.category_id = m.category_id
ORDER BY m.category_id
```

## 질문별 상세

<details><summary><b>G01</b> RTX 4060 (Ti 말고) 그래픽카드 — pass · 결과 표 14개</summary>

- 의도: L3
- 요청: `{"question": "RTX 4060 (Ti 말고) 그래픽카드", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.91, "model": "jev-1.14.0", "latency_ms": 266, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2172 ms = 판정 266 + 생성 1867 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1361", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.910", "retry_count": "1", "latency_ms": "2139"}
- 결과: 14행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.chipset LIKE '%RTX 4060%'
  AND g.chipset NOT LIKE '%Ti%'
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1983,
  "category_id": 4,
  "name": "MSI 지포스 RTX 4060 벤투스 2X OC 8GB (병행수입)",
  "brand": "MSI",
  "price": 383000,
  "performance_score": 19572,
  "image_url": null
 },
 {
  "module_id": 2029,
  "category_id": 4,
  "name": "GIGABYTE 지포스 RTX 4060 WINDFORCE OC 8GB (병행수입)",
  "brand": "GIGABYTE",
  "price": 399000,
  "performance_score": 19447,
  "image_url": null
 },
 {
  "module_id": 1877,
  "category_id": 4,
  "name": "MSI 지포스 RTX 4060 벤투스 2X 블랙 OC 8GB (병행수입)",
  "brand": "MSI",
  "price": 400000,
  "performance_score": 19478,
  "image_url": null
 },
 {
  "module_id": 523,
  "category_id": 4,
  "name": "MSI 지포스 RTX 4060 벤투스 2X OC 8GB",
  "brand": "MSI",
  "price": 413000,
  "performance_score": 19572,
  "image_url": null
 },
 {
  "module_id": 581,
  "category_id": 4,
  "name": "ASUS DUAL 지포스 RTX 4060 OC 8GB",
  "brand": "ASUS",
  "price": 418000,
  "performance_score": 19541,
  "image_url": null
 }
]
```

</details>

<details><summary><b>G02</b> RX 9070 XT 말고 그냥 RX 9070 — pass · 결과 표 12개</summary>

- 의도: L3
- 요청: `{"question": "RX 9070 XT 말고 그냥 RX 9070", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.84, "model": "jev-1.14.0", "latency_ms": 203, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1703 ms = 판정 203 + 생성 1483 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1362", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.840", "retry_count": "1", "latency_ms": "1690"}
- 결과: 12행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM graphic_cards g
JOIN modules m ON m.module_id = g.module_id
WHERE g.chipset = 'Radeon RX 9070'
```

```json
[
 {
  "module_id": 483,
  "category_id": 4,
  "name": "PowerColor 라데온 RX 9070 Fighter 16GB",
  "brand": "PowerColor",
  "price": 827000,
  "performance_score": 26380,
  "image_url": null
 },
 {
  "module_id": 515,
  "category_id": 4,
  "name": "ASRock 라데온 RX 9070 Challenger OC 16GB",
  "brand": "ASRock",
  "price": 872000,
  "performance_score": 26249,
  "image_url": null
 },
 {
  "module_id": 545,
  "category_id": 4,
  "name": "PowerColor 라데온 RX 9070 Hellhound 16GB",
  "brand": "PowerColor",
  "price": 931000,
  "performance_score": 26763,
  "image_url": null
 },
 {
  "module_id": 577,
  "category_id": 4,
  "name": "GIGABYTE 라데온 RX 9070 GAMING OC 16GB",
  "brand": "GIGABYTE",
  "price": 939000,
  "performance_score": 26808,
  "image_url": null
 },
 {
  "module_id": 1925,
  "category_id": 4,
  "name": "PowerColor 라데온 RX 9070 Fighter 화이트 16GB",
  "brand": "PowerColor",
  "price": 876000,
  "performance_score": 26380,
  "image_url": null
 }
]
```

</details>

<details><summary><b>G03</b> 라이젠 X 모델 (X3D, XT 말고) 중 AM5 — pass · 결과 표 22개</summary>

- 의도: L3
- 요청: `{"question": "라이젠 X 모델 (X3D, XT 말고) 중 AM5", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.62, "model": "jev-1.14.0", "latency_ms": 196, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1722 ms = 판정 196 + 생성 1506 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1363", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.620", "retry_count": "1", "latency_ms": "1707"}
- 결과: 22행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.name LIKE '%라이젠%'
  AND m.name LIKE '%X%'
  AND m.name NOT LIKE '%X3D%'
  AND m.name NOT LIKE '%XT%'
  AND c.socket = 'AM5'
ORDER BY m.price ASC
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
  "image_url": null
 },
 {
  "module_id": 1392,
  "category_id": 1,
  "name": "AMD 라이젠5 7600X (벌크)",
  "brand": "AMD",
  "price": 262000,
  "performance_score": 28800,
  "image_url": null
 },
 {
  "module_id": 114,
  "category_id": 1,
  "name": "AMD 라이젠5 7600X",
  "brand": "AMD",
  "price": 279000,
  "performance_score": 28800,
  "image_url": null
 },
 {
  "module_id": 1417,
  "category_id": 1,
  "name": "AMD 라이젠5 9600X (병행수입)",
  "brand": "AMD",
  "price": 311000,
  "performance_score": 30200,
  "image_url": null
 },
 {
  "module_id": 1415,
  "category_id": 1,
  "name": "AMD 라이젠5 9600X (벌크)",
  "brand": "AMD",
  "price": 327000,
  "performance_score": 30200,
  "image_url": null
 }
]
```

</details>

<details><summary><b>G04</b> i9 KF 프로세서 — pass · 결과 표 9개</summary>

- 의도: L3
- 요청: `{"question": "i9 KF 프로세서", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.92, "model": "jev-1.14.0", "latency_ms": 205, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1600 ms = 판정 205 + 생성 1377 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1364", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.920", "retry_count": "1", "latency_ms": "1587"}
- 결과: 9행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, cores, threads, tdp_watt, has_graphics, overclockable

```sql
SELECT m.*, c.cores, c.threads, c.tdp_watt, c.has_graphics, c.overclockable
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.brand = '인텔'
  AND m.name LIKE '%i9%'
  AND m.name REGEXP '[0-9]KF( |$)'
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1232,
  "category_id": 1,
  "name": "인텔 코어 i9-12900KF (병행수입)",
  "brand": "인텔",
  "price": 485000,
  "performance_score": 41000,
  "image_url": null,
  "cores": 16,
  "threads": 24,
  "tdp_watt": 125,
  "has_graphics": false,
  "overclockable": true
 },
 {
  "module_id": 1230,
  "category_id": 1,
  "name": "인텔 코어 i9-12900KF (벌크)",
  "brand": "인텔",
  "price": 512000,
  "performance_score": 41000,
  "image_url": null,
  "cores": 16,
  "threads": 24,
  "tdp_watt": 125,
  "has_graphics": false,
  "overclockable": true
 },
 {
  "module_id": 1231,
  "category_id": 1,
  "name": "인텔 코어 i9-12900KF (멀티팩)",
  "brand": "인텔",
  "price": 516000,
  "performance_score": 41000,
  "image_url": null,
  "cores": 16,
  "threads": 24,
  "tdp_watt": 125,
  "has_graphics": false,
  "overclockable": true
 },
 {
  "module_id": 18,
  "category_id": 1,
  "name": "인텔 코어 i9-12900KF",
  "brand": "인텔",
  "price": 549000,
  "performance_score": 41000,
  "image_url": null,
  "cores": 16,
  "threads": 24,
  "tdp_watt": 125,
  "has_graphics": false,
  "overclockable": true
 },
 {
  "module_id": 1270,
  "category_id": 1,
  "name": "인텔 코어 i9-13900KF (병행수입)",
  "brand": "인텔",
  "price": 612000,
  "performance_score": 59500,
  "image_url": null,
  "cores": 24,
  "threads": 32,
  "tdp_watt": 125,
  "has_graphics": false,
  "overclockable": true
 }
]
```

</details>

<details><summary><b>G05</b> 인텔 13세대 i5 중 제일 싼 3개 — reject · 안내·DB</summary>

- 의도: L3
- 요청: `{"question": "인텔 13세대 i5 중 제일 싼 3개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "missing_data", "confidence": 0.76, "model": "jev-1.14.0", "latency_ms": 189, "rejected": true}
- 응답: HTTP 422, code NL2SQL_MISSING_DATA, message 판매·리뷰 정보는 아직 제공하지 않아요.
- 시간: 총 200 ms = 판정 189 + 생성 - + 실행 - ms (+ 그 밖의 오버헤드)
- 내역 기록: 정상 · {"query_id": "1365", "user_id": "2", "status": "UNANSWERABLE", "verdict": "missing_data", "verdict_confidence": "0.760", "retry_count": "0", "latency_ms": "191"}

</details>

<details><summary><b>G06</b> 라이젠 7000번대 중 8코어 이상 — pass · 결과 표 20개</summary>

- 의도: L3
- 요청: `{"question": "라이젠 7000번대 중 8코어 이상", "userId": 2}`
- 판정: {"status": "judged", "verdict": "missing_data", "confidence": 0.42, "model": "jev-1.14.0", "latency_ms": 193, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1756 ms = 판정 193 + 생성 1525 + 실행 8 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1366", "user_id": "2", "status": "SUCCESS", "verdict": "missing_data", "verdict_confidence": "0.420", "retry_count": "1", "latency_ms": "1729"}
- 결과: 20행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, cores, threads

```sql
SELECT m.*, c.cores, c.threads
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
WHERE m.name LIKE '%라이젠%'
  AND m.name REGEXP '7[0-9]{3}'
  AND c.cores >= 8
ORDER BY c.cores DESC, m.price ASC
```

```json
[
 {
  "module_id": 1404,
  "category_id": 1,
  "name": "AMD 라이젠9 7950X (병행수입)",
  "brand": "AMD",
  "price": 730000,
  "performance_score": 62500,
  "image_url": null,
  "cores": 16,
  "threads": 32
 },
 {
  "module_id": 122,
  "category_id": 1,
  "name": "AMD 라이젠9 7950X",
  "brand": "AMD",
  "price": 789000,
  "performance_score": 62500,
  "image_url": null,
  "cores": 16,
  "threads": 32
 },
 {
  "module_id": 1406,
  "category_id": 1,
  "name": "AMD 라이젠9 7950X3D (멀티팩)",
  "brand": "AMD",
  "price": 840000,
  "performance_score": 62500,
  "image_url": null,
  "cores": 16,
  "threads": 32
 },
 {
  "module_id": 1405,
  "category_id": 1,
  "name": "AMD 라이젠9 7950X3D (벌크)",
  "brand": "AMD",
  "price": 846000,
  "performance_score": 62500,
  "image_url": null,
  "cores": 16,
  "threads": 32
 },
 {
  "module_id": 123,
  "category_id": 1,
  "name": "AMD 라이젠9 7950X3D",
  "brand": "AMD",
  "price": 899000,
  "performance_score": 62500,
  "image_url": null,
  "cores": 16,
  "threads": 32
 }
]
```

</details>

<details><summary><b>G07</b> i7-13700K랑 맞는 Z790 보드 — pass · 결과 표 55개</summary>

- 의도: L3
- 요청: `{"question": "i7-13700K랑 맞는 Z790 보드", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.94, "model": "jev-1.14.0", "latency_ms": 184, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1714 ms = 판정 184 + 생성 1501 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1367", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.940", "retry_count": "1", "latency_ms": "1690"}
- 결과: 55행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, form_factor, socket, memory_spec, memory_slots, max_memory_gb, has_video_output

```sql
SELECT m.*, mb.chipset, mb.form_factor, mb.socket, mb.memory_spec, mb.memory_slots, mb.max_memory_gb, mb.has_video_output
FROM v_cpu_board_compat v
JOIN main_boards mb ON mb.module_id = v.board_id
JOIN modules m ON m.module_id = v.board_id
WHERE v.cpu_id = (
    SELECT mc.module_id
    FROM modules mc
    JOIN cpus c ON c.module_id = mc.module_id
    WHERE mc.name LIKE '%i7-13700K%'
    LIMIT 1
) AND mb.chipset = 'Z790'
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1468,
  "category_id": 2,
  "name": "ASRock Z790M PG Lightning/D4 (병행수입)",
  "brand": "ASRock",
  "price": 214000,
  "performance_score": null,
  "image_url": null,
  "chipset": "Z790",
  "form_factor": "M-ATX",
  "socket": "LGA1700",
  "memory_spec": "DDR4",
  "memory_slots": 4,
  "max_memory_gb": 128,
  "has_video_output": true
 },
 {
  "module_id": 176,
  "category_id": 2,
  "name": "ASRock Z790M PG Lightning/D4",
  "brand": "ASRock",
  "price": 229000,
  "performance_score": null,
  "image_url": null,
  "chipset": "Z790",
  "form_factor": "M-ATX",
  "socket": "LGA1700",
  "memory_spec": "DDR4",
  "memory_slots": 4,
  "max_memory_gb": 128,
  "has_video_output": true
 },
 {
  "module_id": 1467,
  "category_id": 2,
  "name": "ASRock Z790M PG Lightning/D4 화이트",
  "brand": "ASRock",
  "price": 239000,
  "performance_score": null,
  "image_url": null,
  "chipset": "Z790",
  "form_factor": "M-ATX",
  "socket": "LGA1700",
  "memory_spec": "DDR4",
  "memory_slots": 4,
  "max_memory_gb": 128,
  "has_video_output": true
 },
 {
  "module_id": 1466,
  "category_id": 2,
  "name": "ASRock Z790M PG Lightning WiFi/D4",
  "brand": "ASRock",
  "price": 259000,
  "performance_score": null,
  "image_url": null,
  "chipset": "Z790",
  "form_factor": "M-ATX",
  "socket": "LGA1700",
  "memory_spec": "DDR4",
  "memory_slots": 4,
  "max_memory_gb": 128,
  "has_video_output": true
 },
 {
  "module_id": 1465,
  "category_id": 2,
  "name": "ASRock Z790 Pro RS (병행수입)",
  "brand": "ASRock",
  "price": 273000,
  "performance_score": null,
  "image_url": null,
  "chipset": "Z790",
  "form_factor": "ATX",
  "socket": "LGA1700",
  "memory_spec": "DDR5",
  "memory_slots": 4,
  "max_memory_gb": 192,
  "has_video_output": true
 }
]
```

</details>

<details><summary><b>G08</b> 라이젠5 9600X랑 맞는 보드 중 경고 없고 싼 5개 — pass · 결과 표 5개</summary>

- 의도: L3
- 요청: `{"question": "라이젠5 9600X랑 맞는 보드 중 경고 없고 싼 5개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.9, "model": "jev-1.14.0", "latency_ms": 184, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1935 ms = 판정 184 + 생성 1717 + 실행 20 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1368", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.900", "retry_count": "1", "latency_ms": "1923"}
- 결과: 5행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM v_cpu_board_compat v
JOIN modules m ON m.module_id = v.board_id
LEFT JOIN v_cpu_board_warnings w ON w.cpu_id = v.cpu_id AND w.board_id = v.board_id
WHERE v.cpu_id = (
    SELECT mc.module_id
    FROM modules mc
    JOIN cpus c ON c.module_id = mc.module_id
    WHERE mc.name LIKE '%9600X%'
    LIMIT 1
)
AND w.warning_code IS NULL
ORDER BY m.price ASC
LIMIT 5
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

<details><summary><b>G09</b> 라이젠7 7800X3D에 쓸 수 있는 DDR5 32기가 듀얼 킷 — pass · 결과 표 62개</summary>

- 의도: L3
- 요청: `{"question": "라이젠7 7800X3D에 쓸 수 있는 DDR5 32기가 듀얼 킷", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.87, "model": "jev-1.14.0", "latency_ms": 194, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 3367 ms = 판정 194 + 생성 3141 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 2회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1369", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.870", "retry_count": "2", "latency_ms": "3341"}
- 결과: 62행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, memory_spec, capacity, clock, package_count

```sql
SELECT m.*, r.memory_spec, r.capacity, r.clock, r.package_count
FROM v_cpu_ram_compat v
JOIN modules m ON m.module_id = v.ram_id
JOIN rams r ON r.module_id = v.ram_id
WHERE v.cpu_id = (
    SELECT mc.module_id
    FROM modules mc
    JOIN cpus c ON c.module_id = mc.module_id
    WHERE mc.name LIKE '%7800X3D%'
    ORDER BY mc.price ASC
    LIMIT 1
)
  AND r.memory_spec = 'DDR5'
  AND r.capacity = 32
  AND r.package_count = 2
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1778,
  "category_id": 3,
  "name": "TeamGroup T-Force Vulcan DDR5-5600 CL40 32GB(16Gx2) (병행수입)",
  "brand": "TeamGroup",
  "price": 130000,
  "performance_score": 89600,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 32,
  "clock": 5600,
  "package_count": 2
 },
 {
  "module_id": 1780,
  "category_id": 3,
  "name": "TeamGroup T-Force Vulcan DDR5-6000 CL30 32GB(16Gx2) (벌크)",
  "brand": "TeamGroup",
  "price": 132000,
  "performance_score": 96000,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 32,
  "clock": 6000,
  "package_count": 2
 },
 {
  "module_id": 1739,
  "category_id": 3,
  "name": "G.SKILL Ripjaws S5 DDR5-5600 CL28 32GB(16Gx2) (벌크)",
  "brand": "G.SKILL",
  "price": 136000,
  "performance_score": 89600,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 32,
  "clock": 5600,
  "package_count": 2
 },
 {
  "module_id": 450,
  "category_id": 3,
  "name": "마이크론 Crucial Pro DDR5-5600 CL46 32GB(16Gx2)",
  "brand": "마이크론",
  "price": 141000,
  "performance_score": 89600,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 32,
  "clock": 5600,
  "package_count": 2
 },
 {
  "module_id": 386,
  "category_id": 3,
  "name": "TeamGroup T-Force Vulcan DDR5-5600 CL40 32GB(16Gx2)",
  "brand": "TeamGroup",
  "price": 141000,
  "performance_score": 89600,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 32,
  "clock": 5600,
  "package_count": 2
 }
]
```

</details>

<details><summary><b>G10</b> RTX 5070에 쓸 수 있는 티타늄 파워 중 싼 3개 — pass · 결과 표 3개</summary>

- 의도: L3
- 요청: `{"question": "RTX 5070에 쓸 수 있는 티타늄 파워 중 싼 3개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.77, "model": "jev-1.14.0", "latency_ms": 195, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1750 ms = 판정 195 + 생성 1538 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1370", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.770", "retry_count": "1", "latency_ms": "1737"}
- 결과: 3행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM power p
JOIN modules m ON m.module_id = p.module_id
WHERE p.certification = '80PLUS TITANIUM'
  AND p.module_id IN (
    SELECT v.power_id
    FROM v_gpu_power_compat v
    JOIN graphic_cards g ON g.module_id = v.gpu_id
    WHERE g.chipset = 'GeForce RTX 5070'
  )
ORDER BY m.price ASC
LIMIT 3
```

```json
[
 {
  "module_id": 2252,
  "category_id": 5,
  "name": "be quiet! DARK POWER 13 850W TITANIUM (벌크)",
  "brand": "be quiet!",
  "price": 258000,
  "performance_score": 94,
  "image_url": null
 },
 {
  "module_id": 2253,
  "category_id": 5,
  "name": "be quiet! DARK POWER 13 1000W TITANIUM (벌크)",
  "brand": "be quiet!",
  "price": 277000,
  "performance_score": 94,
  "image_url": null
 },
 {
  "module_id": 699,
  "category_id": 5,
  "name": "be quiet! DARK POWER 13 850W TITANIUM",
  "brand": "be quiet!",
  "price": 286000,
  "performance_score": 94,
  "image_url": null
 }
]
```

</details>

<details><summary><b>G11</b> 보급형 DDR4 8기가 램 — pass · 결과 표 14개</summary>

- 의도: L3
- 요청: `{"question": "보급형 DDR4 8기가 램", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.79, "model": "jev-1.14.0", "latency_ms": 193, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1830 ms = 판정 193 + 생성 1620 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1371", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.790", "retry_count": "1", "latency_ms": "1816"}
- 결과: 14행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, memory_spec, capacity, clock, package_count

```sql
SELECT m.*, r.memory_spec, r.capacity, r.clock, r.package_count
FROM modules m
JOIN rams r ON r.module_id = m.module_id
WHERE r.memory_spec = 'DDR4' AND r.capacity = 8
ORDER BY m.price ASC, m.performance_score ASC
```

```json
[
 {
  "module_id": 1702,
  "category_id": 3,
  "name": "삼성전자 DDR4-2666 8GB (벌크)",
  "brand": "삼성전자",
  "price": 25000,
  "performance_score": 21328,
  "image_url": null,
  "memory_spec": "DDR4",
  "capacity": 8,
  "clock": 2666,
  "package_count": 1
 },
 {
  "module_id": 1705,
  "category_id": 3,
  "name": "SK하이닉스 DDR4-3200 8GB (벌크)",
  "brand": "SK하이닉스",
  "price": 26000,
  "performance_score": 25600,
  "image_url": null,
  "memory_spec": "DDR4",
  "capacity": 8,
  "clock": 3200,
  "package_count": 1
 },
 {
  "module_id": 1717,
  "category_id": 3,
  "name": "마이크론 Crucial DDR4-3200 8GB (병행수입)",
  "brand": "마이크론",
  "price": 26000,
  "performance_score": 25600,
  "image_url": null,
  "memory_spec": "DDR4",
  "capacity": 8,
  "clock": 3200,
  "package_count": 1
 },
 {
  "module_id": 1661,
  "category_id": 3,
  "name": "삼성전자 DDR4-3200 8GB (병행수입)",
  "brand": "삼성전자",
  "price": 27000,
  "performance_score": 25600,
  "image_url": null,
  "memory_spec": "DDR4",
  "capacity": 8,
  "clock": 3200,
  "package_count": 1
 },
 {
  "module_id": 1704,
  "category_id": 3,
  "name": "SK하이닉스 DDR4-3200 8GB (병행수입)",
  "brand": "SK하이닉스",
  "price": 27000,
  "performance_score": 25600,
  "image_url": null,
  "memory_spec": "DDR4",
  "capacity": 8,
  "clock": 3200,
  "package_count": 1
 }
]
```

</details>

<details><summary><b>G12</b> 골드 이하 등급 SFX 파워 — pass · 결과 표 12개</summary>

- 의도: L3
- 요청: `{"question": "골드 이하 등급 SFX 파워", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.75, "model": "jev-1.14.0", "latency_ms": 196, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1704 ms = 판정 196 + 생성 1490 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1372", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.750", "retry_count": "1", "latency_ms": "1689"}
- 결과: 12행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, rated_power, certification, form_factor

```sql
SELECT m.*, p.rated_power, p.certification, p.form_factor
FROM modules m
JOIN power p ON p.module_id = m.module_id
WHERE p.form_factor = 'SFX'
  AND p.certification IN ('80PLUS STANDARD', '80PLUS BRONZE', '80PLUS GOLD')
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 2207,
  "category_id": 5,
  "name": "FSP DAGGER PRO 650W SFX 80PLUS GOLD ATX3.0 (벌크)",
  "brand": "FSP",
  "price": 172000,
  "performance_score": 90,
  "image_url": null,
  "rated_power": 650,
  "certification": "80PLUS GOLD",
  "form_factor": "SFX"
 },
 {
  "module_id": 669,
  "category_id": 5,
  "name": "FSP DAGGER PRO 650W SFX 80PLUS GOLD ATX3.0",
  "brand": "FSP",
  "price": 186000,
  "performance_score": 90,
  "image_url": null,
  "rated_power": 650,
  "certification": "80PLUS GOLD",
  "form_factor": "SFX"
 },
 {
  "module_id": 2237,
  "category_id": 5,
  "name": "쿨러마스터 V SFX GOLD 750W ATX3.0 (벌크)",
  "brand": "쿨러마스터",
  "price": 192000,
  "performance_score": 90,
  "image_url": null,
  "rated_power": 750,
  "certification": "80PLUS GOLD",
  "form_factor": "SFX"
 },
 {
  "module_id": 2208,
  "category_id": 5,
  "name": "FSP DAGGER PRO 750W SFX 80PLUS GOLD ATX3.0 (병행수입)",
  "brand": "FSP",
  "price": 197000,
  "performance_score": 90,
  "image_url": null,
  "rated_power": 750,
  "certification": "80PLUS GOLD",
  "form_factor": "SFX"
 },
 {
  "module_id": 688,
  "category_id": 5,
  "name": "쿨러마스터 V SFX GOLD 750W ATX3.0",
  "brand": "쿨러마스터",
  "price": 207000,
  "performance_score": 90,
  "image_url": null,
  "rated_power": 750,
  "certification": "80PLUS GOLD",
  "form_factor": "SFX"
 }
]
```

</details>

<details><summary><b>G13</b> 2테라 M.2 중 쓰기 6500 넘는 것 — pass · 결과 표 37개</summary>

- 의도: L3
- 요청: `{"question": "2테라 M.2 중 쓰기 6500 넘는 것", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.95, "model": "jev-1.14.0", "latency_ms": 234, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2005 ms = 판정 234 + 생성 1742 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1373", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.950", "retry_count": "1", "latency_ms": "1981"}
- 결과: 37행, 컬럼 module_id, name, brand, price, performance_score, image_url, form_factor, capacity, read_speed, write_speed

```sql
SELECT m.module_id, m.name, m.brand, m.price, m.performance_score, m.image_url, s.form_factor, s.capacity, s.read_speed, s.write_speed FROM modules m JOIN ssds s ON s.module_id = m.module_id WHERE s.form_factor = 'M.2 2280' AND s.capacity BETWEEN 1920 AND 2048 AND s.write_speed > 6500 ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 2401,
  "name": "Crucial T500 M.2 NVMe 2TB (벌크)",
  "brand": "마이크론",
  "price": 203000,
  "performance_score": 46487,
  "image_url": null,
  "form_factor": "M.2 2280",
  "capacity": 2000,
  "read_speed": 7400,
  "write_speed": 7000
 },
 {
  "module_id": 2400,
  "name": "Crucial T500 M.2 NVMe 2TB (병행수입)",
  "brand": "마이크론",
  "price": 204000,
  "performance_score": 46487,
  "image_url": null,
  "form_factor": "M.2 2280",
  "capacity": 2000,
  "read_speed": 7400,
  "write_speed": 7000
 },
 {
  "module_id": 2334,
  "name": "WD Black SN850X M.2 NVMe 2TB (벌크)",
  "brand": "Western Digital",
  "price": 221000,
  "performance_score": 51176,
  "image_url": null,
  "form_factor": "M.2 2280",
  "capacity": 2000,
  "read_speed": 7300,
  "write_speed": 6600
 },
 {
  "module_id": 2433,
  "name": "Kingston FURY Renegade M.2 NVMe 2TB (병행수입)",
  "brand": "Kingston",
  "price": 225000,
  "performance_score": 46859,
  "image_url": null,
  "form_factor": "M.2 2280",
  "capacity": 2000,
  "read_speed": 7300,
  "write_speed": 7000
 },
 {
  "module_id": 802,
  "name": "Crucial T500 M.2 NVMe 2TB",
  "brand": "마이크론",
  "price": 225000,
  "performance_score": 46487,
  "image_url": null,
  "form_factor": "M.2 2280",
  "capacity": 2000,
  "read_speed": 7400,
  "write_speed": 7000
 }
]
```

</details>

<details><summary><b>G14</b> WQHD 게이밍 모니터 — pass · 결과 표 28개</summary>

- 의도: L3
- 요청: `{"question": "WQHD 게이밍 모니터", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.87, "model": "jev-1.14.0", "latency_ms": 206, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1590 ms = 판정 206 + 생성 1364 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1374", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.870", "retry_count": "1", "latency_ms": "1574"}
- 결과: 28행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, screen_size, resolution, panel_type, refresh_rate, aspect_ratio

```sql
SELECT m.*, mo.screen_size, mo.resolution, mo.panel_type, mo.refresh_rate, mo.aspect_ratio
FROM modules m
JOIN monitors mo ON mo.module_id = m.module_id
WHERE mo.resolution LIKE '%3440x1440%' AND mo.refresh_rate >= 144
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1159,
  "category_id": 8,
  "name": "알파스캔 AOC 게이밍 34인치 WQHD VA 180Hz",
  "brand": "알파스캔",
  "price": 433000,
  "performance_score": 892,
  "image_url": null,
  "screen_size": 34.0,
  "resolution": "WQHD (3440x1440)",
  "panel_type": "VA",
  "refresh_rate": 180,
  "aspect_ratio": "21:9"
 },
 {
  "module_id": 2937,
  "category_id": 8,
  "name": "알파스캔 AOC 게이밍 34인치 WQHD VA 180Hz (높낮이 조절)",
  "brand": "알파스캔",
  "price": 452000,
  "performance_score": 892,
  "image_url": null,
  "screen_size": 34.0,
  "resolution": "WQHD (3440x1440)",
  "panel_type": "VA",
  "refresh_rate": 180,
  "aspect_ratio": "21:9"
 },
 {
  "module_id": 1139,
  "category_id": 8,
  "name": "GIGABYTE 34인치 WQHD VA 180Hz",
  "brand": "GIGABYTE",
  "price": 497000,
  "performance_score": 892,
  "image_url": null,
  "screen_size": 34.0,
  "resolution": "WQHD (3440x1440)",
  "panel_type": "VA",
  "refresh_rate": 180,
  "aspect_ratio": "21:9"
 },
 {
  "module_id": 1093,
  "category_id": 8,
  "name": "LG전자 울트라와이드 38인치 WQHD IPS 144Hz",
  "brand": "LG전자",
  "price": 511000,
  "performance_score": 713,
  "image_url": null,
  "screen_size": 38.0,
  "resolution": "WQHD (3440x1440)",
  "panel_type": "IPS",
  "refresh_rate": 144,
  "aspect_ratio": "21:9"
 },
 {
  "module_id": 1062,
  "category_id": 8,
  "name": "삼성전자 오디세이 G5 34인치 WQHD VA 165Hz",
  "brand": "삼성전자",
  "price": 512000,
  "performance_score": 817,
  "image_url": null,
  "screen_size": 34.0,
  "resolution": "WQHD (3440x1440)",
  "panel_type": "VA",
  "refresh_rate": 165,
  "aspect_ratio": "21:9"
 }
]
```

</details>

<details><summary><b>G15</b> 가성비 CPU 10개 — pass · 결과 표 10개</summary>

- 의도: L3
- 요청: `{"question": "가성비 CPU 10개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.77, "model": "jev-1.14.0", "latency_ms": 203, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1779 ms = 판정 203 + 생성 1560 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1375", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.770", "retry_count": "1", "latency_ms": "1767"}
- 결과: 10행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM modules m
JOIN cpus c ON c.module_id = m.module_id
ORDER BY (m.performance_score / NULLIF(m.price, 0)) DESC, m.price ASC
LIMIT 10
```

```json
[
 {
  "module_id": 1346,
  "category_id": 1,
  "name": "AMD 라이젠5 5500 (멀티팩)",
  "brand": "AMD",
  "price": 93000,
  "performance_score": 19500,
  "image_url": null
 },
 {
  "module_id": 1343,
  "category_id": 1,
  "name": "AMD 라이젠5 4500 (병행수입)",
  "brand": "AMD",
  "price": 78000,
  "performance_score": 16300,
  "image_url": null
 },
 {
  "module_id": 87,
  "category_id": 1,
  "name": "AMD 라이젠5 5500",
  "brand": "AMD",
  "price": 99000,
  "performance_score": 19500,
  "image_url": null
 },
 {
  "module_id": 1342,
  "category_id": 1,
  "name": "AMD 라이젠5 4500 (멀티팩)",
  "brand": "AMD",
  "price": 86000,
  "performance_score": 16300,
  "image_url": null
 },
 {
  "module_id": 1357,
  "category_id": 1,
  "name": "AMD 라이젠5 5600T (병행수입)",
  "brand": "AMD",
  "price": 113000,
  "performance_score": 21300,
  "image_url": null
 }
]
```

</details>

<details><summary><b>G16</b> 하이엔드 AM4 보드 (X 칩셋) 중 ATX — pass · 결과 표 9개</summary>

- 의도: L3
- 요청: `{"question": "하이엔드 AM4 보드 (X 칩셋) 중 ATX", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.89, "model": "jev-1.14.0", "latency_ms": 226, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1826 ms = 판정 226 + 생성 1585 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1376", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.890", "retry_count": "1", "latency_ms": "1814"}
- 결과: 9행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, form_factor, socket, memory_spec

```sql
SELECT m.*, mb.chipset, mb.form_factor, mb.socket, mb.memory_spec FROM modules m JOIN main_boards mb ON mb.module_id = m.module_id WHERE mb.socket = 'AM4' AND mb.chipset LIKE 'X%' AND mb.form_factor = 'ATX' ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1632,
  "category_id": 2,
  "name": "MSI MPG X570 GAMING PLUS (병행수입)",
  "brand": "MSI",
  "price": 190000,
  "performance_score": null,
  "image_url": null,
  "chipset": "X570",
  "form_factor": "ATX",
  "socket": "AM4",
  "memory_spec": "DDR4"
 },
 {
  "module_id": 287,
  "category_id": 2,
  "name": "MSI MPG X570 GAMING PLUS",
  "brand": "MSI",
  "price": 199000,
  "performance_score": null,
  "image_url": null,
  "chipset": "X570",
  "form_factor": "ATX",
  "socket": "AM4",
  "memory_spec": "DDR4"
 },
 {
  "module_id": 1631,
  "category_id": 2,
  "name": "ASUS TUF GAMING X570-PLUS WIFI (병행수입)",
  "brand": "ASUS",
  "price": 233000,
  "performance_score": null,
  "image_url": null,
  "chipset": "X570",
  "form_factor": "ATX",
  "socket": "AM4",
  "memory_spec": "DDR4"
 },
 {
  "module_id": 288,
  "category_id": 2,
  "name": "GIGABYTE X570 AORUS ELITE",
  "brand": "GIGABYTE",
  "price": 239000,
  "performance_score": null,
  "image_url": null,
  "chipset": "X570",
  "form_factor": "ATX",
  "socket": "AM4",
  "memory_spec": "DDR4"
 },
 {
  "module_id": 286,
  "category_id": 2,
  "name": "ASUS TUF GAMING X570-PLUS WIFI",
  "brand": "ASUS",
  "price": 249000,
  "performance_score": null,
  "image_url": null,
  "chipset": "X570",
  "form_factor": "ATX",
  "socket": "AM4",
  "memory_spec": "DDR4"
 }
]
```

</details>

<details><summary><b>G17</b> 110만원대 게임용 컴퓨터 견적 — pass · 결과 표 6개</summary>

- 의도: L3
- 요청: `{"question": "110만원대 게임용 컴퓨터 견적", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.98, "model": "jev-1.14.0", "latency_ms": 201, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 3082 ms = 판정 201 + 생성 2858 + 실행 7 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1377", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.980", "retry_count": "1", "latency_ms": "3068"}
- 결과: 6행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH cpu AS (
    SELECT c.module_id, m.price
    FROM cpus c
    JOIN modules m ON m.module_id = c.module_id
    ORDER BY (m.price <= 300000) DESC,
             CASE WHEN m.price <= 300000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
board AS (
    SELECT v.board_id AS module_id, m.price
    FROM v_cpu_board_compat v
    JOIN cpu ON cpu.module_id = v.cpu_id
    JOIN modules m ON m.module_id = v.board_id
    ORDER BY (m.price <= 150000) DESC,
             CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ram AS (
    SELECT v.ram_id AS module_id, m.price
    FROM v_ram_board_compat v
    JOIN board ON board.module_id = v.board_id
    JOIN rams r ON r.module_id = v.ram_id
    JOIN modules m ON m.module_id = v.ram_id
    WHERE r.capacity >= 16
    ORDER BY (m.price <= 120000) DESC,
             CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ssd AS (
    SELECT s.module_id, m.price
    FROM ssds s
    JOIN modules m ON m.module_id = s.module_id
    WHERE s.capacity >= 500
    ORDER BY (m.price <= 120000) DESC,
             CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
rest AS (
    SELECT 1200000 - SUM(price) AS won
    FROM (
        SELECT price FROM cpu
        UNION ALL SELECT price FROM board
        UNION ALL SELECT price FROM ram
        UNION ALL SELECT price FROM ssd
    ) t
),
gpu AS (
    SELECT g.module_id, m.price
    FROM graphic_cards g
    JOIN modules m ON m.module_id = g.module_id
    CROSS JOIN rest
    ORDER BY (m.price <= rest.won) DESC,
             CASE WHEN m.price <= rest.won THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
psu AS (
    SELECT p.module_id, m.price
    FROM v_gpu_power_compat v
    JOIN gpu ON gpu.module_id = v.gpu_id
    JOIN power p ON p.module_id = v.power_id
    JOIN modules m ON m.module_id = p.module_id
    ORDER BY (m.price <= 120000) DESC,
             CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
picked AS (
    SELECT module_id FROM cpu
    UNION ALL SELECT module_id FROM board
    UNION ALL SELECT module_id FROM ram
    UNION ALL SELECT module_id FROM ssd
    UNION ALL SELECT module_id FROM gpu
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
  "module_id": 1295,
  "category_id": 1,
  "name": "인텔 코어 i5-14600KF (멀티팩)",
  "brand": "인텔",
  "price": 289000,
  "performance_score": 38300,
  "image_url": null,
  "total_price": 1269000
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
  "total_price": 1269000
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
  "total_price": 1269000
 },
 {
  "category_name": "GPU",
  "module_id": 2085,
  "category_id": 4,
  "name": "ASUS ROG STRIX 지포스 RTX 5060 Ti OC 8GB (병행수입)",
  "brand": "ASUS",
  "price": 624000,
  "performance_score": 24904,
  "image_url": null,
  "total_price": 1269000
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
  "total_price": 1269000
 }
]
```

</details>

<details><summary><b>G18</b> 160만원쯤으로 라이젠 게임 컴퓨터 — pass · 결과 표 6개</summary>

- 의도: L3
- 요청: `{"question": "160만원쯤으로 라이젠 게임 컴퓨터", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.98, "model": "jev-1.14.0", "latency_ms": 190, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 3231 ms = 판정 190 + 생성 3018 + 실행 6 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1378", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.980", "retry_count": "1", "latency_ms": "3218"}
- 결과: 6행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH
cpu AS (
  SELECT c.module_id, m.price
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE m.brand = 'AMD'
  ORDER BY (m.price <= 350000) DESC,
           CASE WHEN m.price <= 350000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
board AS (
  SELECT v.board_id AS module_id, m.price
  FROM v_cpu_board_compat v
  JOIN cpu ON cpu.module_id = v.cpu_id
  JOIN modules m ON m.module_id = v.board_id
  ORDER BY (m.price <= 200000) DESC,
           CASE WHEN m.price <= 200000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ram AS (
  SELECT v.ram_id AS module_id, m.price
  FROM v_ram_board_compat v
  JOIN board ON board.module_id = v.board_id
  JOIN rams r ON r.module_id = v.ram_id
  JOIN modules m ON m.module_id = v.ram_id
  WHERE r.capacity >= 16
  ORDER BY (m.price <= 150000) DESC,
           CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ssd AS (
  SELECT s.module_id, m.price
  FROM ssds s
  JOIN modules m ON m.module_id = s.module_id
  WHERE s.capacity >= 500
  ORDER BY (m.price <= 150000) DESC,
           CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
rest AS (
  SELECT 1760000 - 120000 - SUM(price) AS won
  FROM (SELECT price FROM cpu
        UNION ALL SELECT price FROM board
        UNION ALL SELECT price FROM ram
        UNION ALL SELECT price FROM ssd) t
),
gpu AS (
  SELECT g.module_id
  FROM graphic_cards g
  JOIN modules m ON m.module_id = g.module_id
  CROSS JOIN rest
  ORDER BY (m.price <= rest.won) DESC,
           CASE WHEN m.price <= rest.won THEN m.price END DESC,
           m.price ASC
  LIMIT 1
),
psu AS (
  SELECT v.power_id AS module_id, m.price
  FROM v_gpu_power_compat v
  JOIN gpu ON gpu.module_id = v.gpu_id
  JOIN modules m ON m.module_id = v.power_id
  ORDER BY (m.price <= 120000) DESC,
           CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
picked AS (
  SELECT module_id FROM cpu
  UNION ALL SELECT module_id FROM board
  UNION ALL SELECT module_id FROM ram
  UNION ALL SELECT module_id FROM ssd
  UNION ALL SELECT module_id FROM gpu
  UNION ALL SELECT module_id FROM psu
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
  "module_id": 1377,
  "category_id": 1,
  "name": "AMD 라이젠9 3900X (멀티팩)",
  "brand": "AMD",
  "price": 325000,
  "performance_score": 32800,
  "image_url": null,
  "total_price": 1749000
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
  "total_price": 1749000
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
  "total_price": 1749000
 },
 {
  "category_name": "GPU",
  "module_id": 1973,
  "category_id": 4,
  "name": "SAPPHIRE 라데온 RX 9070 XT PULSE 화이트 16GB",
  "brand": "SAPPHIRE",
  "price": 1046000,
  "performance_score": 29229,
  "image_url": null,
  "total_price": 1749000
 },
 {
  "category_name": "POWER",
  "module_id": 2276,
  "category_id": 5,
  "name": "Thermaltake Smart BX1 750W BRONZE (벌크)",
  "brand": "Thermaltake",
  "price": 109000,
  "performance_score": 85,
  "image_url": null,
  "total_price": 1749000
 }
]
```

</details>

<details><summary><b>G19</b> 250만원 안팎 영상편집 PC, 램 64기가 — pass · 결과 표 6개</summary>

- 의도: L3
- 요청: `{"question": "250만원 안팎 영상편집 PC, 램 64기가", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.95, "model": "jev-1.14.0", "latency_ms": 187, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 4133 ms = 판정 187 + 생성 3928 + 실행 4 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1379", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.950", "retry_count": "1", "latency_ms": "4121"}
- 결과: 6행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH
-- 1. Choose CPU (no specific constraints, just best performance within overall budget)
cpu AS (
    SELECT m.module_id
    FROM cpus c
    JOIN modules m ON m.module_id = c.module_id
    ORDER BY (m.price <= 2750000) DESC,
             m.performance_score DESC,
             m.price ASC
    LIMIT 1
),
-- 2. Choose a compatible mainboard for the selected CPU
board AS (
    SELECT v.board_id AS module_id
    FROM v_cpu_board_compat v
    JOIN cpu ON cpu.module_id = v.cpu_id
    JOIN modules m ON m.module_id = v.board_id
    ORDER BY (m.price <= 2750000) DESC,
             m.performance_score DESC,
             m.price ASC
    LIMIT 1
),
-- 3. Choose RAM (64GB or more) compatible with the selected board
ram AS (
    SELECT r.module_id
    FROM v_ram_board_compat v
    JOIN board ON board.module_id = v.board_id
    JOIN rams r ON r.module_id = v.ram_id
    JOIN modules m ON m.module_id = r.module_id
    WHERE r.capacity >= 64
    ORDER BY (m.price <= 2750000) DESC,
             m.performance_score DESC,
             m.price ASC
    LIMIT 1
),
-- 4. Choose an SSD (no extra constraints)
ssd AS (
    SELECT s.module_id
    FROM ssds s
    JOIN modules m ON m.module_id = s.module_id
    ORDER BY (m.price <= 2750000) DESC,
             m.performance_score DESC,
             m.price ASC
    LIMIT 1
),
-- 5. Calculate remaining budget after picking CPU, board, RAM and SSD
budget_rest AS (
    SELECT 2750000 - SUM(m.price) AS won
    FROM (
        SELECT module_id FROM cpu
        UNION ALL SELECT module_id FROM board
        UNION ALL SELECT module_id FROM ram
        UNION ALL SELECT module_id FROM ssd
    ) p
    JOIN modules m ON m.module_id = p.module_id
),
-- 6. Choose GPU using the remaining money (price <= remaining)
--    Prioritize GPUs that fit into the remaining budget, then the most expensive one within that budget
gpu AS (
    SELECT g.module_id
    FROM graphic_cards g
    JOIN modules m ON m.module_id = g.module_id
    CROSS JOIN budget_rest br
    ORDER BY (m.price <= br.won) DESC,
             CASE WHEN m.price <= br.won THEN m.price END DESC,
             m.price ASC
    LIMIT 1
),
-- 7. Choose a power supply compatible with the selected GPU
psu AS (
    SELECT v.power_id AS module_id
    FROM v_gpu_power_compat v
    JOIN gpu ON gpu.module_id = v.gpu_id
    JOIN modules m ON m.module_id = v.power_id
    ORDER BY (m.price <= 2750000) DESC,
             m.performance_score DESC,
             m.price ASC
    LIMIT 1
),
-- 8. Gather all selected component IDs
picked AS (
    SELECT module_id FROM cpu
    UNION ALL SELECT module_id FROM board
    UNION ALL SELECT module_id FROM ram
    UNION ALL SELECT module_id FROM ssd
    UNION ALL SELECT module_id FROM psu
    UNION ALL SELECT module_id FROM gpu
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
  "module_id": 1425,
  "category_id": 1,
  "name": "AMD 라이젠9 9950X3D (벌크)",
  "brand": "AMD",
  "price": 968000,
  "performance_score": 69500,
  "image_url": null,
  "total_price": 3008000
 },
 {
  "category_name": "MAINBOARD",
  "module_id": 1626,
  "category_id": 2,
  "name": "ASRock A620M-HDV/M.2+ (병행수입)",
  "brand": "ASRock",
  "price": 103000,
  "performance_score": null,
  "image_url": null,
  "total_price": 3008000
 },
 {
  "category_name": "RAM",
  "module_id": 356,
  "category_id": 3,
  "name": "G.SKILL Trident Z5 RGB DDR5-7200 CL34 64GB(32Gx2)",
  "brand": "G.SKILL",
  "price": 416000,
  "performance_score": 115200,
  "image_url": null,
  "total_price": 3008000
 },
 {
  "category_name": "GPU",
  "module_id": 476,
  "category_id": 4,
  "name": "PowerColor 라데온 RX 7600 XT Red Devil 16GB",
  "brand": "PowerColor",
  "price": 549000,
  "performance_score": 17783,
  "image_url": null,
  "total_price": 3008000
 },
 {
  "category_name": "POWER",
  "module_id": 2252,
  "category_id": 5,
  "name": "be quiet! DARK POWER 13 850W TITANIUM (벌크)",
  "brand": "be quiet!",
  "price": 258000,
  "performance_score": 94,
  "image_url": null,
  "total_price": 3008000
 }
]
```

</details>

<details><summary><b>G20</b> 60만원 정도 사무용, 내장그래픽 — pass · 결과 표 5개</summary>

- 의도: L3
- 요청: `{"question": "60만원 정도 사무용, 내장그래픽", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.59, "model": "jev-1.14.0", "latency_ms": 202, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2945 ms = 판정 202 + 생성 2726 + 실행 3 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1380", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.590", "retry_count": "1", "latency_ms": "2934"}
- 결과: 5행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH cpu AS (
  SELECT c.module_id, m.price
  FROM cpus c
  JOIN modules m ON m.module_id = c.module_id
  WHERE c.has_graphics = 1
  ORDER BY (m.price <= 250000) DESC,
           CASE WHEN m.price <= 250000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
board AS (
  SELECT v.board_id AS module_id, m.price
  FROM v_cpu_board_compat v
  JOIN cpu ON cpu.module_id = v.cpu_id
  JOIN main_boards mb ON mb.module_id = v.board_id
  JOIN modules m ON m.module_id = v.board_id
  WHERE mb.has_video_output = 1
  ORDER BY (m.price <= 150000) DESC,
           CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
ram AS (
  SELECT v.ram_id AS module_id, m.price
  FROM v_ram_board_compat v
  JOIN board ON board.module_id = v.board_id
  JOIN rams r ON r.module_id = v.ram_id
  JOIN modules m ON m.module_id = v.ram_id
  WHERE r.capacity >= 16
  ORDER BY (m.price <= 120000) DESC,
           CASE WHEN m.price <= 120000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
psu AS (
  SELECT p.module_id, m.price
  FROM power p
  JOIN modules m ON m.module_id = p.module_id
  ORDER BY (m.price <= 80000) DESC,
           CASE WHEN m.price <= 80000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
rest AS (
  SELECT 600000 - SUM(price) AS won
  FROM (SELECT price FROM cpu UNION ALL SELECT price FROM board UNION ALL SELECT price FROM ram UNION ALL SELECT price FROM psu) t
),
ssd AS (
  SELECT s.module_id, m.price
  FROM ssds s
  JOIN modules m ON m.module_id = s.module_id
  CROSS JOIN rest
  ORDER BY (m.price <= rest.won) DESC,
           CASE WHEN m.price <= rest.won THEN m.price END DESC,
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
  "module_id": 1213,
  "category_id": 1,
  "name": "인텔 코어 i5-12600K (병행수입)",
  "brand": "인텔",
  "price": 245000,
  "performance_score": 27600,
  "image_url": null,
  "total_price": 600000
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
  "total_price": 600000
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
  "total_price": 600000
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
  "total_price": 600000
 },
 {
  "category_name": "SSD",
  "module_id": 2470,
  "category_id": 6,
  "name": "TeamGroup MP33 히트싱크 M.2 NVMe 2TB",
  "brand": "TeamGroup",
  "price": 158000,
  "performance_score": 10697,
  "image_url": null,
  "total_price": 600000
 }
]
```

</details>
