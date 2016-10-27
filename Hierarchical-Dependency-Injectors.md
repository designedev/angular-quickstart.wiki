- 앵귤러는 걔층적 디펜던시 인젝션 시스템을 내장하고 있다. 실제로 이것은 어플리케이션의 컴포넌트 트리와 평행한 인젝터 트리다.

## The Injector Tree

이전 챕터[Dependency Injection](https://angular.io/docs/ts/latest/guide/dependency-injection.html) 에서 배운 인젝션은 너무 단순화되어 있었다. 실제로 그런 인젝터는 없고, 어플리케이션은 다중 인젝터를 가질 수 있다.

앵귤러 어플리케이션은 컴포넌트 트리를 구성하고 있다. 각각의 컴포넌트는 그것들의 인젝터를 갖고 있다. 즉, 컴포넌트 트리는 인젝터 트리와 평행한 구조를 갖고 있다.

![](https://angular.io/resources/images/devguide/dependency-injection/component-hierarchy.png)

위 컴포넌트 구조에서, HeroesApp은 하나의 HeroesLostComponent 를 갖고 있고, HeroesListComponent는 복수 개의 HeroesCardComponent를 갖고 있다는 것을 알 수 있다. 즉,  3개의 HeroesCardComponent가 동시에 열려 있을 때의 컴포넌트 트리의 상태를 보여준다.

각각의 컴포넌트 인스턴스는 자신의 인젝터를 갖고 있고(위에도 기술했지만), 한 레벨(계층)에 있는 인젝터는 트리에서 상위 계층에 있는 인젝터의 자식 요소가 된다.

바닥 계층에 있는 컴포넌트가 디펜던시(의존성) 요청을 하면, 앵귤러는 먼저 해당 컴포넌트의 프로바이더에 등록되어 있는 것들 중에 그것이 있는지 찾는다. 만약 없다면, 해당 인젝터의 상위 인젝터에서 찾는다. 이런 작업은 최상위 계층까지 연쇄적으로 일어나게 되며(버블링), 이렇게 해도 찾는 디펜던시가 없는 경우, 앵귤러는 에러를 던지게 된다.

**중간 컴포넌트 중 "host" 컴포넌트가 있는 경우, 위 과정은 이 컴포넌트까지만 일어나게 된다. 이거에 대해서는 다음에 이야기하자(?)**

서로 다른 계층의 인젝터들이 다른 프로바이더들로 설정될 수 있다는 것을 고려한다면, 이런 인젝터의 확산은 말이 된다. 모든 레벨의 프로바이더를 재설정할 필요는 없지만 할 수는 있다.

만약 재설정하지 않는다면, 인젝터 트리는 평평해질 것이다(flat). 모든 요청은 루트 모듈까지 버블링될 것이다.

하나 혹은 그 이상의 서로 다른 계층에 있는 프로바이더를 설정하는 기능은 재미있고 유용한 가능성을 열어준다.

예전에 작업했던 Car 예제를 보자.

- RootInjector(A)의 프로바이더에 Car, Engine, 그리고 Tires를 선언하고
- 그 자식 컴포넌트인 ParentInjector(B)의 프로바이더에는 Car, Engine 을 선언하고
- 그 자식 컴포넌트인 ChildInjector(C)에는 Car를 선언했다고 가정해 보자.

뒤에서는, 각 컴포넌트는 하나 이상의 프로바이더를 정의한 자신먄의 인젝터를 갖고 있다.

컴포넌트 C에서 Car를 만든다면, Car는 C인젝터에서, Engine은 B인젝터, 그리고 Tire는 인젝터 A에서 만들어지게 된다.


제일 위에서 봤었던 HeroesListComponent 구조에서, 만약 HeroesEditCard가 존재하고, 여기에는 최초의 Hero 상태를 저장하는 RestoreService 가 있다고 가정하자.

이 RestoreService가 만약 루트 모듈에 프로바이더로 정의되어 있다면 어떤 일이 일어날까?

단일 모듈에서의 인젝션은 싱글톤으로 이루어지기 때문에, 복수의 HeroesEditCard가 호출된 상태라면 RestoreService는 공유될 것이고, Hero를 초기 상태로 되돌리려고 할 때 어떤 Hero가 나올지 장담할 수 없게 된다.

이런 경우에 HeroesEditCard의 프로바이더로 RestoreService를 정의하게 되면, 각각의 HeroesEditCard에 대해 개별적인 RestoreService를 생성하게 되어 올바르게 동작한다.
