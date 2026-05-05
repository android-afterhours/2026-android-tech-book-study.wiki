## 🎯 실전 질문

> Q. PendingIntent란 무엇이며 일반 Intent와 어떻게 다른가요? 
PendingIntent 사용이 필요한 시나리오를 제시해 줄 수 있나요?

#### 핵심 답변

PendingIntent는 **다른 앱이나 시스템 컴포넌트에게 나중에 미리 정의된 인텐트를 실행할 수 있도록 위임하는 인텐트**입니다. 일반 Intent가 내 앱 프로세스 내에서 `startActivity()` / `startService()` / `sendBroadcast()` 호출 **즉시 실행**되는 반면, PendingIntent는 시스템(또는 다른 앱)이 보관하고 있다가 **정해진 조건이 충족되었을 때 내 앱의 UID와 권한으로 대신 실행**합니다. 시스템이 보관하므로 동일한 인텐트에 대해 같은 PendingIntent 인스턴스를 재사용할 수 있고, `FLAG_UPDATE_CURRENT` / `FLAG_CANCEL_CURRENT` 같은 플래그로 기존 PendingIntent의 동작을 제어할 수 있습니다. 대표적인 사용 시나리오는 **알림 탭 처리, AlarmManager 예약 작업, 홈 화면 위젯 클릭, 위치 업데이트 콜백, MediaSession 미디어 컨트롤** 등으로, 공통점은 모두 "내 앱이 살아있다는 보장이 없을 때 시스템이 대신 인텐트를 발사해야 하는" 상황이라는 점입니다.

---

## 🤔 관련 질문

- [PendingIntent의 데이터](https://github.com/android-afterhours/2026-android-tech-book-study/issues/74)
- [PendingIntent 플래그 보안 고려 사항](https://github.com/android-afterhours/2026-android-tech-book-study/issues/77)
- [PendingIntent 사용 사례](https://github.com/android-afterhours/2026-android-tech-book-study/issues/81)

---

## 📚 답변 보강 자료

### 1. 일반 Intent vs PendingIntent 한눈에

| 구분 | 일반 Intent | PendingIntent |
|------|-------------|---------------|
| 실행 주체 | 내 앱 프로세스 | 시스템 / 다른 앱 (내 앱이 죽어도 OK) |
| 실행 시점 | `startActivity()` 등 호출 즉시 | 정해진 조건 충족 시 |
| 사용 권한 | 내 앱 UID / 권한 | 내 앱 UID / 권한 (시스템이 위임받아 실행) |
| 재사용 | 매번 새로 생성 | 시스템이 보관, 동일 인텐트면 같은 인스턴스 재사용 |
| 플래그 제어 | — | `FLAG_UPDATE_CURRENT`, `FLAG_CANCEL_CURRENT`, `FLAG_IMMUTABLE` 등 |

---

### 2. 대표 사용 시나리오

| # | 시나리오 | 왜 PendingIntent가 필요한가? |
|---|---------|------------------------------|
| 1 | **Notification** (알림 탭) | 시스템이 알림을 그리고 탭 이벤트도 처리하므로, 탭 시 실행할 인텐트를 시스템에 미리 맡겨야 함 |
| 2 | **AlarmManager** (예약 작업) | 정해진 시간에 시스템이 앱을 깨워야 하며, 이때 내 앱이 살아있다는 보장이 없음 |
| 3 | **AppWidget** (홈 화면 위젯) | 위젯은 런처(별도 프로세스)에서 렌더링됨. 클릭 처리를 시스템에 위임 필요 |
| 4 | **위치 업데이트 콜백** | `FusedLocationProviderClient.requestLocationUpdates()`에 전달하면, 앱이 죽어 있어도 위치 변경 시 BroadcastReceiver가 깨어남 |
| 5 | **MediaSession / 미디어 컨트롤** | 잠금화면·알림 영역의 재생 컨트롤(SystemUI)이 내 앱 미디어 서비스로 명령 전달 |

> 💡 공통점: **"내 앱이 살아있다는 보장이 없을 때, 시스템이 대신 인텐트를 발사해야 하는"** 상황.

---

### 3. 코드 예시 (펼쳐보기)

<details>
<summary><b>Notification — 알림 탭 시 액티비티 띄우기</b></summary>

```kotlin
val intent = Intent(context, DetailActivity::class.java)
val pendingIntent = PendingIntent.getActivity(
    context, 0, intent,
    PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
)
val notification = NotificationCompat.Builder(context, CHANNEL_ID)
    .setContentTitle("새 메시지")
    .setContentIntent(pendingIntent)  // ← 탭 시 실행
    .build()
```

</details>

<details>
<summary><b>AlarmManager — 특정 시간에 작업 실행</b></summary>

알람이 울리는 시점에 내 앱이 살아있다는 보장이 없으므로 PendingIntent 필수.

```kotlin
val alarmIntent = Intent(context, AlarmReceiver::class.java)
val pendingIntent = PendingIntent.getBroadcast(
    context, 0, alarmIntent,
    PendingIntent.FLAG_IMMUTABLE
)
alarmManager.setExactAndAllowWhileIdle(
    AlarmManager.RTC_WAKEUP, triggerTime, pendingIntent
)
```

</details>

---

### 4. ⚠️ Android 12 (API 31) 이상 주의사항

`FLAG_IMMUTABLE` 또는 `FLAG_MUTABLE` 중 **하나를 반드시 명시**해야 함. 명시하지 않으면 `IllegalArgumentException` 발생.

| 플래그 | 의미 | 언제 사용 |
|--------|------|-----------|
| `FLAG_IMMUTABLE` | 생성 후 인텐트 변경 불가 | **대부분의 경우 권장** (보안) |
| `FLAG_MUTABLE` | 인텐트 변경 가능 | Direct Reply 알림에서 `RemoteInput` 결과 채우기 등 변경이 꼭 필요할 때만 |

> 기본은 항상 `FLAG_IMMUTABLE`. `FLAG_MUTABLE`이 정말 필요한지 한 번 더 의심해봐야 한다.

---

## 🔗 관련 링크

- [공식 문서: PendingIntent](https://developer.android.com/reference/android/app/PendingIntent)
- [공식 문서: Android 12 PendingIntent mutability 변경 사항](https://developer.android.com/about/versions/12/behavior-changes-12#pending-intent-mutability)