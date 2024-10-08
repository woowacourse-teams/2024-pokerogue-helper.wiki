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