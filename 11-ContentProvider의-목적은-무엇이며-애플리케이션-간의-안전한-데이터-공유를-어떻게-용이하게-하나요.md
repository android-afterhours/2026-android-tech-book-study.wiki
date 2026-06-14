# 개념 

ContentProvider는 구조화된 데이터에 대한 접근을 관리하고, 어플리케이션 간 데이터 공유를 위한 표준화된 인터페이스를 제공하는 컴포넌트입니다.

다른 앱이나 컴포넌트가 데이터를 쿼리, 삽입, 수정, 삭제하는 데 사용할 수 있는 중앙 저장소 역할이며, 앱 간의 안전하고 일관된 데이터 공유를 보장합니다. 

# 목적 

ContentProvider의 주요 목적은 데이터 접근 로직을 캡슐화하여 앱 간 데이터 공유를 더 쉽고 안전하게 만드는 것입니다. 

로컬 및 네트워크 데이터 소스를 추상화하고 데이터와 상호작용하기 위한 통합 인터페이스를 제공합니다.

# 사용 사례 

- 다른 어플리케이션 간 데이터 공유 
- 앱 시작 시 컴포넌트 또는 리소스 초기화 
- 연락처, 미디어 파일 같은 구조화된 데이터에 대한 접근 제공 
- 연락처 앱, 파일 선택기 같은 안드로이드 시스템 기능과의 통합 
- 세분화된 보안 제어를 통한 데이터 접근 허용 

# 주요 구성 요소 

ContentProvider는 데이터 접근 주소로 URI를 사용하며, URI는 다음으로 구성됩니다. 

1. `Authority` : ContentProvider를 식별 ex) com.example.myapp.provider
2. `Path` : 데이터 유형 지정 ex) /users, /products
3. `ID` (Optional) :  데이터셋 내부의 특정 항목 참조 

# 등록 방법 

다른 앱에서 ContentProvider에 접근하려면 AndroidManifest.xml 파일에 선언해야 합니다. authority 속성으로 ContentProvider를 고유하게 식별합니다. 

```xml 

```

# 구현 방법 

# 실전 질문 

>ContentProvider URI의 주요 구성 요소는 무엇이며, ContentResolver는 데이터를 쿼리하거나 수정하기 위해 ContentProvider와 어떻게 상호작용 하나요? 