## 📚 요약

### 전체 흐름

```
[빌드]  Kotlin/Java → .class → D8(릴리스는 R8) → .dex → APK에 포함
[실행]  ART가 .dex를 로드 → 기계어로 실행
```

- CPU는 .dex를 못 읽는다. 
- 기기마다 CPU가 달라 미리 기계어로 배포할 수 없으므로, 중간 형태인 `.dex`로 배포하고 디바이스에서 런타임이 변환한다.

### Dex 컴파일러 — 빌드 단계

- `.class` 바이트코드를 `.dex`로 변환. 도구는 D8이고 릴리스 빌드에서는 R8이 축소·최적화·난독화까지 수행 (R8 상세는 Q30)
- 64K 참조 제한: DEX 명세는 단일 DEX 파일에서 참조 가능한 메서드를 65,536개로 제한한다. 프레임워크·라이브러리 메서드까지 합산되며, 초과 시 **멀티덱스**로 여러 `.dex`에 나눈다

### Dalvik — ART 이전 런타임

- **JIT 컴파일**: 실행 직전 변환 → 설치는 빠르나 런타임 오버헤드가 큼
- 컴팩트한 .dex 바이트코드 사용
- 레지스터 기반 VM (JVM의 스택 기반과 대비)
- 느린 시작과 높은 CPU 사용으로 대체됨

### ART — Android 5.0(API 21)부터 기본 런타임

- DEX 포맷과 DEX 바이트코드 명세를 실행한다
- **AOT 컴파일** 도입으로 앱 성능 개선. 설치 시 기기 내 dex2oat 도구가 DEX를 입력받아 대상 기기용 실행 파일을 생성
- Dalvik보다 엄격한 설치 시 검증
- **GC 개선**: GC는 자원 소모가 커서 화면 끊김과 UI 반응성 저하를 유발하는데, ART는 이를 여러 방식으로 개선
- ART와 Dalvik은 DEX 바이트코드를 실행하는 호환 런타임이라 Dalvik용 앱도 ART에서 동작한다 (단 일부 기법은 예외)

### 비교
  | Dalvik (JIT) | ART (AOT)
-- | -- | --
컴파일 시점 | 실행 직전 | 미리
앱 시작 | 느림 | 빠름
실행 중 CPU | 높음 | 낮음
설치 시간 | 짧음 | 김

</div>

## 🎯 실전 질문

> ART의 Ahead‑of‑Time (AOT) 컴파일은 Dalvik의 Just‑in‑Time(JIT) 컴파일과 어떻게 다르며, 앱 시작 시간과 CPU 사용량에 어떤 영향을 미치나요?

AOT는 미리 기계어로 변환해두고 JIT는 실행 직전에 변환하므로, ART는 런타임 컴파일이 없어 앱 시작이 빠르고 실행 중 CPU 사용량이 줄어드는 반면 Dalvik은 즉석 컴파일로 시작이 느리고 CPU 부담이 컸습니다.

## 🤔 관련 질문

- [가비지 컬렉션](https://github.com/android-afterhours/2026-android-tech-book-study/issues/120)
- [Dalvik 주요 특징](https://github.com/android-afterhours/2026-android-tech-book-study/issues/123)

## 🔗 관련 링크