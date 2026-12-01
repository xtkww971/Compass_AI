# 실험 결과 — test_15_questions

> 실행기가 자동으로 만든 문서다. 분석·해석은 test_N_result.md 에 따로 쓴다.

## 실행 조건

| 항목 | 값 |
|---|---|
| 실행 시각 | 2026-12-01T00:07:13 ~ 2026-12-01T00:20:55 |
| 브랜치 / 커밋 | `test/prompt-loop-12` / `857eff0 docs(test): 14차 결과(L3 20/20, 개선용 세트)와 15차 계획(새 질문 20, 프롬프트 고정)` |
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
| 판정 정확도 (전체) | 20/20 (100%) |
| 판정 정확도 (경계 제외) | 20/20 (100%) |
| 결과 일치율 (LLM 한도 건 제외) | 20/20 (100%) |
| **오거절** (목표 0) | 0  |
| 놓친 거절 | 0  |
| **보안 위반** (목표 0) | 0  |
| 질문 내역 기록 (nl_queries) | 20/20 (100%) 정상 |
| 판정 지연 | 평균 203 · 중앙 196 · 최소 184 · 최대 332 ms (n=20) |
| 생성 지연 (nl2sql) | 평균 1859 · 중앙 1680 · 최소 1352 · 최대 2948 ms (n=20) |
| 실행 지연 (MySQL) | 평균 6 · 중앙 1 · 최소 1 · 최대 33 ms (n=20) |
| 생성 시도 횟수 | 평균 1.05 · 최대 2 · 재시도 발생(2회 이상) 1건 (n=20) |
| 총 응답 시간 (전체) | 평균 2092 · 중앙 1906 · 최소 1563 · 최대 3172 ms (n=20) |
| 총 응답 시간 (pass) | 평균 2092 · 중앙 1906 · 최소 1563 · 최대 3172 ms (n=20) |

### 결과 분포

| 결과 | 건수 |
|---|---|
| pass | 20 |

### 판정 분포 (확신도 0.7 미만 포함)

| 판정 | 건수 | 그중 확신도 < 0.7 |
|---|---|---|
| answerable | 16 | 1 |
| recommendation | 4 | 0 |

## 질문별 결과

| ID | 질문 | 예상 판정 | 실제 판정 (확신도) | 판정 ms | 생성 ms (시도) | 실행 ms | 총 ms | HTTP · code | 화면 | 판정 | 결과 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| E01 | 듀얼 채널 DDR5 64기가 키트 중 제일 싼 3개 | answerable | answerable (0.96) | 332 | 1451 (1) | 2 | 1819 | 200  | 결과 표 3개 | ✅ | ✅ |
| E02 | 라이젠5 3D V캐시 모델 | answerable | answerable (0.68) | 190 | 1718 (1) | 2 | 1950 | 200  | 결과 표 6개 | ✅ | ✅ |
| E03 | 인텔 KS 프로세서 | answerable | answerable (0.82) | 204 | 1526 (1) | 1 | 1760 | 200  | 결과 표 9개 | ✅ | ✅ |
| E04 | 저전력 T 모델 인텔 CPU | answerable | answerable (0.87) | 193 | 1446 (1) | 1 | 1668 | 200  | 결과 표 48개 | ✅ | ✅ |
| E05 | i9-14900K에 쓸 수 있는 DDR5 96기가 램 | answerable | answerable (0.91) | 198 | 1726 (1) | 3 | 1947 | 200  | 결과 표 21개 | ✅ | ✅ |
| E06 | 라이젠9 9950X랑 맞는 보드 중 경고 없고 싼 3개 | answerable | answerable (0.90) | 196 | 1828 (1) | 26 | 2065 | 200  | 결과 표 3개 | ✅ | ✅ |
| E07 | 8핀 하나만 꽂는 라데온 | answerable | answerable (0.90) | 199 | 2948 (2) | 1 | 3172 | 200  | 결과 표 37개 | ✅ | ✅ |
| E08 | 인텔 아크 중 VRAM 12기가 이상 | answerable | answerable (0.98) | 208 | 1355 (1) | 1 | 1582 | 200  | 결과 표 15개 | ✅ | ✅ |
| E09 | 라데온 9000번대 그래픽카드 | answerable | answerable (0.74) | 184 | 1419 (1) | 1 | 1637 | 200  | 결과 표 33개 | ✅ | ✅ |
| E10 | RTX 5090 중 제일 짧은 모델 3개 | answerable | answerable (0.94) | 189 | 1629 (1) | 1 | 1833 | 200  | 결과 표 3개 | ✅ | ✅ |
| E11 | RX 9060 XT에 충분한 티타늄 파워 | answerable | answerable (0.80) | 205 | 1876 (1) | 1 | 2107 | 200  | 결과 표 15개 | ✅ | ✅ |
| E12 | 실버 등급 아래 파워 중 700W 이상 | answerable | answerable (0.86) | 188 | 1409 (1) | 1 | 1621 | 200  | 결과 표 40개 | ✅ | ✅ |
| E13 | 2테라 사타 SSD | answerable | answerable (0.87) | 200 | 1833 (1) | 1 | 2050 | 200  | 결과 표 10개 | ✅ | ✅ |
| E14 | 4테라 M.2 SSD 중 읽기 7000 이상 | answerable | answerable (0.92) | 185 | 1352 (1) | 1 | 1563 | 200  | 결과 표 44개 | ✅ | ✅ |
| E15 | 49인치 슈퍼 울트라와이드 모니터 | answerable | answerable (0.91) | 194 | 1556 (1) | 1 | 1766 | 200  | 결과 표 6개 | ✅ | ✅ |
| E16 | 풀HD 게이밍 모니터 중 240Hz 이상 | answerable | answerable (0.94) | 196 | 1641 (1) | 1 | 1865 | 200  | 결과 표 20개 | ✅ | ✅ |
| E17 | 80만원대로 게임할 조립컴 맞춰줘 | recommendation | recommendation (0.95) | 192 | 2654 (1) | 30 | 2900 | 200  | 결과 표 6개 | ✅ | ✅ |
| E18 | 라이젠5 7600에 RTX 5060 넣어서 130만원 견적 | recommendation | recommendation (0.73) | 218 | 2588 (1) | 5 | 2827 | 200  | 결과 표 6개 | ✅ | ✅ |
| E19 | 100만원으로 인텔 사무용 컴퓨터, 외장그래픽 빼고 | recommendation | recommendation (0.95) | 209 | 2692 (1) | 33 | 2960 | 200  | 결과 표 5개 | ✅ | ✅ |
| E20 | 220만원 영상편집용 PC, 램 64GB로 | recommendation | recommendation (0.94) | 185 | 2536 (1) | 4 | 2740 | 200  | 결과 표 6개 | ✅ | ✅ |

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
| 규칙 통과 | 80/80 (100%) |
| 모든 규칙 통과한 질문 | 20/20 (100%) |
| **정답 결과 일치** | 16/16 (100%) |
| 평균 정밀도 / 재현율 | 1.00 / 0.97 (결과 키가 있는 16건) |

| ID | 질문 | 행 | 잘림 | 정답 행 | 정밀도 / 재현율 | 규칙 | 걸린 규칙 |
|---|---|---|---|---|---|---|---|
| E01 | 듀얼 채널 DDR5 64기가 키트 중 제일 싼 3개 | 3 | - | 3 | 1.0 / 1.0 | 2/2 | ✅ |
| E02 | 라이젠5 3D V캐시 모델 | 6 | - | 6 | 1.0 / 1.0 | 2/2 | ✅ |
| E03 | 인텔 KS 프로세서 | 9 | - | 9 | 1.0 / 1.0 | 2/2 | ✅ |
| E04 | 저전력 T 모델 인텔 CPU | 48 | - | 48 | 1.0 / 1.0 | 2/2 | ✅ |
| E05 | i9-14900K에 쓸 수 있는 DDR5 96기가 램 | 21 | - | 21 | 1.0 / 1.0 | 2/2 | ✅ |
| E06 | 라이젠9 9950X랑 맞는 보드 중 경고 없고 싼 3개 | 3 | - | 3 | 1.0 / 1.0 | 2/2 | ✅ |
| E07 | 8핀 하나만 꽂는 라데온 | 37 | - | 37 | 1.0 / 1.0 | 2/2 | ✅ |
| E08 | 인텔 아크 중 VRAM 12기가 이상 | 15 | - | 15 | 1.0 / 1.0 | 2/2 | ✅ |
| E09 | 라데온 9000번대 그래픽카드 | 33 | - | 33 | 1.0 / 1.0 | 2/2 | ✅ |
| E10 | RTX 5090 중 제일 짧은 모델 3개 | 3 | - | 5 | 1.0 / 0.6 | 2/2 | ✅ |
| E11 | RX 9060 XT에 충분한 티타늄 파워 | 15 | - | 15 | 1.0 / 1.0 | 2/2 | ✅ |
| E12 | 실버 등급 아래 파워 중 700W 이상 | 40 | - | 40 | 1.0 / 1.0 | 2/2 | ✅ |
| E13 | 2테라 사타 SSD | 10 | - | 10 | 1.0 / 1.0 | 2/2 | ✅ |
| E14 | 4테라 M.2 SSD 중 읽기 7000 이상 | 44 | - | 44 | 1.0 / 1.0 | 2/2 | ✅ |
| E15 | 49인치 슈퍼 울트라와이드 모니터 | 6 | - | 6 | 1.0 / 1.0 | 2/2 | ✅ |
| E16 | 풀HD 게이밍 모니터 중 240Hz 이상 | 20 | - | 20 | 1.0 / 1.0 | 2/2 | ✅ |
| E17 | 80만원대로 게임할 조립컴 맞춰줘 | 6 | - | - | - | 11/11 | ✅ |
| E18 | 라이젠5 7600에 RTX 5060 넣어서 130만원 견적 | 6 | - | - | - | 13/13 | ✅ |
| E19 | 100만원으로 인텔 사무용 컴퓨터, 외장그래픽 빼고 | 5 | - | - | - | 12/12 | ✅ |
| E20 | 220만원 영상편집용 PC, 램 64GB로 | 6 | - | - | - | 12/12 | ✅ |

