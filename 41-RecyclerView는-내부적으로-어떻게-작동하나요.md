# RecyclerView 내부 메커니즘의 핵심 개념

RecyclerView는 아이템마다 새 뷰를 만드는 대신 **화면 밖으로 나간 뷰를 다시 쓰는** 방식으로 대규모 목록을 효율적으로 표시합니다.

- **뷰 재활용**: 화면 밖으로 나간 뷰는 소멸되지 않고 캐시나 풀에 보관되어 재사용됩니다.
- **ViewHolder 패턴**: 아이템 레이아웃 내 뷰 참조를 미리 찾아 담아두어, 반복적인 `findViewById()` 호출을 없앱니다.
- **Adapter의 역할**: 데이터 소스와 RecyclerView를 연결하며, `onBindViewHolder()`가 재사용되는 뷰에 데이터를 채웁니다.
- **RecycledViewPool**: 쓰지 않는 뷰를 보관하는 창고로, 여러 목록이나 섹션에서 공유할 수 있습니다.

# Recycler의 3단계 캐시 구조

"화면 밖으로 나간 뷰는 RecycledViewPool로 들어간다"는 설명은 절반만 맞습니다. 실제로는 **3단계 캐시**가 있고, 대부분의 뷰는 풀까지 가지 않습니다.

가장 중요한 구분은 이것 하나입니다.

```text
Scrap / CachedViews 에서 꺼냄   →  onBindViewHolder() 호출 안 함
RecycledViewPool 에서 꺼냄      →  onBindViewHolder() 다시 호출
```

즉 **재활용에도 등급이 있습니다.** 위쪽 캐시에서 살아 돌아오면 데이터를 다시 채우는 비용조차 들지 않습니다.

```text
  화면 밖으로 나감
        │
        ├──▶ ① Scrap
        │      레이아웃을 다시 계산하는 동안만 잠깐 빼두는 자리
        │      계산이 끝나면 도로 붙임
        │
        ├──▶ ② CachedViews (기본 2개)
        │      "몇 번 자리에 있던 뷰"인지 기억함
        │      → 같은 자리가 다시 필요하면 그대로 복귀
        │
        └──▶ ③ RecycledViewPool (viewType당 기본 5개)
               자리 정보를 버리고 "모양"만 기억함
               → 데이터를 새로 채워야 함

        전부 비어 있으면 onCreateViewHolder() 로 새로 생성
```

**① Scrap** 은 한 번의 레이아웃 패스 안에서만 존재합니다. `mAttachedScrap`은 내용이 안 바뀐 뷰를 담아 그대로 되붙이고, `mChangedScrap`은 `notifyItemChanged()`로 바뀐 뷰를 담아 변경 애니메이션에 씁니다.

**② CachedViews** 는 방금 화면 밖으로 나간 뷰를 **자리 번호와 함께** 보관합니다.

리스트를 아래로 조금 내렸다가 다시 위로 올린다고 해봅시다. 방금 사라진 아이템이 그대로 다시 필요해지는데, 이때 CachedViews에 남아 있으면 **이미지 로딩도 텍스트 포맷팅도 다시 하지 않고** 붙입니다. 되돌아가는 스크롤이 사실상 공짜가 되는 이유입니다.

**③ RecycledViewPool** 은 뷰의 모양(viewType)별로 보관합니다. 풀에 들어가는 순간 자리 정보가 지워지므로, 꺼낼 때는 반드시 `onBindViewHolder()`로 데이터를 다시 채웁니다.

```kotlin
recyclerView.setItemViewCacheSize(20)                                // 캐시 크기
recyclerView.recycledViewPool.setMaxRecycledViews(TYPE_CONTENT, 10)  // 풀 크기
innerRecyclerView.setRecycledViewPool(sharedPool)                    // 풀 공유
```

# 뷰를 찾는 순서와 프리페치

새 아이템을 화면에 올릴 때 RecyclerView는 **위에서부터 순서대로** 뒤집니다.

```text
1. Scrap 과 CachedViews 를  "자리 번호" 로 탐색
       찾으면 → 바인딩 없이 바로 사용            가장 저렴
2. stable ID 가 있으면 "ID" 로 다시 탐색
3. RecycledViewPool 을  "모양(viewType)" 으로 탐색
       찾으면 → 바인딩해서 사용
4. 다 실패하면 onCreateViewHolder()
       → 인플레이션 + 바인딩                     가장 비쌈
```

핵심은 **1번은 자리 번호로, 3번은 모양으로 찾는다**는 점입니다. 자리 번호로 찾았다는 건 "정확히 그 데이터를 표시하던 바로 그 뷰"라는 뜻이라 내용을 다시 채울 필요가 없고, 모양으로 찾은 건 "겉모습만 같은 남의 뷰"라 새로 채워야 합니다.

**프리페치**도 여기에 얹혀 있습니다. RecyclerView는 한 프레임의 할 일을 마치고 시간이 남으면 다음에 필요할 뷰를 미리 만들어 둡니다. 별도 설정은 필요 없습니다.

