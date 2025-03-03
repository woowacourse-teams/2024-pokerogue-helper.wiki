# 🏗 Android SDK & 빌드 환경

<details> <summary> minSdk 26 </summary>

- **멀티 윈도우 API** (`isInMultiWindowMode()`, `onMultiWindowModeChanged()`)를 지원.

</details>

<details> <summary> targetSdk 34 </summary>

- 최신 Google Play 배포 정책, 최신 안드로이드 기능 및 보안 정책 적용.
    - **Google Play 배포 정책 준수**
        - 2024년부터 **Google Play는 신규 앱의 `targetSdkVersion 34` 이상을 요구**.
    - **최신 보안 정책 준수**
        - Android 13(API 33)부터 **권한이 강화된 알림 시스템**이 도입됨 (`POST_NOTIFICATIONS` 권한).
        - Android 14(API 34)부터 **동적 코드를 로드하는 방식 제한** (`Context#registerReceiver()` 개선).
            - **Foreground Service 제한 강화** → 효율적인 백그라운드 작업을 위해 `WorkManager` 권장.

</details>

<details> <summary> compileSdk 34 </summary>

1. **최신 Android 기능 및 API 활용 가능**
    - `compileSdk 34`를 사용하면 **Android 14(API 34)의 모든 기능과 최적화된 API를 활용할 수 있음**.
    - 최신 **Material3 UI 요소**, **Credential Manager API**, **Photo Picker 개선** 등의 기능을 지원.
2. **호환성 문제 예방**
    - 최신 SDK로 컴파일하면 **경고 메시지를 사전에 확인하고, 안정적인 동작을 보장할 수 있음**.
3. **Google Play 요구 사항 대비**
    - 향후 Android 업데이트 시 **문제 발생 가능성을 최소화**할 수 있음.
4. **최신 빌드 도구 및 최적화 반영**
    - 최신 **Android Gradle Plugin(AGP 8.3.2)** 및 **JVM 최적화(JDK 17 지원)**와 완벽하게 호환.
    - Gradle 8.x 기반에서 **최적화된 빌드 성능**을 보장.

</details>

<details> <summary> JVM Target: Java 17 </summary>

1. **JVM 성능 최적화**
    - Java 17은 최신 **GC(Garbage Collector) 개선**, **JIT 컴파일러 최적화**로 성능이 향상됨.
    - **ART(Android Runtime) 최적화**와 호환성이 강화되어 **앱 실행 속도가 향상**됨.
2. **안정적인 Kotlin 컴파일**
    - Kotlin 1.7+ 및 1.8+ 는 Java 17을 기본적으로 지원하며, 최신 JDK 환경에서 더 안정적으로 동작.
3. **Gradle & Kotlin DSL 호환성**
    - Gradle 8.0+는 Java 17을 공식적으로 권장하며, **최신 Gradle 성능 최적화가 Java 17에서 적용됨**.

</details>

<details> <summary> Gradle Version Catalog </summary>

1. **의존성 버전 관리의 일관성 유지**
    - `libs.versions.toml`을 사용하면 **모든 모듈에서 동일한 버전의 라이브러리를 참조 가능**.
2. **멀티 모듈 프로젝트에 최적화**
3. **자동 코드 완성 & 가독성 개선**
4. **기존 방법 대비 설정이 간편함**

</details>

---

# 📝 Language & 아키텍처

<details> <summary> Kotlin </summary>

- **간결한 문법과 강력한 타입 안정성** 제공.
- **Null Safety, Coroutine 지원, DSL 활용 가능**.
- **Jetpack과 최신 Android API는 Kotlin-first**.

</details>

<details> <summary> UI: Android View System </summary>

- **Jetpack Compose가 아닌 기존 Android View System(XML + ViewBinding) 사용**.

1. **팀원들의 Jetpack Compose 경험 부족**
    - 프로젝트의 생산성을 유지하기 위해 **모든 팀원이 익숙한 View System을 선택**.
    - Jetpack Compose를 도입하면 학습 비용이 높아지고, **초반 개발 속도가 크게 저하될 가능성이 있음**.

