# Q44. Drawable이란 무엇이며, UI 개발에서 어떻게 사용되나요?

> 화면에 그릴 수 있는 모든 것에 대한 추상화. 이미지·벡터·도형 등 다양한 그래픽의 기본 클래스로 배경, 버튼, 아이콘, 커스텀 뷰에 사용

## Drawable 종류

### 1. BitmapDrawable (래스터 이미지)

PNG, JPG, GIF 등 래스터 이미지를 표시. 크기 조절, 타일링(`tileMode`), 필터링 지원.

### 2. VectorDrawable (벡터 그래픽)

XML 경로(`pathData`)로 SVG 유사 그래픽 표현. 어떤 해상도에서도 품질 유지 → 아이콘, 로고에 적합하며 화면 밀도별 픽셀화 문제 방지.

### 3. NinePatchDrawable (크기 조절 가능 이미지)

`.9.png` 기반. 모서리·패딩 등 특정 영역을 보존하며 늘어난다. 말풍선, 버튼에 유용.

- `.9.png`는 리소스 **파일**, `NinePatchDrawable`은 이를 불러와 만든 **런타임 객체**다. `@drawable/이름`으로 참조하면 자동 생성된다. (일반 PNG는 `BitmapDrawable`)
- `<nine-patch>` 태그는 `.9.png`를 참조해 옵션(`tint`, `alpha`, `autoMirrored`)을 덧붙이는 래퍼로, 파일이 두 개가 된다. 같은 이미지를 옵션만 다르게 여러 버전 쓸 때만 의미 있고, 보통은 `.9.png` 하나로 끝낸다.

### 4. ShapeDrawable (커스텀 모양)

XML `<shape>`로 이미지 없이 사각형, 둥근 모서리, 타원 등 단순 도형 생성.


### 5. LayerDrawable (여러 Drawable 쌓기)

`<layer-list>`로 여러 Drawable을 한 계층으로 결합. 오버레이·겹친 배경 효과에 유용.

## 실전 질문

Q) Drawable만 사용하여 사용자 상호 작용에 따라 모양과 색상이 변경되는 동적 배경을 가진 버튼을 어떻게 만들 수 있나요?

- `StateListDrawable`(`<selector>`)로 상태(`state_pressed`, `state_enabled`, `state_selected` 등)별 `<item>`을 정의하고, 각 item에 서로 다른 `<shape>`(색상, radius, stroke)를 넣는다.
- 부드러운 전환이 필요하면 `<selector android:exitFadeDuration>`이나 `TransitionDrawable`, 터치 피드백은 `RippleDrawable`로 감싼다.

```xml
<selector>
    <item android:state_pressed="true">
        <shape><solid android:color="#C62828"/><corners android:radius="24dp"/></shape>
    </item>
    <item>
        <shape><solid android:color="#FF5733"/><corners android:radius="8dp"/></shape>
    </item>
</selector>
```

# 관련 추가 질문

- [[Q44] LayerDrawable 의 사용 예제](https://github.com/android-afterhours/2026-android-tech-book-study/issues/147)
- [[Q44] Android에서의 PNG와 SVG의 차이](https://github.com/android-afterhours/2026-android-tech-book-study/issues/149)
