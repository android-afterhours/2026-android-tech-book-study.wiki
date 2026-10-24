<h1>Q57</h1>
<blockquote>
<p>Jetpack Paging 라이브러리는 어떤 메커니즘으로 동작하나요?</p>
</blockquote>


---

### 1. Paging의 위치 — "페이지 단위 로딩"을 레이어별 책임으로 쪼갠 라이브러리

대규모 목록을 한 번에 받으면 메모리와 트래픽을 낭비하고, 직접 페이지를 관리하면 중복 요청·캐싱·에러·재시도를 전부 손으로 짜야 합니다. Paging 3는 이 일을 **데이터 → ViewModel → UI 세 레이어의 네 가지 객체**로 나눠 맡깁니다.

```
Repository              ViewModel                        UI
PagingSource ─┐         Pager ──▶ Flow<PagingData> ──▶ PagingDataAdapter (RecyclerView)
RemoteMediator┘ (선택)        .cachedIn(viewModelScope)   LazyPagingItems   (Compose)
   ▲ 로컬 DB·네트워크                                       ▲ 스크롤 → 다음 페이지 요청
```

| 구성 요소 | 레이어 | 역할 |
| --- | --- | --- |
| **`PagingSource<Key, Value>`** | 데이터 | `load(params)`로 **한 페이지**를 가져오는 방법 정의. `LoadResult.Page / Error / Invalid` 반환 |
| **`RemoteMediator`** (선택) | 데이터 | 네트워크 결과를 **로컬 DB에 캐시**. DB가 단일 진실 공급원(SSOT)이 되는 구조 |
| **`Pager` + `PagingConfig`** | ViewModel | `pageSize`, `prefetchDistance`, `enablePlaceholders` 등 설정으로 `Flow<PagingData>` 생성 |
| **`PagingData`** | ViewModel | `PagingSource` 인스턴스 하나에 대응하는 페이징 데이터 스트림. 불변, 내부에 로드 이벤트 채널을 가짐 |
| **`PagingDataAdapter`** / `LazyPagingItems` | UI | 아이템 표시 + 스크롤 위치를 **ViewportHint**로 되돌려 다음 로드를 트리거. `loadStateFlow` 제공 |

Paging 2의 `PageKeyedDataSource`·`PositionalDataSource`·`ItemKeyedDataSource`는 Paging 3에서 **`PagingSource` 하나**로 통합되었고, 코루틴·Flow가 기본 API이고(load()가 suspend, 출력이 Flow<PagingData>), LiveData·RxJava는 그 위의 변환으로 제공되며, 새로고침·재시도·취소가 내장되었습니다.

```kotlin
class ExamplePagingSource(private val api: ApiService) : PagingSource<Int, Item>() {
    override suspend fun load(params: LoadParams<Int>): LoadResult<Int, Item> {
        val page = params.key ?: 1                                   // 첫 로드는 key가 null
        return try {
            val res = api.getItems(page, params.loadSize)
            LoadResult.Page(
                data = res.items,
                prevKey = if (page == 1) null else page - 1,         // null = 그 방향 끝
                nextKey = if (res.items.isEmpty()) null else page + 1,
            )
        } catch (e: IOException) { LoadResult.Error(e) }             // 네트워크 실패
          catch (e: HttpException) { LoadResult.Error(e) }           // 2xx 외 응답
    }

    override fun getRefreshKey(state: PagingState<Int, Item>): Int? =   // 새로고침 시 어디서부터 다시 읽을지
        state.anchorPosition?.let { pos ->
            state.closestPageToPosition(pos)?.prevKey?.plus(1) ?: state.closestPageToPosition(pos)?.nextKey?.minus(1)
        }
}

// Repository / ViewModel
val items: Flow<PagingData<Item>> = Pager(PagingConfig(pageSize = 20)) { ExamplePagingSource(api) }
    .flow
    .cachedIn(viewModelScope)

// UI
lifecycleScope.launch { viewModel.items.collectLatest { adapter.submitData(it) } }
```

---

### 2. 내부 구조 — generation과 ViewportHint

"스크롤하면 다음 페이지를 불러온다"를 한 문장으로 끝내지 말고 **누가 누구에게 신호를 보내는지** 말할 수 있어야 합니다.

