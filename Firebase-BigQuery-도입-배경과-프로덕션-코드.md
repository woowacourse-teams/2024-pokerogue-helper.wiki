# 목차
- [도입 배경](#도입-배경)
  - [사용자들의 피드백을 통해 개선·구현할 기능을 결정](#사용자들의-피드백을-통해-개선구현할-기능을-결정)
  - **[해당 피드백들을 정말로 반영해야 할까](#해당-피드백들을-정말로-반영해야-할까)**
- [기존 사용하던 분석 툴: Firebase Analytics](#기존-사용하던-분석-툴-firebase-analytics)
  - [주요 기능](#주요-기능)
- [Firebase Analytics의 한계](#firebase-analytics의-한계)
- [새로운 분석 툴 도입: Firebase BigQuery](#새로운-분석-툴-도입-firebase-bigquery)
  - [왜 굳이 Firebase BigQuery이어야 하는가](#왜-굳이-firebase-bigquery이어야-하는가)
- **[정량 분석을 통한 기능 개선 사례](#정량-분석을-통한-기능-개선-사례)**
- [우리 프로젝트에 직접 적용한 Code sample](#우리-프로젝트에-직접-적용한-code-sample)
  - [홈에서 어떤 기능으로 가장 많이 이동하는지](#홈에서-어떤-기능으로-가장-많이-이동하는지)
  - [포켓몬 디테일 가장 많이 호출된 포켓몬들 집계 from 심지](#포켓몬-디테일-가장-많이-호출된-포켓몬들-집계-from-심지)
  - [포켓몬 스킬 화면 진입 후 스킬 선택 비율 계산](#포켓몬-스킬-화면-진입-후-스킬-선택-비율-계산)
  - [배틀 도우미 화면 진입 횟수와 10초 이내 상세 조회·배틀 스킬 선택 비율](#배틀-도우미-화면-진입-횟수와-10초-이내-상세-조회배틀-스킬-선택-비율)
  - [같은 유저가 10초 이내에 같은 포켓몬에 대해 상세 조회와 배틀 스킬을 선택한 경우](#같은-유저가-10초-이내에-같은-포켓몬에-대해-상세-조회와-배틀-스킬을-선택한-경우)
---

# 도입 배경

## 사용자들의 피드백을 통해 개선/구현할 기능을 결정

2 ~ 3주마다 사용자들로부터 부스 운영을 통해 다른 개발자들로부터 피드백을 받습니다.
이 때 여러 피드백과 UT(User Test), Firebase Analytics(사용자 분석 툴)을 사용하여 다음 스프린트 기간동안 개발한 기능을 결정했습니다.

## 해당 피드백들을 정말로 반영해야 할까?

1. 정말 우리의 타겟 유저의 요구사항인가?

우리 앱의 타겟층은 '포케로그' 라는 게임을 하는 유저입니다.  
그런데 우리가 받은 정성적인 피드백들은 우리의 타겟층이 맞는지 확인하기 어려웠습니다.  
즉, 실제 앱을 사용하는 유저의 피드백과 그렇지 않은 사람들의 피드백을 구분해야 했습니다.

2. 정성적인 자료들을 어떻게 분석해야 하나?  

정성적인 피드백과 UT 의 자료들은 정량적인 데이터 분석이 불가능한 정성적인 자료입니다.  
이러한 자료들을 정량적인 데이터화할 수 있다면 요구사항들을 빠르게 도출해낼 수 있을 것입니다.


## 기존 사용하던 분석 툴: Firebase Analytics

![image](https://github.com/user-attachments/assets/b019600b-8b7c-4383-bf83-cce7324f11db)

Firebase Analytics는 Google이 제공하는 모바일 및 웹 애플리케이션용 무료 애널리틱스 서비스입니다.

### 주요 기능

* 자동 이벤트 로깅: 앱 사용자의 행동(예: 첫 방문, 세션 시작, 앱 제거 등)을 자동으로 수집
* 사용자 속성(User Property): 사용자의 특정 속성(예: 연령, 관심사 등)을 설정 가능
* 맞춤 이벤트(Custom Event): 개발자가 원하는 이벤트를 수동으로 추가 가능
* 실시간 데이터: 특정 지표(활성 사용자, 전환율 등)를 Firebase 대시보드에서 바로 확인 가능
* Firebase Crashlytics 연동: 광고 최적화 및 앱 충돌 데이터 분석

# Firebase Analytics의 한계

우리가 부딪힌 구체적인 문제:
* 포켓몬 상세 데이터를 클라이언트에서 캐싱한다면 어떻게 로그를 쌓을 것인가?
* 유저가 홈 화면에서 어떤 화면으로 가장 자주 가는지 어떻게 확인할 것인가?
* 사용자가 포켓몬 상세 화면을 확인하고 같은 포켓몬으로 배틀 도우미 기능을 사용하는 것이 빈번한지 확인할 수 있는가? 

추가로 아래와 같은 한계점들이 있었습니다.

1. 개발자 관점에서의 활용 어려움
  * Firebase Analytics 대시보드는 마케팅·운영을 위한 뷰가 중심이라, 개발자가 원하는 세밀한 시나리오 추적이 까다로웠습니다.
2. 유저 행동 시나리오 파악의 어려움
  * 어떤 화면이 가장 많이 쓰이고, 어떤 포켓몬을 가장 자주 보는지, 어느 기능을 얼마나 쓰는지 구체적인 경로(Flow) 파악이 제한적이었습니다.
3. 고도 분석을 위한 조건·날짜별 쿼리의 제약
  * 원하는 날짜 범위나 조건을 상세히 지정해 분석하려면, 기본 UI로는 힘들어 추가적인 툴이 필요했습니다.
4. 세분화된 데이터 처리와 외부 연동 한계
  * 정확한 통계 혹은 외부 데이터와의 매시업을 위해선 원시 데이터를 더 자유롭게 다뤄야 하지만, Firebase Analytics 대시보드만으로는 부족했습니다.

<img width="743" alt="image" src="https://github.com/user-attachments/assets/2d44f87e-10b8-44b6-8674-234b017b0522" />

# 새로운 분석 툴 도입: Firebase BigQuery

우리는 이러한 문제를 해결하기 위해서 Firebase BigQuery 를 도입하도록 결정했습니다.  
Firebase BigQuery는 Firebase에서 수집한 데이터를 Google BigQuery에 연동하여 저장하고, SQL을 이용해 대규모 데이터 분석을 수행할 수 있도록 지원하는 서비스입니다.  
Firebase BigQuery 는 아래와 같은 특징이 있습니다.

<img width="892" alt="image" src="https://github.com/user-attachments/assets/37af0c3b-7cab-4673-aa2d-ff39775dbc94" />


1. 원시 데이터 저장
  * Firebase Analytics는 데이터를 집계(Aggregation)된 형태로 보여주지만, BigQuery를 사용하면 원시 데이터(Raw Data) 에 접근할 수 있음
  * 개별 사용자의 세션, 이벤트 발생 시점, 사용자 속성 등을 분석 가능
2. SQL을 활용한 자유로운 데이터 분석
  * Firebase 대시보드는 사전 정의된 지표만 제공하지만, BigQuery에서는 SQL을 사용하여 복잡한 질의(Query) 작성이 가능
3. 실시간 데이터 분석
  * Firebase Analytics의 기본 데이터는 몇 시간에서 하루 정도 지연되지만, BigQuery Streaming API를 활용하면 실시간 데이터 분석이 가능
4. 다른 데이터 소스와 통합 가능
  * Firebase 데이터를 Google Ads, Cloud Storage, Google Sheets, Looker Studio 등 다양한 데이터 소스와 연결하여 확장 분석 가능

### 왜 굳이 Firebase BigQuery이어야 하는가?

Firebase BigQuery 이외에도 Google Cloud Bigtable, Apache Druid, Redash 등의 툴도 고려 대상이었습니다. 하지만 우리는 Firebase BigQuery 를 선택했습니다.

기존의 우리 서비스에는 Firebase Analytics 가 연동되어 있었습니다.
이 상태에서 Firebase BigQuery 를 도입하는 것이 다른 사용자 분석 툴을 도입하는 것보다 훨씬 리소스가 적게 드는 일이었습니다.
하지만 Firebase BigQuery 는 유료 서비스입니다. 그럼에도 불구하고 현재 유저 규모에서 부과되는 요금이 굉장히 적을 것으로 예상해 이 기술을 도입하도록 결정했습니다.

# 정량 분석을 통한 기능 개선 사례

1. 포켓몬 상세 -> 배틀 도우미 시나리오 추가:
  * 포켓몬 상세 화면에서 배틀 도우미 화면으로 바로 이동하고 싶다는 시나리오로 SQL 문을 작성하여 정량적인 분석 수행.
  * 분석 결과 포켓몬 상세 화면으로 이동한 경우 중 30 % 이상이 10초 이내에 배틀 계산 화면으로 이동하는 것 확인.
  * 포켓몬 상세 페이지에서 바로 배틀 계산 페이지로 이동하는 기능을 추가하여 편의성 개선.

2. 기술 도감 기능:
  * 포켓몬 상세 화면에서 포켓몬의 기술의 상세 정보를 확인하고 싶다는 피드백 존재.
  * 포켓몬 상세 화면에서 포켓몬의 기술 텍스트 위젯을 클릭하는 경우가 많은지 정량적인 분석 수행.
  * 분석 결과 위 경우 중 25% 이상이 2번 이상 기술 텍스트 위젯을 클릭하는 것 확인.

3. 인기 포켓몬 순위 기반 정렬:
  * 클라이언트에 캐싱되어 있던 포켓몬 덕분에 서버 통신을 하지 않음.
  * Firebase BigQuery 에 상세 포켓몬 조회 횟수를 저장.
  * 팀 내의 서버에 접속하지 않고도, 목록에서 가장 많이 조회되는 포켓몬 순으로 정렬할 수 있게 됨.


![image](https://github.com/user-attachments/assets/620a7769-69f6-41c9-a7a1-37ba10e28c5b)
![image](https://github.com/user-attachments/assets/5a25ebcb-a1d2-4767-bdcd-f4c6ea29b84f)
![image](https://github.com/user-attachments/assets/3ab60ef1-61df-42f3-b562-998bddad9f44)
![image](https://github.com/user-attachments/assets/f1fda000-1cd0-4596-9daf-1d104d7a0460)
![image](https://github.com/user-attachments/assets/fe66f6e9-d711-4e7b-a927-578a8f2b45ae)
![image](https://github.com/user-attachments/assets/9a4f424d-d280-4413-9408-7e62198cba9f)

# 우리 프로젝트에 직접 적용한 Code sample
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