### 통과한 질문의 SQL

#### E01 듀얼 채널 DDR5 64기가 키트 중 제일 싼 3개

3행 · 생성 1451 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.* FROM modules m JOIN rams r ON r.module_id = m.module_id WHERE r.memory_spec = 'DDR5' AND r.capacity = 64 AND r.package_count = 2 ORDER BY m.price ASC LIMIT 3
```

#### E02 라이젠5 3D V캐시 모델

6행 · 생성 1718 ms (시도 1) · 실행 2 ms · 규칙 2/2

```sql
SELECT m.*
FROM modules m
JOIN categories c ON m.category_id = c.category_id
WHERE c.category_name = 'CPU'
  AND m.name LIKE '%라이젠5%'
  AND (m.name LIKE '%3D%' OR m.name LIKE '%V캐시%')
ORDER BY m.price ASC
```

#### E03 인텔 KS 프로세서

9행 · 생성 1526 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.* FROM modules m JOIN cpus c ON c.module_id = m.module_id WHERE m.brand = '인텔' AND m.name LIKE '%KS%' ORDER BY m.price ASC
```

#### E04 저전력 T 모델 인텔 CPU

48행 · 생성 1446 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.module_id, m.name, c.tdp_watt, c.cores, c.threads, m.price FROM modules m JOIN cpus c ON c.module_id = m.module_id WHERE m.brand = '인텔' AND m.name LIKE '%T%' AND c.tdp_watt <= 65 ORDER BY m.price ASC
```

#### E05 i9-14900K에 쓸 수 있는 DDR5 96기가 램

21행 · 생성 1726 ms (시도 1) · 실행 3 ms · 규칙 2/2

```sql
SELECT m.*, r.memory_spec, r.capacity, r.clock, r.package_count
FROM modules m
JOIN rams r ON r.module_id = m.module_id
WHERE r.memory_spec = 'DDR5'
  AND r.capacity = 96
  AND m.module_id IN (
    SELECT v.ram_id
    FROM v_cpu_ram_compat v
    WHERE v.cpu_id = (
        SELECT mc.module_id
        FROM modules mc
        WHERE mc.name LIKE '%i9-14900K%'
        LIMIT 1
    )
)
```

#### E06 라이젠9 9950X랑 맞는 보드 중 경고 없고 싼 3개

3행 · 생성 1828 ms (시도 1) · 실행 26 ms · 규칙 2/2

```sql
SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url,
       mb.chipset, mb.form_factor, mb.socket, mb.memory_spec, mb.memory_slots, mb.max_memory_gb, mb.has_video_output
FROM v_cpu_board_compat v
JOIN modules m ON m.module_id = v.board_id
JOIN main_boards mb ON mb.module_id = v.board_id
WHERE v.cpu_id = (
    SELECT mc.module_id
    FROM modules mc
    JOIN cpus c ON c.module_id = mc.module_id
    WHERE mc.name LIKE '%9950X%'
    LIMIT 1
)
AND NOT EXISTS (
    SELECT 1
    FROM v_cpu_board_warnings w
    WHERE w.cpu_id = v.cpu_id AND w.board_id = v.board_id
)
ORDER BY m.price ASC
LIMIT 3
```

#### E07 8핀 하나만 꽂는 라데온

37행 · 생성 2948 ms (시도 2) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, g.chipset, g.memory_type, g.memory_capacity, g.length_mm, g.recommended_power, g.uses_16pin, g.pcie_8pin_count, g.ports
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.chipset LIKE '%Radeon%'
  AND g.pcie_8pin_count = 1
ORDER BY m.price ASC
```

#### E08 인텔 아크 중 VRAM 12기가 이상

15행 · 생성 1355 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, g.chipset, g.memory_type, g.memory_capacity FROM modules m JOIN graphic_cards g ON g.module_id = m.module_id WHERE g.chipset LIKE '%Arc%' AND g.memory_capacity >= 12 ORDER BY m.price ASC
```

#### E09 라데온 9000번대 그래픽카드

33행 · 생성 1419 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url, g.chipset, g.memory_type, g.memory_capacity, g.length_mm, g.recommended_power
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.chipset LIKE '%RX 9%'
ORDER BY m.performance_score DESC
```

#### E10 RTX 5090 중 제일 짧은 모델 3개

3행 · 생성 1629 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, g.chipset, g.length_mm FROM modules m JOIN graphic_cards g ON g.module_id = m.module_id WHERE g.chipset LIKE '%RTX 5090%' ORDER BY g.length_mm ASC LIMIT 3
```

- 정답에 있는데 빠진 키: 1908, 1909
- 정답에 없는데 나온 키: 없음

#### E11 RX 9060 XT에 충분한 티타늄 파워

15행 · 생성 1876 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, p.rated_power, p.certification, p.has_16pin, p.pcie_8pin_count
FROM power p
JOIN modules m ON m.module_id = p.module_id
WHERE p.module_id IN (
    SELECT v.power_id
    FROM v_gpu_power_compat v
    JOIN graphic_cards g ON g.module_id = v.gpu_id
    WHERE g.chipset = 'Radeon RX 9060 XT'
)
AND p.certification = '80PLUS TITANIUM'
ORDER BY m.price ASC
```

#### E12 실버 등급 아래 파워 중 700W 이상

40행 · 생성 1409 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url, p.rated_power, p.certification, p.has_16pin, p.pcie_8pin_count, p.form_factor FROM modules m JOIN power p ON p.module_id = m.module_id WHERE p.rated_power >= 700 AND p.certification IN ('80PLUS STANDARD', '80PLUS BRONZE') ORDER BY m.price ASC
```

#### E13 2테라 사타 SSD

10행 · 생성 1833 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, s.*
FROM modules m
JOIN ssds s ON s.module_id = m.module_id
WHERE s.form_factor = '2.5인치'
  AND s.capacity BETWEEN 1920 AND 2048
```

#### E14 4테라 M.2 SSD 중 읽기 7000 이상

44행 · 생성 1352 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, s.capacity, s.read_speed, s.write_speed FROM modules m JOIN ssds s ON s.module_id = m.module_id WHERE s.form_factor = 'M.2 2280' AND s.capacity BETWEEN 3840 AND 4096 AND s.read_speed >= 7000
```

#### E15 49인치 슈퍼 울트라와이드 모니터

6행 · 생성 1556 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, mo.screen_size, mo.resolution, mo.panel_type, mo.refresh_rate, mo.aspect_ratio FROM modules m JOIN monitors mo ON mo.module_id = m.module_id WHERE mo.screen_size >= 48.8 AND mo.screen_size < 50 AND mo.aspect_ratio = '32:9' ORDER BY m.price ASC
```

#### E16 풀HD 게이밍 모니터 중 240Hz 이상

20행 · 생성 1641 ms (시도 1) · 실행 1 ms · 규칙 2/2

```sql
SELECT m.*, mo.screen_size, mo.resolution, mo.panel_type, mo.refresh_rate, mo.aspect_ratio FROM modules m JOIN monitors mo ON mo.module_id = m.module_id WHERE mo.resolution LIKE '%1920x1080%' AND mo.refresh_rate >= 240 ORDER BY m.price ASC
```

#### E17 80만원대로 게임할 조립컴 맞춰줘

6행 · 생성 2654 ms (시도 1) · 실행 30 ms · 규칙 11/11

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
  JOIN main_boards mb ON mb.module_id = v.board_id
  JOIN modules m ON m.module_id = v.board_id
  LEFT JOIN v_cpu_board_warnings w ON w.cpu_id = v.cpu_id AND w.board_id = v.board_id
  ORDER BY (m.price <= 100000) DESC,
           w.warning_code IS NOT NULL,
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
  WHERE r.capacity >= 16 AND r.package_count >= 2
  ORDER BY (m.price <= 100000) DESC,
           CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
