# 배경 1. 버퍼란 무엇인가

화면은 픽셀 격자입니다. 1080p면 1920 × 1080 = 약 207만 개의 점이고, 점 하나는 RGBA 4바이트로 표현됩니다.

```text
2,073,600 픽셀 × 4바이트 ≈ 8MB
```

즉 **화면 한 장은 8MB짜리 숫자 배열**이고, 이 메모리 덩어리를 **버퍼(buffer)** 라고 부릅니다. 특별한 자료구조가 아니라 픽셀 값이 나열된 메모리 영역일 뿐입니다.

# 배경 2. 화면이 보이는 방법

폰에는 **디스플레이 컨트롤러**라는 하드웨어가 있고, 하는 일은 하나입니다.

> 초당 60번, 버퍼를 처음부터 끝까지 읽어 패널의 각 점에 전압을 건다

화면이 정지해 있어도 이 동작은 멈추지 않습니다. 읽기를 멈추면 화면이 꺼지기 때문입니다.

# 배경 3. 압축과 디코더

2시간 영화를 픽셀 그대로 저장하면 `8MB × 24fps × 7,200초 ≈ 1.4TB`가 됩니다. 그래서 영상은 압축해서 저장합니다.

```text
프레임 1 → 전체 그림을 압축 (수십 KB)
프레임 2 → "프레임 1에서 이 블록만 8픽셀 이동" (수 KB)
```

**mp4 안에 든 것은 픽셀이 아니라 픽셀을 복원하는 방법**입니다.

**디코더**는 이 압축 데이터를 풀어 실제 픽셀로 되돌립니다. 수 KB를 넣으면 8MB가 나옵니다. 초당 60번 × 207만 픽셀을 계산해야 하므로 CPU로는 감당이 안 되고, 그래서 폰에는 **비디오 디코딩 전용 칩**이 CPU·GPU와 별개로 들어 있습니다.

# 배경 4. BufferQueue란 무엇인가

디코더가 만든 8MB를 디스플레이 컨트롤러가 읽어야 화면에 나옵니다. 그런데 이 둘은 서로 다른 하드웨어라 서로를 모릅니다. **누가 어디에 쓰고 누가 어디를 읽을지, 그 타이밍은 어떻게 맞출지**를 조율해야 합니다.

**이 조율 규칙이 BufferQueue입니다.**

버퍼 개수는 다음과 같이 결정됩니다.

- **1개**: 디스플레이가 읽는 도중 디코더가 덮어써서 화면이 찢어집니다(tearing).
- **2개**: 찢어짐은 없지만, 디코더가 다 채우고도 교체 시점까지 최대 16.6ms를 대기합니다.
- **3개**: 디코더가 멈추지 않습니다. 대신 메모리를 8MB × 3 = 24MB 씁니다.

버퍼를 늘리면 부드러워지고 메모리를 더 쓰는 트레이드오프이며, 안드로이드는 보통 2~3개를 사용합니다.

# 배경 5. BufferQueue의 동작

등장인물은 둘입니다.

- **생산자(producer)**: 버퍼를 채우는 쪽 — 비디오 디코더, 카메라, 게임 엔진
- **소비자(consumer)**: 버퍼를 읽는 쪽 — 화면을 합성하는 시스템

버퍼 하나는 네 가지 상태를 **한 바퀴 돌고 다시 처음으로** 돌아옵니다.

```text
  ┌────────────┐
  │    FREE    │   비어 있어 생산자가 가져갈 수 있는 상태
  └────────────┘
        │
        │  ① dequeueBuffer()   생산자가 빈 버퍼를 가져감
        ▼
  ┌────────────┐
  │  DEQUEUED  │   생산자가 픽셀을 쓰는 중
  └────────────┘
        │
        │  ② queueBuffer()     다 채워서 큐에 넣음
        ▼
  ┌────────────┐
  │   QUEUED   │   소비자를 기다리는 중
  └────────────┘
        │
        │  ③ acquireBuffer()   소비자가 가져감
        ▼
  ┌────────────┐
  │  ACQUIRED  │   화면에 표시하는 중
  └────────────┘
        │
        │  ④ releaseBuffer()   다 쓰고 반납
        ▼
     다시 FREE ──▶ ①로 돌아가 같은 버퍼를 재사용
```