**(1) `Pager`는 `PageFetcher`를 만들고, `PageFetcher`는 `PagingSource` 인스턴스마다 하나의 generation을 돌린다**

`generation`은 Paging 내부 소스(`PageFetcherSnapshot`의 `generationId`)에서 쓰는 용어로, **`PagingSource` 인스턴스 하나와 그에 묶인 로드 상태·페이지 목록의 수명 단위**입니다. 아래부터는 이 뜻으로 씁니다.

- `pagingSourceFactory`가 호출되어 `PagingSource` 인스턴스가 생기면, 그 인스턴스에 묶인 `PageFetcherSnapshot`이 **하나의 generation**입니다. generation 하나가 `PagingData` 하나를 내보냅니다.
- `PagingSource`는 **불변 데이터셋을 가정**합니다. 데이터가 바뀌면 `invalidate()`를 호출해 현재 generation을 끝내고, 팩토리로 **새 `PagingSource`를 만들어 새 generation**을 시작합니다. Room이 반환하는 `PagingSource`는 테이블 변경 시 자동으로 `invalidate()`를 호출합니다.
- 새 generation의 첫 로드 키는 이전 generation의 `getRefreshKey(state)`가 돌려준 값입니다. 사용자가 보던 위치(`anchorPosition`) 근처부터 다시 읽어 **스크롤 위치가 튀지 않게** 하는 장치입니다.

**(2) UI는 데이터를 "받기만" 하는 것이 아니라 "힌트를 되돌려 보낸다"**

`PagingDataAdapter.getItem(position)` / `LazyPagingItems[index]`가 호출될 때마다 접근 위치가 **`ViewportHint`** 로 `PageFetcherSnapshot`에 전달됩니다. 표시된 아이템 끝에서 `prefetchDistance` 이내에 접근하면 `APPEND`(또는 `PREPEND`) 로드가 시작됩니다. 즉 "무한 스크롤"은 어댑터가 구현한 것이 아니라, **아이템 접근 자체가 로드 요청 신호**라서 생깁니다.

**(3) `cachedIn(viewModelScope)` = `shareIn(scope, Lazily, replay = 1)`**

`PagingData` 스트림을 멀티캐스트하고 마지막 값을 재생합니다. 회전 후 새 Activity가 다시 `collect`해도 **네트워크를 다시 타지 않고** 캐시된 페이지를 그대로 받는 이유입니다. 반드시 `ViewModel`의 스코프에 걸어야 하고, `map`/`filter` 같은 변환은 `cachedIn` **앞**에 두어야 변환 결과까지 캐시됩니다.

---

## 실전 질문 답변 정리 ①

> Paging 라이브러리는 데이터 로딩 중 오류를 어떻게 처리하며, 페이지네이션된 데이터 흐름에서 오류 처리 및 재시도 메커니즘을 구현하기 위해 사용해 본 전략은 무엇인가요?
> 

---

### 3. 오류가 UI까지 오는 경로

```
PagingSource.load()  ─▶ LoadResult.Error(e)
RemoteMediator.load() ─▶ MediatorResult.Error(e)
        │
PageFetcherSnapshot: 해당 LoadType(REFRESH/PREPEND/APPEND)의 상태를 LoadState.Error(e)로 기록
        │               → 그 방향의 후속 로드는 "재시도 전까지" 중단
        ▼
CombinedLoadStates ─▶ adapter.loadStateFlow / addLoadStateListener / lazyPagingItems.loadState
```

**예외를 던지지 않고 값으로 돌려주는 것**이 설계의 핵심입니다. `load()` 안에서 예외가 밖으로 새면 Paging은 상태를 기록할 수 없으니, 예상 가능한 실패(`IOException`, `HttpException`)는 반드시 `LoadResult.Error`로 감싸야 합니다.

**`LoadState`의 세 형태와 `CombinedLoadStates`**

| 상태 | 의미 |
| --- | --- |
| `LoadState.NotLoading(endOfPaginationReached)` | 진행 중인 로드 없음. `endOfPaginationReached = true`면 그 방향 끝 |
| `LoadState.Loading` | 로드 진행 중 |
| `LoadState.Error(error)` | 실패. `error`에 원본 `Throwable` |

`CombinedLoadStates`는 이것을 **방향 3개 × 출처 2개**로 제공합니다.

