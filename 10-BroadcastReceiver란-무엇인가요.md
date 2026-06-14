# 개념 및 목적 

브로드캐스트 리시버는 **앱이 안드로이드 OS 전체의 브로드캐스트 메시지 또는 앱 특정 브로드캐스트를 수신하고 응답**할 수 있도록 하는 컴포넌트입니다. 

- 동적인 시스템 또는 앱 수준 이벤트에 반응하는 **응답성 있는 어플리케이션** 구축에 유용 
- 액티비티 및 서비스 생명주기에 연결되지 않는 이벤트 처리에 사용 
- 앱이 백그라운드에서 계속 실행되지 않아도 변경사항에 반응할 수 있도록 메시징 시스템 역할 (리소스 절약) 

# 사용 사례 

- 네트워크 연결 상태 변경 모니터링 
- SMS, 통화 이벤트에 응답 
- 충전 상태 같은 시스템 이벤트에 대한 UI 갱신 
- 커스텀 브로드캐스트로 작업 또는 알람 예약 

# 브로드캐스트 유형 

## 시스템 브로드캐스트

안드로이드 OS에서 배터리 잔량 변경, 시간대 업데이트, 네트워크 연결 변경 같은 시스템 이벤트를 앱에 전달하기 위해 사용 

| Action | 발생 시점 |
|---|---|
| `Intent.ACTION_BATTERY_LOW` | 배터리 부족 상태 진입 |
| `Intent.ACTION_BATTERY_OKAY` | 배터리 부족 상태에서 회복 |
| `Intent.ACTION_POWER_CONNECTED` | 충전기 연결됨 |
| `Intent.ACTION_POWER_DISCONNECTED` | 충전기 분리됨 |
| `Intent.ACTION_BOOT_COMPLETED` | 기기 부팅 완료 |
| `Intent.ACTION_TIME_CHANGED` | 사용자가 시간을 직접 변경 |
| `Intent.ACTION_DATE_CHANGED` | 날짜 변경 |
| `Intent.ACTION_LOCALE_CHANGED` | 언어/지역 설정 변경 |
| `Intent.ACTION_AIRPLANE_MODE_CHANGED` | 비행기 모드 변경 |
| `Intent.ACTION_SCREEN_ON` | 화면 켜짐 |
| `Intent.ACTION_SCREEN_OFF` | 화면 꺼짐 |
| `Intent.ACTION_USER_PRESENT` | 잠금 해제 후 기기 사용 가능 |
| `Intent.ACTION_MY_PACKAGE_REPLACED` | 내 앱이 업데이트됨 |
| `BluetoothAdapter.ACTION_STATE_CHANGED` | 블루투스 ON/OFF 상태 변경 |
| `WifiManager.WIFI_STATE_CHANGED_ACTION` | Wi-Fi ON/OFF 상태 변경 |

## 커스텀 브로드캐스트

앱 내부 또는 앱 간에 특정 정보나 이벤트 전달을 위해 사용 

### 앱 내부 브로드캐스트 

```kotlin 
object AppBroadcastAction {
    const val ACTION_LOGOUT = "com.example.myapp.ACTION_LOGOUT"
    const val EXTRA_REASON = "extra_reason"
}
```

```kotlin 
val intent = Intent(AppBroadcastAction.ACTION_LOGOUT).apply {
    setPackage(packageName) // 내 앱으로만 제한
    putExtra(AppBroadcastAction.EXTRA_REASON, "token_expired")
}
sendBroadcast(intent)
```

