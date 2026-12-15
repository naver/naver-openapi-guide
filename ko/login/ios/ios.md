# iOS

위 문서는 네이버 아이디로 로그인 iOS SDK의 최신 버전에 대한 가이드를 제공합니다.

네이버 아이디로 로그인 iOS SDK는 서드파티 애플리케이션에서 네이버에서 제공하는 로그인, 로그아웃, 토큰 관리 등의 기능을 쉽게 구현할 수 있게 합니다.

네아로 SDK 6.0.0부터는 Public Client 환경을 기반으로 PKCE(Proof Key for Code Exchange)와 OpenID Connect(OIDC)를 제공합니다. 클라이언트 시크릿(Client Secret)과 갱신 토큰(Refresh Token)은 사용하지 않습니다.

<div class="con">
    <div class="buttons2">
        <a class="btn_b_hi3" href="https://github.com/naver/naveridlogin-sdk-ios-swift">라이브러리 및 샘플앱 보기 &gt;</a>
        <a class="btn_b_hi3" href="https://github.com/naver/naveridlogin-sdk-ios-swift/issues">이슈 등록 &gt;</a>
        <a class="btn_b_hi3" href="https://developers.naver.com/apps/#/register?api=nvlogin">오픈 API 이용 신청 &gt;</a>
    </div>
</div>

라이브러리 및 샘플앱 보기를 통해 소스코드를 참고할 수 있습니다.

문의사항이 있다면 GitHub Issue를 생성해서 이슈를 등록해주세요.

네이버 아이디로 로그인을 구현하기 전 오픈 API 이용 신청을 먼저 진행해주세요.

아래 네아로 SDK 적용 예제는 Swift로 작성되었습니다. 개발 시 참고 부탁드립니다.