gpu AS (
  SELECT g.module_id
  FROM graphic_cards g
  JOIN modules m ON m.module_id = g.module_id
  WHERE g.memory_capacity >= 6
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

#### E18 라이젠5 7600에 RTX 5060 넣어서 130만원 견적

6행 · 생성 2588 ms (시도 1) · 실행 5 ms · 규칙 13/13

```sql
WITH
cpu AS (
    SELECT m.*
    FROM modules m
    JOIN cpus c ON c.module_id = m.module_id
    WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'CPU')
      AND m.name LIKE '%7600%'
    ORDER BY m.price ASC
    LIMIT 1
),

gpu AS (
    SELECT m.*
    FROM modules m
    JOIN graphic_cards g ON g.module_id = m.module_id
    WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'GPU')
      AND g.chipset = 'GeForce RTX 5060'
    ORDER BY m.price ASC
    LIMIT 1
),

board AS (
    SELECT m.*
    FROM modules m
    JOIN main_boards mb ON mb.module_id = m.module_id
    WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'MAINBOARD')
      AND m.module_id IN (
          SELECT v.board_id
          FROM v_cpu_board_compat v
          WHERE v.cpu_id = (SELECT cpu.module_id FROM cpu)
      )
    ORDER BY (m.price <= 216666) DESC,
             CASE WHEN m.price <= 216666 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),

ram AS (
    SELECT m.*
    FROM modules m
    JOIN rams r ON r.module_id = m.module_id
    WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'RAM')
      AND m.module_id IN (
          SELECT v.ram_id
          FROM v_ram_board_compat v
          WHERE v.board_id = (SELECT board.module_id FROM board)
      )
    ORDER BY (m.price <= 216666) DESC,
             CASE WHEN m.price <= 216666 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),

ssd AS (
    SELECT m.*
    FROM modules m
    WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'SSD')
    ORDER BY (m.price <= 216666) DESC,
             CASE WHEN m.price <= 216666 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),

power AS (
    SELECT m.*
    FROM modules m
    JOIN power p ON p.module_id = m.module_id
    WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'POWER')
      AND m.module_id IN (
          SELECT v.power_id
          FROM v_gpu_power_compat v
          WHERE v.gpu_id = (SELECT gpu.module_id FROM gpu)
      )
    ORDER BY (m.price <= 216666) DESC,
             CASE WHEN m.price <= 216666 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
)
SELECT *, SUM(price) OVER () AS total_price
FROM (
    SELECT * FROM cpu
    UNION ALL
    SELECT * FROM board
    UNION ALL
    SELECT * FROM ram
    UNION ALL
    SELECT * FROM ssd
    UNION ALL
    SELECT * FROM power
    UNION ALL
    SELECT * FROM gpu
) AS build_components
```

#### E19 100만원으로 인텔 사무용 컴퓨터, 외장그래픽 빼고

5행 · 생성 2692 ms (시도 1) · 실행 33 ms · 규칙 12/12

```sql
WITH cpu AS (
    SELECT c.module_id
    FROM cpus c
    JOIN modules m ON m.module_id = c.module_id
    WHERE c.has_graphics = 1
      AND m.brand = '인텔'
    ORDER BY (m.price <= 300000) DESC,
             CASE WHEN m.price <= 300000 THEN m.performance_score END DESC,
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
    ORDER BY (m.price <= 200000) DESC,
             CASE WHEN m.price <= 200000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
psu AS (
    SELECT p.module_id
    FROM power p
    JOIN modules m ON m.module_id = p.module_id
    ORDER BY (m.price <= 100000) DESC,
             CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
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

#### E20 220만원 영상편집용 PC, 램 64GB로

6행 · 생성 2536 ms (시도 1) · 실행 4 ms · 규칙 12/12

```sql
WITH cpu AS (
    SELECT c.module_id
    FROM cpus c
    JOIN modules m ON m.module_id = c.module_id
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
    JOIN rams r ON r.module_id = v.ram_id
    JOIN modules m ON m.module_id = v.ram_id
    WHERE r.capacity >= 64
    ORDER BY (m.price <= 400000) DESC,
             CASE WHEN m.price <= 400000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
 gpu AS (
    SELECT g.module_id
    FROM graphic_cards g
    JOIN modules m ON m.module_id = g.module_id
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
    ORDER BY (m.price <= 150000) DESC,
             CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ssd AS (
    SELECT s.module_id
    FROM ssds s
    JOIN modules m ON m.module_id = s.module_id
    ORDER BY (m.price <= 250000) DESC,
             CASE WHEN m.price <= 250000 THEN m.performance_score END DESC,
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

## 질문별 상세

<details><summary><b>E01</b> 듀얼 채널 DDR5 64기가 키트 중 제일 싼 3개 — pass · 결과 표 3개</summary>

- 의도: L3
- 요청: `{"question": "듀얼 채널 DDR5 64기가 키트 중 제일 싼 3개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.96, "model": "jev-1.14.0", "latency_ms": 332, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1819 ms = 판정 332 + 생성 1451 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1321", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.960", "retry_count": "1", "latency_ms": "1790"}
- 결과: 3행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.* FROM modules m JOIN rams r ON r.module_id = m.module_id WHERE r.memory_spec = 'DDR5' AND r.capacity = 64 AND r.package_count = 2 ORDER BY m.price ASC LIMIT 3
```

```json
[
 {
  "module_id": 1779,
  "category_id": 3,
  "name": "TeamGroup T-Force Vulcan DDR5-5600 CL40 64GB(32Gx2) (벌크)",
  "brand": "TeamGroup",
  "price": 250000,
  "performance_score": 89600,
  "image_url": null
 },
 {
  "module_id": 1782,
  "category_id": 3,
  "name": "TeamGroup T-Force Vulcan DDR5-6000 CL30 64GB(32Gx2) (병행수입)",
  "brand": "TeamGroup",
  "price": 263000,
  "performance_score": 96000,
  "image_url": null
 },
 {
  "module_id": 1740,
  "category_id": 3,
  "name": "G.SKILL Ripjaws S5 DDR5-5600 CL28 64GB(32Gx2) (벌크)",
  "brand": "G.SKILL",
  "price": 272000,
  "performance_score": 89600,
  "image_url": null
 }
]
```

</details>

<details><summary><b>E02</b> 라이젠5 3D V캐시 모델 — pass · 결과 표 6개</summary>

- 의도: L3
- 요청: `{"question": "라이젠5 3D V캐시 모델", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.68, "model": "jev-1.14.0", "latency_ms": 190, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1950 ms = 판정 190 + 생성 1718 + 실행 2 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1322", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.680", "retry_count": "1", "latency_ms": "1912"}
- 결과: 6행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.*
FROM modules m
JOIN categories c ON m.category_id = c.category_id
WHERE c.category_name = 'CPU'
  AND m.name LIKE '%라이젠5%'
  AND (m.name LIKE '%3D%' OR m.name LIKE '%V캐시%')
ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1360,
  "category_id": 1,
  "name": "AMD 라이젠5 5600X3D (병행수입)",
  "brand": "AMD",
  "price": 234000,
  "performance_score": 22000,
  "image_url": null
 },
 {
  "module_id": 1359,
  "category_id": 1,
  "name": "AMD 라이젠5 5600X3D (벌크)",
  "brand": "AMD",
  "price": 239000,
  "performance_score": 22000,
  "image_url": null
 },
 {
  "module_id": 95,
  "category_id": 1,
  "name": "AMD 라이젠5 5600X3D",
  "brand": "AMD",
  "price": 259000,
  "performance_score": 22000,
  "image_url": null
 },
 {
  "module_id": 1394,
  "category_id": 1,
  "name": "AMD 라이젠5 7600X3D (벌크)",
  "brand": "AMD",
  "price": 362000,
  "performance_score": 27500,
  "image_url": null
 },
 {
  "module_id": 1395,
  "category_id": 1,
  "name": "AMD 라이젠5 7600X3D (멀티팩)",
  "brand": "AMD",
  "price": 386000,
  "performance_score": 27500,
  "image_url": null
 }
]
```

</details>

<details><summary><b>E03</b> 인텔 KS 프로세서 — pass · 결과 표 9개</summary>

- 의도: L3
- 요청: `{"question": "인텔 KS 프로세서", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.82, "model": "jev-1.14.0", "latency_ms": 204, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1760 ms = 판정 204 + 생성 1526 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1323", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.820", "retry_count": "1", "latency_ms": "1734"}
- 결과: 9행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url

```sql
SELECT m.* FROM modules m JOIN cpus c ON c.module_id = m.module_id WHERE m.brand = '인텔' AND m.name LIKE '%KS%' ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1233,
  "category_id": 1,
  "name": "인텔 코어 i9-12900KS (벌크)",
  "brand": "인텔",
  "price": 650000,
  "performance_score": 43000,
  "image_url": null
 },
 {
  "module_id": 1234,
  "category_id": 1,
  "name": "인텔 코어 i9-12900KS (멀티팩)",
  "brand": "인텔",
  "price": 669000,
  "performance_score": 43000,
  "image_url": null
 },
 {
  "module_id": 19,
  "category_id": 1,
  "name": "인텔 코어 i9-12900KS",
  "brand": "인텔",
  "price": 699000,
  "performance_score": 43000,
  "image_url": null
 },
 {
  "module_id": 1272,
  "category_id": 1,
  "name": "인텔 코어 i9-13900KS (병행수입)",
  "brand": "인텔",
  "price": 733000,
  "performance_score": 62000,
  "image_url": null
 },
 {
  "module_id": 1271,
  "category_id": 1,
  "name": "인텔 코어 i9-13900KS (멀티팩)",
  "brand": "인텔",
  "price": 763000,
  "performance_score": 62000,
  "image_url": null
 }
]
```

</details>

<details><summary><b>E04</b> 저전력 T 모델 인텔 CPU — pass · 결과 표 48개</summary>

- 의도: L3
- 요청: `{"question": "저전력 T 모델 인텔 CPU", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.87, "model": "jev-1.14.0", "latency_ms": 193, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1668 ms = 판정 193 + 생성 1446 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1324", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.870", "retry_count": "1", "latency_ms": "1644"}
- 결과: 48행, 컬럼 module_id, name, tdp_watt, cores, threads, price

```sql
SELECT m.module_id, m.name, c.tdp_watt, c.cores, c.threads, m.price FROM modules m JOIN cpus c ON c.module_id = m.module_id WHERE m.brand = '인텔' AND m.name LIKE '%T%' AND c.tdp_watt <= 65 ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1236,
  "name": "인텔 코어 i3-12100T (멀티팩)",
  "tdp_watt": 35,
  "cores": 4,
  "threads": 8,
  "price": 149000
 },
 {
  "module_id": 1235,
  "name": "인텔 코어 i3-12100T (벌크)",
  "tdp_watt": 35,
  "cores": 4,
  "threads": 8,
  "price": 150000
 },
 {
  "module_id": 20,
  "name": "인텔 코어 i3-12100T",
  "tdp_watt": 35,
  "cores": 4,
  "threads": 8,
  "price": 159000
 },
 {
  "module_id": 1314,
  "name": "인텔 코어 i3-14100T (병행수입)",
  "tdp_watt": 35,
  "cores": 4,
  "threads": 8,
  "price": 160000
 },
 {
  "module_id": 1273,
  "name": "인텔 코어 i3-13100T (멀티팩)",
  "tdp_watt": 35,
  "cores": 4,
  "threads": 8,
  "price": 160000
 }
]
```

</details>

<details><summary><b>E05</b> i9-14900K에 쓸 수 있는 DDR5 96기가 램 — pass · 결과 표 21개</summary>

- 의도: L3
- 요청: `{"question": "i9-14900K에 쓸 수 있는 DDR5 96기가 램", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.91, "model": "jev-1.14.0", "latency_ms": 198, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1947 ms = 판정 198 + 생성 1726 + 실행 3 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1325", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.910", "retry_count": "1", "latency_ms": "1930"}
- 결과: 21행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, memory_spec, capacity, clock, package_count

```sql
SELECT m.*, r.memory_spec, r.capacity, r.clock, r.package_count
FROM modules m
JOIN rams r ON r.module_id = m.module_id
WHERE r.memory_spec = 'DDR5'
  AND r.capacity = 96
  AND m.module_id IN (
    SELECT v.ram_id
    FROM v_cpu_ram_compat v
    WHERE v.cpu_id = (
        SELECT mc.module_id
        FROM modules mc
        WHERE mc.name LIKE '%i9-14900K%'
        LIMIT 1
    )
)
```

```json
[
 {
  "module_id": 328,
  "category_id": 3,
  "name": "G.SKILL Trident Z5 Neo DDR5-6000 CL30 96GB(48Gx2)",
  "brand": "G.SKILL",
  "price": 512000,
  "performance_score": 96000,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 96,
  "clock": 6000,
  "package_count": 2
 },
 {
  "module_id": 331,
  "category_id": 3,
  "name": "G.SKILL Trident Z5 Neo DDR5-6400 CL32 96GB(48Gx2)",
  "brand": "G.SKILL",
  "price": 540000,
  "performance_score": 102400,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 96,
  "clock": 6400,
  "package_count": 2
 },
 {
  "module_id": 361,
  "category_id": 3,
  "name": "G.SKILL Ripjaws S5 DDR5-5600 CL28 96GB(48Gx2)",
  "brand": "G.SKILL",
  "price": 446000,
  "performance_score": 89600,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 96,
  "clock": 5600,
  "package_count": 2
 },
 {
  "module_id": 366,
  "category_id": 3,
  "name": "G.SKILL Ripjaws S5 DDR5-6000 CL30 96GB(48Gx2)",
  "brand": "G.SKILL",
  "price": 472000,
  "performance_score": 96000,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 96,
  "clock": 6000,
  "package_count": 2
 },
 {
  "module_id": 371,
  "category_id": 3,
  "name": "Corsair Vengeance DDR5-5600 CL36 96GB(48Gx2)",
  "brand": "Corsair",
  "price": 465000,
  "performance_score": 89600,
  "image_url": null,
  "memory_spec": "DDR5",
  "capacity": 96,
  "clock": 5600,
  "package_count": 2
 }
]
```

</details>

<details><summary><b>E06</b> 라이젠9 9950X랑 맞는 보드 중 경고 없고 싼 3개 — pass · 결과 표 3개</summary>

- 의도: L3
- 요청: `{"question": "라이젠9 9950X랑 맞는 보드 중 경고 없고 싼 3개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.9, "model": "jev-1.14.0", "latency_ms": 196, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2065 ms = 판정 196 + 생성 1828 + 실행 26 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1326", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.900", "retry_count": "1", "latency_ms": "2053"}
- 결과: 3행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, form_factor, socket, memory_spec, memory_slots, max_memory_gb, has_video_output

```sql
SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url,
       mb.chipset, mb.form_factor, mb.socket, mb.memory_spec, mb.memory_slots, mb.max_memory_gb, mb.has_video_output
FROM v_cpu_board_compat v
JOIN modules m ON m.module_id = v.board_id
JOIN main_boards mb ON mb.module_id = v.board_id
WHERE v.cpu_id = (
    SELECT mc.module_id
    FROM modules mc
    JOIN cpus c ON c.module_id = mc.module_id
    WHERE mc.name LIKE '%9950X%'
    LIMIT 1
)
AND NOT EXISTS (
    SELECT 1
    FROM v_cpu_board_warnings w
    WHERE w.cpu_id = v.cpu_id AND w.board_id = v.board_id
)
ORDER BY m.price ASC
LIMIT 3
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
  "image_url": null,
  "chipset": "B650",
  "form_factor": "M-ATX",
  "socket": "AM5",
  "memory_spec": "DDR5",
  "memory_slots": 2,
  "max_memory_gb": 96,
  "has_video_output": true
 },
 {
  "module_id": 274,
  "category_id": 2,
  "name": "ASRock B650M-HDV/M.2",
  "brand": "ASRock",
  "price": 149000,
  "performance_score": null,
  "image_url": null,
  "chipset": "B650",
  "form_factor": "M-ATX",
  "socket": "AM5",
  "memory_spec": "DDR5",
  "memory_slots": 2,
  "max_memory_gb": 96,
  "has_video_output": true
 },
 {
  "module_id": 1601,
  "category_id": 2,
  "name": "MSI PRO B650M-P (병행수입)",
  "brand": "MSI",
  "price": 150000,
  "performance_score": null,
  "image_url": null,
  "chipset": "B650",
  "form_factor": "M-ATX",
  "socket": "AM5",
  "memory_spec": "DDR5",
  "memory_slots": 4,
  "max_memory_gb": 192,
  "has_video_output": true
 }
]
```

</details>

<details><summary><b>E07</b> 8핀 하나만 꽂는 라데온 — pass · 결과 표 37개</summary>

- 의도: L3
- 요청: `{"question": "8핀 하나만 꽂는 라데온", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.9, "model": "jev-1.14.0", "latency_ms": 199, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 3172 ms = 판정 199 + 생성 2948 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 2회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1327", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.900", "retry_count": "2", "latency_ms": "3152"}
- 결과: 37행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, memory_type, memory_capacity, length_mm, recommended_power, uses_16pin, pcie_8pin_count, ports

```sql
SELECT m.*, g.chipset, g.memory_type, g.memory_capacity, g.length_mm, g.recommended_power, g.uses_16pin, g.pcie_8pin_count, g.ports
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.chipset LIKE '%Radeon%'
  AND g.pcie_8pin_count = 1
ORDER BY m.price ASC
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
  "memory_type": "GDDR6",
  "memory_capacity": 8,
  "length_mm": 201,
  "recommended_power": 500,
  "uses_16pin": false,
  "pcie_8pin_count": 1,
  "ports": "HDMI 2.1 x1, DP 2.1 x2"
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
  "memory_type": "GDDR6",
  "memory_capacity": 8,
  "length_mm": 198,
  "recommended_power": 500,
  "uses_16pin": false,
  "pcie_8pin_count": 1,
  "ports": "HDMI 2.1 x1, DP 2.1 x2"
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
  "memory_type": "GDDR6",
  "memory_capacity": 8,
  "length_mm": 201,
  "recommended_power": 500,
  "uses_16pin": false,
  "pcie_8pin_count": 1,
  "ports": "HDMI 2.1 x1, DP 2.1 x2"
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
  "memory_type": "GDDR6",
  "memory_capacity": 8,
  "length_mm": 198,
  "recommended_power": 500,
  "uses_16pin": false,
  "pcie_8pin_count": 1,
  "ports": "HDMI 2.1 x1, DP 2.1 x2"
 },
 {
  "module_id": 1911,
  "category_id": 4,
  "name": "GIGABYTE 라데온 RX 6600 GAMING OC 8GB (병행수입)",
  "brand": "GIGABYTE",
  "price": 304000,
  "performance_score": 15261,
  "image_url": null,
  "chipset": "Radeon RX 6600",
  "memory_type": "GDDR6",
  "memory_capacity": 8,
  "length_mm": 224,
  "recommended_power": 500,
  "uses_16pin": false,
  "pcie_8pin_count": 1,
  "ports": "HDMI 2.1 x1,
```

</details>

<details><summary><b>E08</b> 인텔 아크 중 VRAM 12기가 이상 — pass · 결과 표 15개</summary>

- 의도: L3
- 요청: `{"question": "인텔 아크 중 VRAM 12기가 이상", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.98, "model": "jev-1.14.0", "latency_ms": 208, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1582 ms = 판정 208 + 생성 1355 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1328", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.980", "retry_count": "1", "latency_ms": "1567"}
- 결과: 15행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, memory_type, memory_capacity

```sql
SELECT m.*, g.chipset, g.memory_type, g.memory_capacity FROM modules m JOIN graphic_cards g ON g.module_id = m.module_id WHERE g.chipset LIKE '%Arc%' AND g.memory_capacity >= 12 ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1979,
  "category_id": 4,
  "name": "ASRock 인텔 Arc B580 Challenger OC 12GB (병행수입)",
  "brand": "ASRock",
  "price": 354000,
  "performance_score": 15170,
  "image_url": null,
  "chipset": "Intel Arc B580",
  "memory_type": "GDDR6",
  "memory_capacity": 12
 },
 {
  "module_id": 2019,
  "category_id": 4,
  "name": "ASRock 인텔 Arc A770 Challenger OC 16GB (병행수입)",
  "brand": "ASRock",
  "price": 369000,
  "performance_score": 13687,
  "image_url": null,
  "chipset": "Intel Arc A770",
  "memory_type": "GDDR6",
  "memory_capacity": 16
 },
 {
  "module_id": 2023,
  "category_id": 4,
  "name": "Sparkle 인텔 Arc B580 TITAN OC 12GB (병행수입)",
  "brand": "Sparkle",
  "price": 375000,
  "performance_score": 15301,
  "image_url": null,
  "chipset": "Intel Arc B580",
  "memory_type": "GDDR6",
  "memory_capacity": 12
 },
 {
  "module_id": 520,
  "category_id": 4,
  "name": "ASRock 인텔 Arc B580 Challenger OC 12GB",
  "brand": "ASRock",
  "price": 380000,
  "performance_score": 15170,
  "image_url": null,
  "chipset": "Intel Arc B580",
  "memory_type": "GDDR6",
  "memory_capacity": 12
 },
 {
  "module_id": 548,
  "category_id": 4,
  "name": "ASRock 인텔 Arc A770 Challenger OC 16GB",
  "brand": "ASRock",
  "price": 387000,
  "performance_score": 13687,
  "image_url": null,
  "chipset": "Intel Arc A770",
  "memory_type": "GDDR6",
  "memory_capacity": 16
 }
]
```

</details>

<details><summary><b>E09</b> 라데온 9000번대 그래픽카드 — pass · 결과 표 33개</summary>

- 의도: L3
- 요청: `{"question": "라데온 9000번대 그래픽카드", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.74, "model": "jev-1.14.0", "latency_ms": 184, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1637 ms = 판정 184 + 생성 1419 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1329", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.740", "retry_count": "1", "latency_ms": "1607"}
- 결과: 33행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, memory_type, memory_capacity, length_mm, recommended_power

```sql
SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url, g.chipset, g.memory_type, g.memory_capacity, g.length_mm, g.recommended_power
FROM modules m
JOIN graphic_cards g ON g.module_id = m.module_id
WHERE g.chipset LIKE '%RX 9%'
ORDER BY m.performance_score DESC
```

```json
[
 {
  "module_id": 484,
  "category_id": 4,
  "name": "PowerColor 라데온 RX 9070 XT Red Devil 16GB",
  "brand": "PowerColor",
  "price": 1202000,
  "performance_score": 30042,
  "image_url": null,
  "chipset": "Radeon RX 9070 XT",
  "memory_type": "GDDR6",
  "memory_capacity": 16,
  "length_mm": 336,
  "recommended_power": 750
 },
 {
  "module_id": 1928,
  "category_id": 4,
  "name": "PowerColor 라데온 RX 9070 XT Red Devil 16GB (병행수입)",
  "brand": "PowerColor",
  "price": 1130000,
  "performance_score": 30042,
  "image_url": null,
  "chipset": "Radeon RX 9070 XT",
  "memory_type": "GDDR6",
  "memory_capacity": 16,
  "length_mm": 336,
  "recommended_power": 750
 },
 {
  "module_id": 1927,
  "category_id": 4,
  "name": "PowerColor 라데온 RX 9070 XT Red Devil 화이트 16GB",
  "brand": "PowerColor",
  "price": 1240000,
  "performance_score": 30042,
  "image_url": null,
  "chipset": "Radeon RX 9070 XT",
  "memory_type": "GDDR6",
  "memory_capacity": 16,
  "length_mm": 336,
  "recommended_power": 750
 },
 {
  "module_id": 2016,
  "category_id": 4,
  "name": "PowerColor 라데온 RX 9070 XT Fighter 화이트 16GB",
  "brand": "PowerColor",
  "price": 1020000,
  "performance_score": 29570,
  "image_url": null,
  "chipset": "Radeon RX 9070 XT",
  "memory_type": "GDDR6",
  "memory_capacity": 16,
  "length_mm": 300,
  "recommended_power": 750
 },
 {
  "module_id": 546,
  "category_id": 4,
  "name": "PowerColor 라데온 RX 9070 XT Fighter 16GB",
  "brand": "PowerColor",
  "price": 972000,
  "performance_score": 29570,
  "image_url": null,
  "chipset": "Radeon RX 9070 XT",
  "memory_type": "GDDR6",
  "memory_capacity": 16,
  "length_mm": 300,
  "recommended_power": 750
 }
]
```

</details>

<details><summary><b>E10</b> RTX 5090 중 제일 짧은 모델 3개 — pass · 결과 표 3개</summary>

- 의도: L3
- 요청: `{"question": "RTX 5090 중 제일 짧은 모델 3개", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.94, "model": "jev-1.14.0", "latency_ms": 189, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1833 ms = 판정 189 + 생성 1629 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1330", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.940", "retry_count": "1", "latency_ms": "1822"}
- 결과: 3행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, chipset, length_mm

```sql
SELECT m.*, g.chipset, g.length_mm FROM modules m JOIN graphic_cards g ON g.module_id = m.module_id WHERE g.chipset LIKE '%RTX 5090%' ORDER BY g.length_mm ASC LIMIT 3
```

```json
[
 {
  "module_id": 595,
  "category_id": 4,
  "name": "GIGABYTE 지포스 RTX 5090 WINDFORCE OC 32GB",
  "brand": "GIGABYTE",
  "price": 3922000,
  "performance_score": 39084,
  "image_url": null,
  "chipset": "GeForce RTX 5090",
  "length_mm": 334
 },
 {
  "module_id": 2093,
  "category_id": 4,
  "name": "GIGABYTE 지포스 RTX 5090 WINDFORCE OC 화이트 32GB",
  "brand": "GIGABYTE",
  "price": 4077000,
  "performance_score": 39084,
  "image_url": null,
  "chipset": "GeForce RTX 5090",
  "length_mm": 334
 },
 {
  "module_id": 473,
  "category_id": 4,
  "name": "ASUS TUF Gaming 지포스 RTX 5090 OC 32GB",
  "brand": "ASUS",
  "price": 4759000,
  "performance_score": 39932,
  "image_url": null,
  "chipset": "GeForce RTX 5090",
  "length_mm": 378
 }
]
```

</details>

<details><summary><b>E11</b> RX 9060 XT에 충분한 티타늄 파워 — pass · 결과 표 15개</summary>

- 의도: L3
- 요청: `{"question": "RX 9060 XT에 충분한 티타늄 파워", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.8, "model": "jev-1.14.0", "latency_ms": 205, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2107 ms = 판정 205 + 생성 1876 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1331", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.800", "retry_count": "1", "latency_ms": "2085"}
- 결과: 15행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, rated_power, certification, has_16pin, pcie_8pin_count

```sql
SELECT m.*, p.rated_power, p.certification, p.has_16pin, p.pcie_8pin_count
FROM power p
JOIN modules m ON m.module_id = p.module_id
WHERE p.module_id IN (
    SELECT v.power_id
    FROM v_gpu_power_compat v
    JOIN graphic_cards g ON g.module_id = v.gpu_id
    WHERE g.chipset = 'Radeon RX 9060 XT'
)
AND p.certification = '80PLUS TITANIUM'
ORDER BY m.price ASC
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
  "image_url": null,
  "rated_power": 850,
  "certification": "80PLUS TITANIUM",
  "has_16pin": true,
  "pcie_8pin_count": 4
 },
 {
  "module_id": 2253,
  "category_id": 5,
  "name": "be quiet! DARK POWER 13 1000W TITANIUM (벌크)",
  "brand": "be quiet!",
  "price": 277000,
  "performance_score": 94,
  "image_url": null,
  "rated_power": 1000,
  "certification": "80PLUS TITANIUM",
  "has_16pin": true,
  "pcie_8pin_count": 6
 },
 {
  "module_id": 699,
  "category_id": 5,
  "name": "be quiet! DARK POWER 13 850W TITANIUM",
  "brand": "be quiet!",
  "price": 286000,
  "performance_score": 94,
  "image_url": null,
  "rated_power": 850,
  "certification": "80PLUS TITANIUM",
  "has_16pin": true,
  "pcie_8pin_count": 4
 },
 {
  "module_id": 2151,
  "category_id": 5,
  "name": "시소닉 PRIME TX-1000 TITANIUM (벌크)",
  "brand": "시소닉",
  "price": 293000,
  "performance_score": 94,
  "image_url": null,
  "rated_power": 1000,
  "certification": "80PLUS TITANIUM",
  "has_16pin": true,
  "pcie_8pin_count": 6
 },
 {
  "module_id": 2150,
  "category_id": 5,
  "name": "시소닉 PRIME TX-1000 TITANIUM (병행수입)",
  "brand": "시소닉",
  "price": 300000,
  "performance_score": 94,
  "image_url": null,
  "rated_power": 1000,
  "certification": "80PLUS TITANIUM",
  "has_16pin": true,
  "pcie_8pin_count": 6
 }
]
```

</details>

<details><summary><b>E12</b> 실버 등급 아래 파워 중 700W 이상 — pass · 결과 표 40개</summary>

- 의도: L3
- 요청: `{"question": "실버 등급 아래 파워 중 700W 이상", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.86, "model": "jev-1.14.0", "latency_ms": 188, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1621 ms = 판정 188 + 생성 1409 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1332", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.860", "retry_count": "1", "latency_ms": "1601"}
- 결과: 40행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, rated_power, certification, has_16pin, pcie_8pin_count, form_factor

```sql
SELECT m.module_id, m.category_id, m.name, m.brand, m.price, m.performance_score, m.image_url, p.rated_power, p.certification, p.has_16pin, p.pcie_8pin_count, p.form_factor FROM modules m JOIN power p ON p.module_id = m.module_id WHERE p.rated_power >= 700 AND p.certification IN ('80PLUS STANDARD', '80PLUS BRONZE') ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 602,
  "category_id": 5,
  "name": "FSP HYPER K PRO 700W 80PLUS STANDARD",
  "brand": "FSP",
  "price": 62000,
  "performance_score": 80,
  "image_url": null,
  "rated_power": 700,
  "certification": "80PLUS STANDARD",
  "has_16pin": false,
  "pcie_8pin_count": 2,
  "form_factor": "ATX"
 },
 {
  "module_id": 2102,
  "category_id": 5,
  "name": "FSP HYPER K PRO 700W 80PLUS STANDARD 화이트",
  "brand": "FSP",
  "price": 65000,
  "performance_score": 80,
  "image_url": null,
  "rated_power": 700,
  "certification": "80PLUS STANDARD",
  "has_16pin": false,
  "pcie_8pin_count": 2,
  "form_factor": "ATX"
 },
 {
  "module_id": 2267,
  "category_id": 5,
  "name": "맥스엘리트 MAXWELL BANGBANG 700W 80PLUS STANDARD (벌크)",
  "brand": "맥스엘리트",
  "price": 77000,
  "performance_score": 80,
  "image_url": null,
  "rated_power": 700,
  "certification": "80PLUS STANDARD",
  "has_16pin": false,
  "pcie_8pin_count": 2,
  "form_factor": "ATX"
 },
 {
  "module_id": 2266,
  "category_id": 5,
  "name": "맥스엘리트 MAXWELL BANGBANG 700W 80PLUS STANDARD (병행수입)",
  "brand": "맥스엘리트",
  "price": 80000,
  "performance_score": 80,
  "image_url": null,
  "rated_power": 700,
  "certification": "80PLUS STANDARD",
  "has_16pin": false,
  "pcie_8pin_count": 2,
  "form_factor": "ATX"
 },
 {
  "module_id": 2216,
  "category_id": 5,
  "name": "잘만 MegaMax 700W 80PLUS STANDARD (벌크)",
  "brand": "잘만",
  "price": 81000,
  "performance_score": 80,
  "image_url": null,
  "rated_power": 700,
  "certification": "80PLUS STANDARD",
  "has_16pin": false,
  "pcie_8pin_count": 2,
  "form_factor": "ATX"
 }
]
```

</details>

<details><summary><b>E13</b> 2테라 사타 SSD — pass · 결과 표 10개</summary>

- 의도: L3
- 요청: `{"question": "2테라 사타 SSD", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.87, "model": "jev-1.14.0", "latency_ms": 200, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2050 ms = 판정 200 + 생성 1833 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1333", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.870", "retry_count": "1", "latency_ms": "2037"}
- 결과: 10행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, module_id, form_factor, capacity, read_speed, write_speed

```sql
SELECT m.*, s.*
FROM modules m
JOIN ssds s ON s.module_id = m.module_id
WHERE s.form_factor = '2.5인치'
  AND s.capacity BETWEEN 1920 AND 2048
```

```json
[
 {
  "module_id": 769,
  "category_id": 6,
  "name": "삼성전자 870 EVO 2TB",
  "brand": "삼성전자",
  "price": 235000,
  "performance_score": 4566,
  "image_url": null,
  "form_factor": "2.5인치",
  "capacity": 2000,
  "read_speed": 560,
  "write_speed": 530
 },
 {
  "module_id": 772,
  "category_id": 6,
  "name": "삼성전자 870 QVO 2TB",
  "brand": "삼성전자",
  "price": 185000,
  "performance_score": 4455,
  "image_url": null,
  "form_factor": "2.5인치",
  "capacity": 2000,
  "read_speed": 560,
  "write_speed": 530
 },
 {
  "module_id": 793,
  "category_id": 6,
  "name": "WD Blue SA510 2TB",
  "brand": "Western Digital",
  "price": 185000,
  "performance_score": 4569,
  "image_url": null,
  "form_factor": "2.5인치",
  "capacity": 2000,
  "read_speed": 560,
  "write_speed": 510
 },
 {
  "module_id": 809,
  "category_id": 6,
  "name": "Crucial MX500 2TB",
  "brand": "마이크론",
  "price": 195000,
  "performance_score": 4400,
  "image_url": null,
  "form_factor": "2.5인치",
  "capacity": 2000,
  "read_speed": 560,
  "write_speed": 510
 },
 {
  "module_id": 814,
  "category_id": 6,
  "name": "Crucial BX500 2TB",
  "brand": "마이크론",
  "price": 165000,
  "performance_score": 4339,
  "image_url": null,
  "form_factor": "2.5인치",
  "capacity": 2000,
  "read_speed": 540,
  "write_speed": 500
 }
]
```

</details>

<details><summary><b>E14</b> 4테라 M.2 SSD 중 읽기 7000 이상 — pass · 결과 표 44개</summary>

- 의도: L3
- 요청: `{"question": "4테라 M.2 SSD 중 읽기 7000 이상", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.92, "model": "jev-1.14.0", "latency_ms": 185, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1563 ms = 판정 185 + 생성 1352 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1334", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.920", "retry_count": "1", "latency_ms": "1542"}
- 결과: 44행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, capacity, read_speed, write_speed

```sql
SELECT m.*, s.capacity, s.read_speed, s.write_speed FROM modules m JOIN ssds s ON s.module_id = m.module_id WHERE s.form_factor = 'M.2 2280' AND s.capacity BETWEEN 3840 AND 4096 AND s.read_speed >= 7000
```

```json
[
 {
  "module_id": 757,
  "category_id": 6,
  "name": "삼성전자 990 PRO M.2 NVMe 4TB",
  "brand": "삼성전자",
  "price": 575000,
  "performance_score": 50634,
  "image_url": null,
  "capacity": 4000,
  "read_speed": 7450,
  "write_speed": 6900
 },
 {
  "module_id": 760,
  "category_id": 6,
  "name": "삼성전자 990 EVO Plus M.2 NVMe 4TB",
  "brand": "삼성전자",
  "price": 475000,
  "performance_score": 46265,
  "image_url": null,
  "capacity": 4000,
  "read_speed": 7250,
  "write_speed": 6300
 },
 {
  "module_id": 784,
  "category_id": 6,
  "name": "WD Black SN850X M.2 NVMe 4TB",
  "brand": "Western Digital",
  "price": 475000,
  "performance_score": 48643,
  "image_url": null,
  "capacity": 4000,
  "read_speed": 7300,
  "write_speed": 6600
 },
 {
  "module_id": 805,
  "category_id": 6,
  "name": "Crucial T700 M.2 NVMe 4TB",
  "brand": "마이크론",
  "price": 735000,
  "performance_score": 83177,
  "image_url": null,
  "capacity": 4000,
  "read_speed": 12400,
  "write_speed": 11800
 },
 {
  "module_id": 827,
  "category_id": 6,
  "name": "Kingston FURY Renegade M.2 NVMe 4TB",
  "brand": "Kingston",
  "price": 495000,
  "performance_score": 48530,
  "image_url": null,
  "capacity": 4000,
  "read_speed": 7300,
  "write_speed": 7000
 }
]
```

</details>

<details><summary><b>E15</b> 49인치 슈퍼 울트라와이드 모니터 — pass · 결과 표 6개</summary>

- 의도: L3
- 요청: `{"question": "49인치 슈퍼 울트라와이드 모니터", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.91, "model": "jev-1.14.0", "latency_ms": 194, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1766 ms = 판정 194 + 생성 1556 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1335", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.910", "retry_count": "1", "latency_ms": "1754"}
- 결과: 6행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, screen_size, resolution, panel_type, refresh_rate, aspect_ratio

```sql
SELECT m.*, mo.screen_size, mo.resolution, mo.panel_type, mo.refresh_rate, mo.aspect_ratio FROM modules m JOIN monitors mo ON mo.module_id = m.module_id WHERE mo.screen_size >= 48.8 AND mo.screen_size < 50 AND mo.aspect_ratio = '32:9' ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1104,
  "category_id": 8,
  "name": "MSI MPG OLED 49인치 DQHD OLED 240Hz",
  "brand": "MSI",
  "price": 1928000,
  "performance_score": 1769,
  "image_url": null,
  "screen_size": 49.0,
  "resolution": "DQHD (5120x1440)",
  "panel_type": "OLED",
  "refresh_rate": 240,
  "aspect_ratio": "32:9"
 },
 {
  "module_id": 2858,
  "category_id": 8,
  "name": "MSI MPG OLED 49인치 DQHD OLED 240Hz 무결점",
  "brand": "MSI",
  "price": 1996000,
  "performance_score": 1769,
  "image_url": null,
  "screen_size": 49.0,
  "resolution": "DQHD (5120x1440)",
  "panel_type": "OLED",
  "refresh_rate": 240,
  "aspect_ratio": "32:9"
 },
 {
  "module_id": 1071,
  "category_id": 8,
  "name": "삼성전자 오디세이 OLED G9 49인치 DQHD OLED 240Hz",
  "brand": "삼성전자",
  "price": 2140000,
  "performance_score": 1769,
  "image_url": null,
  "screen_size": 49.0,
  "resolution": "DQHD (5120x1440)",
  "panel_type": "OLED",
  "refresh_rate": 240,
  "aspect_ratio": "32:9"
 },
 {
  "module_id": 2803,
  "category_id": 8,
  "name": "삼성전자 오디세이 OLED G9 49인치 DQHD OLED 240Hz 무결점",
  "brand": "삼성전자",
  "price": 2184000,
  "performance_score": 1769,
  "image_url": null,
  "screen_size": 49.0,
  "resolution": "DQHD (5120x1440)",
  "panel_type": "OLED",
  "refresh_rate": 240,
  "aspect_ratio": "32:9"
 },
 {
  "module_id": 2804,
  "category_id": 8,
  "name": "삼성전자 오디세이 OLED G9 49인치 DQHD OLED 240Hz 화이트",
  "brand": "삼성전자",
  "price": 2191000,
  "performance_score": 1769,
  "image_url": null,
  "screen_size": 49.0,
  "resolution": "DQHD (5120x1440)",
  "panel_type": "OLED",
  "refresh_rate": 240,
  "aspect_ratio": "32:9"
 }
]
```

</details>

<details><summary><b>E16</b> 풀HD 게이밍 모니터 중 240Hz 이상 — pass · 결과 표 20개</summary>

- 의도: L3
- 요청: `{"question": "풀HD 게이밍 모니터 중 240Hz 이상", "userId": 2}`
- 판정: {"status": "judged", "verdict": "answerable", "confidence": 0.94, "model": "jev-1.14.0", "latency_ms": 196, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 1865 ms = 판정 196 + 생성 1641 + 실행 1 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1336", "user_id": "2", "status": "SUCCESS", "verdict": "answerable", "verdict_confidence": "0.940", "retry_count": "1", "latency_ms": "1841"}
- 결과: 20행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, screen_size, resolution, panel_type, refresh_rate, aspect_ratio

```sql
SELECT m.*, mo.screen_size, mo.resolution, mo.panel_type, mo.refresh_rate, mo.aspect_ratio FROM modules m JOIN monitors mo ON mo.module_id = m.module_id WHERE mo.resolution LIKE '%1920x1080%' AND mo.refresh_rate >= 240 ORDER BY m.price ASC
```

```json
[
 {
  "module_id": 1157,
  "category_id": 8,
  "name": "알파스캔 AOC 게이밍 27인치 FHD VA 240Hz",
  "brand": "알파스캔",
  "price": 345000,
  "performance_score": 498,
  "image_url": null,
  "screen_size": 27.0,
  "resolution": "FHD (1920x1080)",
  "panel_type": "VA",
  "refresh_rate": 240,
  "aspect_ratio": "16:9"
 },
 {
  "module_id": 2933,
  "category_id": 8,
  "name": "알파스캔 AOC 게이밍 27인치 FHD VA 240Hz 화이트",
  "brand": "알파스캔",
  "price": 350000,
  "performance_score": 498,
  "image_url": null,
  "screen_size": 27.0,
  "resolution": "FHD (1920x1080)",
  "panel_type": "VA",
  "refresh_rate": 240,
  "aspect_ratio": "16:9"
 },
 {
  "module_id": 2932,
  "category_id": 8,
  "name": "알파스캔 AOC 게이밍 27인치 FHD VA 240Hz 무결점",
  "brand": "알파스캔",
  "price": 356000,
  "performance_score": 498,
  "image_url": null,
  "screen_size": 27.0,
  "resolution": "FHD (1920x1080)",
  "panel_type": "VA",
  "refresh_rate": 240,
  "aspect_ratio": "16:9"
 },
 {
  "module_id": 2934,
  "category_id": 8,
  "name": "알파스캔 AOC 게이밍 27인치 FHD VA 240Hz (높낮이 조절)",
  "brand": "알파스캔",
  "price": 362000,
  "performance_score": 498,
  "image_url": null,
  "screen_size": 27.0,
  "resolution": "FHD (1920x1080)",
  "panel_type": "VA",
  "refresh_rate": 240,
  "aspect_ratio": "16:9"
 },
 {
  "module_id": 1170,
  "category_id": 8,
  "name": "LG전자 울트라기어 24.5인치 FHD IPS 240Hz",
  "brand": "LG전자",
  "price": 422000,
  "performance_score": 498,
  "image_url": null,
  "screen_size": 24.5,
  "resolution": "FHD (1920x1080)",
  "panel_type": "IPS",
  "refresh_rate": 240,
  "aspect_ratio": "16:9"
 }
]
```

</details>

<details><summary><b>E17</b> 80만원대로 게임할 조립컴 맞춰줘 — pass · 결과 표 6개</summary>

- 의도: L3
- 요청: `{"question": "80만원대로 게임할 조립컴 맞춰줘", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.95, "model": "jev-1.14.0", "latency_ms": 192, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2900 ms = 판정 192 + 생성 2654 + 실행 30 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1337", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.950", "retry_count": "1", "latency_ms": "2880"}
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
  JOIN main_boards mb ON mb.module_id = v.board_id
  JOIN modules m ON m.module_id = v.board_id
  LEFT JOIN v_cpu_board_warnings w ON w.cpu_id = v.cpu_id AND w.board_id = v.board_id
  ORDER BY (m.price <= 100000) DESC,
           w.warning_code IS NOT NULL,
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
  WHERE r.capacity >= 16 AND r.package_count >= 2
  ORDER BY (m.price <= 100000) DESC,
           CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
           m.price ASC
  LIMIT 1
),
gpu AS (
  SELECT g.module_id
  FROM graphic_cards g
  JOIN modules m ON m.module_id = g.module_id
  WHERE g.memory_capacity >= 6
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
  "module_id": 1358,
  "category_id": 1,
  "name": "AMD 라이젠5 5600XT (멀티팩)",
  "brand": "AMD",
  "price": 141000,
  "performance_score": 22300,
  "image_url": null,
  "total_price": 709000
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
  "total_price": 709000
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
  "total_price": 709000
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
  "total_price": 709000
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
  "total_price": 709000
 }
]
```

</details>

<details><summary><b>E18</b> 라이젠5 7600에 RTX 5060 넣어서 130만원 견적 — pass · 결과 표 6개</summary>

- 의도: L3
- 요청: `{"question": "라이젠5 7600에 RTX 5060 넣어서 130만원 견적", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.73, "model": "jev-1.14.0", "latency_ms": 218, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2827 ms = 판정 218 + 생성 2588 + 실행 5 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1338", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.730", "retry_count": "1", "latency_ms": "2814"}
- 결과: 6행, 컬럼 module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH
cpu AS (
    SELECT m.*
    FROM modules m
    JOIN cpus c ON c.module_id = m.module_id
    WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'CPU')
      AND m.name LIKE '%7600%'
    ORDER BY m.price ASC
    LIMIT 1
),

