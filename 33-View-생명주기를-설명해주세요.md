# 뷰의 생명주기 

<img width="650" src="https://github.com/user-attachments/assets/a3ace841-8778-44e7-821d-ece4a973768a" />

1. **뷰 생성** (onAttachedToWindow)
2. **Layout 단계** (onMeasure, onLayout)
3. **Drawing 단계** (onDraw)
4. **Event 처리** (onTouchEvent, onClick)
5. **View 분리** (onDetachedFromWindow)
6. **뷰 소멸** 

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
