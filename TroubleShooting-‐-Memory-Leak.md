## 문제 상황

https://github.com/boostcampwm2023/and09-PriceGuard/assets/37584805/77d83237-ad0f-46de-9c39-033aea848925

![image](https://github.com/boostcampwm2023/and09-PriceGuard/assets/37584805/ba413108-7f16-40d4-9d63-6487bfdd5af6)

다음과 같은 상황에서 메모리 릭이 발생했다.
- 홈 화면에서 하단 네비게이션 바로 여러 번 화면을 이동한다.
- Java Heap과 Native Heap이 GC 콜 이후에도 크기가 줄지 않고 계속 늘어난다.


## 해결 과정

```
dependencies {
  // debugImplementation because LeakCanary should only run in debug builds.
  
  debugImplementation("com.squareup.leakcanary:leakcanary-android:2.12")
}
```

멘토님과의 대화를 통해 LeakCanary를 통해 어디서 문제가 발생하는지 추적하는 방법을 채택했다.

LeakCanary는 안드로이드 생명주기를 알고 Activity, Fragment, View, ViewModel이 파괴됐을 때 자동으로 감지하여 ObjectWatcher로 전달하게 된다. 

파괴 후 5초 이내에 GC가 되지 않으면 retained 된 것으로 판단하여 이를 Logcat에 기록한다.

retained 객체수가 임계값을 넘어가면 LeakCanary는 Java 힙 메모리 영역을 안드로이드 파일 시스템에 .hprof 파일로 덤프한다.
 
힙을 덤프하면 짧은 시간동안 앱이 정지되며, 이후 힙 메모리 분석을 통해 retained 객체들을 검사하고 분석하여 보여준다.

### Context
<img src="https://github.com/boostcampwm2023/and09-PriceGuard/assets/37584805/214acdb4-2838-455c-ae0d-10dbf61f8cc6" width="300" height="600"/>
<img src="https://github.com/boostcampwm2023/and09-PriceGuard/assets/37584805/3ecd32f5-417a-4651-a591-48f0d3272072" width="300" height="600"/>
<img src="https://github.com/boostcampwm2023/and09-PriceGuard/assets/37584805/6c23c02e-c521-456c-ba21-52f913add993" width="300" height="600"/>

사용자가 경험하는 첫 누수 발생 화면은 로그인 및 회원가입 화면이었다.

확인 결과, context 참조가 잘못되어 생기는 것으로 보였다.

```kotlion
```

누수 발생 원인은



### Fragment
<img src="https://github.com/boostcampwm2023/and09-PriceGuard/assets/37584805/c7653968-f4df-442f-861f-dc03c7967837" width="300" height="600"/>

상품 목록 화면 프래그먼트에서도 누수가 발생하고 있었다.
RecyclerView에서 adapter와 콜백 전달을 위해 Listener 인터페이스를 사용하고 있었는데,
이 객체들이 Fragment의 생명주기 종료 이후에도 살아남아 참조를 하고 있어 문제가 발생했다.

```kotlin
override fun onDestroyView() {
    super.onDestroyView()
    binding.rvRecommendedProduct.adapter = null
    _listener = null
    _binding = null
}
```

다음과 같이 어댑터와 인터페이스 리스너를 모두 onDestoryView에서 null로 초기화했다.

이제 더 이상 Fragment 라이프사이클 이후 메모리에 남지 않아도 된다.

![image](https://github.com/boostcampwm2023/and09-PriceGuard/assets/37584805/01e39d80-1330-4813-8d9e-4bd699bcbaa8)

문제 해결 이후 더 이상 Fragment로 인한 누수는 없어졌고, GC 콜 빈도나 메모리 사용량이 눈에 띄게 감소했다.

BottomNavigatorView에서 Navigate 콜을 반복적으로 호출하는 시나리오에서

어댑터와 리스너 초기화를 하지 않을 경우 Java Heap 63MB, Native Heap 104.6MB의 메모리가 최종적으로 할당되지만,

어댑터와 리스너 초기화를 할 경우 Java Heap 29.8MB, Native Heap 36.3MB의 메모리가 최종적으로 할당된다.

GC 콜도 9회에서 16회로 증가했다.

### SwipeRefreshLayout

<img src="https://github.com/boostcampwm2023/and09-PriceGuard/assets/37584805/7af8eb7b-763f-453c-a68d-e4efdf4c7fd8" width="300" height="600"/>

또 다른 문제로 SwipeRefreshLayout에서 발생하는 문제이다.

Fragment에서 SwipeRefreshLayout를 사용할 경우 메모리 누수가 발생했다.

구글링을 통해 알아보니 이전부터 메모리 릭 문제가 있었던 라이브러리인 것 같다.

뷰모델을 지우고 테스트해봐도 메모리 릭이 발생하는 걸 보면 자체적인 문제일 가능성이 높아보였다.

https://stackoverflow.com/questions/56796929/memory-leak-with-swiperefreshlayout

가장 먼저 시도해 본 것은 위 링크의 내용이다.

내용대로 onResume에서만 활성화를 시켜보았으나 큰 소득은 없었다.



## 참고 자료
- https://leveloper.tistory.com/197
- https://pinartechtips.com/5-most-common-android-memory-leaks/#3-recycler-view-adapter-memory-leaks

