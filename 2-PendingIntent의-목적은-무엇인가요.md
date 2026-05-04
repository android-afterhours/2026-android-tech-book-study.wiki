## 실전 질문

#### PendingIntent란 무엇이며 일반 Intent와 어떻게 다른가요? PendingIntent 사용이 필요한 시나리오를 제시해 줄 수 있나요?

- 다른 앱이나 시스템 컴포넌트에게 나중에 미리 정의된 인텐트를 실행할 수 있도록 하는 인텐트입니다. 
- 일반 Intent와는 실행 주체와 시점에서 차이가 있습니다.
   - 일반 Intent는 내 앱 프로세스 내에서 startActivity(), startService(), sendBroadcast() 등을 호출하는 즉시 실행됩니다.
   - 반면 PendingIntent는 시스템(또는 다른 앱)이 보관하고 있다가, 정해진 조건이 충족되었을 때 내 앱의 UID와 권한을 사용해서 대신 실행합니다.
- 또한 PendingIntent는 시스템이 보관하므로, 동일한 Intent에 대해 같은 PendingIntent 인스턴스를 재사용할 수 있습니다. 
- `FLAG_UPDATE_CURRENT`, `FLAG_CANCEL_CURRENT` 같은 플래그로 기존 PendingIntent의 동작을 제어할 수 있다는 점도 일반 Intent와 다른 부분입니다.

- 대표적인 사용 시나리오

1. Notification (알림)

알림을 탭했을 때 특정 액티비티를 띄우려면 PendingIntent가 반드시 필요합니다.

```kotlin
val intent = Intent(context, DetailActivity::class.java)
val pendingIntent = PendingIntent.getActivity(
    context, 0, intent,
    PendingIntent.FLAG_UPDATE_CURRENT or PendingIntent.FLAG_IMMUTABLE
)

val notification = NotificationCompat.Builder(context, CHANNEL_ID)
    .setContentTitle("새 메시지")
    .setContentIntent(pendingIntent)  // 탭 시 실행
    .build()
```

2. AlarmManager (예약 작업)

특정 시간에 작업을 실행할 때 사용합니다. 알람이 울리는 시점에 내 앱이 살아있다는 보장이 없으므로 PendingIntent가 필수입니다.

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

3. AppWidget — 홈 화면 위젯의 버튼은 별도 프로세스(런처)에서 렌더링되므로, 클릭 처리를 위임하려면 PendingIntent가 필요합니다.

4. 위치 업데이트 콜백 — FusedLocationProviderClient.requestLocationUpdates()에 PendingIntent를 전달하면, 앱이 죽어 있어도 위치 변경 시 BroadcastReceiver가 깨어납니다.

5. MediaSession / 미디어 컨트롤 — 잠금화면이나 알림 영역의 재생 컨트롤이 SystemUI에서 내 앱의 미디어 서비스로 명령을 전달할 때 사용됩니다.

#### 주의할 점

Android 12(API 31) 이상에서는 FLAG_IMMUTABLE 또는 FLAG_MUTABLE 중 하나를 반드시 명시해야 합니다. 보안상 대부분의 경우 FLAG_IMMUTABLE을 권장하며, 직접 인텐트를 변경해야 하는 경우(예: Direct Reply 알림에서 RemoteInput 결과 채우기)에만 FLAG_MUTABLE을 사용합니다.

## 관련 이슈

- [PendingIetent 의 데이터](https://github.com/android-afterhours/2026-android-tech-book-study/issues/74)
- [PendingIntent 플래그 보안 고려 사항](https://github.com/android-afterhours/2026-android-tech-book-study/issues/77)
- [PendingIntent 사용 사례](https://github.com/android-afterhours/2026-android-tech-book-study/issues/81)


