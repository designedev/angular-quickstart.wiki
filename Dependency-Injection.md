#DEPENDENCY INJECTION 에 대해 알아봅시다.

**Dependency Injection** 는 중요한 애플리케이션 디자인 패턴입니다. 앵귤러는 자체적인 Dependency Injection 프레임웍을 갖추고 있고, 이것 없이 앵귤러 애플리케이션을 만드는 것은 쉽지 않습니다. 매우 범용적으로 사용되고, 보통 DI라고 부릅니다.

이 챕터에서는 DI가 무엇이고 왜 우리가 이걸 써야하는지를 알아봅니다. 그리고 앵귤러 앱에서 어떤식으로 사용하는지를 배워봅니다.

- 왜 DI인가?
- 앵귤러 DI
- Injector Providers.
- DI Tokens
- 정리

[실제로 동작하는 예제](https://angular.io/resources/live-examples/dependency-injection/ts/plnkr.html)를 실행해 봅시다.

# 왜 DI인가?
아래 코드를 봅시다.

```
export class Car {
  public engine: Engine;
  public tires: Tires;
  public description = 'No DI';
  constructor() {
    this.engine = new Engine();
    this.tires = new Tires();
  }
  // Method using the engine and tires
  drive() {
    return `${this.description} car with ` +
      `${this.engine.cylinders} cylinders and ${this.tires.make} tires.`;
  }
}
```

위 코드를 보면, Car(우리의 자동차) 는 필요한 모든 것을 생성자 내부에서 생성합니다. 뭐가 문제일까요? Car 클래스는 불안정하고, 유연하지 않고, 테스트하기 힘듭니다.

우리의 자동차는 엔진과 타이어가 필요하겠죠. 그것들에게 물어보는 대신, Car 생성자는 Engine, Tires 클래스로부터 그것들의 복사본을  인스턴스화합니다.

Engine 클래스가 발전해서 파라미터를 필요로 하는 자체적인 생성자를 갖게 되었다면 어떨까요? Car 는 망가질 것이고, this.engine = new Engine(newParameter) 와 같은 코드를 추가로 넣기 전까지 계속 망가진 상태로 있을겁니다.

우리가 처음에 Car 코드를 작성할 때에는, Engine 생성자에 대해 고려하지 않았습니다. 하지만 Engine 의 명세가 변경되면, Car 클래스도 변경되어야 하기 때문에(파라미터 추가 문제처럼) Car 클래스에 대해서도 고민을 해야 합니다.

이런 것들이 Car를 불안정하게 만듭니다.

만약 Car에 다른 브랜드의 타이어를 사용한다면 어떻게 될까요? 안타깝게도, 선택의 폭은 Tires 클래스가 만드는 브랜드에만 제한되게 됩니다.

이런 것들이 Car 를 유연하지 못하게 만듭니다.

각각의 차들은 자체적인 엔진을 갖게 됩니다. 이것은 다른 자동차의 것과 공유될 수 없습니다. 이건 자동차의 엔진이기 때문에 말이 되지만, 공유할 수 있는 다른 의존성(dependency)에 대해서도 생각해 볼 수 있습니다. 예를 들면 고객센터와 연결하는 무선 연결 같은것들 말이죠.

우리의 Car는 예전에 다른 소비자들을 위해 만들어뒀던 서비스를 공유할 수 있는 유연함(융통성)이 부족합니다.


우리가 Car에 대한 테스트를 작성할 때에도, 숨겨져 있는 의존관계에 대해 생각해야 합니다. 테스트를 위한 새로운 Engine 을 만드는 게 가능한지? Engine 은 어디에 의존관계가 있는지? 그 의존관계는 또 어디에 의존되어 있는지? 새로운 Engine 이 서버와 비동기 통신을 하는지? 테스트 코드를 만드는데 이런 것들을 생각하고 싶지는 않을겁니다.

..블라블라..

우리는 자동차의 숨겨진 의존성을 통제할 수 없습니다. 의존성을 통제할 수 없다면, 클래스는 테스트하기 어려워지겠죠.

그럼 어떻게 하면 Car를 견고하고, 유연하며, 테스트 가능하게 만들 수 있을까요?

엄청 쉽습니다. 아래와 같이 Car의 생성자를 DI 버전으로 변경합니다.

```
//AS-IS
public engine: Engine;
public tires: Tires;
public description = 'No DI';

constructor() {
  this.engine = new Engine();
  this.tires = new Tires();
}

//TO-BE
public description = 'DI';

constructor(public engine: Engine, public tires: Tires) { }
```

뭐가 바뀐건지 보셨나요? 의존관계의 정의를 생성자로 옮겼습니다. Car 클래스는 더 이상 엔진이나 타이어를 만들지 않습니다. 그냥 사용할 뿐입니다.

-- 파라미터와 속성을 동시에 선언하기 위해 타입스크립트의 생성자 구문을 활용했습니다.

이제 엔진과 타이어를 생성자에 전달해서 Car 를 만들 수 있습니다.
```
let cat = new Car(new Engine(), new Tires());
```

쩔죠? 엔진과 타이어의 의존성 정의가 Car에서 빠졌습니다. 우리는 일반적인 API요건(엔진과 타이어의)을 충족하는 어떤 종류의 엔진과 타이어도 사용할 수 있습니다.

만약 누군가가 Engine 클래스를 확장한다면, 그건 Car의 문제가 아닙니다.

-- Car 의 생성자에는 문제가 있습니다. 이 클래스를 사용하는 코드에서는 아래와 같이 생성 코드를 변경해줘야만 합니다.
```
class Engine2 {
  constructor(public cylinders: number) { }
}
// Super car with 12 cylinders and Flintstone tires.
let bigCylinders = 12;
let car = new Car(new Engine2(bigCylinders), new Tires());
```
-- 중요한 건 이겁니다 : Car 클래스 자체는 바뀌지 않았다는 겁니다. 우리는 곧 이 문제를 해결할 겁니다.


Car 클래스에 대한 의존관계를 통제할 수 있기 때문에, 테스트하기도 더 쉬워졌습니다.
테스트에 원하는 기능만을 수행할 목업을 생성자에 넘겨줄 수 있습니다.
```
class MockEngine extends Engine { cylinders = 8; }
class MockTires  extends Tires  { make = 'YokoGoodStone'; }

// Test car with 8 cylinders and YokoGoodStone tires.
let car = new Car(new MockEngine(), new MockTires());
```

우리는 이제 dependency injection 이 무엇인지 배웠습니다.

이것은 클래스가 의존성 요소를 직접 생성하는 대신 외부로부터 수신하도록 하는 코딩 패턴입니다.

좋군요! 근데 가난한 사용자는 어떻게 할까요 ?
Car 를 원하는 사람은 반드시 세 요소를 만들어야만 합니다:  Car, Engine, 그리고 Tires 말이죠. Car 클래스는 사용자의 지출에 문제를 야기합니다.
우리는 이런것들을 조립하는 작업을 도와줄 무언가가 필요합니다.

다음 코드처럼 거대한 클래스를 만들 수도 있습니다.
```
import { Engine, Tires, Car } from './car';
// 좋지 않은 패턴!
export class CarFactory {
  createCar() {
    let car = new Car(this.createEngine(), this.createTires());
    car.description = 'Factory';
    return car;
  }
  createEngine() {
    return new Engine();
  }
  createTires() {
    return new Tires();
  }
}
```

생성을 위한 메소드가 3개만 있으니 나쁘지 않네요. 하지만 어플리케이션이 커짐에 따라 관리도 번거로워질 것입니다. 이 공장은 상호 의존적인 팩토리 메소드로 엮인 거미줄이 되어 갑니다.

의존관계가 어디에 들어갈지에 대한 정의 없이 단순히 나열할 수만 있다면 좋지 않을까요? 여기가 dependency injection 프레임워크가 동작하는 부분입니다. 프레임워크가 Injector(주입기? 앞으로 인젝터라고 부름) 라고 불리는걸 상상해 봅시다. 우리는 몇몇 클래스를 여기에 등록하고, 어떻게 그것들을 만드는지 알아낼 수 있습니다.

Car 가 필요할 때, 단순히 인젝터에 요청하면 땡입니다.
```
let car = injector.get(Car);
```

모두에게 윈윈입니다. Car는 Engine이나 Tire의 생성에 대해 아무것도 모릅니다. 소비자는 Car를 만드는 것에 대해 아무것도 모릅니다. 유지 보수를 위한 거대한 팩토리 클래스도 필요 없습니다. Car와 소비자 모두 원하는 것을 말하기만 하면 인젝터가 가져다 줍니다.

이것이 dependency injection framework 에 대한 모든 것입니다.

이제 우리는 dependency injection 이 무엇인지와 이것의 장점에 대해 알게 도었습니다. Angular에서 어떻게 구현되었는지 알아봅시다.

설명 끝.

#Angular Dependency Injection

앵귤러는 자체적인 DI 프레임웍이 있습니다. 이것은 독자적인 모듈로 다른 어플리케이션이나 프레임웍에서 사용할 수도 있습니다.

좋은 이야기군요. 우리가 컴포넌트를 만들때 어떻게 동작할까요? 

튜토리얼에서 사용했던 HeroesComponent를 간단히 수정한 버전으로 시작해 봅시다.(코드는 원본 페이지에서 보시면 됩니다.[요기](https://angular.io/docs/ts/latest/guide/dependency-injection.html)

HeroesComponent 는 이 요소들의 루트 컴포넌트입니다. 이것은 해당 영역 내의 모든 자식 컴포넌트를 관장합니다. 여기에서는 Hero의 목록을 보여주는HeroListComponent라는 하나의 자식 컴포넌트만 존재합니다.

HeroListComponent는 다른 파일에서 정의된 메모리 컬렉션인 HEROES 에서 hero들의 정보를 얻습니다. 이런 것은 개발 초기단계에는 충분할 수 있지만, 이상과는 거리가 멉니다. 곧 우리는 이 데이터들을 외부 서버에서 얻어오게 될 것이고, heroes의 구현을 수정하고 HEROES 목업 데이터를 사용하는 코드를 전부 수정해야 할 것입니다..


데이터를 어떻게 가져오는지를 감추는 서비스를 만들어 봅시다.

-- 서비스는 별도의 고민거리이므로,서비스 코드는 자체적인 파일에 작성하는 것을 권장합니다(?)

```
import { Injectable } from '@angular/core';
import { HEROES }     from './mock-heroes';
@Injectable()
export class HeroService {
  getHeroes() { return HEROES;  }
}
```


HeroService 가 예전의 목업 데이터와 동일한 값을 리턴하는 getHeroes 메소드를 노출하고 있습니다. 사용자는 이것에 대해 알 필요가 없습니다.

-- 서비스 클래스에 @Injectable() 데코레이터가 사용된 것을 확인할 수 있습니다. [여기](https://angular.io/docs/ts/latest/guide/dependency-injection.html#!#injectable)에서 좀 더 자세히 이야기합니다.

-- 실제 서비스에서 이걸 사용하지는 않습니다. 만약 실제 서버에서 데이터를 가져온다면, API는 비동기화될 것이고, Promise를 리턴할 것입니다. 컴포넌트들이 서비스를 사용하기 위해 코드를 재작성해야 할 것입니다. 보통은 중요한 내용이지만, 여기에서는 고려하지 않습니다.


서비스는 앵귤러에서 단지 클래스일 뿐입니다. 앵귤러 인젝터에 등록하기 전까지는 그냥 클래스로 남아있습니다.


##인젝터 설정하기
앵귤러 인젝터를 따로 만들지는 않습니다. 앵귤러는 부트스트래핑 과정에서 application-wide-injector를 만들어 줍니다. 아래 코드에서요.

```
platformBrowserDynamic().bootstrapModule(AppModule);
```

어플리케이션이 필요로 하는 서비스(provider라고 합니다) 를 인젝터에 등록해 주어야 합니다. provider가 무엇인지에 대해서는 조금 뒤에 설명합니다.

우리는 NgModule과 함께 , 혹은 어플리케이션 컴포넌트 내에서 provider 를 등록할 수 있습니다.

##NgModile 안에서 provider 등록하기
아래에 Logger, UserService, APP_CONFIG provider를 등록할 AppModule이 있네요.

```
@NgModule({
  imports: [
    BrowserModule
  ],
  declarations: [
    AppComponent,
    CarComponent,
    HeroesComponent,
    HeroListComponent,
    InjectorComponent,
    TestComponent,
    ProvidersComponent,
    Provider1Component,
    Provider3Component,
    Provider4Component,
    Provider5Component,
    Provider6aComponent,
    Provider6bComponent,
    Provider7Component,
    Provider8Component,
    Provider9Component,
    Provider10Component,
  ],
  providers: [
    UserService,
    { provide: APP_CONFIG, useValue: HERO_DI_CONFIG }
  ],
  bootstrap: [ AppComponent, ProvidersComponent ]
})
export class AppModule { }

```

## 컴포넌트 안에서 provider 등록하기
아래에 HeroService를 등록한 HeroesComponent 코드가 있습니다.
```
import { Component }          from '@angular/core';

import { HeroService }        from './hero.service';

@Component({
  selector: 'my-heroes',
  providers: [HeroService],
  template: `
  <h2>Heroes</h2>
  <hero-list></hero-list>
  `
})
export class HeroesComponent { }
```

## 둘 중 어떤 것을 언제 써야 할까요?

NgModule은 루트 인젝터입니다. 즉 NgModule에 등록된 모든 provider는 어플리케이션 전체에서 접근이 가능하다는 말이 됩니다.

한편, 컴포넌트에 등록된 prodiver는 오직 그 컴포넌트와 자식 요소에서만 사용이 가능합니다.

APP_CONFIG 서비스는 어플리케이션 전체에서 접근이 가능하기를 원하지만, HeroService는 오직 Hero와 관련된 영역에서만 사용되어야 할 것입니다.


## HeroListComponent를 injection에 대응하도록 변경하기.
HeroListComponent는 인젝트된 HeroService로부터 hero들을 가져올 것입니다. dependency injection 패턴에 따라, 컴포넌트는 생성자에서 서비스를 요청해야 합니다. 조금만 바뀌면 됩니다.

```
import { Component }   from '@angular/core';
import { Hero }        from './hero';
import { HeroService } from './hero.service';
@Component({
  selector: 'hero-list',
  template: `
  <div *ngFor="let hero of heroes">
    {{hero.id}} - {{hero.name}}
  </div>
  `
})
export class HeroListComponent {
  heroes: Hero[];
  constructor(heroService: HeroService) {
    this.heroes = heroService.getHeroes();
  }
}
```

## 생성자에 집중해 봅시다.

생성자에 파라미터를 추가하는게 여기서 일어나는 일의 전부가 아닙니다.
```
constructor(heroService: HeroService) {
  this.heroes = heroService.getHeroes();
}
```

생성자 파라미터가 HeroService 타입이라는걸 기억합시다. 그리고 HeroListComponent 클래스는 @Component 데코데이터를 갖고 있다는 것도요.
그리고 부모 컴포넌트(HeroesComponent)가 HeroService 에 대한 provider 정보를 갖고 있다는 것도 상기합시다.

생성자 파라미터 타입, @Component 데코레이터, 그리고 부모 컴포넌트의 providers 정보는 앵귤러 인젝터가 새로운 HeroListComponent를 만들 때마다  HeroService 인스턴스를 주입하기 위해 결합됩니다.


## 암시적 인젝터 생성

위에서 인젝터의 아이디어를 소개했을때, 새로운 Car를 만들기 위해 그것을 어떻게 사용하는지를 보여주었습니다. 여기서는 인젝터가 어떻게 명시적으로 만들어지는지 보여줍니다.

```
  injector = ReflectiveInjector.resolveAndCreate([Car, Engine, Tires]);
  let car = injector.get(Car);
```
샘플에서는 위 코드를 찾을 수 없습니다. 명시적으로 인젝터를 생성하려면 코드를 작성할 수 있겠지만, 거의 그럴 일이 없습니다.
앵귤러는 HTML마크업을 통해 컴포넌트를 생성할 때(<hero-list></hero-list>), 혹은 router를 이용해 컴포넌트로 이동할 때에 인젝터를 생성하고 호출하는 일을 담당합니다.
앵귤러에게 이 작업을 맏겨둔다면, 자동화된 DI의 장점을 누릴 수 있습니다.