```kotlin
class MainActivity : AppCompatActivity() {

    private val logoutReceiver = object : BroadcastReceiver() {
        override fun onReceive(context: Context?, intent: Intent?) {
            if (intent?.action != AppBroadcastAction.ACTION_LOGOUT) return

            val reason = intent.getStringExtra(AppBroadcastAction.EXTRA_REASON)

            Log.d("LogoutReceiver", "로그아웃 이벤트 수신: $reason")

            // 예: 로그인 화면 이동, 토큰 삭제 등
        }
    }

    override fun onStart() {
        super.onStart()

        val filter = IntentFilter(AppBroadcastAction.ACTION_LOGOUT)

        ContextCompat.registerReceiver(
            this,
            logoutReceiver,
            filter,
            ContextCompat.RECEIVER_NOT_EXPORTED // 다른 앱에서 보낸 브로드캐스트 수신 불가 
        )
    }

    override fun onStop() {
        unregisterReceiver(logoutReceiver)
        super.onStop()
    }
}
```

### 앱 간 브로드캐스트 

**보내는 앱** 

```kotlin 
object PartnerBroadcastAction {
    const val ACTION_REWARD_COMPLETE =
        "com.example.receiver.action.REWARD_COMPLETE"

    const val EXTRA_REWARD_ID = "extra_reward_id"
    const val EXTRA_POINT = "extra_point"
}
```

```kotlin
val intent = Intent(PartnerBroadcastAction.ACTION_REWARD_COMPLETE).apply {
    // 받는 앱 패키지명
    setPackage("com.example.receiver")
    putExtra(PartnerBroadcastAction.EXTRA_REWARD_ID, "reward_123")
    putExtra(PartnerBroadcastAction.EXTRA_POINT, 100)
}

sendBroadcast(intent)
```

**받는 앱** 

```kotlin 
object ExternalBroadcastAction {
    const val ACTION_REWARD_COMPLETE =
        "com.example.receiver.action.REWARD_COMPLETE"

    const val EXTRA_REWARD_ID = "extra_reward_id"
    const val EXTRA_POINT = "extra_point"
}
```

```kotlin
class MainActivity : AppCompatActivity() {

    private val rewardCompleteReceiver = object : BroadcastReceiver() {
        override fun onReceive(context: Context, intent: Intent) {
            if (intent.action != ExternalBroadcastAction.ACTION_REWARD_COMPLETE) return

            val rewardId = intent.getStringExtra(ExternalBroadcastAction.EXTRA_REWARD_ID)
            val point = intent.getIntExtra(ExternalBroadcastAction.EXTRA_POINT, 0)

            Log.d(
                "RewardReceiver",
                "외부 앱에서 리워드 완료 이벤트 수신: rewardId=$rewardId, point=$point"
            )

            // 예: 포인트 갱신 API 호출, 화면 갱신 등
        }
    }

    override fun onStart() {
        super.onStart()

        val filter = IntentFilter(ExternalBroadcastAction.ACTION_REWARD_COMPLETE)

        ContextCompat.registerReceiver(
            this,
            rewardCompleteReceiver,
            filter,
            ContextCompat.RECEIVER_EXPORTED // 다른 앱이 보낸 브로드캐스트 수신 가능 
        )
    }

    override fun onStop() {
        unregisterReceiver(rewardCompleteReceiver)
        super.onStop()
    }
}
```

# 브로드캐스트 리시버 등록 방법 

## 매니페스트 파일을 통한 정적 등록

**앱이 실행 중이지 않을 때도 처리해야 하는 이벤트**에 사용합니다. 

```xml  
<receiver
    android:name=".BootReceiver"
    android:exported="false">
    <intent-filter>
        <action android:name="android.intent.action.BOOT_COMPLETED" />
    </intent-filter>
</receiver>
```

다만, Android 8 (API 26) 이상에서는 **대부분의 암시적 브로드캐스트 수신이 제한**됩니다. 

📌 **암시적 vs 명시적 브로드캐스트 차이점** 

- 암시적 브로드캐스트
  - 수신 앱을 직접 지정하지 않고 action만 설정하는 방식 
  - 해당 action을 인텐트 필터에 설정해둔 여러 앱이 수신 가능 
- 명시적 브로드캐스트
  - 수신 앱이나 리시버를 직접 지정하는 방식 (setPackage 또는 리시버 클래스 명시) 
  - 지정한 앱 또는 리시버만 수신 가능 

