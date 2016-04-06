# OAuth 2.0   Jwt 인증 기반의 IAM 서버 구현 가이드

금번 FORCS 과제에서 통합인증센터(IAM)가 처리해야할 사항은, 크게 두가지로 맥락을 잡을 수 있다.

1. 통합인증기능
2. 리소스 접근 제어

각각의 어플리케이션에 대한 Single-sign-on 이 되어야 하며, 각 어플리케이션은 통합인증센터를 통해 리소스 접근에 대한 질의를 요구하게 된다.

신상진 책임과 통화를 하며 정리를 해 본 결과 정확하게는 Single-sign-on 중에서 통합인증 기능을 원한다는 것을 알 수 있었다.

어플리케이션 A 의 로그아웃,로그인 상태에 따라 어플리케이션 B,C 가 IAM 으로부터 별도의 POST 리퀘스트를 받아 로그인,아웃 처리를 할 필요는 없으며, 각 어플리케이션은 자원의 이용시마다(DB, 리소스) 통합인증센터로부터 토큰이 유효한지 질의에 대해 응답만 해 줄 수 있으면 된다.

따라서, 전체적인 아키텍쳐는 OpenSSO 가 제공하는 Application Integrating 시나리오 중에서 User Authentication in Applications With Identity Services 를 따른다고 할 수 있다.

