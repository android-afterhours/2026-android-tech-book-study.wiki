# Looper, Handler, HandlerThread

> 스레드를 관리하고 비동기 통신을 처리하기 위해 함께 작동하는 컴포넌트

## Looper

스레드를 살아있게 유지하여 메시지 또는 작업 큐를 순차적으로 처리하는 안드로이드 스레딩 모델의 일부

- 목적
  - 메시지 큐를 지속적으로 모니터링하고 메시지나 작업을 적절한 핸들러에 가져와 디스패치 한다.
- 사용법
  - 메시지를 처리하는 모든 스레드에는 Looper가 필요하다.메인 스레드에는 자동으로 Looper가 있지만, 워커 스레드의 경우 명시적으로 준비해야 한다.
- 초기화
  - Looper.prepare()를 사용하여 스레드에 Looper를 연결하고 Looper.loop()를 사용하여 루프를 시작한다.

## Handler

스레드의 메시지 큐 내에서 메시지나 작업을 보내고 처리하는데에 Looper와 함께 작동

- 목적
  - 한 스레드에서 다른 스레드로 작업이나 메시지를 전달한다.(가령, 백그라운드 스레드에서 UI 업데이트)
- 동작
  - Handler가 생성될 때, 생성된 스레드 및 해당 스레드의 Looper에 연결된다. Handler로 전송된 작업은 해당 스레드에서 처리된다.

## HandlerThread

내장된 Looper를 가진 특수한 Thread, 작업 또는 메시지 큐를 처리할 수 있는 백그라운드 스레드를 생성하는 과정을 단순화

- 목적
  - 자체 Looper를 가진 워커 스레드를 생성하여 해당 스레드에서 작업을 순차적으로 처리할 수 있도록 한다.
- 생명주기
  - start()로 HandlerThread를 시작한 다음 getLooper()를 사용하여 Looper를 얻는다. 리소스를 해제하려면 항상 quit() 또는 quitSafely()를 사용하여 Looper를 종료해야 한다.

### 주요 차이점 및 관계

1. Looper: 메시지 처리의 중추이며, 스레드를 살아있게 유지하고 메시지 큐를 처리한다.
2. Handler: Looper와 상호 작용하여 메시지와 작업을 큐에 넣거나 처리한다.
3. HandlerThread: 자동 Looper 설정으로 백그라운드 스레드 생성을 단순화한다.

### 사용 사례

• Looper: 메인 스레드 또는 워커 스레드에서 연속적인 메시지 큐를 관리하는 데 사용된다.
• Handler: 스레드 간 통신(가령, 백그라운드 스레드에서 UI 업데이트)에 이상적이다.
• HandlerThread: 데이터 처리나 네트워크 요청과 같이 전용 스레드가 필요한 백그라운드 작업에 적합하다.

## 실전 질문

Q) Handler는 Looper와 어떻게 작동하여 스레드 간 통신을 용이하게하며, Handler의 일반적인 사용 사례를 말씀해주세요.

Handler는 Looper와 어떻게 작동하여 스레드 간 통신을 용이하게 하는지

- Handler는 생성될 때 특정 스레드의 Looper(와 MessageQueue)에 바인딩된다. 
그래서 아무 스레드에서나 post()/sendMessage()로 작업을 넣으면, 그건 Handler가 묶인 스레드의 MessageQueue로 들어가고, 그 스레드의 Looper.loop()가 꺼내 실행한다. 
즉 넣는 스레드와 실행되는 스레드가 분리되고, MessageQueue가 여러 스레드의 요청을 한 줄로 세워주니 락 없이도 안전하게 작업을 넘길 수 있다.

Handler의 일반적인 사용 사례

- 백그라운드 스레드에서 UI 업데이트(`Handler(Looper.getMainLooper()).post { ... }`), `postDelayed()`를 이용한 지연·반복 스케줄링(타임아웃, 디바운스, 주기적 갱신)

Q) HandlerThread란 무엇이며, Looper.prepare()를 사용하여 수동으로 스레드를 생성하는 것과 비교하여 백그라운드 스레드 관리를 어떻게 단순화하나요?

HandlerThread란 무엇

- 자체 Looper를 내장한 Thread. 시작하면 내부에서 Looper.prepare()와 Looper.loop()가 실행, "메시지 큐를 가진 백그라운드 스레드"를 손쉽게 만들 수 있음

Looper.prepare()를 사용하여 수동으로 스레드를 생성하는 것과 비교하여 백그라운드 스레드 관리를 어떻게 단순화하는지

- prepare()·loop() 보일러플레이트를 자동화 / HandlerThread.getLooper()는 Looper가 준비될 때까지 안전하게 블로킹하고 반환하여 경쟁 조건을 없앰 / 깔끔한 생명주기 관리를 제공

## 💡관련 질문

- [HandlerThread 와 Coroutine](https://github.com/android-afterhours/2026-android-tech-book-study/issues/113)
- [Coroutine에서 withContext(Dispatchers.Main)](https://github.com/android-afterhours/2026-android-tech-book-study/issues/118)