- 버퍼는 처음에 몇 개 할당해 두고 **영원히 재사용**합니다. 매 프레임 메모리를 새로 잡지 않습니다.
- 프로세스 간에는 **파일 디스크립터(숫자 하나)만** 전달됩니다. 8MB가 복사되지 않습니다.

# 배경 6. Surface란 무엇인가

**Surface는 BufferQueue의 생산자 쪽 손잡이**입니다.

```kotlin
codec.configure(format, surface, null, 0)   // 비디오 디코더
mediaPlayer.setSurface(surface)             // 미디어 플레이어
captureRequest.addTarget(surface)           // 카메라
```

의미는 하나입니다. **"여기 버퍼 큐가 있으니 빈 버퍼를 꺼내 쓰고 반납하라."** 디코더는 그 공유 버퍼를 자기 출력 메모리로 직접 사용하므로 복사가 발생하지 않습니다.

소비자를 바꾸면 용도가 달라지지만 생산자 코드는 그대로입니다.

- **SurfaceFlinger** → 화면 레이어로 합성
- **SurfaceTexture** → GL 텍스처로 변환 (앱 내부)
- **ImageReader** → `Image` 객체로 앱에 전달 (분석·ML)

**그런데 일반 View는 Surface가 없습니다.** 앱 창 전체가 Surface 하나이고, View가 100개여도 그 한 장을 나눠 씁니다. 그 버퍼는 이미 View 시스템이 Canvas 명령을 실행해 채우고 있어서 남에게 양도할 수 있는 물건이 아닙니다.

따라서 디코더나 카메라에 넘길 Surface를 얻으려면 별도의 장치가 필요하고, **그 방법이 정확히 두 가지**입니다.

# SurfaceView — 버퍼 큐를 하나 더 받는다

SurfaceView는 시스템에 **별도 레이어(= 별도 버퍼 큐)를 하나 더** 요청하고, 앱 창에는 그 자리만큼 투명한 구멍을 뚫습니다.

```text
┌─────────────────────────┐
│  앱 윈도우 (View 계층)     │ ← View 시스템이 Canvas로 채움
│  ┌───────────────────┐  │
│  │     구멍 (투명)     │  │
│  └───────────────────┘  │
└─────────────────────────┘
          ↓ 그 아래 별도 레이어
   ┌───────────────────┐
   │SurfaceView의 버퍼 큐│ ← 디코더가 직접 채움
   └───────────────────┘
          ↓
   SurfaceFlinger가 두 레이어를 합성
```

```kotlin
class CustomSurfaceView(context: Context) : SurfaceView(context),
    SurfaceHolder.Callback {

    init { holder.addCallback(this) }

    // Surface가 유효해진 시점. 여기서 렌더링 시작
    override fun surfaceCreated(holder: SurfaceHolder) { }

    override fun surfaceChanged(
        holder: SurfaceHolder, format: Int, width: Int, height: Int
    ) { }

    // 렌더링 중지 및 리소스 해제
    override fun surfaceDestroyed(holder: SurfaceHolder) { }
}
```

여기서 장점이 파생됩니다.

- **앱의 렌더 파이프라인을 전혀 거치지 않습니다.** 프레임이 앱 GPU를 지나지 않고 바로 합성기로 갑니다.
- **하드웨어 오버레이를 쓸 수 있습니다.** 조건이 맞으면 GPU 합성조차 생략되고 디스플레이 컨트롤러가 직접 레이어를 겹쳐, 전력 소모가 크게 줄어듭니다.
- **UI 스레드가 지연돼도 재생이 계속됩니다.** 레이어가 분리되어 있기 때문입니다.
- **DRM 보호 콘텐츠를 재생할 수 있습니다.** 보호 영상은 CPU가 읽을 수 없는 보안 메모리에 디코딩되므로, 버퍼를 앱으로 가져오지 않는 이 경로만 가능합니다.

대신 별도 레이어이기 때문에 제약도 명확합니다.

