# ConstraintLayout 개념 및 주요 특징

ConstraintLayout은 **뷰를 절대 좌표가 아니라 다른 뷰나 부모와의 관계(제약, constraint)로 배치하는 레이아웃**입니다. 여러 레이아웃을 중첩하지 않고도 복잡하고 반응성이 뛰어난 UI를 만들 수 있으며, 선언된 제약은 내부의 선형 제약 해결기(Cassowary solver)가 계산하여 최종 위치를 결정합니다.

- **제약 조건을 이용한 위치 지정**: 정렬, 중앙 배치, 앵커링을 형제 뷰나 부모 기준으로 지정합니다.
- **유연한 크기 제어**: `match_constraint(0dp)`, `wrap_content`, 고정 크기, 비율, 백분율을 지원합니다.
- **체인과 가이드라인**: 체인으로 뷰를 균등 배치하고, 가이드라인으로 고정 또는 백분율 기준선에 정렬합니다.
- **배리어와 그룹**: 배리어는 참조된 뷰 크기에 따라 동적으로 이동하고, 그룹은 여러 뷰의 가시성을 한 번에 처리합니다.

# 중첩 제거가 성능에 미치는 영향

성능에 유리한 이유는 계층이 얕아서가 아니라 **중첩 시 발생하는 측정 횟수의 지수적 증가를 제거하기 때문**입니다.

- `layout_weight`를 쓴 `LinearLayout`은 자식을 두 번 측정합니다. 1차로 필요한 크기를 파악하고, 2차로 남은 공간을 weight 비율에 따라 재분배하기 때문입니다.
- `RelativeLayout`도 자식 간 참조를 해결하려고 가로/세로 각각 두 번의 패스를 수행합니다.
- 이 구조가 중첩되면 깊이 2에서 4회, 깊이 4에서는 자식 하나가 16번 측정됩니다.

ConstraintLayout은 계층을 한 겹으로 평탄화하여 이 지수 증가를 없앱니다. 구글 측정 결과 중첩 레이아웃 대비 measure/layout 단계가 약 40% 빨랐습니다.

다만 **항상 빠른 것은 아닙니다.** 제약 해결기 구동 오버헤드가 있으므로 자식이 서너 개뿐인 단순한 화면에서는 `LinearLayout`이 더 가볍습니다. 목적은 **중첩 깊이를 줄이는 것**이지 ConstraintLayout 자체가 만능은 아닙니다.

# 제약 조건 지정 방법

모든 뷰는 **가로 1개, 세로 1개 이상의 제약**이 필요합니다. 제약이 없으면 에디터에서는 제자리에 보여도 런타임에는 좌상단 `(0, 0)`으로 이동합니다.

```xml
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <TextView
        android:id="@+id/title"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello, World!"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <Button
        android:id="@+id/button"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Click Me"
        android:layout_marginTop="8dp"
        app:layout_constraintTop_toBottomOf="@id/title"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

- 속성은 `layout_constraint[내 변]_to[상대 변]Of` 형식으로 읽습니다.
- `Left`/`Right` 대신 **`Start`/`End`를 써야** RTL 언어에서 자동으로 뒤집힙니다.
- 양쪽에 제약이 걸리면 기본값은 정중앙(0.5)이며 `layout_constraintHorizontal_bias`로 비율을 조절합니다.

# 크기 지정: match_constraint(0dp)

<table fit-page-width="true" header-row="true">
	<tr>
		<td>값</td>
		<td>크기를 결정하는 주체</td>
		<td>동작</td>
	</tr>
	<tr>
		<td>wrap_content</td>
		<td>내용물</td>
		<td>내용 크기만큼. 제약은 위치만 결정</td>
	</tr>
	<tr>
		<td>match_parent</td>
		<td>부모</td>
		<td>제약을 무시하고 부모 전체를 차지 (사용 지양)</td>
	</tr>
	<tr>
		<td>0dp (match_constraint)</td>
		<td>제약</td>
		<td>제약이 남겨준 공간을 모두 채움</td>
	</tr>
</table>

- `0dp`는 "0픽셀"이 아니라 **"제약 해결기가 계산하라"는 신호**입니다. 양쪽에 제약이 있어야 의미가 있고, 한쪽만 있으면 크기가 0이 됩니다.
- ConstraintLayout 안에서 `match_parent`는 제약을 무시하므로 마진이 적용되지 않거나 형제 뷰와 겹칩니다. 폭을 꽉 채우되 마진을 지키려면 `0dp`를 씁니다.
- `layout_constraintWidth_percent`(부모 대비 비율), `_max`/`_min`(크기 제한), `layout_constraintDimensionRatio`(비율 고정)를 조합할 수 있습니다.

# 체인, 가이드라인, 배리어, 그룹

**체인(Chain)** 은 두 뷰가 서로를 양방향으로 참조할 때 형성되며, 첫 요소에 `chainStyle`을 지정합니다. 자식을 `0dp` + `layout_constraintHorizontal_weight`로 구성하면 `LinearLayout`의 weight를 대체합니다.

```text
spread          |  [A]   [B]   [C]  |   여백을 균등 분배 (기본값)
spread_inside   |[A]     [B]     [C]|   양 끝은 붙이고 안쪽만 분배
packed          |     [A][B][C]     |   붙여서 한 덩어리
```

**가이드라인(Guideline)** 은 렌더링되지 않는 **고정** 기준선입니다. `orientation="vertical"`은 세로선이므로 화면이 좌우로 나뉩니다.

```xml
<androidx.constraintlayout.widget.Guideline
    android:id="@+id/guideline"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    app:layout_constraintGuide_percent="0.4" />
