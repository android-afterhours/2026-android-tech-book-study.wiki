# 무효화(Invalidation) 개념 및 작동 방식

무효화는 **View를 다시 그려야 함을 시스템에 표시하는 과정**입니다. 핵심은 **즉시 다시 그리는 것이 아니라 다음 프레임에 그리도록 예약하는 것**이라는 점입니다. `invalidate()`를 호출하면 시스템은 View를 더티(dirty)로 표시할 뿐이고, 실제 드로잉은 다음 드로잉 주기에 일어납니다.

```text
invalidate()
 → View에 더티 플래그 설정 → 부모로 더티 영역 전파
 → ViewRootImpl.scheduleTraversals()
 → Choreographer에 다음 VSYNC 콜백 등록
 → performTraversals() → performDraw() → onDraw()
```

# 무효화가 필요한 이유

변경할 때마다 즉시 렌더링하지 않고 **적절한 시점에 한 번만 그리도록 제한하여 성능을 확보하기 위함**입니다.

- 속성을 네 번 바꾸면 즉시 렌더링 방식에서는 그리기가 4번 일어나지만, 사용자가 보는 것은 마지막 상태 하나뿐이므로 앞의 3번은 버려집니다.
- 무효화 방식에서는 네 번의 변경이 더티 표시만 남기고 다음 VSYNC 시점에 **단 한 번만** 그려집니다. 한 프레임 안에서 여러 번 호출해도 `scheduleTraversals()`가 이미 예약되어 있으면 무시되기 때문입니다.
- 디스플레이는 60Hz 기준 약 16.6ms마다 한 번만 갱신되므로, 그 사이에 여러 번 그려도 화면에는 보이지 않습니다.

# 무효화를 위한 주요 메서드

- **`invalidate()`**: 단일 View를 더티로 표시하여 다음 드로잉 패스에서 다시 그리도록 예약합니다.
- **`invalidate(Rect dirty)`**: 특정 직사각형 영역만 다시 그립니다. 하드웨어 가속에서는 이득이 크지 않아 **API 28(Android 9)부터 deprecated** 되었습니다.
- **`postInvalidate()`**: UI 스레드가 아닌 스레드에서 사용합니다. 무효화 요청을 메인 스레드 메시지 큐에 post 하여 스레드 안전성을 보장합니다.

`postInvalidate()`는 **무효화만 메인 스레드로 넘길 뿐**이므로, View의 필드를 백그라운드에서 직접 변경하면 데이터 레이스가 그대로 남습니다. 상태 변경도 함께 메인 스레드로 옮겨야 합니다.

# invalidate()와 requestLayout()의 차이

**`invalidate()`는 레이아웃 패스를 다시 수행하지 않습니다.**

<table fit-page-width="true" header-row="true">
	<tr>
		<td>메서드</td>
		<td>다시 호출되는 단계</td>
		<td>사용 시점</td>
	</tr>
	<tr>
		<td>invalidate()</td>
		<td>onDraw()</td>
		<td>색상, 도형 등 크기가 변하지 않는 변화</td>
	</tr>
	<tr>
		<td>requestLayout()</td>
		<td>onMeasure() → onLayout() → onDraw()</td>
		<td>크기나 위치가 바뀌는 변화</td>
	</tr>
</table>

`TextView.setText()`는 글자 길이에 따라 폭이 변할 수 있으므로 둘 다 호출하고, 배경색만 바꾸면 `invalidate()`만 호출됩니다.

# invalidate()를 사용한 커스텀 View 예제

```kotlin
class CircleView(context: Context) : View(context) {

    private val paint = Paint(Paint.ANTI_ALIAS_FLAG).apply { color = Color.RED }

    // 프로퍼티 setter에 invalidate()를 숨겨 캡슐화
    var circleRadius: Float = 50f
        set(value) {
            field = value
            invalidate() // View를 다시 그려야 함으로 표시
        }

    override fun onDraw(canvas: Canvas) {
        super.onDraw(canvas)
        canvas.drawCircle(width / 2f, height / 2f, circleRadius, paint)
    }
}
```

사용하는 쪽에서는 `view.circleRadius = 70f` 한 줄이면 되고, 무효화 호출을 잊어버릴 위험도 사라집니다.

# 무효화 모범 사례

- **표준 위젯에는 직접 호출할 필요가 없습니다.** `setText()`, `setBackgroundColor()` 등이 내부에서 이미 수행하므로, 직접 호출이 필요한 경우는 **`onDraw()`를 재정의한 커스텀 View**로 한정됩니다.
- **크기 변화에는 `requestLayout()`을 사용합니다.** 구분하지 않으면 불필요한 measure/layout 패스가 발생합니다.
- **`onDraw()` 안의 `invalidate()`는 매 프레임 그리는 무한 루프가 됩니다.** `onDetachedFromWindow()`에서 중단하거나 `ValueAnimator`를 사용합니다.
- **`onDraw()` 안에서 객체를 생성하지 않습니다.** `Paint`, `Path`, `Rect`는 미리 만들어 재사용합니다.

# 실전 질문

>Q) invalidate() 메서드는 어떻게 작동하며 postInvalidate()와 어떻게 다른가요? 각각이 적합한 실제 사용 사례를 제시해주세요.

두 메서드는 **결과가 동일하고 호출 가능한 스레드가 다릅니다.** `invalidate()`는 메인 스레드 전용이고, `postInvalidate()`는 무효화 요청을 메인 스레드 큐에 post 한 뒤 메인 스레드가 대신 호출합니다.

- **`invalidate()`**: 클릭 리스너나 `onTouchEvent()` 같이 이미 UI 스레드인 콜백, `ValueAnimator` 업데이트 콜백, 커스텀 View의 프로퍼티 setter
- **`postInvalidate()`**: 센서나 카메라 분석 콜백처럼 별도 스레드에서 데이터가 전달될 때, 별도 렌더 스레드를 쓰는 게임 루프

다만 `postInvalidate()`는 무효화만 넘기고 상태 변경은 그대로 두므로, 현대적인 코드에서는 코루틴으로 `Dispatchers.Main`에 전환한 뒤 상태 변경과 `invalidate()`를 한 블록에서 처리하는 편이 더 안전합니다.

>Q) 백그라운드 스레드에서 UI 요소를 업데이트해야 하는 경우, 다시 그리기 작업이 메인 스레드에서 안전하게 수행되도록 어떻게 보장할 수 있나요?

권장도 순으로 `postInvalidate()` → `view.post { }` → 코루틴 `withContext(Dispatchers.Main)` → `StateFlow`/`LiveData` 입니다. 뒤로 갈수록 상태 변경과 UI 갱신을 함께 묶을 수 있고, `lifecycleScope`나 `repeatOnLifecycle`과 연결하면 View가 파괴된 뒤 갱신하는 문제까지 방지됩니다.

핵심 원칙은 **"UI 그리기를 메인 스레드로 넘기는 것"만으로는 부족하고 "그리기가 읽는 데이터"도 메인 스레드 소유여야 한다**는 점입니다.