2. **안정성과 성숙한 생태계**
    - 기존 View System은 **오랜 기간 안정적으로 사용된 검증된 UI 프레임워크**.
    - Compose는 상대적으로 최신 기술로, **일부 Jetpack 라이브러리와의 호환성 이슈가 여전히 존재**.

현재 프로젝트에서는 **팀원의 기술 스택, 안정성, 생태계** 등을 고려하여 View System을 선택**하였으며,  
추후 Jetpack Compose 학습 후 점진적 도입을 검토할 예정.

</details>


<details> <summary> MVVM (Model-View-ViewModel) </summary>

![img.png](img.png)

- **단일 액티비티 + 멀티 프래그먼트 구조**
- **멀티 모듈 아키텍처 적용**

</details>

---

# 📚 주요 라이브러리

## ✅ DI (의존성 주입)

<details> <summary> Koin </summary>

- **Reflection을 최소화하여 DI 가능** → 런타임 오버헤드 감소.
- **Hilt 대비 간편한 설정**  
  - Hilt는 **싱글톤이 아닌 안드로이드 컴포넌트의 생명주기를 따르는 DI**를 사용할 때 더 간편하지만,  
    우리 프로젝트에서는 해당 사용 사례가 없어 **Koin을 채택**.
- **빌드 시간 최적화**  
  - Hilt는 **Annotation Processing(Apt)을 사용**하여 빌드 시간이 길어지는 경향이 있음.  
    반면 Koin은 **런타임 기반 DI**로 동작하므로, 빌드 속도가 더 빠름.

</details>

## ✅ Jetpack 라이브러리

<details> <summary> Lifecycle </summary>

- **LifecycleScope를 활용하여 Lifecycle-aware한 코루틴 실행 가능**.

</details>

<details> <summary> Room </summary>

</details>

<details> <summary> DataStore </summary>

- **SharedPreferences 대비 성능 및 안정성 개선**  
  - DataStore는 **Jetpack 라이브러리 기반**으로, 내부적으로 `Flow`를 활용하여 **비동기 데이터 처리**가 가능.  
  - **SharedPreferences는 메인 스레드에서 동작**하여 ANR(Application Not Responding) 발생 가능성이 있지만,  
    DataStore는 **비동기 I/O 처리**를 통해 안전하게 데이터를 저장 및 불러올 수 있음.
  
- **Key-Value 저장 (Preferences DataStore) & 타입 안정성 (Proto DataStore) 지원**  
  - `Preferences DataStore`는 기존 SharedPreferences와 유사하게 Key-Value 형태로 데이터를 저장.  
  - `Proto DataStore`는 **Protobuf를 활용한 타입 안전한 데이터 저장 방식**을 제공하여 데이터 구조 정의 및 관리가 용이.

- **멀티 프로세스 환경에서 안전한 데이터 저장**  
  - SharedPreferences는 **멀티 프로세스 환경에서 동기화 문제 발생 가능성**이 있지만,  
    DataStore는 **원자적 트랜잭션을 활용하여 데이터 정합성을 보장**.

</details>

<details> <summary> ViewPager2 </summary>

- **ViewPager 대비 개선된 기능 제공**  
  - `FragmentStateAdapter`를 활용하여 **프래그먼트의 메모리 관리 최적화**.  
  - `RecyclerView` 기반으로 동작하여 **스크롤 성능 개선 및 유연한 레이아웃 지원**.  
  - **수평 및 수직 방향 스와이프 지원** → 기존 ViewPager에서는 불가능했던 **수직 방향 페이지 전환** 가능.

- **DiffUtil 및 데이터 변경 시 성능 최적화**  
  - `ViewPager2`는 내부적으로 `RecyclerView.Adapter`를 사용하므로 **DiffUtil을 활용한 최적화 가능**.  
  - 데이터가 변경될 때 **전체 뷰를 다시 로드하지 않고 필요한 부분만 갱신**할 수 있어 성능이 향상됨.

- **RTL(Right-To-Left) 및 접근성 향상**  
  - **RTL 레이아웃 자동 지원** → 별도 설정 없이 오른쪽에서 왼쪽으로 자연스럽게 스와이프 가능.  
  - **Accessibility 개선** → `RecyclerView` 기반이므로 접근성(A11Y) 옵션과의 호환성이 높음.

