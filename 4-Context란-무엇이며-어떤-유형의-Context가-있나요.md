### 실전 질문

#### 안드로이드 애플리케이션에서 올바른 유형의 Context를 사용하는 것이 왜 중요하며, Activity Context에 대해 오랜 참조를 유지하는 것은 잠재적으로 어떤 문제를 발생시킬 수 있나요?

##### Context의 종류

1. Application Context
- 앱 전체에서 사용할 수 있는 Context로, 애플리케이션이 살아있는 동안 유지

2. Activity Context
- 특정 Activity에 바인딩된 Context. UI 요소 및 컴포넌트 실행에 적합
- 액티비티 수명에 묶임.

3. Service Context
- Service에서 사용되는 Context로, 백그라운드 작업에 적합

4. BroadcastReceiver Context