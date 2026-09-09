# Canvas 개념 및 작동 방식 

Canvas는 커스텀 드로잉을 위한 핵심 구성요소입니다. 화면이나 비트맵과 같은 드로잉 가능한 표면에 직접 그래픽을 렌더링 할 수 있는 인터페이스를 제공합니다. 

Canvas는 개발자에게 드로잉 프로세스에 대한 완전한 제어를 제공하여 커스텀 뷰, 애니메이션 및 시각 효과를 만드는 데 다방면으로 활용됩니다.

커스텀 뷰의 onDraw() 메서드를 재정의하면 Canvas 객체가 전달되어 무엇을 그릴지 정의할 수 있습니다. 

아래 예시는 커스텀 뷰의 중앙에 파란색 원을 그립니다. 

```kotlin 
class CircleView @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null
) : View(context, attrs) {

    private val paint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
        color = Color.BLUE
    }

    override fun onDraw(canvas: Canvas) {
        super.onDraw(canvas)

        val centerX = width / 2f
        val centerY = height / 2f
        val radius = minOf(width, height) / 2f

        canvas.drawCircle(
            centerX,
            centerY,
            radius,
            paint
        )
    }
}
```

# Canvas 사용 사례 

- **커스텀 뷰** : 표준적으로 제공되는 컴포넌트로 달성할 수 없는 고유한 UI 컴포넌트 구현 
- **게임 그래픽** : 정밀한 제어로 게임 그래픽을 렌더링 하는 경우 
- **차트 및 다이어그램** : 커스텀 형식으로 데이터를 시각화 해야 하는 경우 
- **이미지 처리** : 프로그래밍 방식으로 이미지 수정이 필요한 경우 

# Canvas 기본 작업 

- **도형** : drawCircle(), drawRect(), drawLine() 등으로 원, 사각형, 선과 같은 도형을 그릴 수 있습니다.
- **텍스트** : drawText() 등으로 지정된 좌표와 모양으로 텍스트를 렌더링 합니다. 
- **이미지** : drawBitmap()을 사용하여 이미지를 렌더링 합니다. 
- **커스텀 패스** : Path 객체와 drawPath()를 결합하여 복잡한 모양을 그릴 수 있습니다. 

# 변환 (Transformations) 

- **이동** (translation) : `canvas.translate(dx, dy)`를 사용하여 캔버스 원점을 새 위치로 이동합니다. 
- **크기 조절** (scaling) : `canvas.scale(sx, sy)`를 사용하여 드로잉 크기를 배율로 조절합니다.
- **회전** (rotation) : `canvas.rotate(degrees)`를 사용하여 지정된 각도로 캔버스를 회전합니다. 

# 실전 질문 

>Q) AndroidX 라이브러리에서 지원하지 않는 복잡한 모양이나 UI 요소를 렌더링 하는 커스텀 뷰를 어떻게 만들 수 있을까요?<br>
예를 들어, 화면에 로딩중 상태를 표현하는 커스텀 스피너를 직접 그린다면, 어떤 Canvas 메서드와 API를 활용할 수 있을까요?

전체 흐름은 **ValueAnimator로 startAngle 변경 → invalidate() → onDraw() 재호출 → drawArc()를 다른 각도에서 그리는 과정**을 반복해서 
스피너가 회전하는 것처럼 보이게 하는 것입니다. 

```kotlin
class LoadingSpinnerView @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null
) : View(context, attrs) {

    // 스피너 원호를 그릴 때 사용할 Paint
    private val paint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
        color = Color.BLUE             // 원호 색상
        style = Paint.Style.STROKE     // 내부를 채우지 않고 선만 그림
        strokeWidth = 12f              // 선 두께
        strokeCap = Paint.Cap.ROUND    // 원호 양 끝을 둥글게 처리
    }

    // 원호가 시작되는 각도
    private var startAngle = 0f

    // 0도 → 360도까지 값을 계속 변경하는 애니메이터
    private val animator = ValueAnimator.ofFloat(0f, 360f).apply {
        duration = 1000 // 한 바퀴 회전하는 데 1초

        // 무한 반복
        repeatCount = ValueAnimator.INFINITE

        addUpdateListener { animation ->
            // 현재 애니메이션 값을 시작 각도로 사용
            startAngle = animation.animatedValue as Float

            // View를 다시 그리도록 요청
            // → 이후 onDraw()가 다시 호출됨
            invalidate()
        }
    }

    override fun onDraw(canvas: Canvas) {
        super.onDraw(canvas)

        // View 가장자리에 원호가 붙지 않도록 여백 설정
        val padding = 20f

        // 원호가 그려질 영역
        val rect = RectF(
            padding,
            padding,
            width - padding,
            height - padding
        )

        // 전체 360도 중 270도만 그려
        // 일부가 비어 있는 로딩 스피너 모양 생성
        canvas.drawArc(
            rect,
            startAngle, // 원호 시작 각도
            270f,       // 시작점부터 270도까지 그림
            false,      // 원의 중심과 연결하지 않음
            paint
        )
    }

    override fun onAttachedToWindow() {
        super.onAttachedToWindow()

        // View가 화면에 표시되면 애니메이션 시작
        animator.start()
    }

    override fun onDetachedFromWindow() {
        // View가 화면에서 제거되면 애니메이션 종료
        animator.cancel()

        super.onDetachedFromWindow()
    }
}
```