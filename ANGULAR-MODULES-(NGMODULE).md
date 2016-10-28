# Angular Modules (NgModule)

앵귤러 모듈은 어플리케이션을 기능 단위의 조합으로 구성할 수 있도록 도와준다.

- 앵귤러 모듈은 @NgModule 데코레이터로 장식된 클래스
- @NgModule은 컴파일과 실행에 필요한 모듈 코드를 알려주는 메타데이터 오브젝트를 가진다
- 메타데이터 오브젝트는 모듈이 가지는 컴포넌트, 디렉티브, 파이프 등을 public 상태로 만들어, 외부 컴포넌트가 사용할 수 있게 한다.
- 디펜던시 인젝션을 위해 서비스 프로바이더를 추가할 수 있다.

***

## Angular Modularity

- 모델은 어플리케이션을 만드는 좋은 방법이면서, 외부 라이브러리 사용을 위한 확장성을 제공한다.
- 많은 앵귤러 라이브러리들은 모듈이다( FormsModule, HttpModule, RouteModule..). 3rd파티 라이브러리들 역시 앵귤러 모듈로 사용 가능하다.(Meterial Design, Ionic, AngularFire2..)
- 앵귤러 모듈은 컴포넌트, 디렉티브, 파이프를 기능적으로 통합하여 각각의 기능, 어플리케이션 비즈니스 도메인, 워크플로우, 유틸리티의 컬렉션에 초첨을 맞출 수 있도록 한다. 
- 모델은 서비스를 어플리케이션에 추가할 수 있다. 서비스들은 어플리케이션 로거 같은 내부에서 개발된 것일 수도 있고, Angular Router나 Http Client같이 외부에서 오는 것일수도 있다.
- 모듈은 어플리케이션이 시작될때 즉시 로드된다. router에 의해 비동기적으로 로드될 수도 있다(lazy)
- 앵귤러 모듈은 @NgModule 메타데이터로 데코레이트된 클래스인데, 그 메타데이터는 :
    - 모듈에 종속되는 컴포넌트, 디렉티브, 파이프를 선언한다.
    - 몇몇 클래스를 public 으로 만들어 다른 컴포넌트 템플릿들이 사용할 수 있게 한다.
    - 모듈 내 컴포넌트의 필요에 따라 외부 모듈을 가져온다.
    - 어플리케이션 레벨의 어느 컴포넌트라도 사용할 수 있는 서비스를 제공한다(DI)

- 모든 앵귤러 앱은 적어도 하나의 모듈(root module) 을 갖고 있다. 어플리케이션이 시작될 때 이 모듈에서부터 출발하게 된다.

## AppModule - the application root module
모든 앵귤러 앱은 root module class 를 갖고 있다. 관례적으로 app.module.ts 파일 내에 AppModule 이라는 이름의 클래스로 정의된다.
간략히 보면 아래와 같은데,
```
import { NgModule }      from '@angular/core';
import { BrowserModule } from '@angular/platform-browser';

import
       { AppComponent }  from './app.component';

@NgModule({
  imports: [ BrowserModule ],
  declarations: [ AppComponent ],
  bootstrap:    [ AppComponent ]
})
export class AppModule { }
```

@NgModule 데코레이터는 모듈에 대한 메타데이터를 정의한다. 하나하나 살펴보면
- 하나의 헬퍼 모듈인 BrowserModule 을 import 한다. 이것은 모든 브라우저 어플리케이션이 반드시 import 해야 한다.
- BrowserModule 은 중요한 어플리케이션 프로바이더를 등록하고, NgIf나 NgFor 같은 유용한 공용 디렉티브를 포함하고 있다.
- declarations 목록에는 유일한 컴포넌트인 root component을 정의한다. 이는 어플리케이션 트리의 최 상단에 위치한다.

아래의 AppComponent는 데이터 바인딩된 title 을 보여주는 간단한 코드다.
```
import { Component } from '@angular/core';

@Component({
  selector: 'my-app',
  template: '<h1>{{title}}</h1>',
})
export class AppComponent {
  title = 'Minimal NgModule';
}
```

마지막으로, @NgModule.bootstrap 에는 AppComponent를 bootstrap component로 정의한다. 앵귤러 앱이 시작되면, index.html에서 <my-app> 엘리먼트 태그를 찾아 AppComponent의 템플릿으로 렌더링하게 된다.

## Bootstrapping in main.ts

main.ts 파일 내에 있는 AppModule을 실행하여 어플리케이션을 시작한다. 앵귤러는 여러 플랫폼을 대상으로 다양한 부트스트랩 옵션을 제공한다.

