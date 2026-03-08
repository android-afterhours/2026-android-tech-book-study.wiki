# Continuation Passing Style ( CPS ) 

저희가 코루틴을 사용할때, 대부분은 suspend 키워드만 사용하고 수동으로 재개(resume)을 하지 않는데 이는 왜그럴까요? 이유는 suspend 키워드 사용만으로도 kotlin 내부에서 CPS 스타일로 알아서 처리해주기 때문입니다.


suspend 키워드가 붙게되면 Continuation Passing Style 로 변환되게 됩니다. 간단하게 생각한다면 연속되는 콜백들의 흐름이라고 생각해도 됩니다. 
<img width="1670" height="685" alt="image" src="https://github.com/user-attachments/assets/825cd580-7160-4f29-8478-6b0f1210ff6c" />

내부적으로 suspend가 붙은 함수들에 대해서 일종의 label들이 붙게 됩니다. 이때, 이 label들이 Suspention Point(중단 지점과 재개 지점)이 됩니다. ( 이 부분은 코틀린 에서 자체 처리 ) 
<img width="1558" height="587" alt="image" src="https://github.com/user-attachments/assets/e28bfd0d-fd94-45cf-a05b-70dbc3cd20a9" />

그리고 이때, Cotinuation이라는 객체를 넘겨주어 일종의 상태값들을 넘겨주게 됩니다.
<img width="1563" height="586" alt="image" src="https://github.com/user-attachments/assets/921cd613-6215-4208-a10e-6d7b6a6bba41" />


# suspend 함수의 컴파일 과정


## suspend 함수의 컴파일러 내부 동작
<img width="1319" height="727" alt="image" src="https://github.com/user-attachments/assets/ff3923d9-d7b2-4a76-a08f-9cfc7946f79c" />
<img width="1319" height="740" alt="image" src="https://github.com/user-attachments/assets/c0198f78-5fa5-4a52-b8d5-bfa8e0b903f5" />

코틀린 컴파일러에는 suspend함수에 코드를 추가해줍니다. 또한 코루틴(suspend 함수)은 내부적으로 자기 자신을 계속 불러서 다음 단계(label)로 넘어가는 형태(재귀 호출) 로 동작합니다
근데 이런거 사용자가 하기 힘드니까? suspend를 붙어주면 kotlin compliler 가 알아서 해준다!

## FSM 기반 동기 코드

<img width="1311" height="739" alt="image" src="https://github.com/user-attachments/assets/e7f0d556-782d-4aa9-b7fb-2d4373705a99" />

우선은 FSM 기반 동기 코드를 변환해봅시다. 
왜 갑자기 동기코드가 나오냐면 비동기(코루틴)에서는 Contiunation이 쓰이는데 동기에서는 안쓰인 다는 차이점을 알아두면 좋기때문입니다.
동기코드의 경우 SharedData를 통해서 여러 context에서 데이터가 저장되고 자기 자신을 재귀호출하는 형식입니다.

<img width="1320" height="733" alt="image" src="https://github.com/user-attachments/assets/fe1b7dfe-cbda-497f-909e-33047a24a9f2" /> | <img width="1320" height="742" alt="image" src="https://github.com/user-attachments/assets/fa63426f-768d-45f5-afb1-121eafd4e20c" />
---|---|

다음과 같이 최초 실행시 label은 0에서 1이 되고 userid를 받아온후 resumewith에 user를 넘겨주면서 호출한다

이렇게 되면 label은 1로 변경되었으므로 label 1로 갈것이고 2 3 4 5 각각 label에서의 동작을 (sharedData의 요소들을 받아오는 작업)해주고 마지막에 이르러서는 데이터를 resumewith의 매개변수로 넘겨주어 재귀호출을 해줍니다.
<img width="1324" height="746" alt="image" src="https://github.com/user-attachments/assets/f9a157cf-a333-444c-954c-95d92b4e1ae0" />
마지막 label5에서는 더이상 재귀호출 하지 않고 마지막 값을 반환한다. 

## FSM 기반 비동기 코드
<img width="1324" height="744" alt="image" src="https://github.com/user-attachments/assets/223c3b15-43bd-40c2-88df-5c8566f7b333" />

이전에 봤던 동기코드 때와 비슷하지만 Continuation을 상속받은 SharedDataContinuation을 사용한다. ( 실제로 있는 클래스가 아니고 임의로 만든 클래스!! ) 
<img width="1318" height="743" alt="image" src="https://github.com/user-attachments/assets/ebace606-a282-4fde-baa9-b9db0c317fc9" />

