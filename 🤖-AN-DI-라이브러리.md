## 오둥

# 연습 후기
### 장점)
- ⭐️⭐️ 빌드시간에 영향을 안준다. (Hilt 는 빌드 타임에 코드가 생성돼서 빌드시간이 늘어나서 짜증나는데 이건 진짜 좋은듯)
- ⭐️⭐️ 공식 문서가 진짜 가독성 있게 잘 정리되어 있어 쉽게 따라할 수 있었다.
- ⭐️⭐️ Test 도 진짜 쉬움
- ⭐️ Only Kotlin 인 점이 장점인듯 
- 에러 발생시 Debugger 가 잘 동작해서 에러 로깅이 쉬움 (Hilt 는 진짜 알아보기 힘들다)
- Hilt 처럼 KSP 를 활용 해서 빌드 타임에 코드를 만드는 방식도 있었음 

### 단점)
- 🚨🚨🚨  런타임에 DI가 동작하기 때문에 실수하면 앱이 죽는다 -> Test 코드가 진짜 필수 일듯
- 🚨🚨 같은 Activity 만드려면 각 Activity 마다 ScopeID 를 다르게 해줘야함 (이게 진짜 불편함...)
- 🚨🚨 Scope Component 가 진짜 짜증난다 🔥
  좀 더 딥하게 얘기하자면, ViewModel 의 생명주기를 따르는 레포지토리를 만들고, Activity 에서 by ViewModel() 에 넘겨주고 싶었는데 
  불가능함. ViewModel 내부에 서비스 로케이터 패턴으로 레포지토리를 가져오는 방식으로 해결해야함 😨
  Hilt 는 Android Scope 를 좀 더 친절하게 지원해주는듯~
- 🚨 좀 심화된 내용은 한국 Reference 가 거의 없었다


### 결론)
 그래서 뭐가 더 나음??을 한 번 더 고민해봤을 때 Hilt 가 더 쉽고 좋은 거 같다. 
 근데 Hilt 를 Koin 처럼 아직 심화된 개념을 적용해본 적이 없어서.. 확답은 못하겠다.
 Hilt 테스트도 좀 해봐야 확실히 정할 수 있을 것 같다!!


## 심지
코인
PROS
작은 프로젝트에서 가장 흔히 쓰는 기능들은 직관적이다.
싱글톤으로 사용하는 것들을 단순히 아래처럼만 만들면 되서 편하네요.

val databaseModule = module {
    single(createdAtStart = true) {
        Room.databaseBuilder(
            get(),
            ShoppingDatabase::class.java, ShoppingDatabase.NAME
        ).build()
    }
    single { get<ShoppingDatabase>().cartProductDao() }
}
그리고 뷰모델 스코프에만 존재하는 것도 사실 아래처럼만 해주면 되는 게 아닐까 생각이 들었습니다.

factory<ProductRepository> { InMemoryProductRepository() }
그래서 코인을 처음 써보는 건데 러닝 커브가 낮았던 것 같아요.

빌드 속도가 빠르다!
굉장히 작은 프로젝트여서 빌드 속도가 많이 차이나지 않을 거라고 생각했었는데 그렇지 않더라구요!
꽤 많이 차이납니다..

로그 확인이 편하다.
        startKoin {
            // ...
            androidLogger(level = Level.DEBUG)
        }
이걸로 로그 확인이 편했습니다.
image

멀티 모듈을 사용할 때 모든 모듈에 코인(DI 프레임워크 관련) 의존성을 가지지 않아도 된다.
데이터 모듈(repository 나 dataSource 가 있는 모듈)에서는 koin 의존성이 필요가 없네요.
반면에 힐트에서는 @Inject constructor 해줘야 하는 게 기분이 안 좋더라고요 ㅎ

CONS
런타임에 DI 되어서 불안하다.
그래서 테스트 코드 필요할 듯...
어쩌면..? 테스트 코드가 강제되어서 장점이 될 수도 있겠네요..?

조금 복잡한 기능을 쓰면 오히려 더 어렵다.
액티비티 스코프에, 뷰모델 스코프에 존재하는 컴포넌트를 사용하려면 귀찮더라구요..

