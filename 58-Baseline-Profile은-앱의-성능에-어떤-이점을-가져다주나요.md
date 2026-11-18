# Q58
 
> Baseline Profile은 앱의 성능에 어떤 이점을 가져다주나요?
 
 
---
 
### 1. Baseline Profile이란 무엇이고, 어떻게 성능을 향상시키나요?
 
Baseline Profile은 **"앱 시작과 핵심 사용자 흐름에서 쓰이는 클래스·메서드 목록"을 APK/AAB에 담아 보내는 파일**입니다.
 
ART는 이 목록을 보고 **설치 시점에 해당 코드만 미리 기계어로 컴파일(AOT)**해 둡니다. 그래서 첫 실행부터 인터프리터·JIT 단계를 건너뛰고 바로 빠르게 실행됩니다.
 
| 개선되는 것 | 이유 |
| --- | --- |
| 앱 시작 시간 (첫 실행 약 20~30% 개선) | 시작 코드가 이미 기계어 |
| 첫 화면·첫 스크롤의 버벅임(jank) | JIT 컴파일을 기다리지 않음 |
| 런타임 CPU 사용 | JIT 컴파일 작업 자체가 줄어듦 |
 
> 💡 **한 줄 요약**: 원래는 사용하면서 쌓여야 하는 "자주 쓰는 코드 기록"을 개발자가 미리 만들어 보내서, 첫 실행부터 빠르게 만드는 것
 
---
 
### 2. JIT와 AOT의 차이점
 
앱 코드는 빌드하면 **DEX 바이트코드**가 되고, 폰의 ART가 이를 **기계어**로 바꿔 실행합니다. 바꾸는 시점에 따라 나뉩니다.
 
| | JIT (Just-In-Time) | AOT (Ahead-Of-Time) |
| --- | --- | --- |
| 컴파일 시점 | **실행 중**, 자주 쓰이는 코드를 그때그때 | **실행 전** (설치 시 또는 유휴·충전 중) |
| 장점 | 설치가 빠르고 용량을 적게 씀. 실제로 쓰는 코드만 컴파일 | 처음부터 빠름. 실행 중 컴파일 비용 없음 |
| 단점 | 처음엔 느림. 컴파일 자체가 CPU를 씀 | 설치가 느리고 저장 공간을 많이 씀 |
| 비유 | 통역하다가 자주 나오는 문장만 적어 두기 | 공연 전에 대본을 미리 번역 |
 
**안드로이드 버전별 변화**
 
- **Android 5~6**: 설치 시 앱 전체를 AOT → 설치가 느리고 "앱 최적화 중" 화면이 길게 뜸
- **Android 7 이후**: **하이브리드** — 처음엔 인터프리터 + JIT로 실행하면서 자주 쓰는 코드를 **프로파일**로 기록하고, 기기가 유휴·충전 중일 때 그 부분만 AOT
하이브리드 방식의 약점은 **설치 직후·업데이트 직후 첫 실행이 느리다**는 점입니다(아직 기록이 없으니까). Baseline Profile은 이 기록을 미리 만들어 보내서 약점을 없앱니다.
 
---
 
### 3. 실제 Baseline Profile이 동작하는 방식
 
```
[빌드] Macrobenchmark 테스트로 앱을 실제로 실행 → 쓰인 메서드 기록 → baseline-prof.txt
       AGP가 바이너리(baseline.prof)로 변환해 APK에 포함
[설치] Play(또는 ProfileInstaller)가 프로파일을 ART에 전달
       ART(dex2oat)가 목록에 있는 코드만 AOT 컴파일
[실행] 목록의 코드: 처음부터 기계어 / 나머지 코드: 기존처럼 인터프리터 → JIT
```
 
**① 생성** — 손으로 쓰지 않고 테스트 코드로 만듭니다.
 
```kotlin
@get:Rule val rule = BaselineProfileRule()
 
@Test fun generate() = rule.collect(packageName = "com.example.app") {
    pressHome()
    startActivityAndWait()     // 앱 실행
    // 피드 스크롤 등 핵심 사용자 흐름
}
```
 
**② 결과 파일** — 앞 글자는 언제 쓰이는 코드인지를 뜻합니다 (H: 자주 실행 · S: 시작 시 · P: 시작 이후).
 
```
HSPLcom/example/app/MainActivity;->onCreate(Landroid/os/Bundle;)V
```
 
**③ 알아 두면 좋은 점**
 
- **많이 넣을수록 좋은 게 아닙니다.** 전부 넣으면 결국 Android 5~6의 전체 AOT처럼 설치가 느려집니다. → 시작 + 핵심 흐름만
- **코드가 바뀌면 다시 생성합니다.** 맞지 않는 규칙은 무시되고(크래시는 없음), 새 코드는 혜택을 못 받습니다.
- **효과는 측정으로 확인합니다.** Macrobenchmark로 프로파일 없음(`CompilationMode.None()`)과 있음(`Partial(BaselineProfileMode.Require)`)을 release 빌드에서 비교합니다.
- **Startup Profile**(`includeInStartupProfile = true`)을 함께 쓰면 시작에 필요한 클래스를 DEX 앞쪽에 모아 I/O도 줄일 수 있습니다.
---
 
### 4. 실제 예제 — Now in Android
 
