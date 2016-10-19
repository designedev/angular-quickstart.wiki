* Angular는 자바 스크립트에 컴파일하는 자바 스크립트와 자바 스크립트 또는 자바 스크립트를 컴파일하는 데 사용하는 HTML과 자바 스크립트를 위한 프레임워크입니다.

이 프레임워크는 몇개의 라이브러리로 구성되어 있으며 일부는 코어 및 일부 옵션으로 구성되어 있습니다.

HTML템플릿을 사용하여 HTML템플릿을 작성하여 애플리케이션 템플릿을 작성하고, 
이를 관리하기 위해 애플리케이션 템플릿을 관리하고, 애플리케이션 논리를 추가하고, 모듈들 안의 컴포넌트들 그리고 서비스들을 관리할 수 있습니다.

그리고 루트 모듈을 시작해서 앱을 실행합니다. 각 사용자가 브라우저에서 애플리케이션 컨텐츠를 꺼내고 사용자가 제공한 지침에 따라 사용자 상호 작용에 응답합니다. 물론 이것보다 더 많은 것들이 있습니다. 페이지 안에 있는 세부 사항들을 배울 수 있습니다. 지금부터, 큰 그림에 초점을 맞추세요.

![](https://angular.io/resources/images/devguide/architecture/overview2.png)

위 아키텍처 다이어그램은 Angular 응용 프로그램의 8개 주요 블록 블록을 나타냅니다.

* 모듈
* 컴포넌트
* 템플릿
* 메타데이터
* 데이터 바인딩
* 디렉티브
* 서비스
* 디펜던시 인젝션(DI)

그럼 배워봅시다.

# Modules
앵귤러 앱은 모듈화되어 있고, Angular 는 Angular 모듈 혹은 ngModule이라는 자체적 모듈화 시스템이 있습니다.
Angular module은 빅 딜입니다(?). 여기에서는 모듈에 대해 설명합니다. 더 자세한 내용은  [Angular modules](https://angular.io/docs/ts/latest/guide/ngmodule.html) 페이지에서 확인할 수 있습니다.

모든 앵귤러 앱은 최소 하나의 모듈을 가지는데, 통상 AppModule 이라고 불리는 root module입니다.

작은 앱에서는 루트 모듈이 유일한 모듈일 수 있지만, 대부분의 앱들은 여러가지 세부 모듈을 포함하고 있습니다.

모든 앵귤러 모듈(root module이든 아니든)은 ngModule decorator 를 가지게 됩니다.

NgModule는 단일 메타 데이터 개체 -모듈을 설명하는 속성들- 를 가지는 decorator function 입니다. 중요한 속성들이 몇개 있는데, 다음과 같습니다.

* declarations - 모듈에 종속적인 뷰 클래스입니다. 앵귤러는 컴포넌트, 디렉티브, 파이프의 세 가지 뷰 클래스를 갖고 있습니다.
* exports - 다른 모듈의 컴포넌트 템플릿에서 사용할 수 있는 declarations의 부분집합입니다. 
* imports - 이 모듈에 선언된 구성 요소 템플릿이 필요한 다른 모듈이 있는 모듈입니다.
* providers - 이 모듈은 서비스의 글로벌 컬렉션에 기여하는 서비스를 제공합니다. 즉, 앱의 모든 부분에서 액세스 할 수 있습니다.
* bootstrap - 다른 모든 앱 뷰를 호스팅 하는 최상위 구성 요소인 메인 응용 프로그램 뷰입니다. 루트 모듈만 이 부트/트렁크 속성을 설정해야 합니다.

아래의 코드를 봅시다.
```
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';
@NgModule({
  imports:      [ BrowserModule ],
  providers:    [ Logger ],
  declarations: [ AppComponent ],
  exports:      [ AppComponent ],
  bootstrap:    [ AppComponent ]
})
export class AppModule { }
```
- AppComponent 를 export 한 부분은 단순히 방법을 설명하기 위해 존재합니다. 이 예제에서 실제로 필요한 코드는 아닙니다.
- 어떠한 컴포넌트도 루트 모듈을 import할 필요가 없기 때문에, 루트 모듈이 export될 필요가 없습니다.

루트 모듈을 부트스트래핑해서 앱을 구동합니다. 개발중에는, 아래와 같이 main.ts파일 내의 AppModule을 사용합니다.
```
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';
import { AppModule } from './app.module';

platformBrowserDynamic().bootstrapModule(AppModule);
```

### 앵귤러 모듈 VS 자바스크립트 모듈
앵귤러 모듈(@NgModule로 decorated된 클래스) 는 앵귤러의 기본 특징입니다.
자바스크립트 역시 자바스크립트 오브젝트 컬렉션을 관리하기 위한 자체적인 모듈 시스템을 갖고 있습니다만, 앵귤러 모듈과는 완전히 다르고 관계도 없습니다.

자바스크립트에서는, 각각의 파일은 모듈이고 파일(모듈) 내에 정의된 모든 오브젝트는 그 모듈에 종속됩니다.
이 모듈은 export 키워드를 사용하여 일부 개체를 공개할 수 있도록 몇몇 오브젝트를 공용으로 선언합니다. 다른 자바스크립트 모듈들은 공용 오브젝트에서 다른 모듈에 접근하기 위해 import 구문을 사용합니다.

```
import { NgModule }     from '@angular/core';
import { AppComponent } from './app.component';
```
```
export class AppModule { }
```
[웹에서의 자바스크립트 모듈 시스템에 대해 더 알고싶다면 여기로](http://exploringjs.com/es6/ch_modules.html)
이것들은 서로 다르면서 상호 보완관계에 있는 모듈 시스템입니다. 개발하려는는 앱에 둘 다 사용해보세요.

### Angular libraries
![](https://angular.io/resources/images/devguide/architecture/library-module.png)

앵귤러는 자바스크립트 모듈들의 컬렉션처럼 제공합니다. 일종의 라이브러리 모듈처럼 생각할 수 있겠습니다.
각각의 앵귤러 라이브러리는 @angular 접두어로 시작하는 이름을 갖습니다.
npm을 이용해 설치하고, import 구문을 사용해 이것들을 부분별로 사용할 수 있습니다.

예를 들어, 앵귤러의 Component decorator 를 @angular/core 라이브러리에서 사용한다고 가정하면 다음과 같습니다.
```
import { Component } from '@angular/core';

```
자바스크립트의 import 구문을 사용해 앵귤러 라이브러리에서 앵귤러 모듈을 가져올 수도 있습니다.
```
import { BrowserModule } from '@angular/platform-browser';

```
위에서 작성한 root module 코드에서, 앱 모듈은 BrowserModule 내부의 요소가 필요합니다. 여기에 접근하기 위해 아래와 같이 @NgModule의 import 를 사용합니다.
```
imports:      [ BrowserModule ],
```

이런 방식으로, 앵귤러와 자바스크립트 모듈시스템을 모두 사용할 수 있습니다.
둘 다 import 라는 동일한 구문을 사용하기 때문에 쉽게 햇갈릴 수 있습니다. 시간과 경험이 해결해 줄 것입니다..
[앵귤러 모듈 페이지에서 더 자세히 알아보세요](https://angular.io/docs/ts/latest/guide/ngmodule.html)


# Components
![](https://angular.io/resources/images/devguide/architecture/hero-component.png)

컴포넌트는 뷰라고 불리는 화면의 부분들을 조작합니다. 예를들어, 다음과 같은 뷰는 컴포넌트에 의해 제어됩니다.
- 네비게이션 링크를 포함하는 앱의 초기화면.
- 어떤 요소들의 리스트
- 어떤 요소의 수정화면

클래스 안에서 컴포넌트의 동작 로직(뷰를 지원하는)을 정의할 수 있습니다. 클래스 인터페이스는 API 프로퍼티와 메소드를 통해 뷰와 상호작용합니다.

예를 들어, 아래의 HeroListComponent는 서비스에서 사용하는 heroes 프로퍼티(hero의 배열을 리턴하는) 를 갖고 있습니다.
HeroListComponent는  selectHero() 메소드도 갖고 있는데, 이는 사용자가 리스트에서 어떤 hero요소를 클릭했을때 selectedHero 값을 지정하는 역할을 합니다. 코드를 봅시다.

```
export class HeroListComponent implements OnInit {
  heroes: Hero[];
  selectedHero: Hero;

  constructor(private service: HeroService) { }

  ngOnInit() {
    this.heroes = this.service.getHeroes();
  }

  selectHero(hero: Hero) { this.selectedHero = hero; }
}
```

앵귤러는 사용자가 앱을 사용할 때 컴포넌트들을 만들고, 수정하며 제거합니다.앱은 lifecycle hooks을 통해 매 순간 특정한 동작을 취할 수 있습니다.
아래에 설명할 ngOnInit()처럼 말이죠.

#Templates

![](https://angular.io/resources/images/devguide/architecture/template.png)

템플릿을 이용해 컴포넌트의 뷰를 정의할 수 있습니다. 템플릿은 앵귤러가 어떻게 컴포넌트를 렌더링해야할지 알려주는 일종의 HTML 형태의 폼입니다.
템플릿은 몇몇 차이점을 제외하면 전형적인 HTML과 비슷하게 보입니다. 아래의 HeroListComponent 템플릿을 봅시다.

```
<h2>Hero List</h2>
<p><i>Pick a hero from the list</i></p>
<ul>
  <li *ngFor="let hero of heroes" (click)="selectHero(hero)">
    {{hero.name}}
  </li>
</ul>
<hero-detail *ngIf="selectedHero" [hero]="selectedHero"></hero-detail>
```

\<h2\>와 \<p\> 와 같은 전형적인 HTML요소들이 있지만, 약간의 차이점이 있습니다. *ngFor, {{hero.name}}, (click), [hero], <hero-detail>와 같은 요소들인데요. 이것들은 앵귤러의 [template syntax](https://angular.io/docs/ts/latest/guide/template-syntax.html) 입니다.

위 코드 중 맨 마지막 줄의 \<hero-detail\> 태그는 새로운 컴포넌트인 HeroDetailComponent를 나타내는 커스텀 엘리먼트입니다.

HeroDetailComponent는 여러분이 보았던 HeroListComponent와는 다른 컴포넌트입니다.HeroDetailComponent(코드는 아직 없지만)는 HeroListComponent에서 보여준 목록 중 사용자가 선택한 특정 hero의 정보를 보여줍니다. 즉 HeroDetailComponent는 HeroListComponent의 자식 요소입니다.

![](https://angular.io/resources/images/devguide/architecture/component-tree.png)

\<hero-detail\> 이 기존 html사이에 이질감없이 녹아들어가있는지 확인해봅시다. 커스텀 컴포넌트는 동일한 레이아웃 내의 HTML과 원활하게 섞입니다.
(심리스하게 포함될 수 있습니다)

#Metadata

메타데이터는 앵귤러로 하여금 어떻게 클래스를 처리해야 하는지 알려줍니다. 위의 HeroListComponent를 다시 봅시다. 그냥 클래스입니다. 이것이 어떤 프레임워크라는 단서도 없고, "Angular"도 찾아볼 수 없습니다.

실제로, HeroListComponent는 단지 클래스일 뿐입니다. 앵귤러에게 이야기해주기 전까지는 컴포넌트도 아닙니다.

앵귤러에게 HeroListComponent가 컴포넌트라고 알려주기 위해서, 클래스에 메타데이터를 추가합니다.

타입스크립트에서는, decorator를 사용해 메타데이터를 추가할 수 있습니다. 다음은 HeroListComponent에 메타데이터를 추가하는 코드입니다.

```
@Component({
  moduleId: module.id,
  selector:    'hero-list',
  templateUrl: 'hero-list.component.html',
  providers:  [ HeroService ]
})
export class HeroListComponent implements OnInit {
/* . . . */
}
```

@Component 데코레이터는, 바로 아래에 나오는 클래스를 컴포넌트 클래스로 인식합니다.

@Component 데코레이터는 컴포넌트와 컴포넌트의 뷰를 표현하기 위해 몇가지 설정값을 필요로 합니다. 아래에 몇가지 설정 옵션을 나열해 보았습니다.

- moduleId
- selector
- templateUrl
- providers

![](https://angular.io/resources/images/devguide/architecture/template-metadata-component.png)
@Component 안에 있는 메타데이터는 앵귤러가 특정 컴포넌트에 대해 어디에서 구성요소를 찾아야 하는지 알려줍니다.
템플릿, 메타데이터, 그리고 컴포넌트가 같이 뷰를 기술합니다.
앵귤러 동작을 유도하기 위해, 비슷한 방식으로 다른 메타데이터 데코레이터를 적용합니다. @Injectable, @Input, @output들도 꽤 자주 사용되는 데코레이터입니다.

구조적으로는(애매한 표현), 앵귤러가 무엇을 해야 할지 알 수 있도록 반드시 코드에 메타데이터를 포함시켜야 합니다.


#Data binding
프레임워크가 없다면, 데이터를 HTML에 집어넣거나, 사용자 응답을 받고 값을 업데이트하는 과정을 (개발자가) 직접 담당해야 합니다.
경험이 풍부한 프로그래머들의 증언에 따르면, push/pull 로직을 직접 개발하는 것은 지루하고, 오류가 발생하기 쉬우며, 읽기 힘든(악몽같은) 작업입니다.

![](https://angular.io/resources/images/devguide/architecture/databinding.png)
앵귤러는 템플릿과 컴포넌트 사이를 조정하는 데이터 바인딩을 지원합니다. 템플릿 HTML에 바인딩 마크업을 추가함으로서 앵귤러에게 어떻게 양쪽을 연결하는지 알려주게 됩니다.

위 다이어그램이 보여주듯, 네 가지 바인딩 문법이 있습니다. 각각의 폼은 방향성이 있습니다 ( DOM에서, DOM으로부터, 혹은 양쪽 방향으로 - 단방향 or 양방향 -)

아래에 예로 보여드릴 HeroListComponent 템플릿에는 세 가지 폼이 있습니다.
```
<li>{{hero.name}}</li>
<hero-detail [hero]="selectedHero"></hero-detail>
<li (click)="selectHero(hero)"></li>
```

- {{hero.name}} interpolation 은 <li> 태그 안에서 컴포넌트의 hero.name 요소를 보여줍니다.
- [hero] property binding 은 HeroListComponent의 selectedHero 값을 자식 요소인 HeroDetailComponent 의 hero 요소로 전달합니다.
- (click) event binding 은 사용자가 hero.name 을 클릭할 때 컴포넌트의 selectHero method를 호출합니다.

**Two-way data binding** 은 ngModel이라는 단순한 표기로 프로퍼티와 이벤트 바인딩을 조합하는 중요한 네 번째 폼입니다.
다음 코드는 HeroDetailComponent 템플릿에서 이것이 어떻게 사용되는지 보여줍니다.
```
<input [(ngModel)]="hero.name">
```

two-way binding에서, 인풋 박스의 데이터 요소는 property binding처럼 표시됩니다. 사용자가 값을 변경하면 다시 컴포넌트로 이동하고, event binding 처럼 동작해서 최종 값으로 변경합니다. 

앵귤러는 어플리케이션 컴포넌트 트리의 루트부터 모든 자식 요소까지 자바스크립트 이벤트 사이클마다 한번씩 모든 데이터 바인딩을 수행합니다.
![](https://angular.io/resources/images/devguide/architecture/component-databinding.png)

데이터 바인딩은 템플릿과 거기에 종속된 컴포넌트 사이에서 중요한 역할을 수행합니다. 이는 부모와 자식 컴포넌트 사이에서도 역시 중요합니다.

#Directives
앵귤러 템플릿은 동적입니다. 앵귤러가 템플릿들을 렌더링할 때, "directive"들이 정한 방식에 따라 DOM으로 변환됩니다.

directive는 directive metadata가 포함된 클래스입니다. 타입스크립트에서는, @Directive 데코레이터를 클래스에 추가해서 만들 수 있습니다.

컴포넌트는 , 말하자면 directive와 template의 혼합테입니다. @Component 데코레이터는 사실은 @Directive 데코레이터가 템플릿 지향적으로 확장된 것입니다.

컴포넌트가 기술적으로는 디렉티브기 때문에, 블라블라
