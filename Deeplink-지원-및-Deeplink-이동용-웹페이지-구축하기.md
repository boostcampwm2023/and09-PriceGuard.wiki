<img width="200" src="https://github.com/boostcampwm2023/and09-PriceGuard/assets/27392567/d89ff588-1d8e-4c70-b7c4-ce2deec774f1" />

우리 서비스는 상품정보를 공유하는 기능이 있다. 앱이 깔린 두 사람이 서로 상품 정보를 텍스트로 공유하려면 어떻게 해야될까?

우리 팀은 웹페이지 + Android Intent를 이용해서 Deeplink 이동용 웹페이지를 구축하여 이를 해결하였다. 

우선 딥링크를 누르면 상품 상세 정보 페이지가 바로 떠야 한다. 이를 위해 Androidmanifest.xml 에서 intent filter를 추가해준다.

```xml
<activity
    android:name=".ui.detail.DetailActivity"
    android:launchMode="singleTask"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="priceguard"
            android:host="product" />
    </intent-filter>
</activity>
```

여기서 data에 있는 scheme이랑 host를 앱에 맞게 설정할 수 있다. Deeplink는 여기서 `scheme://host`로 호출하면 해당 activity가 바로 열리게 된다.

여기서 추가로 상품 코드를 받아야 된다. 이는 추가 쿼리로 받고자 한다.

Deeplink를 지원하게 되면 상품 상세 페이지를 들어가는 방법이 2가지가 생긴다. 1. 상품/추천 목록에서 상품 아이템을 클릭해서 들어가는 방법 2. 딥링크를 통해 들어가는 방법

각 방법으로부터 상품 코드를 받는 방법이 다르기 때문에, 이를 처리해준다. 무조건 둘중에 하나의 경우로 접근해야 유효한 접근이고, 나머지는 유효하지 않은 접근 처리를 해준다.


```kotlin
private fun checkProductCode(intent: Intent) {
    val productCode = intent.getStringExtra("productCode")
    val deepLink = intent.data
    val productCodeFromDeepLink = deepLink?.getQueryParameter("code")

    if (productCode == null && productCodeFromDeepLink == null) {
        // 유효하지 않은 접근
        showDialogAndExit(getString(R.string.error), getString(R.string.invalid_access))
        return
    }
    
    // 홈화면에서 상품을 클릭해서 들어온 경우
    productCode?.let { code ->
        productDetailViewModel.productCode = code
        productDetailViewModel.getDetails(false)
        return
    }

    // 딥링크를 통해 들어온 경우
    productCodeFromDeepLink?.let { code ->
        productDetailViewModel.productCode = code
        productDetailViewModel.getDetails(false)
    }
}
```

다음으로 웹사이트다. 웹사이트에서는 링크를 기반으로 상품 코드를 담은 Deeplink Uri를 보내주어야 한다. 여기서 Chrome에서 지원하는 [Android Intents](https://developer.chrome.com/docs/android/intents)를 사용하기로 결정하였다. 그냥 단순히 Deeplink Uri를 보내주어도 되지만, Android Intents를 사용하게 되면 앱이 설치되어 있지 않은 사용자에게 따로 redirection이 가능한 fallback url 또한 설정이 가능하기 때문이다. Android Intent Uri는 다음과 같이 사용한다:

```
intent:  
   HOST/URI-path // Optional host  
   #Intent;  
      package=\[string\];  
      action=\[string\];  
      category=\[string\];  
      component=\[string\];  
      scheme=\[string\];  
   end;
```

웹페이지에서는 실제로 상품 코드를 검증하지는 않을 생각이다. 단순히 앱으로 이동하기 위한 단순한 사이트일뿐더러, 상품 코드는 앱에서 상품 상세 페이지가 열렸을때 검사하기 때문이다. 하지만 해당 웹페이지에서는 다음 3가지는 확인할 예정이다.

1. 실행하는 브라우저가 Android 브라우저인지
2. URL에 상품 코드가 담겨있는지
3. 404 처리

Android 브라우저가 아니라면 미지원 기기라고 표기하며 딥링크가 실행되는 버튼을 비활성화하고, 상품코드가 담겨 있지 않은 경우에는 딥링크 버튼 대신 앱 다운로드 버튼으로 변경할 예정이다. 

```typescript
const generateDeepLink = (code: string): URL => {
  if (code === undefined) {
    return new URL('https://github.com/boostcampwm2023/and09-PriceGuard') // 일어나면 안되는 상황
  }

  return new URL(
    `intent://product/?code=${code}#Intent;` +  // 상품 코드 정보는 `code` 쿼리로 전해준다.
      `package=app.priceguard;` +  // 해당 인텐트를 받을 앱 패키지를 explicit하게 설정
      `scheme=priceguard;` + 
      `S.browser_fallback_url=https://appdistribution.firebase.dev/i/b299ae01bd67c829;end`, // Fallback으로 App Distribution 초대 링크 
  )
}
```

```typescript
const Direct11st: React.FC = () => {
  const { search } = useLocation()

  const values = queryString.parse(search)

  return (
    <div className="direct11stContainer">
      <div className="centerContainer">
        <LogoImage />
        {values.code === undefined ? (
          <DownloadButton />
        ) : (
          <DeepLinkButton
            link={generateDeepLink(values.code as string)}
            supported={isAndroid}
          />
        )}
        <GitHubStarButton />
      </div>
    </div>
  )
}
```

`react-router-dom`를 이용하여 Route를 지정하고, 나머지 route는 404 처리해준다.

```typescript
const Direct11st = React.lazy(() => import('./11st/Direct11st'))
const NotFound = React.lazy(() => import('./error/NotFound'))

const App = () => {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route
          path="/11st"
          element={
            <React.Suspense fallback={<></>}>
              <Direct11st />
            </React.Suspense>
          }
        />
        <Route
          path="*"
          element={
            <React.Suspense fallback={<></>}>
              <NotFound />
            </React.Suspense>
          }
        />
      </Routes>
    </BrowserRouter>
  )
}
```

PriceGuard는 Material Design을 최대한 반영한 앱이기 때문에, 웹페이지도 살짝 Material스럽게 CSS로 꾸며주면 끝이다.


<img width="1154" alt="image" src="https://github.com/boostcampwm2023/and09-PriceGuard/assets/27392567/07e0baae-e9a1-4823-b8a3-aaeb95061b38">

<br />
<br />
<br />
<br />
<br />

## 결과 확인

**앱이 설치되어 있을때**

https://github.com/boostcampwm2023/and09-PriceGuard/assets/27392567/a52cf9fd-fef2-48ee-99f2-27e74d8a19ba



**앱이 설치 되어있지 않을때**

https://github.com/boostcampwm2023/and09-PriceGuard/assets/27392567/00775abb-aeae-4faa-8529-6e542b499799