- **View 계층의 변환이 적용되지 않습니다.** `setRotation()`, `setScaleX()`, `setAlpha()`가 무시되거나 비정상 동작합니다.
- **Z-order 제어가 제한적입니다.** 기본적으로 앱 윈도우 아래에 깔리고, `setZOrderOnTop(true)`를 쓰면 모든 UI 위로 올라가 버튼까지 가립니다.
- **스크롤·애니메이션 중 위치가 어긋날 수 있습니다.** View 계층은 앱이 그리고 Surface 위치는 시스템이 옮기기 때문입니다.

# TextureView — 버퍼를 앱 안으로 가져온다

TextureView는 소비자로 **`SurfaceTexture`** 를 둡니다. 디코더가 채운 버퍼를 **GL 텍스처로 변환**하고, 그 텍스처를 앱의 RenderThread가 다른 View와 함께 그립니다. `TextureView.SurfaceTextureListener`의 `onSurfaceTextureAvailable()`, `onSurfaceTextureSizeChanged()`, `onSurfaceTextureDestroyed()`, `onSurfaceTextureUpdated()`로 표면 상태를 관리합니다.

프레임이 앱 파이프라인으로 돌아오므로 **완전한 일반 View**가 됩니다. 변환, 애니메이션, 알파, 스크롤, Z-order, 클리핑이 모두 정상 동작합니다.

대신 그 대가가 그대로 붙습니다.

- **버퍼를 텍스처로 변환하는 단계가 추가**되어 메모리와 대역폭을 더 씁니다.
- **하드웨어 오버레이를 쓸 수 없어** 항상 GPU 합성을 거치므로 전력 소모가 늘어납니다.
- **약 1프레임의 추가 지연**이 생깁니다.
- **하드웨어 가속이 필수**입니다. 소프트웨어 렌더링에서는 아무것도 표시되지 않습니다.
- 앱 UI 스레드가 지연되면 **영상도 함께 끊깁니다.**
- **DRM 보호 콘텐츠는 재생할 수 없습니다.** 버퍼를 읽어야 하는데 읽을 수 없기 때문입니다.

# 두 경로 비교 — RenderThread는 어디서 끼어드는가

모든 차이는 **"버퍼를 앱 밖에 두느냐, 앱 안으로 가져오느냐"** 하나에서 파생됩니다. 프레임이 화면까지 도달하는 경로를 나란히 놓으면 분명해집니다.

```text
[ SurfaceView ]

  디코더
    │
    │  버퍼에 직접 씀
    ▼
  SurfaceView 전용 버퍼 큐
    │
    ▼
  SurfaceFlinger  ──▶  화면

  → 앱의 스레드를 하나도 거치지 않음


[ TextureView ]

  디코더
    │
    │  버퍼에 직접 씀
    ▼
  SurfaceTexture              소비자가 앱 안에 있음
    │
    │  버퍼를 GL 텍스처로 변환
    ▼
  메인 스레드
    │
    │  onDraw() 로 디스플레이 리스트 기록
    ▼
  RenderThread                ◀── 여기서 끼어듦
    │
    │  GL 텍스처 + 다른 View 를 GPU로 합성
    │  앱 윈도우 버퍼를 매 프레임 새로 만듦
    ▼
  SurfaceFlinger  ──▶  화면

  → 매 프레임 앱의 두 스레드와 GPU를 거침
```

RenderThread를 거치기 때문에 다음 비용이 발생합니다.

- **GPU 합성 작업 추가** — 영상이 바뀔 때마다 앱 윈도우 버퍼를 통째로 다시 만들어야 합니다. UI가 그대로여도 마찬가지입니다.
- **하드웨어 오버레이 불가** — 앱 윈도우와 합쳐진 뒤라 디스플레이 컨트롤러가 영상만 따로 처리할 수 없습니다.
- **약 1프레임 지연** — 변환과 합성 단계가 끼어들기 때문입니다.
- **UI와 운명 공동체** — RenderThread가 다른 UI 작업으로 바쁘면 영상도 같이 밀립니다.

반대로 SurfaceView는 이 경로를 통째로 건너뛰므로 위 비용이 전부 없어지지만, **앱의 렌더 파이프라인 밖에 있으니 View 변환도 적용받지 못합니다.** 얻는 것과 잃는 것이 같은 이유에서 나옵니다.

