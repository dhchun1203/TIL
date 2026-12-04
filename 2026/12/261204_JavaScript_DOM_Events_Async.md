# JavaScript DOM, Events & Async

요소 찾기, textContent와 classList로 바꾸기, 만들고 지우기, 이벤트 리스너, preventDefault, FormData의 핵심 개념

## 핵심 개념 한눈에

| 개념 | 한 줄 |
| --- | --- |
| DOM | 브라우저가 HTML을 객체 나무로 만든 것. 이것을 바꾸면 화면이 바뀐다 |
| 요소 찾기 | `querySelector`는 첫 번째 하나, `querySelectorAll`은 전부(NodeList) |
| `textContent`와 `innerHTML` | 글자 그대로 넣기와 HTML로 읽어 넣기. 사용자 글은 `textContent` |
| `classList` | 스타일은 CSS 클래스로 두고 `add`, `remove`, `toggle`로 켜고 끈다 |
| 요소 만들고 지우기 | `createElement`로 만들고 `append`로 붙여야 보인다. `remove`로 지운다 |
| 이벤트 리스너 | `addEventListener`로 넘긴 함수가 이벤트마다 `event`를 받아 불린다 |
| `preventDefault` | 폼 전송의 새로고침 같은 기본 동작을 막는다 |
| `FormData` | `name` 있는 칸의 값을 모은다. `Object.fromEntries`로 객체로 |
| 예외 처리 | `try`로 감싸고 `catch`로 받는다. `finally`는 언제나 돈다 |
| `throw new Error` | 규칙상 안 되는 일은 오류를 만들어 던진다 |
| 스프레드 `...` | 배열, 객체를 펼쳐 새로 담는다. 같은 키는 뒤가 이긴다 |
| `?.`와 `??` | 비면 `undefined`에서 멈추기, 비었을 때만 기본값 |
| 비동기와 이벤트 루프 | 오래 걸리는 일은 맡기고 지나간다. 콜백은 지금 코드가 끝난 뒤 |
| Promise | 나중 결과를 담는다. `pending`에서 `fulfilled`나 `rejected`로 |
| `async`와 `await` | `async`는 Promise를 돌려주고, `await`는 그 함수 안에서 기다린다 |

## DOM

브라우저는 HTML을 읽어 태그마다 객체를 만들고 `document` 아래에 나무로 이어 둔다. JavaScript는 화면이 아니라 이 객체를 바꾸고, 브라우저가 바뀐 대로 다시 그린다. 그래서 Node.js가 아니라 브라우저에서 돌린다.

```html
<h1 id="title">DOM 연습</h1>
<ul class="menu">
  <li class="item">홈</li>
  <li class="item">소개</li>
  <li class="item">연락처</li>
</ul>
<div id="box"></div>
```

## 요소 찾기

CSS 선택자로 찾는다. `querySelector`는 없으면 `null`이라 바로 속성을 읽으면 `TypeError`가 난다. `querySelectorAll`의 NodeList는 찾은 순간의 목록이라, 나중에 붙여도 길이가 늘지 않는다.

```js
const title = document.querySelector("#title");
const items = document.querySelectorAll(".item");
// DOM 연습
console.log(title.textContent);
// 3
console.log(items.length);
// 홈, 소개, 연락처
items.forEach((item) => console.log(item.textContent));
```

## `textContent`와 `innerHTML`

`textContent`는 넣은 것을 글자 그대로 보여 준다. `innerHTML`은 태그로 읽는다. 사용자가 친 글을 `innerHTML`에 넣으면 `onerror` 같은 코드가 실행될 수 있다(XSS).

```js
const box = document.querySelector("#box");
// 화면에 <b>굵게</b> 글자가 그대로
box.textContent = "<b>굵게</b>";
// 화면에 밑줄 친 굵은 글씨
box.innerHTML = "<b><u>굵게</u></b>";
```

## `classList`

스타일은 CSS에 클래스로 만들어 두고 켜고 끈다. `toggle`은 있으면 끄고 없으면 켜서, 누를 때마다 뒤집는 곳에 쓴다.

```js
title.textContent = "제목 변경";
items[0].classList.add("active");
items[1].classList.toggle("active");
// true
console.log(items[1].classList.contains("active"));
```

## 요소 만들고 지우기

`createElement`로 만든 태그는 아직 화면에 없다. 부모를 찾아 `append`(맨 뒤)나 `prepend`(맨 앞)로 붙여야 보인다.

```js
const menu = document.querySelector(".menu");
const li = document.createElement("li");
li.className = "item";
li.textContent = "블로그";
menu.append(li);
// items는 그대로 3개라 items[2]는 연락처
items[2].remove();
// 결과: 홈, 소개, 블로그
```

## 이벤트 리스너

`addEventListener("이벤트", 함수)`는 그 일이 일어날 때마다 함수를 부른다. 함수는 `event`를 받고, `event.target`이 이벤트가 일어난 태그다. 누적할 값은 함수 바깥에 둔다.

```js
let likes = 0;
like.addEventListener("click", (event) => {
  likes += 1;
  count.textContent = likes;
  // click like
  console.log(event.type, event.target.id);
});

memo.addEventListener("input", (e) => {
  // 안녕하세요 반가워요 → 10/50
  len.textContent = `${e.target.value.length}/50`;
});
```

## `preventDefault`

