# 작성 중

lifecycleScope.launch {} 와 같은 코드를 작성하면 main 스레드에서 동작 한다.

그러면 lifecycleScope.launch {}와 lifecycleScope.launch(Dispatchers.Main) {} 코드는 완전히 동일한가?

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

> When `launch { ... }` is used without parameters, it inherits the context (and thus dispatcher) from the [CoroutineScope] it is being launched from. In this case, it inherits the context of the main `runBlocking` coroutine which runs in the `main` thread.
> 

launch에 파라미터가 없는 경우(디스패처를 지정하지 않은 경우) 해당 launch 코드가 속한 코루틴스코프의 컨텍스트에 있는 디스패처를 상속받는다. 이 경우에는 메인스레드에서 실행되는 runblocking의 코루틴의 context를 상속받는다.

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


```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        Log.d("MainActivityLaunch", "onCreate")
        
        lifecycleScope.launch {
            Log.d("MainActivityLaunch","No Parameter: ${Thread.currentThread().name}")
        }
        lifecycleScope.launch(Dispatchers.Main) {
            Log.d("MainActivityLaunch","Main: ${Thread.currentThread().name}")
        }
        lifecycleScope.launch(Dispatchers.Default) {
            Log.d("MainActivityLaunch","Default: ${Thread.currentThread().name}")
        }
        lifecycleScope.launch(Dispatchers.IO) {
            Log.d("MainActivityLaunch","IO: ${Thread.currentThread().name}")
        }
    }

    override fun onStart() {
        super.onStart()
        Log.d("MainActivityLaunch", "onStart")
    }

    override fun onDestroy() {
        super.onDestroy()
        Log.d("MainActivityLaunch", "onDestroy")
    }

//실행 결과
2023-12-13 16:17:09.393 13989-13989 MainActivityLaunch      com.example.recreatetest             D  onCreate
2023-12-13 16:17:09.400 13989-13989 MainActivityLaunch      com.example.recreatetest             D  No Parameter: main
2023-12-13 16:17:09.402 13989-14017 MainActivityLaunch      com.example.recreatetest             D  Default: DefaultDispatcher-worker-1
2023-12-13 16:17:09.402 13989-14018 MainActivityLaunch      com.example.recreatetest             D  IO: DefaultDispatcher-worker-2
2023-12-13 16:17:09.409 13989-13989 MainActivityLaunch      com.example.recreatetest             D  onStart
2023-12-13 16:17:09.461 13989-13989 MainActivityLaunch      com.example.recreatetest             D  Main: main
```
---

사실 lifecycleScope.laucn{} 가 lifecycleScope.launch(Dispatcers.Default) {} 와 같은 코드인줄 알고 있었고 위 코드가 메인 스레드에서 동작하는 것으로 알고 있었다. (Dispatcers가 Default여서 launch에 지정을 안하면 Dispatcers.Default가 지정되는 줄 알았다..)
