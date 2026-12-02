62. 대규모 데이터 셋을 효율적으로 로드하는 데 왜 페이징 기법이 필요하고, RecyclerView로 구현해 본 경험이 있나요?


# 페이징 기법

> 대규모 데이터 셋을 작은 청크(페이지) 단위로 나눠 로드하여, 메모리 사용량과 초기 로드 시간을 줄이고 부드러운 스크롤을 제공하는 방식

## 페이징이 필요한 이유

- 메모리: 데이터를 작은 페이지로 로드하므로 메모리 사용량이 줄어 OOM 같은 메모리 부족 문제를 방지한다.
- 초기 로드 시간: 한 번에 전부 가져오지 않고 현재 화면에 필요한 데이터만 가져와 렌더링하므로 초기 로드가 빨라진다.
- 네트워크: 더 필요한 데이터는 필요할 때만 요청하므로, 대역폭이 제한된 환경에서도 리소스를 효율적으로 사용한다.
- 사용자 경험: 스크롤에 맞춰 데이터를 동적으로 로드해, 무한 스크롤이나 대규모 데이터 소스에서도 부드럽고 반응성 좋은 화면을 제공한다.

## 페이징 시스템 직접 구현

### 1. RecyclerView.Adapter 및 ViewHolder 생성

`RecyclerView.Adapter` 또는 `ListAdapter`와 ViewHolder를 만든다.
Adapter는 데이터 소스를 관리하고, ViewHolder는 각 아이템이 렌더링되는 방식을 정의한다.
`ListAdapter`를 쓰면 `DiffUtil.ItemCallback`(`areItemsTheSame`, `areContentsTheSame`)으로 변경된 아이템만 효율적으로 갱신할 수 있다.

### 2. addOnScrollListener로 스크롤 감지

`onScrolled()`에서 `findLastVisibleItemPosition()`으로 마지막으로 보이는 아이템 위치를 구하고, 전체 아이템 수(`itemCount`)와 비교한다.
끝에 도달하기 전에 미리 다음 데이터를 가져오도록 **임계값(threshold)**을 두어 스크롤 중 지연이나 끊김을 막는다.
로딩 중에는 다시 요청하지 않도록 `isLoading` 상태를 함께 확인한다.

```kotlin
if (lastVisiblePosition + threshold >= totalItemCount && totalItemCount > 0 && !viewModel.isLoading.value) {
    viewModel.loadNextPage()
}
```

### 3. Adapter에 새 데이터 추가

`loadNextPage()`로 받아온 새 데이터를 기존 데이터 뒤에 이어 붙인다. (`ListAdapter`는 합친 리스트를 `submitList()`로 전달)

직접 구현 외에 **Jetpack Paging 라이브러리**나 `RecyclerViewPaginator` 같은 오픈 소스로도 구현할 수 있다.

## 실전 질문

Q) 앱이 1000개의 데이터 셋을 가져와 리스트에 표시해야 한다고 가정해 봅시다. 원활한 스크롤을 보장하고 메모리 사용량을 줄이기 위해 효율적인 페이징 시스템을 어떻게 구현하시겠습니까?

- 1000개를 한 번에 받지 않고, 서버나 DB에서 한 페이지(예: 20~30개) 단위로 나눠 가져온다.
- `ListAdapter` + `DiffUtil`로 추가된 아이템만 갱신해 매번 전체를 다시 그리지 않는다.
- 스크롤 리스너에서 임계값만큼 미리 다음 페이지를 요청하고, 로딩 중 중복 요청은 막는다.
- 로컬 캐시나 오프라인 지원이 필요하면 Jetpack Paging(`PagingSource`, `RemoteMediator`)을 쓰는 것도 고려한다.

Q) RecyclerView로 직접 페이징 시스템을 구현할 때 발생할 수 있는 문제는 무엇이며, 원활한 사용자 경험을 제공하기 위해 어떻게 해결할 수 있나요?

- 중복 요청: 스크롤 이벤트가 연속으로 들어와 같은 페이지를 여러 번 요청한다. → `isLoading` 플래그로 막는다.
- 마지막 페이지 이후 요청: 더 가져올 데이터가 없는데 계속 요청한다. → `isLastPage` 상태를 둔다.
- 로딩·에러 표시: 다음 페이지를 불러오는 중이거나 실패했을 때 사용자가 알 수 없다. → 리스트 끝에 로딩·재시도 아이템을 추가한다.
- 끊기는 스크롤: 끝에 도달한 뒤에야 요청하면 잠깐 멈춘다. → 임계값으로 미리 로드한다.
- 비효율적인 갱신: `notifyDataSetChanged()`로 전체를 다시 그린다. → 추가만 일어나면 `notifyItemRangeInserted()`로 추가된 범위만 알리고, 수정·삭제·새로고침이 섞이면 `ListAdapter` + `DiffUtil`로 변경점을 자동 계산한다.