## Dynamic bootstrapping with the Just-in-time (JiT) compiler
브라우저에서 컴파일한 뒤 앱을 시작하는 방식.
```
// The browser platform with a compiler
import { platformBrowserDynamic } from '@angular/platform-browser-dynamic';

// The app module
import { AppModule } from './app.module';

// Compile and launch the module
platformBrowserDynamic().bootstrapModule(AppModule);

```

## Static bootstrapping with the Ahead-Of-time (AoT) compiler
미리 컴파일된 코드를 실행하는 방식. 응답 속도가 빠르며, 네트워크가 좋지 않은 환경이나 모바일 환경에서 특히 효과적이다.
이 옵션에서 일종의 빌드 과정으로 미리 앵귤러 컴파일러가 실행되어, class factory의 컬렉션을 생성한다. 그것들을 AppModuleNgFactory라고 부른다.

프리컴파일된 AppModuleNgFactory를 사용하는 코드는 AppModule을 사용하던 위의 코드와 유사하다.
```
// The browser platform without a compiler
import { platformBrowser } from '@angular/platform-browser';

// The app module factory produced by the static offline compiler
import { AppModuleNgFactory } from './app.module.ngfactory';

// Launch with the app module factory.
platformBrowser().bootstrapModuleFactory(AppModuleNgFactory);
```

왜냐면 전체 어플리케이션 코드는 프리컴파일 되어있고, 앵귤러 컴파일러를 브라우저에 탑재하지 않으며 브라우저에서 컴파일 하지 않기 때문이다.(실행하는데 특별한 코드가 필요하지는 않다는 말로 해석됨)

프리컴파일된 코드는 훨씬 적은 크기로 브라우저에 다운로드되며, 즉시 실행 가능한 상태다. 따라서 속도 역시 매우 빨라진다.
JIT, AOT 두 방식 모두 동일한 AppModule에서 AppModuleNgFactory 클래스를 생성한다. 다만 JIT 컴파일러는 브라우저 내에서 메모리에 클래스를 생성하며, AOT 컴파일러는 main.ts 에서 import 하는 물리적인 파일로 저장된다.

일반적으로, AppModule 은 어떻게 부트스트래핑되는지 알지도 못하고 신경쓰지도 않는다.

어플리케이션이 커짐에 따라 AppModule이 발전하더라도(커지더라도), main.ts 파일 내의 부트스트랩 코드는 변하지 않는다.

***

## 아래는 일반적으로 디렉티브, 컴포넌트, 서비스를 생성하고 appModule에 추가하고 provider에 추가해서 서비스를 만드는 코드.

단, 동일한 이름을 가지는 두 개의 directive 가 존재하는데, 일단 alias를 사용하여 둘 다 import한 상태임.
이 경우에 문제가 발생하는데, 앵귤러는 둘 다 동작을 시키고, 나중에 동작한 것이 효과를 갖게 됨(나중에 발생한 DOM변경은 처음 변경을 덮어쓰기 때문)

>진짜 문제는 두 개의 다른 클래스가 동일한 동작을 하려는 것이다.
>
>동일한 디렉티브 클래스를 여러 번 import하는 것은 괜찮다. 앵귤러는 중복되는 것을 제거하고 하나만 등록시키기 때문이다.
>
>하지만 서로 다른 두 개의 클래스가 동일한 이름을 갖게 되는 경우는 문제가 된다.
>
>이것들은 앵귤러 관점에서는 중복이 아니라고 인식되고, 앵귤러는 두 디렉티브 모두 갖고 있게 되어 동일한 HTML 엘리먼트를 수정하려고 할 것이다.


서로 다른 두 개의 컴포넌트 클래스를 동일한 selector 이름을 갖게 하면, 컴파일러는 오류를 발생시킨다. 동일한 DOM 위치에 두 개의 컴포넌트를 집어넣을 수는 없기 때문이다.


한 모듈에서의 declaration 을 다른 모듈의 것과 격리시킬 수 있는 feature module 을 생성해 이 충돌을 해결할 수 있다.

## Feature Modules

위의 어플리케이션은 규모가 크지 않지만, 벌써 구조적 문제가 발생하고 있다.

- AppModule(root) 는 계속 커지고 있지만 멈출 기미가 보이지 않는다.
- 충돌이 일어나는 디렉티브가 존재한다. 이것은 텍스트 색상을 원하지 않는 방향(나중에 선언된 디렉티브로)으로 변경시킨다.
- 기능 간의 구분이 희미해진다. 이는 유지보수나 개발속도를 더디게 한다.

