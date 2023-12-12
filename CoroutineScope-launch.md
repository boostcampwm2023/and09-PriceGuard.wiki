# 작성 중

lifecycleScope.launch {} 와 같은 코드를 작성하면 main 스레드에서 동작 한다.

그러면 lifecycleScope.launch {}와 lifecycleScope.launch(Dispatchers.Main) {} 코드는 동일한가?

결론부터 말하면 동일하지 않다.

```kotlin
// MainActivity onCreate()
recreate()
lifecycleScope.launch(Dispatchers.Main) {
    Log.d("MainActivity", "launch Main")   // 1번
}
lifecycleScope.launch {
    Log.d("MainActivity", "launch")   // 2번
}
```

위 코드의 결과는

2번에 해당하는 로그만 출력된다.

그럼 왜 이런 결과가 나올까?

다음은 코루틴 공식 문서 일부 내용이다.

> When `launch { ... }` is used without parameters, it inherits the context (and thus dispatcher) from the [[CoroutineScope](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-scope/index.html)](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/-coroutine-scope/index.html) it is being launched from. In this case, it inherits the context of the main `runBlocking` coroutine which runs in the `main` thread.
> 

launch에 파라미터가 없는 경우(디스패처를 지정하지 않은 경우) 코루틴스코프의 컨텍스트에 있는 디스패처를 상속받는다. 이 경우에는 메인스레드에서 실행되는 runblocking의 context를 상속받는다.

그렇다면 runblocking의 context는 무엇일까?

```kotlin
public actual fun <T> runBlocking(
	context: CoroutineContext, 
	block: suspend CoroutineScope.() -> T
): T {}

public expect fun <T> runBlocking(context: CoroutineContext = EmptyCoroutineContext, block: suspend CoroutineScope.() -> T): T
```

.
.
.

---

사실 lifecycleScope.laucn{} 가 lifecycleScope.launch(Dispatcers.Default) {} 와 같은 코드인줄 알고 있었고 위 코드가 메인 스레드에서 동작하는 것으로 알고 있었다. (Dispatcers가 Default여서 launch에 지정을 안하면 Dispatcers.Default가 지정되는 줄 알았다..)

하지만 메인스레드로 동작하는 것은  lifecycleScope.laucn{}  이 코드만 해당되고 lifecycleScope.launch(Dispatcers.Default) {} 코드는 백그라운드 스레드에서 동작한다.