</details>

<details> <summary> Splash Screen API </summary>

- **안드로이드 12(API 31) 이상에서 공식 지원**  
  - 기존에는 `Handler`, `Thread.sleep()`, `Custom Theme` 등을 활용해야 했으나,  
    **SplashScreen API를 사용하면 기본적으로 깔끔한 스플래시 화면 구현 가능**.

- **앱 실행 속도 최적화**  
  - `SplashScreen API`는 **앱이 실행될 때 UI가 준비될 때까지 최소한의 시간만 스플래시 화면을 유지**.  
  - **이전 방식(Theme 기반 스플래시) 대비 블랙스크린 발생 가능성을 줄여 부드러운 실행 경험 제공**.

- **맞춤형 애니메이션 및 로고 페이드 효과 제공**  
  - **SplashScreen#setKeepOnScreenCondition()** → 앱 로딩이 끝날 때까지 스플래시 화면을 유지 가능.  
  - **아이콘 페이드 인/아웃, 애니메이션 커스터마이징 지원**으로 브랜드 아이덴티티 반영 가능.

</details>


## ✅ 네트워크

- **Retrofit** (`libs.plugins.retrofit`)
- **OkHttp** (인터셉터 지원)

## ✅ JSON 직렬화

<details> <summary> Kotlin Serialization </summary>

- **Kotlin 친화적인 JSON 직렬화 라이브러리**  
  - Kotlin에서 공식 지원하는 직렬화 라이브러리로, **Reflection 없이 컴파일 타임에 직렬화 코드 생성**.  
  - **Gson 대비 속도가 빠르고, Moshi보다 간결한 API 제공**.

- **경량 & 빠른 직렬화 성능**  
  - `@Serializable` 애노테이션을 활용하여 **런타임 오버헤드 없이 빠르게 직렬화 및 역직렬화 가능**.  
  - Gson은 **Reflection 기반으로 동작**하여 런타임 성능이 떨어질 수 있지만,  
    Kotlin Serialization은 **컴파일 타임에 코드가 생성**되므로 성능이 우수함.

- **코루틴 및 Flow와 호환성 우수**  
  - **비동기 네트워크 통신(Retrofit, Ktor)과 함께 사용 시 최적화된 성능 제공**.  
  - `suspend fun`과 함께 사용할 수 있어, **네트워크 호출 시 직렬화 과정이 비동기적으로 처리됨**.

- **다양한 포맷 지원**  
  - JSON뿐만 아니라 **ProtoBuf, CBOR, HOCON 등의 직렬화 포맷도 지원**, 확장성이 뛰어남.  
  - `Json { ignoreUnknownKeys = true }` 설정으로 **불완전한 JSON 데이터 처리 가능**.

</details>

## ✅ 이미지 로딩

- **Glide** (벤치마킹 후 Coil 전환 가능성 있음)

## ✅ 로깅

<details> <summary> Timber </summary>

- **가독성 높은 로깅 API 제공**  
  - `Log.d("TAG", "message")` 대신 `Timber.d("message")` 형태로 **간결한 코드 작성 가능**.  
  - `TAG` 자동 관리 → **클래스 이름을 자동으로 태그로 설정하여 수동 관리 필요 없음**.

- **릴리즈 빌드에서 자동 로그 제거**  
  - `Timber.plant(Timber.DebugTree())` → 디버그 빌드에서만 로그 출력.  
  - 릴리즈 빌드에서는 `CustomTree`를 설정하여 **로그를 비활성화하거나 Firebase Crashlytics로 전송 가능**.

- **확장성과 커스텀 로그 처리 지원**  
  - `Timber.Tree`를 상속하여 **파일 저장, 서버 전송 등 커스텀 로깅 가능**.  
  - `e(Exception)`을 활용하여 **예외 메시지를 자동으로 로그 처리**.

- **Crashlytics 연동 가능**  
  - `Timber.plant(CrashReportingTree())`을 설정하면 **크래시 발생 시 Firebase Crashlytics로 자동 전송 가능**.  
  - `Timber.e(throwable, "Error message")`를 활용하여 **크래시 로그를 효과적으로 관리**.

</details>

---

# 🚀 비동기 처리

