### 1줄 요약
기존의 멀티 스레드 기법과 그 한계를 설명합니다. 코루틴이 스레드 블록킹을 대비하는 방법과 함께 경량 스레드라 논해지는 이유를 설명합니다.


### 1장 요약 [page 57-58]

1. JVM 상에서 실행되는 코틀린 애플리케이션은 실행 시 메인 스레드를 생성하고 메인 스레드를 사용해 코드를 실행한다.

    [이슈]
    * [[1장] JVM 개념과 역할](https://github.com/android-afterhours/2026-android-tech-book-study/issues/5)
    * [[1장] 사용자 스레드와 데몬 스레드](https://github.com/android-afterhours/2026-android-tech-book-study/issues/6)

2. 단일 스레드 애플리케이션은 한 번에 하나의 작업만 수행할 수 있으며, 복잡한 작업이나 네트워크 요청 들리 있으면 응답성이 떨어질 수 있다. 


3. 멀티 스레드 프로그래밍을 사용하면 여러 작업을 동시에 실행할 수 있어서 단일 스레드 프로그래밍을 사용할 때의 문제를 해결할 수 있다.

    [이슈]
    * [[1장] 단일 스레드, 멀티 스레드, 코루틴 예제 코드](https://github.com/android-afterhours/2026-android-tech-book-study/issues/1)

4. 직접 Thread 클래스를 상속해 스레드를 생성하고 관리할 수 있으나 생성된 스레드의 재사용이 어려워 리소스의 낭비를 일으킨다.


5. Executor 프레임웍은 스레드풀을 사용해 스레드의 생성과 관리를 최적화하고 스레드 재사용을 용이하게 했다.


6. Executor 프레임웍을 비롯한 기존의 멀티 스레드 프로그래밍 방식들은 스레드 블로킹 문제를 근본적으로 해결하지 못한다.

    [이슈]
    * [[1장] 작업 복잡도에 따른 스레드 블로킹 문제 ](https://github.com/android-afterhours/2026-android-tech-book-study/issues/2)
[코틀린-코루틴의-정석](https://github.com/android-afterhours/2026-android-tech-book-study/issues?q=is%3Aissue%20state%3Aclosed%20label%3A%EC%BD%94%ED%8B%80%EB%A6%B0-%EC%BD%94%EB%A3%A8%ED%8B%B4%EC%9D%98-%EC%A0%95%EC%84%9D)

7. 스레드 블로킹은 스레드가 작업을 기다리면서 리소스를 소비하지만 아무 일도 하지 않는 상태를 말한다.

    [이슈]
    * [[1장] 스레드 블로킹 예제 코드](https://github.com/android-afterhours/2026-android-tech-book-study/issues/8)

8. 코루틴은 스레드 블로킹 문제 해결을 위해 등장했다. 코루틴은 필요할 때 스레드 사용 권한을 양보하고 일시 중단하며, 다른 작업이 스레드를 사용할 수 있게 한다.

    [이슈]
    * [[[1장] 코루틴 스캐줄러의 코루틴 배치 기준](https://github.com/android-afterhours/2026-android-tech-book-study/issues/3)

9. 일시 중단 후 재개된 코루틴은 재개 시점에 사용할 수 있는 스레드에 할당돼 실행된다.

    [이슈]
    * [[1장] 동시성과 병렬성](https://github.com/android-afterhours/2026-android-tech-book-study/issues/7)

10. 코루틴은 스레드와 비교해 생성과 전환 비용이 적게 들고 스레드에 자유롭게 뗐다 붙였다 할 수 있어 경량 스레드라고 불린다.

    [이슈]
    * [[1장] 코루틴이 경량 스레드인 이유](https://github.com/android-afterhours/2026-android-tech-book-study/issues/9)

11. 코루틴을 사용하면 스레드 블로킹 없이 비동기적으로 작업을 처리할 수 있으며, 이를 통해 애플리케이션의 응답성을 크게 향상시킬 수 있다
