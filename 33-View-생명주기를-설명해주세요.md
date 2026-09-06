# 뷰의 생명주기 

<img width="650" src="https://github.com/user-attachments/assets/a3ace841-8778-44e7-821d-ece4a973768a" />

### 1. **뷰 생성** (onAttachedToWindow)

View가 하드코딩 방식으로 인스턴스화 되거나 XML 레이아웃에서 인플레이션 되는 단계입니다. 리스너 설정 및 데이터 바인딩과 같은 초기 설정 작업이 여기서 수행됩니다. 

onAttachedToWindow 메서드는 View가 뷰모 뷰에 추가되고 화면 렌더링 준비를 마쳤을 때 호출됩니다. 

### 2. **Layout 단계** (onMeasure, onLayout)

View의 크기와 위치를 측정하는 단계입니다. 

- onMeasure(): 레이아웃 매개변수와 부모 제약 조건에 따라 View의 너비와 높이를 결정합니다. 
- onLayout(): View를 부모 내에 배치하여 화면에 표시될 위치를 최종 결정합니다. 

### 3. **Drawing 단계** (onDraw)

크기와 위치가 최종 결정된 후 onDraw 메서드는 텍스트, 이미지 같은 뷰의 내용을 Canvas에 렌더링 합니다. 

커스텀 View는 해당 메서드를 재정의하여 커스텀 드로잉 로직을 구현할 수 있습니다. 

### 4. **Event 처리** (onTouchEvent, onClick)

뷰에 대한 터치 이벤트, 클릭, 제스처 같은 사용자 상호 작용을 처리합니다. 

onTouchEvent, onClick 같은 메서드는 이러한 이벤트를 처리하고 사용자 입력에 대한 뷰의 응답을 정의합니다. 

### 5. **View 분리** (onDetachedFromWindow)

뷰가 화면과 부모 ViewGroup에서 제거될 때 (가령, 액티비티 또는 프래그먼트가 소멸 중일 때), onDetachedFromWindow 메서드가 호출됩니다. 

이 단계는 리소스를 정리하거나 리스너를 분리하는 데 이상적입니다. 

### 6. **뷰 소멸** 

뷰가 더 이상 사용되지 않으면 가비지 컬렉션됩니다. 개발자는 메모리 누수를 방지하고 성능을 최적화 하기 위해, 이벤트 리스너나 백그라운드 작업 같은 모든 리소스가 적절하게 해제되었는지 확인해야 합니다. 

### 7. onMeasure, onLayout, onDraw 순회 

- `invalidate()`
  - View의 화면을 **다시 그려야 한다**고 시스템에 알리는 함수입니다. 주로 draw 단계가 다시 수행됩니다.
  - 크기/위치는 그대로이고 모양만 바뀔 때 사용합니다. 
- `requestLayout()`
  - View의 **크기나 위치를 다시 계산**해야 한다고 시스템에 요청하는 함수입니다.
  - measure → layout 과정이 다시 수행되고, 필요하면 이후 draw도 발생합니다.

# 참고: View ktx 확장함수 

아래 함수들은 `androidx.core.view`에서 제공하는 View KTX 확장 함수입니다. 핵심은 “View가 특정 생명주기/렌더링 시점에 도달했을 때 코드를 실행”하기 위한 헬퍼라는 점입니다.

| 함수 | 실행 시점 | 주로 사용하는 경우 |
|---|---|---|
| `doOnAttach` | View가 Window에 attach될 때 | Window 의존 작업 시작 |
| `doOnDetach` | View가 Window에서 detach될 때 | 리소스/리스너 정리 |
| `doOnLayout` | View가 이미 layout된 상태면 즉시, 아니면 다음 layout 후 | `width`, `height`가 필요한 작업 |
| `doOnNextLayout` | 다음 layout이 완료된 후 | 다음 레이아웃 변경 결과가 필요할 때 |
| `doOnPreDraw` | 다음 `draw` 직전 | 최종 크기/위치가 확정된 뒤 그리기 직전 작업 |

# 실전 질문 

## 뷰의 생명주기 및 메모리 누수 

