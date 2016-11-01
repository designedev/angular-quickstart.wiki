# ROUTING & NAVIGATION


대부분의 라우팅 어플리케이션은 index.html 파일 내 <head> 태그의 첫 번째 자식 태그로 <base> 엘리먼트를 갖고 있다.
이것은 라우터가 어떻게 네비게이션 URL을 구성하는지 알려준다.

```
<base href="/">
```

## Router imports.
```
import { RouterModule } from '@angular/router';
```

## Configuration

```
@NgModule({
  imports: [
    BrowserModule,
    FormsModule,
    RouterModule.forRoot([
      { path: 'hero/:id', component: HeroDetailComponent },
      { path: 'crisis-center', component: CrisisListComponent },
      {
        path: 'heroes',
        component: HeroListComponent,
        data: {
          title: 'Heroes List'
        }
      },
      { path: '', component: HomeComponent },
      { path: '**', component: PageNotFoundComponent }
    ])
  ],
  declarations: [
    AppComponent,
    HeroListComponent,
    HeroDetailComponent,
    CrisisListComponent,
    PageNotFoundComponent
  ],
  bootstrap: [ AppComponent ]
})
export class AppModule {
}
```

- 위 코드는 루트 모듈에 라우팅 모듈을 셋업했기 때문에, forRoot 를 사용했음. (feature module로 썼다면 forChild겠지)
- path는 /로 시작하지 않는다.
- 위 path 중 hero/:id 는 파라미터 토큰이다. 예를 들어 /hero/42 라면, id 파라미터의 값은 42다. heroDetailComponent는 이 값을 이용해 특정 hero의 정보를 얻을 수 있을 것이다.

- 비어있는 path 는 기본 path에 대응한다. (루트?)
- ** 패스는 와일드카드에 해당한다. 즉 아무것도 매칭되지 않았을 경우에 노출할 경로를 표시한다(404 같은 경우에 유용할듯)
- 라우팅은 기본적으로, 먼저 매칭되는 쪽으로 이동하는것이 룰이기 때문에 ** 가 404에 이용될 수 있다.

## Router Outlet
라우터가 현재 URL에 맞는 설정 정보를 찾았다면(path), routerOutlet 태그 안에 필요한 정보를 위치시킬 것이다.
(위 코드에서, /heroes 로 접근했다면 <router-outlet></router-outlet> 안에 HeroListComponent 를 표시할 것이다)

## Router Links
a 태그에 routerLink 디렉티브를 사용해 원하는 경로로 routring 할 수 있다.
RouterLinkActive 디렉티브를 사용해 해당 경로로 이동했을 경우, 특정 클래스를 활성화시킬 수 있다.


## Router State
정상적으로 네비게이션이 수행될 때마다, 라우터는 현재 라우터의 상태를 나타내는 ActivatedRoute 오브젝트의 트리를 구성한다. 언제든 Router 서비스와 routerState 프로퍼티를 통해 RouterState 에 접근할 수 있다.

# 심플 코드 블라블라
- 몇가지 요소 간 페이지 이동, 수정 등등 작업이 이루어 지는 서비스의 코드.
- 코드를 보면서 설명을 보면 이해가 된다.

대략

- 어플리케이션의 규모나 개발자 취향에 따라 라우팅 모듈을 따로 만들지, 루트 모듈에 넣을지 정할 수 있음.
- 라우팅 모듈을 별도의 featureModule에 넣을 경우, featureModule 과 동일하게 forChild로 초기화가 필요함.
- hero/:id 처럼 파라미터가 올 경우, 컴포넌트는 어떻게 이 값을 얻을 수 있냐면, ActivatedRoute를 사용할 수 있기 때문이다.
```
ngOnInit() {
  this.route.params.forEach((params: Params) => {
     let id = +params['id']; // (+) converts string 'id' to a number
     this.service.getHero(id).then(hero => this.hero = hero);
   });
}
```
이 경우, param은 Observable 오브젝트로부터 얻어오는데, 이는 앱이 동작하는 동안  route param이 변할 수 있다는 것을 암시한다. 
특정 파라미터를 받은 디테일 페이지(?) 로 갔다가 이전 페이지로 갔다가 다시 돌아올 경우, 컴포넌트를 재사용할 수 있어야 좋은데 매번 다시 만드니까 비효율적이라서 재사용하면 좋은데

이 때 snapshot을 쓰면 그게 됨

```
ngOnInit() {
  // (+) converts string 'id' to a number
  let id = +this.route.snapshot.params['id'];
  this.service.getHero(id).then(hero => this.hero = hero);
}
```

또, 만약 back 버튼 등으로 목록 페이지로 이동한 상태에서 최근에 접근한 리스트를 표시하고 싶다거나 할 때에
```
gotoHeroes() {
  let heroId = this.hero ? this.hero.id : null;
  // Pass along the hero id if available
  // so that the HeroList component can select that hero.
  this.router.navigate(['/heroes', { id: heroId, foo: 'foo' }]);
}
```
위와 같이 파라미터값을 넘기는 것이 가능함. 이렇게 넘어간 값을 주소 표시줄에 아래와 같이 노출되는데
**localhost:3000/heroes;id=15;foo=foo**
이것은 Matrix URL Notation 으로 생소해 보이고 표준은 아니지만, 많이 쓰인다.(Router 도 이걸 사용)

##