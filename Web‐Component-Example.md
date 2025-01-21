# web component example

## why?

- 재사용성

- 캡슐화
  - shadow dom 사용
- 표준화
  - 웹 표준 기술
- 성능 향상: 컴포넌트는 요한 경우에만 로드되고 렌더링되므로, 애플리케이션의 성능을 최적화하는 데 도움이 됩니다. 또한, 불필요한 렌더링을 피하고, 컴포넌트 단위로 상태 관리를 할 수 있어 효율적인 리소스 사용이 가능합니다.

프레임워크 독립성: 웹 컴포넌트는 Angular, React, Vue와 같은 프레임워크와 독립적으로 작동합니다. 이는 다양한 환경에서 호환성을 유지하며, 다양한 프레임워크와 통합이 용이하다는 장점을 제공합니다.

보다 나은 팀 작업: 웹 컴포넌트는 작은 독립적인 단위로 작업할 수 있어 팀 프로젝트에서 각 팀원이 특정 컴포넌트에 집중할 수 있습니다. 각 컴포넌트가 다른 사람과의 의존성을 최소화하므로 협업이 원활해집니다.

## example

```js
class CustomElement extends HTMLElement {
  //* js에서 class는 대문자로 시작되어야 함

  //* 웹컴포넌트 인스턴스가 생성될 때 호출
  //* DOM 파서가 태그를 처음 만날때 호출
  constructor() {
    super()
  }
  
  //* 컴포넌트가 DOM에 추가되었을 때 호출 = 실제로 DOM 트리가 생성됨
  //* 외부 속성에 의존하는 작업, 이벤트 리스너 등록 등을 안전하게 처리가능
  //* 랜더링 함수를 여기서 실행하는 이유 
  connectedCallback() {
    this.render()
  }
  
  //* 실제로 랜더링을 담당하는 함수
  render() {
    
    // get attribute
    const attribute = this.getAttribute(`attribute`) || 'default value' 
  
    // set inner html 
    this.innerHTML = /*html*/`
    <div>hello, world.</div>
    <div>i am 'cusotm-element'</div>
    `

    // set style
    const style = document.createElement('style')
    style.innerHTML = /*css*/`
    `
    this.appendChild(style)
  }
}

//* 브라우저에 정의한 커스텀 엘리먼트를 등록
//* `custom-element'는 tag에 들어갈 이름
//* `CustomElement`는 정의한 클래스스
customElements.define('custom-element', CustomElement);

//! 주의할것
//> 커스텀 엘리먼트의 이름(tag로 사용하는 이름)은 명확한 조건이 있음
//> 1. 모두 소문자
//> 2. 최소 2개의 단어가 `-` 로 연결되어 있어야 함
//> 3. 최소 1개의 `-`(대쉬)가 포함되어 있어야 함
//> yes: `my-component`, `button--to-up`
//>  no: `myComponent`, `buttonToUp`, `hero`
```

## with shadom DOM

```js
class CustomElement extends HTMLElement {

  constructor() {
    super()
    //> 쉐도우 돔 생성
    this.attachShadow({mode: 'open'})
  }

  connectedCallback() {
    this.render()
  }
  
  render() {
    
    // get attribute
    const attribute = this.getAttribute(`attribute`) || 'default value' 
  
    // set inner html
    //* shadow dom에 요소를 추가하기
    this.shadowRoot.innerHTML = /*html*/`
    <div>hello, world.</div>
    <div>i am 'cusotm-element'</div>
    `

    // set style
    const style = document.createElement('style')
    style.innerHTML = /*css*/`
    `
    //* style을 shadow에 넣기
    this.shadowRoot.appendChild(style)
  }
}

// 브라우저에 정의한 커스텀 엘리먼트를 등록
customElements.define('custom-element', CustomElement);
```
