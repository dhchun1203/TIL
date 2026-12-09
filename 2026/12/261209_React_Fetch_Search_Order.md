# React Fetch, Search & Order

filter 검색, Vite proxy로 파이썬 서버 fetch, useEffect, localStorage 장바구니 저장, 주문 폼

## 핵심 개념 한눈에

| 개념 | 한 줄 |
| --- | --- |
| `filter` | 함수가 `true`를 돌려준 요소만 남긴 새 배열 |
| 입력창과 상태 묶기 | `value`는 상태, 바꾸기는 `onChange` 하나 |
| Vite `proxy` | 브라우저는 같은 출처에만 묻고, 다른 서버로 넘기는 일은 Vite가 한다 |
| `fetch`와 `res.ok` | 404여도 오류를 안 던지니 `res.ok`를 보고 직접 `throw` |
| `useEffect` | 그린 뒤에 할 일, 의존성 배열 안 값이 바뀔 때만 다시 돈다 |
| `localStorage` | 출처마다 글자만 저장, `JSON.stringify`로 넣고 `JSON.parse`로 꺼낸다 |
| 폼 제출 | `onSubmit` + `preventDefault`, 빈 칸은 `required`, 빈 장바구니는 `disabled` |

## `filter`

배열의 요소마다 함수를 불러 `true`를 돌려준 것만 모아 새 배열을 만든다. `map`이 "모두 바꾸기"라면 `filter`는 "골라 남기기"다. 하나도 안 맞으면 `[]`다.

```ts
const ages = [5, 12, 20, 31];
const adults = ages.filter((age) => age >= 18);
// [ 20, 31 ]
console.log(adults);

const names = ["아이스아메리카노", "카페모카", "자몽티"];
// [ '카페모카' ]
console.log(names.filter((n) => n.includes("모카")));
// 3 (빈 글자는 모든 이름에 들어 있다)
console.log(names.filter((n) => n.includes("")).length);
```

## 입력창과 상태 묶기

`value={query}`로 화면의 글자를 상태와 같게 두고, 바꾸는 길은 `onChange` 하나로 둔다. 거른 목록은 상태가 아니라 그릴 때마다 계산하는 보통 변수다.

```tsx
const [query, setQuery] = useState("");
const filtered = remoteMenus.filter((menu) =>
  menu.name.includes(query.trim()),
);

<input value={query} onChange={(e) => setQuery(e.target.value)} />
```

## Vite `proxy`

화면은 `localhost:5173`, 데이터는 `127.0.0.1:8000`처럼 출처(origin)가 다르면 브라우저가 CORS로 응답을 막는다. 브라우저는 같은 출처의 `/api`에 묻고, Vite가 그 요청을 파이썬 서버로 넘기게 한다.

```ts
// vite.config.ts
export default defineConfig({
  plugins: [react(), tailwindcss()],
  server: {
    proxy: {
      "/api": "http://127.0.0.1:8000",
    },
  },
});
```

- proxy가 없으면 Vite가 `index.html`을 돌려줘서 `Unexpected token '<', "<!doctype "... is not valid JSON`.
- 파이썬 주소를 직접 쓰면 `blocked by CORS policy`, 화면에는 `Failed to fetch`.
- 파이썬 서버가 꺼져 있으면 Vite가 `502`를 돌려준다.

## `fetch`와 `res.ok`

`fetch`는 응답이 오기만 하면 404, 500이어도 오류를 던지지 않는다. `res.ok`(200번대인지)를 보고 직접 `throw`해야 `catch`로 간다.

```ts
const res = await fetch("/api/menus.json", { cache: "no-store" });
if (!res.ok) {
  // 메뉴 요청 실패 (404)
  throw new Error(`메뉴 요청 실패 (${res.status})`);
}
const data: Menu[] = await res.json();
```

`catch (e)`의 `e`는 `unknown`이라 `e instanceof Error`일 때만 `e.message`를 꺼낸다.

## `useEffect`

컴포넌트 함수는 그릴 때마다 다시 돈다. 불러오기, 저장처럼 **그린 뒤에** 할 일은 `useEffect`에 넣는다. 두 번째 칸(의존성 배열) 안 값이 바뀔 때만 다시 돈다.

```tsx
// 처음 한 번만
useEffect(() => {
  load();
}, []);

// cart가 바뀔 때마다
useEffect(() => {
  localStorage.setItem(CART_KEY, JSON.stringify(cart));
}, [cart]);
```

- 넣는 함수는 `async`로 못 만든다. 안에 `async function load()`를 만들어 부른다.
- 검색어를 쳐서 다시 그려져도 `cart`가 그대로면 저장 effect는 안 돈다.
- 개발 모드의 `StrictMode`는 처음 열 때 effect를 한 번 더 돌린다. 요청이 두 번 간다.

## `localStorage`

브라우저가 출처마다 글자를 저장해 두는 곳이다. 새로고침해도 남는다. 글자만 담으니 배열을 그대로 넣으면 `"[object Object],[object Object]"`가 된다.

```tsx
const [cart, setCart] = useState<CartItem[]>(() => {
  const savedCart = localStorage.getItem(CART_KEY);
  return savedCart ? JSON.parse(savedCart) : [];
});
```

`useState`에 함수를 주면 첫 그림 때 한 번만 불러 처음 값으로 쓴다(지연 초기화).

## 폼 제출

`form`의 `onSubmit`은 버튼 클릭과 `Enter`를 함께 받는다. `preventDefault`로 새로고침을 막는다. 브라우저가 먼저 막아 주는 것도 쓴다.

```tsx
function submitOrder(e: SubmitEvent<HTMLFormElement>) {
  e.preventDefault();
  setCart([]);
  alert(`${customer}님, 주문이 완료되었습니다.`);
}

<form onSubmit={submitOrder}>
  <input
    required
    value={customer}
    onChange={(e) => setCustomer(e.target.value)}
  />
  <button disabled={cart.length === 0}>주문 확인</button>
</form>
```

- `required`: 이름이 비면 제출 전에 `이 입력란을 작성하세요.` 말풍선.
- `disabled`: 장바구니가 비면 버튼이 꺼지고 `Enter`로도 제출되지 않는다.

---