feature module 을 사용하여 이런 문제를 완화시킬 수 있다.

### Feature Module

Feature Module 은 root module 과 거의 흡사한 클래스다. (@NgModule로 감싸져있고, 메타데이터도 동일함)
실행 컨텍스트를 공유하고, 동일한 디펜던시 인젝터를 공유한다. 즉, 하나의 모듈에 등록된 서비스는 다른 곳에서도 사용할 수 있다.

기술적인 큰 차이점은 두 가지다.

1. root module은 앱을 시작하기 위해 실행시킨다. feature module은 앱을 확장시키기 위해 import 한다.
2. feature module은 자신의 구현을 다른 모듈로부터 숨기거나 노출할 수 있다.

feature module 은 어플리케이션 비즈니스 도메인, 워크플로우. facility(forms,http,routing, 관련된 유틸리티 컬렉션 등 기능적으로 분류된 셋을 제공한다.

root module은 그 안에서 모든 것을 할 수 있는 반면, feature module은 어플리케이션을 관심사와 용도에 따라 분리할 수 있게 도와준다.

feature module은 root module 또는  feature module 이 선택한 컴포넌트, 디렉티브, 파이프들과 협업할 수 있다.

기존 요소를 feature module로 만드는 과정은 아래와 같이 쉽게 할 수 있다.(위의 ContactModule을 예로)

1. app/contact 디렉토리에 ContactModule을 생성한다.
2. contact 관련 코드들을 AppModule에서 ContactModule로 옮긴다.
3. import된 BrowserModule을 CommonModule로 변경한다.
4. ContactModule 을 AppModule에 import시킨다.

변경된 것은 AppModule밖에 없고, 파일이 하나 생겼다. 새로 생성된 코드를 보자.

```
import { NgModule }           from '@angular/core';
import { CommonModule }       from '@angular/common';
import { FormsModule }        from '@angular/forms';
import { AwesomePipe }        from './awesome.pipe';
import
       { ContactComponent }   from './contact.component';
import { ContactService }     from './contact.service';
import { HighlightDirective } from './highlight.directive';
@NgModule({
  imports:      [ CommonModule, FormsModule ],
  declarations: [ ContactComponent, HighlightDirective, AwesomePipe ],
  exports:      [ ContactComponent ],
  providers:    [ ContactService ]
})
export class ContactModule { }
```

AppModule에서 contact와 연관된 import들을 복사해 왔고, @NgModule의 메타데이터 중 연관된 부분들을 붙여 넣었다.
FormsModue도 import했는데, 왜냐면 이 컴포넌트가 필요로 하기 때문이다.

>모듈들은 다른 모듈에서 declared 된 컴포넌트, 디렉티브, 파이프에 대한 접근권한을 상속받지 않는다. 
>즉, AppModule의 import는 ContactModule과 관계 없고 그 반대도 마찬가지다. 
>ContactComponent가 [(ngModel)] 로 바인딩될 수 있기 때문에, ContactModule도 반드시 FormsModule을 import해야 한다
>(FormsModle 안에 ngModel이 들어 있으니까)

이제 AppModule로 돌아와 contact feature 구성요소를 지워야 한다.
root level에 필요한 것들만 남기고 나머지는 다 제거하자.
다음에는 어플리케이션이 ContactComponent 를 표시할 수 있도록 하기 위해 ContactModule를 import하자.

아래 두 코드는 변경전/후를 비교해 보여준다.
```
// app.module.ts (v2)
import { NgModule }           from '@angular/core';
import { BrowserModule }      from '@angular/platform-browser';
/* App Root */
import
       { AppComponent }       from './app.component';
import { HighlightDirective } from './highlight.directive';
import { TitleComponent }     from './title.component';
import { UserService }        from './user.service';
/* Contact Imports */
import
       { ContactModule }      from './contact/contact.module';
@NgModule({
  imports:      [ BrowserModule, ContactModule ],
  declarations: [ AppComponent, HighlightDirective, TitleComponent ],
  providers:    [ UserService ],
  bootstrap:    [ AppComponent ],
})
export class AppModule { }
```

```
// app.module.ts (v1)
import { NgModule }           from '@angular/core';
import { BrowserModule }      from '@angular/platform-browser';
/* App Root */
import
       { AppComponent }       from './app.component';
import { HighlightDirective } from './highlight.directive';
import { TitleComponent }     from './title.component';
import { UserService }        from './user.service';
/* Contact Imports */
import
       { ContactComponent }   from './contact/contact.component';
import { ContactService }     from './contact/contact.service';
import { AwesomePipe }        from './contact/awesome.pipe';
import {
  HighlightDirective as ContactHighlightDirective
} from './contact/highlight.directive';
import { FormsModule }        from '@angular/forms';
@NgModule({
  imports: [ BrowserModule,  FormsModule ],
  declarations: [
    AppComponent, HighlightDirective, TitleComponent,
    AwesomePipe, ContactComponent, ContactHighlightDirective
  ],
  providers: [ ContactService, UserService ],
  bootstrap: [ AppComponent ]
})
export class AppModule { }
```

수정된 AppModule 에는 많은 변경사항이 있다.

- Contact 영역이 커지더라도 AppModule이 변경되지 않는다.
- 새로운 모듈이 추가될 때에만 코드가 변경된다.
- 아래의 항목들이 더 간단해진다.
    - 훨씬 적은 import 구문
    - FormsModule을 import하지 않음
    - content에 한정된 declaration을 사용하지 않음
    - ContctService 프로바이더를 사용하지 않음
    - HighlightDirective 충돌이 일어나지 않음( 더 이상 같은 DOM에 대해 두 디렉티브가 경합하지 않는다 )


## Lazy loading modules with the Router

RouteModule 을 이용한 라우팅 앱에서, 특정 컴포넌트를 lazy-loading 처리할 수 있다(기본적으로 앱을 시작할 때 라우팅 목록에 있는 컴포넌트들은 전부 마운트된다)

```
import { NgModule }             from '@angular/core';
import { Routes, RouterModule } from '@angular/router';

export const routes: Routes = [
  { path: '', redirectTo: 'contact', pathMatch: 'full'},
  { path: 'crisis', loadChildren: 'app/crisis/crisis.module#CrisisModule' },
  { path: 'heroes', loadChildren: 'app/hero/hero.module#HeroModule' }
];

@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule {}
```

위 코드에서, loadChildren 다음의 경로에 존재하는 모듈은 lazy-load 된다(경로는 문자열, #뒤의 문자는 모듈의 클래스 이름이다.

## RouterModule.forRoot

해당 모듈에 대한 라우팅 정보를 제공하는 클래스 메소드.

```
@NgModule({
  imports: [RouterModule.forRoot(routes)],
  exports: [RouterModule]
})
export class AppRoutingModule {}
```
리턴되는 AppRoutingModule 은 RouterModule 디렉티브와 Router를 만드는 Depedency Injection 프로바이더들을 포함한다.

>AppRoutingModule은 어플리케이션의 루트 모듈을 위해서만 만들어진다.
>RouteModule.forRoot 를 feature module에서 쓰면 안 된다.

## Routing to a feature module
featureModule 은 새로운 라우팅 모듈을 가지는데, 코드는 아래와 같다.
```
@NgModule({
  imports: [RouterModule.forChild([
    { path: 'contact', component: ContactComponent }
  ])],
  exports: [RouterModule]
})
export class ContactRoutingModule {}
```

forRoot 가 아닌 forChild 를 사용했다. 이것은 추가적인 라우팅만 담당하고, feature module을 위해서만 만들어진다.

> feature routing module 에서는 항상 RouterModule.forChild를 호출하자.

forRoot 와 forChild 는 root 혹은 feature module 에 다른 import 대상을 제공하기 위한 관습적인 이름이다.

앵귤러는 이것을 알아채지 못하지만, 개발자는 알아챌 수 있다.

위 과정을 거치면서 변한 ContactModule의 코드는 두 개의 중요한 변화가 있는데,

```
//contact.module.v3
@NgModule({
  imports:      [ CommonModule, FormsModule, ContactRoutingModule ],
  declarations: [ ContactComponent, HighlightDirective, AwesomePipe ],
  providers:    [ ContactService ]
})
export class ContactModule { }
```

```
//contact.module.v2
@NgModule({
  imports:      [ CommonModule, FormsModule ],
  declarations: [ ContactComponent, HighlightDirective, AwesomePipe ],
  exports:      [ ContactComponent ],
  providers:    [ ContactService ]
})
export class ContactModule { }
```

1. ContactRoutingModule을 contact-routing.module.ts 에서 import했다.
2. ContactComponent를 export하지 않는다.

이제 ContactComponent로 이동하기 위해 public으로 선언할 필요가 없다. selector도 필요없다. 템플릿 역시 ContactComponent를 참조하지 않는다. 즉 AppComponent 템플릿으로부터 분리되었다.