| 필드 | 뜻 | UI 반응 |
| --- | --- | --- |
| `refresh` | 초기 로드·새로고침 | 전체 화면 스피너 / 전체 화면 에러 + 재시도 |
| `append` | 리스트 끝 추가 로드 | 푸터 스피너 / 푸터 에러 + 재시도 |
| `prepend` | 리스트 앞 추가 로드 | 헤더 |
| `source.*` | `PagingSource`(로컬 DB) 상태 | DB에서 읽는 중 |
| `mediator.*` | `RemoteMediator`(네트워크) 상태. 미사용 시 `null` | 네트워크 실패 표시 |

`refresh`·`append`·`prepend`는 `source`와 `mediator`를 **합친 값**입니다. RemoteMediator 구조에서 캐시가 이미 있는데도 합친 `refresh`가 `Loading`이라 스피너가 잠깐 뜨는 현상은, `source.refresh`와 `mediator.refresh`를 **분리해서** 보면 해결됩니다.

### 4. `retry()` vs `refresh()` vs `invalidate()` — 세 호출의 차이

```kotlin
// androidx.paging.PageFetcher (요약)
fun retry()   { retryEvents.send(Unit) }                                        // "실패한 것만 다시"
fun refresh() { loadRequests.send(LoadRequest.Refresh(triggerRemoteRefresh = true)) }  // "처음부터 다시"
private fun invalidate() { loadRequests.send(LoadRequest.Refresh(triggerRemoteRefresh = false)) }  // "소스가 바뀜"
```

| 호출 | 하는 일 | generation | 원격 새로고침 |
| --- | --- | --- | --- |
| **`retry()`** | `sourceLoadStates` 중 **`Error`인 방향만** 골라 저장해 둔 `ViewportHint`로 같은 로드를 다시 실행. `RemoteMediator`에도 `retryFailed()` 전달 | 유지 | ❌ |
| **`refresh()`** | 현재 `PagingSource`를 무효화하고 **새 generation** 시작. `getRefreshKey()` 위치부터 로드 | 새로 | ✅ (`RemoteMediator.load(REFRESH)`) |
| **`PagingSource.invalidate()`** | 새 generation 시작 (Room 변경 시 자동) | 새로 | ❌ |

내부코드를 보면 다음과 같은 사항도 있습니다.

- `nextLoadKeyOrNull()`에 "**에러 상태면 재시도 전까지 로드를 건너뛴다**"는 조건이 있습니다. 네트워크가 끊긴 채 스크롤해도 요청이 폭주하지 않는 이유이자, **재시도 버튼 없이는 그 방향이 영원히 멈춘다**는 뜻이기도 합니다.
- `retry()`는 `Channel.RENDEZVOUS`로 받아 **연타해도 한 번만** 처리됩니다. 에러 상태가 아닌 방향은 건드리지 않으므로, 성공한 페이지를 날리지 않고 실패한 요청만 다시 보냅니다. "로딩 실패 → 재시도"에는 `retry()`, "당겨서 새로고침"에는 `refresh()`가 맞습니다.

### 5. 전략 — 실패 위치에 따라 다르게 보여 준다

**(1) 초기 로드 실패는 전체 화면, 추가 로드 실패는 푸터**

```kotlin
// RecyclerView
recyclerView.adapter = pagingAdapter.withLoadStateHeaderAndFooter(
    header = ItemLoadStateAdapter { pagingAdapter.retry() },     // prepend 상태를 자동으로 받음
    footer = ItemLoadStateAdapter { pagingAdapter.retry() },     // append 상태를 자동으로 받음
)

lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        pagingAdapter.loadStateFlow.collectLatest { states ->
            val refresh = states.refresh
            progress.isVisible   = refresh is LoadState.Loading
            errorView.isVisible  = refresh is LoadState.Error
            recyclerView.isVisible = refresh is LoadState.NotLoading
            (refresh as? LoadState.Error)?.let { errorText.text = it.error.toUserMessage() }
        }
    }
}
retryButton.setOnClickListener { pagingAdapter.retry() }
swipeRefresh.setOnRefreshListener { pagingAdapter.refresh() }
```

```kotlin
// LoadStateAdapter — 푸터/헤더 한 칸짜리 어댑터
class ItemLoadStateAdapter(private val retry: () -> Unit) : LoadStateAdapter<LoadStateViewHolder>() {
    override fun onBindViewHolder(holder: LoadStateViewHolder, loadState: LoadState) = holder.bind(loadState, retry)
    override fun onCreateViewHolder(parent: ViewGroup, loadState: LoadState) = LoadStateViewHolder.create(parent)
}
```

