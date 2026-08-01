## 📚 챕터 요약

- 접근성은 시각·청각·신체 장애가 있는 사용자를 포함해 모두가 앱을 쓸 수 있도록 보장하는 것
- 콘텐츠 설명: 버튼·이미지·아이콘 등 상호작용/정보 제공 요소에 `android:contentDescription`, 장식용이면 `null` 또는 `IMPORTANT_FOR_ACCESSIBILITY_NO`로 스크린 리더가 무시하게 한다.
- 동적 글꼴: 텍스트 크기는 sp 단위 → 기기 설정의 글꼴 크기 환경설정을 자동 반영.
- 포커스·탐색: `android:nextFocusDown` / `nextFocusUp` 등으로 키보드·D‑패드 사용자의 논리적 탐색 경로 정의. 커스텀 뷰·다이얼로그·양식에서 특히 사용
- 색상 대비: 저시력·색맹 사용자를 위해 텍스트/배경 대비 확보.
- 커스텀 뷰: `AccessibilityDelegate` 구현 + `onInitializeAccessibilityNodeInfo()` 재정의로 역할(className)·텍스트·액션(ACTION_CLICK)을 스크린 리더에 노출.
- 테스트: TalkBack, Accessibility Scanner, Layout Inspector.

## 🎯 실전 질문

> 동적인 글꼴 사이즈를 지원하기 위한 모범 사례는 무엇이고, 텍스트 크기에 dp 단위보다 sp 단위를 사용하는 것이 선호되는 이유는 무엇인가요?

- sp는 기기 설정의 사용자 글꼴 크기 환경설정까지 반영하는 단위이고, dp는 화면 밀도만 반영하기 때문
- 텍스트에 dp를 쓰면 사용자가 시스템에서 글자를 키워도 앱만 그대로여서 저시력 사용자를 배제하게 됨

> 개발자는 보조 기술에 의존하는 사용자를 위해 적절한 포커스 관리 및 탐색을 어떻게 보장할 수 있으며, 접근성 문제를 테스트하는 데 도움이 되는 안드로이드 도구에는 어떤 것이 있나요?

- `nextFocus*` 속성으로 논리적 탐색 경로를 정의
- 커스텀 뷰는 `AccessibilityDelegate`로 역할, 상태, 액션 노출
- 접근성 테스트 시 TalkBack·Accessibility Scanner·Layout Inspector 도구 사용

## 보조 자료

### 콘텐츠 설명

<img width="200" alt="image" src="https://github.com/user-attachments/assets/1adf92e6-398b-415f-8d3c-e3b717aed0e2" />

<img width="200" alt="image" src="https://github.com/user-attachments/assets/5a0f4690-c28c-4195-af26-5b40b1b67f75" />

<img width="200" alt="image" src="https://github.com/user-attachments/assets/39c3f124-77db-4667-95d5-7e81d87578c6" />

<img width="500" alt="image" src="https://github.com/user-attachments/assets/e54ad7f3-c4f0-405f-bab9-c5197cd5fa5c" />

### 동적 글꼴

<img width="500" alt="image" src="https://github.com/user-attachments/assets/0e9209b0-3b2b-4c67-aa63-ed850f09b6f9" />

<img width="500" alt="image" src="https://github.com/user-attachments/assets/3e229cc7-696c-4305-98ae-320baf6e7d12" />

### 키보드 탐색

<img width="372" alt="image" src="https://github.com/user-attachments/assets/378968e2-4bef-4e66-96be-30919217e4be" />

### 색상 대비

<img width="200" alt="image" src="https://github.com/user-attachments/assets/d276237b-2ada-4ca7-9332-75531ca198e1" />

### 커스텀뷰 설정

<img width="200" alt="image" src="https://github.com/user-attachments/assets/54e31489-8589-42b8-a032-3defedcac1bd" />

<img width="200" alt="image" src="https://github.com/user-attachments/assets/69e0a179-3319-4b8e-ae46-b9c621bfd1d1" />

---

## 🤔 관련 질문

- [접근성 스캐너 도구](https://github.com/android-afterhours/2026-android-tech-book-study/issues/121)

---

## 🔗 관련 링크

- [더욱 접근성 높은 앱 만들기](https://developer.android.com/guide/topics/ui/accessibility/apps?hl=ko) 
- [앱 접근성 향상 원칙](https://developer.android.com/guide/topics/ui/accessibility/principles)
- [앱의 접근성 테스트](https://developer.android.com/guide/topics/ui/accessibility/testing?hl=ko)