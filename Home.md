## 🔄 스터디 운영 방식

- **주기**: 1 ~ 2주 단위로 책을 읽는다
- **역할**: 한 사람씩 돌아가면서 리딩자를 맡는다
- **질문 등록**: 스터디원은 토요일까지 이슈에 질문 업로드
  - ex. 스레드 블로킹에 대한 개념 및 예제 코드가 있었으면 좋겠어요
  - ex. joinAll()을 구체적으로 어떤 상황에서 쓰면 좋을지, 구체적인 예시가 있었으면 좋겠어요!
- **답변 작성**: 리딩자는 목요일까지 이슈에 답변 달기
  - 스터디원은 답변 미리 확인 후 추가 질문 가능
- **스터디 진행**: 목요일 8시 30분 ~ 9시 30분 디스코드
  - 이슈 답변을 함께 읽으며 이해되면 **close**, 그렇지 않으면 **stuck** 처리
  - Stuck 항목은 추가 답변 후 주기적으로 모아서 close 여부 확인
- **정리**: 스터디 종료 후, 리딩자는 이슈 답변을 포함해 위키에 챕터 요약 작성

### 🕐 일정 예외 처리
* 수요일로 변경 가능
  * 당일 불참 통보 → 커피 쏘기 ☕
  * 화요일까지 통보 → OK ✅

## 💡 참고 Tip: 이슈 질문 및 답변 방법

### 질문 예시

#### Q. 개념 설명 요구

> - [CoroutineContext.Key 동반 객체](https://github.com/android-afterhours/2026-android-tech-book-study/issues/32): 자바의 static과 다르게 코틀린의 동반 객체가 갖는 특징 정리 요청
> - [ReentrantLock 개념 설명](https://github.com/android-afterhours/2026-android-tech-book-study/issues/70): ReentrantLock 설명 요청

처음 보는 용어, 혹은 알고 있던 내용이더라도 한번 더 부연 설명을 요청합니다. 

#### Q. 글로만 적혀있는 기술에 대한 사용법 요구

#### Q. 예제 코드에 대한 설명

> - [SupervisorJob를 통한 예외 전파 제한 관련](https://github.com/android-afterhours/2026-android-tech-book-study/issues/49): 두 예제 코드 차이점 요청

#### Q. 문단 문맥 이해

> - [작업 복잡도에 따른 스레드 블로킹 문제](https://github.com/android-afterhours/2026-android-tech-book-study/issues/2): 예시 요청
> - [Job 객체가 꼭 코루틴이 아닐 수 있다 부연 설명](https://github.com/android-afterhours/2026-android-tech-book-study/issues/45): 문장에 대한 추가 설명 및 예시 요청

책에 나와있는 문장이 이해가 가지 않는 경우 한번 더 부연 설명을 요청합니다. 

#### Q. 코드에 대한 분석 요구 (주로 JDK 구현 방식에 대한 상세 설명)
> - [runBlocking 의 작동원리](https://github.com/android-afterhours/2026-android-tech-book-study/issues/40): 작동 원리 요청
> - [CoroutineContext가 각 구성요소를 key-value 쌍으로 관리하는 원리](https://github.com/android-afterhours/2026-android-tech-book-study/issues/31): 내부 구조 요청

언급된 방식에 대한 내부 코드 분석을 요청 합니다. 

#### Q. 관련 기술 사용 예제 요구
> - [스레드 블로킹 예제 코드](https://github.com/android-afterhours/2026-android-tech-book-study/issues/8): 스레드가 블로킹이 되는 예제 코드 요청
> - [CoroutineExceptionHandler vs try-catch](https://github.com/android-afterhours/2026-android-tech-book-study/issues/53): 사용 패턴 요청
> - [코루틴 실행 시작을 지연시켜야 하는 경우](https://github.com/android-afterhours/2026-android-tech-book-study/issues/22): 실무 예제 요청
> - [SupervisorJob 잘못 사용한 예시](https://github.com/android-afterhours/2026-android-tech-book-study/issues/54): 책 언급된 내용 이외의 잘못 사용한 예시 추가 요청

기술에 대한 안드로이드 실무 사용 예시 및 예제 코드 추가로 요청합니다. 
문제가 되는 코드에 대해서도 요청 하는 경우도 많습니다. 

### 답변 방법
- 구글링을 통한 기술 블로그 참고
- 공식 문서 확인
- 실제로 코드를 작성하여 해결
- JDK 내부 구현을 확인하여 해결
- AI의 도움을 받아도 좋으나, **증명할 수 있는 자료 포함**