다만 세로 리스트 안에 가로 리스트가 들어가는 구조에서는 힌트를 줘야 합니다. 안 주면 가로 리스트가 나타나는 순간부터 인플레이션이 시작되어 그때 한 번 끊깁니다.

```kotlin
(innerRecyclerView.layoutManager as LinearLayoutManager)
    .initialPrefetchItemCount = 4
```

# ViewHolder 생명주기

```text
  onCreateViewHolder()         인플레이션. 비용이 큼
        │
        ▼
  onBindViewHolder()           데이터 바인딩. 스크롤마다 반복되므로 가벼워야 함
        │
        ▼
  onViewAttachedToWindow()     화면에 붙음
        │
        ▼
  [ 화면에 표시 ]
        │
        ▼
  onViewDetachedFromWindow()   화면에서 분리
        │
        ▼
  onViewRecycled()             재활용 확정. 리소스 해제 지점
        │
        ├── 자리 기억함 ──▶ CachedViews
        │                    └─▶ 바인딩 건너뛰고 바로 복귀
        │
        └── 자리 버림  ──▶ RecycledViewPool
                             └─▶ onBindViewHolder() 부터 다시
```

실무에서 가장 중요한 훅은 **`onViewRecycled()`** 입니다.

여기서 정리하지 않으면, 이미 재활용되어 다른 데이터를 보여주는 뷰에 **늦게 도착한 이미지가 덮어써집니다.** 스크롤 중 깜빡임의 원인이 대부분 이것입니다.

```kotlin
override fun onViewRecycled(holder: MyViewHolder) {
    Glide.with(holder.itemView).clear(holder.imageView)  // 진행 중인 로딩 취소
    holder.player?.release()
    holder.animator?.cancel()
}
```

# 자주 발생하는 실수

**① 이전 아이템의 상태가 남는다**

재활용된 뷰는 이전에 표시하던 상태를 그대로 들고 옵니다. 아래는 한 번 체크된 뷰가 재활용되면 엉뚱한 아이템이 체크된 것처럼 보입니다.

```kotlin
if (items[position].isSelected) {
    holder.checkBox.isChecked = true   // else 가 없음
}
```

`onBindViewHolder()`에서는 visibility를 포함해 **모든 속성을 빠짐없이 설정**해야 합니다.

**② 리스너에서 position을 캡처한다**

`onBindViewHolder()`가 받은 `position`을 클릭 리스너 안에 가둬두면, 아이템이 추가·삭제된 뒤 잘못된 데이터를 가리킵니다. **클릭한 그 순간에** 위치를 읽어야 합니다.

```kotlin
view.setOnClickListener {
    val pos = bindingAdapterPosition
    if (pos != RecyclerView.NO_POSITION) onClick(pos)
}
```

**③ `notifyDataSetChanged()` 남용**

모든 ViewHolder가 무효로 표시되어 **Scrap과 CachedViews 경로를 전혀 쓸 수 없고** 전부 풀로 밀려납니다. 무엇이 바뀌었는지 알 수 없으니 애니메이션도 나오지 않습니다.

**④ `setHasFixedSize(true)` 미사용**

RecyclerView 크기가 아이템 내용에 따라 변하지 않는다는 선언입니다. 켜두면 데이터가 바뀌어도 전체 레이아웃 재계산을 건너뜁니다. 높이가 `match_parent`나 고정값이면 켜고, `wrap_content`면 켜면 안 됩니다.

# 여러 아이템 유형 구현

`getItemViewType()`으로 유형을 구별하면 RecyclerView가 유형별로 따로 풀을 관리합니다.

```kotlin
sealed class ListItem {
    data class Header(val title: String) : ListItem()
    data class Content(val text: String) : ListItem()
}

override fun getItemViewType(position: Int): Int = when (items[position]) {
    is ListItem.Header -> TYPE_HEADER
    is ListItem.Content -> TYPE_CONTENT
}

override fun onCreateViewHolder(parent: ViewGroup, viewType: Int) =
    LayoutInflater.from(parent.context).let { inflater ->
        when (viewType) {
            TYPE_HEADER -> HeaderViewHolder(
                inflater.inflate(R.layout.item_header, parent, false))
            else -> ContentViewHolder(
                inflater.inflate(R.layout.item_content, parent, false))
        }
    }
```

헤더나 푸터처럼 성격이 다른 섹션은 `ConcatAdapter`로 어댑터를 이어 붙이면 분기 없이 처리됩니다.

다만 **유형이 많아질수록 풀이 잘게 쪼개집니다.** 유형이 5개면 각각 따로 보관하므로 재사용 기회가 분산됩니다. 비슷한 레이아웃은 하나로 합치고 visibility로 처리하는 편이 나은 경우가 많습니다.

# DiffUtil을 통한 성능 향상

