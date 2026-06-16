## 딥링크 개념 

딥링크는 사용자가 **URL이나 푸시 알림 같은 외부 소스에서 앱 내의 특정 화면이나 기능으로 이동**할 수 있도록 합니다. 

## 딥링크 구현 방법

### 1. 매니페스트에서 딥링크 정의하기 

```xml 
<activity
    android:name=".DeepLinkActivity"
    android:exported="true">

    <intent-filter>
        <action android:name="android.intent.action.VIEW" />

        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />

        <data
            android:scheme="https"
            android:host="example.com"
            android:pathPrefix="/deepLink" />
    </intent-filter>

</activity>
```

### 2. 액티비티에서 딥링크 처리하기 

```kotlin
class DeepLinkActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        
        val intentData: Uri? = intent?.data 
        if (intentData != null) {
            val id = intentData.getQueryParameter("id")
            navigateToFeature(id)
        }
    }

    private fun navigateToFeature(id: String?) {
        if (id != null) {
            Toast.makeText(this, "navigate to item: $id", Toast.LENGTH_SHORT).show()
            // 실제 내비게이션 또는 작업 수행
        }
    }
}
```

### 3. 딥링크 테스트하기 

```
adb shell am start -a android.intent.action.VIEW \
-d "https://example.com/deepLink?id=123" \
com.example.myapp # 앱 패키지 이름 
```

## 보안 주의사항 

딥링크는 **외부에서 앱을 실행할 수 있는 진입점**이기 때문에 URL 자체를 신뢰하면 안 됩니다.

보안적으로는 가능하면 autoVerify와 assetlinks.json을 사용하는 **Android App Link로 도메인 소유권을 검증**하고, 딥링크로 들어온 scheme, host, path, query parameter를 **allowlist 기반으로 검증**해야 합니다. 

또한 로그인, 결제, 포인트 지급 같은 민감한 동작은 딥링크 파라미터만 보고 처리하지 않고, **앱의 인증 상태와 서버 검증**을 거쳐야 합니다.

특히 딥링크 Activity는 `exported=true`로 외부에 노출될 수 있으므로, **민감한 로직을 직접 수행하기보다 안전하게 검증 후 내부 화면으로 라우팅하는 역할로 제한**하는 것이 좋습니다.

## Android App Links

앱 링크는 **웹사이트와 앱 사이의 신뢰 관계를 검증하는 향상된 딥링크** 기능입니다. 

| 구분 | 딥링크| 앱 링크 |
| --- | --- | --- |
| 목적 | 링크로 앱의 특정 화면 열기 | 웹 URL을 검증된 앱으로 바로 열기 |
| URL 형태 | 커스텀 스킴 또는 http(s) URL | http(s) URL |
| 도메인 검증 | 필수 아님 | 필수 |
| 보안성 | 다른 앱도 같은 스킴을 등록할 수 있음 | 도메인 소유권 검증으로 신뢰성 높음 |
| Manifest | `intent-filter` 등록 | `intent-filter` + `android:autoVerify="true"` |
| 서버 설정 | 없어도 가능 | `assetlinks.json` 필요 |

### 딥링크 예시 

```xml 
<activity
    android:name=".DeepLinkActivity"
    android:exported="true">

    <intent-filter>
        <action android:name="android.intent.action.VIEW" />

        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />

        <data
            android:scheme="example"
            android:host="deeplink" />
    </intent-filter>

</activity>
```

`example://deeplink` 커스텀 스킴은 다른 앱에서 중복으로 사용할 수 있어, 링크를 눌렀을 때 앱 선택창이 뜨거나 의도치 않은 앱이 후보로 나올 수 있습니다.

### 앱 링크 예시 

```xml 
<activity
    android:name=".DeepLinkActivity"
    android:exported="true">

    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />

        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />

        <data
            android:scheme="https"
            android:host="example.com" />
    </intent-filter>

</activity>
```

`https://example.com` 앱 링크는 추가로 웹 서버에 `https://example.com/.well-known/assetlinks.json` 파일이 필요합니다. 

`assetlinks.json`은 **웹 도메인과 앱의 연결을 검증하기 위한 파일**입니다. 

이 파일에는 **앱의 패키지명과 서명 인증서의 SHA-256 fingerprint**가 들어가며, Android가 이를 확인해서 **해당 도메인의 링크를 이 앱이 처리해도 되는지 검증**합니다.

## 실전 질문 

>안드로이드에서 딥링크를 어떻게 테스트하고, 다양한 기기와 시나리오에서 올바르게 작동하는지 확인하기 위해 사용하는 디버깅 기법이 있다면 설명해주세요. 

=> 딥링크는 먼저 `adb shell am start` 명령어로 특정 URI가 앱의 Activity로 정상 전달되는지 확인합니다. App Link의 경우에는 단순 실행 여부뿐 아니라 `adb shell pm get-app-links`로 도메인 검증 상태가 verified인지 확인합니다. 

실제 테스트에서는 아래와 같이 다양한 진입 경로를 나눠서 확인합니다. 

| 시나리오 | 확인할 점 |
| --- | --- |
| 앱 미설치 상태 | 웹으로 정상 이동하는지 |
| 앱 설치 + 로그인 상태 | 원하는 화면으로 바로 이동하는지 |
| 앱 설치 + 비로그인 상태 | 로그인 후 원래 목적지로 이동하는지 |
| 앱이 완전히 종료된 상태 | cold start에서 딥링크 데이터가 유지되는지 |
| 앱이 백그라운드 상태 | 기존 Activity에서 `onNewIntent()` 처리가 필요한지 |
| 앱이 이미 실행 중인 상태 | 중복 화면이 쌓이지 않는지 |
| 잘못된 path/query | 안전하게 기본 화면 또는 에러 화면으로 보내는지 |
| Chrome, 카카오톡, 네이버앱, 문자, 푸시 | 외부 앱별 링크 동작이 같은지 |

디버깅할 때는 Logcat에 intent.action, intent.data, scheme, host, path, query parameter를 남겨 실제로 어떤 링크가 들어왔는지 확인하고, onCreate()와 onNewIntent() 양쪽에서 딥링크가 처리되는지도 함께 점검합니다.