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

>Q) XML 레이아웃에서 **이전 버전과의 호환성을 보장**하면서 커스텀 뷰에 커스텀 속성을 효율적으로 적용하려면 어떻게 해야 하나요? 

### **AppCompat / AndroidX Compat API 사용**

* Android OS 버전마다 다른 UI 동작이나 API 차이를 AndroidX가 내부에서 보완해줍니다.
* `AppCompatTextView`, `ViewCompat`, `ContextCompat`, `DrawableCompat` 등이 대표적입니다.
* 가능한 경우 최신 플랫폼 API를 직접 쓰기보다 Compat API를 사용하면 버전 분기 코드를 줄일 수 있습니다.
* AndroidX가 현재 OS 버전에 맞는 구현을 선택해주기 때문에 유지보수도 쉬워집니다.

### **API 레벨 분기**

* 특정 API가 일정 Android 버전 이상에서만 제공된다면 `Build.VERSION.SDK_INT`로 분기합니다.
* 최신 OS에서는 새로운 API를 사용하고, 구버전에서는 기존 방식이나 대체 로직을 적용합니다.
* 이를 통해 구버전에서 존재하지 않는 API 호출로 인한 크래시를 방지할 수 있습니다.

```kotlin
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) {
    // 최신 API 사용
} else {
    // 구버전 대응
}
```

### **버전별 리소스 분리**

* Resource Qualifier를 이용해 Android OS 버전에 따라 서로 다른 리소스를 적용할 수 있습니다.
* 예를 들어 공통 리소스는 `values/`, Android 31 이상 전용 리소스는 `values-v31/`에 정의합니다.
* 별도의 버전 분기 코드 없이 Android가 현재 OS에 맞는 리소스를 자동으로 선택합니다.

```text
res/values/styles.xml
res/values-v31/styles.xml
```

### **지원되지 않는 기능에는 fallback 제공**

* Compat API로도 동일한 기능을 제공할 수 없다면 구버전용 대체 동작을 직접 준비해야 합니다.
* 최신 OS에서는 새로운 기능을 사용하고, 구버전에서는 단순한 UI나 기존 방식으로 대체합니다.
* 모든 버전에서 완전히 동일한 기능을 제공하기보다 **최소한 정상적으로 사용할 수 있도록 보장하는 것**이 목적입니다.

```kotlin
if (supportsFeature) {
    showNewFeature()
} else {
    showLegacyUI()
}
```