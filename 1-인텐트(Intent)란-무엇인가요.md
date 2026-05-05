# 인텐트 (Intent)

## 🎯 실전 질문

> Q1. 명시적 인텐트와 암시적 인텐트의 차이점은 무엇이며, 각각 어떤 시나리오에서 사용해야 하나요?

#### 핵심 답변

명시적 인텐트는 **`ComponentName`으로 컴포넌트를 정확히 지정**하기 때문에 인텐트 필터 없이 바로 실행되며, 주로 **앱 내부 컴포넌트 호출**에 사용합니다. 암시적 인텐트는 컴포넌트를 지정하지 않고 **action / category / data** 로 의도를 표현해 시스템이 매칭되는 컴포넌트를 찾는 방식이며, **다른 앱이나 시스템 컴포넌트 호출**(URL 열기, 공유, 전화 걸기 등)에 사용합니다. 후보가 여러 개면 사용자에게 선택 다이얼로그가 표시됩니다.

---

> Q2. 안드로이드 시스템은 암시적 인텐트를 처리할 앱을 어떻게 결정하며, 적합한 애플리케이션을 찾지 못하면 어떻게 되나요?

#### 핵심 답변

시스템은 디바이스에 설치된 모든 앱의 매니페스트에 선언된 `<intent-filter>`와 비교하여 **3가지 테스트(Action, Category, Data)** 를 진행하고, 세 가지 모두 통과한 컴포넌트로 전달됩니다. 적합한 앱을 찾지 못하면 **`ActivityNotFoundException`** 이 발생하며, 시스템이 자동으로 다른 앱을 설치하거나 폴백을 제공하지 않으므로 개발자가 `try-catch`로 감싸거나 `resolveActivity()`로 미리 확인해 직접 처리해야 합니다.

---

## 🤔 관련 질문

- [암시적 인텐트 보충 설명](https://github.com/android-afterhours/2026-android-tech-book-study/issues/76)
- [Intent Filter에 대해서 알려주세요!](https://github.com/android-afterhours/2026-android-tech-book-study/issues/82)

---

## 📚 답변 보강 자료

### 1. 명시적 vs 암시적 한눈에

| 구분 | 명시적 Intent | 암시적 Intent |
|------|---------------|---------------|
| 컴포넌트 지정 | `ComponentName`으로 직접 지정 | 미지정 (action/category/data로 표현) |
| 인텐트 필터 | 불필요 | 필요 (받는 쪽 manifest에 선언) |
| 매칭 방식 | 즉시 실행 | 시스템이 3가지 테스트로 매칭 |
| 주 용도 | 앱 **내부** 컴포넌트 호출 | **다른 앱 / 시스템** 컴포넌트 호출 |
| 후보 여러 개일 때 | 해당 없음 | Chooser 다이얼로그 |
| 매칭 실패 시 | 컴파일/빌드 시점에 알 수 있음 | 런타임에 `ActivityNotFoundException` |

---

### 2. 코드 예시

**명시적 인텐트** — 같은 앱의 다른 액티비티 실행
```kotlin
val intent = Intent(this, TargetActivity::class.java)
startActivity(intent)
```

**암시적 인텐트** — 웹 URL 열기 (브라우저든, 처리 가능한 다른 앱이든)
```kotlin
val intent = Intent(Intent.ACTION_VIEW)
intent.data = Uri.parse("https://www.example.com")
startActivity(intent)
```

**안전한 암시적 인텐트** — 핸들러 없을 때 대비
```kotlin
val intent = Intent(Intent.ACTION_VIEW, Uri.parse("https://www.example.com"))

// 방법 1: resolveActivity로 미리 확인
if (intent.resolveActivity(packageManager) != null) {
    startActivity(intent)
} else {
    // 처리할 앱이 없을 때 폴백
}

// 방법 2: try-catch
try {
    startActivity(intent)
} catch (e: ActivityNotFoundException) {
    // 폴백 처리
}
```

---

### 3. 암시적 인텐트 매칭 흐름

```
👆 앱: startActivity(Intent(ACTION_VIEW, uri))
══════════════════════════════════════════════════════════════
                 ⬇
       ActivityManagerService
                 ⬇
   PackageManager.queryIntentActivities()
                 ⬇
   설치된 모든 앱의 manifest <intent-filter> 비교
                 ⬇
   ┌────────────────────────────────────────┐
   │  3가지 테스트 (모두 통과해야 매칭)        │
   │   ① Action   테스트                     │
   │   ② Category 테스트                     │
   │   ③ Data     테스트 (URI / MIME)        │
   └────────────────────────────────────────┘
                 ⬇
            매칭 결과
   ┌──────────┬─────────────────────────────┐
   │  0 개    │  ActivityNotFoundException  │
   │  1 개    │  바로 실행                   │
   │  여러 개 │  Chooser 다이얼로그          │
   └──────────┴─────────────────────────────┘
```

---

### 4. 3가지 테스트 자세히 (펼쳐보기)

<details>
<summary><b>① Action 테스트</b></summary>

인텐트의 `action`이 필터의 `<action>` 중 하나와 일치해야 함. 필터가 `<action>`을 하나도 명시하지 않으면 어떤 인텐트도 통과 못 함.

```xml
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
</intent-filter>
```

</details>

<details>
<summary><b>② Category 테스트</b></summary>

인텐트의 **모든** category가 필터의 `<category>` 안에 포함되어야 함. 인텐트에 category가 없어도 통과 가능.

`startActivity()`는 자동으로 `CATEGORY_DEFAULT`를 인텐트에 추가하므로, 암시적 인텐트를 받으려면 필터에 반드시 `DEFAULT`를 선언해야 함.

```xml
<intent-filter>
    <action android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <category android:name="android.intent.category.BROWSABLE" />
</intent-filter>
```

</details>

<details>
<summary><b>③ Data 테스트</b></summary>

URI(scheme, host, port, path)와 MIME 타입을 비교. 필터에 `<data>`가 없으면 데이터가 없는 인텐트만 매칭됨.

```xml
<intent-filter>
    <action   android:name="android.intent.action.VIEW" />
    <category android:name="android.intent.category.DEFAULT" />
    <data     android:scheme="https"
              android:host="www.example.com" />
</intent-filter>
```

자세한 매칭 규칙은 [공식 문서 Intent Resolution](https://developer.android.com/guide/components/intents-filters#Resolution) 참고.

</details>

---

## 🔗 관련 링크

- [공식 문서: 인텐트 및 인텐트 필터](https://developer.android.com/guide/components/intents-filters?hl=ko)
- [공식 문서: Intent Resolution](https://developer.android.com/guide/components/intents-filters#Resolution)