폼의 기본 동작은 값을 주소에 붙여 페이지를 새로 읽는 것이다. 막지 않으면 함수가 바꾼 화면이 새로 읽히며 사라진다. `required` 칸이 비면 `submit` 이벤트가 오지 않는다.

```js
signup.addEventListener("submit", (event) => {
  // 없으면 event.html?nickname=... 로 새로 읽힌다
  event.preventDefault();
  msg.textContent = "가입 완료";
});
```

## `FormData`

`new FormData(폼)`은 `name` 있는 칸의 `[키, 값]` 쌍을 모은다. `Object.fromEntries`로 객체로 바꾼다. 값은 언제나 글자다.

```js
const data = Object.fromEntries(new FormData(signup));
// 하늘님 환영합니다!
msg.textContent = `${data.nickname}님 환영합니다!`;
// 입력칸 비우기
signup.reset();
```

## 예외 처리

실패할 수 있는 줄은 `try`로 감싼다. 오류가 나면 멈추지 않고 `catch`로 넘어가고, `finally`는 성공하든 실패하든 언제나 돈다. `return`이 있어도 값을 돌려주기 직전에 `finally`가 먼저 돈다.

```js
function parseUser(text) {
  try {
    return JSON.parse(text);
  } catch (error) {
    console.log("읽기 실패", error.name);
    return null;
  } finally {
    console.log("JSON 파싱 작업 종료");
  }
}

// JSON 파싱 작업 종료 → { name: '김하늘' }
console.log(parseUser('{"name": "김하늘"}'));
// 읽기 실패 SyntaxError → JSON 파싱 작업 종료 → null
console.log(parseUser('{ name : "홍길동"}'));
```

## `throw new Error`

문법은 맞아도 규칙상 안 되는 일은 오류를 만들어 던진다. 부른 쪽의 `catch`가 받고, `error.message`에 넣은 글자가 들어 있다. 받는 곳이 없으면 프로그램이 멈춘다.

```js
function withdraw(balance, amount) {
  if (amount > balance) {
    throw new Error(`잔액이 부족합니다. (잔액: ${balance}원)`);
  }
}

try {
  withdraw(10000, 20000);
} catch (error) {
  // 실패: 잔액이 부족합니다. (잔액: 10000원)
  console.log("실패:", error.message);
}
```

## 스프레드 `...`

배열이나 객체를 펼쳐 새로 담는다. 새로 만든 것이라 원본은 그대로다. 객체는 같은 키를 다시 쓰면 뒤에 쓴 값이 이긴다.

```js
const nums = [1, 2, 3];
// [ 1, 2, 3, 4, 5 ]
console.log([...nums, 4, 5]);

const settings = { theme: "dark", fontSize: 16 };
// { theme: 'dark', fontSize: 16, fontFamily: 'nanum gothic' }
console.log({ ...settings, fontFamily: "nanum gothic" });
```

## `?.`와 `??`

`?.`는 앞이 `null`이나 `undefined`면 뒤를 읽지 않고 `undefined`를 돌려준다. 없으면 `TypeError`다. `??`는 왼쪽이 `null`이나 `undefined`일 때만 오른쪽을 쓴다. `||`와 달리 `0`, `""`는 그대로 둔다.

```js
const user = { name: "김하늘", age: 23, level: 10 };
// undefined
console.log(user.profile?.image);
// undefined
console.log(user.getLevel?.());
// 10
console.log(user.level ?? 50);
// 익명사용자
console.log(user.nickname ?? "익명사용자");
// 0 50
console.log(0 ?? 50, 0 || 50);
```

## 비동기와 이벤트 루프

JavaScript는 한 번에 한 줄만 실행한다. 타이머 같은 오래 걸리는 일은 Web API에 맡기고 바로 다음 줄로 간다. 끝난 콜백은 대기 줄에 서고, 실행 중인 코드가 비면 이벤트 루프가 꺼내 실행한다. 0초여도 마지막이다.

```js
console.log("1. 시작");
setTimeout(() => console.log("3. 타이머 (1000ms)"), 1000);
console.log("2. 종료");
// 1. 시작 → 2. 종료 → (1초 뒤) 3. 타이머 (1000ms)
```

## Promise

나중에 올 결과를 담는 객체다. `pending`에서 시작해 `resolve`면 `fulfilled`(`then`으로), `reject`면 `rejected`(`catch`로) 끝난다. `finally`는 둘 다 마지막에 불린다.

```js
const success = new Promise((resolve, reject) => {
  setTimeout(() => resolve("작업완료"), 1000);
});

// Promise 생성 : Promise { <pending> }
console.log("Promise 생성 :", success);

success
  .then((result) => console.log("작업완료 후 처리: ", result))
  .catch((error) => console.log("작업실패 후 처리: ", error))
  .finally(() => console.log("비동기 처리 완료"));
// 실패면 Promise { <rejected> '작업실패' }
```

## `async`와 `await`

`async` 함수는 언제나 Promise를 돌려준다(`return 100`이어도 `Promise { 100 }`). `await`는 Promise가 끝날 때까지 그 함수 안에서만 기다린다. `fetch`도 `response.json()`도 Promise라 둘 다 `await`한다. 실패는 `try`, `catch`로 받는다.

```js
async function main() {
  const url = "https://jsonplaceholder.typicode.com/users/1";
  const response = await fetch(url);
  // 200
  console.log(response.status);
  const user = await response.json();
  // Leanne Graham
  console.log(user.name);
}

main();
```

---


