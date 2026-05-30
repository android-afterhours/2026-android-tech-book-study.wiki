<blockquote>
<p>Q) Application 클래스의 목적은 무엇이고, 생명주기 및 리소스 관리 측면에서 Activity와는 어떻게 다른가요?</p>
</blockquote>
<hr>
<h3>1. Application 클래스의 목적</h3>
<p>Application 클래스는 <strong>앱 프로세스의 진입점</strong>이자 <strong>전역 상태를 관리하는 단일 컨테이너</strong>입니다. 앱이 실행될 때 가장 먼저 생성되며, Activity·Service·BroadcastReceiver 등 모든 컴포넌트보다 앞서 초기화됩니다.</p>
<p>주요 역할은 다음과 같습니다.</p>
<ul>
<li><strong>전역 초기화</strong>: Firebase, 분석 도구, 로깅 라이브러리(Timber), 네트워크 클라이언트 등 앱 전반에서 사용되는 의존성을 앱 시작 시 한 번만 초기화</li>
<li><strong>의존성 주입 진입점</strong>: Hilt(<code>@HiltAndroidApp</code>), Dagger 같은 DI 프레임워크의 루트 컴포넌트 설정</li>
<li><strong>전역 Context 제공</strong>: 앱 생명주기 전체에 걸쳐 살아있는 Application Context를 제공</li>
</ul>
<hr>
<h3>2. 생명주기 측면의 차이</h3>

구분 | Application | Activity
-- | -- | --
생성 시점 | 앱 프로세스 시작 시 | 화면 진입 시마다
인스턴스 수 | 프로세스당 단 1개 | 화면마다 N개
수명 | 프로세스 종료 시까지 | 사용자 이탈·구성 변경 시 파괴
주요 콜백 | onCreate() (1회) | onCreate, onStart, onResume, onPause, onStop, onDestroy
재생성 | 거의 없음 | 화면 회전·언어 변경 등으로 빈번


<ul>
<li>Application의 <code>onTerminate()</code>는 에뮬레이터에서만 호출되므로 <strong>실기기에서는 신뢰할 수 없습니다</strong>. [ <a href="https://developer.android.com/reference/android/app/Application#onTerminate()">공식 문서</a> ]</li>
<li>Activity는 화면 단위로 반복 생성·파괴되므로 일시적 UI 상태를 다루는 반면, Application은 앱이 살아있는 동안 유지되는 영속적 상태를 다룹니다.</li>
</ul>
<hr>
<h3>3. 리소스 관리 측면의 차이</h3>
<p><strong>Application 클래스</strong></p>
<ul>
<li>앱 전역에서 <strong>공유되어야 하는 리소스</strong>(DB 인스턴스, OkHttp 클라이언트, 분석 SDK 등) 초기화에 적합</li>
<li><strong>주의</strong>: <code>onCreate()</code>에 무거운 작업을 넣으면 <strong>콜드 스타트가 지연</strong>되므로 지연 초기화·백그라운드 초기화 전략 필요</li>
</ul>
<p><strong>Activity 클래스</strong></p>
<ul>
<li>화면 단위 리소스(View, ViewBinding, Listener, Subscription 등) 관리</li>
<li><code>onPause</code>/<code>onStop</code>/<code>onDestroy</code>에서 명시적으로 해제하지 않으면 누수 발생</li>
</ul>
<p><strong>Context 사용 시 주의점</strong></p>
<ul>
<li><strong>Application Context</strong>: UI(Dialog, Inflater, Theme)에 사용하면 테마가 깨지거나 동작이 어긋날 수 있음 → UI 외 전역 작업에 사용</li>
<li><strong>Activity Context</strong>: UI 작업에 적합하지만, 싱글톤·정적 필드에 보관하면 <strong>메모리 누수</strong>의 주범</li>
</ul>
<hr>
<h3>4. 한 줄 요약</h3>
<blockquote>
<p>Application은 <strong>프로세스 수명 동안 단 한 번만 생성되는 전역 초기화·리소스 관리의 진입점</strong>이고, Activity는 <strong>화면 단위로 반복 생성·파괴되는 UI 컨트롤러</strong>입니다. 그래서 전역 공유 자원은 Application이 맡고, 화면 단위 자원은 Activity가 맡습니다.</p>
</blockquote>
<!-- notionvc: 6947113a-3883-48ef-aaa0-08ee921f3c9c -->> Q) Application 클래스의 목적은 무엇이고, 생명주기 및 리소스 관리 측면에서 Activity와는 어떻게 다른가요?
> 