[OpenSSO Application Integrating 시나리오](http://www.oracle.com/technetwork/java/app-integration-142732.html)

#### User Authentication in Applications With Identity Services

![](https://github.com/TheOpenCloudEngine/beluga/blob/dev-ops/docs/images/oauth/opensso_Integrating.jpg)

리소스 접근 제어에 대해서는, FORCS 는 데이터베이스를 Nosql 인 클라우던트를 사용하고, 리소스 스토리지로는 Bluemix Object Storage(Openstack swift와 동일하다) 를 사용할 예정이다. 이 두가지는 모두 URL REST API 호출 방식와 CRUD (GET,POST,PUT,DELETE) 로 이루어져 있다.
 
이는 OpenSSO 의 Policy Agent 가 수행하는 기능 중에서 URL Policy Agent 의 개념을 이해할 필요가 있으며, URL Policy 의 유저 매핑 방식도 OpenSSO 의 ldap 유저 매핑 방식을 벗어나 , 간단한 RDBA 스키마를 구성하여 URL Policy 와 통합인증 유저를 매핑해 주어야 한다.

이 과정에서 통합인증 유저 정보와 유저 매핑 데이터는 우리가 구축할 IAM 센터에서 데이터를 저장하고 있어야 한다. (FORCS 측에서도 이렇게 원하더라.)

또한, 각 통합인증 유저는 테넌트와 유저아이디로 구분이 되어야 하며, URl Policy 에 의해 접근제어를 받는 대상자는 통합인증 유저일 수도 있지만 E-form service provider 를 사용하는 3Th party 어플리케이션이 대상자가 될 수도 있다.

먼저 OpenSSO 의 인증유저와 URL Policy 매핑 방식을 살펴보자.

![](https://github.com/TheOpenCloudEngine/beluga/blob/dev-ops/docs/images/oauth/ldap.png)

다음은 FORCS 요구조건을 수렴한 URL Policy 매핑 방식이다.

![](https://github.com/TheOpenCloudEngine/beluga/blob/dev-ops/docs/images/oauth/relation.png)

OpenSSO 의 유저 identity 구분자는 하나의 토큰으로 처리하지만, 위의 그림에서는 유저 identity 를 처리하는 토큰에 tenant, userkey, clientkey 등의 정보가 포함되어야 한다. OpenSSO 방식을 취한다면 유저의 토큰에서부터 시작하여 그 유저의 tenant, clientkey 등을 역추적해야 하지만 JWT 토큰을 사용한다면 신뢰성있는 (JWT Signature validate) 토큰이 인증센터로 도착한다면 토큰 자체에 들어있는 정보를 그대로 신뢰성 있는 자료로 사용할 수 있다.


OpenSSO 를 배제하고 제어가능하고 라이트한 요구조건을 수행할 IAM 센터와 IAM 과 통신할 인증모듈을 제작하는 데 있어서 다른 기술을 살펴볼 수 있다.

 - 통합인증 서버

기본적인 통합인증 서버의 로직은 OAuth 2.0 방식을 추천할 수 있다.
추가적으로, 사용자 및 3th party Application 의 CRUD REST API 를 제공해야 한다.

 - 리소스 접근 제어

리소스 접근 제어에 관하여서는 위의 그림을 수행하기 위해서 URL Policy 를 CRUD 할 수 있는 REST API 를 제공한다. 또한 통합인증 유저 및 3th party Application 과 Policy 간의 매핑 REST 또한 제공한다.

## OAuth 1.0a

OAuth 2.0 을 기술하기 앞서 OAuth 1.0 을 살펴보도록 한다.

### OAuth 1.0a 장점

OAuth 1.0a가 기존의 다른 인증과 구분되는 특징은 크게 두 가지이다. 첫째, API를 인증함에 있어 써드파티 어플리케이션에게 사용자의 비밀번호를 노출하지 않고 인증 할 수 있다는 점. 둘째, 인증(authentication)과 API권한 부여(authorization )를 동시에 할 수 있다는 점이다. OAuth 1.0이 만들어지는 시점에는 써드파티에게 비밀번호를 노출하지 않고 인증하는 방법으로서 이미 Open ID가 있었다. 하지만 Open ID는 API의 권한 부여기능을 기지고 있지 않았고 인증 방법도 OAuth와는 방향이 많이 달랐다.

### OAuth 1.0a 동작방식

OAuth 1.0a 가 작동하기 위해서는 기본적으로 유저(user), 컨슈머(consumer), 서비스 프로바이더(service provider)가 있어야 한다. OAuth 1.0a 인증을 3-legged OAuth 라고 부르기도 하는데 OAuth는 둘이서 하는 것이 아니라 셋이서 하는 것이라는 말이다. 간단하게는 각각 유저는 트위터 사용자, 컨슈머는 트위터 단말 어플리케이션, 서비스 프로바이더는 트위터 API 서비스 라고 생각하면 쉽다.

![](http://i2.wp.com/earlybird.kr/wp-content/uploads/2013/02/oauth2_triangle2.png?w=624)

새로운 트위터 어플리케이션을 앱스토어에서 다운 받았지만, 아직은 어플리케이션을 신뢰할 수 없는 상황이라고 하자. 사용자는 이 어플리케이션에 아이디와 비밀번호를 저장하면 이 어플리케이션이 또 다른 어떤 짓(몰래 아이디/비밀번호를 수집하는 등)을 할 지 모르기 때문에, 어플리케이션에 비밀번호를 저장하고 싶지 않다. OAuth 1.0은 이 경우 트위터 단말 어플리케이션 (consumer)에게 인증토큰(access token)만을 전달하고 단말 어플리케이션이 인증토큰으로 트위터 API(service provider)를 사용할 수 있도록 해준다.

#### 인증토큰

OAuth 1.0a 인증이 완료가 되면 컨슈머 (예를 들면 트위터 모바일 어플리케이션)은 사용자의 아이디/패스워드를 직접 저장하게 되는 것이 아니라, 인증토큰(access token)을 받게 된다. 이 인증 토큰은 OAuth 2.0에서도 같은 개념으로 사용된다. 인증토큰은 커베로스(Kerberos)의 티켓 개념과 비슷하다라고 할 수 있는데, 아래와 같은 특징을 가진다.

1. 컨슈머가 아이디/패스워드를 가지지 않고 API를 사용할 수 있음
2. 필요한 API에만 제한적으로 접근할 수 있도록 권한 제어 가능
3. 사용자가 서비스 프로바이더의 관리 페이지에서 권한 취소 가능
4. 패스워드 변경 시에도 인증 토큰은 계속 유효함.

## OAuth 2.0

### OAuth 2.0 플로우

![](https://docs.oracle.com/cd/E39820_01/doc.11121/gateway_docs/content/images/oauth/oauth_web_server_flow.png)

### OAuth 2.0 spec 구성

현재 OAuth 는 oauth-v2 와 oauth-v2-bearer 라는 2개의 표준이 가장 핵심적인 부분이며 현재 RFC에 등록되기 위한 과정을 밟고 있는 중이다. 대부분 “OAuth 2.0 지원”이라고 하는 서비스 들은 이 2가지 spec을 지원한 다는 것을 의미한다. 이 외에도 SAML, JSON 웹 토큰, MAC 토큰 등의 방식이 있지만 아직 활발히 수정 중 이기 때문에 실제 서비스에서 사용되고 있지는 않다.

### OAuth 2.0의 버전들

API 서비스를 일찍 시작한 회사들은 기존의 OAuth 1.0a 를 계속 유지하는 경우도 많이 있다. 1.0a와 2.0을 사용하는 알려진 서비스 들은 아래와 같다.

![](http://i0.wp.com/earlybird.kr/wp-content/uploads/2013/02/oauth2_provider.png?w=624)

### 다양한 인증 방식 (Grant types)

앞에서 OAuth 1.0a가 동작하기 위해서는 사용자, 컨슈머, 서비스 프로바이더가 필요하고 3-legged OAuth 라고 불리우기도 한다고 하였지만, OAuth 2.0은 2-legged 모델 등 다양한 인증 방식을 지원한다. 3-legged 모델의 장점은 최종 사용자 뿐 아니라 개발자가 누구인지도 인증하기 때문에 어떤 어플리케이션이 API를 사용하는지 통계/과금 을 위한 필수적인 정보를 얻을 수 있다는 점이다. user-agent 나 referer 같이 변경될 수 있는 값이 아닌 인증을 통해 확실하게 구분할 수 있기 때문에 개발자가 API를 비정상적으로 호출하고 있다거나 할 때 개발자와 직접 연락하는 등의 조치를 취할 수도 있다. 그럼에도 불구하고 리다이렉트와 같은 OAuth에서 필요로하는 동작이 불가능한 시나리오, 둘이서만 인증하는 시나리오 등을 지원하기 위해 OAuth 2.0은 2-legged 모델도 지원하나, 그래도 OAuth 2.0에서 가장 기본이 되는 것은 3-legged 모델이다.

Client 는 기본적으로 Confidential Client 와 Public Client 로 나뉜다.

 - Confidential 클라이언트는 웹 서버가 API를 호출하는 경우 등과 같이 client 증명서(client_secret)를 안전하게 보관할 수 있는 Client를 의미한다.
 - Public Client는 브라우저기반 어플리케이션이나 모바일 어플리케이션 같이 client 증명서를 안전하게 보관할 수 없는 Client를 의미하는데 이런 경우 redirect_uri 를 통해서 client를 인증한다.

OAuth 2.0이 지원하는 인증방식은 client 종류와 시나리오에 따라 아래 4가지가 있다. 하지만 실제로 Authorization Code Grant와 Implicit Grant를 제외하고는 일반적인 3-legged OAuth 가 아니기 때문에 open API에서는 많이 사용되지 않는다.

1. Authorization Code Grant

웹 서버에서 API를 호출하는 등의 시나리오에서 Confidential Client가 사용하는 방식이다. 서버사이드 코드가 필요한 인증 방식이며 인증 과정에서 client_secret 이 필요하다.
로그인시에 페이지 URL에 response_type=code 라고 넘긴다.

2. Implicit Grant

token과 scope에 대한 스펙 등은 다르지만 OAuth 1.0a과 가장 비슷한 인증방식이다. Public Client인 브라우저 기반의 어플리케이션(Javascript application)이나 모바일 어플리케이션에서 이 방식을 사용하면 된다. Client 증명서를 사용할 필요가 없으며 실제로 OAuth 2.0에서 가장 많이 사용되는 방식이다.
로그인시에 페이지 URL에 response_type=token 라고 넘긴다.

3. Password Credentials Grant

이 방식은 2-legged 방식의 인증이다. Client에 아이디/패스워드를 저장해 놓고 아이디/패스워드로 직접 access token을 받아오는 방식이다. Client 를 믿을 수 없을 때에는 사용하기에 위험하기 때문에 API 서비스의 공식 어플리케이션이나 믿을 수 있는 Client에 한해서만 사용하는 것을 추천한다.
로그인시에 API에 POST로 grant_type=password 라고 넘긴다.

4. Client Credentials Grant

어플리케이션 이 Confidential Client일 때 id와 secret을 가지고 인증하는 방식이다.
로그인시에 API에 POST로 grant_type=client_credentials 라고 넘긴다.

5. Extension

OAuth 2.0은 추가적인 인증방식을 적용할 수 있는 길을 열어놓았다. 이런 과도한 확장성을 메인 에디터인 Eran Hammer는 매우 싫어했다고 한다.

Password Credentials Grant와 Client Credentials Grant는 기본적으로 우리가 생각하는 OAuth 의 프로세스를 따르지 않기 때문에 반드시 인증된 client에만 사용되어야 하며 가능하면 사용하지 않는 것이 좋다.

### 다양한 토큰 지원(Access token)

OAuth 2.0은 기본적으로 Bearer 토큰, 즉 암호화하지 않은 그냥 토큰을 주고받는 것으로 인증을 한다. 기본적으로 HTTPS 를 사용하기 때문에 토큰을 안전하게 주고받는 것은 HTTPS의 암호화에 의존한다. 또한 복잡한 signature 등을 생성할 필요가 없기 때문에 curl이 API를 호출 할 때 간단하게 Header 에 아래와 같이 한 줄을 같이 보내므로서 API를 테스트해볼 수 있다.

```
Authorization: Bearer
```

또한 OAuth 2.0은 MAC 토큰과 SAML 형식의 토큰을 지원할 수 있지만 현재 MAC 토큰 스펙은 업데이트 되지 않아 기한 만료된 상태이고 SAML 토큰 형식도 아직은 활발하게 수정중이기 때문에 사용할 수 없는 상태이다. 정리하자면, OAuth 2.0은 다양한 토큰 타입을 지원한지만 실질적으로는 Bearer 토큰 타입만 지원한다.

### Refresh token

클라이언트가 같은 access token을 오래 사용하면 결국은 해킹에 노출될 위험이 높아진다. 그래서 OAuth 2.0에서는 refresh token 이라는 개념을 도입했다. 즉, 인증 토큰(access token)의 만료기간을 가능한 짧게 하고 만료가 되면 refresh token으로 access token을 새로 갱신하는 방법이다. 이 방법은 개발자들 사이에서는 논란이 있는데, 토큰의 상태를 관리해야 해서 개발이 복잡해 질 뿐만 아니라 토큰이 만료되면 다시 로그인 하도록 하는 것이 보안 면에서도 안전하다는 의견이 있기 때문이다.

### API 권한 제어 (scope)

OAuth 2.0은 써드파티 어플리케이션의 권한을 설정하기 위한 기능이다. scope의 이름이 스펙에 정의되어있지는 않으며 여러 개의 권한을 요청할 때에는 콤마등을 사용해서 로그인 시에 scope를 넘겨주게 된다.
http://example.com/oauth?….&scope=read_article,update_profile

### FORCS OAuth 2.0 구현

FORCS IAM 에 구축될 OAuth 스펙은 

## OpenSSO

### OpenSSO 통합인증 처리 플로우

![](https://github.com/TheOpenCloudEngine/beluga/blob/dev-ops/docs/images/oauth/opensso1.png)

![](https://github.com/TheOpenCloudEngine/beluga/blob/dev-ops/docs/images/oauth/opensso2.png)

### OpenSSO Policy 구성

 - Rules

 - Subjects

 - Conditions

 - Response Providers

### Rules

#### Discovery Service (with resource name)
Discovery Service (with resource name) allows administrators to create and manage policies corresponding to the LOOKUP and UPDATE actions that can be performed on the Discovery Service.

 - LOOKUP

Allow: Enables access to the resource defined in the Rule.

Deny: Denies access to the resource defined in the Rule.

 - UPDATE

Allow: Enables access to the resource defined in the Rule.

Deny: Denies access to the resource defined in the Rule.

#### Liberty Personal Profile Service (with resource name)

Liberty Personal Profile Service (with resource name) allows administrators to create and manage policies corresponding to the MODIFY and QUERY actions that can be performed on the Liberty Personal Profile Service.

 - MODIFY

Interact for Value: Invokes the Liberty Alliance Project Interaction protocol for a value on a resource.

Interact for Consent: Invokes the Liberty Alliance Project Interaction protocol for consent on a resource.

Allow: Enables access to the resource defined in the Rule.

Deny: Denies access to the resource defined in the Rule.

 - QUERY

Interact for Value: Invokes the Liberty Alliance Project Interaction protocol for a value on a resource.

Interact for Consent: Invokes the Liberty Alliance Project Interaction protocol for consent on a resource.

Allow: Enables access to the resource defined in the Rule.

Deny: Denies access to the resource defined in the Rule.


#### URL Policy Agent (with resource name)

URL Policy Agent (with resource name) allows administrators to create and manage policies for policy agents that enforce decisions on http/http(s) URLs.

 - GET

Allow: Enables access to the resource defined in the Rule.

Deny: Denies access to the resource defined in the Rule.

 - POST

Allow: Enables access to the resource defined in the Rule.

Deny: Denies access to the resource defined in the Rule.










