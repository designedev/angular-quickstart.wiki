``# Template Syntax

- 앵귤러 앱은 사용자가 경험하는 요소들(보고, 수행할 수 있는 것들)을 컴포넌트 클래스 인스턴스 간의 상호작용으로 관리한다.
- 앵귤러에서, 컴포넌트는 컨트롤러/뷰 모델의 역할을 수행하며, 템플릿은 뷰를 담당한다.

템플릿 신택스에는 아래와 같은 요소들이 있다.(엄청많음)
* HTML
* Interpolation
* Template expressions
* Template statements
* Binding syntax
* Property binding
* Attribute, class, and style bindings
* Event binding
* Two-way data binding
* Two-way data binding with NgModel
* Built-in directives
* NgClass
* NgStyle
- NgIf
- NgSwitch
- NgFor
* * and <template>
* Template reference variables
* Input and output properties
* Template expression operators
    pipe
    safe navigation operator (?.)


## HTML
- 우리가 아는 HTML.

## Interpolation.
- 중괄호 두 개로 감싼 표현식. 보통 이 사이에 Component Property 가 들어가게 됨. 수식이나 컴포넌트에서 정의된 메소드도 사용 가능. 앵귤러는 정의된 식의 결과를 string형태로 변환하고, 리터럴 스트링과 결합하여 element나 directive property 로 표현한다.

## Template Expression.
- template expression(템플릿 표현식으로 부르겠음) 은 값을 생성한다.앵귤러는 표현식을 계산해서 결과를 목표가 되는 요소(HTML엘리먼트, 컴포넌트, 디렉티브 등)에 할당한다.
- 자바스크립트 표현식과 비슷하지만 전부 같은 것은 아님.
- 문제를 일으킬 수 있는 자바스크립트 표현식은 작성이 제한됨. 예를 들면  '=', '+=', '-=', 혹은 'new', ';', ',', '++', '--' 와 같은 표현식들.
- 비트 연산자 | 와 & 를 지원하지 않고, 템플릿 표현식 연산자인 | , ? 를 지원함.

### Expression context.
- 템플릿 표현식은 글로벌 네임스페이스를 참조할 수 없다. (window, document 같은)
- Expression context 형식적으로 바인딩된 값들의 소스인 컴포넌트 인스턴스다.

### Expression guidelines.
- 가시적인 사이드 이펙트가 없어야 함.
- 빨리 실행되어야 함.
- 간결해야 함.
- 멱등성을 유지해야 함.(동일한 표현식을 사용하면 동일한 결과가 리턴되어야 함)

## Template statements.
- template statement는 바인딩 요소(엘리먼트,컴포넌트,디렉티브 등)에서 발생하는 이벤트에 반응한다.
- 사이드 이펙트가 있는데, 애플리케이션 상태를 사용자 입력으로 변경하는 방법이다.그러지 않으면 이벤트에 대응할 수 없다.
- 이벤트 대응은 단방향 데이터 플로우의 또다른 측면이다. 우리는 이벤트 루프 중에 아무 것이나 바꿀 수 있다.
- 템플릿 표현식과 다르게 '=', ';', ',' 를 지원한다. 하지만 이를 제외한 것들은 템플릿 표현식과 마찬가지로 사용할 수 없다.

### Stetement context.
- stetement context 안의 데이터에만 접근이 가능 - 보통은 바인딩된 컴포넌트 인스턴스.
- statement context 는 컴포넌트 외의 구성요소를 포함할 수 있음. template reference variable도 그중 하나.

## Binding Syntax: An Overview.
- 사용자들이 데이터를 사용하는 방법에 대해 설명(단방향, 양방향)
- 인터폴레이션 이외의 바인딩은 등호 왼쪽에 타겟 이름을 가진다. 타겟에 대해 알기 위해서는 아래에 좀 더 봐야함.

### a new mental model.
- 커스텀 마크업을 통해 HTML문법을 확장할 수 있는데, 이걸 HTML플러스라고 부른다. 이름은 HTML plus 지만 기존에 쓰던 HTML과는 확연히 다른 부분이 있다. 새로운 개념적 모델이 필요하다.
- 보통은 HTML문법에 따라 코드를 작성하고, 엘리먼트를 수정하는 식으로 마크업을 구성해 나간다.
- 근데 이제 압축된 HTML엘리먼트를 만들어서 마치 네이티브 HTML 인 것처럼 보이게 만드는 법을 배우게 될것임. 아래와 같다.
```
<hero-detail></hero-detail>
```

