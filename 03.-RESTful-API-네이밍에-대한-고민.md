# REST 
> Representational State Transfer

하이퍼 미디어를 전송하는 방법에 대한 구조적 규칙
미디어를 구성하는 모든 자원(Resource)를 이름으로 구분하여 해당 자원의 정보를 주고 받는 방법에 대한 모든 것

<br>

## REST의 6가지 원칙과 제약
### 1. 일관된 인터페이스
> 모든 자원(resource)은 똑같은 방식으로 다룬다
- 어떤 자원이든지 HTTP 방식(GET, POST, PUT, DELETE) 같은 공통된 규칙으로 접근
- 그래야 클라이언트가 새로운 자원을 배울 필요 없이 동일한 방식으로 요청할 수 있다.

### 2. 클라이언트 - 서버 구조 (Client - Server)
> 클라이언트와 서버는 역할이 다르고 독립적이어야 한다.
- 클라이언트는 UI와 요청을, 서버는 자원과 데이터를 관리
- 서로 분리되어야 각각 독립적으로 개선·개발할 수 있음

### 3. 무상태성 (Stateless)
> 서버는 클라이언트의 상태를 기억하지 않는다.
- 작업에 대한 요청의 상태 정보를 저장/관리하지 않고 "단순 처리"할 수 있어야 함.
- 하지만 세션, 인증, 쿠키 등의 정보는 별도로 저장함. 
- 따라서 모든 요청에 필요한 정보(인증 토큰 등)을 담아서 보내주어야 한다.

### 4. 캐시 가능(Cacheable)
> 응답 데이터는 "재사용"할 수 있어야 한다.
- 서버는 응답 데이터가 캐시 가능한 지 아닌지를 명시해야 함?
- 캐시가 가능하면, 클라이언트는 이전 데이터를 재사용해서 "속도 향상", "서버 부하 감소" 

### 5. 계층화된 시스템 (Layered System)
> 중간에 여러 서버가 있어도 시스템은 문제 없이 작동해야 한다.
- 클라이언트는 중간에 프록시 서버, 게이트웨이 등을 거쳐도 결국 서버와 통신하는 것처럼 느껴야 한다.
- 각 계층은 서로의 내부 구조를 몰라도 잘 작동해야 한다.

### 6. 주문형 코드 (Code on Demand, 선택 사항)
> 서버가 클라이언트에게 코드를 보내서 실행시킬 수 있다. 
- 서버가 클라이언트에 코드를 보내면, 클라이언트는 기능을 즉석에서 추가할 수 있다.
- 꼭 필요한 건 아니고 선택적으로 가능? 
EX) 웹사이트에서 필요한 기능을 동적으로 받아와 실행하는 것 (예: JavaScript).



---

# URI
> Uniform Resource Identifier 를 이용하여 자원을 가리키고 접근할 수 있도록 함
- REST API 설계자는 자원에 접근할 수 있는 URI 를 만들어서 클라이언트에게 제공해야 한다.
- URI 에서 자원을 구분 지어 명명하고, 일관된 형식을 사용하도록 한다.


## URI 네이밍 규칙

### 1. 리소스(자원)는 명사로, 복수형으로
```
❌ /getUser, /createArticle

✅ /users, /articles
```

- RESTful URI 가 가리키는 자원은 "객체" -> 따라서 명사로 칭함
- 자원 분류
   - 문서 (Document)
   - 컬렉션 (Collection)
   - 스토어 (Store)
   - 컨트롤 (Controll)
- 자원이 어떤 범주에 속하는지에 따라  일관된 네이밍 사용


### 2. 하위 자원은 /로 표현
- 자원의 계층 관계를 URI 경로로 표현
```
EX) 유저의 댓글
GET /users/1/comments → 1번 유저의 댓글 목록
POST /users/1/comments → 1번 유저에게 댓글 생성
```

### 3. 행위는 HTTP 메서드로 구분
- 동사는 URI 에 사용하지 않고, HTTP 메서드로 처리

| 동작 | 메서드         | URI            |
|------|----------------|----------------|
| 조회 | GET            | /products      |
| 생성 | POST           | /products      |
| 수정 | PUT / PATCH    | /products/{id} |
| 삭제 | DELETE         | /products/{id} |



