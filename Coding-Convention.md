# Kotlin
Kotlin의 기본 Convention을 사용 <br>
[Kotlin Coding Convention](https://kotlinlang.org/docs/coding-conventions.html)

## Method Naming
1. 메서드는 명령형 동사로 시작하여야 함
  - 예: startProcess(), stopTimer(), calculateTotal()

2. 메서드의 이름은 행동을 나타내야하며, 수행하는 작업을 명확히 표현해야 함
- 예: getUser(), setUser()

3. Boolean 반환 값의 경우 is, has, can 등으로 시작
- 예: isUserLoggedIn(), hasPermission()


<br>

# Android
IDE의 기본 Convention을 사용 (XML, Jetpack Compose, Gradle) <br>
- IDE 코드 컨벤션 자동 적용 단축키
  - Window/Linux: Ctrl + Alt + L
  - Mac: Cmd + Opt + L

<br>

# Convention by Layer
## Data layer
> data 패키지에서 정의
Repository Implementation <br>
- 네이밍 규칙: `기능 + RepositoryImpl` <br> ex) LoginRepositoryImpl 
<br>

Retrofit2 Interface <br>
- 네이밍 규칙: `기능 + Api` <br> ex) LoginApi
- [Sandwich](https://github.com/skydoves/sandwich) Response 사용 
```Kotlin
interface LoginApi {

  @POST(”login”)
  fun login(): ApiResponse<Sample>
}
``` 
<br>

Api Model <br>
- 네이밍 규칙: `기능 + Request` or `기능 + Response` <br> ex) LoginRequest, LoginResponse
- Kotlin Serialization 적용
<br>

Dao <br>
- 네이밍 규칙: `기능 + Dao` <br> ex) LoginDao
- Flow 활용을 위해 get의 해당하는 작업은 반환값 Flow로 설정 <br> ex) fun getInfo(): Flow<Info>
<br>

Entity <br>
- 네이밍 규칙: `기능 + Entity` <br> ex) LoginEntity
<br>


<br>

## Domain layer
> domain 패키지에서 정의
Repository Interface <br>
- 네이밍 규칙: `기능 + Repository` <br> ex) LoginRepository
<br>

Usecase <br>
- 네이밍 규칙: `명령형 동사 + 기능 + Usecase` <br> ex) GetUserInfoUsecase
- 모든 케이스에 대해 Usecase를 만들지 않고, 여러 Repository를 활용하거나 재사용성이 높은 경우에만 Usecase를 생성한다.
<br>

Model <br>
- 네이밍 규칙: `기능` <br>
- Model의 프로퍼티에는 기본값을 할당하지 않아야 한다.
<br>

Mapper <br>
- 네이밍 규칙: `기능 + Mapper` <br> ex) LoginMapper
- 하나의 Model과 관련되어 사용되는 Mapper는 하나의 파일에 정의
- 확장 함수를 활용하여 정의
```Kotlin
fun UserInfoResponse.toUserInfo() = UserInfo(
   id = this.id,
   name = this.name
)
``` 
<br>

## Presentation layer
> presentation 패키지에서 정의

### 구조
- presentation
  - `기능`
    - component
    - navigation
      - `기능 + navigation` 
    - `기능 + Screen`
    - `기능 + ViewModel`
    - `기능 + UiState`
    - `기능 + UiEffect`
 

Navigation <br>
```kotlin
fun NavController.navigateToLogin() {
    navigate(Route.Login)
}

fun NavGraphBuilder.loginNavGraph() {
    composable<Route.Login> {
        LoginRoute()
    }
}
```
<br>

Screen <br>
```kotlin
@Composable
fun SampleRoute(
    viewModel: SampleViewModel = hiltviewModel()
) {

    val uiState by viewModel.uiState.collectaslifecycle()
}

@Composable
fun SampleContent(
    uiState: UiState
) {
    FadeAnimatedVisibility(
        visible = uiState is Data
    ) {
        if (uiState is Data) {
            SampleScreen(
                uiState = uiState
            )
        }
    }
}

@Composable
fun SampleScreen(
    uiState: UiState.Data
) {
    A()
    B()
    C()
    D()
}
```
<br>

# Git
> Git Flow 사용. 브랜치는 5개 사용(main, develop, feature, hotfix, release)

## 브랜치 네이밍
- feature: feature/login
- release: release/1.0.0
- hotfix: hotfix/1.0.0 

## 커밋 메시지 컨벤션
- `브랜치`: 메시지 내용 (이슈 번호 or jira 티켓 아이디)
- ex) feat: 로그인 기능 구현 (#1)

## 기타 주의 사항
- feature 개발 후 Merge 전에 Develop으로 Rebase한 다음에 머지 진행.
- Merge할 때, Fast-Forward 되지 않게 신경쓰기
- PR 올리기 전에는 feauter를 rebase한 다음에 PR 올리기
- PR은 다른 개발자에게 검토 받은 후 Merge
