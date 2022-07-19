## Token 관련 고민사항

#### 💡Refresh Token, Access Token 의 구별 ?
- Refresh Token 은 Access Token 재발급을 위해서만 존재한다.
- 하지만 현재 로직으로는, Refresh Token 과 Access Token 의 구별이 없기 때문에, Refresh Token 을 Access Token 처럼 사용할 수 있다. (헤더에 넣어서 API 호출 시 등)
- 이렇게 됬을 때 생길 수 있는 문제점으로, 해커에 의해 Refresh Token 을 탈취당했다고 가정하면 유효시간이 굉장히 긴 Access Token 을 가지고 있는거나 마찬가지이기 때문에 두 개의 토큰을 구별하는 무언가가 있어야 할 것 같다.
- 당장 생각나는 방법으로는, Refresh Token 생성하는 메서드를 다른 방법으로 바꿔야 할 듯 ?
- Refresh Token 을 생성하는 메서드를 새로 만들어서 Clame 을 없애봤는데, 따로 구별되는 건 없었다. 따라서 Secret-Key 를 Access Token 과 다른 걸 쓰도록 변경해서 해결 !

#### 💡Refresh Token 을 Header 에 넣어야 하나 Body 에 넣어야 하나 (API 호출 시)
- 현재 로직으로는 헤더에 Refresh Token 을 넣게되면 토큰 관련 예외가 터졌을 때, 인터셉터에서 먼저 예외를 잡아내서 validateToken() 보내서 예외를 처리한다.
- validateToken() 에서 웬만한 토큰 관련 예외를 다 잡아주기 떄문에 이렇게 되면 Redis 를 사용하는 의의가 사라짐.
- Refresh Token 을 바디에 담는다면 인터셉터에서 `/refresh` 경로를 제외시켜줘야 해당 URL 이 인터셉터에 잡히지 않고 따로 만들어놓은 checkRefreshToken() 를 타게되면서 유효하지 않은 refreshToken 을 검증할 수 있게 된다.
- 어떤 방식이 맞는건지 ?

#### 💡 다대다 관계에서 항상 @OneToMany - @ManyToOne - @OneToMany 로 쪼개서 매핑해야 할까 ?
- Issue 와 Label 객체를 예로 들었을 떄, 서로는 다대다 관계이다.
- @ManyToMany 를 쓰는게 아닌, 연결 테이블을 만들어서 엔티티로 승격한 뒤 그곳이 연관관계의 주인이 되어서 두 개의 외래 키를 관리하도록 한다.
- 생각해보면 Issue 에서는 Label 을 빈번히 조회할 듯해서 List<IssueLabel> 필드가 필요하지만, 역방향으로 조회는 거의 일어나지 않을 것 같다고 생각했다.
- 따라서 Label 객체에서는 따로 @OneToMany 로 List<IssueLabel> 을 양방향 매핑하지 않았고, 개발 중 필요하다고 판단되면 추가하면 될 것 같다.

#### 💡 공부할만한 주제
1. Update 시 PathMapping 과 PostMaaping 중 어떤 Mapping 을 사용해야 할까?
2. NoSuchArgumentException / IlligalArgumentException / CustomException 중 어떤 Exception 을 쓸까 ?
3. 언제 @Transactional 을 사용해야 하며 readOnly = true 옵션은 꼭 필요한가 ? 사용하지 않는다면 어떻게 될까 ?
4. Validation 어노테이션 중 @Size, @Length, @Min, @Max 의 차이점은 뭘까 ?
5. @BeforEach 와 같은 clear 어노테이션이 없어도 잘 돌아가는데 이건 왜 이럴까 ?