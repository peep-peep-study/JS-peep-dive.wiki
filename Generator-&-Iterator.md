> Q. Well-formed iterator에 대해 설명해주세요.

A. 이터러블 프로토콜을 만족하고, 대상의 [Symbol.iterator] 가 이터레이터 프로토콜을 만족하는 객체를 반환하면 Well-formed Iterable 이라고 할 수 있습니다.
반드시 이터레이션 프로토콜을 만족해야할 (iterable이면서 iterator일) 필요는 없습니다.

> Q. Well-formed iterator와 Generator간의 차이점이 있을까요?

A. Generator는 [Symbol.iterator] 가 이터레이터 프로토콜을 만족하는 자기 자신을 반환한다는 점에서 의미있는 순회가 가능한 Well-formed iterator라고 할 수 있습니다. Generator는 Well-formed iterator에 속하는 개념입니다.

> Q. 다음의 코드에서는 무엇이 출력될까요?

```js
function* generatorFunc() {
  yield 1;
  return 2;
  yield 3;
}

const a = generatorFunc();

let next;

while (!(next = a.next()).done) {
   console.log(next.value);
}
```

A. 1이 출력됩니다. 2가 리턴되기 전까지의 값만 출력하므로 1만 출력되는 코드입니다.

> Q. 제너레이터로 무엇을 할 수 있나요?

A. 무한스크롤과 yield를 활용하여 async await를 구현할 수 있습니다.

> Q. 이터러블이 무엇인가요?

A. 이터러블 프로토콜을 준수한 객체를 이터러블이라 합니다. 이터러블 프로토콜이란, Symbol.iterator를 프로퍼티 키로 사용한 메서드가 있거나, 그런 메서드를 상속 받았고 이 메서드를 호출했을 때 이터레이터를 반환하는 규약입니다. JS에는 배열, string, Map, Set, DOM collection 등 built-in 이터러블이 존재합니다. 이터러블은 es6 이후에 도입되었고, 각각의 이터러블은 for...of 문, 객체 비구조화 할당, 스프레드 문법을 적용할 수 있습니다.

> Q. 이터러블을 어떻게 활용할 수 있을까요?

A. 이터러블은 지연 평가를 사용할 수 있습니다. 어떤 로직에 의해서 이터러블의 next 메서드가 호출될 때 데이터가 생성되도록 구현하면 미리 메모리를 할당하지 않고 필요한 데이터를 필요한 순간에 생성할 수 있습니다. 또는 무한 수열 등을 표현할 때도 편리합니다. next 메서드의 반환값에서 done 프로퍼티를 항상 false로 지정하면 next 메서드를 게속 호출할 수 있습니다.

> Q. foreach, for..of, for..in의 차이는 무엇일까요?

A. 
- forEach : 순회를 중단할 수 없다. forEach에 넘겨진 callback 함수는 break와 continue를 사용할 수 없기 때문이다.
- for..of : 반복 가능한 객체 한정 사용하능하다. (iterable), value를 이용한다.
- for..in : 열거 가능한 속성들을 순회할 수 있도록 해준다. 순서가 보장되지 않는다. key를 이용한다.

> Q. iterable과 iterator에 대해서 설명해주세요.

A. 둘은 모두 iteration protocol이 제안하는 방식을 따르는 특정한 객체를 의미.
iterable protocol을 따르면 iterable이 되고 iterator protocol을 따르면 iterator가 됨.
- iterable protocol: 
@https://github.com/iterator 매서드를 가진 객체를 의미
이 매서드는 [Symbol.iterator]를 정의해서 만들 수 있다.
즉 iterable은 for…of 문법 등을 통해서 객체를 순회할 때 그 방식을 정의하거나 커스텀하는 것이다.
내장 iterable의 예시로는 문자열, 배열, 맵, 셋 등이 있고 내장 문법 중 iterable을 대상으로 하는 것들에는 for…of, yield*, 배열과 인자의 확장 연산자 (spread operator), 배열 구조분해 등이 있다.
- iterator protocol: 
연속적인 값을 생산하는 기준 방식을 정의한 객체를 의미한다.
이를 달성하기 위해서 IteratorResult를 따른 객체를 반환하는 next 매서드를 정의하면 된다. ⇒ well-formed iterator
반환하는 객체에는 done, value가 있을 수 있다
이 매서드는 return 할 수도 있지만 throw할 수 도 있다.
iterator를 iterable하게 만드려면 symbol.iterator 매서드가 this를 반환하게 하면 된다. (iterable iterator)

> Q. 제너레이터의 특징과 작동 방식에 대해서 설명해주세요.

A. 제너레이터 함수는 객체를 순회하는 등의 방식으로 순차적으로 값을 반환하는 함수를 의미합니다.
더 자세히 구조적으로 들어가면 함수 내부의 상태 하나를 두고 while 혹은 for 문으로 반복하는데, 일반적인 함수의 작동방식과 다르게 이 문 내부에 yield라는 키워드를 배치합니다. 이 yield는 이 함수의 next 매서드가 호출되기 전까지 실행을 보류하고, next가 호출 되면 해당 yield 값을 반환합니다.
정리해보자면 상태 값을 가진 iterator를 반환하는 것과 유사합니다.
이를 통해서 무한 루프와 유사한 구조 (while(true)문)을 활용하면서 값을 생성하지만 무한루프로 인한 블로킹에 빠지지 않습니다.
하지만 이 방식의 문제점은 for loop의 사용을 조장한다는 것(선언적 프로그래밍),
그리고 굳이 이런 방식을 사용하지 않더라도 클로저와 이터레이터(혹은 여느 함수)를 사용하면 충분히 큰 차이 없이 달성할 수 있다는 점에서 엄청난 특장점을 느끼지는 못했습니다.