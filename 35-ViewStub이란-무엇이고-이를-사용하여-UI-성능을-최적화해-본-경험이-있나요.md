# ViewStub 주요 특징 

ViewStub은 **명시적으로 필요할 때까지 레이아웃의 인플레이션을 지연**시키는 데 사용되는, **가볍고 보이지 않는 플레이스홀더 뷰**입니다. 

- **가벼움**: ViewStub은 명시적으로 인플레이션 될 때까지 레이아웃 공간을 차지하거나 리소스를 소비하지 않으므로 메모리 공간이 최소화된 매우 가벼운 뷰입니다.
- **인플레이션 지연**: ViewStub에 지정된 실제 레이아웃은 inflate() 메서드가 호출되거나 ViewStub이 보이게 될 때만 인플레이션 됩니다. 
- **일회성**: 한번 인플레이션 되면 ViewStub은 뷰 계층 구조에서 인플레이션 된 레이아웃으로 대체되며 재사용할 수 없습니다. 

```xml 
<ViewStub
    android:id="@+id/error_stub"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:layout="@layout/view_error" />
```

`view_error.xml`

```xml 
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical">

    <TextView
        android:id="@+id/error_message"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="에러가 발생했습니다." />

</LinearLayout>
```

```kotlin
val errorStub = findViewById<ViewStub>(R.id.error_stub)

val errorView = errorStub.inflate()

val errorMessage = errorView.findViewById<TextView>(R.id.error_message)
errorMessage.text = "네트워크 연결을 확인해주세요."
```

# ViewStub 사용 사례 

- 조건부 레이아웃: 오류 메시지, 진행률 표시줄, 선택적 UI 요소 같이 조건부로 표시되는 레이아웃에 이상적 
- 초기 렌더링 시간 절감: 복잡하거나 리소스 집약적인 뷰의 인플레이션을 지연시켜, 액티비티 또는 프래그먼트의 초기 렌더링 시간 개선 가능 

# ViewStub의 장점과 한계점 

- 장점 
  - **최적화된 성능**: 늦게 초기화 해도 되는 뷰 생성을 지연시켜, 메모리 사용량을 줄이고 초기 렌더링 성능 개선 
  - **쉬운 레이아웃 관리**: 뷰를 수동으로 추가하거나 제거하지 않고도 UI 요소를 선택적으로 렌더링 가능 
- 한계점 
  - **일회성**: 한번 인플레이션 되면 뷰 계층 구조에서 제거되며 재사용 불가 
  - **제한된 컨트롤**: 플레이스 홀더이므로 인플레이션 될 때까지 사용자 상호작용 처리하거나 복잡한 작업 수행 불가 

# 실전 질문 

>Q) ViewStub이 인플레이션 될 때 어떤 일이 발생하며, 레이아웃 성능 및 메모리 사용량 측면에서 뷰 계층 구조에 어떤 영향을 미치나요? 



# 관련 추가 질문 

- [[Q35] ViewStub 방식의 차이점](https://github.com/android-afterhours/2026-android-tech-book-study/issues/132)
- [[Q35] ViewStub 실무 예시 정리](https://github.com/android-afterhours/2026-android-tech-book-study/issues/133)