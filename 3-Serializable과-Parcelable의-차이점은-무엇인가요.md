# Serializable과 Parcelable

## 🎯 실전 질문

> 안드로이드에서 Serializable과 Parcelable의 차이점은 무엇이며, 일반적으로 컴포넌트 간 데이터 전달에 Parcelable이 선호되는 이유는 무엇인가요?

| 기능 | Serializable | Parcelable |
|------|--------------|------------|
| 유형 | 표준 Java 인터페이스 | 안드로이드에 특화된 인터페이스 |
| 성능 | 느림, 리플렉션 사용 | 빠름, 안드로이드에 최적화됨 |
| 가비지 생성 | 더 많은 가비지 생성 (더 많은 객체) | 더 적은 가비지 생성 (효율적) |
| 사용 사례 | 일반적인 Java 사용에 적합 | 안드로이드, 특히 IPC에 선호됨 |

안드로이드 데이터 전달, 특히 IPC나 Activity 또는 Service 간 데이터 전달에는 성능이 중요합니다. 
Parcelable은 리플랙션을 사용하지 않고, Binder IPC에 최적화되어 있어 속도가 빠르고 가비지 생성이 적기 때문에 선호 됩니다. 

## 🤔 관련 질문

- [안드로이드에서 IPC 필요한 경우](https://github.com/android-afterhours/2026-android-tech-book-study/issues/78)
- [Parcel API 보충 설명](https://github.com/android-afterhours/2026-android-tech-book-study/issues/79)