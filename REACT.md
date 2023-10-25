### 01.등장배경
리액트의 등장 이전에도 프론트엔드 단에 수 많은 라이브러리/프레임워크가 존재했다.(jQuery, Vue.js, Angular.js 등) 제이쿼리의 경우, 여러 종류의 웹브라우저들마다 자바스크립트를 불러오는 방식이 달라 어려웠던 점을 해결해주었다. 브라우저들 간에 통일성을 가지도록 도와주면서 큰 인기를 끌었었다.
시간이 흐르면서 web app의 크기가 커지자, 자바스크립트 파일이 넘쳐나면서 통제가 어려워졌고, 이를 효율적으로 관리하기 위해 backbone.js 같은 라이브러리가 등장하면서 자바스크립트 파일의 조직적 관리가 용이해졌다. 그러면서 HTML, CSS, Javascript에서 자바스크립트의 중요성이 점점 더 커지기 시작했고, 그러면서 Single Page Application이 등장했다.



### 02.REACT의 특징
선언적 (Declarative)이다
👉🏻 리액트는 대화형 UI를 작성하기에 유리하다. 데이터가 변경되었을 때 효율적으로 렌더링을 수행할 수 있도록 한다.
컴포넌트 기반(Component-based)이다
👉🏻 캡슐화된 컴포넌트가 스스로 상태를 관리하고 복잡한 UI도 효과적으로 구성할 수 있음
한 번 배워서 어디에서나 사용하기(Learn Once, Write Anywhere)
👉🏻 기존 소스를 불필요하게 다시 작성하지 않고 새 기능을 개발 할 수 있다. Node서버에서 랜더링을 할 수도 있고, 온라인 웹에서도 사용 가능하다. RN(React Native)을 쓰면 모바일 앱도 만들 수 있다.



### 03.REACT의 작동원리
Virtual DOM 을 사용하여 UI를 빠르게 랜더링한다
이 virtual DOM은 또한 이전 UI 상태를 메모리에 유지해서, 변경될 UI의 최소 집합을 계산하는 로직을 포함하는데 이로써 좋은 성능도 낸다
단방향 데이터 흐름(Flux)를 갖는다



### 04.장단점
장점
1.React 공식 문서 가이드와 방대한 커뮤니티, 자료를 통해 쉽게 접하고 배울 수 있다.
2.Controller, directive, template, model, view 처럼 로직을 분리하는 것이 아닌, Component 하나로 관리를 한다. (이게 view 역할을 담당)
3.성능이 뛰어난 가비지 컬랙터, 메모리 관리 기능을 지원한다.
4.UI 수정과 재사용성이 좋으며, 코드 가독성을 높일 수 있다.
.5다른 framework나 라이브러리와 병행해서 사용할 수 있다. 이는 개발이 이미 완료된 프로젝트에도 적절히 녹여낼 수 있는 확장성도 포함한다.

단점
1.IE8 이하 버전은 지원하지 않는다.
2.view 이외의 기능은 직접 구현하거나 라이브러리를 사용해서 구현해야 하기에 javascript 배경지식이 필수 선행이다.
3.데이터 모델링, 라우팅, Ajax 등 기능 지원이 안된다.
4.(치명적) 로딩시간이 길다.
5.웹의 궁극적 지향점과는 다소 동떨어져있다.
a. 웹의 핵심: 모든 것을 streaming하며, 페이지들은 HTML 태그들을 내포하고 가벼운 response만 브라우징한다.
b. 리액트: 사이트에 필요한 자바스크립트를 처음에는 공백 페이지를 띄우며 다운로드 한다. 한번 다운로드 한 이후에는 다시 리소스를 다운하지 않아도 되지만, 처음 보이는 것이 없다는 것이 streaming 과의 차이이다.



### REFERENCE
React [공식 문서](https://ko.reactjs.org/)
안경잡이개발자, [코드팬을 이용한 React 개발환경 구축하기](https://ndb796.tistory.com/203?category=1029507)
Choi su min, [리액트 단점, 사용하면 안되는 이유](https://sumini.dev/trans/000-stop-using-react/)
생활코딩, [React-4 npm을 이용해서 create react app 설치](https://www.youtube.com/watch?v=nvRlr_qPfBc&list=PLuHgQVnccGMCRv6f8H9K5Xwsdyg4sFSdi&index=6)
벨로퍼트와 함께하는 모던 리액트, [1.리액트는 어쩌다 만들어졌을까?](https://react.vlpt.us/basic/01-concept.html)