`withLoadStateHeaderAndFooter`는 내부적으로 `addLoadStateListener { header.loadState = it.prepend; footer.loadState = it.append }`를 걸고 `ConcatAdapter`로 묶습니다. `LoadStateAdapter`는 상태가 `Loading`이거나 `Error`일 때만 아이템 1개를 표시합니다.

```kotlin
// Compose
val items = viewModel.items.collectAsLazyPagingItems()
when (val s = items.loadState.refresh) {
    is LoadState.Loading -> FullScreenLoading()
    is LoadState.Error   -> FullScreenError(s.error) { items.retry() }
    else -> LazyColumn {
        items(items.itemCount) { i -> items[i]?.let { ItemRow(it) } }
        when (val a = items.loadState.append) {
            is LoadState.Loading -> item { FooterLoading() }
            is LoadState.Error   -> item { FooterError(a.error) { items.retry() } }
            else -> Unit
        }
    }
}
```

**(2) 에러의 종류로 분기한다**

`LoadState.Error.error`는 `load()`가 감싼 `Throwable` 그대로입니다. 네트워크 단절(`IOException`)은 "연결을 확인하세요 + 재시도", 인증 만료(`HttpException` 401)는 재시도가 아니라 로그인 화면 이동, 서버 오류(5xx)는 재시도처럼 **원인별로 다른 동작**을 배선합니다. `PagingSource`에서 도메인 예외로 변환해 두면 UI에서 `when`으로 분기하기 쉽습니다.

**(3) 자동 재시도는 "조건부 + 횟수 제한"으로**

```kotlin
// 네트워크 복구 시 자동 재시도 (연타·무한 루프 방지)
lifecycleScope.launch {
    pagingAdapter.loadStateFlow
        .map { it.hasError }                 // source 또는 mediator 어느 쪽이든 에러
        .distinctUntilChanged()
        .filter { it }
        .collect { connectivity.awaitOnline(); pagingAdapter.retry() }
}
```

`PagingSource.load()` 안에서 지수 백오프로 몇 번 재시도한 뒤 `LoadResult.Error`를 반환하는 방법도 있지만, 이 경우 사용자에게는 그동안 `Loading`만 보이므로 **횟수를 작게** 잡아야 합니다. 서버 에러(5xx)만 자동 재시도하고 4xx는 즉시 에러로 넘기는 식으로 좁힙니다.

**(4) RemoteMediator 구조에서는 "캐시는 보여 주고, 네트워크 실패만 알린다"**

```kotlin
override suspend fun load(loadType: LoadType, state: PagingState<Int, Item>): MediatorResult = try {
    val key = when (loadType) { REFRESH -> null; PREPEND -> return MediatorResult.Success(true); APPEND -> remoteKeyDao.nextKey() }
    val res = api.getItems(key ?: 1, state.config.pageSize)
    db.withTransaction {                                           // 데이터와 키를 한 트랜잭션에
        if (loadType == REFRESH) { itemDao.clearAll(); remoteKeyDao.clear() }
        remoteKeyDao.insert(RemoteKey(nextKey = key?.plus(1)))
        itemDao.insertAll(res.items)
    }
    MediatorResult.Success(endOfPaginationReached = res.items.isEmpty())
} catch (e: IOException) { MediatorResult.Error(e) } catch (e: HttpException) { MediatorResult.Error(e) }
```

이 구조에서는 `source`(DB)는 거의 실패하지 않고 `mediator`(네트워크)만 실패합니다. 따라서 **목록은 `source` 기준으로 계속 보여 주고**, `mediator.refresh is Error`일 때만 스낵바로 "최신 데이터를 가져오지 못했습니다 + 재시도"를 띄우는 것이 오프라인 우선 UX입니다. `initialize()`에서 캐시가 신선하면 `SKIP_INITIAL_REFRESH`를 돌려주면 불필요한 네트워크 요청도 줄어듭니다.

**(5) 데이터가 바뀌어 결과가 어긋나는 경우는 `LoadResult.Invalid`**