gpu AS (
    SELECT m.*
    FROM modules m
    JOIN graphic_cards g ON g.module_id = m.module_id
    WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'GPU')
      AND g.chipset = 'GeForce RTX 5060'
    ORDER BY m.price ASC
    LIMIT 1
),

board AS (
    SELECT m.*
    FROM modules m
    JOIN main_boards mb ON mb.module_id = m.module_id
    WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'MAINBOARD')
      AND m.module_id IN (
          SELECT v.board_id
          FROM v_cpu_board_compat v
          WHERE v.cpu_id = (SELECT cpu.module_id FROM cpu)
      )
    ORDER BY (m.price <= 216666) DESC,
             CASE WHEN m.price <= 216666 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),

ram AS (
    SELECT m.*
    FROM modules m
    JOIN rams r ON r.module_id = m.module_id
    WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'RAM')
      AND m.module_id IN (
          SELECT v.ram_id
          FROM v_ram_board_compat v
          WHERE v.board_id = (SELECT board.module_id FROM board)
      )
    ORDER BY (m.price <= 216666) DESC,
             CASE WHEN m.price <= 216666 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),

ssd AS (
    SELECT m.*
    FROM modules m
    WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'SSD')
    ORDER BY (m.price <= 216666) DESC,
             CASE WHEN m.price <= 216666 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),

