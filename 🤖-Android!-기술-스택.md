# 🤖 PokeRogue-Helper 기술 스택 문서

## 🏗 Android SDK & 빌드 환경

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

## 📝 Language & 아키텍처

<details> <summary> Kotlin </summary>

- **간결한 문법과 강력한 타입 안정성** 제공.
- **Null Safety, Coroutine 지원, DSL 활용 가능**.
- **Jetpack과 최신 Android API는 Kotlin-first**.

</details>

<details> <summary> MVVM (Model-View-ViewModel) </summary>

![img.png](img.png)

- **단일 액티비티 + 멀티 프래그먼트 구조**
- **멀티 모듈 아키텍처 적용**

</details>

---

## 📚 주요 라이브러리

### ✅ DI (의존성 주입)

<details> <summary> Koin </summary>

- **Reflection을 최소화하여 DI 가능** → 런타임 오버헤드 감소.

</details>

### ✅ Jetpack 라이브러리

<details> <summary> Lifecycle </summary>

- **LifecycleScope를 활용하여 Lifecycle-aware한 코루틴 실행 가능**.

</details>

<details> <summary> Room </summary>

</details>

<details> <summary> DataStore </summary>

</details>

<details> <summary> ViewPager2 </summary>

</details>

<details> <summary> Splash Screen API </summary>

</details>

### ✅ 네트워크

- **Retrofit** (`libs.plugins.retrofit`)
- **OkHttp** (인터셉터 지원)

### ✅ JSON 직렬화

<details> <summary> Kotlin Serialization </summary>

</details>

### ✅ 이미지 로딩

- **Glide** (벤치마킹 후 Coil 전환 가능성 있음)

### ✅ 로깅

<details> <summary> Timber </summary>

</details>

---

## 🚀 비동기 처리

<details> <summary> Kotlin Coroutines </summary>

</details>

<details> <summary> Flow API </summary>

</details>

---

## 🔍 테스트

- **JUnit5 (`libs.plugins.android.junit5`)**
- **Kotest**
- **Mockk**
- **Espresso**

---

## 🎯 멀티 모듈 아키텍처

<details> <summary> 모듈 구성 </summary>

- **`app`**: Main Application
- **`core`**: 공통 유틸리티 및 데이터 관리 (Room, Network)
- **`feature-pokedex`**: 포켓몬 데이터 관련 UI & 비즈니스 로직
- **`feature-battle`**: 배틀 로직 모듈화

</details>

---

## 🚀 Firebase 및 Google Play 서비스

- **Firebase Analytics**: 사용자 이벤트 및 앱 사용 데이터를 분석하여 비즈니스 의사결정 최적화.
- **Firebase Crashlytics**: 앱 충돌 보고 및 크래시 원인 분석을 통해 안정성 개선.
- **Firebase BigQuery**: [Firebase Analytics 데이터를 BigQuery로 내보내어 복잡한 데이터 분석.](https://github.com/woowacourse-teams/2024-pokerogue-helper/wiki/Firebase-BigQuery-%EB%8F%84%EC%9E%85-%EB%B0%B0%EA%B2%BD%EA%B3%BC-%ED%94%84%EB%A1%9C%EB%8D%95%EC%85%98-%EC%BD%94%EB%93%9C)
- **Google Play 앱 업데이트 API**: 최신 버전의 앱을 신속하게 배포하고, **사용자에게 업데이트를 원활하게 안내**할 수 있도록 지원.