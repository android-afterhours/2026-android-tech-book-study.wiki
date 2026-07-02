구성 변경(화면 회전, 테마 변경, 글꼴 크기 조정, 언어 변경 등)이 발생하면, 
시스템은 새 구성을 리소스에 반영하기 위해 **현재 Activity를 종료하고 다시 생성**합니다.
 
## 기본 동작
 
1. **Activity 종료 및 재시작** — `onPause()` → `onStop()` → `onDestroy()`가 순차 호출된 뒤, 다시 `onCreate()`부터 시작됩니다.
2. **리소스 다시 로드** — 새 구성에 맞는 리소스(레이아웃, 드로어블, 문자열 등)를 다시 불러옵니다.
3. **데이터 손실 방지** — `onSaveInstanceState()` / `onRestoreInstanceState()` 또는 ViewModel로 상태를 저장·복원할 수 있습니다.
## 재생성을 유발하는 구성 변경
 
- **화면 회전** — 세로/가로 전환으로 레이아웃 재로드
- **다크/라이트 테마 변경** — 색상·스타일 리소스 재로드
- **글꼴 크기 변경** — 텍스트 리소스 재로드
- **언어 변경** — 현지화된 문자열 등 재로드
## Activity 재생성 피하기 — `android:configChanges`
 
매니페스트의 `<activity>`에 `android:configChanges` 속성을 추가하면, 시스템이 Activity를 소멸·재생성하지 않습니다. 대신 **`onConfigurationChanged()`** 가 호출되어, 개발자가 변경 사항을 **수동으로** 처리하게 됩니다. (책임이 개발자에게 위임됨)
 
## 요약
 
기본 동작은 **소멸 → 재생성 → 리소스 재로드**입니다. 데이터는 `onSaveInstanceState()`나 ViewModel로 일시 보존할 수 있고, `android:configChanges`를 쓰면 소멸-재생성을 생략하고 수동 대응할 수 있습니다.
 
---
 
## 실전 질문
 
**Q) 구성 변경으로 인한 Activity 재생성 중 발생하는 데이터 손실을 어떻게 복원·보존하며, UI 상태를 어떻게 복구하나요?**
 
보존 대상에 따라 나눠 씁니다.
 
- **View의 UI 상태 → `onSaveInstanceState`** — `android:id`가 있는 View(EditText 입력값, RecyclerView 스크롤 위치 등)는 `onSaveInstanceState`를 통해 상태를 **스스로 저장·복원**합니다. 개발자가 따로 코드를 짤 필요가 없습니다.
- **화면 데이터 → ViewModel 변수** — 화면 데이터나 진행 중인 상태는 ViewModel의 변수로 관리합니다. 구성 변경에는 **ViewModel이 메모리에 살아남으므로**, 재로딩 없이 그대로 유지됩니다.