아래 예시는 카트 액티비티가 카트/투데이 프레그먼트를 호스팅하고 있을 때, 두 프래그먼트에서 액티비티 스코프에 존재하는 같은 dateFormatter 를 사용하도록 한 겁니다.

class CartFragment : ScopeFragment() {
    private val dateFormatter: DateFormatter by inject { parametersOf(requireContext()) }
}

class TodayFragment : ScopeFragment() {
    private val dateFormatter: DateFormatter by inject { parametersOf(requireContext()) }
}

class CartActivity : RetainedScopeActivity() {...}

val dateFormatterModule = module {
    scope<CartActivity> {
        scoped<DateFormatter> { (activityContext: Context) -> KoreanLocaleDateFormatter(activityContext) }
    }
}
여기서 많이 헤맸습니다. 😢

생각보다 코인 관련 자료가 없는 듯?
별로 안 보이더라구요?
그래서 공식 문서랑 코인 공식 깃허브 example 참고했습니다.

힐트
PROS
약간 복잡한 스코프 컴포넌트를 사용할 때 오히려 편하다.
뷰모델 스코프로 컴포넌트를 만들어야 한다? @ViewModelScoped
액티비티 스코프로 컴포넌트를 만들어야 한다? '@ActivityScoped`

@Binds
    @ViewModelScoped
    abstract fun productRepository(
        productRepository: InMemoryProductRepository
    ): ProductRepository

@Binds
    @ActivityScoped
    abstract fun dateFormatter(
        dateFormatter: KoreanLocaleDateFormatter
    ): DateFormatter
조금만 공부하면 오히려 쉬워요 ^^

안정성
의존성 그래프가 이상하게 설정되면 컴파일(빌드) 타임에 터져서 안심이 됩니다.

래퍼런스 많음
CONS
러닝 커브
이전에 사용해봤는데도 꽤 어려웠습니다.

디버깅 어려움..
다른 문제로 터지는데, 같은 빌드 에러 메시지가 나와서 좀 힘들었어요..
근데 제가 처음 사용했을 때보다는 더 좋아진 것 같더라구요?

빌드 시간 (코인에서 설명한 것과 같음)
멀티 모듈 사용할 때 모든 모듈에 힐트 의존성이 필요하다.
저희 프로젝트에서는 복잡한 스코프 컴포넌트가 필요 없습니다.
그리고 힐트 빌드 시간이 너무 답답해요.

그래서 저는 코인을 사용하는 게 좋을 것 같다는 생각이 듭니다.

### 꼬상

Hilt
- 공식 문서 코드랩이 잘 되어 있어서 쉽게 보고 따라할 수 있었음
- 공식 문서뿐 아니라 자료도 많아서 구글링 하기도 편했음
- 뭔가 안드로이드 친화적이란 느낌을 받았음 Scope 관리가 더 쉬워서 그런가..
- 많은 애노테이션등 적용해야 할 베이스 코드가 많아서 다소 불편한듯
- import를 가끔 못하는듯 ?? 주기적인 clean project, rebuild가 필요함 --> 이게 왜 때문인가요..

Koin
- Logger를 통해 에러 발생 시, 에러 로깅이 쉬워서 좋았음
- DSL이 익숙하지 않아서 적용할 땐 불편했는데, 적용하고 나니까 좋아보이네..
- 빌드속도가 더 빠른듯
- 래퍼런스가 별로 없어서 힐트보다 오히려 학습하는데 오래걸린 느낌


### 예니
Hilt
구글에서 지원해주다보니 Android 에 굉장히 친화적(?) 이라는 느낌을 많이 받았습니다!!
Android Component별 Scope가 명확하고 직관적이라서 편했습니다
안드로이드 스튜디오 사용 시 주입 그래프를 명시적으로 표시해주어서 보기 편했습니당


Koin
초반에는 DSL 이 익숙하지 않았으나 다 구현해보고 나서 보니 코드가 굉장히 심플하다! (코드 규모가 작아서 그런가..?)
AAC ViewModel 사용 시 주입 기능을 지원해주어서 나쁘지 않다!
scope 설정이 조금 번거롭다 .... 🥹


