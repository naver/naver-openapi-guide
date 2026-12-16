# Android

해당 문서는 네이버 아이디 로그인 Android SDK(이하 네아로SDK) 최신 버전(v6.0.0)에 대한 가이드를 제공합니다.

네아로SDK는 서드파티 애플리케이션에서 네이버 로그인이 제공하는 로그인, 로그아웃, 토큰 관리 등의 기능을 쉽게 구현할 수 있게 합니다.
<div class="con">
    <div class="buttons2">
        <a class="btn_b_hi3" href="https://github.com/naver/naveridlogin-sdk-android">라이브러리 및 샘플앱 보기 &gt;</a>
        <a class="btn_b_hi3" href="https://github.com/naver/naveridlogin-sdk-android/issues">이슈 등록 &gt;</a>
        <a class="btn_b_hi3" href="https://developers.naver.com/apps/#/register?api=nvlogin">오픈 API 이용 신청 &gt;</a>
        <a class="btn_b_hi3" href="https://github.com/naver/naveridlogin-sdk-android/wiki">이전 버전 가이드 보기 &gt;</a>
    </div>
</div>

라이브러리 및 샘플앱 보기를 통해 소스코드를 확인할 수 있습니다. 문의사항이 있다면 Github Issue를 등록해주세요.

'네이버 아이디로 로그인'을 구현하기 전 오픈 API 이용 신청을 먼저 진행해주세요.

v6.0.0 미만 버전의 가이드는 이전 버전 가이드 보기를 통해 확인할 수 있습니다.

아래 네아로SDK 적용 예제는 Kotlin으로 작성되었습니다. 개발 시 참고 부탁드립니다.

> **v6.0.0 변경 사항** <br/>
> 네아로SDK v6.0.0부터 PKCE(Proof Key for Code Exchange)와 OpenID Connect를 지원하며, 클라이언트 시크릿(client secret)과 갱신 토큰(refresh token)을 사용하지 않습니다. <br/>
> v6.0.0에서 변경된 API는 다음과 같습니다.

| 구분 | API | 내용 |
|:--|:--|:--|
| 변경 | `NidOAuth.initialize()` | clientSecret 제거, redirectUri(선택) 추가|
| 변경 | `NidOAuth.requestLogin()` | 콜백이 NidOAuthCallback → NidLoginCallback, scopes · nonce 파라미터 추가 |
| 변경 | `NidOAuth.repromptPermissions()` | 콜백이 NidOAuthCallback → NidLoginCallback, scopes · nonce 파라미터 추가 |
| 변경 | `NidLoginButton.setOAuthLogin()` | 콜백이 NidOAuthCallback → NidLoginCallback, scopes · nonce 파라미터 추가 |
| 변경 | `NidOAuth.getUserProfile()` · `getUserProfileMap()` | accessToken 파라미터 추가 |
| 변경 | `NidOAuthLoginState` | 패키지 com.navercorp.nid.oauth.domain.enum → com.navercorp.nid.oauth.domain.vo 변경, NEED_REFRESH_TOKEN 제거 |
| 변경 | `NidOAuthBehavior` · `LoginBehavior` | 패키지 com.navercorp.nid.oauth.domain.enum → com.navercorp.nid.oauth.domain.vo 변경 |
| 변경 | `NidOAuthErrorCode` | CLIENT_ERROR_NO_CLIENTSECRET 제거, INVALID_STATE · INVALID_NONCE · INVALID_ID_TOKEN 추가 |
| 신규 | `NidOAuth.requestAuthorizationCode()` | 인가 코드만 요청하는 Intent 반환(네아로SDK는 토큰을 발급/저장하지 않음) |
| 신규 | `NidLoginCallback` · `LoginResult` | 로그인 결과 콜백과 결과 객체(accessToken, idToken) |
| 신규 | `NidScope` | Profile · OpenID · Custom(value) |
| 신규 | `IdToken` | ID 토큰(rawValue, claims, nonce, expiresAt, isExpired). 서명은 검증하지 않음 |
| 신규 | `AuthorizationCodeResult` | authorizationCode, codeVerifier, redirectUri, nonce |
| 신규 | `Intent.toLoginResult()` / `Intent.toAuthorizationCodeResult()` | ActivityResultLauncher 결과에서 로그인 결과 / 인가 코드 결과를 꺼내는 확장 함수 |
| 제거 | `NidOAuth.getRefreshToken()` | — |
| 제거 | `NidOAuthLogin().callRefreshAccessTokenApi()` | 접근 토큰이 만료되면 다시 로그인하도록 동작 |

이전에 사용하는 SDK 버전에 따라 수정 범위가 변경될 수 있습니다. 아래 상세 가이드 참고 부탁드립니다.

## 목차