---

### 1. Application 클래스의 목적

Application 클래스는 **앱 프로세스의 진입점**이자 **전역 상태를 관리하는 단일 컨테이너**입니다. 앱이 실행될 때 가장 먼저 생성되며, Activity·Service·BroadcastReceiver 등 모든 컴포넌트보다 앞서 초기화됩니다.

주요 역할은 다음과 같습니다.

- **전역 초기화**: Firebase, 분석 도구, 로깅 라이브러리(Timber), 네트워크 클라이언트 등 앱 전반에서 사용되는 의존성을 앱 시작 시 한 번만 초기화
- **의존성 주입 진입점**: Hilt(`@HiltAndroidApp`), Dagger 같은 DI 프레임워크의 루트 컴포넌트 설정
- **전역 Context 제공**: 앱 생명주기 전체에 걸쳐 살아있는 Application Context를 제공

---

### 2. 생명주기 측면의 차이

| 구분 | Application | Activity |
| --- | --- | --- |
| 생성 시점 | 앱 프로세스 시작 시 | 화면 진입 시마다 |
| 인스턴스 수 | 프로세스당 **단 1개** | 화면마다 N개 |
| 수명 | 프로세스 종료 시까지 | 사용자 이탈·구성 변경 시 파괴 |
| 주요 콜백 | `onCreate()` (1회) | `onCreate`, `onStart`, `onResume`, `onPause`, `onStop`, `onDestroy` |
| 재생성 | 거의 없음 | 화면 회전·언어 변경 등으로 빈번 |
- Application의 `onTerminate()`는 에뮬레이터에서만 호출되므로 **실기기에서는 신뢰할 수 없습니다**. [ [[공식 문서](https://developer.android.com/reference/android/app/Application#onTerminate())](https://developer.android.com/reference/android/app/Application#onTerminate()) ]
- Activity는 화면 단위로 반복 생성·파괴되므로 일시적 UI 상태를 다루는 반면, Application은 앱이 살아있는 동안 유지되는 영속적 상태를 다룹니다.

---

### 3. 리소스 관리 측면의 차이

**Application 클래스**

- 앱 전역에서 **공유되어야 하는 리소스**(DB 인스턴스, OkHttp 클라이언트, 분석 SDK 등) 초기화에 적합
- **주의**: `onCreate()`에 무거운 작업을 넣으면 **콜드 스타트가 지연**되므로 지연 초기화·백그라운드 초기화 전략 필요

**Activity 클래스**

- 화면 단위 리소스(View, ViewBinding, Listener, Subscription 등) 관리
- `onPause`/`onStop`/`onDestroy`에서 명시적으로 해제하지 않으면 누수 발생

**Context 사용 시 주의점**

- **Application Context**: UI(Dialog, Inflater, Theme)에 사용하면 테마가 깨지거나 동작이 어긋날 수 있음 → UI 외 전역 작업에 사용
- **Activity Context**: UI 작업에 적합하지만, 싱글톤·정적 필드에 보관하면 **메모리 누수**의 주범

---

### 4. 한 줄 요약

> Application은 **프로세스 수명 동안 단 한 번만 생성되는 전역 초기화·리소스 관리의 진입점**이고, Activity는 **화면 단위로 반복 생성·파괴되는 UI 컨트롤러**입니다. 그래서 전역 공유 자원은 Application이 맡고, 화면 단위 자원은 Activity가 맡습니다.
>