# 🔈 Coding Convention

[kotlin Coding Convention](https://kotlinlang.org/docs/coding-conventions.html) 을 따른다.  

[팀 코딩 컨벤션 노션](https://quilled-dart-fa7.notion.site/a42368534f284245b44c6f2203858c8e?v=04d32ebdabc94246b6475cd695ebbc2a&pvs=4)를 참고해주세요!

<br>

## 📂  Package

1. 패키지 네임은 반드시 **소문자로 작성**한다.
2. 패키지는 크게 **data, presentation, remote, local** 로 분리한다.

3. `UiState`, `UiEvent` 와 관련된 코드는 파일 분리하되, `ViewModel` 과 동일한 패키지에 넣는다.
4. **BindingAdapter**
  - 공통으로 사용할 수 있는 경우에는 `Common`
  - CustomView 에서 사용하는 경우에는 `해당 파일 내의 companion object`에 위치하도록 한다.
  - 특정 화면에서만 사용하는 경우에는 해당 `화면 package 안`에서 만들어 사용한다.

<details>
<summary> 예시 자료 </summary>
<img width ="300" src= "https://github.com/woowacourse-teams/2024-pokerogue-helper/assets/87055456/320b6d6c-c365-40e1-9866-6ad393ccb7f1"/> 
</details>

<br>

## 📂 Naming

Resource 파일 및 ID 네이밍은 기본적으로 `[where]_[what]` 을 명시한다.

Event를 처리 하는 인터페이스는 `XXXHandler` 로 통일한다

### Function
반환값이 있는 함수는 빌더 패턴 네이밍 형식을 따른다. 
```kotlin
fun pocketBall(): PocketBall { .. }

// 만약 pocketBall 을 어떠한 가공을 해서 리턴받아야 하는 경우
fun availablePocketBall(): PorkcetBall { .. }
```

### Layer Model
```kotlin
// entity
data class PocketMonEntity

// dto
data class PocketMonResponse
data class PocketMonRequest

// data - model (postfix X)
data class PocketMon

// UiModel
data class PocketMonUiModel
```

<br>
 
## 📂 각 Layer Model 의 의존성 방향

`UiModel` -> `Data` -> `Dto`으로 단방향으로 한다.
이러한 의존성 방향은 [구글 권장 아키텍처](https://developer.android.com/topic/architecture?hl=ko#recommended-app-arch)에 가깝다. (클린 아키텍처가 아님)
```kotlin
// -------------------------------------
package ~~~.presentation.model

data class PokemonUiModel(
    ...
)

fun Pokemon.toUi(): Pokemon = ...

// -------------------------------------
package ~~~.data.model

data class Pokemon(
    ...
)

fun PokemonResponse.toData(): Pokemon = ...

// -------------------------------------
package ~~~.dto.respoonse

data class PokemonResponse(
    ...
)
// -------------------------------------

```

<br>

--- 

# 🔈 Github Convention

## 📌 Commit

feat : 새로운 기능 추가  `feat: 어쩌구 저쩌구 한다`

ui : ui 관련 작업

fix : 잘못된 부분 수정

chore : 버전 코드 수정, 패키지 구조 변경, 파일 이동, 가독성이나 변수명, reformat 등

refactor : 내부 로직은 변경 하지 않고 기존의 코드를 개선하는 리팩토링 시

docs : README나 WIKI 등의 문서 개정

build : gradle 같은거 관련된거 추가할 때

<br>

## 📌 Issue
```kotlin
[type] 화면이름 / 작업 내용 / type label / assignees

ex)
[ui] home_규칙 / 규칙 뷰 구현
```

### 템플릿

<img width ="300" src= "https://github.com/woowacourse-teams/2024-pokerogue-helper/assets/87055456/b1766b97-61ca-4d1b-b869-6b9d49ca762b"/> 

- Assignees : 자기 자신
- Labels : 작업 유형 (e. `an_feat`)
- Projects : 작업 관련 보드 (e. `1차 배포`)
- MileStone : 작업 관련 마일스톤 (e. `포켓로그 1차 배포`)

<br>

## 📌 PR

```kotlin
이슈 번호 / [type] 화면이름 / 작업 내용

ex)
#11 [ui] home_규칙 / 규칙 뷰 구현
```

### 템플릿

<img width ="300" src= "https://github.com/woowacourse-teams/2024-pokerogue-helper/assets/87055456/85fe4943-16c4-4b72-9cd7-e9a4c36af5a5"/> 

- Reviewers : 안드로이드 팀원 모두 선택
- Labels : PR, 작업 타입
- Projects : 작업 관련 보드 (e. `1차 배포`)
- MileStone : 작업 관련 마일스톤 (e. `포켓로그 1차 배포`)
- Development : 해당 이슈 연결 ← 머지시 자동으로 해당 이슈가 닫히게 해줌

```
### 작업 개요

### 작업 설명

- 상세히
- 보는 사람 이해 쉽게

### 작업 사진 (선택)

- 있으면 보기 편할듯

### 다음 태스크
```

<br>

## 📌 Projects

<img width ="400" src= "https://github.com/woowacourse-teams/2024-pokerogue-helper/assets/87055456/ff56766b-6197-4b94-848f-dce1a0d3d5eb"/> 


### To do

- 이슈를 추가할 때 프로젝트를 선택하고 생성하면 자동으로 To-do 안에 들어간다

### In Progress

- PR을 만들면 자동으로 추가된다

### Done

- 이슈, PR이 닫히면 자동으로 추가된다.


# 🔈 Test
- 모든 Test는 통과해야 한다.
- 반드시 ViewModel Test 를 구현해야 한다.
- 이외의 Repository, Datasource, UI test는 상황에 따라 선택적으로 테스트한다.