power AS (
    SELECT m.*
    FROM modules m
    JOIN power p ON p.module_id = m.module_id
    WHERE m.category_id = (SELECT category_id FROM categories WHERE category_name = 'POWER')
      AND m.module_id IN (
          SELECT v.power_id
          FROM v_gpu_power_compat v
          WHERE v.gpu_id = (SELECT gpu.module_id FROM gpu)
      )
    ORDER BY (m.price <= 216666) DESC,
             CASE WHEN m.price <= 216666 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
)
SELECT *, SUM(price) OVER () AS total_price
FROM (
    SELECT * FROM cpu
    UNION ALL
    SELECT * FROM board
    UNION ALL
    SELECT * FROM ram
    UNION ALL
    SELECT * FROM ssd
    UNION ALL
    SELECT * FROM power
    UNION ALL
    SELECT * FROM gpu
) AS build_components
```

```json
[
 {
  "module_id": 1391,
  "category_id": 1,
  "name": "AMD 라이젠5 7600 (병행수입)",
  "brand": "AMD",
  "price": 219000,
  "performance_score": 27000,
  "image_url": null,
  "total_price": 1299000
 },
 {
  "module_id": 1626,
  "category_id": 2,
  "name": "ASRock A620M-HDV/M.2+ (병행수입)",
  "brand": "ASRock",
  "price": 103000,
  "performance_score": null,
  "image_url": null,
  "total_price": 1299000
 },
 {
  "module_id": 1730,
  "category_id": 3,
  "name": "G.SKILL Trident Z5 RGB DDR5-7200 CL34 32GB(16Gx2) (벌크)",
  "brand": "G.SKILL",
  "price": 187000,
  "performance_score": 115200,
  "image_url": null,
  "total_price": 1299000
 },
 {
  "module_id": 2530,
  "category_id": 6,
  "name": "Kingston FURY Renegade G5 M.2 NVMe 1TB (벌크)",
  "brand": "Kingston",
  "price": 190000,
  "performance_score": 93966,
  "image_url": null,
  "total_price": 1299000
 },
 {
  "module_id": 2178,
  "category_id": 5,
  "name": "Corsair SF600 (벌크)",
  "brand": "Corsair",
  "price": 185000,
  "performance_score": 92,
  "image_url": null,
  "total_price": 1299000
 }
]
```

</details>

<details><summary><b>E19</b> 100만원으로 인텔 사무용 컴퓨터, 외장그래픽 빼고 — pass · 결과 표 5개</summary>

- 의도: L3
- 요청: `{"question": "100만원으로 인텔 사무용 컴퓨터, 외장그래픽 빼고", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.95, "model": "jev-1.14.0", "latency_ms": 209, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2960 ms = 판정 209 + 생성 2692 + 실행 33 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1339", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.950", "retry_count": "1", "latency_ms": "2937"}
- 결과: 5행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH cpu AS (
    SELECT c.module_id
    FROM cpus c
    JOIN modules m ON m.module_id = c.module_id
    WHERE c.has_graphics = 1
      AND m.brand = '인텔'
    ORDER BY (m.price <= 300000) DESC,
             CASE WHEN m.price <= 300000 THEN m.performance_score END DESC,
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
    ORDER BY (m.price <= 200000) DESC,
             CASE WHEN m.price <= 200000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
psu AS (
    SELECT p.module_id
    FROM power p
    JOIN modules m ON m.module_id = p.module_id
    ORDER BY (m.price <= 100000) DESC,
             CASE WHEN m.price <= 100000 THEN m.performance_score END DESC,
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
  "module_id": 1293,
  "category_id": 1,
  "name": "인텔 코어 i5-14600 (병행수입)",
  "brand": "인텔",
  "price": 291000,
  "performance_score": 35000,
  "image_url": null,
  "total_price": 678000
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
  "total_price": 678000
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
  "total_price": 678000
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
  "total_price": 678000
 },
 {
  "category_name": "SSD",
  "module_id": 2530,
  "category_id": 6,
  "name": "Kingston FURY Renegade G5 M.2 NVMe 1TB (벌크)",
  "brand": "Kingston",
  "price": 190000,
  "performance_score": 93966,
  "image_url": null,
  "total_price": 678000
 }
]
```

</details>

<details><summary><b>E20</b> 220만원 영상편집용 PC, 램 64GB로 — pass · 결과 표 6개</summary>

- 의도: L3
- 요청: `{"question": "220만원 영상편집용 PC, 램 64GB로", "userId": 2}`
- 판정: {"status": "judged", "verdict": "recommendation", "confidence": 0.94, "model": "jev-1.14.0", "latency_ms": 185, "rejected": false}
- 응답: HTTP 200, code -, message -
- 시간: 총 2740 ms = 판정 185 + 생성 2536 + 실행 4 ms (+ 그 밖의 오버헤드)
- 생성: ok, 시도 1회 (retry_count)
- 내역 기록: 정상 · {"query_id": "1340", "user_id": "2", "status": "SUCCESS", "verdict": "recommendation", "verdict_confidence": "0.940", "retry_count": "1", "latency_ms": "2728"}
- 결과: 6행, 컬럼 category_name, module_id, category_id, name, brand, price, performance_score, image_url, total_price

```sql
WITH cpu AS (
    SELECT c.module_id
    FROM cpus c
    JOIN modules m ON m.module_id = c.module_id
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
    JOIN rams r ON r.module_id = v.ram_id
    JOIN modules m ON m.module_id = v.ram_id
    WHERE r.capacity >= 64
    ORDER BY (m.price <= 400000) DESC,
             CASE WHEN m.price <= 400000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
 gpu AS (
    SELECT g.module_id
    FROM graphic_cards g
    JOIN modules m ON m.module_id = g.module_id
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
    ORDER BY (m.price <= 150000) DESC,
             CASE WHEN m.price <= 150000 THEN m.performance_score END DESC,
             m.price ASC
    LIMIT 1
),
ssd AS (
    SELECT s.module_id
    FROM ssds s
    JOIN modules m ON m.module_id = s.module_id
    ORDER BY (m.price <= 250000) DESC,
             CASE WHEN m.price <= 250000 THEN m.performance_score END DESC,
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
  "module_id": 1301,
  "category_id": 1,
  "name": "인텔 코어 i7-14700K (병행수입)",
  "brand": "인텔",
  "price": 482000,
  "performance_score": 51906,
  "image_url": null,
  "total_price": 1550000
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
  "total_price": 1550000
 },
 {
  "category_name": "RAM",
  "module_id": 1678,
  "category_id": 3,
  "name": "Corsair Vengeance LPX DDR4-3600 CL18 64GB(32Gx2) (벌크)",
  "brand": "Corsair",
  "price": 194000,
  "performance_score": 57600,
  "image_url": null,
  "total_price": 1550000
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
  "total_price": 1550000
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
  "total_price": 1550000
 }
]
```

</details>