Google이 관리하는 샘플 앱 [Now in Android](https://github.com/android/nowinandroid)에서는 이렇게 합니다.
 
**① 모듈 분리** — 앱(`:app`)은 프로파일을 받기만 하고, 생성·측정은 테스트 전용 모듈(`:benchmarks`)이 합니다.
 
```kotlin
// app/build.gradle.kts
dependencies {
    implementation(libs.androidx.profileinstaller)   // Play 외 설치에서도 프로파일 전달
    baselineProfile(projects.benchmarks)             // 프로파일은 :benchmarks에서 받아옴
}
baselineProfile {
    automaticGenerationDuringBuild = false   // 평소 빌드마다 생성하지 않음 (오래 걸림)
    dexLayoutOptimization = true             // Startup Profile로 DEX 배치 최적화
}
```
 
**② 화면(사용자 흐름)별 생성기 4개**
 
| 생성기 | 기록하는 흐름 |
| --- | --- |
| `StartupBaselineProfile` | 앱 실행 (`includeInStartupProfile = true`) |
| `ForYouBaselineProfile` | 실행 → 로딩 대기 → 토픽 3개 선택 → 피드 스크롤 |
| `InterestsBaselineProfile` | 실행 → 관심사 화면 → 목록 스크롤 |
| `BookmarksBaselineProfile` | 실행 → 북마크 화면 |
 
```kotlin
class ForYouBaselineProfile {
    @get:Rule val baselineProfileRule = BaselineProfileRule()
 
    @Test
    fun generate() = baselineProfileRule.collect(PACKAGE_NAME) {
        startActivityAndAllowNotifications()
        forYouWaitForContent()
        forYouSelectTopics(true)
        forYouScrollFeedDownUp()
    }
}
```
 
**③ 고정된 생성 환경** — 항상 같은 에뮬레이터(Gradle Managed Device, Pixel 6 · API 33)로 생성해 로컬과 CI 결과를 맞춥니다 (`useConnectedDevices = false`).
 
**④ CI에서 생성** — 생성된 프로파일 파일은 커밋하지 않고(`generated/`가 .gitignore에 포함), 릴리스 빌드 때 GitHub Actions에서 새로 만듭니다. 매일 밤 도는 워크플로로 생성이 깨지지 않는지도 확인합니다.
 
**⑤ 4가지 조건으로 측정** — `StartupBenchmark`에서 같은 콜드 스타트를 20번씩 비교합니다.
 
| 모드 | 의미 |
| --- | --- |
| `None()` | 미리 컴파일 없음 (설치 직후 첫 실행) |
| `Partial(Disable)` | 사용하면서 쌓인 프로파일만 |
| `Partial(Require)` | **Baseline Profile 적용** |
| `Full()` | 전체 AOT (참고용 상한선) |
 
시작 시간뿐 아니라 **JIT 컴파일 시간**과 **클래스 초기화 시간**도 지표로 측정해, 프로파일 적용 후 이 값들이 줄어드는지 확인합니다.
 
#### 📂 예제 속 동작 함수들은 어떻게 구현되어 있나?
 
UI Automator로 화면을 사람처럼 조작합니다. 앱의 `testTag`를 리소스 ID로 노출해 두고(`testTagsAsResourceId = true`), 테스트에서 `By.res("...")`로 찾습니다.
 
```kotlin
// 앱 실행 + 알림 권한은 셸 명령으로 허용
fun MacrobenchmarkScope.startActivityAndAllowNotifications() {
    startActivityAndWait()
    allowNotifications()
}
 
fun MacrobenchmarkScope.allowNotifications() {
    if (SDK_INT >= TIRAMISU) {
        device.executeShellCommand("pm grant $packageName ${permission.POST_NOTIFICATIONS}")
    }
}
```
 
```kotlin
// 로딩 휠 사라짐 → 토픽 영역 등장 → 아이템 생길 때까지 대기
fun MacrobenchmarkScope.forYouWaitForContent() {
    device.wait(Until.gone(By.res("loadingWheel")), 5_000)
    val obj = device.waitAndFindObject(By.res("forYou:topicSelection"), 10_000)
    obj.wait(untilHasChildren(), 60_000)
}
```
 
```kotlin
// 토픽 3개 클릭. 이미 체크돼 있으면 해제 후 재체크(반복 실행 때도 체크 코드가 실행되도록)
fun MacrobenchmarkScope.forYouSelectTopics(recheckTopicsIfChecked: Boolean = false) {
    val topics = device.findObject(By.res("forYou:topicSelection"))
    var index = 0
    var visited = 0
 
    while (visited < 3) {
        val topic = topics.children[index % topics.childCount]
        val topicCheckIcon = topic.findObject(By.checkable(true))
        if (topicCheckIcon == null) { index++; continue }   // 화면 밖이면 건너뜀
 
        when {
            !topicCheckIcon.isChecked -> { topic.click(); device.waitForIdle() }
            recheckTopicsIfChecked -> repeat(2) { topic.click(); device.waitForIdle() }
        }
        index++
        visited++
    }
}
```
 
```kotlin
// 피드를 아래로 fling → 다시 위로
fun MacrobenchmarkScope.forYouScrollFeedDownUp() {
    val feedList = device.findObject(By.res("forYou:feed"))
    device.flingElementDownUp(feedList)
}
 
fun UiDevice.flingElementDownUp(element: UiObject2) {
    element.setGestureMargin(displayWidth / 5)   // 가장자리 시스템 제스처 오작동 방지
    element.fling(Direction.DOWN)
    waitForIdle()
    element.fling(Direction.UP)
}
```
 
 
---
 
### 참고 자료
 
- [Baseline Profiles 개요 — Android Developers](https://developer.android.com/topic/performance/baselineprofiles/overview)
- [Baseline Profiles 생성 — Android Developers](https://developer.android.com/topic/performance/baselineprofiles/create-baselineprofile)
- [ART JIT 컴파일러 — Android Source](https://source.android.com/docs/core/runtime/jit-compiler)
- [Now in Android — benchmarks 모듈](https://github.com/android/nowinandroid/tree/main/benchmarks)
### 관련 질문
- [[Q59] Baseline Proflie 고려사항](https://github.com/android-afterhours/2026-android-tech-book-study/issues/163)
 