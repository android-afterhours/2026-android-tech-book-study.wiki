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



## 참고사항: 앱 링크 

안드로이드의 App Links는 **웹사이트와 앱 사이의 신뢰 관계를 검증하는 향상된 딥링크** 기능입니다. 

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

`assetlinks.json`은 **웹 도메인과 앱의 연결을 검증하기 위한 파일**입니다. 도메인 서버에 이 파일을 올려두면 Android가 **해당 도메인의 링크를 이 앱이 처리해도 되는지 확인**하고, 검증에 성공한 경우 App Link로 동작하게 됩니다.

## 실전 질문 

>안드로이드에서 딥링크를 어떻게 테스트하고, 다양한 기기와 시나리오에서 올바르게 작동하는지 확인하기 위해 사용하는 디버깅 기법이 있다면 설명해주세요. 

=> 