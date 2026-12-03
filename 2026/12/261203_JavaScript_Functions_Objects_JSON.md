# JavaScript Functions, Objects & JSON

호이스팅과 스코프, 함수 세 가지, 기본값과 ??, 콜백, 배열 메서드, 객체와 JSON의 핵심 개념

## 핵심 개념 한눈에

| 개념 | 한 줄 |
| --- | --- |
| 호이스팅 | 선언이 먼저 끌어올려진다. `var`는 `undefined`, `let`과 `const`는 잠김, 함수 선언문은 통째로 |
| 스코프 | `let`, `const`는 감싼 `{}` 안에서만 보인다 |
| 함수 세 가지 | 선언문, 표현식, 화살표 함수. 화살표 함수는 호이스팅되지 않는다 |
| 기본값과 `??` | 인수가 없으면 기본값, 왼쪽이 `null`이나 `undefined`면 `??` 오른쪽 |
| 콜백 | 함수도 값이라 다른 함수에 넘긴다. 넘길 때 괄호를 붙이지 않는다 |
| 배열 메서드 | `push`, `unshift`, `at(-1)`, `indexOf`, `includes`, `slice` |
| 객체 | 키와 값의 상자. 점으로 꺼내고, 넣으면 추가, `delete`로 삭제 |
| JSON | 객체를 글자로(`stringify`), 글자를 객체로(`parse`) |

## 호이스팅

실행 전에 선언을 먼저 훑는다. `var`는 이름만 올라가 `undefined`가 되고, `let`, `const`는 선언 줄까지 잠겨 있다(TDZ). 함수 선언문은 통째로 올라가서 위에서 불러도 된다.

```js
// undefined
console.log(a);
var a = "전역변수";

// Data...
getData();
function getData() {
  console.log("Data...");
}

// ReferenceError: Cannot access 'bb' before initialization
console.log(bb);
let bb = 20;
```

## 스코프

`let`, `const`는 자기를 감싼 중괄호 안에서만 산다. 파이썬과 달리 `if` 블록 밖에서는 안 보인다.

```js
function getWeatherData() {
  const b = "오늘 날씨";
  if (true) {
    const c = "if문 안";
    // 오늘 날씨 if문 안
    console.log(b, c);
  }
  // ReferenceError: c is not defined
  console.log(c);
}
```

## 함수 세 가지

선언문은 호이스팅되고, 표현식과 화살표 함수는 `const`에 담긴 값이라 선언 아래에서만 쓴다. 화살표 함수는 본문이 한 줄이면 `{}`와 `return`을 뺀다. `{}`를 쓰면 `return`을 꼭 적는다.

```js
function add(a, b) {
  return a + b;
}
const sub = function (a, b) {
  return a - b;
};
const mul = (a, b) => a * b;

// 30 5 25
console.log(add(10, 20), sub(10, 5), mul(5, 5));
```

## 기본값과 `??`

매개변수의 `= 값`은 인수를 안 줬을 때 들어간다. `??`는 왼쪽이 `null`이나 `undefined`일 때만 오른쪽을 돌려준다. `||`와 달리 `0`은 그대로 둔다.

```js
function loginWithId(userId = "방문자") {
  console.log(userId, "로그인 성공");
}
// 방문자 로그인 성공
loginWithId();

function divide(a, b) {
  if (b === 0) return null;
  return a / b;
}
// 0으로 나눌 수 없다
console.log(divide(10, 0) ?? "0으로 나눌 수 없다");
// 0 없음
console.log(0 ?? "없음", 0 || "없음");
```

## 콜백

함수는 값이라 인수로 넘길 수 있다. 받은 쪽이 나중에 부른다. 이름 있는 함수를 넘길 때는 괄호 없이 이름만 쓴다.

```js
function repeat(time, action) {
  for (let i = 0; i < time; i++) {
    action(i);
  }
}
// 0번째 실행, 1번째 실행, 2번째 실행
repeat(3, (n) => console.log(`${n}번째 실행`));
```

## 배열 메서드

파이썬 리스트와 같고 이름만 다르다. 없는 값의 `indexOf`는 오류 대신 `-1`, `arr[-1]`은 `undefined`라 뒤에서 셀 때는 `at(-1)`을 쓴다. `slice`는 원본을 건드리지 않는다.

```js
const fruits = ["사과", "바나나"];
fruits.push("포도");
fruits.unshift("딸기");
// 4 바나나 포도
console.log(fruits.length, fruits[2], fruits.at(-1));
// -1 false
console.log(fruits.indexOf("망고"), fruits.includes("망고"));
// [ '사과', '바나나' ]
console.log(fruits.slice(1, 3));
```

## 객체

파이썬의 딕셔너리다. 키에 따옴표가 없고 점으로 꺼낸다. 없는 키에 넣으면 추가, 있으면 수정이다. `const`는 다른 객체로 바꿔 끼우는 것만 막아서 안의 속성은 고칠 수 있다.

```js
const user = { name: "김하늘", age: 30, skills: ["HTML"] };
user.age = 28;
user.email = "하늘의 메일 주소";
delete user.email;
user.skills.push("TS");
// { name: '김하늘', age: 28, skills: [ 'HTML', 'TS' ] }
console.log(user);
// TypeError: Assignment to constant variable.
user = {};
```

## JSON

주고받거나 저장할 때는 객체를 글자로 바꾼다(직렬화). 받은 글자는 다시 객체로 되돌린다(역직렬화). 파이썬의 `json.dumps`, `json.loads`와 같다.

```js
const jsonStr = JSON.stringify({ name: "김하늘", age: 28 });
// {"name":"김하늘","age":28}
console.log(jsonStr);
const backObj = JSON.parse(jsonStr);
// string object
console.log(typeof jsonStr, typeof backObj);
```

---
