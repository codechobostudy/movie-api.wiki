# 요구사항 
 1. 일반 회원가입과 소셜미디어(SNS)를 이용한 회원가입이 있다.
   * 일반회원가입시 인증을 거쳐야 함(이메일 인증을 ?)
   * 소셜미디어를 이용한 회원가입은 별도의 인증은 없음
 2. 회원별로 등급이 존재한다
   * 포인트를 누적합산하여 등급을 산정한다.
   * 등급 
    - Basic : 기본등급
    - Standard : 스탠다드 등급
    - VIP : VIP 등급 
    - VVIP : 최상위 등급 
 3. 회원마다 쿠폰이나 리딤코드가 있다.


# CRC 카드
 회원 | 회원
------|------
역할 | 협력객체
회원 생성 | 
회원정보 수정 |
회원탈퇴 |

 쿠폰 | 쿠폰
-------|------
역할 | 협력객체
쿠폰 생성 |
쿠폰 수정 |
회원정보를 알고 있음 | 회원
쿠폰 삭제 | 

* 추가 고려 
 * [x] 닉네임 
 * [ ] API 토큰(접근) / Spring Security 확인
 * [x] 등급 분산 고려 
 * [ ] 기존 회원의 소셜 연동 방법 
 * [x] 로그인 로그를 위한 별도의 테이블도 고려 

# 도메인
 * 회원(Member)
   - 시퀀스(seq)[PK]
   - 아이디(id)[Unique Key] / not null로 줄려면 accessToken이나 랜덤한 값을 넣거나..
   - 패스워드(pwd) / id와 동일하게 not null을 주어서 하려면 랜덤값을 넣거나 ... 
   - 닉네임(nickName) / 중복불가로 처리해야 됨(최소 4자 ~ 최고 12자?)
   - 이메일(email) / 이메일 정보
   - 회원가입일(regDate)
   - 회원 등급(level) / Domain 관계 설정(JOIN)

 * 등급(Level)
  - 회원 시퀀스(Member.seq) [FK]
  - 포인트(point) / 몇 포인트를 기준으로 해서 등급을 산정할건지 정해야 됨 
  - 등급(level) / [참조] (#요구사항)

 * 소셜(Social)
  - 회원 시퀀스(Member.seq) [FK]
  - 소셜 정보(type) / github, tiwtter, facebook ..etc
  - 유저 토큰 정보(accessToken) / 소셜 accessToken정보 

 * 로그인 히스토리(SigninLog)
  - 회원 시퀀스(Member.seq) [FK]
  - IP (ip) / PK로 모두 묶음[ip, date, device, browser)
  - 시각 (date) / datetime해서 초까지 모두 기록
  - 기기 (device)
  - 브라우저 (browser)

 * 쿠폰(Coupon)
   - 회원 시퀀스(Member.seq) [FK]
   - 쿠폰 사용여부 체크 (isUsed)
   - 쿠폰 번호(serial)