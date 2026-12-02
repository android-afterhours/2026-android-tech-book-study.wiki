# 오프라인 우선(Offline-first) 아키텍처

> 로컬에 저장된 데이터를 기준으로 동작하게 해서 네트워크가 없어도 앱이 원활하게 작동하고, 연결이 복원되면 원격 서버와 동기화하는 설계 방식

## 핵심 개념

### 1. 로컬 데이터 지속성 (Local Data Persistence)

오프라인 우선 전략은 로컬 저장소에서 시작한다.
구조화된 로컬 데이터는 Room이 권장되며, 오프라인 상태에서도 데이터를 읽고 수정할 수 있다.
Room은 코루틴, Flow, LiveData와 함께 동작해 UI에 반응형으로 업데이트를 전달한다.

### 2. 데이터 동기화 (Data Synchronization)

로컬과 원격 데이터를 동기화해 일관성을 보장한다.
WorkManager를 쓰면 네트워크 연결 같은 조건이 충족됐을 때 동기화 작업을 실행하고, 실패한 작업은 자동으로 재시도한다.

### 3. 캐시 및 가져오기 정책 (Cache and Fetch Policies)

- 읽기: 먼저 로컬 저장소에서 가져오고, 필요할 때만 네트워크에 새 데이터를 요청한다.
- 쓰기: 변경 사항을 로컬에 먼저 기록하고, 백그라운드에서 서버와 동기화한다.

### 4. 충돌 해결 (Conflict Resolution)

로컬과 원격 데이터가 서로 다를 때의 해결 전략이 필요하다.

- 최신 데이터 우선: 가장 최근 변경 사항을 우선한다.
- 사용자 정의: 사용자가 직접 고르거나 도메인별 규칙을 적용한다.

## 실제 구현 (Room + WorkManager)

- 엔티티에 `isSynced` 플래그를 두어 서버와 동기화됐는지 표시한다.
- DAO에서 `isSynced = 0`인 미동기화 데이터를 조회하고, 동기화 성공 후 `isSynced = 1`로 바꾼다.
- `SyncWorker`(`CoroutineWorker`)가 미동기화 데이터를 서버로 보내고, 실패하면 `Result.retry()`로 재시도한다.
- 앱 시작 시 한 번 동기화가 필요하면 **App Startup**으로 `SyncWorker`를 트리거할 수 있다. (Now in Android의 `SyncWorker`, `SyncInitializer` 참고)

```kotlin
@Entity
data class Article(
    @PrimaryKey val id: Int,
    val title: String,
    val content: String,
    val isSynced: Boolean = false
)

@Query("SELECT * FROM Article WHERE isSynced = 0")
suspend fun getUnsyncedArticles(): List<Article>

@Query("UPDATE Article SET isSynced = 1 WHERE id = :articleId")
suspend fun markArticleAsSynced(articleId: Int)
```

## 정리

1. 로컬 데이터 저장은 Room
2. 백그라운드 동기화는 WorkManager
3. 명확한 캐시(읽기·쓰기) 정책
4. 충돌 해결 메커니즘

## 실전 질문

Q) 네트워크가 자주 끊기는 국가 및 지역에서도 원활한 사용자 경험을 보장하기 위해 오프라인 우선 기능을 어떻게 설계하시겠습니까?

- 읽기: 화면은 Room만 `Flow`로 구독하고, 네트워크 응답은 Room에 저장만 한다. 네트워크와 관계없이 화면이 바로 뜬다.
- 쓰기: 수정은 Room에 먼저 저장하고(`isSynced = false`), 서버 반영은 WorkManager에 네트워크 연결 조건을 걸어 맡긴다.
- 실패: `Result.retry()`로 재시도한다.
- UX: 오프라인 상태나 동기화 대기 항목을 화면에 표시한다.

Q) 로컬 Room 데이터베이스 변경 사항을 백엔드 서버의 최신 데이터와 동기화하는 데 어떤 전략을 사용할 것이고, 로컬 및 백엔드 데이터가 모두 변경되었을 때 충돌을 어떻게 해결하시겠습니까?

- 동기화 전략

로컬 변경분은 `isSynced` 같은 플래그로 추적해 서버로 올린다(push).
서버 변경분은 마지막 동기화 시점이나 버전 이후의 데이터만 받아와 Room에 반영한다(pull).

- 충돌 해결

각 데이터에 `updatedAt`이나 버전 번호를 둔다.
단순한 데이터는 최신 변경 우선(Last Write Wins)으로 처리한다.
덮어쓰면 안 되는 데이터는 서버가 버전 불일치를 거절하게 하고, 필드 단위로 병합하거나 사용자에게 선택을 맡기는 등 도메인 규칙으로 해결한다.

💡 관련 질문

- [[Q65] 캐싱데이터의 임계](https://github.com/android-afterhours/2026-android-tech-book-study/issues/165)
- [[Q65] 오프라인 우선 접근 방식에서의 네트워크 타임아웃 처리](https://github.com/android-afterhours/2026-android-tech-book-study/issues/167)