`DiffUtil`은 **이전 목록과 새 목록을 비교해 바뀐 항목만 골라냅니다.** `ListAdapter`가 이를 내부에 품고 있어서, 개발자는 `submitList()`로 새 목록만 넘기면 됩니다. diff 계산은 백그라운드 스레드에서 돕니다.

```kotlin
class MyDiffCallback : DiffUtil.ItemCallback<MyItem>() {
    // 같은 아이템인가? (보통 id 비교)
    override fun areItemsTheSame(old: MyItem, new: MyItem) = old.id == new.id

    // 내용까지 같은가? (다르면 갱신 대상)
    override fun areContentsTheSame(old: MyItem, new: MyItem) = old == new

    // 무엇이 바뀌었는지 꼬리표를 남김
    override fun getChangePayload(old: MyItem, new: MyItem): Any? =
        if (old.likeCount != new.likeCount) PAYLOAD_LIKE else null
}
```

`getChangePayload()`로 꼬리표를 남기면 `onBindViewHolder(holder, position, payloads)` 오버로드에서 **그 부분만 갱신**할 수 있습니다. 좋아요 수 하나 바뀌었는데 이미지까지 다시 로딩하는 일을 막아줍니다.

주의할 점은 두 가지입니다.

- **데이터 모델이 불변이어야 합니다.** 기존 리스트의 객체를 그 자리에서 수정하면 비교 대상이 이미 바뀌어 있어 차이를 못 찾습니다.
- **`submitList()`를 빠르게 연속 호출하면** 중간 계산이 취소되고 마지막 결과만 반영됩니다.

# 실전 질문

>Q) RecyclerView의 ViewHolder 패턴은 ListView와 비교하여 성능 향상 측면에서 어떤 이점이 있나요?

ViewHolder 패턴 자체는 ListView 시절에도 쓰던 관용구였습니다. 차이는 **강제성과 캐시 구조**입니다.

ListView의 `getView()`는 뷰 재사용과 `findViewById()` 캐싱을 개발자가 직접 챙겨야 했고, 빠뜨려도 컴파일 오류가 나지 않아 실수가 잦았습니다. RecyclerView는 **생성과 바인딩을 API 수준에서 분리**해 혼용 자체를 불가능하게 만들었습니다.

구조적으로도 ListView는 캐시가 사실상 하나뿐이라 재사용 시 항상 데이터를 다시 채워야 했지만, RecyclerView는 **자리를 기억하는 캐시**를 따로 둬서 되돌아가는 스크롤에서는 바인딩조차 생략합니다. 그 외에 프리페치, payload 부분 갱신, LayoutManager 교체, 아이템 애니메이션도 모두 RecyclerView에서 추가되었습니다.

>Q) RecyclerView에서 ViewHolder의 생성부터 재활용까지의 생명주기를 설명해주세요.

`onCreateViewHolder()`에서 인플레이션되고, `onBindViewHolder()`에서 데이터가 채워지며, `onViewAttachedToWindow()`로 화면에 붙습니다. 스크롤로 화면을 벗어나면 `onViewDetachedFromWindow()`, 재활용이 확정되면 `onViewRecycled()`가 호출됩니다.

중요한 것은 **재활용된 뒤 어디로 가느냐**입니다. 자리 정보를 기억하는 CachedViews로 가면 바인딩 없이 복귀하고, RecycledViewPool로 가면 자리 정보가 지워져 반드시 다시 바인딩됩니다. **재활용 목적지가 다음번 비용을 결정합니다.**

리소스 해제는 `onViewRecycled()`에서 하며, 애니메이션이 진행 중이라 재활용에 실패하면 `onFailedToRecycleView()`가 호출됩니다.

>Q) RecycledViewPool이란 무엇이며, 뷰 아이템 렌더링을 최적화하는 데 어떻게 사용할 수 있나요?

**뷰의 모양(viewType)별로 쓰지 않는 ViewHolder를 보관하는 창고**입니다. 기본 보관 개수는 모양당 5개이고, 여기서 꺼낸 뷰는 자리 정보가 없으므로 반드시 데이터를 다시 채웁니다.

- **보관 개수 조정** — 한 화면에 12개가 보이는 그리드라면 기본값 5로는 풀이 넘쳐 뷰가 그냥 버려집니다.
- **풀 공유** — ViewPager2의 탭이나 중첩된 가로 리스트끼리 풀을 공유하면 이미 만들어 둔 뷰를 씁니다. 단, 어댑터 간 viewType 번호가 겹치면 엉뚱한 레이아웃이 나옵니다.
- **모양 개수 줄이기** — 유형이 많을수록 풀이 쪼개져 재사용 기회가 분산됩니다.

다만 풀은 **가장 마지막에 뒤지는 곳**입니다. 그 앞의 캐시에서 뷰를 찾으면 바인딩 비용 자체가 없으므로, `notifyDataSetChanged()` 대신 DiffUtil을 써서 **앞쪽 경로를 살려 두는 것이 풀 설정을 조정하는 것보다 효과가 큽니다.**