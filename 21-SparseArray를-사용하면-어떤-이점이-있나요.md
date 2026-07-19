# SparseArray

HashMap과 유사하게 정수 키를 객체값에 매핑하는 안드로이드에 최적화된 데이터 구조

Map이나 HashMap보다 메모리 관리 측면에서 효율이 좋고 상황에 따라 성능이 더 좋다.

## 특징

1. 메모리 효율성

SparseArray는 *오토박싱을 피하고 Entry 객체와 같은 추가 데이터 구조에 의존하지 않기 때문에 훨씬 적은 메모리를 소비합니다.

2. 성능

매우 큰 데이터 셋의 경우 HashMap만큼 빠르지는 않지만, SparseArray는 메모리 최적화 덕분에 중간 크기의 데이터 셋에서 더 나은 성능을 제공한다.

3. null 키 값 사용 불가

SparseArray는 키 값으로 기본 정수를 사용하므로 키 값에 null 사용을 허용하지 않는다.

### *오토박싱
`HashMap<Integer, String>`은 키 타입이 `Integer`라서 `map.put(1, "One")` 할 때마다 그 1이 오토박싱돼서 Integer 객체로 감싸진 뒤 저장된다.
항목이 1000개면 `Integer` 객체도 1000개가 힙에 생기는 셈이라, 메모리도 더 쓰고 가비지 컬렉터도 더 바빠진다. 

반면 `SparseArray`는 키를 `int[] 배열`에 원시값 그대로 넣기 때문에 이 박싱이 아예 일어나지 않는다. 

```kotlin
int a = 10;
Integer b = a;   // 오토박싱: int 10 → Integer 객체
int c = b;       // 언박싱: Integer 객체 → int 10
```

## 이점

1. 오토박싱 방지

HashMap<Integer, Object>에서는 키가 Integer 객체로 저장되어 박싱 및 언박싱 작업으로 인한 오버헤드가 발생한다. 
SparseArray는 int 키로 직접 작동하여 메모리와 계산 작업을 절약한다.

2. 메모리 절약

SparseArray는 키와 값을 저장하기 위해 내부적으로 기본 배열을 사용하여, Entry와 같은 여러 객체를 생성하는 HashMap 구현에 비해 메모리 차지 공간을 줄인다.

3. 컴팩트한 데이터 저장에 호율적

적은 수의 키‑값 쌍이 있는 밀도가 낮은(sparse) 데이터 셋이나 키가 넓은 정수 범위에 걸쳐 드문드문 분포된 데이터 셋에 적합합니다.

4. 안드로이드 특화

제한된 리소스 시나리오를 처리하기 위해 안드로이드에 특화된 구조로 설계되어, 안드로이드 UI 컴포넌트에서 View ID를 객체에 매핑하는 등의 시나리오에 특히효과적이다.

## 한계

1. 성능 트레이드오프

SparseArray의 요소 접근은 키 조회를 위해 이진 탐색을 (binary search) 사용하기 때문에 매우 큰 데이터셋의 경우 *HashMap보다 느리다.

2. 정수 키만 사용 가능

정수 키로 제한되어 다른 유형의 키가 필요한 사용 사례에는 적합하지 않다.

### *HashMap보다 느리다.

SparseArray 비용
조회 : 이진 탐색 `O(log n)`
삽입·삭제 : 배열 밀기 `O(n)` 

HashMap 비용
조회 : `O(1)`
삽입·삭제 : `O(1)`

단, 공식 문서에도 언급되어 있듯 수백개 단위에서는 그 성능 차이가 크지 않다고 명시되어 있음 ([관련 문서](https://developer.android.com/reference/android/util/SparseArray))


## 실전 질문

Q) HashMap 대신 SparseArray를 사용하는 것이 어떤 시나리오에서 더 효율적이며, 성능 및 사용성 측면에서 트레이드오프는 무엇인가요?

적합한 시나리오
- "정수 키 + 규모가 크지 않음 + 삽입·삭제가 잦지 않음 + 메모리가 아까운 환경"

트레이드 오프
- 얻는 것 : 오토박싱 회피와 객체 오버헤드 제거
- 잃는 것 : 정수 키로만 제한되고, null 키를 못 쓰며, HashMap처럼 Map 인터페이스를 구현하지 않아서 표준 컬렉션 API(스트림, entrySet 순회 등)와 호환되지 않음

## 💡관련 질문

- [SparseArray 사용 사례](https://github.com/android-afterhours/2026-android-tech-book-study/issues/116)
- [SparseArray vs HashMap 결정 시나리오 체크 리스트 요청](https://github.com/android-afterhours/2026-android-tech-book-study/issues/115)