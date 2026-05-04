
## 실무 질문

> Q) 명시적 인텐트와 암시적 인텐트의 차이점은 무엇이며, 각각 어떤 시나리오에서 사용해야 하나요?

- 명시적 Intent
   - ComponentName으로 컴포넌트를 정확히 지정
   - 보통 앱 내부 컴포넌트에서 사용
   - 인텐트 필터가 불필요, 바로 해당 컴포넌트 실행

```kotlin
val intent = Intent(this, TargetActivity::class.java)
startActivity(intent)
```

- 암시적 Intent
   - ComponentName 미지정
   - 주로 다른 앱 또는 시스템 컴포넌트
   - 인텐트 필터를 통해 매칭됨
   - action/category/data로 매칭 후 실행
   - 여러 앱이 후보면 선택 다이얼로그 표시

```kotlin
val intent = Intent(Intent.ACTION_VIEW)
intent.data = Uri.parse("https://www.example.com")
startActivity(intent)
```

> Q) 안드로이드 시스템은 암시적 인텐트를 처리할 앱을 어떻게 결정하며, 적합한 애플리케이션을 찾지 못하면 어떻게 되나요?

디바이스에 설치된 모든 앱의 매니페스트에 선언된 `<intent-filter>`와 비교해서 3가지 테스트를 진행합니다. 세 가지 모두 통과해야 그 컴포넌트로 전달됩니다.
- [Intent Resolution](https://developer.android.com/guide/components/intents-filters#Resolution)

적절한 앱을 찾지 못하면 `ActivityNotFoundException` 이 발생합니다. 

시스템이 자동으로 다른 앱을 설치하거나 폴백을 제공하지 않기 때문에, 개발자가 직접 처리해야 합니다.
try-catch로 감싸거나, 혹은 `resolveActivity()` 사용하는 방식으로 대응할 수 있습니다. 

## 이슈 링크

- [암시적 인텐트 보충 설명](https://github.com/android-afterhours/2026-android-tech-book-study/issues/76)
- [Intent Filter에 대해서 알려주세요!](https://github.com/android-afterhours/2026-android-tech-book-study/issues/82)

## 링크

- [공식 문서: 인텐트 및 인텐트 필터](https://developer.android.com/guide/components/intents-filters?hl=ko)