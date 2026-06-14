# 구성 변경이란?

구성 변경(Configuration Change) 이란 화면 회전, 언어 변경, 다크/라이트 모드 전환, 글꼴 크기 및 두께 조정 같은 **앱 설정 변경으로 인해 Activity나 Fragment가 재생성되는 상황**을 의미합니다. 이때 **일시적으로 UI 상태가 손실**될 수 있는데, 이를 적절하게 대응해야 사용자 경험을 향상시킬 수 있습니다. 

# 실전 질문 1 

>구성 변경을 처리하기 위한 전략에는 무엇이 있으며, ViewModel은 구성 변경으로부터 손실될 수 있는 UI 관련 데이터를 어떻게 보존하나요?

- ViewModel 
- onSaveInstanceState
- SavedStateHandle
- Compose의 rememberSaveable 
- 구성 변경 수동 처리 

## ViewModel 

ViewModel은 Activity/Fragment보다 생명주기가 길어서, 구성 변경에도 유지되어야 하는 UI 데이터를 저장하기에 이상적입니다. 

```kotlin 
private val viewModel: UserViewModel by viewModels()
```

<img width="522" height="543" alt="image" src="https://github.com/user-attachments/assets/f0828e83-3490-4f73-84a7-bf245a3a0802" />

구성 변경 상황에 Activity는 재생성되지만, ViewModelStore에 저장된 ViewModel은 유지됩니다.

```
1. Activity의 ViewModelStore 가져오기
2. ViewModelStore 내부 Map에서 MyViewModel key 조회
3. 있으면 기존 ViewModel 반환
4. 없으면 Factory로 새 ViewModel 생성
5. ViewModelStore에 저장
6. Activity가 구성 변경으로 재생성되면 ViewModelStore를 새 Activity가 다시 사용
7. Activity가 완전히 종료되면 ViewModelStore.clear() → ViewModel.onCleared()
```

## onSaveInstanceState

작고 단순한 UI 상태를 저장할 때 사용합니다. 큰 데이터나 비즈니스 데이터 저장용으로는 적절하지 않습니다.

* 스크롤 위치
* 선택된 탭
* 입력 중인 텍스트
* 체크 여부

```
화면 회전 전
→ onSaveInstanceState() 호출
→ keyword 저장

화면 회전 후 Activity 재생성
→ onCreate(savedInstanceState) 호출
→ savedInstanceState에서 keyword 복원
```

```kotlin 
class SearchActivity : AppCompatActivity() {

    private var keyword: String = ""

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_search)

        val editText = findViewById<EditText>(R.id.editText)

        keyword = savedInstanceState?.getString(KEY_KEYWORD) ?: ""
        editText.setText(keyword)

        editText.doAfterTextChanged {
            keyword = it.toString()
        }
    }

    override fun onSaveInstanceState(outState: Bundle) {
        outState.putString(KEY_KEYWORD, keyword)
        super.onSaveInstanceState(outState)
    }

    companion object {
        private const val KEY_KEYWORD = "keyword"
    }
}
```

## SavedStateHandle

ViewModel은 결국 메모리에 존재하는 객체이기 때문에, 시스템에 의해 **앱 프로세스가 종료되면 ViewModel도 함께 사라집니다.**
이때 SavedStateHandle을 사용하면 ViewModel 안에서 작은 UI 상태를 key-value 형태로 저장할 수 있고, **프로세스가 재생성될 때 해당 값을 복원**할 수 있습니다.

다만 SavedStateHandle은 영구 저장소가 아니므로 최소한의 상태만 저장하고, 실제 데이터는 DB나 Repository를 통해 다시 불러오는 방식으로 사용하는 것이 적절합니다.

```kotlin
class ProductDetailViewModel(
    private val savedStateHandle: SavedStateHandle,
    private val repository: ProductRepository
) : ViewModel() {

    private val productId: Long =
        savedStateHandle["productId"] ?: error("productId is required")

    val product = repository.getProduct(productId)
}
```

SavedStateHandle은 기존 ViewModel이 가지고 있던 작은 **상태 값을 Bundle에 저장해두었다가 새 ViewModel 생성 시 다시 넣어주는** 방식입니다.

```
ViewModel에서 savedStateHandle["keyword"] = "카페"
↓
SavedStateHandle 내부 Map에 값 저장
↓
Activity/Fragment가 onSaveInstanceState() 시점에 상태 저장
↓
SavedStateRegistry가 SavedStateHandle의 값을 Bundle로 수집
↓
시스템이 Bundle을 보관
↓
프로세스가 죽었다가 화면이 복원됨
↓
새 ViewModel 생성
↓
SavedStateHandle에 이전 Bundle 값이 주입됨
↓
savedStateHandle["keyword"]로 값 복원
```

## 구성 변경 수동 처리 

Manifest에서 특정 구성 변경을 직접 처리하도록 선언할 수도 있습니다.

```xml 
<activity
    android:name=".MainActivity"
    android:configChanges="orientation|screenSize" />
```

그러면 화면 회전 시 Activity가 재생성되지 않고 아래 메서드가 호출됩니다.

```kotlin 
override fun onConfigurationChanged(newConfig: Configuration) {
    super.onConfigurationChanged(newConfig)
}
```

# 실전 질문 2 

>AndroidManifest 파일에서 android:configChanges 속성은 액티비티 생명주기와 동작에 어떤 영향을 미치며, 액티비티 재시작에 의존하는 것이 아니라 onConfigurationChanged() 메서드를 사용해야 하는 시나리오의 예시를 들어주세요.

