# ANR 개념 

ANR (Application Not Responding)은 **앱의 메인 스레드 (UI 스레드)가 너무 오랫동안, 통상적으로 5초 이상 차단될 때 발생**하는 안드로이드의 시스템 오류입니다. 

ANR이 발생하면 안드로이드는 사용자에게 앱을 닫거나 응답을 대기하도록 안내합니다. 이는 사용자 경험을 저하시키며, 다음과 같은 다양한 요인에 의해 발생할 수 있습니다. 

- 메인 스레드에서 5초 이상 걸리는 무거운 작업 
- 장시간 실행되는 네트워크, 데이터베이스 등의 I/O 작업 
- UI 스레드 차단 작업 (UI 스레드에서의 동기 작업 등) 

# ANR 예방법 

- 무거운 작업을 메인 스레드 밖으로 이동 
- 백그라운드에서 실행되어야 하는 장기 작업은 WorkManager 사용하기 
- 페이징 등으로 데이터 조회 최적화 
- 구성 변경 시 UI 작업 최소화 
- 안드로이드 스튜디오로 모니터링 및 프로파일링 
- UI 스레드 블로킹 피하기 
- 가벼운 지연 작업에 Handler 사용 

# 관련 질문 

- [android.os.MessageQueue.nativePollOnce ANR](https://github.com/android-afterhours/2026-android-tech-book-study/issues/95)
- [ANR 예방 방법 - 불필요한 UI 렌더링 추가 설명 요청](https://github.com/android-afterhours/2026-android-tech-book-study/issues/99)
- [UI 렌더링 최적화를 하는 방법](https://github.com/android-afterhours/2026-android-tech-book-study/issues/100)

