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

# 실전 질문 

>Q) 이미지 로딩이나 애니메이션 설정과 같이 비용이 많이 드는 기능을 포함하는 커스텀 View를 만든다고 가정해 봅시다. View 생명주기의 어느 시점에 이러한 리소스 및 기능을 초기화 해야 하며, 메모리 누수를 어떻게 방지할 수 있나요? 

=> 

>Q) 어플리케이션에 성능 문제가 발생하는 동적으로 생성된 View를 포함하는 복잡한 레이아웃이 있습니다. 적절한 응답성을 유지하면서 렌더링 효율성을 향상시키기 위해 onMeasure(), onLayout() 메서드를 어떻게 최적화 할 수 있을까요? 

=> 

# 관련 추가 질문 

- [[Q33] findViewTreeLifecycleOwner()이 null을 반환할 때 대응](https://github.com/android-afterhours/2026-android-tech-book-study/issues/129)
- [[Q33] onMeasure() 과 onLayout() 의 차이](https://github.com/android-afterhours/2026-android-tech-book-study/issues/130)
- [[Q33] 리사이클러뷰 아이템 뷰의 생명주기](https://github.com/android-afterhours/2026-android-tech-book-study/issues/134)
- [[Q33] Android View 시스템에서 클릭 이벤트는 어떻게 전파되나요?](https://github.com/android-afterhours/2026-android-tech-book-study/issues/136)
