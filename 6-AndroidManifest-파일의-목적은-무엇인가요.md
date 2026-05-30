AndroidManifest는 공식 문서 표현으로 *"Android 빌드 도구, Android 운영체제 및 Google Play에 앱에 관한 필수 정보를 설명"*하는 파일로, 앱과 시스템 사이의 청사진 역할을 합니다. 권한 역시 *"앱이 어떤 Android 버전을 지원하든 매니페스트에서 `<uses-permission>` 요소로 모든 권한 요청을 선언해야"* 할 만큼, 시스템 동작의 상당 부분이 이 파일의 선언에 의존합니다. 아래 6가지가 그 핵심 역할입니다. ([[매니페스트 개요](https://developer.android.com/guide/topics/manifest/manifest-intro?hl=ko)](https://developer.android.com/guide/topics/manifest/manifest-intro?hl=ko))

| 역할 | 의미 | 예시 |
| --- | --- | --- |
| 컴포넌트 선언 | OS가 어떤 컴포넌트를 띄울지 알게 함 | `<activity>`, `<service>`, `<receiver>`, `<provider>` |
| 권한 | 사용자/시스템 동의가 필요한 자원 명시 | `INTERNET`, `ACCESS_FINE_LOCATION` |
| 하드/소프트웨어 요구사항 | Play Store 기기 필터링 | `<uses-feature>` (카메라, GPS) |
| 앱 메타데이터 | 식별/실행 정보 | 패키지명, 버전, minSdk, theme |
| Intent Filter | 외부 앱·시스템과의 상호작용 진입점 | LAUNCHER, VIEW(딥링크), SEND |
| 앱 구성 | 백업·테마·런처 등 동작 방식 | `android:allowBackup`, `android:theme` |

## 실전 질문 답변 정리

> AndroidManifest의 인텐트 필터는 앱 상호 작용을 어떻게 가능하게 하고, 액티비티 클래스가 AndroidManifest에 등록되어있지 않으면 어떻게 되나요?
> 

---

### 1. Intent Filter란 무엇인가

Intent Filter는 컴포넌트(Activity, Service, BroadcastReceiver)가 **“어떤 종류의 Intent를 받을 수 있는지”** 를 OS에 선언하는 메커니즘입니다. 다른 앱이나 시스템이 특정 작업(action)을 수행할 컴포넌트를 찾을 때, OS는 등록된 Intent Filter를 기반으로 매칭합니다.

Intent Filter는 세 가지 요소로 구성됩니다.

| 요소 | 의미 | 예시 |
| --- | --- | --- |
| `<action>` | 수행할 작업 | `ACTION_VIEW`, `ACTION_SEND`, `ACTION_MAIN` |
| `<category>` | 컴포넌트의 성격 | `CATEGORY_LAUNCHER`, `CATEGORY_DEFAULT`, `CATEGORY_BROWSABLE` |
| `<data>` | 처리할 데이터 형식 | URI scheme, MIME 타입 |

---

### 2. Intent Filter가 가능하게 하는 앱 상호작용

**(1) 런처에서 앱 실행**

```xml
<intent-filter>
    <action android:name="android.intent.action.MAIN" />
    <category android:name="android.intent.category.LAUNCHER" />
</intent-filter>
```

런처 앱이 이 필터를 가진 Activity를 찾아 홈 화면 아이콘으로 표시합니다.

**(2) 딥링크 (다른 앱·웹에서 진입)**

```xml
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.BROWSABLE" />
    <data android:scheme="https" android:host="cashwalk.io" />
</intent-filter>
```

브라우저에서 `https://cashwalk.io/...` 링크를 누르면 OS가 이 필터를 매칭해 해당 Activity를 띄웁니다.

**(3) 콘텐츠 공유 받기**

```xml
<intent-filter>
    <action android:name="android.intent.action.SEND" />
    <category android:name="android.intent.category.DEFAULT" />
    <data android:mimeType="image/*" />
</intent-filter>
```

다른 앱에서 “공유하기 → 내 앱”을 선택할 수 있게 됩니다.

**(4) 시스템 이벤트 수신**

BroadcastReceiver에 `BOOT_COMPLETED`, `CONNECTIVITY_CHANGE` 등의 액션을 등록하면 시스템이 해당 이벤트 발생 시 알려줍니다.

---

### 3. 명시적 Intent vs 암시적 Intent

- **명시적(Explicit) Intent**: 컴포넌트 클래스명을 직접 지정 → Intent Filter 불필요 (단, 컴포넌트 자체는 Manifest에 등록되어야 함)
- **암시적(Implicit) Intent**: action·data만 지정 → OS가 Intent Filter를 매칭해 적절한 컴포넌트를 찾음

즉, **Intent Filter는 외부에 컴포넌트를 노출시켜 암시적 Intent로 진입할 수 있게 하는 관문**입니다.

**예시 — "명시적이어도 `<activity>` 등록은 필수"**

`<intent-filter>`와 `<activity>` 등록은 별개입니다. 명시적 Intent는 `intent-filter` 없이도 호출되지만, `<activity>` 선언 자체가 없으면 호출 순간 `ActivityNotFoundException`이 난다다.

```kotlin
// 명시적 Intent — 클래스명을 직접 지정, intent-filter 불필요
startActivity(Intent(this, DetailActivity::class.java))
```

```xml
<!-- 이 한 줄이 없으면 위 호출은 ActivityNotFoundException -->
<!-- intent-filter 는 없어도 되지만, <activity> 등록 자체는 필수 -->
<activity android:name=".DetailActivity" />
```

---

### 4. Activity가 AndroidManifest에 등록되지 않으면

공식 문서는 *"매니페스트 파일에서 선언하지 않은 구성요소는 시스템에서 이를 시작할 수 없습니다"* 라고 못박습니다 — 아래의 `ActivityNotFoundException`이 바로 이 규칙의 결과입니다. ([[매니페스트 개요](https://developer.android.com/guide/topics/manifest/manifest-intro?hl=ko)](https://developer.android.com/guide/topics/manifest/manifest-intro?hl=ko))

Activity 클래스를 코드로 작성하더라도 **Manifest에 `<activity>` 태그로 등록하지 않으면 OS는 그 존재 자체를 인식하지 못합니다.**

**(1) 런타임 크래시 발생**

```java
startActivity(new Intent(this, UnregisteredActivity.class));
// → ActivityNotFoundException
//   "Unable to find explicit activity class ...
//    have you declared this activity in your AndroidManifest.xml?"
```

**(2) 컴파일은 통과됨**

Activity 등록은 빌드 타임이 아닌 **런타임에 검증**되므로, 빌드는 성공하지만 해당 Activity를 호출하는 순간 크래시가 발생합니다. 이 때문에 더 위험합니다.

**(3) 런처에서도 보이지 않음**

LAUNCHER Intent Filter를 가진 Activity가 등록되지 않으면 앱 아이콘 자체가 표시되지 않습니다.

**(4) 외부 앱·딥링크에서도 진입 불가**

Manifest에 등록되지 않은 Activity는 어떤 Intent로도 도달할 수 없습니다.

---

### 5. Android 12+ 추가 규칙: `android:exported`

Intent Filter를 가진 컴포넌트는 **`android:exported` 속성을 명시적으로 지정해야** 빌드가 통과됩니다.

```xml
<activity
    android:name=".MainActivity"
    android:exported="true">  <!-- 외부 앱이 호출 가능 -->
    <intent-filter>...</intent-filter>
</activity>
```

- `exported="true"`: 다른 앱에서도 호출 가능
- `exported="false"`: 같은 앱 내부에서만 호출 가능 (Intent Filter가 있어도 외부에서 못 부름)

이는 보안상 외부 노출 여부를 개발자가 의식적으로 결정하도록 강제하는 장치입니다.