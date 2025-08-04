## JWT Token
    HEADER
    > 토큰 메타 정보
    - 토큰이 어던 알고리즘이 사용 됏는지
    - JWT 토큰인지 아닌지 (타입)

    PAYLOAD
    > 실질적 데이터
    - 이름, 이메일, 역할 ...
    - 사용자 정의
    - TOKEN 속 페이로드로 정보를 알 수 있다.
    - 노출 불가한 보안 정보는 포함되면 안됨

    SIGNATURE
    > 토큰 검증
    - 헤더, 페이로드 + 서버 비밀키(SECRET KEY) 를 암호화 처리
    - 지정한 알고리즘을 가지고 암호화된 값
    - 복호화시킬 수 없는 값.

    => HEADER, PAYLOAD, SIGNATURE 를 한꺼번에 인코딩(복호화 가능) => JWT Token

    디코딩하여 HEADER, PAYLOAD 는 확인 가능




## JWT 토큰을 디코딩한 결과
<img width="600" alt="image" src="https://github.com/user-attachments/assets/9084645a-df14-4c26-b8bc-01acd1cd9e35" />
