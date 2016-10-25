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