### 1. 시작하기
- [1.1. 요구사항](#1-1--요구사항)
- [1.2. 안드로이드용 네아로SDK 구성](#1-2--안드로이드용-네아로sdk-구성)
- [1.3. 개발 환경 설정](#1-3--개발-환경-설정)
- [1.4. 개발자센터 설정](#1-4--개발자센터-설정)
  - [1.4.1. 서명 인증서 지문 등록](#1-4-1--서명-인증서-지문-등록)
  - [1.4.2. 서명 인증서 지문 확인 방법](#1-4-2--서명-인증서-지문-확인-방법)

### 2. 기본 기능
- [2.1. SDK 초기화](#2-1--sdk-초기화)
- [2.2. 로그인](#2-2--로그인)
  - [2.2.1. NidLoginButton 객체로 버튼 추가](#2-2-1--nidloginbutton-객체로-버튼-추가)
  - [2.2.2. requestLogin() 메서드를 이용한 로그인](#2-2-2--requestlogin-메서드를-이용한-로그인)
  - [2.2.3. scope 지정과 ID 토큰](#2-2-3--scope-지정과-id-토큰)
  - [2.2.4. requestAuthorizationCode() 메서드를 이용한 인가 코드 요청](#2-2-4--requestauthorizationcode-메서드를-이용한-인가-코드-요청)
- [2.3. 접근 토큰 얻기](#2-3--접근-토큰-얻기)
- [2.4. 로그아웃](#2-4--로그아웃)
- [2.5. 연동 해제](#2-5--연동-해제)
- [2.6. 프로필 API 호출](#2-6--프로필-api-호출)

### 3. 기타 설정
- [3.1. 로그 설정](#3-1--로그-설정)
- [3.2. 문구 변경](#3-2--문구-변경)
- [3.3. 앱 링크(App Link) 설정](#3-3--앱-링크app-link-설정)
  - [3.3.1. 개발자센터에 앱 링크 주소 등록](#3-3-1--개발자센터에-앱-링크-주소-등록)
  - [3.3.2. 도메인에 assetlinks.json 파일 배치](#3-3-2--도메인에-assetlinks-json-파일-배치)
  - [3.3.3. AndroidManifest.xml에 앱 링크 intent-filter 추가](#3-3-3--androidmanifest-xml에-앱-링크-intent-filter-추가)
  - [3.3.4. NidOAuth.initialize()에 앱 링크 주소 전달](#3-3-4--nidoauth-initialize에-앱-링크-주소-전달)

### 4. 네아로SDK API 상세 설명
  - [4.1. NidOAuthErrorCode](#4-1--nidoautherrorcode)
  - [4.2. NidOAuth](#4-2--nidoauth)
    - [getAccessToken()](#4-2-1--getaccesstoken)
    - [getExpiresAt()](#4-2-2--getexpiresat)
    - [getLastErrorCode()](#4-2-3--getlasterrorcode)
    - [getLastErrorDescription()](#4-2-4--getlasterrordescription)
    - [getState()](#4-2-5--getstate)
    - [getTokenType()](#4-2-6--gettokentype)
    - [getVersion()](#4-2-7--getversion)
    - [initialize(context, clientId, clientName, redirectUri, callback)](#4-2-8--initializecontext-clientid-clientname-redirecturi-callback)
    - [requestLogin(context, launcher, scopes, nonce)](#4-2-9--requestlogincontext-launcher-scopes-nonce)
    - [requestLogin(context, callback, scopes, nonce)](#4-2-10--requestlogincontext-callback-scopes-nonce)
    - [requestAuthorizationCode(context, scopes, nonce)](#4-2-11--requestauthorizationcodecontext-scopes-nonce)
    - [repromptPermissions(context, launcher, scopes, nonce)](#4-2-12--repromptpermissionscontext-launcher-scopes-nonce)
    - [repromptPermissions(context, callback, scopes, nonce)](#4-2-13--repromptpermissionscontext-callback-scopes-nonce)
    - [logout(callback)](#4-2-14--logoutcallback)
    - [disconnect(callback)](#4-2-15--disconnectcallback)
    - [getUserProfile(accessToken, callback)](#4-2-16--getuserprofileaccesstoken-callback)
    - [getUserProfileMap(accessToken, callback)](#4-2-17--getuserprofilemapaccesstoken-callback)
  - [4.3. NidLoginButton](#4-3--nidloginbutton)
  - [4.4. NidOAuthCallback](#4-4--nidoauthcallback)
  - [4.5. NidProfileCallback](#4-5--nidprofilecallback)
  - [4.6. NidOAuthInitializingCallback](#4-6--nidoauthinitializingcallback)
  - [4.7. NidLoginCallback](#4-7--nidlogincallback)
  - [4.8. NidOAuthLoginState](#4-8--nidoauthloginstate)
  - [4.9. NidScope](#4-9--nidscope)
  - [4.10. LoginResult](#4-10--loginresult)
  - [4.11. IdToken](#4-11--idtoken)
  - [4.12. AuthorizationCodeResult](#4-12--authorizationcoderesult)
  - [4.13. Intent 확장 함수](#4-13--intent-확장-함수)

## 1. 시작하기
### 1.1. 요구사항
네아로SDK를 사용하려면 다음과 같은 환경이 필요합니다.
- SDK: Android API 21 이상
- JDK: JDK 11 이상
- IDE: Android Studio

### 1.2. 안드로이드용 네아로SDK 구성
소스 코드는 다음과 같이 구성되어 있습니다.

- **Nid-OAuth**: 네아로SDK
- **Samples**: 네아로SDK를 사용하는 예제 프로젝트

### 1.3. 개발 환경 설정

gradle 스크립트에 아래와 같이 추가하시면 사용할 수 있습니다.

```groovy
# groovy
implementation 'com.navercorp.nid:oauth:6.0.0'
```

```kts
# kts
implementation("com.navercorp.nid:oauth:6.0.0")
```

네아로SDK에서 사용하는 라이브러리는 다음과 같습니다. 필요에 따라 exclude 하여 사용하시면 됩니다.

```groovy
implementation 'org.jetbrains.kotlin:kotlin-stdlib:2.2.0'
implementation 'org.jetbrains.kotlin:kotlin-parcelize-runtime:2.2.0'
implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.10.0'
implementation 'androidx.appcompat:appcompat:1.3.1'
implementation 'androidx.legacy:legacy-support-core-utils:1.0.0'
implementation 'androidx.browser:browser:1.4.0'
implementation 'androidx.constraintlayout:constraintlayout:1.1.3'
implementation 'androidx.security:security-crypto:1.1.0-alpha06'
implementation 'androidx.core:core-ktx:1.3.0'
implementation 'androidx.fragment:fragment-ktx:1.3.6'
implementation 'androidx.lifecycle:lifecycle-viewmodel-ktx:2.4.0'
implementation 'androidx.lifecycle:lifecycle-process:2.9.3'
implementation 'androidx.databinding:viewbinding:8.9.1'
implementation 'androidx.datastore:datastore-preferences:1.1.7'
implementation 'com.squareup.retrofit2:retrofit:2.9.0'
implementation 'com.squareup.retrofit2:converter-gson:2.9.0'
implementation 'com.squareup.moshi:moshi-kotlin:1.15.2'
implementation 'com.squareup.okhttp3:logging-interceptor:4.2.1'
implementation 'com.airbnb.android:lottie:3.1.0'
```

### 1.4. 개발자센터 설정

#### 1.4.1. 서명 인증서 지문 등록
v6.0.0부터는 네이버 개발자센터의 애플리케이션 정보에 Android 패키지 이름과 함께 서명 인증서의 SHA-256 지문을 등록해야 합니다. 등록하지 않은 서명 인증서로 서명한 애플리케이션은 로그인에 실패할 수 있습니다.

SHA-256 지문은 아래와 같이 `:`로 구분된 16진수 형식입니다.

```
// 예시
AA:BB:CC:...:EE:FF
```

> **주의: 빌드 환경별 등록** <br/>
> 서명 인증서는 빌드 환경마다 다를 수 있습니다. debug / release 등 서로 다른 키스토어로 서명한다면 각 환경의 SHA-256 지문을 모두 등록해야 합니다. <br/>
> Google Play 앱 서명을 사용하면 Play 스토어로 배포된 애플리케이션은 Google이 관리하는 앱 서명 키로 다시 서명됩니다. 이 경우 업로드 키가 아닌 **앱 서명 키 인증서**의 SHA-256 지문을 등록해야 합니다.

#### 1.4.2. 서명 인증서 지문 확인 방법

**keytool로 확인**

JDK에 포함된 keytool로 키스토어의 SHA-256 지문을 확인할 수 있습니다.

```
# debug 키스토어 (macOS · Linux)
keytool -list -v -alias androiddebugkey -keystore ~/.android/debug.keystore

# debug 키스토어 (Windows)
keytool -list -v -alias androiddebugkey -keystore %USERPROFILE%\.android\debug.keystore

# release 키스토어
keytool -list -v -alias {키 별칭} -keystore {키스토어 경로}
```

비밀번호 입력 요청 시 debug 키스토어는 `android`를 입력합니다.

출력 결과의 `SHA256` 값을 등록합니다.

```
Certificate fingerprints:
     SHA1: ...
     SHA256: AA:BB:CC:...:EE:FF
```

**Gradle signingReport로 확인**

프로젝트 루트에서 아래 명령을 실행하면 빌드 변형(variant)별 서명 정보를 확인할 수 있습니다.

```
./gradlew signingReport
```

**Google Play Console에서 확인**

Google Play 앱 서명을 사용하는 경우 Play Console에서 앱 서명 키 인증서의 SHA-256 지문을 확인할 수 있습니다. 확인 방법은 Play Console 고객센터의 [Play 앱 서명 사용하기](https://support.google.com/googleplay/android-developer/answer/9842756)를 참고 부탁드립니다.

## 2. 기본 기능
### 2.1. SDK 초기화
네아로SDK를 애플리케이션에 적용하려면 다음과 같은 코드를 추가해 네아로 객체를 초기화합니다.

> **참고** <br/>
> 네아로SDK v6.0.0부터 `NidOAuth.initialize()` 메서드에 클라이언트 시크릿을 전달하지 않습니다. <br/>
> 이전 버전에서 로컬 저장소에 저장된 클라이언트 시크릿 및 갱신 토큰은 v6.0.0에서 처음 초기화할 때 삭제됩니다.

```kt
// 사용 예시
NidOAuth.initialize(context, {OAUTH_CLIENT_ID}, {OAUTH_CLIENT_NAME}, callback = callback)

// 앱 링크(App Link)를 사용하는 경우
NidOAuth.initialize(context, {OAUTH_CLIENT_ID}, {OAUTH_CLIENT_NAME}, {REDIRECT_URI}, callback)
```

- OAUTH_CLIENT_ID: 애플리케이션 등록 후 발급받은 클라이언트 아이디
- OAUTH_CLIENT_NAME: 네이버 앱의 로그인 화면에 표시할 애플리케이션 이름
    - 모바일 웹의 로그인 화면을 사용할 때는 서버에 저장된 애플리케이션 이름이 표시됩니다.
- REDIRECT_URI: 개발자센터에 등록한 앱 링크(https) 주소
    - 앱 링크를 사용하지 않으면 생략합니다. 자세한 내용은 [3.3. 앱 링크(App Link) 설정](#3-3--앱-링크app-link-설정)을 참고합니다.
- callback: SDK 초기화 완료 및 실패에 대한 콜백


> **참고** <br/>
> `NidOAuth.initialize()` 메서드가 여러 번 실행돼도 기존에 저장된 접근 토큰(access token)은 삭제되지 않습니다.<br/>
> 기존에 저장된 접근 토큰을 삭제하려면 `NidOAuth.logout()` 메서드나 `NidOAuth.disconnect()` 메서드를 호출해야 합니다.

### 2.2. 로그인
로그인은 세 가지 방법으로 구현합니다.

1. `NidLoginButton` 네이버 로그인 버튼을 레이아웃에 추가하는 방법
2. `NidOAuth.requestLogin()` 메서드를 직접 실행하는 방법
3. `NidOAuth.requestAuthorizationCode()` 메서드로 인가 코드만 요청하고 토큰은 애플리케이션 서버에서 발급받는 방법

<img src = "./images/img_naverid13.png" width = 300 />

#### 2.2.1. NidLoginButton 객체로 버튼 추가
`NidLoginButton` 객체로 네이버 로그인 버튼을 추가하는 방법은 다음과 같습니다.

레이아웃 파일에 다음과 같은 구문을 추가합니다.

```xml
<!-- 사용 예시 -->
<com.navercorp.nid.oauth.view.NidLoginButton
    android:id="@+id/buttonOAuthLoginImg"
    android:layout_width="wrap_content"
    android:layout_height="50dp" />
```

로그인 창을 실행할 `ActivityResultLauncher`나 로그인 후 실행될 `NidLoginCallback` 객체를 등록하는 코드를 추가합니다.

```kt
// 사용 예시
binding.buttonOAuthLoginImg.setOAuthLogin(launcher)

// OR

binding.buttonOAuthLoginImg.setOAuthLogin(nidLoginCallback)
```

요청할 scope를 함께 지정할 수 있습니다. scope에 관한 자세한 내용은 [2.2.3. scope 지정과 ID 토큰](#2-2-3--scope-지정과-id-토큰)을 참고합니다.

```kt
// 사용 예시
binding.buttonOAuthLoginImg.setOAuthLogin(nidLoginCallback, setOf(NidScope.Profile, NidScope.OpenID))
```

> **주의** <br/>
> `NidLoginButton` 객체를 이용할 때 네이버 로그인 버튼의 디자인은 반드시 [네이버 로그인 버튼 사용 가이드](/bi/bi.md)를 따라야 합니다. <br/>


#### 2.2.2. requestLogin() 메서드를 이용한 로그인
`NidOAuth.requestLogin()` 메서드는 **로그인 혹은 접근토큰 재발급**을 위해 사용됩니다.


메서드 내부 동작은 아래와 같습니다.
1. 네이버앱이나 커스텀탭으로 로그인 창이 나타납니다.
2. 로그인에 성공하면 네아로SDK가 접근 토큰을 발급받아 저장합니다.
    - `launcher의 ActivityResultCallback` 이나 `callback.onSuccess()`을 통해 결과를 확인할 수 있습니다.

> **주의: 접근 토큰 재발급 관련** <br/>
>
> 네아로SDK는 v6.0.0부터 갱신 토큰(refresh token)을 사용하지 않습니다.<br/>
> 접근 토큰 만료시간이 지난 경우, `requestLogin()` 을 재호출해서 access token을 새로 발급받아야 합니다.<br/>
> `requestLogin()` 성공 시 매개변수로 넣은 `NidLoginCallback` 객체의 `onSuccess()` 메소드로 전달되는 `LoginResult`에서 access token을 얻을 수 있습니다. <br/>
> 갱신 토큰을 사용하고자 한다면 [2.2.4. requestAuthorizationCode() 메서드를 이용한 인가 코드 요청](#2-2-4--requestauthorizationcode-메서드를-이용한-인가-코드-요청) 참고 부탁드립니다.

`NidOAuth.requestLogin(context, launcher)`을 실행 한 경우 `launcher의 ActivityResultCallback`를 통해 결과를 확인 할 수 있습니다. resultCode가 Activity.RESULT_OK 일 경우 성공, Activity.RESULT_CANCELED일 경우 실패나 에러입니다. 성공한 경우 `result.data.toLoginResult()`로 로그인 결과를 꺼낼 수 있습니다.

`NidOAuth.requestLogin(context, callback)`을 실행한 경우 `callback`이 호출됩니다. 로그인 창에서 로그인이 완료되거나 취소될 때에도 `callback`이 호출됩니다.

다음은 `NidOAuth.requestLogin()` 메서드를 이용한 로그인을 구현한 예제입니다.

```kt
// 사용 예시

private val launcher = registerForActivityResult<Intent, ActivityResult>(ActivityResultContracts.StartActivityForResult()) { result ->
        when (result.resultCode) {
            RESULT_OK -> {
                // 네이버 로그인 인증이 성공할 때 수행할 코드 추가
                val loginResult = result.data.toLoginResult()
                binding.tvAccessToken.text = loginResult?.accessToken
            }
            RESULT_CANCELED -> {
                // 실패 or 에러 발생할 경우 수행할 코드 추가
                val errorCode = NidOAuth.getLastErrorCode().code
                val errorDescription = NidOAuth.getLastErrorDescription()
                Toast.makeText(context, "errorCode:$errorCode, errorDesc:$errorDescription", Toast.LENGTH_SHORT).show()
            }
        }
    }

NidOAuth.requestLogin(context, launcher)

// OR

val nidLoginCallback = object : NidLoginCallback {
    override fun onSuccess(result: LoginResult) {
        // 네이버 로그인 인증이 성공했을 때 수행할 코드 추가
        binding.tvAccessToken.text = result.accessToken
    }

    override fun onFailure(
        errorCode: String,
        errorDesc: String,
    ) {
        // 실패 or 에러 발생할 경우 수행할 코드 추가
        Toast.makeText(
            context,
            "errorCode:$errorCode, errorDesc:$errorDesc",
            Toast.LENGTH_SHORT,
        ).show()
    }
}

NidOAuth.requestLogin(context, nidLoginCallback)
```

> **참고** <br/>
> 네아로SDK v6.0.0부터 `NidOAuth.requestLogin(context, callback)`의 callback 타입이 `NidOAuthCallback`에서 `NidLoginCallback`으로 변경되었습니다. <br/>
> `NidLoginCallback.onSuccess()`로 로그인 결과(`LoginResult`)가 전달됩니다.

#### 2.2.3. scope 지정과 ID 토큰
`NidOAuth.requestLogin()` 메서드에 요청할 scope를 지정할 수 있습니다. scope를 지정하지 않으면 `NidScope.Profile`로 요청합니다.

| scope | 설명 |
|:--|:--|
| NidScope.Profile | 기본 scope로 프로필 조회 권한을 요청합니다. |
| NidScope.OpenID | OpenID Connect 로그인을 요청하며, 로그인에 성공하면 ID 토큰(ID Token)을 함께 발급받습니다. |
| NidScope.Custom(value) | 위에 정의되지 않은 scope를 문자열로 직접 지정합니다. |

```kt
// 사용 예시
val nidLoginCallback = object : NidLoginCallback {
    override fun onSuccess(result: LoginResult) {
        val accessToken = result.accessToken
        val idToken = result.idToken?.rawValue
    }

    override fun onFailure(
        errorCode: String,
        errorDesc: String,
    ) {
        Toast.makeText(
            context,
            "errorCode:$errorCode, errorDesc:$errorDesc",
            Toast.LENGTH_SHORT,
        ).show()
    }
}

NidOAuth.requestLogin(
    context = context,
    callback = nidLoginCallback,
    scopes = setOf(NidScope.Profile, NidScope.OpenID),
)
```

ID 토큰에 담길 nonce를 직접 지정하려면 `nonce` 파라미터를 전달합니다. 지정하지 않으면 네아로SDK가 생성하며, scope에 `NidScope.OpenID`가 없으면 `nonce`는 무시됩니다.

네아로SDK는 요청한 nonce와 ID 토큰의 nonce가 같은지 확인하며, 다르면 `INVALID_NONCE` 에러로 로그인이 실패합니다.

> **주의: ID 토큰 서명 검증** <br/>
> 네아로SDK는 ID 토큰의 payload만 읽고 **서명은 검증하지 않습니다.** <br/>
> ID 토큰으로 사용자를 식별하는 경우에는 애플리케이션이나 애플리케이션 서버에서 ID 토큰의 서명을 반드시 검증해야 합니다.

#### 2.2.4. requestAuthorizationCode() 메서드를 이용한 인가 코드 요청
`NidOAuth.requestAuthorizationCode()` 메서드를 사용하면 네아로SDK는 인가 코드(authorization code) 발급까지만 진행합니다.

네아로SDK v6.0.0부터는 갱신 토큰(refresh token)으로 접근 토큰을 갱신하는 기능을 제공하지 않습니다. 로그인할 때만 접근 토큰을 사용한다면 [2.2.2. requestLogin() 메서드를 이용한 로그인](#2-2-2--requestlogin-메서드를-이용한-로그인)을 사용합니다. 로그인 이후에도 네이버 오픈 API 호출 등으로 접근 토큰이 계속 필요한 서비스라면, `requestAuthorizationCode()`로 인가 코드를 받은 뒤 애플리케이션 서버에서 네아로 서버로 접근 토큰 발급을 요청합니다. 자세한 내용은 [네아로 로그인 개발 API 가이드](https://developers.naver.com/docs/login/devguide/devguide.md) 참고 부탁드립니다.

네아로SDK는 토큰을 발급하거나 저장하지 않기 때문에 이 방법으로 로그인한 경우에는 `NidOAuth.getAccessToken()`이 null을 반환합니다.

메서드가 반환한 Intent를 `ActivityResultLauncher`로 실행하고, resultCode가 Activity.RESULT_OK 이면 `result.data.toAuthorizationCodeResult()`로 결과를 꺼냅니다.

```kt
// 사용 예시

private val launcher = registerForActivityResult<Intent, ActivityResult>(ActivityResultContracts.StartActivityForResult()) { result ->
        when (result.resultCode) {
            RESULT_OK -> {
                val authorization = result.data.toAuthorizationCodeResult()
                // authorization 값을 애플리케이션 서버로 전달해 토큰을 발급받는 코드 추가
            }
            RESULT_CANCELED -> {
                // 실패 or 에러 발생할 경우 수행할 코드 추가
                val errorCode = NidOAuth.getLastErrorCode().code
                val errorDescription = NidOAuth.getLastErrorDescription()
                Toast.makeText(context, "errorCode:$errorCode, errorDesc:$errorDescription", Toast.LENGTH_SHORT).show()
            }
        }
    }

val intent = NidOAuth.requestAuthorizationCode(
    context = context,
    scopes = setOf(NidScope.Profile, NidScope.OpenID),
)

// SDK 초기화 전이거나 초기화 중이면 null이 반환됩니다.
intent?.let { launcher.launch(it) }
```

애플리케이션 서버는 `AuthorizationCodeResult`의 값으로 토큰 발급을 요청합니다.

| 값 | 설명 |
|:--|:--|
| authorizationCode | 발급된 인가 코드로 토큰 발급 요청 시 `code`로 전송합니다. |
| codeVerifier | 인가 요청에 사용한 PKCE code_verifier로 토큰 발급 요청 시 `code_verifier`로 전송합니다. |
| redirectUri | 인가 요청에 사용한 redirect_uri로 토큰 발급 요청 시 같은 값을 `redirect_uri`로 전송합니다. |
| nonce | scope에 `NidScope.OpenID`를 포함한 경우에만 값이 있습니다. ID 토큰의 nonce와 대조할 때 사용합니다. |

### 2.3. 접근 토큰 얻기
`NidOAuth.requestLogin()`으로 로그인에 성공했을 때는 `NidOAuth.getAccessToken()` 메서드로 접근 토큰 정보를 얻을 수 있습니다. 

```kt
// 사용 예시
NidOAuth.getAccessToken()
```

로그인에 실패했다면 `NidOAuth.getLastErrorCode()` 메서드나 `NidOAuth.getLastErrorDescription()` 메서드로 실패 이유와 에러 코드를 얻을 수 있습니다.

> **참고** <br/>
> `NidOAuth.requestAuthorizationCode()`로 인가 코드를 받은 경우에는 네아로SDK에 토큰이 저장되지 않으므로 `NidOAuth.getAccessToken()`이 null을 반환합니다.


### 2.4. 로그아웃
애플리케이션에서 로그아웃할 때는 다음과 같이 `NidOAuth.logout(callback)` 메서드를 호출합니다.

```kt
// 사용 예시
val nidOAuthCallback = object : NidOAuthCallback {
    override fun onSuccess() {
        //클라이언트에서 토큰 삭제를 성공한 상태입니다.
        binding.tvAccessToken.text = NidOAuth.getAccessToken()
    }

    override fun onFailure(
        errorCode: String,
        errorDesc: String,
    ) {
        // 클라이언트에 있는 토큰 삭제 실패한 상태입니다.
        Toast.makeText(
            context,
            "errorCode:$errorCode, errorDesc:$errorDesc",
            Toast.LENGTH_SHORT,
        ).show()
    }
}

NidOAuth.logout(nidOAuthCallback)
```

`NidOAuth.logout(callback)` 메서드가 호출되면 클라이언트에 저장된 토큰이 삭제되고 `NidOAuth.getState()` 메서드가 NidOAuthLoginState.NEED_LOGIN 값을 반환합니다.
 
> **참고: 약전계에서 로그아웃 호출 시** <br/>
> 로그아웃의 경우, 클라이언트에 저장된 토큰만 삭제하므로 약전계나 네트워크 오류에 영향을 받지 않습니다.


### 2.5. 연동 해제
네이버 아이디와 애플리케이션의 연동을 해제하는 기능은 다음과 같이 `NidOAuth.disconnect(callback)` 메서드로 구현합니다.

연동을 해제하면 클라이언트에 저장된 토큰과 서버에 저장된 토큰이 모두 삭제됩니다.

```kt
// 사용 예시

val nidOAuthCallback = object : NidOAuthCallback {
    override fun onSuccess() {
        //클라이언트 및 서버에서 토큰 삭제에 성공한 상태입니다.
        binding.tvAccessToken.text = NidOAuth.getAccessToken()
    }

    override fun onFailure(
        errorCode: String,
        errorDesc: String,
    ) {
        // 서버에서 토큰 삭제가 실패되었고, 클라이언트에 있는 토큰 역시 삭제가 되지 않은 상태입니다.
        Toast.makeText(
            context,
            "errorCode:$errorCode, errorDesc:$errorDesc",
            Toast.LENGTH_SHORT,
        ).show()
    }
}

NidOAuth.disconnect(nidOAuthCallback)
```

연동이 해제된 것은 PC에서 네이버의 내정보 > 보안설정 > 외부 사이트 연결 페이지에 접속해 외부사이트 → 네이버에서 연결 정보 삭제 여부로 확인할 수 있습니다.

> **참고: 약전계에서 연동 해제 시** <br/>
> `NidOAuth.disconnect(callback)` 메서드로 연동을 해제할 때는 클라이언트에 저장된 토큰과 서버에 저장된 토큰을 모두 삭제합니다.<br/>
> 이때 네트워크 오류가 발생하면 서버 호출에 실패하기 때문에 서버에 저장된 토큰을 삭제하지 못할 수 있습니다. 
> PC에서 네이버의 내정보 > 보안설정 > 외부 사이트 연결 페이지에 접속해 외부사이트 → 네이버에서 확인했을 때 연결 정보가 삭제되지 않은 채로 남아 있을 수 있습니다.

> **참고: disconnect() 동작 관련** <br/>
> `NidOAuth.disconnect(callback)` 메서드는 네아로SDK에 저장된 접근 토큰으로 연동을 해제합니다. <br/>
> `NidOAuth.requestAuthorizationCode()`로 인가 코드를 받은 경우에는 네아로SDK에 토큰이 없으므로 애플리케이션 서버에서 연동을 해제해야 합니다.


### 2.6. 프로필 API 호출
접근 토큰으로 프로필 정보를 가져올 때는 `NidOAuth.getUserProfile(accessToken, callback)` 혹은 `NidOAuth.getUserProfileMap(accessToken, callback)` 메서드를 사용합니다.

> **참고** <br/>
> 네아로SDK v6.0.0부터 프로필 API를 호출할 때 접근 토큰을 직접 전달합니다. <br/>
> `NidOAuth.requestLogin()`으로 로그인한 경우에는 `NidOAuth.getAccessToken()`으로 얻은 접근 토큰을 전달하면 됩니다.

```kt
// 사용예시

val accessToken = NidOAuth.getAccessToken() ?: return

NidOAuth.getUserProfile( 
    accessToken,
    object : NidProfileCallback<NidProfile> {
        override fun onSuccess(result: NidProfile) {
            Toast.makeText(
                context,
                "$result",
                Toast.LENGTH_SHORT,
            ).show()
            binding.tvApiResult.text = result.toString()
        }

        override fun onFailure(
            errorCode: String,
            errorDesc: String,
        ) {
            Toast.makeText(
                context,
                "errorCode:$errorCode, errorDesc:$errorDesc",
                Toast.LENGTH_SHORT,
            ).show()
            binding.tvApiResult.text = ""
        }
    },
)

// OR

NidOAuth.getUserProfileMap(
    accessToken,
    object : NidProfileCallback<NidProfileMap> {
        override fun onSuccess(result: NidProfileMap) {
            Toast.makeText(
                context,
                "$result",
                Toast.LENGTH_SHORT,
            ).show()
            binding.tvApiResult.text = result.toString()
        }

        override fun onFailure(
            errorCode: String,
            errorDesc: String,
        ) {
            Toast.makeText(
                context,
                "errorCode:$errorCode, errorDesc:$errorDesc",
                Toast.LENGTH_SHORT,
            ).show()
            binding.tvApiResult.text = ""
        }
    },
)
```

### 3. 기타 설정
#### 3.1. 로그 설정
Android의 logcat 로그에 네이버 로그인 로그를 확인할 수 있게 하려면 `NidOAuth` 객체에서 `setLogEnabled` 메소드를 통해 설정합니다.

네아로SDK가 출력하는 logcat 로그의 접두어는 NaverIdLogin입니다.

```kt
// 사용 예시
NidOAuth.setLogEnabled(true)
```

> **주의** <br/>
> 로그 출력이 활성화되면 토큰 등의 민감한 정보가 로그에 표시되기 때문에 배포 버전에는 로그를 남기지 않도록 false로 설정합니다.

#### 3.2. 문구 변경
다국어 지원 등으로 대화 상자에 나타나는 문구를 변경하려면 다음 예제와 같이 리소스 파일 (예: res/value/message.xml)을 덮어 쓸 수 있습니다.

```xml
<resources>
      <string name="naveroauthlogin_string_getting_token">Receiving access token..</string>
</resources>
```

설정 가능한 리소스 이름은 다음과 같습니다.

| 리소스 명 | 기본 설정 |
| :-- | :-- |
| naveroauthlogin_string_getting_token | 네이버 아이디로 로그인 중입니다. |

#### 3.3. 앱 링크(App Link) 설정
커스텀탭으로 로그인할 때 다음과 같이 설정할 경우, 앱 링크(App Link)로 로그인 결과를 받을 수 있습니다.

> **참고** <br/>
> 앱 링크는 커스텀탭으로 로그인하는 경우에만 사용됩니다.

앱 링크를 사용하려면 다음 네 가지를 설정합니다.

1. 개발자센터에 앱 링크 주소 등록
2. 도메인에 `assetlinks.json` 파일 배치
3. AndroidManifest.xml에 앱 링크 intent-filter 추가
4. `NidOAuth.initialize()`에 앱 링크 주소 전달

##### 3.3.1. 개발자센터에 앱 링크 주소 등록
로그인 결과를 받을 https 주소를 네이버 개발자센터의 애플리케이션 정보에 등록합니다.

앱 링크 주소는 다음 조건을 만족해야 합니다.
- `https` 스킴과 호스트를 포함해야 합니다.
- 쿼리(`?`)와 프래그먼트(`#`), 사용자 정보(`user@`)를 포함할 수 없습니다.

```
// 예시
https://example.com/oauth2redirect
```

##### 3.3.2. 도메인에 assetlinks.json 파일 배치
앱 링크 주소의 도메인에 `/.well-known/assetlinks.json` 파일을 배치해 애플리케이션이 도메인을 소유하고 있음을 증명합니다.

```json
[
  {
    "relation": ["delegate_permission/common.handle_all_urls"],
    "target": {
      "namespace": "android_app",
      "package_name": "{애플리케이션 패키지명}",
      "sha256_cert_fingerprints": ["{서명 인증서의 SHA-256 지문}"]
    }
  }
]
```

서명 인증서의 SHA-256 지문 확인 방법은 [1.4.2. 서명 인증서 지문 확인 방법](#1-4-2--서명-인증서-지문-확인-방법)을 참고합니다.

##### 3.3.3. AndroidManifest.xml에 앱 링크 intent-filter 추가
애플리케이션의 AndroidManifest.xml에 네아로SDK의 `NidOAuthCustomTabActivity`가 앱 링크 주소를 받을 수 있도록 intent-filter를 추가합니다.

`tools:node="merge"`를 지정해 네아로SDK에 선언된 `NidOAuthCustomTabActivity` 설정에 intent-filter만 추가합니다.

```xml
<!-- 사용 예시 -->
<manifest
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <application>
        <!-- 앱 링크로 로그인 결과 받기 -->
        <activity
            android:name="com.navercorp.nid.oauth.activity.NidOAuthCustomTabActivity"
            tools:node="merge">
            <intent-filter android:autoVerify="true">
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.DEFAULT" />
                <category android:name="android.intent.category.BROWSABLE" />
                <data
                    android:scheme="https"
                    android:host="example.com"
                    android:path="/oauth2redirect" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```

- `android:host`, `android:path`: 개발자센터에 등록한 앱 링크 주소의 호스트와 경로
- `android:autoVerify="true"`: 앱 설치 시 OS가 `assetlinks.json`으로 도메인 소유를 확인합니다.

##### 3.3.4. NidOAuth.initialize()에 앱 링크 주소 전달
`NidOAuth.initialize()`의 `redirectUri` 파라미터로 개발자센터에 등록한 앱 링크 주소를 전달합니다.

```kt
// 사용 예시
NidOAuth.initialize(
    context = context,
    clientId = {OAUTH_CLIENT_ID},
    clientName = {OAUTH_CLIENT_NAME},
    redirectUri = "https://example.com/oauth2redirect",
    callback = callback,
)
```

> **주의** <br/>
> `redirectUri`가 [3.3.1](#3-3-1--개발자센터에-앱-링크-주소-등록)의 조건을 만족하지 않으면 앱 링크를 사용하지 않습니다. 로그 설정을 활성화하면 logcat에서 `invalid redirectUri` 로그를 확인할 수 있습니다. <br/>
> 조건을 만족하더라도 개발자센터에 등록하지 않은 주소를 전달하면 서버에서 오류가 발생합니다.

앱 링크가 정상적으로 설정되었는지 검증을 위해서는 [Android 앱 링크 확인](https://developer.android.com/training/app-links/verify-android-applinks) 공식 가이드 참고 부탁드립니다. 


### 4. 네아로SDK API 상세 설명
#### 4.1. NidOAuthErrorCode
OAuth 인증 과정 중 발생할 수 있는 오류의 에러 코드를 가지고 있는 enum 타입의 클래스입니다. 

##### 4.1.1 NidOAuthErrorCode 클래스 프로퍼티

- code
- description

###### 4.1.1.1 code

**설명** <br/>
에러 코드를 반환합니다.

**구문**
```kt
val code: String
```

**반환값** <br/>
에러 코드

**코드 예** <br/>
없음

###### 4.1.1.2 description

**설명** <br/>
오류에 대한 설명을 반환합니다.

**구문**
```kt
val description: String
```

**반환값** <br/>
오류에 대한 설명

**코드 예** <br/>
없음

##### 4.1.2 NidOAuthErrorCode 구성
NidOAuthErrorCode 속 Code는 크게 두 가지로 구분됩니다.

1. 'The OAuth 2.0 Authorization Framework' 문서 의 '4.1.2.1. Error Response'에서 제시하는 오류 유형에 해당하는 에러 코드

    - `SERVER_ERROR_`로 시작하는 에러 코드는 서버에서 발생하는 오류의 에러 코드입니다.

    - `CLIENT_ERROR_`로 시작하는 에러 코드는 애플리케이션에서 발행하는 오류의 에러 코드입니다.

2. 그 외 OAuth 인증 과정에서 발생할 수 있는 추가적인 에러 코드
    - `ACTIVITY_IS_SINGLE_TASK`는 개발자 설정의 활동 보관 안 함 설정에 관련된 에러 코드입니다.

    - 네아로SDK v5.2.0 부터 WebView 가 제거되었습니다. WebView 로그인 모드로 인증을 시도할 경우 `WEB_VIEW_IS_DEPRECATED` 에러코드를 반환합니다.

    - `NO_APP_FOR_AUTHENTICATION`는 인증을 진행할 수 있는 앱(네이버앱이나 커스텀탭)이 없는 경우 발생합니다.

    - `SDK_IS_NOT_INITIALIZED`는 SDK 초기화가 되지 않은 경우 발생합니다.
    
    - `NEED_APP_UPDATE`는 인증 과정에서 네이버앱 업데이트가 필요한 경우 발생합니다.

    - `INVALID_STATE`는 인가 요청에 보낸 state와 응답의 state가 다르거나 응답에 state가 없는 경우 발생합니다.

    - `INVALID_NONCE`는 인가 요청에 보낸 nonce와 ID 토큰의 nonce가 다른 경우 발생합니다.

    - `INVALID_ID_TOKEN`은 scope에 `NidScope.OpenID`를 포함해 로그인했지만 ID 토큰을 읽을 수 없는 경우 발생합니다.

    - `SDK_EXECUTION_ERROR / ERROR_NO_CATAGORIZED`는 SDK 동작 과정에서 알 수 없는 오류가 발생한 경우에 대한 에러 코드입니다.

상세 에러 코드의 종류는 아래를 참고해주세요.

<details>
<summary>에러 코드 종류 보기</summary>

- NONE
- SERVER_ERROR_INVALID_REQUEST
- SERVER_ERROR_UNAUTHORIZED_CLIENT
- SERVER_ERROR_ACCESS_DENIED
- SERVER_ERROR_UNSUPPORTED_RESPONSE_TYPE
- SERVER_ERROR_INVALID_SCOPE
- SERVER_ERROR_SERVER_ERROR
- SERVER_ERROR_TEMPORARILY_UNAVAILABLE
- CLIENT_ERROR_PARSING_FAIL
- CLIENT_ERROR_NO_CLIENTID
- CLIENT_ERROR_NO_CLIENTNAME
- CLIENT_ERROR_NO_CALLBACKURL
- CLIENT_ERROR_CONNECTION_ERROR
- CLIENT_ERROR_CERTIFICATION_ERROR
- CLIENT_USER_CANCEL
- ACTIVITY_IS_SINGLE_TASK
- WEB_VIEW_IS_DEPRECATED
- NO_APP_FOR_AUTHENTICATION
- SDK_IS_NOT_INITIALIZED
- NEED_APP_UPDATE
- INVALID_STATE
- INVALID_NONCE
- INVALID_ID_TOKEN
- ERROR_NO_CATAGORIZED
- SDK_EXECUTION_ERROR

</details>

#### 4.2. NidOAuth
네아로SDK를 초기화하고, 사용하기 위한 매니저 클래스입니다.

> 참고<br/>
> 네아로SDK v5.11.0부터 `NaverIdLoginSDK`, `NidOAuthLogin` 클래스에서 제공하는 API를 통합해 제공합니다.
> 네아로SDK v6.0.0부터 `getRefreshToken()` 메서드가 제거되었습니다.

NidOAuth 클래스의 메서드는 다음과 같습니다.

- getAccessToken()
- getExpiresAt()
- getLastErrorCode()
- getLastErrorDescription()
- getState()
- getTokenType()
- getVersion()
- initialize(context, clientId, clientName, redirectUri, callback)
- requestLogin(context, launcher, scopes, nonce)
- requestLogin(context, callback, scopes, nonce)
- requestAuthorizationCode(context, scopes, nonce)
- repromptPermissions(context, launcher, scopes, nonce)
- repromptPermissions(context, callback, scopes, nonce)
- logout(callback)
- disconnect(callback)
- getUserProfile(accessToken, callback)
- getUserProfileMap(accessToken, callback)

##### 4.2.1. getAccessToken()

**설명** <br/>
로그인 결과로 얻은 접근 토큰(access token)을 반환합니다.

**구문**
```kt
fun getAccessToken(): String?
```

**파라미터** <br/>
없음

**반환값** <br/>
접근 토큰. `requestAuthorizationCode()`로 인가 코드를 받은 경우에는 null

**코드 예**
```kt
val at = NidOAuth.getAccessToken()
```

##### 4.2.2. getExpiresAt()

**설명** <br/>
접근 토큰(access token)의 만료 시간을 반환합니다.

**구문**
```kt
fun getExpiresAt(): Long
```

**파라미터** <br/>
없음

**반환값** <br/>
타임스탬프(단위: 초)

**코드 예**
```kt
Log.d(TAG, "DEBUG expires at : ${NidOAuth.getExpiresAt()}")
```

##### 4.2.3. getLastErrorCode()

**설명** <br/>
마지막으로 실패한 로그인의 에러 코드를 반환합니다.

**구문**
```kt
fun getLastErrorCode(): NidOAuthErrorCode
```

**파라미터** <br/>
없음

**반환값** <br/>
NidOAuthErrorCode 타입의 에러 코드. NidOAuthErrorCode 클래스에 관한 자세한 내용은 `NidOAuthErrorCode`를 참고합니다.

**코드 예**
```kt
val errorCode = NidOAuth.getLastErrorCode().code
val errorDesc = NidOAuth.getLastErrorDescription()
Toast.makeText(context, "errorCode: $errorCode, errorDesc: $errorDesc", Toast.LENGTH_SHORT).show()
```

##### 4.2.4. getLastErrorDescription()

**설명** <br/>
마지막으로 실패한 로그인의 에러 메시지를 반환합니다.

**구문**
```kt
fun getLastErrorDescription(): String?
```

**파라미터** <br/>
없음

**반환값** <br/>
에러 메시지

**코드 예**
```kt
val errorCode = NidOAuth.getLastErrorCode().code
val errorDesc = NidOAuth.getLastErrorDescription()
Toast.makeText(context, "errorCode: $errorCode, errorDesc: $errorDesc", Toast.LENGTH_SHORT).show()
```

##### 4.2.5. getState()

**설명** <br/>
네이버 로그인 인스턴스의 현재 상태를 반환합니다.

**구문**
```kt
fun getState(): NidOAuthLoginState
```

**파라미터** <br/>
없음

**반환값** <br/>
NidOAuthLoginState 타입의 종류
- NidOAuthLoginState.NEED_INIT
- NidOAuthLoginState.OAUTH_DATA_INITIALIZING
- NidOAuthLoginState.NEED_LOGIN
- NidOAuthLoginState.OK

NidOAuthLoginState 클래스에 관한 자세한 내용은 [NidOAuthLoginState](#4-8--nidoauthloginstate)를 참고합니다.

**코드 예**
```kt
if (NidOAuthLoginState.OK.equals(NidOAuth.getState())) {
    // access token 이 있는 상태로 로그인 버튼 안보여 줌
} else {
    showNaverLoginButton()
}
```

##### 4.2.6. getTokenType()

**설명** <br/>
로그인 결과로 얻은 토큰의 타입을 반환합니다.

**구문**
```kt
fun getTokenType(): String?
```

**파라미터** <br/>
없음

**반환값** <br/>
토큰의 타입

**코드 예**
```kt
Log.d(TAG, "DEBUG token type : ${NidOAuth.getTokenType()}")
```

##### 4.2.7. getVersion()

**설명** <br/>
네아로SDK의 버전을 반환합니다.

**구문**
```kt
fun getVersion(): String
```

**파라미터** <br/>
없음

**반환값** <br/>
"6.x.x" 형식으로 된 문자열

**코드 예** <br/>
없음

##### 4.2.8. initialize(context, clientId, clientName, redirectUri, callback)

**설명** <br/>
네이버 로그인 인스턴스에 클라이언트 정보를 설정합니다.

**구문**
```kt
fun initialize(
    context: Context, 
    clientId: String, 
    clientName: String,
    redirectUri: String? = null,
    callback: NidOAuthInitializingCallback? = null,
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|context|Context|Y|내부 저장소를 초기화 할 때 사용할 Context 객체|
|clientId|String|Y|애플리케이션 등록 후 발급받은 클라이언트 아이디|
|clientName|String|Y|네이버 앱의 로그인 화면에 표시할 애플리케이션 이름(모바일 웹의 로그인 화면을 사용할 때는 서버에 저장된 애플리케이션 이름이 표시됨)|
|redirectUri|String|N|개발자센터에 등록한 앱 링크(https) 주소로 커스텀탭으로 로그인할 때만 사용됩니다. 생략하거나 형식이 맞지 않으면 앱 링크를 사용하지 않으며, 개발자센터에 등록하지 않은 주소를 전달하면 서버에서 오류가 발생합니다. 자세한 내용은 [3.3. 앱 링크(App Link) 설정](#3-3--앱-링크app-link-설정)을 참고합니다.|
|callback|NidOAuthInitializingCallback|N|초기화 완료 및 실패에 대한 callback. NidOAuthInitializingCallback에 관한 자세한 내용은 [NidOAuthInitializingCallback](#4-6--nidoauthinitializingcallback)을 참고합니다.|

**반환값** <br/>
없음

> **참고** <br/>
> 네아로SDK v6.0.0부터 `clientSecret` 파라미터가 제거되었습니다. <br/>
> `redirectUri`를 생략하고 `callback`을 전달하는 경우에는 `callback = callback`과 같이 파라미터 이름을 지정합니다.

**코드 예**
```kt
NidOAuth.initialize(context, clientId, clientName, callback = callback)
```

##### 4.2.9. requestLogin(context, launcher, scopes, nonce)

 **설명** <br/>
로그인에 성공하면 접근 토큰(access token)을 받아 옵니다. 접근 토큰이 만료되었을 때 새로 발급받는 데에도 활용이 됩니다.

로그인 결과는 `result.data.toLoginResult()`로 꺼내거나 `NidOAuth.getAccessToken()`을 호출해 활용할 수 있습니다.

**구문**
```kt
fun requestLogin(
    context: Context, 
    launcher: ActivityResultLauncher<Intent>,
    scopes: Set<NidScope> = setOf(NidScope.Profile),
    nonce: String? = null,
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|context|Context|Y|메서드를 호출한 Activity의 Context 객체|
|launcher|ActivityResultLauncher&#60;Intent&#62;|Y|OAuth 인증을 실행할 ActivityResultLauncher|
|scopes|Set&#60;NidScope&#62;|N|요청할 scope로 생략하면 `NidScope.Profile`로 동작합니다. NidScope에 관한 자세한 내용은 [NidScope](#4-9--nidscope)를 참고합니다.|
|nonce|String|N|ID 토큰에 담을 nonce. 생략하면 네아로SDK가 생성하며, scopes에 `NidScope.OpenID`가 없으면 무시됩니다.|

**반환값** <br/>
없음

> **참고** <br/>
> 접근 토큰이 유효하지 않아 API 호출이 실패했을 때(인증 실패) `requestLogin()` 메서드로 접근 토큰을 새로 받아 API를 다시 호출합니다. <br/>
>
> 단, API 인증에 실패했을 때에만 `requestLogin()` 메서드를 호출해야 합니다.
> 서버 오류 등으로 실패했을 때에 `requestLogin()` 메서드를 호출하면 재시도를 무한으로 반복할 수 있습니다. <br/>
>
> 재시도 횟수를 제한하는 로직을 추가하면 서비스를 더 안정적으로 제공할 수 있습니다.

**코드 예**
```kt
// 접근 토큰을 가져오는 경우
// OR 접근 토큰을 새로 발급받는 경우
NidOAuth.requestLogin(context, launcher)

// ID 토큰을 함께 발급받는 경우
NidOAuth.requestLogin(context, launcher, setOf(NidScope.Profile, NidScope.OpenID))
```

##### 4.2.10. requestLogin(context, callback, scopes, nonce)

 **설명** <br/>
로그인에 성공하면 접근 토큰(access token)을 받아 옵니다. 접근 토큰이 만료되었을 때 새로 발급받는 데에도 활용이 됩니다.

로그인 결과는 `NidLoginCallback.onSuccess()`로 전달되는 `LoginResult`나 `NidOAuth.getAccessToken()`을 호출해 활용할 수 있습니다.

**구문**
```kt
fun requestLogin(
    context: Context, 
    callback: NidLoginCallback,
    scopes: Set<NidScope> = setOf(NidScope.Profile),
    nonce: String? = null,
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|context|Context|Y|메서드를 호출한 Activity의 Context 객체|
|callback|NidLoginCallback|Y|메서드가 끝나고 실행될 callback. NidLoginCallback에 관한 자세한 내용은 [NidLoginCallback](#4-7--nidlogincallback)을 참고합니다.|
|scopes|Set&#60;NidScope&#62;|N|요청할 scope로 생략하면 `NidScope.Profile`로 동작합니다. NidScope에 관한 자세한 내용은 [NidScope](#4-9--nidscope)를 참고합니다.|
|nonce|String|N|ID 토큰에 담을 nonce. 생략하면 네아로SDK가 생성하며, scopes에 `NidScope.OpenID`가 없으면 무시됩니다.|

**반환값** <br/>
없음

> **참고** <br/>
> 접근 토큰이 유효하지 않아 API 호출이 실패했을 때(인증 실패) `requestLogin()` 메서드로 접근 토큰을 새로 받아 API를 다시 호출합니다. <br/>
>
> 단, API 인증에 실패했을 때에만 `requestLogin()` 메서드를 호출해야 합니다.
> 서버 오류 등으로 실패했을 때에 `requestLogin()` 메서드를 호출하면 재시도를 무한으로 반복할 수 있습니다. <br/>
>
> 재시도 횟수를 제한하는 로직을 추가하면 서비스를 더 안정적으로 제공할 수 있습니다.

**코드 예**
```kt
NidOAuth.requestLogin(context, callback)
```

##### 4.2.11. requestAuthorizationCode(context, scopes, nonce)

 **설명** <br/>
인가 코드(authorization code) 요청 Intent를 반환합니다. 반환된 Intent를 `ActivityResultLauncher`로 실행하면 인가 코드를 받아오며, 결과는 `result.data.toAuthorizationCodeResult()`로 꺼냅니다.

이 메서드를 사용하면 네아로SDK는 토큰을 발급하거나 저장하지 않습니다. 로그인 이후에도 접근 토큰이 계속 필요한 서비스에서 사용하며, 받은 인가 코드로 애플리케이션 서버에서 네아로 서버로 접근 토큰 발급을 요청합니다. 자세한 내용은 [2.2.4. requestAuthorizationCode() 메서드를 이용한 인가 코드 요청](#2-2-4--requestauthorizationcode-메서드를-이용한-인가-코드-요청)을 참고합니다.

**구문**
```kt
fun requestAuthorizationCode(
    context: Context,
    scopes: Set<NidScope> = setOf(NidScope.Profile),
    nonce: String? = null,
): Intent?
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|context|Context|Y|메서드를 호출한 Activity의 Context 객체|
|scopes|Set&#60;NidScope&#62;|N|요청할 scope로 생략하면 `NidScope.Profile`로 동작합니다. NidScope에 관한 자세한 내용은 [NidScope](#4-9--nidscope)를 참고합니다.|
|nonce|String|N|ID 토큰에 담을 nonce. 생략하면 네아로SDK가 생성하며, scopes에 `NidScope.OpenID`가 없으면 무시됩니다.|

**반환값** <br/>
인가 코드 요청 Intent. SDK 초기화 전이거나 초기화 중이면 null

**코드 예**
```kt
val intent = NidOAuth.requestAuthorizationCode(context, setOf(NidScope.Profile, NidScope.OpenID))
intent?.let { launcher.launch(it) }
```

##### 4.2.12. repromptPermissions(context, launcher, scopes, nonce)

 **설명** <br/>
재동의를 요청하고, 로그인에 성공하면 접근 토큰(access token)을 받아 옵니다.

로그인 결과는 `result.data.toLoginResult()`로 꺼내거나 `NidOAuth.getAccessToken()`을 호출해 활용할 수 있습니다.

**구문**
```kt
fun repromptPermissions(
    context: Context, 
    launcher: ActivityResultLauncher<Intent>,
    scopes: Set<NidScope> = setOf(NidScope.Profile),
    nonce: String? = null,
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|context|Context|Y|메서드를 호출한 Activity의 Context 객체|
|launcher|ActivityResultLauncher&#60;Intent&#62;|Y|OAuth 인증을 실행할 ActivityResultLauncher|
|scopes|Set&#60;NidScope&#62;|N|요청할 scope로 생략하면 `NidScope.Profile`로 동작합니다. NidScope에 관한 자세한 내용은 [NidScope](#4-9--nidscope)를 참고합니다.|
|nonce|String|N|ID 토큰에 담을 nonce. 생략하면 네아로SDK가 생성하며, scopes에 `NidScope.OpenID`가 없으면 무시됩니다.|

**반환값** <br/>
없음

**코드 예**
```kt
NidOAuth.repromptPermissions(context, launcher)
```

##### 4.2.13. repromptPermissions(context, callback, scopes, nonce)

 **설명** <br/>
재동의를 요청하고, 로그인에 성공하면 접근 토큰(access token)을 받아 옵니다.

로그인 결과는 `NidLoginCallback.onSuccess()`로 전달되는 `LoginResult`나 `NidOAuth.getAccessToken()`을 호출해 활용할 수 있습니다.

**구문**
```kt
fun repromptPermissions(
    context: Context, 
    callback: NidLoginCallback,
    scopes: Set<NidScope> = setOf(NidScope.Profile),
    nonce: String? = null,
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|context|Context|Y|메서드를 호출한 Activity의 Context 객체|
|callback|NidLoginCallback|Y|메서드가 끝나고 실행될 callback. NidLoginCallback에 관한 자세한 내용은 [NidLoginCallback](#4-7--nidlogincallback)을 참고합니다.|
|scopes|Set&#60;NidScope&#62;|N|요청할 scope로 생략하면 `NidScope.Profile`로 동작합니다. NidScope에 관한 자세한 내용은 [NidScope](#4-9--nidscope)를 참고합니다.|
|nonce|String|N|ID 토큰에 담을 nonce. 생략하면 네아로SDK가 생성하며, scopes에 `NidScope.OpenID`가 없으면 무시됩니다.|

**반환값** <br/>
없음

**코드 예**
```kt
NidOAuth.repromptPermissions(context, callback)
```

##### 4.2.14. logout(callback)

**설명** <br/>
클라이언트에 저장된 접근 토큰(access token)을 삭제합니다.

**구문**
```kt
fun logout(callback: NidOAuthCallback)
```

**파라미터** <br/>

| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|callback|NidOAuthCallback|Y|메서드가 끝나고 실행될 callback. NidOAuthCallback에 관한 자세한 내용은 [NidOAuthCallback](#4-4--nidoauthcallback)을 참고합니다.|

**반환값** <br/>
없음

**코드 예**
```kt
binding.logout.setOnClickListener {
    NidOAuth.logout(nidOAuthCallback)
}
```

##### 4.2.15. disconnect(callback)

**설명** <br/>
클라이언트와 서버에 저장된 접근 토큰(access token)을 삭제해 애플리케이션과 네이버 아이디의 연동을 해제합니다.

**구문**
```kt
fun disconnect(callback: NidOAuthCallback)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|callback|NidOAuthCallback|Y|메서드가 끝나고 실행될 callback. NidOAuthCallback에 관한 자세한 내용은 [NidOAuthCallback](#4-4--nidoauthcallback)을 참고합니다.|

**반환값** <br/>
없음

**코드 예**
```kt
NidOAuth.disconnect(nidOAuthCallback)
```

##### 4.2.16. getUserProfile(accessToken, callback)

**설명** <br/>
회원 프로필 조회 API를 호출합니다. 성공하면 `NidProfileCallback.onSuccess()`가 실행됩니다.

**구문**
```kt
fun getUserProfile(
    accessToken: String,
    callback: NidProfileCallback<NidProfile>,
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|accessToken|String|Y|프로필 조회에 사용할 접근 토큰. `requestLogin()`으로 로그인한 경우 `NidOAuth.getAccessToken()`으로 얻은 값을 전달합니다.|
|callback|NidProfileCallback<NidProfile>|Y|메서드가 끝나고 실행될 callback. NidProfileCallback에 관한 자세한 내용은 [NidProfileCallback](#4-5--nidprofilecallback)을 참고합니다.|

**반환값** <br/>
없음

**코드 예**
```kt
val nidProfileCallback = object : NidProfileCallback<NidProfile> {
    override fun onSuccess(result: NidProfile) {
        Toast
            .makeText(
                context,
                "$result",
                Toast.LENGTH_SHORT,
            ).show()
        binding.tvApiResult.text = result.toString()
    }

    override fun onFailure(
        errorCode: String,
        errorDesc: String,
    ) {
        Toast
            .makeText(
                context,
                "errorCode:$errorCode, errorDesc:$errorDesc",
                Toast.LENGTH_SHORT,
            ).show()
        binding.tvApiResult.text = ""
    }
}

NidOAuth.getUserProfile(accessToken, nidProfileCallback)
```

##### 4.2.17. getUserProfileMap(accessToken, callback)

**설명** <br/>
회원 프로필 조회 API를 호출합니다. API 명세에 정의된 값 외의 다른 값도 함께 map 형태로 받을 수 있습니다. 성공하면 `NidProfileCallback.onSuccess()`가 실행됩니다.

**구문**
```kt
fun getUserProfileMap(
    accessToken: String,
    callback: NidProfileCallback<NidProfileMap>,
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|accessToken|String|Y|프로필 조회에 사용할 접근 토큰. `requestLogin()`으로 로그인한 경우 `NidOAuth.getAccessToken()`으로 얻은 값을 전달합니다.|
|callback|NidProfileCallback<NidProfileMap>|Y|메서드가 끝나고 실행될 callback. NidProfileCallback에 관한 자세한 내용은 [NidProfileCallback](#4-5--nidprofilecallback)을 참고합니다.|

**반환값** <br/>
없음

**코드 예**
```kt
val nidProfileCallback = object : NidProfileCallback<NidProfileMap> {
    override fun onSuccess(result: NidProfileMap) {
        Toast.makeText(
            context,
            "$result",
            Toast.LENGTH_SHORT,
        ).show()
        binding.tvApiResult.text = result.toString()
    }

    override fun onFailure(
        errorCode: String,
        errorDesc: String,
    ) {
        Toast.makeText(
            context,
            "errorCode:$errorCode, errorDesc:$errorDesc",
            Toast.LENGTH_SHORT,
        ).show()
        binding.tvApiResult.text = ""
    }
}

NidOAuth.getUserProfileMap(accessToken, nidProfileCallback)
```

#### 4.3. NidLoginButton
네이버 로그인 버튼 클래스. NidLoginButton 클래스의 메서드는 다음과 같습니다

- setOAuthLogin(launcher, scopes, nonce)
- setOAuthLogin(oauthLoginCallback, scopes, nonce)

##### 4.3.1. setOAuthLogin(launcher, scopes, nonce)

**설명** <br/>
네이버 로그인 버튼을 클릭해 로그인하는 경우 OAuth 인증을 실행할 ActivityResultLauncher와 요청할 scope를 지정합니다.

**구문**
```kt
fun setOAuthLogin(
    launcher: ActivityResultLauncher<Intent>,
    scopes: Set<NidScope> = setOf(NidScope.Profile),
    nonce: String? = null,
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|launcher|ActivityResultLauncher&#60;Intent&#62;|Y|OAuth 인증을 실행할 ActivityResultLauncher|
|scopes|Set&#60;NidScope&#62;|N|요청할 scope로 생략하면 `NidScope.Profile`로 동작합니다. NidScope에 관한 자세한 내용은 [NidScope](#4-9--nidscope)를 참고합니다.|
|nonce|String|N|ID 토큰에 담을 nonce. 생략하면 네아로SDK가 생성하며, scopes에 `NidScope.OpenID`가 없으면 무시됩니다.|

**반환값** <br/>
없음

**코드 예**
```kt
private val launcher = registerForActivityResult<Intent, ActivityResult>(ActivityResultContracts.StartActivityForResult()) { result ->
        when(result.resultCode) {
            RESULT_OK -> {
                // 네이버 로그인 인증이 성공했을 때 수행할 코드 추가
                val loginResult = result.data.toLoginResult()
                binding.tvAccessToken.text = loginResult?.accessToken
            }
            RESULT_CANCELED -> {
                // 실패 or 에러
                val errorCode = NidOAuth.getLastErrorCode().code
                val errorDescription = NidOAuth.getLastErrorDescription()
                Toast.makeText(context, "errorCode:$errorCode, errorDesc:$errorDescription", Toast.LENGTH_SHORT).show()
            }
        }
    }

binding.buttonOAuthLoginImg.setOAuthLogin(launcher)
```

##### 4.3.2. setOAuthLogin(oauthLoginCallback, scopes, nonce)

**설명** <br/>
네이버 로그인 버튼을 클릭해 로그인하는 경우 로그인 후 실행될 Callback과 요청할 scope를 지정합니다.

**구문**
```kt
fun setOAuthLogin(
    oauthLoginCallback: NidLoginCallback,
    scopes: Set<NidScope> = setOf(NidScope.Profile),
    nonce: String? = null,
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|oauthLoginCallback|NidLoginCallback|Y|버튼을 눌러서 로그인 요청이 완료되면 수행할 Callback. NidLoginCallback 관한 자세한 내용은 [NidLoginCallback](#4-7--nidlogincallback)를 참고합니다.|
|scopes|Set&#60;NidScope&#62;|N|요청할 scope로 생략하면 `NidScope.Profile`로 동작합니다. NidScope에 관한 자세한 내용은 [NidScope](#4-9--nidscope)를 참고합니다.|
|nonce|String|N|ID 토큰에 담을 nonce. 생략하면 네아로SDK가 생성하며, scopes에 `NidScope.OpenID`가 없으면 무시됩니다.|

**반환값** <br/>
없음

**코드 예**
```kt
val nidLoginCallback = object : NidLoginCallback {
    override fun onSuccess(result: LoginResult) {
        // 네이버 로그인 인증이 성공했을 때 수행할 코드 추가
        binding.tvAccessToken.text = result.accessToken
    }

    override fun onFailure(
        errorCode: String,
        errorDesc: String,
    ) {
        Toast.makeText(
            context,
            "errorCode:$errorCode, errorDesc:$errorDesc",
            Toast.LENGTH_SHORT,
        ).show()
    }
}

binding.buttonOAuthLoginImg.setOAuthLogin(nidLoginCallback)
```

#### 4.4. NidOAuthCallback
로그아웃, 연동 해제 요청이 종료됐음을 알려 주는 콜백 인터페이스로 NidOAuthCallback 인터페이스의 메서드는 다음과 같습니다.

- onSuccess()
- onFailure(errorCode, errorDesc)

> 참고<br/>
> 네아로SDK v6.0.0부터 로그인과 재동의 요청(`requestLogin()`, `repromptPermissions()`, `NidLoginButton.setOAuthLogin()`)에는 `NidOAuthCallback` 대신 [NidLoginCallback](#4-7--nidlogincallback)을 사용합니다.

##### 4.4.1. onSuccess()

**설명** <br/>
`NidOAuthCallback` 인터페이스를 상속하는 익명클래스를 만들어 `onSuccess()` 메서드를 구현한 뒤 생성된 인스턴스를 다음 두 개 메서드의 파라미터로 전달하면 인스턴스의 `onSuccess()` 메서드로 요청이 성공했음을 확인할 수 있습니다.

- `NidOAuth.logout()`
- `NidOAuth.disconnect()`

**구문**
```kt
fun onSuccess()
```

**파라미터** <br/>
없음

**반환값** <br/>
없음

**코드 예**
```kt
val nidOAuthCallback = object : NidOAuthCallback {
    override fun onSuccess() {
        // 로그아웃이 성공했을 때 수행할 코드 추가
    }

    override fun onFailure(
        errorCode: String,
        errorDesc: String,
    ) {
        Toast.makeText(
            context,
            "errorCode:$errorCode, errorDesc:$errorDesc",
            Toast.LENGTH_SHORT,
        ).show()
    }
}

NidOAuth.logout(nidOAuthCallback)
```

##### 4.4.2. onFailure(errorCode, errorDesc)

**설명** <br/>
`NidOAuthCallback` 인터페이스를 상속하는 익명클래스를 만들어 `onFailure()` 메서드를 구현한 뒤 생성된 인스턴스를 다음 두 개 메서드의 파라미터로 전달하면 인스턴스의 `onFailure()` 메서드로 요청이 실패했음을 확인할 수 있습니다.

- `NidOAuth.logout()`
- `NidOAuth.disconnect()`

**구문**
```kt
fun onFailure(
    errorCode: String,
    errorDesc: String,
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|errorCode|String|Y|발생한 에러 code|
|errorDesc|String|Y|발생한 에러에 대한 desc|

**반환값** <br/>
없음

#### 4.5. NidProfileCallback
Profile 요청이 종료됐음을 알려 주는 콜백 인터페이스로 NidProfileCallback 인터페이스의 메서드는 다음과 같습니다.

- onSuccess(result)
- onFailure(errorCode, errorDesc)

##### 4.5.1. onSuccess(result)

**설명** <br/>
`NidProfileCallback` 인터페이스를 상속하는 익명클래스를 만들어 `onSuccess()` 메서드를 구현한 뒤 생성된 인스턴스를 다음 메서드의 파라미터로 전달하면 인스턴스의 `onSuccess()` 메서드로 요청이 성공했음을 확인할 수 있습니다.

- `NidOAuth.getUserProfile(accessToken, callback)`: result 타입은 `NidProfile`가 됨
- `NidOAuth.getUserProfileMap(accessToken, callback)`: result 타입은 `NidProfileMap`가 됨

**구문**
```kt
fun onSuccess(result: T)
```

**파라미터**
| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|result|T|Y|호출하는 함수에 따라 NidProfile or NidProfileMap이 `onSuccess()`로 전달됩니다.|

**반환값** <br/>
없음

**코드 예**
```kt
// getUserProfileMap를 호출하므로 onSuccess 반환값으로 NidProfileMap 필요
val nidProfileCallback = object : NidProfileCallback<NidProfileMap> {
    override fun onSuccess(result: NidProfileMap) {
        Toast.makeText(
            context,
            "$result",
            Toast.LENGTH_SHORT,
        ).show()
        binding.tvApiResult.text = result.toString()
    }

    override fun onFailure(
        errorCode: String,
        errorDesc: String,
    ) {
        Toast.makeText(
            context,
            "errorCode:$errorCode, errorDesc:$errorDesc",
            Toast.LENGTH_SHORT,
        ).show()
        binding.tvApiResult.text = ""
    }
}

NidOAuth.getUserProfileMap(accessToken, nidProfileCallback)
```

##### 4.5.2. onFailure()

**설명** <br/>
`NidProfileCallback` 인터페이스를 상속하는 익명클래스를 만들어 `onFailure()` 메서드를 구현한 뒤 생성된 인스턴스를 다음 메서드의 파라미터로 전달하면 인스턴스의 `onFailure()` 메서드로 요청이 실패했음을 확인할 수 있습니다.

- `NidOAuth.getUserProfile(accessToken, callback)`
- `NidOAuth.getUserProfileMap(accessToken, callback)`

**구문**
```kt
fun onFailure(
    errorCode: String,
    errorDesc: String,
)
```

**파라미터**
| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|errorCode|String|Y|발생한 에러 code|
|errorDesc|String|Y|발생한 에러에 대한 desc|

**반환값** <br/>
없음

#### 4.6. NidOAuthInitializingCallback
NidOAuth 초기화 완료(성공 혹은 실패) 후 호출되는 Callback 인터페이스로 NidOAuthInitializingCallback 인터페이스의 메서드는 다음과 같습니다.

- onSuccess()
- onFailure(e)

##### 4.6.1. onSuccess()

**설명** <br/>
`NidOAuthInitializingCallback` 인터페이스를 상속하는 익명클래스를 만들어 `onSuccess()` 메서드를 구현한 뒤 생성된 인스턴스를 `NidOAuth.initialize()`의 파라미터로 전달하면 인스턴스의 `onSuccess()` 메서드로 요청이 성공했음을 확인할 수 있습니다.

**구문**
```kt
fun onSuccess()
```

**파라미터** <br/>
없음

**반환값** <br/>
없음

**코드 예**
```kt
val nidOAuthInitializingCallback = object: NidOAuthInitializingCallback {
    override fun onSuccess() {
        // NidOAuth 초기화가 성공적으로 완료된 후 수행할 코드 추가
        Log.d(TAG, "Success to initialize SDK")
    }

    override fun onFailure(e: Exception) {
        Log.e(TAG, "Fail to initialize SDK", e)
    }

}

NidOAuth.initialize(context, clientId, clientName, callback = nidOAuthInitializingCallback)
```

##### 4.6.2. onFailure(e)

**설명** <br/>
`nidOAuthInitializingCallback` 인터페이스를 상속하는 익명클래스를 만들어 `onFailure()` 메서드를 구현한 뒤 생성된 인스턴스를 `NidOAuth.initialize()`의 파라미터로 전달하면 인스턴스의 `onFailure()` 메서드로 요청이 실패했음을 확인할 수 있습니다.

**구문**
```kt
fun onFailure(e: Exception)
```

**파라미터**
| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|e|Exception|Y|발생한 Exception|

**반환값** <br/>
없음

#### 4.7. NidLoginCallback
로그인 요청이 종료됐음을 알려 주는 콜백 인터페이스로 NidLoginCallback 인터페이스의 메서드는 다음과 같습니다.

- onSuccess(result)
- onFailure(errorCode, errorDesc)

> 참고<br/>
> 네아로SDK v6.0.0부터 추가되었습니다.

##### 4.7.1. onSuccess(result)

**설명** <br/>
`NidLoginCallback` 인터페이스를 상속하는 익명클래스를 만들어 `onSuccess()` 메서드를 구현한 뒤 생성된 인스턴스를 다음 세 개 메서드의 파라미터로 전달하면 인스턴스의 `onSuccess()` 메서드로 로그인 결과를 받을 수 있습니다.

- `NidOAuth.requestLogin()`
- `NidOAuth.repromptPermissions()`
- `NidLoginButton.setOAuthLogin()`

**구문**
```kt
fun onSuccess(result: LoginResult)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|result|LoginResult|Y|로그인 결과로 LoginResult에 관한 자세한 내용은 [LoginResult](#4-10--loginresult)를 참고합니다.|

**반환값** <br/>
없음

**코드 예**
```kt
val nidLoginCallback = object : NidLoginCallback {
    override fun onSuccess(result: LoginResult) {
        // 네이버 로그인 인증이 성공했을 때 수행할 코드 추가
        binding.tvAccessToken.text = result.accessToken
    }

    override fun onFailure(
        errorCode: String,
        errorDesc: String,
    ) {
        Toast.makeText(
            context,
            "errorCode:$errorCode, errorDesc:$errorDesc",
            Toast.LENGTH_SHORT,
        ).show()
    }
}

NidOAuth.requestLogin(context, nidLoginCallback)
```

##### 4.7.2. onFailure(errorCode, errorDesc)

**설명** <br/>
`NidLoginCallback` 인터페이스를 상속하는 익명클래스를 만들어 `onFailure()` 메서드를 구현한 뒤 생성된 인스턴스를 다음 세 개 메서드의 파라미터로 전달하면 인스턴스의 `onFailure()` 메서드로 요청이 실패했음을 확인할 수 있습니다.

- `NidOAuth.requestLogin()`
- `NidOAuth.repromptPermissions()`
- `NidLoginButton.setOAuthLogin()`

**구문**
```kt
fun onFailure(
    errorCode: String,
    errorDesc: String,
)
```

**파라미터**

| 파라미터 | 타입 | 필수 여부 | 설명 |
|:--:|:--:|:--:|:--|
|errorCode|String|Y|발생한 에러 code|
|errorDesc|String|Y|발생한 에러에 대한 desc|

**반환값** <br/>
없음

#### 4.8. NidOAuthLoginState
네이버 로그인 인스턴스의 현재 로그인 상태를 반환하는 클래스로 네이버 로그인 인스턴스의 상태의 종류는 다음과 같습니다.
- `NEED_INIT`: 초기화가 필요한 상태. 해당 상태에서는 requestLogin / repromptPermissions 요청이 불가합니다.
- `OAUTH_DATA_INITIALIZING`: NidOAuth 필수 데이터 초기화가 진행 중인 상태. 해당 상태에서는 requestLogin / repromptPermissions 요청이 불가합니다.
- `NEED_LOGIN`: 로그인이 필요한 상태. 접근 토큰(access token)이 없습니다.
- `OK`: 접근 토큰이 있는 상태. 단, 사용자가 네이버의 내정보 > 보안설정 > 외부 사이트 연결 페이지에서 연동을 해제했다면 서버에서는 상태 값이 유효하지 않을 수 있습니다.

> 참고<br/>
> 네아로SDK는 v6.0.0부터 갱신 토큰(refresh token)을 사용하지 않으므로 `NEED_REFRESH_TOKEN` 상태가 제거되었습니다.

#### 4.9. NidScope
인가 요청에 사용할 scope를 나타내는 클래스로 종류는 다음과 같습니다.

- `NidScope.Profile`: 기본 scope. 프로필 조회 권한을 요청합니다.
- `NidScope.OpenID`: OpenID Connect 로그인을 위한 scope. 로그인에 성공하면 ID 토큰을 함께 발급받습니다.
- `NidScope.Custom(value)`: 정의되지 않은 scope를 문자열로 직접 지정합니다. 공백으로 구분해 여러 개를 지정할 수 있습니다.

> 참고<br/>
> 네아로SDK v6.0.0부터 추가되었습니다.

**코드 예**
```kt
NidOAuth.requestLogin(context, callback, setOf(NidScope.Profile, NidScope.OpenID))
```

#### 4.10. LoginResult
로그인 결과를 담는 클래스로 프로퍼티는 다음과 같습니다.

| 프로퍼티 | 타입 | 설명 |
|:--:|:--:|:--|
|accessToken|String|발급된 접근 토큰|
|idToken|IdToken?|ID 토큰. scope에 `NidScope.OpenID`를 포함한 경우에만 값이 있습니다. IdToken에 관한 자세한 내용은 [IdToken](#4-11--idtoken)을 참고합니다.|

> 참고<br/>
> 네아로SDK v6.0.0부터 추가되었습니다.

#### 4.11. IdToken
OpenID Connect ID 토큰(JWT)을 담는 클래스로 프로퍼티는 다음과 같습니다.

| 프로퍼티 | 타입 | 설명 |
|:--:|:--:|:--|
|rawValue|String|ID 토큰(JWT) 원문|
|claims|Map&#60;String, Any?&#62;|ID 토큰의 payload를 디코딩한 claim|
|nonce|String?|ID 토큰에 담긴 nonce|
|expiresAt|Date?|ID 토큰의 만료 시각|
|isExpired|Boolean|ID 토큰의 만료 여부|

> **주의** <br/>
> 네아로SDK는 ID 토큰의 payload만 읽고 **서명은 검증하지 않습니다.** <br/>
> ID 토큰으로 사용자를 식별하는 경우에는 애플리케이션이나 애플리케이션 서버에서 ID 토큰의 서명을 반드시 검증해야 합니다.

> 참고<br/>
> 네아로SDK v6.0.0부터 추가되었습니다.

#### 4.12. AuthorizationCodeResult
`NidOAuth.requestAuthorizationCode()`로 받은 인가 코드 결과를 담는 클래스로 프로퍼티는 다음과 같습니다.

| 프로퍼티 | 타입 | 설명 |
|:--:|:--:|:--|
|authorizationCode|String|발급된 인가 코드. 토큰 발급 요청 시 `code`로 전송합니다.|
|codeVerifier|String|인가 요청에 사용한 PKCE code_verifier. 토큰 발급 요청 시 `code_verifier`로 전송합니다.|
|redirectUri|String|인가 요청에 사용한 redirect_uri. 토큰 발급 요청 시 같은 값을 `redirect_uri`로 전송합니다.|
|nonce|String?|scope에 `NidScope.OpenID`를 포함한 경우에만 값이 있습니다.|

> 참고<br/>
> 네아로SDK v6.0.0부터 추가되었습니다.

#### 4.13. Intent 확장 함수
`ActivityResultLauncher`로 받은 결과 Intent에서 결과를 꺼내는 확장 함수로 종류는 다음과 같습니다.

- toLoginResult()
- toAuthorizationCodeResult()

> 참고<br/>
> 네아로SDK v6.0.0부터 추가되었습니다.

##### 4.13.1. toLoginResult()

**설명** <br/>
`NidOAuth.requestLogin(context, launcher)`나 `NidOAuth.repromptPermissions(context, launcher)`로 요청한 결과 Intent에서 로그인 결과를 꺼냅니다.

**구문**
```kt
fun Intent?.toLoginResult(): LoginResult?
```

**파라미터** <br/>
없음

**반환값** <br/>
로그인 결과. 로그인에 실패했거나 결과가 없으면 null이며, 실패 원인은 `NidOAuth.getLastErrorCode()`, `NidOAuth.getLastErrorDescription()`으로 확인합니다.

**코드 예**
```kt
val loginResult = result.data.toLoginResult()
```

##### 4.13.2. toAuthorizationCodeResult()

**설명** <br/>
`NidOAuth.requestAuthorizationCode()`로 요청한 결과 Intent에서 인가 코드 결과를 꺼냅니다.

**구문**
```kt
fun Intent?.toAuthorizationCodeResult(): AuthorizationCodeResult?
```

**파라미터** <br/>
없음

**반환값** <br/>
인가 코드 결과. 인가에 실패했거나 결과가 없으면 null이며, 실패 원인은 `NidOAuth.getLastErrorCode()`, `NidOAuth.getLastErrorDescription()`으로 확인합니다.

**코드 예**
```kt
val authorization = result.data.toAuthorizationCodeResult()
```
