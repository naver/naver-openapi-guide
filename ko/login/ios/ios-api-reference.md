# 네이버 로그인 라이브러리 API Reference

## 목차

- [1. NidOAuth](/docs/login/ios/ios-api-reference.md#1--nidoauth)
  - [Type Properties](/docs/login/ios/ios-api-reference.md#type-properties)
    - [1.1. shared](/docs/login/ios/ios-api-reference.md#1-1--shared)
  - [Instance Properties](/docs/login/ios/ios-api-reference.md#instance-properties)
    - [1.2. accessToken](/docs/login/ios/ios-api-reference.md#1-2--accesstoken)
  - [Instance Methods](/docs/login/ios/ios-api-reference.md#instance-methods)
    - [1.3. initialize(appName:clientId:universalLink:)](/docs/login/ios/ios-api-reference.md#1-3--initializeappname:clientid:universallink:)
    - [1.4. handleURL(_ url:)](/docs/login/ios/ios-api-reference.md#1-4--handleurl-url:)
    - [1.5. setLoginBehavior(_:)](/docs/login/ios/ios-api-reference.md#1-5--setloginbehavior:)
    - [1.6. requestLogin(from:scopes:nonce:callback:)](/docs/login/ios/ios-api-reference.md#1-6--requestloginfrom:scopes:nonce:callback:)
    - [1.7. requestAuthorizationCode(from:scopes:nonce:callback:)](/docs/login/ios/ios-api-reference.md#1-7--requestauthorizationcodefrom:scopes:nonce:callback:)
    - [1.8. logout()](/docs/login/ios/ios-api-reference.md#1-8--logout)
    - [1.9. disconnect(callback:)](/docs/login/ios/ios-api-reference.md#1-9--disconnectcallback:)
    - [1.10. getUserProfile(accessToken:callback:)](/docs/login/ios/ios-api-reference.md#1-10--getuserprofileaccesstoken:callback:)
    - [1.11. reauthenticate(from:scopes:nonce:callback:)](/docs/login/ios/ios-api-reference.md#1-11--reauthenticatefrom:scopes:nonce:callback:)
    - [1.12. repromptPermissions(from:scopes:nonce:callback:)](/docs/login/ios/ios-api-reference.md#1-12--repromptpermissionsfrom:scopes:nonce:callback:)
    - [1.13. verifyAccessToken(_:callback:)](/docs/login/ios/ios-api-reference.md#1-13--verifyaccesstoken:callback:)
  - [Type Aliases](/docs/login/ios/ios-api-reference.md#type-aliases)
    - [1.14. LoginResultCompletion](/docs/login/ios/ios-api-reference.md#1-14--loginresultcompletion)
- [2. LoginBehavior](/docs/login/ios/ios-api-reference.md#2--loginbehavior)
  - [2.1. app](/docs/login/ios/ios-api-reference.md#2-1--app)
  - [2.2. inAppBrowser](/docs/login/ios/ios-api-reference.md#2-2--inappbrowser)
  - [2.3. appPreferredWithInAppBrowserFallback](/docs/login/ios/ios-api-reference.md#2-3--apppreferredwithinappbrowserfallback)
- [3. LoginResult](/docs/login/ios/ios-api-reference.md#3--loginresult)
  - [3.1. accessToken](/docs/login/ios/ios-api-reference.md#3-1--accesstoken)
  - [3.2. idToken](/docs/login/ios/ios-api-reference.md#3-2--idtoken)
- [4. AccessToken](/docs/login/ios/ios-api-reference.md#4--accesstoken)
  - [4.1. tokenString](/docs/login/ios/ios-api-reference.md#4-1--tokenstring)
  - [4.2. expiresAt](/docs/login/ios/ios-api-reference.md#4-2--expiresat)
  - [4.3. isExpired](/docs/login/ios/ios-api-reference.md#4-3--isexpired)
- [5. IDToken](/docs/login/ios/ios-api-reference.md#5--idtoken)
  - [5.1. rawValue](/docs/login/ios/ios-api-reference.md#5-1--rawvalue)
  - [5.2. claims](/docs/login/ios/ios-api-reference.md#5-2--claims)
  - [5.3. nonce](/docs/login/ios/ios-api-reference.md#5-3--nonce)
  - [5.4. expiresAt](/docs/login/ios/ios-api-reference.md#5-4--expiresat)
  - [5.5. isExpired](/docs/login/ios/ios-api-reference.md#5-5--isexpired)
- [6. AuthorizationCodeResult](/docs/login/ios/ios-api-reference.md#6--authorizationcoderesult)
  - [6.1. authorizationCode](/docs/login/ios/ios-api-reference.md#6-1--authorizationcode)
  - [6.2. codeVerifier](/docs/login/ios/ios-api-reference.md#6-2--codeverifier)
  - [6.3. redirectURI](/docs/login/ios/ios-api-reference.md#6-3--redirecturi)
  - [6.4. nonce](/docs/login/ios/ios-api-reference.md#6-4--nonce)
- [7. NidScope](/docs/login/ios/ios-api-reference.md#7--nidscope)
  - [7.1. profile](/docs/login/ios/ios-api-reference.md#7-1--profile)
  - [7.2. openid](/docs/login/ios/ios-api-reference.md#7-2--openid)
  - [7.3. custom(String)](/docs/login/ios/ios-api-reference.md#7-3--customstring)
- [8. NidError](/docs/login/ios/ios-api-reference.md#8--niderror)
  - [8.1. clientError(NidError.ClientErrorDetail)](/docs/login/ios/ios-api-reference.md#8-1--clienterrorniderror-clienterrordetail)
  - [8.2. serverError(NidError.ServerErrorDetail)](/docs/login/ios/ios-api-reference.md#8-2--servererrorniderror-servererrordetail)
  - [8.3. ClientErrorDetail](/docs/login/ios/ios-api-reference.md#8-3--clienterrordetail)
  - [8.4. ServerErrorDetail](/docs/login/ios/ios-api-reference.md#8-4--servererrordetail)

## 1. NidOAuth

```swift
class NidOAuth
```

네이버 아이디로 로그인에서 제공하는 기본 클래스입니다. NidOAuth 클래스의 메서드는 다음과 같습니다.

### Type Properties

#### 1.1. shared

**설명**

NidOAuth 싱글턴 인스턴스를 얻습니다.

**구문**

```swift
static let shared: NidOAuth
```

### Instance Properties

#### 1.2. accessToken

**설명**

현재 애플리케이션에 저장된 AccessToken(접근 토큰)을 가져옵니다. 저장된 접근 토큰이 없는 경우 nil을 반환합니다.

`requestAuthorizationCode()`로 인가 코드를 받은 경우에는 접근 토큰이 저장되지 않으므로 nil을 반환합니다.

**구문**

```swift
var accessToken: AccessToken? { get }
```

**참고**

[AccessToken](/docs/login/ios/ios-api-reference.md#4--accesstoken)

### Instance Methods

#### 1.3. initialize(appName:clientId:universalLink:)

**설명**

NidOAuth 싱글턴 인스턴스 초기화 및 애플리케이션 설정값들을 주입합니다. NidOAuth 를 사용하기 전에 AppDelegate의 `application(_:didFinishLaunchingWithOptions:)` 에서 해당 메서드를 호출해야합니다.

**구문**

```swift
func initialize(appName: String, clientId: String, universalLink: URL? = nil)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|---|---|---|---|
| appName | String | Y | 네이버 앱의 로그인 화면에 표시할 애플리케이션 이름 |
| clientId | String | Y | 애플리케이션 등록 후 발급받은 클라이언트 아이디 |
| universalLink | URL? | N | 네이버앱에서 서드파티 앱으로 돌아올 때 사용할 Universal Link<br>https 스킴과 호스트를 포함해야 하며 쿼리, 프래그먼트를 포함할 수 없음<br>생략하거나 조건을 만족하지 않으면 URL Scheme으로 동작 |

**반환값**

없음

**참고**

URL Scheme은 `nidlogin.{Bundle ID}`로 고정됩니다. Info.plist 설정은 [URL Scheme 등록](/docs/login/ios/ios.md#5-1-url-scheme-등록)을 참고해주세요.

#### 1.4. handleURL(_ url:)

**설명**

네이버 앱으로 인증 후에 서드파티 앱으로 돌아온 URL을 처리합니다. SceneDelegate 의 `scene(_ scene: UIScene, openURLContexts: Set<UIOpenURLContext>)` 이나 AppDelegate 의 `application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any]) -> Bool`에서 호출되어야합니다.

Universal Link를 사용한다면 `scene(_:continue:)` 혹은 `application(_:continue:restorationHandler:)`에서 `NSUserActivity`의 `webpageURL`을 전달합니다.

**구문**

```swift
func handleURL(_ url: URL) -> Bool
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|---|---|---|---|
| url | URL | Y | 반환받은 URL |

**반환값**

NidOAuth가 URL을 처리했다면 `true`, 그렇지 않다면 `false`를 반환합니다.

#### 1.5. setLoginBehavior(_:)

**설명**

인증을 수행할 수단을 설정합니다.

**구문**

```swift
func setLoginBehavior(_ behavior: LoginBehavior)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|---|---|---|---|
| behavior | LoginBehavior | Y | 설정할 인증 방식<br>기본 값: `appPreferredWithInAppBrowserFallback` |

**반환값**

없음

**참고**

[LoginBehavior](/docs/login/ios/ios-api-reference.md#2--loginbehavior)

#### 1.6. requestLogin(from:scopes:nonce:callback:)

**설명**

네이버 로그인 인증 과정을 시작해서 접근 토큰을 발급 받습니다. 발급받은 접근 토큰은 애플리케이션에 저장됩니다.

`scopes`에 `.openid`를 포함하면 ID 토큰을 함께 발급받습니다.

**구문**

```swift
func requestLogin(
  from viewController: UIViewController? = nil,
  scopes: Set<NidScope> = [.profile],
  nonce: String? = nil,
  callback: @escaping LoginResultCompletion
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|---|---|---|---|
| from | UIViewController? | N | 로그인 화면을 표시할 화면.<br>생략하면 SDK에서 활성 윈도우를 찾아 화면 노출.<br>전달한 화면이 아직 표시되지 않은 상태라면 다른 화면으로 대체하지 않고 `presentationAnchorNotFound` 에러 반환 |
| scopes | Set&lt;NidScope&gt; | N | 요청할 scope. 생략하면 `.profile`로 요청 |
| nonce | String? | N | ID 토큰에 담을 nonce.<br>생략하면 SDK가 생성하며, `scopes`에 `.openid`가 없으면 무시 |
| callback | LoginResultCompletion | Y | 로그인 프로세스가 끝난 후 결과를 전달할 클로져(Closure) |

**반환값**

없음

**참고**

네아로 SDK는 갱신 토큰을 사용하지 않습니다. 접근 토큰이 만료된 경우 이 메서드를 호출하면 로그인 화면이 다시 표시됩니다.

[LoginResultCompletion](/docs/login/ios/ios-api-reference.md#1-14--loginresultcompletion), [NidScope](/docs/login/ios/ios-api-reference.md#7--nidscope)

#### 1.7. requestAuthorizationCode(from:scopes:nonce:callback:)

**설명**

네이버 로그인 인증 과정을 시작해서 인가 코드(authorization code)를 발급 받습니다. 접근 토큰은 발급하거나 저장하지 않습니다.

로그인 이후에도 접근 토큰이 계속 필요한 서비스에서 사용하며, 받은 인가 코드로 애플리케이션 서버에서 접근 토큰 발급을 요청합니다.

**구문**

```swift
func requestAuthorizationCode(
  from viewController: UIViewController? = nil,
  scopes: Set<NidScope> = [.profile],
  nonce: String? = nil,
  callback: @escaping (Result<AuthorizationCodeResult, NidError>) -> Void
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|---|---|---|---|
| from | UIViewController? | N | 로그인 화면을 표시할 화면.<br>생략하면 SDK에서 활성 윈도우를 찾아 화면 노출.<br>전달한 화면이 아직 표시되지 않은 상태라면 다른 화면으로 대체하지 않고 `presentationAnchorNotFound` 에러 반환 |
| scopes | Set&lt;NidScope&gt; | N | 요청할 scope. 생략하면 `.profile`로 요청 |
| nonce | String? | N | ID 토큰에 담을 nonce.<br>생략하면 SDK가 생성하며, `scopes`에 `.openid`가 없으면 무시 |
| callback | (Result&lt;AuthorizationCodeResult, NidError&gt;) -&gt; Void | Y | 인가 코드 발급 결과를 전달할 클로져(Closure) |

**반환값**

없음

**참고**

[AuthorizationCodeResult](/docs/login/ios/ios-api-reference.md#6--authorizationcoderesult)

#### 1.8. logout()

**설명**

로그아웃을 수행합니다. 클라이언트(애플리케이션)에 저장된 토큰 정보를 삭제합니다.

**구문**

```swift
func logout()
```

**파라미터**

없음

**반환값**

없음

#### 1.9. disconnect(callback:)

**설명**

클라이언트(애플리케이션)와 서버에 저장된 토큰 정보를 삭제합니다. 연동 정보가 삭제됩니다.

연동 해제에 실패하면 클라이언트에 저장된 토큰은 삭제되지 않습니다. 저장된 접근 토큰이 없으면 서버를 호출하지 않고 성공을 전달합니다.

**구문**

```swift
func disconnect(callback: @escaping (Result<Void, NidError>) -> Void)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|---|---|---|---|
| callback | (Result&lt;Void, NidError&gt;) -&gt; Void | Y | 연동 해제 프로세스가 끝난 후 결과를 전달할 클로져(Closure) |

**반환값**

없음

#### 1.10. getUserProfile(accessToken:callback:)

**설명**

사용자가 동의한 프로필 항목을 가져옵니다.

**구문**

```swift
func getUserProfile(
    accessToken: String,
    callback: @escaping (Result<[String : String], NidError>) -> Void
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|---|---|---|---|
| accessToken | String | Y | 로그인 결과로 받은 AccessToken의 tokenString |
| callback | (Result&lt;[String : String], NidError&gt;) -&gt; Void | Y | 가져온 프로필 항목에 대한 결과를 전달할 클로져(Closure)<br>프로필 항목 이름과 이에 대한 값이 Dictionary 타입으로 전달됨 |

**반환값**

없음

#### 1.11. reauthenticate(from:scopes:nonce:callback:)

**설명**

사용자로 하여금 다시 한번 인증을 수행하도록 합니다. 네이버앱으로 재인증을 수행하고 간편 로그인이 되어있는 경우 인증 절차가 바로 끝날 수 있습니다.

**구문**

```swift
func reauthenticate(
  from viewController: UIViewController? = nil,
  scopes: Set<NidScope> = [.profile],
  nonce: String? = nil,
  callback: @escaping LoginResultCompletion
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|---|---|---|---|
| from | UIViewController? | N | 로그인 화면을 표시할 화면.<br>생략하면 SDK에서 활성 윈도우를 찾아 화면 노출.<br>전달한 화면이 아직 표시되지 않은 상태라면 다른 화면으로 대체하지 않고 `presentationAnchorNotFound` 에러 반환 |
| scopes | Set&lt;NidScope&gt; | N | 요청할 scope. 생략하면 `.profile`로 요청 |
| nonce | String? | N | ID 토큰에 담을 nonce.<br>생략하면 SDK가 생성하며, `scopes`에 `.openid`가 없으면 무시 |
| callback | LoginResultCompletion | Y | 로그인 프로세스가 끝난 후 결과를 전달할 클로져(Closure) |

**반환값**

없음

#### 1.12. repromptPermissions(from:scopes:nonce:callback:)

**설명**

사용자에게 프로필 항목에 대한 동의를 다시 한번 요청합니다.

**구문**

```swift
func repromptPermissions(
  from viewController: UIViewController? = nil,
  scopes: Set<NidScope> = [.profile],
  nonce: String? = nil,
  callback: @escaping LoginResultCompletion
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|---|---|---|---|
| from | UIViewController? | N | 로그인 화면을 표시할 화면.<br>생략하면 SDK에서 활성 윈도우를 찾아 화면 노출.<br>전달한 화면이 아직 표시되지 않은 상태라면 다른 화면으로 대체하지 않고 `presentationAnchorNotFound` 에러 반환 |
| scopes | Set&lt;NidScope&gt; | N | 요청할 scope. 생략하면 `.profile`로 요청 |
| nonce | String? | N | ID 토큰에 담을 nonce.<br>생략하면 SDK가 생성하며, `scopes`에 `.openid`가 없으면 무시 |
| callback | LoginResultCompletion | Y | 로그인 프로세스가 끝난 후 결과를 전달할 클로져(Closure) |

**반환값**

없음

#### 1.13. verifyAccessToken(_:callback:)

**설명**

서버 API를 호출해 접근 토큰이 유효한지 확인합니다.

**구문**

```swift
func verifyAccessToken(
    _ accessToken: String,
    callback: @escaping (Result<Bool, NidError>) -> Void
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|---|---|---|---|
| accessToken | String | Y | 로그인 결과로 받은 AccessToken의 tokenString |
| callback | (Result&lt;Bool, NidError&gt;) -&gt; Void | Y | 접근 토큰의 유효성 검사 결과를 처리할 클로져(Closure) |

**반환값**

없음

### Type Aliases

#### 1.14. LoginResultCompletion

**설명**

로그인 프로세스가 끝났을 때 호출되는 클로져입니다.

**구문**

```swift
typealias LoginResultCompletion = (Result<LoginResult, NidError>) -> Void
```

## 2. LoginBehavior

```swift
enum LoginBehavior
```

인증 방식을 나타내는 Enumeration 입니다.

#### 2.1. app

**설명**

네이버 앱으로 인증을 수행합니다.

**구문**

```swift
case app
```

#### 2.2. inAppBrowser

**설명**

인앱 브라우저(ASWebAuthenticationSession)를 사용해서 인증을 수행합니다.

**구문**

```swift
case inAppBrowser
```

#### 2.3. appPreferredWithInAppBrowserFallback

**설명**

네이버 앱이 설치되어 있는 경우 네이버 앱으로, 그렇지 않은 경우 인앱 브라우저로 인증을 수행합니다.

**구문**

```swift
case appPreferredWithInAppBrowserFallback
```

## 3. LoginResult

```swift
struct LoginResult
```

로그인 결과를 포함하고 있는 객체입니다.

#### 3.1. accessToken

**설명**

네이버 로그인 서버에서 받은 AccessToken 객체를 반환합니다.

**구문**

```swift
let accessToken: AccessToken
```

**참고**

[AccessToken](/docs/login/ios/ios-api-reference.md#4--accesstoken)

#### 3.2. idToken

**설명**

네이버 로그인 서버에서 받은 IDToken 객체를 반환합니다. 로그인 요청의 `scopes`에 `.openid`를 포함한 경우에만 값이 있습니다.

**구문**

```swift
let idToken: IDToken?
```

**참고**

[IDToken](/docs/login/ios/ios-api-reference.md#5--idtoken)

## 4. AccessToken

```swift
struct AccessToken
```

네이버 로그인에서 사용하는 접근 토큰을 나타내는 객체입니다.

#### 4.1. tokenString

**설명**

접근 토큰 값을 나타냅니다.

**구문**

```swift
let tokenString: String
```

#### 4.2. expiresAt

**설명**

접근 토큰의 만료 시각을 나타냅니다. 접근 토큰이 발급된 GMT+0에서 유효 기간(3,600초)만큼을 더한 값으로 계산합니다.

**구문**

```swift
let expiresAt: Date
```

#### 4.3. isExpired

**설명**

접근 토큰이 만료 되었는지 반환합니다. 만료되었다면 `true`, 그렇지 않다면 `false`를 반환합니다.

**구문**

```swift
var isExpired: Bool { get }
```

## 5. IDToken

```swift
struct IDToken
```

OpenID Connect의 ID 토큰(JWT)을 나타내는 객체입니다.

네아로 SDK는 ID 토큰의 payload만 읽고 서명은 검증하지 않습니다. ID 토큰으로 사용자를 식별하는 경우 애플리케이션 서버에서 서명을 반드시 검증해야 합니다.

#### 5.1. rawValue

**설명**

ID 토큰 원문(JWT)을 나타냅니다.

**구문**

```swift
let rawValue: String
```

#### 5.2. claims

**설명**

ID 토큰 payload의 claim을 나타냅니다.

**구문**

```swift
let claims: [String: Any]
```

#### 5.3. nonce

**설명**

ID 토큰의 `nonce` claim을 나타냅니다.

**구문**

```swift
var nonce: String? { get }
```

#### 5.4. expiresAt

**설명**

ID 토큰의 `exp` claim으로 계산한 만료 시각을 나타냅니다.

**구문**

```swift
var expiresAt: Date? { get }
```

#### 5.5. isExpired

**설명**

ID 토큰이 만료 되었는지 반환합니다. 만료되었거나 `exp` claim이 없다면 `true`, 그렇지 않다면 `false`를 반환합니다.

**구문**

```swift
var isExpired: Bool { get }
```

## 6. AuthorizationCodeResult

```swift
struct AuthorizationCodeResult
```

인가 코드 요청 결과를 포함하고 있는 객체입니다. 애플리케이션 서버는 이 값으로 접근 토큰 발급을 요청합니다.

#### 6.1. authorizationCode

**설명**

발급된 인가 코드를 나타냅니다. 토큰 발급 요청 시 `code`로 전송합니다.

**구문**

```swift
let authorizationCode: String
```

#### 6.2. codeVerifier

**설명**

인가 요청에 사용한 PKCE code_verifier를 나타냅니다. 토큰 발급 요청 시 `code_verifier`로 전송합니다.

**구문**

```swift
let codeVerifier: String
```

#### 6.3. redirectURI

**설명**

인가 요청에 사용한 redirect_uri를 나타냅니다. 토큰 발급 요청 시 같은 값을 `redirect_uri`로 전송합니다.

**구문**

```swift
let redirectURI: String
```

#### 6.4. nonce

**설명**

인가 요청에 사용한 nonce를 나타냅니다. `scopes`에 `.openid`를 포함한 경우에만 값이 있으며, ID 토큰의 nonce와 대조할 때 사용합니다.

**구문**

```swift
let nonce: String?
```

## 7. NidScope

```swift
enum NidScope
```

로그인 요청 시 지정할 scope를 나타내는 Enumeration 입니다.

#### 7.1. profile

**설명**

프로필 조회 권한을 요청합니다. scope를 지정하지 않으면 기본으로 사용됩니다.

**구문**

```swift
case profile
```

#### 7.2. openid

**설명**

OpenID Connect 로그인을 요청합니다. 로그인에 성공하면 ID 토큰을 함께 발급받습니다.

**구문**

```swift
case openid
```

#### 7.3. custom(String)

**설명**

위에 정의되지 않은 scope를 문자열로 직접 지정합니다.

**구문**

```swift
case custom(String)
```

## 8. NidError

```swift
enum NidError
```

네이버 아이디로 로그인 SDK에서 발생할 수 있는 에러들을 정의하는 Enumeration 타입입니다.

#### 8.1. clientError(NidError.ClientErrorDetail)

**설명**

클라이언트(서드파티 앱)에서 발생한 에러를 나타냅니다.

**구문**

```swift
case clientError(NidError.ClientErrorDetail)
```

#### 8.2. serverError(NidError.ServerErrorDetail)

**설명**

서버에서 발생한 에러를 나타냅니다.

**구문**

```swift
case serverError(NidError.ServerErrorDetail)
```

#### 8.3. ClientErrorDetail

**설명**

클라이언트에서 발생한 에러에 대한 설명을 나타내는 Enumeration 타입입니다.

**구문**

```swift
enum ClientErrorDetail
```

##### 8.3.1. canceledByUser

**설명**

사용자가 로그인 프로세스를 취소했을 때 발생하는 에러입니다.

**구문**

```swift
case canceledByUser
```

##### 8.3.2. initalizeNotCalled

**설명**

NidOAuth의 `initialize()` 가 AppDelegate 의 `application(_:didFinishLaunchingWithOptions:)` 에서 호출되지 않았을 때 발생하는 에러입니다.

**구문**

```swift
case initalizeNotCalled
```

##### 8.3.3. invalidClientConfigurationFormat

**설명**

`initialize()` 에 전달한 설정값으로 인가 요청 URL을 만들 수 없을 때 발생하는 에러입니다. clientId, Bundle ID 등에 URL에 쓸 수 없는 문자가 들어갔는지 확인해주세요.

**구문**

```swift
case invalidClientConfigurationFormat
```

##### 8.3.4. missingClientConfiguration

**설명**

애플리케이션 설정값이 주입되지 않은 상태에서 로그인을 요청했을 때 발생하는 에러입니다. `initialize()` 를 먼저 호출했는지 확인해주세요.

**구문**

```swift
case missingClientConfiguration
```

##### 8.3.5. multipleInitalizationAttempt

**설명**

`initialize()` 를 두 번 이상 호출했을 때 발생하는 에러입니다. 두 번째 호출부터는 아무 일도 하지 않고 로그만 남기며, 콜백으로 전달되지는 않습니다. 앱을 실행할 때 한 번만 호출해주세요.

**구문**

```swift
case multipleInitalizationAttempt
```

##### 8.3.6. naverAppNotInstalled

**설명**

NidOAuth의 loginBehavior가 `app`으로 설정되어있지만, 사용자가 네이버앱을 설치하지 않아 로그인이 불가능할 때 발생하는 에러입니다.

**구문**

```swift
case naverAppNotInstalled
```

##### 8.3.7. presentationAnchorNotFound

**설명**

로그인 화면을 표시할 윈도우를 찾지 못했을 때 발생하는 에러입니다. `from`을 생략하면 SDK에서 활성 윈도우를 찾는데, 앱이 백그라운드에 있어 활성 윈도우가 없으면 이 에러를 반환합니다. `from`으로 UIViewController를 전달했다면 그 UIViewController가 아직 화면에 표시되지 않은 경우 다른 화면으로 대체하지 않고 이 에러를 반환합니다.

**구문**

```swift
case presentationAnchorNotFound
```

##### 8.3.8. unsupportedResponseType

**설명**

정의되지 않은 반환 형식으로 요청했을 때 서버에서 내려주는 에러입니다.

**구문**

```swift
case unsupportedResponseType
```

#### 8.4. ServerErrorDetail

**설명**

서버에서 발생한 에러에 대한 설명을 나타내는 Enumeration 타입입니다.

**구문**

```swift
enum ServerErrorDetail
```

##### 8.4.1. authError

**설명**

네이버 로그인 서버에서 전달한 에러를 나타냅니다.

**구문**

```swift
case authError(
    errorCode: String,
    errorDescription: String?
)
```

**참고**

[네이버 로그인 에러 코드](https://developers.naver.com/docs/login/api/api.md#5--%EC%97%90%EB%9F%AC-%EC%BD%94%EB%93%9C)

##### 8.4.2. invalidResponseFormat

**설명**

네아로 SDK가 정의하지 않은 응답이 서버로부터 내려올 때 발생하는 에러입니다.

**구문**

```swift
case invalidResponseFormat
```

##### 8.4.3. invalidState

**설명**

인가 코드 발급 요청 할 때 생성한 state와 인가 코드와 함께 응답 받은 state 값이 다를 때 발생하는 에러입니다.

expected 값을 기대했지만 actual이 전달되었다는 것을 뜻합니다.

**구문**

```swift
case invalidState(
    expected: String,
    actual: String?
)
```

##### 8.4.4. invalidNonce

**설명**

로그인 요청에 사용한 nonce와 ID 토큰의 nonce 값이 다를 때 발생하는 에러입니다. `scopes`에 `.openid`를 포함한 경우에만 발생합니다.

expected 값을 기대했지만 actual이 전달되었다는 것을 뜻합니다.

**구문**

```swift
case invalidNonce(
    expected: String,
    actual: String?
)
```

##### 8.4.5. invalidURLResponse

**설명**

서드파티앱으로 돌아왔을 때 전달된 URL이 네아로 SDK가 정의하지 않은 형태일 때 발생하는 에러입니다.

**구문**

```swift
case invalidURLResponse(URL)
```

##### 8.4.6. networkError

**설명**

네트워크 에러를 나타냅니다.

**구문**

```swift
case networkError((any Error)?)
```

##### 8.4.7. webAuthenticationInternalError

**설명**

인앱 브라우저(ASWebAuthenticationSession) 내부에서 발생한 에러를 나타냅니다.

**구문**

```swift
case webAuthenticationInternalError((any Error)?)
```
