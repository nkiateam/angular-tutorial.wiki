components

컴포넌트는 View라고 불리는 화면의 조각을 제어한다.
예를 들면, 다음의 View들은 컴포넌트에 의해 제어된다.
- 네비게이션 링크를 가진 App root
- 영웅들의 목록
- 영웅 편집기

당신은 View를 제공하기 위해 클래스 안에 컴포넌트의 어플리케이션 로직을 정의한다. 클래스는 프로퍼티와 메소드들의 API를 통해 view와 상호작용한다.

예를 들면 다음의 HeroListComponent는 서비스로부터 얻어진 영웅들의 배열을 리턴하는 heroes 프로퍼티를 가진다. HeroListComponent는 사용자가 목록으로부터 하나의 영웅을 클릭하여 선택하면 selectedHero 프로퍼티를 세팅하는 selectHero()라는 메소드를 가진다.

Angular는 사용자가 어플리케이션을 이동할때마다 컴포넌트들을 생성하고, 갱신하고, 삭제한다. 너의 앱은 예제에서 선언된 ngOnInit()처럼 선택적인 lifecycle hooks를 통하여 각 시점에서의 생명주기 안에서 행동을 취할 수 있다.
- Angular offers lifecycle hooks that provide visibility into these key life moments and the ability to act when they occur.

A directive has the same set of lifecycle hooks, minus the hooks that are specific to component content and views. 