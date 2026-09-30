# Q45. 안드로이드의 Bitmap이란 무엇이며, 큰 Bitmap을 효율적으로 처리하는 방법은 무엇인가요?

> 픽셀 데이터를 담는 메모리 내 이미지 표현. 고해상도일수록 메모리를 많이 차지해 잘못 다루면 `OutOfMemoryError` 발생

## 큰 Bitmap 효율적으로 처리하기

### 1. 문제점

카메라·네트워크 이미지는 대개 표시할 View보다 훨씬 크다. 원본 그대로 로드하면 과도한 메모리 소비, 성능 저하, 메모리 압박으로 인한 크래시 위험이 있다.

### 2. 메모리 할당 없이 크기 읽기

`BitmapFactory.Options`의 `inJustDecodeBounds = true`로 디코딩하면 픽셀 메모리 할당 없이 `outWidth`, `outHeight`, `outMimeType`만 읽을 수 있다.

### 3. inSampleSize로 축소 로드

`inSampleSize`로 2의 배수만큼 서브샘플링한다. (예: 2048×1536을 `inSampleSize = 4`로 로드 → 512×384)
요청 크기보다 크거나 같은 동안 `inSampleSize`를 2배씩 늘리는 방식으로 계산한다.

### 4. 2단계 디코딩

1. `inJustDecodeBounds = true`로 경계만 디코딩
2. `inSampleSize` 계산 후 `inJustDecodeBounds = false`로 실제 디코딩

## Pro Tips for Mastery: 커스텀 이미지 로딩 시스템에서 큰 비트맵 캐싱을 어떻게 구현하나요?

- **LruCache (메모리)**
  - LRU(Least Recently Used) 방식
  - 최근 사용 항목을 강한 참조로 유지, 한도 초과 시 가장 오래 안 쓴 것부터 제거. 
  - 보통 앱 최대 메모리의 1/8, `sizeOf()`로 크기 정의.
- **DiskLruCache (디스크)** 
  - 세션 간 유지·재디코딩 방지. 
  - 키는 SHA-1 해싱으로 파일명 변환.
- **흐름**

```
// BitmapWorker

이미지 요청
  ├─ ① 메모리 캐시(LruCache)에 있나? ── 있으면 바로 표시 (가장 빠름)
  ├─ ② 디스크 캐시(DiskLruCache)에 있나? ── 있으면 읽어서 메모리 캐시에도 올리고 표시
  └─ ③ 둘 다 없으면 → 샘플링 디코딩 → 메모리·디스크 캐시 양쪽에 저장 → 표시
```

## 실전 질문

Q) 큰 Bitmap을 메모리에 로드하는 것은 어떤 위험성이 있으며, 어떻게 효율적으로 처리할 수 있나요?

위험성

- 픽셀 수 × 픽셀당 바이트(ARGB_8888 = 4B)만큼 메모리를 차지해 OOM, GC 빈발로 인한 버벅임, 크래시 위험이 있다.

처리 방법

- `inJustDecodeBounds`로 크기 먼저 확인 → `inSampleSize`로 필요한 만큼만 축소 디코딩 → LruCache + DiskLruCache로 재사용 → 디코딩은 백그라운드에서. (실무에선 Glide/Coil이 이 과정을 대신 처리)

# 관련 추가 질문

- [[Q45] Bitmap과 jpg, png 차이](https://github.com/android-afterhours/2026-android-tech-book-study/issues/143)
- [[Q45] 비트맵 서브샘플링 정의](https://github.com/android-afterhours/2026-android-tech-book-study/issues/144)
- [[Q45] Glide, Coil의 최적화](https://github.com/android-afterhours/2026-android-tech-book-study/issues/145)