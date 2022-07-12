## Token 관련 고민사항

#### 💡Refresh Token, Access Token 의 구별 ?
- Refresh Token 은 Access Token 재발급을 위해서만 존재한다.
- 하지만 현재 로직으로는, Refresh Token 과 Access Token 의 구별이 없기 때문에, Refresh Token 을 Access Token 처럼 사용할 수 있다. (헤더에 넣어서 API 호출 시 등)
- 이렇게 됬을 때 생길 수 있는 문제점으로, 해커에 의해 Refresh Token 을 탈취당했다고 가정하면 유효시간이 굉장히 긴 Access Token 을 가지고 있는거나 마찬가지이기 때문에 두 개의 토큰을 구별하는 무언가가 있어야 할 것 같다.
- 당장 생각나는 방법으로는, Refresh Token 생성하는 메서드를 다른 방법으로 바꿔야 할 듯 ?

#### 💡Refresh Token 을 Header 에 넣어야 하나 Body 에 넣어야 하나 (API 호출 시)
- 현재 로직으로는 헤더에 Refresh Token 을 넣게되면 토큰 관련 예외가 터졌을 때, 인터셉터에서 먼저 예외를 잡아내서 validateToken() 보내서 예외를 처리한다.
- validateToken() 에서 웬만한 토큰 관련 예외를 다 잡아주기 떄문에 이렇게 되면 Redis 를 사용하는 의의가 사라짐.
- Refresh Token 을 바디에 담는다면 인터셉터에서 `/refresh` 경로를 제외시켜줘야 해당 URL 이 인터셉터에 잡히지 않고 따로 만들어놓은 checkRefreshToken() 를 타게되면서 유효하지 않은 refreshToken 을 검증할 수 있게 된다.
- 어떤 방식이 맞는건지 ?

  