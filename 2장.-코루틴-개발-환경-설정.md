### 1줄 요약
코루틴을 실행할 수 있는 기본 함수 및 실행되고 있는 코루틴을 식별하는 방법에 대해 간략히 설명합니다.


### 2장 요약 [page 83-84]

1. 코틀린은 언어 레벨에서 코루틴을 지원하지만 저수준 API만을 지원한다.

2. 실제 개발에 필요한 고수준 API는 코루틴 라이브러리(kollnx.coroutines)를 통 해 제공받을 수 있다.

3. runBlocking 함수나 launch 함수를 사용해 코루틴을 실행할 수 있다.

4. 현재 실행 중인 스레드의 이름은 Thread.cureatThead().nane을 통해 출럭할 수 있다.

5. JVM의 VM options에 -Dkotlinx.coroutines.debug를 추가하면 스레드의 이름을 출력할 때 코루틴의 이름을 추가로 출력할 수 있다.

6. CoroutineName 객체를 통해 코루틴의 이름을 지정할 수 있다.

    [이슈]
    * [[2장] 안드로이드 스튜디오에서의 코루틴 이름 출력하기](https://github.com/android-afterhours/2026-android-tech-book-study/issues/4)