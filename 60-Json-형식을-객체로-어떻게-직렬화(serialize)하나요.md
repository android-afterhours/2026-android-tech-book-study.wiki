# Q60
 
> Json 형식을 객체로 어떻게 직렬화(serialize)하나요?
 
---
 
- **직렬화(Serialization)**: 객체 → JSON 문자열. 서버로 데이터를 보낼 때
- **역직렬화(Deserialization)**: JSON 문자열 → 객체. 서버 응답을 받을 때
보통 라이브러리를 쓰며, 라이브러리들의 가장 큰 차이는 **"JSON ↔ 객체 변환 코드(어댑터)를 언제 만드느냐"**입니다.
 
| | kotlinx.serialization | Moshi | Gson |
| --- | --- | --- | --- |
| 개발 | JetBrains | Square | Google |
| 어댑터 생성 | **컴파일 타임** (컴파일러 플러그인) | **컴파일 타임** (KSP) 또는 런타임 리플렉션 | **런타임** 리플렉션 |
| Kotlin 기본값·null 안전성 | 지원 | 지원 | 생성자를 건너뛰어서 깨짐 |
| KMP | 지원 | JVM 전용 | JVM 전용 |
 
---
 
### 1. kotlinx.serialization — Kotlin 프로젝트의 기본 선택
 
- **특징**: JetBrains가 만든 Kotlin 전용 라이브러리. `@Serializable`을 붙이면 **컴파일러 플러그인이 변환 코드를 미리 생성**합니다(리플렉션 없음).
- **장점**: Kotlin의 null 안전성·기본값을 그대로 지킴, KMP 지원, JSON 외에 ProtoBuf 등 다른 형식도 지원
```kotlin
@Serializable                                   // 직렬화 가능한 클래스로 표시
data class User(val name: String, val age: Int)
 
val json = """{"name": "John", "age": 30}"""
val user: User = Json.decodeFromString<User>(json)   // JSON → 객체
val serializedJson: String = Json.encodeToString(user) // 객체 → JSON
```
 
---
 
### 2. Moshi — 리플렉션 모드 vs 코드 생성 모드
 
- **특징**: Square가 만든 JSON 라이브러리. Gson과 달리 Kotlin의 null 안전성·기본값을 지원합니다.
- **두 가지 모드**가 있습니다.
| | 리플렉션 모드 | 코드 생성(codegen) 모드 |
| --- | --- | --- |
| 방식 | 런타임에 리플렉션으로 어댑터 생성 (`KotlinJsonAdapterFactory`) | 컴파일 타임에 KSP로 어댑터 생성 (`@JsonClass(generateAdapter = true)`) |
| 장점 | 설정이 간단 | 빠르고, 오류를 컴파일 타임에 잡음 |
| 단점 | 런타임 오버헤드, `kotlin-reflect` 용량 | 빌드 시간 증가 |
 
→ 일반적으로 **codegen 모드를 권장**합니다.
 
**역직렬화 과정** — **값을 먼저 다 읽고, 마지막에 진짜 생성자를 호출**합니다.
 
```kotlin
// codegen이 만드는 UserJsonAdapter.fromJson()을 단순화한 모습
var name: String? = null
var age: Int? = null
reader.beginObject()
while (reader.hasNext()) {
    when (reader.selectName(options)) {        // 키를 인덱스로 매칭
        0 -> name = stringAdapter.fromJson(reader) ?: throw unexpectedNull("name")   // non-null에 null → 예외
        1 -> age = intAdapter.fromJson(reader)
        else -> reader.skipValue()             // 모르는 키는 건너뜀
    }
}
reader.endObject()
return User(
    name = name ?: throw missingProperty("name"),   // 필수 값이 없으면 예외
    age = age ?: 0,
)                                                 // ← 진짜 생성자 호출 (기본값도 적용)
```
 
| 핵심 | 결과 |
| --- | --- |
| 값을 지역 변수에 모았다가 **마지막에 생성자 호출** | null 안전성·기본값이 지켜짐. 문제가 있으면 파싱 시점에 `JsonDataException` |
| 변환 코드를 **컴파일 타임에 생성** | 리플렉션 비용 없음, 난독화에도 안전 |
 
