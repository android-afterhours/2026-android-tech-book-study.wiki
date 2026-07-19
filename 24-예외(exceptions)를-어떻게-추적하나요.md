# 예외 추적

> 앱에서 발생하는 문제를 효과적으로 진단하고 해결하는 데 중요

## Logcat을 이용한 : 예외 로깅

예외가 발생하면 시스템은 예외 유형, 메시지 및 예외가 발생한 코드 줄을 포함하여 자세한 스택 트레이스를 Logcat에 기록

## try‑catch를 이용한 : 예외 처리

try‑catch 블록을 사용하면 예외를 제어된 방식으로 처리하고 코드의 중요한 부분에서 앱 크래시를 방지할 수 있음

```kotlin
try {
  val result = performRiskyOperation()
} catch (e: Exception) {
  Log.e("Error","Exception occurred: ${e.message}", e) // 스택 트레이스 로깅
}
```

## 전역 예외 핸들러 사용 : 예외 로깅

중앙 집중식 오류 보고 또는 로깅에 특히 유용

```kotlin
class MyApplication : Application() {
  override fun onCreate() {
    super.onCreate()
    val defaultHandler = Thread.getDefaultUncaughtExceptionHandler()
    Thread.setDefaultUncaughtExceptionHandler { thread, exception ‑>
      Log.e("GlobalHandler","Uncaught exception in thread ${thread.name}: ${exception.message}", exception)
      // 예외 세부 정보 저장 또는 서드 파티 솔루션으로 전송 (Crashlytics 등)
      // FirebaseCrashlytics.getInstance().recordException(exception)
      // 기존 핸들러 호출 (선택 사항, 시스템 기본 크래시 동작 유지)
      defaultHandler?.uncaughtException(thread, exception)
    }
  }
}
```

## Firebase Crashlytics 사용 : 예외 로깅

자동으로 기록하고 스택 트레이스,기기 상태 및 사용자 정보와 함께 자세한 크래시 보고서를 제공

```kotlin
try {
  val data = fetchData()
} catch (e: Exception) {
  FirebaseCrashlytics.getInstance().recordException(e)
}
```

## 브레이크포인트(Breakpoints)를 이용한 : 예외 디버깅

브레이크포인트를 찍으면 코드 실행을 일시 중지하고 앱 상태를 점진적으로 검사할 수 있음

## 버그 리포트(Bug Report) 캡처 : 예외 분석
1. 개발자 옵션
  - 개발자 옵션을 활성화하고, 설정 > 개발자 옵션 >버그 신고로 이동하여 버그 신고 유형을 선택하고 생성된 보고서 공유
2. Android Emulato에서 버그 신고 캡처
  - 확장 컨트롤을 열고 버그 신고를 선택한 다음 관련 세부 정보와 함께 보고서를 저장
3. ADB (Android Debug Bridge)를 사용하여 버그 신고 캡처
  - 터미널에서 adb bugreport /path/to/save/bugreport를 실행하거나, adb ‑s<device_serial_number> bugreport로 특정 기기 지정

## 실전 질문
Q) Logcat을 사용하여 개발 환경에서 예외를 디버깅하는 것과 Firebase Crashlytics와 같은 도구를 사용하여 프로덕션 환경에서 예외를 처리하는 것의 차이점은 무엇인가요? 또한, Logcat과 같은 로컬 환경에서 추적된 예외랑 프로덕션에서 추적된 예외를 각각 어떻게 해결하시나요?

Logcat을 사용하여 개발 환경에서 예외를 디버깅하는 것과 Firebase Crashlytics와 같은 도구를 사용하여 프로덕션 환경에서 예외를 처리하는 것의 차이점

- Logcat : 개발 중 내 손안의 기기·에뮬레이터 한 대에서, 실시간으로 전체 로그와 스택트레이스를 확인
- Firebase Crashlytics : 출시된 앱을 쓰는 수천~수백만 명의 실제 기기에서 발생한 크래시를 서버로 수집·집계

Logcat과 같은 로컬 환경에서 추적된 예외랑 프로덕션에서 추적된 예외를 각각 어떻게 해결

- Logcat : 안 고치고 뭐해.
- 프로덕션에서 추적된 예외 : 재현 방식 확인 가능 여부에 따라 릴리즈 일정에 따라 혹은 핫픽스 대응

## 💡관련 질문

- [버그 리포트 캡처하기](https://github.com/android-afterhours/2026-android-tech-book-study/issues/117)