## 코드를 통한 동적 등록

**앱이 활성 상태이거나 특정 상태일 때만 처리해야 하는 이벤트**에 사용합니다. 

```kotlin
val receiver = MyBroadcastReceiver()
val intentFilter = IntentFilter(Intent.ACTION_BATTERY_LOW)

// Android 13 (API 33) 이상에서는 RECEIVER_EXPORTED 또는 RECEIVER_NOT_EXPORTED 플래그 필요 
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
    registerReceiver(
        receiver,
        intentFilter,
        Context.RECEIVER_NOT_EXPORTED
    )
} else {
    registerReceiver(receiver, intentFilter)
}
```

AndroidX Core에서 제공하는 `ContextCompat.registerReceiver` 함수 사용하면, 위와 같은 API 버전 분기를 내부에서 처리해줍니다. 

# 유의 사항 

## 생명주기 관리 

동적으로 등록하는 경우 메모리 누수 방지하기 위해 `unregisterReceiver` 함수로 리시버 등록 해제 필수 

```kotlin
class MyActivity : AppCompatActivity() {

    private val receiver = object : BroadcastReceiver() {
        override fun onReceive(context: Context, intent: Intent) {
            // Activity의 UI 접근 가능
        }
    }

    override fun onDestroy() {
        // 등록 해제하지 않으면, 액티비티에 대한 참조 유지되어 메모리 누수 발생 
        unregisterReceiver(receiver)
        super.onDestroy()
    }
}
```

## 백그라운드 실행 제한

Android 8부터 백그라운드 앱은 [일부 예외적인 암시적 브로드캐스트](https://developer.android.com/develop/background-work/background-tasks/broadcasts/broadcast-exceptions?hl=ko)를 제외하고, 브로드캐스트 수신에 제한을 받습니다.

따라서 앱이 실행 중일 때만 필요한 이벤트는 `registerReceiver()`로 동적 등록하고, 백그라운드에서 조건 기반 작업이 필요하면 `WorkManager`나 `JobScheduler`를 사용하는 것이 적절합니다.

## 보안 

민감한 정보가 포함된 브로드캐스트는 **무단 접근을 방지하기 위해 권한으로 보호**해야 합니다. 

```xml 
<permission
    android:name="com.example.app.permission.PRIVATE_BROADCAST"
    android:protectionLevel="signature" />
```

`signature`는 같은 서명키로 서명된 앱만 권한을 가질 수 있다는 의미입니다. 

```xml
<receiver
    android:name=".RewardCompleteReceiver"
    android:exported="true"
    android:permission="com.example.app.permission.PRIVATE_BROADCAST">
    <intent-filter>
        <action android:name="com.example.app.action.REWARD_COMPLETE" />
    </intent-filter>
</receiver> 
```

리시버는 exported 되어 있어도, 해당 권한이 없는 앱은 브로드캐스트를 보낼 수 없게 됩니다. 

# 실전 질문 

>브로드캐스트의 유형에는 어떤 것이 있으며, 기능 및 사용 측면에서 시스템 브로드캐스트와 커스텀 브로드캐스트는 어떤 차이가 있나요?

=> 브로드캐스트는 OS 시스템과 상호 작용하는 반응형 어플리케이션을 구축하는 데 필수적인 컴포넌트입니다.

유형은 크게 시스템 브로드캐스트와 커스텀 브로드캐스트로 나눌 수 있고, 추가로 수신 대상 지정 여부에 따라 암시적/명시적, 등록 방식에 따라 정적/동적 등록으로 구분할 수 있습니다.

시스템 브로드캐스트는 OS가 배터리 부족, 부팅 완료, 시간 변경 같은 시스템 이벤트를 앱에 전달하는 것이고, 커스텀 브로드캐스트는 앱이 직접 커스텀 action을 정의해서 앱 내부나 앱 간 이벤트를 전달하는 방식입니다.