<details> <summary> Kotlin Coroutines </summary>

- **비동기 코드의 가독성 및 유지보수성 향상**  
  - `async` / `await` 패턴을 활용하여 **비동기 코드가 동기 코드처럼 읽히도록 개선**.  
  - `suspend` 키워드를 사용하여 **콜백 지옥 없이 직관적인 비동기 코드 작성 가능**.

- **경량 스레드 관리**  
  - **백그라운드 스레드에서 실행**하면서도 **메모리 오버헤드가 낮음**.  
  - 기존 `Thread`를 직접 생성하는 방식 대비 **리소스 효율성이 높고 성능이 뛰어남**.

- **구조화된 동시성 지원**  
  - `CoroutineScope`를 활용하여 **생명주기에 맞춰 안전하게 작업을 실행 및 취소 가능**.  
  - `SupervisorJob`을 활용하면 **하위 코루틴 중 하나가 실패해도 다른 코루틴이 영향을 받지 않음**.

- **Jetpack 라이브러리와 강력한 호환성**  
  - `ViewModelScope`, `LifecycleScope` 등을 활용하여 **UI와 함께 동작하는 코루틴을 안정적으로 관리 가능**.  
  - `WorkManager`, `Room` 등과 함께 사용 시 **비동기 작업을 효과적으로 처리**.

</details>

<details> <summary> Flow API </summary>

- **Reactive Streams 지원**  
  - `Flow`는 **비동기 데이터 스트림을 처리하는 Jetpack의 공식 API**.  
  - **RxJava 대비 가벼운 메모리 사용량**과 **간결한 API 제공**.

- **백프레셔(Backpressure) 처리 가능**  
  - `Flow`는 `suspend` 함수를 기반으로 동작하여, **생산자(Producer)와 소비자(Consumer) 간의 속도 차이를 자동 조절**.  
  - `buffer()`, `conflate()`, `collectLatest()` 등의 연산자를 활용하여 **효율적인 데이터 흐름 관리 가능**.

- **LiveData보다 강력한 기능 제공**  
  - `LiveData`는 UI 생명주기와 밀접하게 연결되어 있지만, `Flow`는 **비UI 레이어에서도 자유롭게 사용 가능**.  
  - **Combine, Zip, FlattenMerge 등의 연산자 지원** → 다중 스트림을 조합하여 복잡한 데이터 흐름 처리 가능.

- **Room 및 Repository 패턴과 자연스럽게 결합**  
  - `Room`과 함께 사용하면 **데이터 변경을 감지하고 자동으로 UI 업데이트 가능**.  
  - Repository 패턴에서 `Flow`를 활용하면 **비동기 데이터 스트림을 손쉽게 관리 가능**.

</details>

---

# 🔍 테스트

<details> <summary> JUnit5 </summary>

- **JUnit5 (`libs.plugins.android.junit5`)**
  - **테스트 작성의 유연성**: JUnit5는 `@Nested`, `@ParameterizedTest` 등의 기능을 제공하여 유연한 테스트 작성이 가능.
  - **확장성**: `Extension API`를 지원하여 다양한 테스트 환경을 설정할 수 있음.
  - **병렬 실행 지원**: 멀티 스레드 환경에서 테스트 실행이 가능하여 테스트 성능 향상.

</details> 

<details> <summary> Kotest </summary>

- **Kotest**
  - **BDD 스타일 테스트 지원**: `should`, `when`, `then` 등의 직관적인 테스트 문법 제공.
  - **강력한 Matcher 제공**: `shouldBe`, `shouldNotBe` 등의 다양한 Matcher를 활용하여 가독성 높은 테스트 작성 가능.
  - **코루틴 테스트 지원**: `suspend fun` 기반의 비동기 코드 테스트를 간편하게 작성할 수 있음.

</details> 

<details> <summary> Mockk </summary>

- **Mockk**
  - **Kotlin 친화적인 Mocking 라이브러리**: Reflection 없이 `inline class` 및 `sealed class`까지 Mocking 가능.
  - **코루틴 지원**: `coEvery`, `coVerify` 등을 활용하여 코루틴 기반의 비동기 테스트를 간편하게 처리.
  - **스텁 & 행위 검증 지원**: `every { } returns`, `verify { }` 등의 기능을 통해 모의 객체의 동작을 쉽게 정의하고 검증 가능.

