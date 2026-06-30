<html><head></head><body><h1>Q) 20. ActivityManager란 무엇인가요?</h1>
<p><strong>ActivityManager</strong>는 기기에서 실행 중인 <strong>Activity·태스크·프로세스</strong> 정보를 제공·관리하는 안드로이드 <strong>시스템 서비스</strong>다. 앱 생명주기, 메모리 사용량, 태스크 관리 측면을 조회하거나 제어할 수 있게 해준다.</p>
<h2>주요 기능</h2>
<ul>
<li><strong>태스크/Activity 정보</strong> — 실행 중인 태스크·Activity·스택 상태 추적</li>
<li><strong>메모리 관리</strong> — 앱 및 시스템 전체 메모리 상태 조회 → 성능 최적화, 저메모리 대응</li>
<li><strong>프로세스 관리</strong> — 실행 중인 프로세스·Service 조회, 상태 변화 대응</li>
<li><strong>디버깅/진단</strong> — 힙 덤프, 프로파일링으로 병목·누수 식별</li>
</ul>
<h2>대표 메서드</h2>

메서드 | 역할
-- | --
getRunningAppProcesses() | 현재 실행 중인 프로세스 목록
getMemoryInfo(MemoryInfo) | 가용/임계 메모리, 메모리 부족 여부 등 상세 메모리 정보
killBackgroundProcesses(pkg) | 지정 앱의 백그라운드 프로세스 종료 (리소스 확보)
isLowRamDevice() | 저사양 RAM 기기 여부 판별
appNotResponding(msg) | ANR 이벤트 시뮬레이션 (테스트용)
clearApplicationUserData() | 앱 관련 사용자 데이터 전체 삭제 (초기화)


<h2>사용 예제</h2>
<pre><code class="language-kotlin">val activityManager = getSystemService(Context.ACTIVITY_SERVICE) as ActivityManager

val memoryInfo = ActivityManager.MemoryInfo()
activityManager.getMemoryInfo(memoryInfo)

Log.d(TAG, "Low memory: ${memoryInfo.lowMemory}")
Log.d(TAG, "Available: ${memoryInfo.availMem / (1024 * 1024)} MB")
Log.d(TAG, "Threshold: ${memoryInfo.threshold / (1024 * 1024)} MB")

val processes = activityManager.runningAppProcesses
if (!processes.isNullOrEmpty()) {
    Log.d(TAG, "Process: ${processes.first().processName}")
}

// 주의해서 사용 (테스트/초기화 목적)
// activityManager.appNotResponding("App is not responding")
// activityManager.clearApplicationUserData()
</code></pre>
<blockquote>
<p><strong>활용 사례 — LeakCanary</strong>: Block이 관리하는 오픈소스 메모리 누수 감지 라이브러리로, 내부적으로 메모리 상태 추적에 ActivityManager를 활용한다.</p>
</blockquote>
<blockquote>
<p><strong>참고</strong>: 최신 안드로이드에선 일부 기능이 더 고도화된 API로 대체됐지만, 리소스 관리·최적화 도구로 여전히 유효하다.</p>
</blockquote>
<hr>
<h2>실전 질문</h2>
<p><strong>Q) <code>getMemoryInfo()</code>를 앱 성능 최적화에 어떻게 활용하며, 시스템이 메모리 부족 상태에 들어가면 개발자는 어떤 조치를 취해야 하나요?</strong></p>
<p><code>getMemoryInfo()</code>로 <code>MemoryInfo</code>를 채우면 <strong><code>availMem</code>(가용 메모리), <code>threshold</code>(이 아래로 떨어지면 백그라운드 프로세스가 종료되기 시작하는 임계값), <code>lowMemory</code>(현재 부족 상태 여부)</strong> 를 알 수 있다. 이를 모니터링해 메모리 압박 시 동작을 조절한다.</p>
<p>메모리 부족 상태에서의 조치:</p>
<ul>
<li><strong>캐시/비필수 객체 해제</strong> — 이미지 캐시, 미리 로드한 데이터 등 다시 만들 수 있는 것부터 비운다.</li>
<li><strong><code>onTrimMemory()</code> 콜백 대응</strong> — 시스템이 알려주는 메모리 압박 레벨에 맞춰 단계적으로 자원을 줄인다. (단순 폴링보다 권장되는 반응 지점)</li>
<li><strong>무거운 작업 보류/축소</strong> — 대용량 비트맵 다운샘플링, 백그라운드 작업 지연 등.</li>
<li><strong><code>isLowRamDevice()</code> 분기</strong> — 저사양 기기에선 처음부터 해상도·캐시 크기를 낮춰 부담을 줄인다.</li>
</ul>
<p>핵심은 <code>getMemoryInfo()</code>로 상태를 파악하되, 실제 대응은 <strong><code>onTrimMemory()</code> 같은 생명주기 콜백과 연계</strong>해 능동적으로 메모리를 반납하는 것이다.</p></body></html>