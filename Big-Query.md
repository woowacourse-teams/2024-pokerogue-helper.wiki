# Firebase BigQuery 도입 배경

![image](https://github.com/user-attachments/assets/620a7769-69f6-41c9-a7a1-37ba10e28c5b)
![image](https://github.com/user-attachments/assets/5a25ebcb-a1d2-4767-bdcd-f4c6ea29b84f)
![image](https://github.com/user-attachments/assets/3ab60ef1-61df-42f3-b562-998bddad9f44)
![image](https://github.com/user-attachments/assets/f1fda000-1cd0-4596-9daf-1d104d7a0460)
![image](https://github.com/user-attachments/assets/fe66f6e9-d711-4e7b-a927-578a8f2b45ae)
![image](https://github.com/user-attachments/assets/9a4f424d-d280-4413-9408-7e62198cba9f)

## 우리 프로젝트에 직접 적용한 Code sample
### 홈에서 어떤 기능으로 가장 많이 이동하는지
```SQL
SELECT
(
  SELECT value.string_value
  FROM UNNEST(event_params) AS param
  WHERE param.key = 'action_name'
) AS action_name,
COUNT(*) AS total_count
FROM
  `debug-pokeroguehelper.analytics_452851278.events_*`
WHERE
EXISTS (
  SELECT 1
  FROM UNNEST(event_params) AS param
  WHERE param.key = 'action_name'
)
GROUP BY
action_name
ORDER BY
total_count DESC;

```

### 포켓몬 디테일  가장 많이 호출된 포켓몬들 집계 from 심지
```SQL
SELECT
  (
    SELECT value.string_value
    FROM UNNEST(event_params) AS param
    WHERE param.key = 'pokemon_dex_detail_key'
  ) AS pokemon_key,
  (
    SELECT value.string_value
    FROM UNNEST(event_params) AS param
    WHERE param.key = 'pokemon_dex_detail_name_key'
  ) AS pokemon_name,
  COUNT(*) AS total_count
FROM
  `debug-pokeroguehelper.analytics_452851278.events_*`
WHERE
  event_name = 'pokemon_dex_detail'
  AND EXISTS (
    SELECT 1
    FROM UNNEST(event_params) AS param
    WHERE param.key = 'pokemon_dex_detail_key'
  )
  AND EXISTS (
    SELECT 1
    FROM UNNEST(event_params) AS param
    WHERE param.key = 'pokemon_dex_detail_name_key'
  )
GROUP BY
  pokemon_key,
  pokemon_name
ORDER BY
  total_count DESC;
```

### 포켓몬 스킬 화면에 들어갔을 때와 아무 반응 없는 스킬을 선택하는 횟수 비율 계산
```SQL
-- SELECT 
--   *
-- FROM
--   `debug-pokeroguehelper.analytics_452851278.events_intraday_20240927`
-- WHERE 
--   event_name='screen_view'
-- ORDER BY
--   event_timestamp
-- DESC


-- 스킬을 선택했을 선택하는 것들 쿼리
-- SELECT
--   event_timestamp,
--   (SELECT value.string_value 
--    FROM UNNEST(event_params) AS param 
--    WHERE param.key = 'action_name') AS action_name
-- FROM
--   `debug-pokeroguehelper.analytics_452851278.events_intraday_20240927`
-- WHERE
--   event_name = 'select_content'
--   AND (SELECT value.string_value 
--        FROM UNNEST(event_params) AS param 
--        WHERE param.key = 'action_name') = 'click_skill_in_pokemon_detail';
       

-- 스킬 횟수 비율
WITH pokemon_skills_screen AS (
  -- 포켓몬 스킬 화면으로 가는 횟수
  SELECT
    COUNT(*) AS skill_screen_count
  FROM
    `debug-pokeroguehelper.analytics_452851278.events_intraday_20240927`
  WHERE
    event_name = 'screen_view'
    AND (SELECT value.string_value FROM UNNEST(event_params) AS param WHERE param.key = 'firebase_screen') = 'Screen_PokemonSkills'
),
click_skill_in_pokemon_detail AS (
  -- 스킬을 클릭한 횟수
  SELECT
    COUNT(*) AS click_skill_count
  FROM
    `debug-pokeroguehelper.analytics_452851278.events_intraday_20240927`
  WHERE
    event_name = 'select_content'
    AND (SELECT value.string_value FROM UNNEST(event_params) AS param WHERE param.key = 'action_name') = 'click_skill_in_pokemon_detail'
)
SELECT
  pss.skill_screen_count, -- 포켓몬 스킬 화면으로 가는 횟수
  csid.click_skill_count, -- 스킬을 클릭한 횟수
  SAFE_DIVIDE(pss.skill_screen_count, csid.click_skill_count) AS click_to_screen_ratio -- 비율
FROM
  pokemon_skills_screen pss,
  click_skill_in_pokemon_detail csid;
```

**배틀 도우미 화면으로 진입한 전체 횟수(All)**와 **같은 유저가 10초 이내에 포켓몬 상세 조회와 배틀 스킬 선택 이벤트를 발생시킨 경우의 횟수(X)**를 집계하고, X/All 비율을 계산하는 것입니다.
```SQL
WITH battle_helper_entries AS (
  -- 배틀 도우미 화면으로 진입한 전체 횟수(All)를 계산
  SELECT
    COUNT(*) AS all_count
  FROM
  `debug-pokeroguehelper.analytics_452851278.events_*`
  WHERE
    event_name = 'select_content'
    AND (SELECT value.string_value FROM UNNEST(event_params) AS param WHERE param.key = 'action_name') = 'Nav_Battle' -- 배틀 도우미 진입 조건
),
pokemon_details AS (
  -- 포켓몬 상세 조회 이벤트
  SELECT
    event_timestamp AS detail_timestamp,
    (SELECT value.string_value FROM UNNEST(event_params) AS param WHERE param.key = 'pokemon_dex_detail_key') AS pokemon_id,
    user_pseudo_id
  FROM
  `debug-pokeroguehelper.analytics_452851278.events_*`
  WHERE
    event_name = 'pokemon_dex_detail'
),
battle_selections AS (
  -- 배틀 스킬 선택 이벤트
  SELECT
    event_timestamp AS battle_timestamp,
    (SELECT value.string_value FROM UNNEST(event_params) AS param WHERE param.key = 'pokemon_id') AS pokemon_id,
    user_pseudo_id
  FROM
  `debug-pokeroguehelper.analytics_452851278.events_*`
  WHERE
    event_name = 'pokemon_battle_skill_selection'
),
pokemon_battle_matches AS (
  -- 10초 이내에 같은 유저가 같은 포켓몬에 대해 포켓몬 상세 조회와 배틀 스킬 선택을 한 경우의 횟수(X)를 계산
  SELECT
    COUNT(*) AS x_count
  FROM
    pokemon_details pd
  JOIN
    battle_selections bs
  ON
    pd.user_pseudo_id = bs.user_pseudo_id -- 같은 유저
    AND pd.pokemon_id = bs.pokemon_id -- 같은 포켓몬
    AND bs.battle_timestamp BETWEEN pd.detail_timestamp AND pd.detail_timestamp + 100000000 -- 10초 이내
)
-- 전체 집계를 수행
SELECT
  bhe.all_count AS all_battle_helper_entries, -- 전체 배틀 도우미 진입 횟수(All)
  pbm.x_count AS matching_event_count, -- 10초 이내의 매칭된 이벤트(X)
  SAFE_DIVIDE(pbm.x_count, bhe.all_count) AS x_per_all -- X/All 비율
FROM
  battle_helper_entries bhe,
  pokemon_battle_matches pbm;

```

### 같은 유저가 10초 이내에 같은 포켓몬에 대해 포켓몬 상세 조회와 포켓몬 배틀 스킬 선택 이벤트를 발생시킨 경우

```SQL
-- SELECT * FROM `debug-pokeroguehelper.analytics_452851278.events_intraday_20240926`
-- WHERE event_name = 'pokemon_battle_skill_selection'

-- 배틀 도우미에서 포켓몬, 배틀 스킬 선택했을 때 시간과 포켓몬 id, name 출력
-- SELECT
--   event_timestamp AS battle_timestamp,
--   (SELECT value.string_value FROM UNNEST(event_params) AS param WHERE param.key = 'pokemon_id') AS pokemon_id,
--   (SELECT value.string_value FROM UNNEST(event_params) AS param WHERE param.key = 'pokemon_name') AS pokemon_name
-- FROM
--   `debug-pokeroguehelper.analytics_452851278.events_intraday_20240926`
-- WHERE
--   event_name = 'pokemon_battle_skill_selection';

-- 포켓몬 상세에서 포켓몬 상세를 조회한 시간과 포켓몬 id, name 출력
-- SELECT 
--   event_timestamp AS pokemon_detail_timestamp,
--   (SELECT value.string_value FROM UNNEST(event_params) AS param WHERE param.key = 'pokemon_dex_detail_key') AS pokemon_id,
--   (SELECT value.string_value FROM UNNEST(event_params) AS param WHERE param.key = 'pokemon_dex_detail_name_key') AS pokemon_name
-- FROM
--   `debug-pokeroguehelper.analytics_452851278.events_intraday_20240926`
-- WHERE 
--   event_name = 'pokemon_dex_detail'


-- 같은 유저가 10초 이내에 같은 포켓몬에 대해 포켓몬 상세 조회(pokemon_dex_detail)와 포켓몬 배틀 스킬 선택(pokemon_battle_skill_selection) 이벤트를 발생시킨 경우
WITH pokemon_details AS (
  SELECT
    event_timestamp AS detail_timestamp,
    (SELECT value.string_value FROM UNNEST(event_params) AS param WHERE param.key = 'pokemon_dex_detail_key') AS pokemon_id,
    (SELECT value.string_value FROM UNNEST(event_params) AS param WHERE param.key = 'pokemon_dex_detail_name_key') AS pokemon_name,
    user_pseudo_id
  FROM
  `debug-pokeroguehelper.analytics_452851278.events_*`
  WHERE
    event_name = 'pokemon_dex_detail'
),
battle_selections AS (
  SELECT
    event_timestamp AS battle_timestamp,
    (SELECT value.string_value FROM UNNEST(event_params) AS param WHERE param.key = 'pokemon_id') AS pokemon_id,
    (SELECT value.string_value FROM UNNEST(event_params) AS param WHERE param.key = 'pokemon_name') AS pokemon_name,
    user_pseudo_id
  FROM
  `debug-pokeroguehelper.analytics_452851278.events_*`
  WHERE
    event_name = 'pokemon_battle_skill_selection'
)
SELECT
  pd.user_pseudo_id,
  pd.pokemon_id,
  pd.pokemon_name,
  pd.detail_timestamp,
  bs.battle_timestamp
FROM
  pokemon_details pd
JOIN
  battle_selections bs
ON
  pd.user_pseudo_id = bs.user_pseudo_id -- 같은 유저
  AND pd.pokemon_id = bs.pokemon_id     -- 같은 포켓몬
  AND bs.battle_timestamp BETWEEN pd.detail_timestamp AND pd.detail_timestamp + 100000000 -- 10초 이내
ORDER BY
  pd.user_pseudo_id, pd.detail_timestamp;



```