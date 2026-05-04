### 실전 질문

#### 안드로이드 애플리케이션에서 올바른 유형의 Context를 사용하는 것이 왜 중요하며, Activity Context에 대해 오랜 참조를 유지하는 것은 잠재적으로 어떤 문제를 발생시킬 수 있나요?

##### 올바른 Context 사용이 중요한 이유

Context는 리소스 접근, 시스템 서비스 호출, UI 작업의 진입점이지만, 종류마다 수명과 역할이 다르기 때문에 용도에 맞게 골라 써야 합니다. 

**Context의 종류**

1. **Application Context**
- 앱 전체에서 사용할 수 있는 Context로, 애플리케이션이 살아있는 동안 유지
- 라이브러리 초기화, 싱글톤처럼 UI 생명주기와 무관하 장기 작업에 적합

2. **Activity Context**
- 특정 Activity에 바인딩된 Context. 레이아웃 인플레이션, 다이얼로그 표시처럼 테마 및 윈도우가 필요한 UI 작업에 적합
- 액티비티 수명에 묶임.

3. **Service Context**
- Service에서 사용되는 Context로, 백그라운드 작업에 적합

4. **BroadcastReceiver Context**
- 시스템이나 앱이 전송한 브로드캐스트를 수신할 때 전달되는 Context
- 매우 짧은 시간 동안만 유효. UI 작업 불가

5. **ContextWrapper**
- Context를 감싸서 동작을 위임하거나 일부만 바꿀 수 있게 해주는 클래스

또한 Context는 메인 스레드용으로 설계되어 있어 백그라운드 스레드에서 UI 관련 작업에 쓰면 크래시나 스레딩 문제가 발생할 수 있고, 이미 소멸된 컴포넌트의 Context에 접근하면 리소스가 사라진 상태이므로 `WindowLeaked` 같은 예외나 예기치 못한 동작으로 이어질 수 있습니다. 

##### Activity Context를 오래 참조할 때의 문제

가장 큰 문제는 메모리 누수입니다. 액티비티는 뷰 계층 전체를 끌고 다니는 무거운 객체인데, 다음과 같은 경우 onDestroy() 이후에도 GC가 회수하지 못합니다.

- static 필드나 싱글톤이 Activity Context를 보관
- 내부 클래스(Handler, Runnable, 익명 리스너)가 외부 액티비티를 암묵적으로 참조
- 리스너·옵저버를 등록한 뒤 onDestroy()에서 해제하지 않음

이렇게 죽은 액티비티가 메모리에 잔존하면, 화면 회전을 반복할수록 사본이 쌓여 결국 OutOfMemoryError로 이어질 수 있습니다. 또한 소멸된 액티비티의 Context로 UI를 갱신하려 하면 런타임 예외가 발생하기도 합니다.

## 관련 이슈

- [Viewmodel 에서의 Context 사용](https://github.com/android-afterhours/2026-android-tech-book-study/issues/75)