- 아래의 코드를 보자.
```
<button [disabled]="isUnchanged">Save</button>
```
- 그냥 딱 보면 isUnchanged의 값에 따라 버튼의 disabled attribute값을 바꿔주는거구나 하고 생각하지만, 사실 그게 아니다.
- 데이터 바인딩을 통한 작업은 attribute 를 조작하는 과정이 아니라, DOM element, component, directive의 property 를 조작하는 작업이다.
- HTML attribute 와 DOM property의 차이를 이해하는 것은 앵귤러 바인딩을 이해하기 위해 필수적이다.
- 중요한 건 다음과 같다. "attribute는 DOM property를 초기화하고 끝이다. property값은 바꿀 수 있지만, attribute값은 그럴 수 없다.
- 예를 들면 다음과 같다. <input type="text" value="bob">이라는 코드는 value property가 bob으로 초기화된 DOM 노드를 생성한다.
사용자가 이 인풋 박스의 값을 sally로 바꾼다고 치자. value property는 sally로 바뀌지만, attribute는 bob 인 상태 그대로 있다. input.getAttribute('value') 해 보면 안다.
- HTML attribute value는 초기 값을 명시하고, DOM property value는 현재 값을 나타낸다.
- disabled attribute는 좀 특이한데, 버튼 요소의 disabled property는 처음에는 false인 상태다. 만약 disabled attribute를 추가하면, 버튼은 disabled property를 true로 바꾸고 disabled 상태가 된다.
- disabled는 이 값이 있느냐 없느냐에 따라 상태가 바뀐다. disabled의 값은 중요하지 않다. 이때문에 disabled="false"라는 코드를 적어도 disabled 상태가 풀리지 않는 것이다.

** HTML attribute 와 DOM property는 이름이 같더라도 사실 같은 게 아니다. **

** 템플릿 바인딩은 attribute가 아니라 property,event 와 연계되어 동작한다. **

```
앵귤러에서 attribute의 유일한 역할은 엘리먼트와 디렉티브 상태값을 초기화하는것이다. 데이터 바인딩이 수행될때에는 앞에서 말한 엘리먼트,디렉티브 상태값들과 상호작용한다. 사실상 attribute는 사라진다.
```

## Binding targets.
데이터 바인딩의 타겟은 DOM안에 있는 무언가임. 바인딩 타입에 따라, 타겟은 엘리먼트|컴포넌트|디렉티브 프로퍼티, 혹은 이벤트 아니면 드물게 어트리뷰트 이름이 될 수 있음. 

## Property binding.
뷰 엘리먼트의 값을 템플릿 표현식의 결과값으로 세팅하고 싶을 때 프로퍼티 바인딩을 사용함.
가장 흔한 프로퍼티 바인딩은 엘리먼트 프로퍼티를 컴포넌트 프로퍼티 값으로 세팅하는건데, 아래 예제와 같음.
```
<img [src]="heroImageUrl">
```
다른 예제는 위에서도 나왔던건데 한번 더 보자.
```
<button [disabled]="isUnchanged">
```
아래 코드는 디렉티브 프로퍼티를 세팅하는 코드다
```
<div [ngClass]="classes">[ngClass] binding to the classes property</div>
```
커스텀 컴포넌트의 모델 프로퍼티값을 세팅할 수도 있다. (이건 부모-자식 컴포넌트간에 소통할 수 있는 좋은 방법이다)
```
<hero-detail [hero]="currentHero"></hero-detail>
```

### 단방향
- 프로퍼티 바인딩을 데이터를 가져오는 데 사용할 수 없다. 세팅만 가능하다.
- 프로퍼티 바인딩을 타겟 엘리먼트의 메소드를 호출하는 데 사용할 수 없다.
- 엘리먼트가 이벤트를 발생시키면, 이벤트 바인딩으로 탐지할 수 있다.
- 타겟 엘리먼트의 프로퍼티를 읽거나 메소드 중 하나를 반드시 호출해야 한다면, 다른 방법을 쓸 수 있다. viewChild와 contentChild API를 참조하자.

