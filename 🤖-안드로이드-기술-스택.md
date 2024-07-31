## Android SDK
minSDK : `26`, targetSDK: 34, compileSDK: 34

`PokeRogue-Helper`는 사용자가 다중 화면을 사용하는 것을 강력하게 권장합니다. 따라서, 멀티 윈도우 지원을 시작하는 minSDK 24 을 고려하였으나 [Android8-Oreo](https://www.android.com/versions/oreo-8-0/) 부터 `isInMultiWindowMode()`, `onMultiWindowModeChanged()` 와 같은 메서드들을 지원합니다. 멀티 윈도우 모드일 때 작업 처리를 원활하게 할 수 있다는 점을 고려하여 `26`을 minSDK으로 결정했습니다.

## Language
  [Kotlin](https://kotlinlang.org/)

## Architecture Design Pattern

![MVVMPattern](https://github.com/user-attachments/assets/05a1aff6-9860-49b7-bc67-2fd4d1142ca5)

[MVVM](https://learn.microsoft.com/ko-kr/previous-versions/xamarin/xamarin-forms/enterprise-application-patterns/mvvm) 

1) Model : 어플리케이션에서 사용되는 데이터와 그 데이터를 처리(비지니스 로직)하는 영역
2) View : 사용자에서 보여지는 UI 영역
3) ViewModel: Model과 View 사이의 중재자 영역
   - Model로부터 받아온 Data를 View에 친화적인 Data로 가공
   - View로부터 Event를 받고, 이에 대한 적절한 로직을 처리
   - Databinding 기법을 활용하여 ViewModel 에서 업데이트된 Data를 View 와 동기화

## Libraries
[JetPack](https://developer.android.com/jetpack): lifecycle, room, dataStore  

[Retrofit](https://square.github.io/retrofit/): Web 서비스에서 네트워크 통신을 RESTFUL API로 간편하게 처리합니다.
 
[Kotlin-Serialization](https://kotlinlang.org/docs/serialization.html): JSON 직렬화할 때 Reflection 을 사용하지 않고, 안전한 타입 컨버팅, Default Parameter을 지원합니다. 

[Glide](https://github.com/bumptech/glide) (미정) : `PokeRogue-Helper` 는 
한 번에 대용량의 이미지를 로드할 예정이기에 Glide 를 채택하였습니다. 하지만, 이를 안드로이드에서 공식으로 권장하는 이미지 라이브러리 [Coil](https://coil-kt.github.io/coil/)과 비교하여 벤치마킹 테스트를 해본 후 최종 결정할 것입니다.

[Timber](https://github.com/JakeWharton/timber) : Log를 Debug 상태에서만 출력할 수 있고, 로그 메세지를 커스터마이징할 수 있습니다.
## Async Programming

 [Kotlin Coroutines](https://github.com/Kotlin/kotlinx.coroutines),[Flow](https://kotlin.github.io/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines.flow/)

1) 코루틴은 구조화된 동시성 기법을 활용하여 db, 네트워크 통신과 같은 작업들을 비동기로 안전하고 효율적으로 처리할 수 있습니다.
2) Flow Api를 통해 다양한 연산자를 통해 실시간 데이터 처리할 수 있습니다.
3) 여러 라이브러리(e. Jetpack, Retrofit)에서 코루틴을 지원합니다.
4) Acc DataBinding이 StateFlow 를 결합하여 LiveData 대체할 수 있습니다.

## Test
[Espresso](https://developer.android.com/training/testing/espresso), [Jnuit5](https://junit.org/junit5/), [Kotest](https://kotest.io/) 

1) DSL과 [Kotest Assertion](https://kotest.io/docs/assertions/assertions.html) 을 활용하여 더 가독성 높은 테스트를 작성할 수 있습니다.
2) 다양한 테스트 레이아웃(e. [String Spec](https://kotest.io/docs/framework/testing-styles.html#string-spec), [Behavior Spec](https://kotest.io/docs/framework/testing-styles.html#behavior-spec))을 테스트 상황에 맞게 설정하여 더 효과적인 테스트 코드를 작성할 수 있습니다.

## Gradle Dependency 

Gradle Version Catalog([Gradle 공식문서](https://docs.gradle.org/current/userguide/platforms.html), [Android 공식문서](https://developer.android.com/build/migrate-to-catalogs))

Version Catalog를 활용하면 dependency, plugin을 하나의 공간에서 관리할 수 있고 유지보수가 용이합니다. 

1) 추후 멀티 모듈 프로젝트로 마이그레이션한다면, 모듈별로 dependency, plugin의 path를 설정하기가 쉽습니다.
2) dependency, plugin을 불러오기 위해 path 문자열을 하드코딩하는 것을 방지할 수 있습니다.
3) IDE에서 의존성 또는 플러그인의 목록에 대한 코드 어시스턴스를 제공합니다.
4) `libs` 변수에 접근하여 Type-safe 하게 dependency, plugin을 참조할 수 있습니다.