`LIMIT/OFFSET` 기반 소스에서 로드 도중 DB가 바뀌면 중복·누락이 생깁니다. 로드 후 소스가 무효화됐는지 확인하고 **`LoadResult.Invalid`** 를 반환하면 Paging이 그 generation의 대기 중인 로드를 모두 버리고 새 generation을 시작합니다. 에러로 표시되지 않고 조용히 다시 읽는 경로입니다.

<aside>
💡

**답변 구조**: ① 예외를 던지지 않고 `LoadResult.Error`/`MediatorResult.Error`로 돌려준다 → ② 방향별·출처별 `LoadState.Error`로 UI에 노출된다 → ③ 에러 상태인 방향은 재시도 전까지 로드가 멈춘다 → ④ 실패 위치(refresh/append)에 따라 전체 화면·푸터로 나눠 `retry()`, 새로고침은 `refresh()` → ⑤ 에러 종류별 분기와 조건부 자동 재시도. 이 순서면 "메커니즘"과 "전략"이 한 번에 설명됩니다.

</aside>

---

### 6. 자주 틀리는 포인트

| 실수 | 결과 | 교정 |
| --- | --- | --- |
| `load()`에서 예외를 그대로 던짐 | 상태 기록 없이 수집 코루틴이 죽음 | `try/catch` → `LoadResult.Error` |
| `cachedIn` 없이 `Flow<PagingData>`를 UI에서 수집 | 회전마다 처음부터 재로드 | `.cachedIn(viewModelScope)` |
| `submitData`를 `collect`로 호출 | 이전 `PagingData` 처리가 끝나지 않아 교착 | `collectLatest` |
| `enablePlaceholders = true`인데 `getItem()` null 미처리 | NPE | null 바인딩 지원하거나 플레이스홀더 끄기 |
| "재시도"에 `refresh()` 사용 | 성공한 페이지까지 버리고 처음부터 | 실패 복구는 `retry()` |
| `pageSize`가 화면보다 작음 | 첫 화면이 비어 보이고 연속 요청 | 화면 아이템 수의 수 배로, `initialLoadSize` 조정 |

---

### 7. `PagingConfig` — 로드 크기와 시점을 정하는 파라미터

| 파라미터 | 기본값 | 의미 | 조정 기준 |
| --- | --- | --- | --- |
| `pageSize` | 필수 | 한 번에 요청할 항목 수. `LoadParams.loadSize`로 전달 | 화면에 보이는 수의 **수 배**. 너무 작으면 요청이 잦고, 너무 크면 첫 응답이 느림 |
| `initialLoadSize` | `pageSize * 3` | 첫 REFRESH 로드 크기 | 첫 화면을 채우고도 여유가 있어야 바로 APPEND가 뜨지 않음. API가 페이지 번호 기반이면 `pageSize`와 **같게** 두어야 키 계산이 꼬이지 않음 |
| `prefetchDistance` | `pageSize` | 끝에서 몇 개 남았을 때 다음 로드를 시작할지 | 0이면 끝에 닿아야 로드. 클수록 매끄럽지만 트래픽 증가 |
| `enablePlaceholders` | `true` | 전체 개수를 알 때 아직 로드 안 된 자리를 `null`로 표시 | `true`면 `getItem()`이 null일 수 있음. 스크롤바 크기가 정확해지는 대신 null 바인딩 필요 |
| `maxSize` | 무제한 | 메모리에 유지할 최대 항목 수. 초과 시 반대쪽 페이지 드롭 | 긴 피드에서 메모리 상한. 최소 `pageSize + 2 * prefetchDistance` |
| `jumpThreshold` | 미정의 | 스크롤이 이 거리 이상 점프하면 현재 generation을 버리고 그 위치에서 재로드 | 빠른 스크롤 시 중간 페이지를 전부 로드하는 낭비 방지. `jumpingSupported = true` 필요 |

<aside>
💡

**`initialLoadSize` 함정**: 페이지 번호 기반 API에서 기본값 `pageSize * 3`을 그대로 두면 첫 요청이 60개를 받아 오는데 `nextKey = page + 1`로 두면 2페이지부터 **중복**됩니다. `initialLoadSize = pageSize`로 맞추거나 `load()`에서 `params.loadSize`로 다음 키를 계산해야 합니다.

</aside>

---

### 8. `PagingData` 변환 — 구분선·필터·매핑

