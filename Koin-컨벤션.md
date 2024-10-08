```kotlin
            // @Bind
            scopedOf(::StubCartRepository).bind<CartRepository>()

            // @Provide
            scoped<CartRepository> { StubCartRepository() }
```

- 주입 테스트는 Robolectric/Androidx 로 ViewModel 주입 테스만 하기

```kotlin
@Test
fun `ViewModel 주입 테스트`() {
    scenario.onActivity { activity ->
        activity.getViewModel<MainViewModel>().shouldNotBeNull()
    }
}
```

- 모듈 주입 전략

```kotlin

// :app
val appModule = module {
    includes(dataModule)
    
    viewModelOf(::CartViewModel)
    viewModelOf(::CartViewModel)
    viewModelOf(::CartViewModel)
    viewModelOf(::CartViewModel)
}
// :data
val dataModule = module {
    includes(localModule, remoteModule)
    singleOf(::RemoteDataSource)
    singleOf(::LocalDataSource)
    singleOf(::DefaultCartRepository).binds(CartRepository::class)
    singleOf(::DefaultProductRepository).binds(CartRepository::class)
}

// :local
val localModule = module {..}
// :remote
val remoteModule = module {..}

// :testing - test 할 때 사용 
val testModule = module { }
```

# ViewModel 에 파라미터 넘기고 싶을 때

```kotlin

val appModule = module {
    viewModel<CartViewModel> { (id: Int) -> CartViewModel(id, get()) }
}

class MyActivity : AppCompatActivity() {
    val viewModel by viewModel<CartViewModel> {
        parametersOf(1)
    }
}
```