> **참고**<br>
>
> 이 문서는 네아로 SDK 6.0.0 이상 버전을 기준으로 작성되었습니다. 5.x.x 버전은 [iOS 5.x.x 가이드](/docs/login/ios/ios-v5.md)를 참고해주세요.
>
> 5.x.x에서 6.0.0으로 업데이트한다면 [16. 5.x.x에서 6.0.0으로 마이그레이션](/docs/login/ios/ios.md#16--5-x-x에서-6-0-0으로-마이그레이션)을 확인해주세요.

## 목차

- [1. 요구 사항](/docs/login/ios/ios.md#1--요구-사항)
- [2. 네이버 아이디로 로그인 SDK 구성](/docs/login/ios/ios.md#2--네이버-아이디로-로그인-sdk-구성)
- [3. 개발 환경 설정](/docs/login/ios/ios.md#3--개발-환경-설정)
- [4. 개발자센터 설정](/docs/login/ios/ios.md#4--개발자센터-설정)
- [5. Info.plist 설정](/docs/login/ios/ios.md#5--info-plist-설정)
- [6. 기본 설정](/docs/login/ios/ios.md#6--기본-설정)
- [7. 로그인](/docs/login/ios/ios.md#7--로그인)
- [8. OpenID Connect (선택)](/docs/login/ios/ios.md#8--openid-connect-선택)
- [9. 접근 토큰 획득](/docs/login/ios/ios.md#9--접근-토큰-획득)
- [10. 접근 토큰 재발급](/docs/login/ios/ios.md#10--접근-토큰-재발급)
- [11. 로그아웃](/docs/login/ios/ios.md#11--로그아웃)
- [12. 연동 해제](/docs/login/ios/ios.md#12--연동-해제)
- [13. 재인증 및 재동의](/docs/login/ios/ios.md#13--재인증-및-재동의)
- [14. 오픈 API 호출](/docs/login/ios/ios.md#14--오픈-api-호출)
- [15. Universal Link 설정 (선택)](/docs/login/ios/ios.md#15--universal-link-설정-선택)
- [16. 5.x.x에서 6.0.0으로 마이그레이션](/docs/login/ios/ios.md#16--5-x-x에서-6-0-0으로-마이그레이션)

## 1. 요구 사항

네이버 아이디로 로그인 iOS SDK 6.0.0 버전부터는 다음과 같은 환경이 필요합니다.

- 애플리케이션 사용 환경: iOS 15.0 이상
- IDE: Xcode 16.0 이상
- Swift: 5.0 이상

## 2. 네이버 아이디로 로그인 SDK 구성

네이버 아이디로 로그인 iOS SDK는 다음과 같이 이루어져있습니다.

- NidThirdPartyLogin: 네아로 SDK
- NidThirdPartyLoginSample: 네아로 SDK를 사용하는 예제 프로젝트

<div class="con">
    <div class="buttons2">
        <a class="btn_b_hi3" href="https://github.com/naver/naveridlogin-sdk-ios-swift">라이브러리 및 샘플앱 보기 &gt;</a>
    </div>
</div>

## 3. 개발 환경 설정

네아로 SDK는 CocoaPods와 Swift Package를 통한 설치를 지원합니다.

### 3.1 Swift Package Manager를 사용하는 경우

Xcode 프로젝트를 연 후, `File > Add Package Dependencies...` 를 선택합니다.

아래 URL을 패키지 레포지토리(repository)에 입력한 후, `Add Package` 를 선택합니다.

```
https://github.com/naver/naveridlogin-sdk-ios-swift
```

### 3.2 CocoaPods를 사용하는 경우

Podfile에 아래와 같이 작성해서 네이버 아이디로 로그인 SDK 의존성을 추가합니다.

```ruby
# Podfile
use_frameworks!

target 'YOUR_APP_TARGET' do
  pod 'NidThirdPartyLogin'
end
```

`YOUR_APP_TARGET` 에는 네아로 SDK 의존성을 추가할 타겟을 작성합니다.

아래 명령어를 입력해 Podfile에 작성된 라이브러리를 설치합니다.

```
$ pod install
```

## 4. 개발자센터 설정

네아로 SDK 6.0.0 이상을 사용하려면 개발자센터에서 iOS(SDK v6.0.0 이상) 환경을 추가해야 합니다.

### 4.1 iOS(SDK v6.0.0 이상) 환경 선택

`Application > 내 애플리케이션 > 앱 선택 > API 설정`에서 로그인 오픈 API 서비스 환경으로 `iOS(SDK v6.0.0 이상)`를 선택합니다.

이 환경을 선택하면 애플리케이션에 Public Client 기능이 활성화되어, 클라이언트 시크릿 없이 PKCE 기반으로 로그인할 수 있습니다.

### 4.2 Callback URL 등록

`iOS(SDK v6.0.0 이상)` 환경의 Callback URL에 다음 항목을 등록합니다.

| 항목 | 필수 여부 | 설명 |
|---|---|---|
| Bundle ID | Y | 애플리케이션의 Bundle ID. 최대 10개까지 등록할 수 있습니다.<br>Info.plist에는 `nidlogin.{Bundle ID}` 형식의 URL Scheme을 등록합니다. ([5.1 URL Scheme 등록](/docs/login/ios/ios.md#5-1-url-scheme-등록) 참고) |
| Universal Link | N | Universal Link를 사용하는 애플리케이션만 입력합니다. 최대 5개까지 등록할 수 있습니다.<br>`https://` 로 시작하는 주소를 그대로 입력합니다. ([15. Universal Link 설정](/docs/login/ios/ios.md#15--universal-link-설정-선택) 참고) |

> **참고**<br>
>
> 등록하지 않은 Bundle ID나 Universal Link로 로그인을 요청하면 서버에서 오류가 발생합니다.

## 5. Info.plist 설정

로그인을 수행하기 전 아래 항목들을 Info.plist에 작성해야합니다.

### 5.1 URL Scheme 등록

네이버앱을 통한 로그인 후, 서드파티 앱으로 돌아올 때 필요한 URL Scheme을 Info.plist에 등록합니다.

네아로 SDK는 `nidlogin.{Bundle ID}` 형식의 고정된 URL Scheme을 사용합니다. 아래와 같이 작성하면 빌드 시 애플리케이션의 Bundle ID가 들어갑니다.

```xml
<key>CFBundleURLTypes</key>
  <array>
    <dict>
      <key>CFBundleURLName</key>
      <string>nidlogin</string>
      <key>CFBundleURLSchemes</key>
      <array>
        <string>nidlogin.$(PRODUCT_BUNDLE_IDENTIFIER)</string>
      </array>
    </dict>
  </array>
```

서드파티 앱에서 네이버앱을 실행할 수 있도록 Queried URL Schemes에 다음과 같이 네이버앱 URL Scheme을 작성합니다.

```xml
<key>LSApplicationQueriesSchemes</key>
  <array>
    <string>naversearchapp</string>
    <string>naversearchthirdlogin</string>
  </array>
```

> **참고**<br>
>
> 네아로 SDK는 실행 중인 애플리케이션의 Bundle ID로 URL Scheme을 만듭니다. `CFBundleURLSchemes`에 다른 값을 작성하면 로그인 후 앱으로 돌아오지 못합니다.
>
> 개발자센터에 등록한 Bundle ID와 애플리케이션의 Bundle ID가 같아야 합니다.

## 6. 기본 설정

### 6.1 NidOAuth 초기화

AppDelegate의 `application(_:didFinishLaunchingWithOptions:)` 에서 아래 메소드를 호출해서 NidOAuth 객체 초기화 및 애플리케이션 설정값들을 주입합니다.

```swift
func initialize(appName: String, clientId: String, universalLink: URL? = nil)
```

위 메소드 인자로 넘기는 애플리케이션 설정 값들은 [오픈 API 이용 신청 >](https://developers.naver.com/apps/#/register?api=nvlogin)후, `Application > 내 애플리케이션 > 앱 선택`을 통해 확인할 수 있습니다.

| 파라미터명 | 설명 | 확인 방법 |
|---|---|---|
| appName | 네이버 앱의 로그인 화면에 표시할 애플리케이션 이름 | 직접 입력 |
| clientId | 애플리케이션 등록 후 발급받은 클라이언트 아이디 | 애플리케이션 정보 |
| universalLink | 네이버앱에서 서드파티 앱으로 돌아올 때 사용할 Universal Link (선택) | [15. Universal Link 설정](/docs/login/ios/ios.md#15--universal-link-설정-선택) 참고 |

예제 코드

```swift
// AppDelegate.swift
import NidThirdPartyLogin

func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
  NidOAuth.shared.initialize(
    appName: "{애플리케이션 이름}",
    clientId: "{클라이언트 아이디}"
  )

  return true
}
```

### 6.2 인증 방식 설정

`LoginBehavior` 를 사용해 네이버 로그인에 사용할 인증 방식을 설정합니다.

iOS에서 네이버 로그인을 사용할 때 설정 가능한 인증 방식은 3가지가 있습니다.

1. 네이버 앱을 활성화해서 인증하는 방식
2. 애플리케이션 내에서 인앱 브라우저(ASWebAuthenticationSession)를 실행해 인증하는 방식
3. 네이버 앱이 설치된 경우 네이버 앱으로 인증, 네이버 앱이 설치되어있지 않은 경우 인앱 브라우저를 실행해 인증하는 방식

각 방식에 대한 설정 방법은 다음과 같습니다.

```swift
NidOAuth.shared.setLoginBehavior(.app) // 1번 방식
NidOAuth.shared.setLoginBehavior(.inAppBrowser) // 2번 방식
NidOAuth.shared.setLoginBehavior(.appPreferredWithInAppBrowserFallback) // 3번 방식
```

위 3가지 방식 중 하나를 선택하여 인증 방식을 설정할 수 있습니다.

> **참고**<br>
>
> 인증 방식을 개발자가 설정하지 않는 경우, 기본적으로 3번 방식 (`appPreferredWithInAppBrowserFallback`)으로 인증을 수행합니다.

### 6.3 앱 복귀 처리

네이버앱에서 서드파티 앱으로 돌아왔을 때의 URL을 처리하려면, AppDelegate 또는 SceneDelegate 에서 URL을 핸들링해줘야합니다.

기본적으로 SceneDelegate를 사용해서 URL을 처리하게 됩니다. 만약 SceneDelegate를 사용하고 있지 않다면, AppDelegate 에서 URL을 처리합니다. SwiftUI를 사용한다면 `onOpenURL`에서 처리합니다.

아래 코드를 참고해서 NidOAuth의 `handleURL()`을 작성해주세요.

> **참고**<br>
>
> `UIApplicationSceneManifest` 설정이 Info.plist 파일에 있다면 SceneDelegate에서, 그렇지 않다면 AppDelegate 에서 URL을 처리합니다.

SceneDelegate 예제 코드

```swift
// SceneDelegate.swift
func scene(_ scene: UIScene, openURLContexts URLContexts: Set<UIOpenURLContext>) {
  if let url = URLContexts.first?.url {
    if NidOAuth.shared.handleURL(url) { // 네이버앱에서 전달된 URL인 경우
      return
    }

    // 다른 앱에서 들어온 URL 처리
  }
  ...
}
```

AppDelegate 예제 코드

```swift
// AppDelegate.swift
func application(_ app: UIApplication, open url: URL, options: [UIApplication.OpenURLOptionsKey : Any] = [:]) -> Bool {
  if NidOAuth.shared.handleURL(url) { // 네이버앱에서 전달된 URL인 경우
    return true
  }

  // 다른 앱에서 들어온 URL 처리

  return false
}
```

SwiftUI 예제 코드

```swift
WindowGroup {
  ContentView()
    .onOpenURL { url in
      if NidOAuth.shared.handleURL(url) { // 네이버앱에서 전달된 URL인 경우
        return
      }

      // 다른 앱에서 들어온 URL 처리
    }
}
```

> **참고**<br>
>
> `handleURL()` 의 결과가 `false` 라면 네이버앱이 아닌 다른 앱에서 들어온 URL로 처리해야합니다.
>
> Universal Link를 사용한다면 Universal Link로 돌아온 URL도 `handleURL()`로 전달해야 합니다. [15. Universal Link 설정](/docs/login/ios/ios.md#15--universal-link-설정-선택)을 참고해주세요.

## 7. 로그인

### 7.1 로그인

NidOAuth 객체 싱글톤 인스턴스의 다음 API를 호출해 접근 토큰(Access Token)을 요청합니다.

```swift
func requestLogin(
  from viewController: UIViewController? = nil,
  scopes: Set<NidScope> = [.profile],
  nonce: String? = nil,
  callback: @escaping LoginResultCompletion
)
```

API가 호출되면, 네이버앱 혹은 인앱 브라우저를 통해 로그인 프로세스가 시작됩니다.

`from` 파라미터에는 로그인 화면을 표시할 화면을 전달합니다. 생략하면 SDK에서 활성 윈도우를 찾아 화면을 노출합니다. 전달한 화면이 아직 표시되지 않은 상태라면 다른 화면으로 대체하지 않고 `presentationAnchorNotFound` 에러를 반환합니다.

`scopes`와 `nonce` 파라미터는 [8. OpenID Connect](/docs/login/ios/ios.md#8--openid-connect-선택)를 참고해주세요.

`reauthenticate()`, `repromptPermissions()` 도 같은 방식으로 `from`, `scopes`, `nonce` 파라미터를 받습니다.

`callback` 파라미터에는 로그인 프로세스가 끝났을 때 호출할 `LoginResultCompletion` 타입의 클로저를 전달합니다.

```swift
typealias LoginResultCompletion = (Result<LoginResult, NidError>) -> Void
```

로그인에 성공했을 때는 Result Type으로 Success와 함께 `LoginResult`가 전달됩니다.

`LoginResult` 는 `AccessToken`과 `IDToken`을 포함하고 있습니다. `IDToken`은 `scopes`에 `.openid`를 넣은 경우에만 전달됩니다.

```swift
struct LoginResult {
  let accessToken: AccessToken
  let idToken: IDToken?
}
```

`AccessToken`의 `tokenString` 속성에 접근해서 접근 토큰 값을 획득할 수 있습니다.

로그인에 실패했을 때는 Result Type으로 Failure와 함께 `NidError`가 전달됩니다.

`NidError`는 열거형 타입으로 발생한 에러에 대한 정의가 포함되어 있습니다.

> **참고**<br>
>
> [NidError](/docs/login/ios/ios-api-reference.md#8--niderror)

예제 코드

```swift
NidOAuth.shared.requestLogin { result in
  switch result {
  case .success(let loginResult):
    print("Access Token: ", loginResult.accessToken.tokenString)
  case .failure(let error):
    print("Error: ", error.localizedDescription)
  }
}
```

### 7.2 인가 코드 요청 (선택)

`requestAuthorizationCode()` 를 호출하면 네아로 SDK는 인가 코드(authorization code) 발급까지만 진행합니다.

```swift
func requestAuthorizationCode(
  from viewController: UIViewController? = nil,
  scopes: Set<NidScope> = [.profile],
  nonce: String? = nil,
  callback: @escaping (Result<AuthorizationCodeResult, NidError>) -> Void
)
```

네아로 SDK v6.0.0부터는 갱신 토큰(Refresh Token)으로 접근 토큰(Access Token)을 갱신하는 기능을 제공하지 않습니다. 로그인할 때만 접근 토큰을 사용한다면 `requestLogin()`을 사용합니다.

로그인 이후에도 오픈 API 호출 등으로 접근 토큰이 계속 필요한 서비스라면, `requestAuthorizationCode()`로 인가 코드를 받은 뒤 애플리케이션 서버에서 네아로 서버로 접근 토큰 발급을 요청합니다. 이후 접근 토큰 갱신도 애플리케이션 서버에서 처리합니다. 자세한 내용은 [네이버 로그인 API 명세](https://developers.naver.com/docs/login/api/api.md)를 참고해주세요.

애플리케이션 서버는 `AuthorizationCodeResult`의 값으로 토큰 발급을 요청합니다.

| 값 | 설명 |
|---|---|
| authorizationCode | 발급된 인가 코드로 토큰 발급 요청 시 `code`로 전송합니다. |
| codeVerifier | 인가 요청에 사용한 PKCE code_verifier로 토큰 발급 요청 시 `code_verifier`로 전송합니다. |
| redirectURI | 인가 요청에 사용한 redirect_uri로 토큰 발급 요청 시 같은 값을 `redirect_uri`로 전송합니다. |
| nonce | `scopes`에 `.openid`를 포함한 경우에만 값이 있습니다. ID 토큰의 nonce와 대조할 때 사용합니다. |

예제 코드

```swift
NidOAuth.shared.requestAuthorizationCode { result in
  switch result {
  case .success(let codeResult):
    // 애플리케이션 서버로 전달해 토큰 발급 요청
    sendToServer(
      code: codeResult.authorizationCode,
      codeVerifier: codeResult.codeVerifier,
      redirectURI: codeResult.redirectURI
    )
  case .failure(let error):
    print("Error: ", error.localizedDescription)
  }
}
```

> **참고**<br>
>
> 이 방법으로 로그인하면 네아로 SDK는 토큰을 발급하거나 저장하지 않습니다. `NidOAuth.shared.accessToken`은 `nil`을 반환하며, 연동 해제도 애플리케이션 서버에서 처리해야 합니다.

## 8. OpenID Connect (선택)

네아로 SDK는 OpenID Connect(OIDC)를 지원합니다. 로그인 요청의 `scopes`에 `.openid`를 포함하면 접근 토큰과 함께 ID 토큰(ID Token)을 발급받습니다.

### 8.1 scope 지정

`requestLogin()`, `requestAuthorizationCode()`, `reauthenticate()`, `repromptPermissions()` 의 `scopes` 파라미터로 요청할 scope를 지정할 수 있습니다. 지정하지 않으면 `.profile`로 요청합니다.

| scope | 설명 |
|---|---|
| `.profile` | 기본 scope로 프로필 조회 권한을 요청합니다. |
| `.openid` | OpenID Connect 로그인을 요청하며, 로그인에 성공하면 ID 토큰을 함께 발급받습니다. |
| `.custom(String)` | 위에 정의되지 않은 scope를 문자열로 직접 지정합니다. |

### 8.2 ID 토큰 획득

로그인에 성공하면 `LoginResult`의 `idToken`으로 ID 토큰을 얻을 수 있습니다.

예제 코드

```swift
NidOAuth.shared.requestLogin(scopes: [.openid, .profile]) { result in
  switch result {
  case .success(let loginResult):
    let accessToken = loginResult.accessToken.tokenString
    let idToken = loginResult.idToken?.rawValue
  case .failure(let error):
    print("Error: ", error.localizedDescription)
  }
}
```

> **참고**<br>
>
> [IDToken](/docs/login/ios/ios-api-reference.md#5--idtoken)

### 8.3 nonce 지정

ID 토큰에 담길 nonce를 직접 지정하려면 `nonce` 파라미터를 전달합니다. 지정하지 않으면 네아로 SDK가 생성하며, `scopes`에 `.openid`가 없으면 nonce는 무시됩니다.

네아로 SDK는 요청한 nonce와 ID 토큰의 nonce가 같은지 확인하며, 다르면 `invalidNonce` 에러로 로그인이 실패합니다.

### 8.4 ID 토큰 검증

네아로 SDK는 ID 토큰의 payload만 읽고 서명은 검증하지 않습니다.

> **참고**<br>
>
> ID 토큰으로 사용자를 식별하는 경우에는 애플리케이션 서버에서 ID 토큰의 서명, 발급자, 대상, 만료 시각, nonce를 반드시 검증해야 합니다.

## 9. 접근 토큰 획득

NidOAuth를 통해 클라이언트에 저장된 AccessToken을 얻을 수 있습니다.

```swift
// NidOAuth.swift
var accessToken: AccessToken? { get }
```

> **참고**<br>
>
> [AccessToken](/docs/login/ios/ios-api-reference.md#4--accesstoken)

## 10. 접근 토큰 재발급

발급받은 접근 토큰의 유효 기간은 3,600초(1시간)입니다.

네아로 SDK v6.0.0부터는 갱신 토큰을 사용하지 않습니다. 유효 기간이 만료되어 접근 토큰을 다시 발급받아야 하는 경우, 최초 로그인 요청과 동일하게 아래 메서드를 호출할 수 있지만, 이때 로그인 화면이 다시 표시됩니다.

```swift
func requestLogin(
  from viewController: UIViewController? = nil,
  scopes: Set<NidScope> = [.profile],
  nonce: String? = nil,
  callback: @escaping LoginResultCompletion
)
```

로그인 화면 노출 없이 접근 토큰 갱신 기능이 필요한 서비스라면 [7.2 인가 코드 요청](/docs/login/ios/ios.md#7-2-인가-코드-요청-선택)을 참고해주세요.

접근 토큰 유효 기간이 지났는지는 AccessToken 객체의 다음 속성으로 확인 가능합니다.

```swift
var isExpired: Bool { get }
```

위 API는 유효 기간만 확인하므로, AccessToken이 유효한지 서버를 통해 확인해보고 싶은 경우에는 다음 메서드를 통해서 확인할 수 있습니다.

```swift
func verifyAccessToken(
    _ accessToken: String,
    callback: @escaping (Result<Bool, NidError>) -> Void
)
```

예제 코드

```swift
if let accessToken = NidOAuth.shared.accessToken,
   !accessToken.isExpired {
  print("AccessToken: ", accessToken.tokenString)
} else {
  // AccessToken이 없거나 유효하지 않은 경우
  NidOAuth.shared.requestLogin { result in
    ...
  }
}
```

## 11. 로그아웃

사용자가 애플리케이션에서 로그아웃하면 애플리케이션에 저장된 토큰 정보를 삭제합니다. 다음은 클라이언트에 저장된 토큰 정보를 삭제하는 메서드입니다.

```swift
func logout()
```

> **약전계에서 로그아웃 호출 시**<br>
>
> 애플리케이션에 저장된 토큰만 삭제하므로 약전계나 네트워크 오류에 영향을 받지 않습니다.

## 12. 연동 해제

사용자가 애플리케이션과 네이버 로그인 연동을 해제하면 애플리케이션에 저장된 토큰 정보와 네이버 서버에 저장된 인증 정보를 삭제합니다. 다음은 연동 해제를 요청하는 메서드입니다.

```swift
func disconnect(callback: @escaping (Result<Void, NidError>) -> Void)
```

연동 해제 요청이 끝나면 파라미터로 넘어온 callback이 호출됩니다.

연동 해제에 성공했을 때는 콜백에 Result Type으로 Success가 전달되며, 연동 해제에 실패했을 때는 콜백에 Result Type으로 Failure와 함께 NidError가 전달됩니다. 연동 해제에 실패하면 애플리케이션에 저장된 토큰은 삭제되지 않습니다.

사용자가 PC에서 네이버의 `내정보 > 이력관리 > 연결된 서비스 관리 > 연결 계정 관리`에 접속하면, 연동이 해제된 것을 확인할 수 있습니다.

> **약전계에서 연동 해제 시**<br>
>
> `disconnect()` 메서드로 연동을 해제할 때는 클라이언트에 저장된 토큰과 서버에 저장된 토큰을 모두 삭제합니다. 이때 네트워크 오류가 발생하면 서버 호출에 실패하기 때문에 서버에 저장된 토큰을 삭제하지 못할 수 있습니다.

> **참고**<br>
>
> `requestAuthorizationCode()`로 로그인한 경우에는 네아로 SDK에 토큰이 없으므로 애플리케이션 서버에서 연동을 해제해야 합니다.

## 13. 재인증 및 재동의

### 13.1 사용자 재인증이 필요한 경우

접근 토큰이 유효하더라도 사용자로 하여금 다시한번 인증을 수행하여 계정 보안 수준을 높이고자 할 때 재인증 API를 통해서 사용자 인증을 수행할 수 있습니다.

인앱 브라우저로 재인증을 하는 경우

1. 네이버 로그인 재인증 요청
2. 현재 로그인 상태와 관계없이 네이버 로그인 절차 요구
3. ID/PW 입력
4. 인증 완료

사용자 재인증 API는 NidOAuth의 `reauthenticate()` 메서드로 제공하고 있습니다.

```swift
func reauthenticate(
  from viewController: UIViewController? = nil,
  scopes: Set<NidScope> = [.profile],
  nonce: String? = nil,
  callback: @escaping LoginResultCompletion
)
```

> **네이버앱으로 재인증을 하는 경우**<br>
>
> 네이버앱으로 재인증을 수행하는 경우, ID/PW 입력 절차가 사라집니다.
>
> 사용자로 하여금 ID/PW를 입력하게 하고 싶다면, `LoginBehavior` 를 `inAppBrowser`로 설정해주세요.
>
> [인증 방식 설정](/docs/login/ios/ios.md#6-2-인증-방식-설정)

### 13.2 사용자 재동의가 필요한 경우

사용자는 네이버 로그인 최초 연동 동의 과정에서 특정 프로필 항목에 대하여 제공하지 않음으로 선택할 수 있습니다. 제공이 거부된 프로필 항목이 서비스 이용에 반드시 필요한 항목일 경우에는 사용자로 하여금 다시한번 동의로 선택하도록 재동의를 요청하는 것이 가능합니다.

사용자 재동의 API는 NidOAuth의 `repromptPermissions()` 메서드로 제공하고 있습니다.

```swift
func repromptPermissions(
  from viewController: UIViewController? = nil,
  scopes: Set<NidScope> = [.profile],
  nonce: String? = nil,
  callback: @escaping LoginResultCompletion
)
```

## 14. 오픈 API 호출

발급된 접근 토큰(Access Token)을 사용해서 오픈 API 호출과 같이 보호된 자원에 접근하는 기능을 실행할 수 있습니다.

오픈 API 호출 전에는 발급 받은 AccessToken이 유효한지 확인해야합니다.

프로필 API 호출은 NidOAuth에서 `getUserProfile()` 메서드로 제공하고 있습니다.

```swift
func getUserProfile(
  accessToken: String,
  callback: @escaping (Result<[String : String], NidError>) -> Void
)
```

> **참고**<br>
>
> [프로필 API 필드](/docs/login/profile/profile.md)

예제 코드

```swift
func getUserProfile() {
  if let accessToken = NidOAuth.shared.accessToken,
     !accessToken.isExpired { // 접근 토큰이 유효하다면 바로 프로필 API 호출
    fetchUserProfile(accessToken: accessToken)
  } else {
    // AccessToken이 없거나 유효하지 않은 경우
    NidOAuth.shared.requestLogin { result in
      switch result {
      case .success(let loginResult):
        fetchUserProfile(accessToken: loginResult.accessToken)
      case .failure(let error):
        print("Error: ", error.localizedDescription)
      }
    }
  }
}

func fetchUserProfile(accessToken: AccessToken) {
  NidOAuth.shared.getUserProfile(accessToken: accessToken.tokenString) { result in
    switch result {
    case .success(let profileResult):
      print("User Name: ", profileResult["name"] ?? "")
    case .failure(let error):
      print("Error: ", error.localizedDescription)
    }
  }
}
```

그 외의 오픈 API 호출은 HTTP 요청 헤더에 다음과 같이 접근 토큰을 Bearer 형식으로 지정해서 가능합니다.

예제 코드

```swift
guard let accessTokenRawValue = NidOAuth.shared.accessToken?.tokenString else {
  return
}

let url = URL(string: "https://openapi.naver.com/v1/cafe/{CAFE_ID}/members")!
var urlRequest = URLRequest(url: url)
let authValue = "Bearer \(accessTokenRawValue)"
urlRequest.setValue(authValue, forHTTPHeaderField: "Authorization")
```

## 15. Universal Link 설정 (선택)

URL Scheme 대신 Universal Link로 네이버앱에서 서드파티 앱으로 돌아오도록 설정할 수 있습니다. Universal Link는 네이버앱으로 로그인하는 경우에만 사용됩니다.

1. 개발자센터의 `Application > 내 애플리케이션 > 앱 선택 > API 설정 > iOS(SDK v6.0.0 이상)` 환경에서 Universal Link에 주소를 추가합니다.
2. 애플리케이션에 Universal Link를 설정합니다. (Associated Domains 추가, 도메인에 apple-app-site-association 파일 배치) 자세한 내용은 Apple 개발자 문서의 [Supporting associated domains](https://developer.apple.com/documentation/xcode/supporting-associated-domains)를 참고해주세요.
3. `initialize()` 의 `universalLink` 파라미터로 개발자센터에 등록한 주소를 전달합니다.
4. Universal Link로 돌아온 URL을 `handleURL()`로 전달합니다.

예제 코드

```swift
// 초기화
NidOAuth.shared.initialize(
  appName: "{애플리케이션 이름}",
  clientId: "{클라이언트 아이디}",
  universalLink: URL(string: "https://www.sample.com/sdk/callback")
)

// SceneDelegate.swift
func scene(_ scene: UIScene, continue userActivity: NSUserActivity) {
  guard userActivity.activityType == NSUserActivityTypeBrowsingWeb,
        let url = userActivity.webpageURL else { return }

  if NidOAuth.shared.handleURL(url) { // 네이버앱에서 전달된 URL인 경우
    return
  }

  // 다른 Universal Link 처리
}

// SwiftUI
.onContinueUserActivity(NSUserActivityTypeBrowsingWeb) { activity in
  guard let url = activity.webpageURL else { return }
  _ = NidOAuth.shared.handleURL(url)
}
```

> **참고**<br>
>
> Universal Link로 앱이 열리지 않으면 URL Scheme으로 돌아옵니다. Universal Link를 사용하더라도 [5.1 URL Scheme 등록](/docs/login/ios/ios.md#5-1-url-scheme-등록)은 해야 합니다.
>
> `initialize()`에 전달한 주소가 개발자센터에 등록한 주소와 다르면 서버에서 오류가 발생합니다.

## 16. 5.x.x에서 6.0.0으로 마이그레이션

5.x.x를 사용하던 애플리케이션이 6.0.0으로 업데이트할 때 필요한 작업입니다.

| 구분 | 할 일 | 참고 |
|---|---|---|
| 필수 | 개발자센터에서 `iOS(SDK v6.0.0 이상)` 환경 선택, Bundle ID 등록 | [4. 개발자센터 설정](/docs/login/ios/ios.md#4--개발자센터-설정) |
| 필수 | Info.plist에 `nidlogin.$(PRODUCT_BUNDLE_IDENTIFIER)` URL Scheme 추가 | [5.1 URL Scheme 등록](/docs/login/ios/ios.md#5-1-url-scheme-등록) |
| 필수 | `initialize()`에서 `clientSecret`, `urlScheme` 파라미터 제거 | [6.1 NidOAuth 초기화](/docs/login/ios/ios.md#6-1-nidoauth-초기화) |
| 필수 | `refreshToken`을 사용하는 코드 제거 | [10. 접근 토큰 재발급](/docs/login/ios/ios.md#10--접근-토큰-재발급) |
| 검토 | 네아로 로그인 이후에도 접근 토큰이 계속 필요하다면 서버에서 토큰 발급 | [7.2 인가 코드 요청](/docs/login/ios/ios.md#7-2-인가-코드-요청-선택) |
| 선택 | ID 토큰 사용 | [8. OpenID Connect](/docs/login/ios/ios.md#8--openid-connect-선택) |
| 선택 | Universal Link 사용 | [15. Universal Link 설정](/docs/login/ios/ios.md#15--universal-link-설정-선택) |

초기화 코드는 다음과 같이 바꿉니다.

```swift
// 5.x.x
NidOAuth.shared.initialize(
  appName: "{애플리케이션 이름}",
  clientId: "{클라이언트 아이디}",
  clientSecret: "{클라이언트 시크릿}",
  urlScheme: "{콜백 URL Scheme}"
)

// 6.0.0
NidOAuth.shared.initialize(
  appName: "{애플리케이션 이름}",
  clientId: "{클라이언트 아이디}"
)
```

> **참고**<br>
>
> `requestLogin()`, `logout()`, `disconnect()` 등 그 밖의 API는 기존 호출을 그대로 사용할 수 있습니다.
>
> 5.x.x에서 사용하던 URL Scheme은 더 이상 로그인에 사용하지 않습니다. 애플리케이션의 다른 기능에서 사용 중이라면 삭제하지 마세요.
>
> 5.x.x에서 기기에 저장된 클라이언트 시크릿과 갱신 토큰은 6.0.0에서 처음 초기화할 때 삭제됩니다.
