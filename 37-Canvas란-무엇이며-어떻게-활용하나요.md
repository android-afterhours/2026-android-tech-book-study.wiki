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

=> 