```kotlin
val items: Flow<PagingData<FeedItem>> = Pager(config) { FeedPagingSource(api) }.flow
    .map { pagingData ->
        pagingData
            .filter { it.isVisible }                                   // 아이템 제거 (개수는 줄지만 페이지 요청은 그대로)
            .map { FeedItem.Post(it.toUi()) }                          // 타입 변환
            .insertSeparators { before, after ->                       // 날짜 헤더 삽입
                if (after != null && before?.date != after.date) FeedItem.DateHeader(after.date) else null
            }
    }
    .cachedIn(viewModelScope)                                           // 변환 뒤에 캐시
```

변환은 `Flow<PagingData>`가 아니라 **`PagingData` 안쪽**에서 일어나며, 각 페이지가 도착할 때 지연 적용됩니다. `insertSeparators`는 `before == null`(리스트 처음)·`after == null`(리스트 끝) 경계를 넘겨주므로 헤더·푸터도 같은 함수로 만듭니다. `cachedIn`을 변환 **앞**에 두면 회전 후 변환이 다시 실행되고, 뒤에 두면 변환 결과가 캐시됩니다.

**Room 통합**: DAO가 `fun pagingSource(): PagingSource<Int, Entity>`를 반환하도록 선언하면 Room이 `LIMIT/OFFSET` 기반 `PagingSource`를 생성하고, 테이블 변경 시 `invalidate()`까지 호출합니다. `RemoteMediator`와 조합하면 네트워크 → DB 쓰기 → DB 무효화 → UI 갱신 순서로 흐르며, UI는 DB만 바라봅니다.

---

### 9. 테스트 — `TestPager`와 `asSnapshot()`

```kotlin
// paging-testing
@Test fun `첫 페이지 로드`() = runTest {
    val source = FeedPagingSource(fakeApi)
    val pager = TestPager(PagingConfig(pageSize = 20), source)
    val page = pager.refresh() as LoadResult.Page
    assertEquals(20, page.data.size)
    assertEquals(2, page.nextKey)
    assertNull(page.prevKey)
}

@Test fun `네트워크 실패는 Error로 전달`() = runTest {
    fakeApi.failWith(IOException())
    val result = TestPager(PagingConfig(20), FeedPagingSource(fakeApi)).refresh()
    assertTrue(result is LoadResult.Error)
}

@Test fun `ViewModel 스트림 스냅샷`() = runTest {
    val list: List<FeedItem> = viewModel.items.asSnapshot { scrollTo(index = 50) }   // 스크롤을 흉내 내 50번째까지 로드
    assertEquals(60, list.size)
}
```

`TestPager`는 `PagingSource` 단위 테스트(키 계산·에러 변환), `asSnapshot()`은 `Flow<PagingData>`를 실제 로딩 로직 그대로 돌려 `List`로 펼치는 통합 테스트입니다. `getRefreshKey`는 `pager.getPagingState(anchorPosition)`로 만든 상태를 넘겨 검증합니다.

---

### 참고 자료

- [Paging 라이브러리 개요 — Android Developers](https://developer.android.com/topic/libraries/architecture/paging/v3-overview)
- [페이징된 데이터 로드 및 표시 — Android Developers](https://developer.android.com/topic/libraries/architecture/paging/v3-paged-data)
- [로드 상태 관리 — Android Developers](https://developer.android.com/topic/libraries/architecture/paging/load-state)
- [네트워크와 데이터베이스에서 페이징 (RemoteMediator) — Android Developers](https://developer.android.com/topic/libraries/architecture/paging/v3-network-db)
- [PageFetcher.kt 소스 — androidx](https://github.com/androidx/androidx/blob/androidx-main/paging/paging-common/src/commonMain/kotlin/androidx/paging/PageFetcher.kt)
- [PageFetcherSnapshot.kt 소스 — androidx](https://github.com/androidx/androidx/blob/androidx-main/paging/paging-common/src/commonMain/kotlin/androidx/paging/PageFetcherSnapshot.kt)
- [PagingData 변환 — Android Developers](https://developer.android.com/topic/libraries/architecture/paging/v3-transform)
- [Paging 테스트 — Android Developers](https://developer.android.com/topic/libraries/architecture/paging/test)

### 관련 질문
- [[Q57] 페이징 직접 구현](https://github.com/android-afterhours/2026-android-tech-book-study/issues/159)