> Q. Async/Await의 내부 구현에 대해 아는대로 설명해주세요.

A. Async / Await은 제너레이터를 이용하여 구현되었습니다. 실제로 babel에 es5로 트랜스파일링을 적용해보면, Async 키워드는 generator로, await 키워드는 yield로 치환됩니다. 결국 async/await은 필요한 동작은 promise를 사용하고, 흐름 제어는 제너레이터를 사용한 문법입니다.

> Q. await를 사용한 async 함수와 사용하지 않은 async 함수의 차이는 뭐가 있을까요?

A. async로 선언되었지만 await를 호출하지 않는 함수는 오류가 발생했을 때 동기적으로 에러가 발생하지 않고 Promise 내부에서 reject되는 형태로 처리가 되어 함수가 끝까지 실행됩니다. 다음의 예시를 보면 이해가 좀 더 잘 될 겁니다.
```js
async function anAsyncFunc() {
    console.log(1);
    console.log(2);
    throw new Error('error')
}

anAsyncFunc();
console.log(3);
```
이러면 3은 출력되지 않는 거 아닌가라고 생각할 수 있지만 멀쩡하게 `1, 2, 3`이 모두 출력됩니다.

> Q. async await 는 가독성 말고 어떤 장점이 있을까요?

A. 에러는 호출자 방향으로 전파되어 호출자가 명확해여 에러를 처리할 수 있다. 콜백 함수를 인수로 전달받는 비동기 함수와는 달리 프로미스를 반환하는 비동기 함수는 명시적으로 호출할 수 있기 때문에 호출자가 명확하여 try catch문이나 Promise의 catch 후속 메서드를 통해 에러를 처리할 수 있다. 디버깅이 쉽다. 에러가 난 곳을 바로 확인이 가능하다.

> Q. async/await 방식이 콜백 패턴을 사용하는 비동기 방식과 비교해서 장점이 무엇이 있나요? 그 장점을 가지는 이유는 무엇인가요?

A. 동기 코드처럼 사용할 수 있습니다. 이로 인한 가장 큰 이점은 try catch문을 사용해서 동기 코드처럼 에러 처리를 할 수 있다는 것입니다. 프로미스 등의 콜백 패턴을 사용하면 콜백 호출자는 이미 콜스택에서 실행되고 제거된 상태라 에러가 상위 컨텍스트로 전파되지 않아서 에러 처리가 상대적으로 어렵습니다.

> Q. 단점은 없을까요?

A. 비동기 코드가 서로 독립적이라면 굳이 async/await를 사용할 필요가 없습니다. async/await 방식은 async 함수 내에서 다음 await를 만나면 기다렸다가 다음 코드를 실행합니다. 이는 기다리는 시간을 유발하므로 Promise.all 등의 메서드를 사용하는 것이 성능에 더 좋습니다. 또 다른 단점은 await은 반드시 async 함수 내부에서 사용할 수 있다는 점입니다. 이 때문에 async가 전파되는 양상이 생길 수 있는데, 이럴 때는 Promise의 후속 처리 메서드를 사용해도 좋습니다.

> Q. async함수는 왜 promise를 반환할까요?

A. async함수는 항상 promise를 반환합니다. 이유는 promise를 반환하는 것이 비동기 작업의 완료를 보고하는 방법이기 때문입니다.
이런 이유로 async 키워드가 붙어있지 않은 함수에서 await를 사용하면 비동기 처리가 되지 않습니다.

> Q. top level await의 도입 배경과, 이를 통해서 달성할 수 있는 것을 설명해주세요.

A. top level await을 사용하면 그 모듈 전체를 하나의 async 함수로 봅니다.
이를 통해서 이 모듈 사용하는 다른 모듈에서, 불러오는 모듈의 내부의 비동기 요청이 완료된 후에 자신의 코드를 실행하도록 지연할 수 있습니다.
기존에는 이를 유사하게 달성하기 위해서 즉시실행비동기함수표현식 (IIAFE)를 통해서 promise를 반환하고, 사용처에서는 다시 이 promise에 chaining 된 then 메서드 내부에서 나머지 코드를 구현해서 사용했습니다.
top level await의 도입으로 모듈 자체를 async 함수처럼 취급하고 그 내부에서 await을 사용한 뒤 사용처에서는 이를 import 메서드(dynamic import)를 활용해서 불러옵니다.
실용적인 활용 방안으로는 런타임에 값을 평가해서 불러올 모듈을 다르게 설정할 수 있습니다.
```js
const strings = await import(`/i18n/${navigator.language}`);
```
또 모듈을 불러오는 것에 실패했을 때 fallback을 마련해줄 수 있습니다.
```js
let jQuery;
try {
  jQuery = await import('https://cdn-a.com/jQuery');
} catch {
  jQuery = await import('https://cdn-b.com/jQuery');
}
```
https://github.com/tc39/proposal-top-level-await