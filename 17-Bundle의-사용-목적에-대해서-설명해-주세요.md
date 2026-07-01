**Bundle**은 Activity·Fragment·Service 같은 컴포넌트 간에 데이터를 전달하는 **키-값 쌍(key-value) 데이터 구조**입니다. 앱 내에서 **작은 용량의 데이터를 효율적으로** 주고받도록 설계되었으며, 안드로이드 OS가 쉽게 관리·전송할 수 있는 형태로 데이터를 직렬화합니다.
 
## 주요 사용 사례
 
| 사례 | 방법 |
|---|---|
| **Activity 간 데이터 전달** | 새 Activity를 시작할 때 `Intent`에 Bundle을 담아 전달 |
| **Fragment 간 데이터 전달** | `setArguments()` / `getArguments()`로 Bundle을 넘김 |
| **인스턴스 상태 저장·복원** | `onSaveInstanceState()` / `onRestoreInstanceState()`에서 구성 변경 중 임시 UI 상태를 저장·복원 |
| **Service에 데이터 전달** | Service 시작·바인딩 시 Bundle로 데이터 운반 |
 
## 작동 방식
 
- 데이터를 **키-값 구조로 직렬화**하여 저장·전송합니다.
- **키**는 문자열(String)입니다.
- **값**으로는 기본 타입(primitive), `Serializable`, `Parcelable` 객체, 또는 또 다른 `Bundle`을 담을 수 있습니다.
---
 
## 실전 질문
 
**Q) 구성 변경 중 `onSaveInstanceState()`는 UI 상태를 보존하기 위해 Bundle을 어떻게 활용하며, Bundle에 어떤 유형의 데이터를 담을 수 있나요?**
 
### Bundle을 어떻게 활용하나
 
화면 회전 같은 **구성 변경(configuration change)** 이 일어나면 Activity·Fragment는 **destroy 후 재생성**됩니다. 이때 메모리상의 인스턴스 값은 사라지므로, 그대로 두면 UI 상태가 초기화됩니다.
 
이를 막기 위해 시스템은 재생성 직전에 `onSaveInstanceState(Bundle outState)`를 호출합니다. 개발자는 이 콜백에서 **보존할 UI 상태를 `outState` Bundle에 키-값으로 저장**합니다.
 
```kotlin
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    outState.putString("user_input", editText.text.toString())
    outState.putInt("scroll_position", scrollPosition)
}
```
 
저장된 Bundle은 재생성 후 **`onCreate(savedInstanceState)`** 또는 **`onRestoreInstanceState(savedInstanceState)`** 의 파라미터로 다시 전달됩니다. 여기서 값을 꺼내 UI를 복원합니다.
 
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    savedInstanceState?.let {
        editText.setText(it.getString("user_input"))
        scrollPosition = it.getInt("scroll_position")
    }
}
```
 
### 어떤 데이터를 담을 수 있나
 
- **기본 타입**: `Int`, `Long`, `Float`, `Double`, `Boolean`, `String`, `CharSequence` 및 그 배열
- **`Parcelable` 객체** (안드로이드에서 권장 — 더 빠름)
- **`Serializable` 객체** (가능하지만 리플렉션 기반이라 상대적으로 느림)
- **또 다른 `Bundle`** (중첩 가능)
### 주의할 점
 
- `onSaveInstanceState`의 Bundle은 **소량의 임시 UI 상태**를 위한 것입니다. 비트맵, 대용량 리스트 같은 무거운 데이터를 넣으면 `TransactionTooLargeException`이 발생할 수 있습니다.
- 영구 저장이나 대용량 데이터는 Bundle이 아니라 `ViewModel`, DB, `DataStore` 등을 사용해야 합니다. (Bundle은 어디까지나 "재생성 시 잠깐 살려두는" 용도)