<!-- _percent 대신 _begin="72dp" (시작 기준), _end="72dp" (끝 기준)도 가능 -->
```

**배리어(Barrier)** 는 참조한 뷰들 중 가장 끝에 있는 뷰를 따라 **런타임에 이동**하는 기준선입니다. 라벨 길이가 데이터나 다국어에 따라 달라지는 폼에서 유용합니다.

```xml
<androidx.constraintlayout.widget.Barrier
    android:id="@+id/labelBarrier"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:barrierDirection="end"
    app:constraint_referenced_ids="labelName,labelPhone,labelEmail" />

<!-- 가장 긴 라벨을 따라 자동으로 밀리므로 겹치지 않음 -->
<TextView
    android:layout_width="0dp"
    android:layout_height="wrap_content"
    app:layout_constraintStart_toEndOf="@id/labelBarrier"
    app:layout_constraintEnd_toEndOf="parent" />
```

**그룹(Group)** 은 참조한 여러 뷰의 가시성을 한 번에 제어합니다. 위치에는 영향을 주지 않으므로 로딩/에러/빈 상태 전환에 유용합니다. 단, **한 뷰를 여러 Group에 넣으면** 마지막 Group이 덮어쓰므로 피해야 합니다.

```xml
<androidx.constraintlayout.widget.Group
    android:id="@+id/loadingGroup"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    app:constraint_referenced_ids="progressBar,loadingText" />
```

```kotlin
binding.loadingGroup.isVisible = state is Loading
```

세 헬퍼 모두 `ConstraintHelper`를 상속한 가상 뷰로, 측정·배치에만 참여하고 그리기 비용은 없습니다.

# 장점과 한계

- 장점
  - **플랫 뷰 계층 구조**: 중첩을 제거해 측정 비용을 줄이고 레이아웃 관리를 단순화합니다.
  - **반응형 디자인**: 백분율 제약, 비율, 배리어로 다양한 화면 크기에 대응합니다.
  - **내장 도구 지원**: Layout Editor가 시각적 제약 생성과 조정을 지원합니다.
- 한계
  - **단순 레이아웃에는 과합니다**: 해결기 오버헤드만 늘어납니다.
  - **학습 곡선**: `0dp`, 체인, 배리어 개념을 이해해야 제대로 활용할 수 있습니다.
  - **XML이 장황해집니다**: 뷰마다 제약 속성이 여러 줄 추가됩니다.

자주 겪는 문제로는 제약 누락으로 뷰가 좌상단에 붙는 경우, 해당 방향 제약이 없어 마진이 먹지 않는 경우, 제약 대상을 GONE 처리해 레이아웃이 무너지는 경우(`layout_goneMarginTop`으로 해결)가 있습니다.

# 실전 질문

>Q) ConstraintLayout은 중첩된 LinearLayout 및 RelativeLayout과 비교하여 성능을 어떻게 향상시키나요? ConstraintLayout 사용이 더 효율적인 시나리오를 말씀해주세요.

핵심은 **measure 호출 횟수**입니다. weight를 쓴 `LinearLayout`은 자식을 두 번, `RelativeLayout`은 가로/세로 각각 두 번 측정하며, 중첩되면 깊이 N에서 2의 N제곱에 비례해 증가합니다. ConstraintLayout은 계층을 평탄화해 이 지수 증가를 제거합니다.

- **더 효율적인 경우**: 3단계 이상 중첩이 필요한 복잡한 카드나 폼, weight가 중첩되는 화면, RecyclerView 아이템 레이아웃(측정이 반복되므로 효과 증폭), 비율 기반 반응형 UI
- **오히려 불리한 경우**: 자식 두세 개를 세로로 쌓는 단순 레이아웃(`LinearLayout`), 단순히 겹치기만 하는 경우(`FrameLayout`)

따라서 "ConstraintLayout이라서 빠르다"가 아니라 **"중첩을 제거했기 때문에 빠르다"**로 이해하는 것이 정확합니다.

>Q) ConstraintLayout에서 match_constraint(0dp) 동작이 어떻게 작동하는지 설명해주세요. wrap_content 및 match_parent와 어떻게 다르며, 어떤 상황에서 사용해야 하나요?

`0dp`는 뷰의 크기를 **제약 조건이 결정하도록 위임하는 값**입니다. `wrap_content`는 내용물이, `match_parent`는 부모가(제약 무시), `0dp`는 제약이 크기를 결정합니다. 양쪽에 `parent` 제약을 건 뷰가 `wrap_content`이면 가운데 정렬되지만 `0dp`이면 양쪽 끝까지 늘어납니다.

**사용해야 하는 상황**

- 화면 폭을 채우되 좌우 마진을 유지해야 할 때
- 아이콘 옆 제목처럼 형제 뷰가 차지하고 남은 공간을 채울 때
- 체인에서 weight로 공간을 비율 분배할 때
- `DimensionRatio`로 비율을 고정하거나 `_percent`로 부모 대비 비율을 지정할 때

반대로 텍스트 길이에 따라 크기가 달라져야 하는 라벨이나 배지에는 `wrap_content`가 적합합니다. `0dp`를 쓰면 내용이 짧아도 공간을 다 차지해 배경이나 터치 영역이 의도보다 넓어집니다.