>Q) 이미지 로딩이나 애니메이션 설정과 같이 비용이 많이 드는 기능을 포함하는 커스텀 View를 만든다고 가정해 봅시다. <br>
View 생명주기의 어느 시점에 이러한 리소스 및 기능을 초기화 해야 하며, 메모리 누수를 어떻게 방지할 수 있나요? 

=> 이미지 로딩이나 애니메이션처럼 View가 화면에 붙어 있는 동안 필요한 작업은 `onAttachedToWindow()`에서 시작하고, `onDetachedFromWindow()`에서 반드시 취소하거나 해제합니다. 

특히 Animator, Coroutine, Listener, Callback 등이 View나 Context를 계속 참조하면 메모리 누수가 발생할 수 있기 때문에 detach 시점에 정리해야 합니다. 

또한 `onMeasure`, `onLayout`, `onDraw`는 반복 호출될 수 있으므로 비용이 큰 초기화 작업을 수행하지 않는 것이 좋습니다.

## 뷰의 렌더링 성능 최적화 

>Q) 어플리케이션에 성능 문제가 발생하는 동적으로 생성된 View를 포함하는 복잡한 레이아웃이 있습니다. <br>
적절한 응답성을 유지하면서 렌더링 효율성을 향상시키기 위해 onMeasure(), onLayout() 메서드를 어떻게 최적화 할 수 있을까요? 

=> `onMeasure()`와 `onLayout()`은 레이아웃 변경 시 반복 호출될 수 있으므로 **내부 연산과 호출 횟수를 최소화**하는 것이 중요합니다.

### 1. onMeasure() 최적화

부모가 전달한 `MeasureSpec`을 활용해 불필요한 측정을 줄입니다. 예를 들어 `EXACTLY`라면 부모가 이미 크기를 결정한 상태이기 때문에 추가 계산을 최소화할 수 있습니다.

📌 `MeasureSpec`은 **부모가 자식 View에 전달하는 크기 제약 조건**입니다.

* `EXACTLY`: 지정된 크기 사용
* `AT_MOST`: 지정된 크기 이하에서 결정
* `UNSPECIFIED`: 크기 제한 없음

추가로 다음을 고려할 수 있습니다.

* `GONE` View는 측정하지 않기
* 동일한 View를 불필요하게 여러 번 `measure()`하지 않기
* 객체 생성이나 이미지 처리 등 무거운 작업 피하기
* 반복되는 크기 계산은 가능한 경우 재사용하기

### 2. onLayout() 최적화

이미 계산된 `measuredWidth`, `measuredHeight`를 사용해 **자식 View의 위치 결정에만 집중**하고, 복잡한 계산이나 객체 생성을 피합니다.

### 3. 레이아웃 재계산 최소화

불필요한 `requestLayout()` 호출을 줄여 requestLayout() → measure → layout 과정이 과도하게 발생하지 않도록 합니다.

동적으로 생성되는 View가 많다면 직접 모든 View를 생성하기보다 **RecyclerView처럼 View를 재사용하는 구조**를 사용하는 것이 효과적입니다.

RecyclerView는 화면에 필요한 View만 생성하고, 화면 밖으로 나간 View를 재사용하기 때문에 **반복적인 View 생성·XML inflate 비용과 객체 할당을 줄여 메모리 사용량 및 GC 부담을 낮출 수 있습니다.**
또한 동시에 View hierarchy에 존재하는 View 수가 적어져 **measure/layout을 수행해야 하는 대상도 줄어들기 때문에 렌더링 성능이 향상됩니다.**

# 관련 추가 질문 

- [[Q33] onMeasure() 과 onLayout() 의 차이](https://github.com/android-afterhours/2026-android-tech-book-study/issues/130)
- [[Q33] 리사이클러뷰 아이템 뷰의 생명주기](https://github.com/android-afterhours/2026-android-tech-book-study/issues/134)
- [[Q33] Android View 시스템에서 클릭 이벤트는 어떻게 전파되나요?](https://github.com/android-afterhours/2026-android-tech-book-study/issues/136)
- [[Q33] findViewTreeLifecycleOwner()이 null을 반환할 때 대응](https://github.com/android-afterhours/2026-android-tech-book-study/issues/129)