리플렉션 모드(`KotlinJsonAdapterFactory`)도 값을 모은 뒤 `kotlin-reflect`로 **생성자를 호출**하므로 null 안전성·기본값은 지켜집니다. 다만 그 과정을 런타임 리플렉션으로 하므로 느리고 용량이 큽니다.
 
```kotlin
val moshi = Moshi.Builder()
    .add(KotlinJsonAdapterFactory())          // 리플렉션 모드 (codegen이면 불필요)
    .build()
val adapter: JsonAdapter<User> = moshi.adapter(User::class.java)
 
val user: User? = adapter.fromJson("""{"name": "John", "age": 30}""")   // JSON → 객체
val serializedJson: String? = user?.let { adapter.toJson(it) }           // 객체 → JSON
```
 
> 책의 Additional Tips: **MoshiX**는 Kotlin IR 컴파일러 플러그인으로 어댑터를 생성해, KSP나 리플렉션 방식보다 더 최적화된 코드를 만듭니다.
 
---
 
### 3. Gson — 쉽지만 Kotlin과는 잘 안 맞음
 
- **특징**: Google이 만든 Java용 JSON 라이브러리. API가 간단해서 오래 널리 쓰였습니다.
- **방식**: 런타임에 리플렉션으로 필드를 직접 읽고 씁니다. 객체는 **인자 없는 생성자**가 있으면 그것으로, 없으면 **생성자를 아예 호출하지 않고**(`Unsafe.allocateInstance()`) 만듭니다. data class만의 문제는 아니고, 인자 없는 생성자가 없는 모든 클래스가 해당됩니다. Kotlin `data class`는 보통 생성자에 인자가 있어서 대표적인 경우일 뿐입니다.
```kotlin
val gson = Gson()
val user = gson.fromJson("""{"name": "John", "age": 30}""", User::class.java)   // JSON → 객체
val serializedJson = gson.toJson(user)                                           // 객체 → JSON
```
 
**역직렬화 과정** — **빈 객체를 먼저 만들고, JSON을 읽을 때마다 리플렉션으로 필드에 값을 넣습니다.**
 
```kotlin
// ReflectiveTypeAdapterFactory의 read()를 단순화한 모습
val instance = 빈_객체_생성()            // 인자 없는 생성자 또는 Unsafe.allocateInstance()
reader.beginObject()
while (reader.hasNext()) {
    val field = 필드목록[reader.nextName()]  // JSON 키 이름 = 필드 이름(또는 @SerializedName)
    if (field == null) reader.skipValue()     // 모르는 키는 건너뜀
    else field.set(instance, field.어댑터.read(reader))   // 리플렉션으로 필드에 직접 넣기
}
reader.endObject()
return instance
```
 
| 핵심 | 여기서 생기는 문제 |
| --- | --- |
| **빈 객체를 먼저 만든다** (생성자를 안 탐) | non-null에 null이 들어감, 기본값 무시, JSON에 없는 필드는 `null`/`0` 그대로 |
| **리플렉션으로 필드에 값을 넣는다** | 런타임 비용, R8 난독화로 필드 이름이 바뀌면 매칭 실패 |
 
생성자를 건너뛰기 때문에 이런 문제가 생깁니다.
 
```kotlin
data class User(val name: String, val age: Int = 20)
 
val user = Gson().fromJson("""{"age": 30}""", User::class.java)
user.name          // null! (타입은 non-null String인데)
user.name.length   // 여기서 NPE → 파싱이 아니라 "사용할 때" 터짐
 
val user2 = Gson().fromJson("""{"name": "John"}""", User::class.java)
user2.age          // 0 (기본값 20이 적용되지 않음)
```
 
---
 
### 4. Gson 대신 kotlinx.serialization이나 Moshi를 쓰는 이유
 