</details> 

<details> <summary> Espresso </summary>

- **Espresso**
  - **UI 테스트 자동화**: UI 요소를 대상으로 **사용자 인터랙션을 시뮬레이션하여 자동화된 UI 테스트 수행**.
  - **View 상태 안정성 보장**: `IdlingResource`를 활용하여 UI의 안정적인 상태를 확인하고 테스트 진행.
  - **직관적인 DSL 제공**: `onView(withId(R.id.button)).perform(click())` 같은 간결한 코드로 UI 테스트 작성 가능.

</details>

---

# 🎯 멀티 모듈 아키텍처

<details> <summary> 모듈 구성 </summary>

## 🏗 **모듈 구조**
- **`app`**: Main Application (UI 및 앱 진입점)
- **`data`**: Data Layer (Repository 패턴, 데이터 관리)
- **`local`**: Room 및 DataStore 기반 로컬 데이터 관리
- **`remote`**: Retrofit 기반 네트워크 데이터 관리
- **`analytics`**: Firebase Analytics 및 Crashlytics 처리
- **`stringmatcher`**: 문자열 매칭 관련 기능 모듈
- **`testing`**: 단위 테스트 및 UI 테스트 관련 유틸리티 제공

## 📌 **모듈별 역할**
### 1️⃣ **App 모듈 (`app`)**
- 프로젝트의 **Main Application** 모듈.
- **UI 및 주요 기능을 포함**.
- `data`, `local`, `remote`, `analytics`, `stringmatcher` 모듈을 의존성으로 포함.

### 2️⃣ **Data 모듈 (`data`)**
- **Repository 패턴**을 적용하여 데이터를 관리.
- `local` 및 `remote` 모듈을 활용하여 데이터 소스를 추상화.
- `stringmatcher`, `analytics` 등의 모듈을 활용 가능.

### 3️⃣ **Local 모듈 (`local`)**
- **Room을 통한 데이터 저장소 관리**.
- **DataStore (SharedPreferences 대체)**를 사용하여 Key-Value 형태의 데이터 관리.
- `data` 모듈에 의해 의존됨.

### 4️⃣ **Remote 모듈 (`remote`)**
- **Retrofit 기반의 API 통신 담당**.
- **OkHttp를 활용한 네트워크 인터셉터 설정**.
- `data` 모듈에 의해 의존됨.

### 5️⃣ **Analytics 모듈 (`analytics`)**
- **Firebase Analytics & Crashlytics** 등의 로그 및 분석 담당.
- `app` 및 `data` 모듈에서 의존.

### 6️⃣ **StringMatcher 모듈 (`stringmatcher`)**
- 문자열 매칭 및 관련 알고리즘 기능을 모듈화.
- `app` 및 `data` 모듈에서 사용.

### 7️⃣ **Testing 모듈 (`testing`)**
- **공통적인 테스트 유틸리티 및 Mock 데이터 제공**.
- `JUnit5`, `Mockk`, `Espresso` 등 포함.
- `app`, `data`, `analytics` 모듈에서 의존.

</details>

---

# 🚀 Firebase 및 Google Play 서비스

- **Firebase Analytics**: 사용자 이벤트 및 앱 사용 데이터를 분석하여 비즈니스 의사결정 최적화.
- **Firebase Crashlytics**: 앱 충돌 보고 및 크래시 원인 분석을 통해 안정성 개선.
- **Firebase BigQuery**: [Firebase Analytics 데이터를 BigQuery로 내보내어 복잡한 데이터 분석.](https://github.com/woowacourse-teams/2024-pokerogue-helper/wiki/Firebase-BigQuery-%EB%8F%84%EC%9E%85-%EB%B0%B0%EA%B2%BD%EA%B3%BC-%ED%94%84%EB%A1%9C%EB%8D%95%EC%85%98-%EC%BD%94%EB%93%9C)
- **Google Play 앱 업데이트 API**: 최신 버전의 앱을 신속하게 배포하고, **사용자에게 업데이트를 원활하게 안내**할 수 있도록 지원.