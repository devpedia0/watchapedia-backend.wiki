# Url Mapping 가이드

* RESTful API를 기본으로 한다.
* 단어와 단어 사이는 언더스코어로 표현한다. (ex. user_info, tv_shows)
* prefix는 스프링 시큐리티 설정과 관련있음.
* prefix 규칙
    - /auth/** : 인증과 관련된 URL. 헤더에 토큰 필요없음. (ex. POST /auth/signup )
    - /admin/** : 관리자 권한이 있는 토큰이 필요한 URL (ex.  POST /admin/books )
    - /public/** : 인증 & 인가없이 사용 가능한 URL (ex. GET /public/movies?query="movie" )
    - /** : 회원인증이 필요한 URL (ex. GET /users/me/movies )