# 커스텀 뷰의 필요성 

커스텀 뷰는 **여러 화면에서 재사용해야 하는 특정 스펙과 동작을 가진 UI 컴포넌트를 사용자 정의**할 때 필수적입니다. 

커스텀 뷰를 사용하면 개발자는 어플리케이션 전체에서 일관성과 유지 보수성을 보장하면서 시각적 표현과 상호작용 로직을 모두 맞춤 설정할 수 있습니다. 

커스텀 뷰를 생성하면 복잡한 UI 로직을 캡슐화 하고 재사용성을 높이며 프로젝트 내 다른 레이어의 구조를 단순화 할 수 있습니다. 

# 커스텀 뷰 사용 사례 

```kotlin 
class CircleView @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : View(context, attrs, defStyleAttr) {

    private val paint = Paint(Paint.ANTI_ALIAS_FLAG).apply {
        color = Color.BLUE
    }

    override fun onDraw(canvas: Canvas) {
        super.onDraw(canvas)

        val radius = minOf(width, height) / 2f

        canvas.drawCircle(
            width / 2f,
            height / 2f,
            radius,
            paint
        )
    }
}
```

```xml 
<com.example.CircleView
    android:layout_width="100dp"
    android:layout_height="100dp" />
```

* onMeasure() → View의 크기를 결정
* onLayout() → 자식 View의 위치를 결정 (ViewGroup일 때 주로 사용)
* onDraw() → Canvas를 이용해 직접 그림

단순히 그림을 커스텀한다면 View + onDraw(), 여러 자식 View를 직접 배치하는 컴포넌트를 만든다면 ViewGroup + onMeasure() + onLayout() 형태로 구현합니다.

# 커스텀 속성 추가 

res/values 폴더에 attrs.xml 파일 생성하여 커스텀 속성을 정의할 수 있습니다. 

```xml 
<resources>

    <declare-styleable name="CircleView">
        <attr name="circleColor" format="color" />
        <attr name="circleRadiusRatio" format="float" />
    </declare-styleable>

</resources>
```

```kotlin 
class CircleView @JvmOverloads constructor(
    context: Context,
    attrs: AttributeSet? = null,
    defStyleAttr: Int = 0
) : View(context, attrs, defStyleAttr) {

    private var circleColor: Int = Color.BLUE
    private var circleRadiusRatio: Float = 0.5f

    private val paint = Paint(Paint.ANTI_ALIAS_FLAG)

    init {
        context.obtainStyledAttributes(
            attrs,
            R.styleable.CircleView,
            defStyleAttr,
            0
        ).apply {
            try {
                circleColor = getColor(
                    R.styleable.CircleView_circleColor,
                    Color.BLUE
                )

                circleRadiusRatio = getFloat(
                    R.styleable.CircleView_circleRadiusRatio,
                    0.5f
                )
            } finally {
                recycle()
            }
        }

        paint.color = circleColor
    }

    override fun onDraw(canvas: Canvas) {
        super.onDraw(canvas)

        val radius = minOf(width, height) * circleRadiusRatio

        canvas.drawCircle(
            width / 2f,
            height / 2f,
            radius,
            paint
        )
    }
}
```

```xml 
<com.example.CircleView
    android:layout_width="100dp"
    android:layout_height="100dp"
    app:circleColor="@color/red"
    app:circleRadiusRatio="0.4" />
```

# 실전 질문 

>Q) XML 레이아웃에서 이전 버전과의 호환성을 보장하면서 커스텀 뷰에 커스텀 속성을 효율적으로 적용하려면 어떻게 해야 하나요? 

=> 