주요 차이점이라면, 동기코드와는 달리 데이터를 직접 excute 로 하여금 넘겨주는게 아니고 Continuation 객체를 사용하도록 수정되었다.

<img width="640" height="360" alt="image" src="https://github.com/user-attachments/assets/a04e977e-cd35-4903-9db8-1e0307938465" /> | <img width="1323" height="745" alt="image" src="https://github.com/user-attachments/assets/a9fab46d-ab57-4809-bdb8-936f35b6ab51" />
---|---|

subscrible hell을 다음같이 when구문을 통해서 돌파해본 것 이다. FSM 동기 코드와 차이는 let부분이 subscibe으로 바뀐것이다.

내부에서 label을 바꾸는 형식으로 동작한다. 재귀에 의해서 동작하고 이전에 label값을 바뀌었으니 when 절로 인해서 다음 case가 실행 `findUserByIdAsMayBe`를 통해 내부에서 subscribe의 결과값을 resumeWith의 매개변수로 넘겨준다. 그렇기 때문에 findUserByIdAsMayBe와 실제로 결과가 subscribe에서 돌아오는 시점은 비동기로 동작하므로 차이가 있다.

마찬가지로 5번에서는 재귀호출을 하지 않는다. 


## 코루틴으로의 변환


<img width="1322" height="745" alt="image" src="https://github.com/user-attachments/assets/bbd789d8-3c1c-4f77-945b-8f5cdb032f60" />
extension 생성 ( 실제와 다름 )

<img width="1318" height="738" alt="image" src="https://github.com/user-attachments/assets/fe2bfa12-2e42-452b-bdb6-fdd22c5d9b27" />
subscribe 제거 

<img width="1321" height="742" alt="image" src="https://github.com/user-attachments/assets/41acd093-4d63-4ce3-9e0d-c4bb47b518b6" /> | <img width="1322" height="734" alt="image" src="https://github.com/user-attachments/assets/3a42d506-0106-4bba-8891-856625b62823" />
---|---|

when 이랑 contiunation 제거( 왜? 이 부분들은 코루틴이 해줄꺼니까 라고 영상에서도 말함.. )

<img width="1319" height="739" alt="image" src="https://github.com/user-attachments/assets/3e07dabc-a14b-4af8-a7a8-f8d53b9df5b6" />
최종적으로는 코루틴으로 대체!

즉, 코틀린 컴파일러는 우리가 했던 역순으로 when절 생성, continuation 삽입, extension 사용등의 코드를 추가해주어서 코루틴이 가독성있게 코드를 작성해도 subscribe hell없이 동작 할 수 있도록 해주는 것이다. 

## SuspensionPoint 

앞선 예시에서는 코드 실행 중, 계속해서 중단이 발생하였습니다. coroutine에서는 코드 실행 흐름에서 중단이 발생하는 지점을 suspension point라고 합니다. 
suspension point는 coroutine의 핵심 목표인 동시성 확보를 위해 매우 중요합니다. coroutine은 suspension point에서 실행을 중단합니다. 중단된 coroutine이 위치한 thread에서는 새롭게 생성된 혹은 대기중인 coroutine을 실행합니다.

이때, 짚고 넘어가야할 것은 코루틴은 OS에 의해 강제적으로 중단/재개가 일어나는 것이 아닌 협력적 스케줄링에 의해서 중단/재가가 반복합니다. 이때, 중단지점이 suspensionPoint 인 것이고 SuspensionPoint는 suspend function 키워드에 의해서 만들어진다고 볼 수 있습니다. 

<img width="990" height="426" alt="image" src="https://github.com/user-attachments/assets/9786764c-f604-4f45-b752-94dabf4cc486" />

## 관련 이슈 
* #56 [일시 중단 함수 매커니즘](https://github.com/android-afterhours/2026-android-tech-book-study/issues/56)
* #57 [일시 중단 함수와 구조화](https://github.com/android-afterhours/2026-android-tech-book-study/issues/57)
* #58 [코루틴에서 제공하는 대표적인 suspend 함수들](https://github.com/android-afterhours/2026-android-tech-book-study/issues/58)

### 참고 자료 : 
* [KotlinConf 2017 - Deep Dive into Coroutines on JVM by Roman Elizarov](https://www.youtube.com/watch?v=YrrUCSi72E8&t=110s) 
* [코루틴 위키](https://klarciel.net/wiki/kotlin/kotlin-coroutines/#coroutine-%ED%86%BA%EC%95%84%EB%B3%B4%EA%B8%B0)
* [코루틴 톺아보기 영상](https://www.youtube.com/watch?v=eJF60hcz3EU)
