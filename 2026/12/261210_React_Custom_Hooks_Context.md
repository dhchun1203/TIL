# React Custom Hooks & Context

폴더 정리, useToggle과 useCart 커스텀 Hook, useState 지연 초기화, 서버가 꺼질 때 대체 메뉴, Context, 순서 번호 key의 함정

## 핵심 개념 한눈에

| 개념 | 한 줄 |
| --- | --- |
| 폴더 나누기 | `components`, `hooks`, `lib`로 역할별, 경로는 지금 파일에서 출발 |
| 커스텀 Hook | `use`로 시작하고 안에서 Hook을 쓰는 함수, 부를 때마다 상태는 따로 |
| `useCart` | 장바구니 상태, 저장, 담기, 합계를 한 Hook에 묶고 필요한 것만 돌려준다 |
| 지연 초기화 | `useState(loadCart)`는 처음 한 번, `useState(loadCart())`는 그릴 때마다 |
| 대체 데이터 | `catch`에서 `menus.ts`를 넣어 서버가 꺼져도 화면이 비지 않게 |
| Context | `createContext`, `<Context value>`, `useContext` 세 조각, 없으면 기본값 |
| `key` | 순서 번호를 쓰면 거를 때 상태가 엉뚱한 항목으로 간다 |

## 폴더 나누기

컴포넌트는 `components`, 커스텀 Hook은 `hooks`, 여기저기서 쓰는 타입은 `lib`에 둔다. `import` 경로는 지금 파일이 있는 폴더에서 출발한다. `./`는 같은 폴더, `../`는 한 칸 위다.

```ts
// src/components/MenuCard.tsx 안
import type { Menu } from "../lib/cafeTypes";
```

경로가 틀리면 `error TS2307: Cannot find module './types' or its corresponding type declarations.`가 난다.

## 커스텀 Hook

`useState`, `useEffect` 같은 Hook을 안에서 쓰는 보통 함수다. 이름은 `use`로 시작한다. 필요한 것을 객체로 돌려주고, 쓰는 쪽은 구조 분해로 받는다.

```ts
export function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = () => setOn((prev) => !prev);

  return { on, toggle };
}

// 쓰는 쪽
const { on, toggle } = useToggle();
```

코드를 다시 쓰게 해 줄 뿐 상태를 나눠 갖지는 않는다. 같은 Hook을 두 컴포넌트에서 부르면 각자의 상태가 생긴다. 버튼 둘 중 하나만 누르면 그것만 바뀐다.

## `useCart`

장바구니 상태, 저장 `useEffect`, `addMenu`, `clearCart`, 합계를 한 파일로 옮긴다. 돌려줄 것의 모양은 타입으로 적는다. `App`에는 한 줄만 남는다.

```ts
export type CartStore = {
  cart: CartItem[];
  total: number;
  addMenu: (menu: Menu) => void;
  clearCart: () => void;
};

export function useCart(): CartStore {
  const [cart, setCart] = useState<CartItem[]>(loadCart);
  // 저장 effect, addMenu, clearCart, total ...
  return { cart, addMenu, total, clearCart };
}

// App.tsx
const { cart, addMenu, total, clearCart } = useCart();
```

장바구니를 바꾸는 길이 Hook의 함수 둘뿐이라, 이상하면 `useCart.ts`만 보면 된다.

## 지연 초기화

`useState`에 함수 **이름**을 넘기면 React가 처음 그릴 때만 부른다. 괄호를 붙이면 그릴 때마다 실행된 결과가 넘어간다.

```ts
// 처음 한 번만
useState<CartItem[]>(loadCart);
// 그릴 때마다 부르고 결과는 버린다
useState<CartItem[]>(loadCart());
```

개발 모드에서 담기 두 번, 검색 한 글자 뒤 `loadCart` 호출 수는 앞쪽이 2번, 뒤쪽이 12번이었다. 앞쪽이 1번이 아닌 것은 `StrictMode`가 한 번 더 불러 보기 때문이다.

## 대체 데이터

서버에서 못 받으면 `catch`에서 미리 적어 둔 메뉴를 넣는다. 오류 문구는 함께 보여 준다.

```ts
} catch (e) {
  setRemoteMenus(menus);
  setError(e instanceof Error ? e.message : "알 수 없는 오류");
}
```

서버가 꺼지면 `메뉴 요청 실패 (502)` 아래에 `menus.ts`의 카드 세 장이 뜬다. 두 목록의 `id`가 겹치면 `addMenu`가 다른 메뉴를 같은 줄로 합친다.

## Context

여러 층을 건너 값을 내려보내는 통로다. 만들고(`createContext`), 감싸서 넣고(공급자), 꺼낸다(`useContext`).

```tsx
const CustomerContext = createContext<Customer>({
  name: "손님",
  grade: "일반",
});

function CustomerGreeting() {
  const customer = useContext(CustomerContext);
  return <p>{customer.name}님, {customer.grade} 등급 입니다.</p>;
}

<CustomerContext value={{ name: "김민지", grade: "VIP" }}>
  <CustomerGreeting />
</CustomerContext>
```

- 감싸면 `김민지님, VIP 등급 입니다.`, 안 감싸면 기본값 `손님님, 일반 등급 입니다.`
- `<Context value>`는 React 19 방식이고, 예전 `<Context.Provider value>`도 그대로 된다.

## `key`

React는 `key`가 같으면 같은 항목으로 보고 상태를 그대로 둔다. 상태를 가진 카드 목록에 순서 번호 `key={i}`를 쓰면 거를 때 상태가 자리를 따라간다.

```tsx
// 0번 카드를 찜하고 거르면, 0번 자리에 온 다른 카드가 찜된 채로 보인다
{filtered.map((menu, i) => <MenuCard key={i} menu={menu} />)}

// 항목마다 다른 값으로
{filtered.map((menu) => <MenuCard key={menu.id} menu={menu} />)}
```

---