# 선택 기준

현업 라이브러리들은 대부분 **SurfaceView를 기본값으로 삼습니다.** ExoPlayer(Media3)는 기본이 SurfaceView이고 공식 문서도 특별한 이유가 없으면 이를 권장합니다. CameraX `PreviewView`도 기본값인 `ImplementationMode.PERFORMANCE`가 SurfaceView 기반이고, 변환이 필요하거나 기기 호환성 문제가 있을 때만 `COMPATIBLE`(TextureView)로 전환합니다.

TextureView를 선택해야 하는 경우는 좁습니다. 영상에 페이드나 회전 애니메이션이 필요할 때, 스크롤되는 피드 안에 영상을 배치할 때, 블렌딩·마스킹 효과를 얹을 때, 여러 영상을 겹칠 때입니다.

# 실전 질문

>Q) 효율적인 리소스 관리 및 메모리 누수 방지를 위해 SurfaceView의 생명주기를 어떻게 적절하게 관리해야 하나요?

핵심 원칙은 **Surface의 생명주기가 View의 생명주기와 다르다**는 점입니다. View는 살아 있는데 Surface만 파괴되는 상황(화면 꺼짐, 백그라운드 전환)이 존재합니다.

```kotlin
override fun surfaceCreated(holder: SurfaceHolder) {
    renderThread = HandlerThread("render").apply { start() }
}

override fun surfaceDestroyed(holder: SurfaceHolder) {
    // 이 메서드가 리턴하기 전에 렌더링이 완전히 멈춰야 함
    renderThread?.quitSafely()
    renderThread?.join() // 반드시 블로킹 대기
    renderThread = null
}
```

- **`surfaceDestroyed()`는 동기적으로 정리를 끝내야 합니다.** 리턴하는 순간 버퍼 큐가 무효가 되므로, 이후 렌더 스레드가 `lockCanvas()`를 호출하면 크래시하거나 조용히 실패합니다.
- **`lockCanvas()`와 `unlockCanvasAndPost()`는 반드시 짝을 이룹니다.** try-finally로 감싸지 않으면 버퍼가 영구히 잠깁니다.
- **`addCallback()`한 콜백은 해제합니다.** Activity가 콜백을 구현하면 홀더가 Activity 참조를 붙들어 누수가 발생합니다.
- **MediaPlayer와 코덱도 함께 release 합니다.** 하드웨어 디코더 세션이 남으면 다음 재생이 실패할 수 있습니다.
- **기준은 `onPause()`가 아니라 `surfaceDestroyed()`입니다.**

>Q) 카메라 미리보기를 회전 및 크기 조절과 같은 UI 변환과 함께 표시해야 하는 요구 사항이 주어졌을 때, SurfaceView와 TextureView 중 어떤 컴포넌트를 선택하는 것이 적합한가요?

요구 사항을 문자 그대로 받으면 **TextureView**가 정답입니다. SurfaceView는 별도 레이어라 View 변환이 적용되지 않는 반면, TextureView는 프레임이 GL 텍스처로 앱 안에 들어오므로 `setTransform(Matrix)`로 임의의 행렬 변환까지 가능합니다.

다만 실무에서는 요구 사항의 **의도를 먼저 확인하는 것**이 중요합니다. 회전의 목적이 단지 기기 방향에 맞춰 미리보기를 바로 세우는 것이라면 `Preview.setTargetRotation()`이나 카메라 세션 레벨에서 처리하면 되고, 이 경우 SurfaceView로 충분합니다. **실제 UI 변환**(핀치 줌 애니메이션, 페이드 전환, 마스킹, 스크롤 컨테이너 내부 배치)이 필요할 때만 TextureView를 선택합니다.

실제 프로덕션이라면 CameraX `PreviewView`를 쓰고 `implementationMode`로 지정하는 것을 권장합니다. 기기별 호환성 예외 처리까지 라이브러리가 담당하기 때문입니다.

정리하면 **성능과 전력을 우선하면 SurfaceView, UI 통합과 시각적 변환을 우선하면 TextureView**입니다.