### 4. 카멜 케이스 ❌, 언더스코어 ❌ → 하이픈(-) 사용
- URI는 소문자 + 하이프(-) 으로 구성하는 것이 일반적
- 언더스코어(_)는 사용하지 않음.
```
/users/1/order-history   ✅
/users/1/orderHistory    ❌
/users/1/order_history   ❌
```

### 5. 자원의 필터링을 위해서는 쿼리 파라미터를 사용 
> 필터, 정렬, 검색, 제한된 수량 요청
- 신규 API 생성 대신, 쿼리 파라미터 활용

```
// 기본 URI
http://api.example.com/device-management/managed-devices

// 🔍 단 조건 필터링
// ?region=USA : region이 USA인 장치들만 필터링해서 조회
http://api.example.com/device-management/managed-devices?region=USA

// 🔍 다중 조건 필터링
// ?region=USA&brand=XYZ : region이 USA이고, brand가 XYZ인 장치만 조회
http://api.example.com/device-management/managed-devices?region=USA&brand=XYZ

// 🔍 정렬
// &sort=installation-date : 설치 일자 기준으로 정렬
http://api.example.com/device-management/managed-devices?region=USA&brand=XYZ&sort=installation-date

// 🔍 제한된 수량 요청 + 페이지네이션
GET /devices?limit=10&offset=20
// 21번째부터 10개 항목을 조회 (offset은 0부터 시작)


```


### 6. 파일 확장자 사용 ❌
- .json, .xml 등의 확장자는 URI 에 지 않고 **Accept 헤더**로 처리
```
http://api.example.com/device-management/**managed-devices.xml**
/*확장자를 사용하지 말아라*/

http://api.example.com/device-management/managed-devices
/*올바른 URI*/
```


---

## 🔐 로그인과 회원가입 REST URI 설계 고민 및 해결
### ✅ 고민

회원가입과 로그인은 모두 `POST` 요청을 사용하는데,  
- 회원가입은 `/members`와 같이 자원 생성(CRUD)의 의미가 명확하지만,  
- 로그인은 "자원 생성"이라기보다 "인증 행위"라는 점에서 URI 설계가 애매함.

예를 들어:

- 회원가입: `POST /members` → 자연스러움
- 로그인도 `POST /members/login`? → REST 원칙에 어긋나는 느낌
- `/login`은 자원이 아닌 **동사 또는 행위**에 가까움

---

### ✅ 해결 방법: 리소스 성격에 따라 `auth`와 `member`를 분리
REST의 철학에 따라 **자원(Resource)**과 **행위(Action)**를 명확히 구분하여 URI를 설계해보자.
#### 1. `members`는 사용자라는 "자원"을 CRUD 방식으로 관리

| 동작 | 메서드 | URI |
|------|--------|-----|
| 회원가입 | `POST` | `/members` |
| 내 정보 조회 | `GET` | `/members/me` |
| 회원 수정 | `PUT` | `/members/{id}` |
| 회원 삭제 | `DELETE` | `/members/{id}` |

#### 2. `auth`는 로그인/로그아웃 등 인증 관련 "행위" 처리

| 동작 | 메서드 | URI |
|------|--------|-----|
| 로그인 | `POST` | `/auth/login` |
| 로그아웃 | `POST` 또는 `DELETE` | `/auth/logout` |
| 토큰 재발급 | `POST` | `/auth/refresh` |

> 로그인은 새로운 사용자 자원을 생성하는 것이 아니라, **세션(또는 토큰)**을 생성하는 것이므로 `auth`와 같은 **인증 전용 엔드포인트**로 분리하는 것이 REST 원칙에 부합해 보인다. 

---

### ✅ 정리

- **회원가입 → `POST /members`**  
- **로그인 → `POST /auth/login`**
- 자원 중심(`members`)과 인증 중심(`auth`) API를 **역할에 따라 명확히 분리**하여 설계하면 REST스럽고 유지보수도 쉬워질 것이라 생각한다. 

---

[RESTful API 자료 참고](https://medium.com/tech-pentasecurity/restful-api-%EB%84%A4%EC%9D%B4%EB%B0%8D-7c81bdb9da63)

[나랑 같은 고민](https://sustainable-dev.tistory.com/72#google_vignette)