### 바인딩 타겟
- []로 묶인 부분으로 타겟 프로퍼티를 인식한다.
- 아니면 bind- 접두어로 대체해서 고전적인 방식으로 사용할 수도 있다.
```
<img [src]="heroImageUrl">
<img bind-src="heroImageUrl">
```
- 타겟 이름은 항상 프로퍼티의 이름이다. 다른 어떤 것의 이름으로 표시되더라도 말이다. 예를 들어, src 는 어트리뷰트의 이름처럼 보이지만 아니다. 이건 이미지 엘리먼트의 프로퍼티 이름이다.

- 엘리먼트 프로퍼티는 보다 일반적인 대상이 될 수 있지만, 앵귤러는 우선적으로 알려진 디렉티브의 이름 중에서 동일한 것이 존재하는지 찾는다. 예를 들어
```
<div [ngClass]="classes">[ngClass] binding to the classes property</div>
```

- 타겟으로 지정된 이름을 찾지 못하면(디렉티브 or 엘리먼트), unknown directive 오류가 발생한다.

### 사이드 이펙트
- 위의 사이드 이펙트와 동일.

### 적절한 타입 반환
- 템플릿 표현식 평가 결과에 따라 적절한 타입을 반환해 준다. 결과가 문자열이라면 string, 숫자라면 number. 오브젝트면 오브젝트.

### 대괄호(bracket,[]) 를 잊지 말자.

### 일화성 문자열 초기화.
아래처럼 문자열을 바인딩해서 사용할 수 있음.
```
<hero-detail prefix="blah blah" [hero]="currentHero"></hero-detail>
```
위 코드에서 prefix 는 1회성으로 초기화되고 끝나지만 hero는 여전히 바인딩됨

### 프로퍼티 바인딩을 쓸 것인가, 인터폴레이션을 쓸 것인가?
- 내부적으로 앵귤러는 인터폴레이션을 적절한 프로퍼티 바인딩으로 변환한다. 자연스럽게 쓸 수 있는 방식을 선택해서 써라.

### Content security
- XSS 의 위험이 있는 컨텐츠가 있다고 가정하자. 앵귤러는 이런 HTML에 대해 경고해준다. sanitize 한 뒤에 화면에 출력한다. 인터폴레이션 or 프로퍼티 바인딩 둘 다 HTML코드에서 스크립트가 동작하도록 하지 않는다.

## 어트리뷰트, 클래스, 스타일 바인딩.
- 할 수 있다.

### 어트리뷰트 바인딩
- 할 수는 있는데 예외적임. 어트리뷰트를 생성하고 설정하는 유일한 바인딩이다. 바인드 할 엘리먼트 프로퍼티가 없는 경우에만 써야 한다.
```
<tr><td colspan = "{{1+1}}">is it works?</td></tr>
```
이런 건 안 되고, 아래와 같이 써야 함.
```
<tr><td [attr.colspan] = "1+1">is it works?</td></tr>
```
클래스 바인딩이나, 토글도 가능하다. 스타일 바인딩도 가능.


## 이벤트 바인딩
괄호 안에 있는 이름이 이벤트를 정의함. (예를 들면 (click)은 클릭이벤트)
고전적인 방법으로, on-click 과 같은 방법도 가능함. 이벤트 이름 역시 먼저 디렉티브 중에 있는지 찾게 됨.


-- 이하 내용은 특별한 내용이 없는듯.

## ngFor의 trackby
대규모 리스트를 제어할 때, 리스트의 내용이 변경되는 경우에 앵귤러는 기존 리스트의 DOM을 모두 제거하고, 새로운 DOM 리스트를 생성한다.
트래킹 펑션을 정의해 주면, 업데이트된 항목만 갱신할 수 있게 됨. 아래와 같이.

```
trackByHeroes(index: number, hero: Hero) {return hero.id}
<div *ngFor="let hero of heroes; trackBy: trackByHeroes">({{hero.id}}) {{hero.name}}</div>
```

### *과 템플릿
- * 는 HTML 레이아웃을 변경하는 디렉티브를 쉽게 읽고 쓸 수 있게 해 주는 syntatic sugar다. NgFor, NgId, NgSwitch 는 <template> 태그로 래핑된 요소를 추가하거나 제거한다.

