# Attribute Directive

attribute directive는 DOM element 의 형태나 동작을 변경한다.

## Directive Overview

앵귤러에는 3가지 종류의 directive가 존재하는데,

1. Components - 템플릿을 가지는 directive
2. Structural directives - DOM element를 추가/삭제하여 DOM 레이아웃을 변경하는 directive
3. **Attribute directives - element의 형태나 동작을 수정하는 directive <- 우리가 볼거**

Component 는 셋 중에 가장 흔한 directive다. 퀵스타트에서 이미 본 적이 있다. [링크](https://angular.io/docs/ts/latest/quickstart.html#!#root-component)

Structural Directive 는 view의 구조를 바꾼다. Template Syntax에서 NgFor와 NgIf를 봤었다.

Attribute Directive는 element 의 attribute처럼 쓰인다. 예를 들면, Template Syntax 페이지에서 볼 수 있는 내장형 directive인 NgStyle은 동시에 몇 가지 element style 을 변경할 수 있다.

## Build a simple attribute directive
Attribute directive는 selector 를 포함하는 @Directive annotation을 가지는 클래스를 필요로 한다.

controller class에는 필요한 directive 동작을 구현한다.

**다 한글로 쓰겠음**

이 부분에서는, 사용자가 엘리먼트에 hover 상태(마우스를 올려둔 상태) 에서 백그라운드 컬러가 변하는 디렉티브를 만들어 본다.

**엄밀히 말하면 백그라운드 컬러만 변경하는데는 디렉티브가 필요하지 않다. 스타일 바인딩은 아래와 같이 스타일을 지정할 수 있다.**
```
<p [style.background]="'lime'">I am green with envy!</p>
```
요렇게. 간단한 예로, 이 코드는 어트리뷰트 디렉티브가 어떻게 동작하는지를 보여줄 것이다.

## Write the directive code
코드를 보자.
```
import { Directive, ElementRef, Input, Renderer } from '@angular/core';
@Directive({ selector: '[myHighlight]' })
export class HighlightDirective {
    constructor(el: ElementRef, renderer: Renderer) {
       renderer.setElementStyle(el.nativeElement, 'backgroundColor', 'yellow');
    }
}
```
중요한 부분이 몇 가지 있다.

1. Directive는 @Directive 데코레이터의 기능을 제공한다.
2. ElementRef 는 디렉티브의 생성자에 인젝트되어 코드로 하여금 DOM 엘리먼트에 접근할 수 있게 해 준다.
3. Input 은 binding expression 에서 directive로 데이터가 이동할 수 있게 해 준다.
4. Render 는 코드가 DOM 엘리먼트의 스타일을 변경할 수 있도록 해 준다.

다음으로, @Directive 데코레이터는 configuration object 안에 있는 directive metadata를 argument 처럼 포함한다.

@Directive 는 템플릿 내의 directive와 연결되어 있는 HTML을 인식하기 위한 CSS selector를 필요로 한다. 이 CSS selector는 [] 안에 들어 있는데, 여기에서는 [myHighlight] 다. 앵귤러는 템플릿 내의 모든 myHighlight라는 attribute이름을 가진 엘리먼트에 대해 작동할 것이다.

- 왜 highlight가 아니고 myHighlight냐?
    - prefix 를 붙여주는 것이 표준 HTML 어트리뷰트와 충돌을 일으킬 우려가 적고, 써드파티 디렉티브와도 문제를 일으킬 확률이 낮기 떄문이다.
    - 다만 ng로 시작하는 prefix는 앵귤러와 충돌을 일으킬 수 있으니 쓰지 말자. 여기서는 my를 썼다.이렇게 하면 자신이 만든 directive라고 구별하기도 쉬워진다.

## Apply the attribute directive
새로운 HighlightDirevtive 를 사용하기 위해, p 태그를 가지는 엘리먼트에 이 디렉티브를 적용해 보자.
app.module.ts 에 생성된 디렉티브를 import하고, 적당한 템플릿에 코드를 추가하자.
그럼 적용이 된다.

## Respond to user-initiated events
먼저 만든 코드는 엘리먼트 색상을 바꾸는 간단한 코드였다. 이번에 할 것은 사용자가 hover 이벤트를 발생시킬 때 색깔을 바꿀 것이다.
필요한 건 두 가지인데,
1. 사용자가 해당 엘리먼트에서 hover이벤트를 발생시키는지 알아내는 것
2. 위 이벤트를 탐지했을 때 색깔을 바꾸고, 이벤트가 사라졌을 때 다시 되돌리는 것
- 이 작업을 하기 위해, @HostListener 데코레이터를 메소드에 적용해서 해당 이벤트가 발생할 때 메소드를 실행시킬 수 있다.
```
@HostListener('mouseenter') onMouseEnter() {
/* . . . */
}

@HostListener('mouseleave') onMouseLeave() {
/* . . . */
}
```
@HostListener 데코레이터는 어트리뷰트 디렉티브를 호스팅(?) 할 수 있는 DOM 엘리먼트(여기에서는 <p>)를 가리킨다.
호스트 DOM 엘리먼트를 직접 조작해서 이벤트 리스너를 추가할 수도 있지만, 이와 같은 방식에는 세 가지 문제점이 따른다.
1. 리스너를 정확하게 사용해야 한다.
2. 메모리 릭을 방지하기 위해, 디렉티브가 사라질 때 반드시 이벤트도 분리(detach) 되어야 한다.
3. DOM API와 직접 통신하는 것은 최적의 방법이 아니다.

이제 위의 코드를 채워넣어 보자.
```
  @HostListener('mouseenter') onMouseEnter() {
    this.highlight('yellow');
  }

  @HostListener('mouseleave') onMouseLeave() {
    this.highlight(null);
  }

  private highlight(color: string) {
    this.renderer.setElementStyle(this.el.nativeElement, 'backgroundColor', color);
  }
```

private 지역변수인 el을 통해 색상을 변경하는 헬퍼 메소드에 기능을 위임한다는 것을 알 수 있다. 그 다음에는, 생성자를 수정하여 이 변수에 접근할 수 있도록 한다.

변경된 전체 코드는 다음과 같다.
```
import { Directive, ElementRef, HostListener, Input, Renderer } from '@angular/core';
@Directive({
  selector: '[myHighlight]'
})
export class HighlightDirective {
  constructor(private el: ElementRef, private renderer: Renderer) { }
  @HostListener('mouseenter') onMouseEnter() {
    this.highlight('yellow');
  }
  @HostListener('mouseleave') onMouseLeave() {
    this.highlight(null);
  }
  private highlight(color: string) {
    this.renderer.setElementStyle(this.el.nativeElement, 'backgroundColor', color);
  }
}
```

![](https://angular.io/resources/images/devguide/attribute-directives/highlight-directive-anim.gif)

## Pass values into the directive using data binding
위 코드에서, 색깔 명은 하드코딩되어 있다. 이건 유연하지 못하다. 더 좋은 방법은 외부에서 색깔을 바인딩해서 사용하는 방법인데, 대략 아래와 같다.
```
<p [myHighlight]="color">Highlight me!</p>
```

이걸 적용한 코드는 아래와 같다.
```
export class HighlightDirective {
  private _defaultColor = 'red';

  constructor(private el: ElementRef, private renderer: Renderer) { }

  @Input('myHighlight') highlightColor: string;

  @HostListener('mouseenter') onMouseEnter() {
    this.highlight(this.highlightColor || this._defaultColor);
  }
  @HostListener('mouseleave') onMouseLeave() {
    this.highlight(null);
  }

  private highlight(color: string) {
    this.renderer.setElementStyle(this.el.nativeElement, 'backgroundColor', color);
  }
}
```

아래 코드처럼, 바인드되는 어트리뷰트 이름과 실제 사용할 프로퍼티 이름을 다르게 지정할 수도 있다(alias)
```
@Input('myHighlight') highlightColor: string;
```
그런데 이렇게 하면 실제 얻어오는 이름과 쓰기 위한 이름이 분리되기 때문에, 다음과 같이 동일한 이름으로 사용할 수도 있다.
```
@Input() myhighlight: string;
```

이제, color 값을 바꿔주기 위해 아래와 같이 코드를 작성한다.
```
<h1>My First Attribute Directive</h1>
<h4>Pick a highlight color</h4>
<div>
  <input type="radio" name="colors" (click)="color='lightgreen'">Green
  <input type="radio" name="colors" (click)="color='yellow'">Yellow
  <input type="radio" name="colors" (click)="color='cyan'">Cyan
</div>
<p [myHighlight]="color">Highlight me!</p>
```
그럼 아래와 같이 동작함.

![](https://angular.io/resources/images/devguide/attribute-directives/highlight-directive-v2-anim.gif)

**color property는 정의한 적이 없는데 어떻게 생긴걸까?**
AppComponent 런타임 시점에 앵귤러가 동적으로 생성해준다. 편하지만 암묵적 기능이라 혼란스러울 수 있는데, 이를 피하기 위해 명시적으로 선언해 주는 것도 좋다.

## Bind to a second property

지금까지의 코드는 변경 가능한 하나의 프로퍼티만 갖고 있었다. 실제 코드에서는 더 많이 필요할 때가 있다.

기본 색상을 변경할 수 있도록 수정해 보자.

먼저, 두 번째 input 프로퍼티를 만든다.

```
@Input() set defaultColor(colorName: string){
  this._defaultColor = colorName || this._defaultColor;
}
```
defaultColor 프로퍼티는 하드코딩된 _defaultColor 를 오버라이드하는 기능을 갖는다. 따라서 getter는 필요가 없다.
이미 사용하고 있는 방식처럼, 동일하게 바인딩할 수 있다.

컴포넌트도 디렉티브라는 것을 명심하자. 아래와 같이 문자열화 한 값들을 사용해 원하는 만큼 컴포넌트 프로퍼티 바인딩을 사용할 수 있다.
```
// 이 코드처럼 사용할 수 있다. <my-component [a]="'a'" [b]="'b'" [c]="'c'"><my-component>
// 그래서 원래 코드는 아래처럼 사용할 수 있다.
<p [myHighlight]="color" [defaultColor]="'violet'">
  Highlight me too!
</p>
```

![](https://angular.io/resources/images/devguide/attribute-directives/highlight-directive-final-anim.gif)

지금까지

- HTML 엘리먼트로 하여금 특정한 동작을 하게 하는 간단한 attribute directive를 만들었다.
- 그걸 템플릿 안에서 사용했다.
- 특정 이벤트에 반응해 동작을 변경하는 기능을 만들었다.
- 값을 attribute directive에 전달하기 위해 바인딩을 사용해 보았다.

# 부록: input properties

위 코드에서, highlightColor 는 HighlightDirective 의 input property이다.

예전에도 프로퍼티 바인딩을 보았을테지만 그 때는 declare 하지 않았을 것이다. 근데 지금은 왜 하는걸까?

앵귤러는 바인딩 소스와 타겟 사이에 작지만 분명한 차이를 만들어 놓았다.

예전의 바인딩에서, 디렉티브나 컴포넌트 프로퍼티는 바인딩 **소스** 였다.  즉 표현식의 등호 오른쪽에 위치한다.

대괄호로 묶이거나, 등호 왼쪽에 위치하는 프로퍼티는 **타겟** 이 된다.

- [myHighlight]="color" 에서 color는 바인딩 **소스** 다. 이건 declaration 이 필요 없다.
- [myHighlight]="color" 에서 myHighlight 는 바인딩 **타겟** 이다. 이건 반드시 input property로 declaration 이 필요하다.

앵귤러가 타겟 프로퍼티를 다르게 다루는데는 이유가 있다. 타겟 위치에 있는 컴포넌트나 디렉티브는 보호되어야 할 필요가 있기 때문이다.

HighlightDirective 가 유명한 오픈소스에 포함되어서 대박이 났다고 가정해 보자.
몇몇 - 거의 없겠지만 - 사람들은 디렉티브의 모든 프로퍼티를 바인딩하려고 할 것이다(당신이 한두개의 프로퍼티만 타겟으로 정한 것과 관계없이)
이것은 디렉티브를 예상했던 것과 완전히 다르게 망가뜨릴 것이고, 유지보수하기 싫어질 것이다.
input declaration 은 이 디렉티브를 사용하는 사람들이 공개된 API의 프로퍼티에만 바인딩할 수 있게 해 줄 것이다.
