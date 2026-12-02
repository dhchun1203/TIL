# JavaScript Basics

let과 const, 자료형, 형 변환, ===, 조건문과 반복문, 이벤트까지 JavaScript 기초 문법의 핵심 개념

## 핵심 개념 한눈에

| 개념 | 한 줄 |
| --- | --- |
| `let`과 `const` | 바꿀 값은 `let`, 안 바꿀 값은 `const`. 기본은 `const`, `var`는 안 쓴다 |
| 자료형과 `typeof` | 원시값 6가지와 객체. `typeof null`과 배열은 `object` |
| 템플릿 리터럴 | 백틱 안 `${}`에 값을 끼운다. 파이썬의 f-string |
| 자동 형 변환 | `+`는 글자가 있으면 이어 붙이고, `*`, `-`는 숫자로 바꾼다 |
| `===` | 값과 자료형이 모두 같아야 참. 비교는 이것만 쓴다 |
| 조건문 | `if`, `else if`, `switch`(break로 멈춤), 삼항 `조건 ? 참 : 거짓` |
| 반복문 | 배열은 `for...of`, 횟수는 `for`, 끝을 모르면 `while` |
| 이벤트 | 찾고(`querySelector`), 기다리고(`addEventListener`), 바꾼다(`textContent`) |

## `let`과 `const`

변수를 만들 때 꼭 `let`이나 `const`를 붙인다. `const`에 다시 넣으면 오류가 나고, `let`은 블록(`{}`) 안에서만 산다.

```js
const week = 3;
let score = 80;
score = score + 15;
// TypeError: Assignment to constant variable.
week = 4;
```

## 자료형과 `typeof`

원시값은 `number`, `string`, `boolean`, `undefined`, `null`, `bigint`이고, 배열과 객체는 `object`다. 정수와 실수를 나누지 않고 둘 다 `number`다.

```js
// number
console.log(typeof 20);
// object (초기 버그가 남은 것)
console.log(typeof null);
// object
console.log(typeof [1, 2, 3]);
// true
console.log(Array.isArray([1, 2, 3]));
```

## 템플릿 리터럴과 문자열 메서드

백틱으로 감싸면 `${}` 자리에 값이 들어간다. `length`는 괄호 없는 값이다.

```js
const course = "Tennis Basic";
// 강좌: Tennis Basic
console.log(`강좌: ${course}`);
// 12 TENNIS BASIC true
console.log(course.length, course.toUpperCase(), course.includes("Basic"));
```

## 자동 형 변환

`+`는 글자가 하나라도 있으면 이어 붙인다. 계산할 값은 `Number()`로 먼저 바꾸고, 못 바꾸면 `NaN`이다.

```js
// 34
console.log("3" + 4);
// 12
console.log("3" * 4);
// NaN
console.log(Number("abc"));
```

## `==`와 `===`

`==`는 자료형을 맞춘 뒤 비교해서 엉뚱한 것도 참이 된다. `===`는 자료형까지 본다.

```js
// true false
console.log(1 == "1", 1 === "1");
// true true
console.log(0 == false, "" == 0);
// 1 1024 Infinity
console.log(10 % 3, 2 ** 10, 10 / 0);
```

## 조건문

`switch`는 맞는 `case`부터 `break`까지 내려간다. 삼항 연산자는 조건이 맨 앞이다.

```js
const day = "토";
switch (day) {
  case "토":
  case "일":
    console.log("주말");
    break;
  default:
    console.log("평일");
}
// 미성년
console.log(18 >= 19 ? "성인" : "미성년");
```

## 반복문

`for...of`는 배열의 값을, `for`는 횟수를, `while`은 조건이 참인 동안 돈다. `continue`는 이번 바퀴를 건너뛰고 `break`는 끝낸다.

```js
const scores = [72, 95, 88, 64, 91];
let max = scores[0];
for (const s of scores) {
  if (s > max) max = s;
}
// 95
console.log(max);

let amount = 1000;
let months = 0;
while (amount < 10000) {
  amount *= 1.1;
  months++;
}
// 25
console.log(months);
```

## 이벤트로 화면 바꾸기

`script`는 `body` 끝에 두거나 `defer`를 붙여야 태그를 찾을 수 있다.

```html
<p id="msg">클릭하기 전</p>
<button id="btn">클릭미</button>

<script>
  const btn = document.querySelector("#btn");
  const msg = document.querySelector("#msg");

  btn.addEventListener("click", () => {
    msg.textContent = "클릭했습니다.";
  });
</script>
```

---