| 이유 | 설명 |
| --- | --- |
| **Kotlin 지원** | Gson은 Java용이라 기본값, val/var, null 안전성을 제대로 처리하지 못함 |
| **성능** | kotlinx·Moshi(codegen)는 컴파일 타임에 코드를 만들어 리플렉션 비용이 없음 |
| **멀티플랫폼** | kotlinx.serialization만 KMP 지원. Moshi·Gson은 JVM 전용 |
| **컴파일 타임 안전성** | kotlinx·Moshi는 오류를 빌드 때나 파싱 시점에 잡음. Gson은 런타임 크래시로 이어짐 |
 
> 책에 인용된 Jake Wharton(Gson·Moshi 기여자)의 의견: Moshi는 사실상 "Gson v3"라서 옮겨 가기 쉽다. kotlinx.serialization은 기능은 더 적지만 멀티플랫폼이 되고, 자신은 JS와 모델을 공유해야 해서 kotlinx를 쓴다. 당시 단점으로 꼽은 "kotlinx는 스트리밍이 안 된다"는 지금은 `Json.decodeFromStream()`이 생겨서 해결됐습니다.
 
---
 
### 실전 질문 ①
 
> API의 JSON 응답을 Kotlin 데이터 클래스로 어떻게 역직렬화하시겠습니까? 어떤 라이브러리를 선택할 것이고, 그 이유는 무엇인가요?
 
**→ kotlinx.serialization** (Retrofit 컨버터와 함께)
 
```kotlin
@Serializable
data class ArticleResponse(
    val id: Long,
    val title: String,
    @SerialName("published_at") val publishedAt: String,   // JSON 키 이름이 다를 때
    val tags: List<String> = emptyList(),                  // 없으면 기본값
)
 
val networkJson = Json { ignoreUnknownKeys = true }        // 서버가 필드를 추가해도 깨지지 않게
 
val retrofit = Retrofit.Builder()
    .baseUrl(BASE_URL)
    .addConverterFactory(networkJson.asConverterFactory("application/json".toMediaType()))
    .build()
```
 
이유: Kotlin의 null 안전성·기본값을 지키고, 리플렉션이 없고, KMP까지 대비할 수 있습니다. 이미 Moshi(codegen)를 잘 쓰고 있는 프로젝트라면 Moshi도 좋은 선택입니다.
 
---
 
### 실전 질문 ②
 
> Kotlin 데이터 클래스에 정의되지 않은, 누락되거나 추가적인 필드가 있는 JSON을 역직렬화해야 하면 어떻게 처리하실 건가요?
 
| 상황 | 처리 방법 (kotlinx.serialization 기준) |
| --- | --- |
| JSON에 **클래스에 없는 필드**가 있음 | 기본은 예외 → `ignoreUnknownKeys = true`로 무시 |
| 필드가 **누락**됐고 없어도 되는 값 | 프로퍼티에 **기본값**을 주거나 nullable로 선언 (`explicitNulls = false`면 누락 시 null) |
| 필드가 **누락**됐는데 꼭 있어야 하는 값 | non-null + 기본값 없음으로 두면 `MissingFieldException` → 파싱 단계에서 바로 실패시켜 오류로 처리 |
 
참고로 Moshi는 모르는 필드를 기본으로 무시하고, Gson은 누락 필드에 그냥 null/0을 넣습니다(나중에 NPE 위험).
 
---
 
### 참고 자료
 
- [kotlinx.serialization — GitHub](https://github.com/Kotlin/kotlinx.serialization)
- [kotlinx.serialization JSON 기능 가이드](https://github.com/Kotlin/kotlinx.serialization/blob/master/docs/json.md)
- [Moshi — GitHub](https://github.com/square/moshi)
- [Gson — GitHub](https://github.com/google/gson)
- [MoshiX — GitHub](https://github.com/ZacSweers/MoshiX)
- [Why use Moshi over Gson? — r/androiddev](https://www.reddit.com/r/androiddev/comments/684flw/why_use_moshi_over_gson/)
### 관련 질문
 
- [[Q60] Gson 과 kotlinx.serialization](https://github.com/android-afterhours/2026-android-tech-book-study/issues/161)
- [[Q60] 정의되지 않은 enum 값 파싱 처리](https://github.com/android-afterhours/2026-android-tech-book-study/issues/162)
 