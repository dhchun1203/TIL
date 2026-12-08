# React Props, State & Cart

map으로 목록을 그리고, props로 값을 건네고, useState와 스프레드로 장바구니를 바꾸고, reduce로 합계를 내는 핵심 개념

## 핵심 개념 한눈에

| 개념 | 한 줄 |
| --- | --- |
| `map` | 요소를 하나씩 바꾼 새 배열을 돌려준다. 원래 배열은 그대로 |
| props | 부모가 자식 컴포넌트에 건네는 값. `type Props`로 모양을 적고 읽기만 한다 |
| 목록과 `key` | `배열.map`으로 컴포넌트 배열을 그리고, 항목마다 겹치지 않는 `key` |
| `useState` | 그리기 사이에 값을 기억한다. 바꾸는 함수로 새 값을 넣으면 다시 그린다 |
| 스프레드 `...` | 객체, 배열을 펼쳐 복사한다. 객체는 뒤에 쓴 같은 이름 칸이 이긴다 |
| 자식은 알리고 부모가 바꾼다 | 상태는 `App`이 갖고, 카드는 받은 함수 `onAdd(menu)`로 알리기만 |
| `for`로 새 배열 | 빈 배열에 하나씩 옮겨 담으며 바꾼다. `some`, `map`, `reduce`와 결과가 같다 |
| `reduce` | 배열을 돌며 값 하나에 쌓는다. 끝의 `0`이 처음 값 |
| 조건부 렌더링 | `조건 && 태그`는 참일 때만, `조건 ? A : B`는 둘 중 하나 |

## `map`

배열의 요소를 하나씩 함수에 넣고, 돌아온 값으로 새 배열을 만든다. 요소 수는 그대로다.

```ts
const nums: number[] = [1, 2, 3];
const double: number[] = nums.map((n) => n * 2);
// [ 1, 2, 3 ] [ 2, 4, 6 ]
console.log(nums, double);

const drinks = [
  { name: "아메리카노", price: 3000 },
  { name: "레몬티", price: 4000 },
];
// [ '아메리카노', '레몬티' ]
console.log(drinks.map((drink) => drink.name));
```

## props

부모가 자식 컴포넌트에 건네는 값이다. 받을 모양을 `type Props`로 적고, 매개변수 자리에서 구조 분해로 꺼낸다. 적은 칸은 모두 필수라 빠뜨리면 `Property 'onAdd' is missing` 오류가 난다.

```tsx
type Props = {
  menu: Menu;
  // 메뉴 하나를 받고 돌려주는 값은 없는 함수
  onAdd: (menu: Menu) => void;
};

export default function MenuCard({ menu, onAdd }: Props) {
  return (
    <article>
      <h2>{menu.name}</h2>
      <p>{menu.price.toLocaleString()}원</p>
      <button onClick={() => onAdd(menu)}>담기</button>
    </article>
  );
}
```

props는 읽기만 한다. 바꿀 값은 가진 쪽이 바꾼다.

## 목록과 `key`

`map`이 JSX를 돌려주면 React가 그 배열을 차례로 그린다. 데이터가 늘면 카드도 저절로 는다. `key`는 React가 항목을 알아보는 이름표라 겹치지 않는 값을 쓰고, props로는 들어가지 않는다.

```tsx
{menus.map((menu) => (
  <MenuCard key={menu.id} menu={menu} onAdd={addMenu} />
))}
```

`key`를 빼면 콘솔에 `Each child in a list should have a unique "key" prop.` 경고가 뜬다.

## `useState`

일반 변수는 다시 그릴 때 처음 값으로 돌아간다. `useState`는 값을 기억하고, 짝으로 나온 바꾸는 함수로 새 값을 넣으면 컴포넌트를 다시 그린다.

```tsx
import { useState } from "react";

// [지금 값, 바꾸는 함수] = useState<타입>(처음 값)
const [cart, setCart] = useState<CartItem[]>([]);
```

언제나 새 배열을 넣는다. `cart.push(...)` 후 `setCart(cart)`처럼 같은 배열을 넣으면 React는 바뀐 게 없다고 보고 화면이 그대로다.

## 스프레드 `...`

객체나 배열의 칸을 새 객체, 새 배열에 펼쳐 복사한다. 객체에서 같은 이름 칸을 뒤에 쓰면 뒤의 값이 이긴다.

```ts
const item = { a: 1, b: 2 };
// { a: 1, b: 3 }
console.log({ ...item, b: 3 });

const cartItem = { menu: "아이스 아메리카노", quantity: 1 };
// { menu: '아이스 아메리카노', quantity: 2 }
console.log({ ...cartItem, quantity: 2 });
```

`[...prev, 새 칸]`은 `prev`를 복사하고 끝에 하나 붙인 새 배열이다.

## 자식은 알리고 부모가 바꾼다

장바구니 상태는 `App`이 갖는다. 카드는 버튼이 눌리면 받은 `onAdd(menu)`를 부르기만 하고, 실제로 바꾸는 일은 `App`의 함수가 한다. `setCart`에 함수를 넣으면 바로 전 값이 `prev`로 들어온다.

```tsx
function addMenu(menu: Menu) {
  setCart((prev) => {
    const exists = prev.some((item) => item.menu.id === menu.id);
    if (exists) {
      return prev.map((item) =>
        item.menu.id === menu.id
          ? { ...item, quantity: item.quantity + 1 }
          : item,
      );
    }
    return [...prev, { menu, quantity: 1 }];
  });
}
```

`onClick={() => onAdd(menu)}`처럼 화살표로 감싼다. `onClick={onAdd(menu)}`는 그리는 순간 실행돼 `Type 'void' is not assignable` 오류가 난다.

## `for`로 새 배열 만들기

`some`과 `map`으로 한 일을 `for...of`로 풀어 쓸 수 있다. 빈 `next`를 만들고 `prev`의 칸을 하나씩 옮겨 담으며, 같은 메뉴만 수량 +1인 새 객체로 넣는다. `found`로 찾았는지 기억했다가 못 찾았으면 끝에 붙인다.

```ts
setCart((prev) => {
  const next: CartItem[] = [];
  let found = false;
  for (const item of prev) {
    if (item.menu.id === menu.id) {
      next.push({ menu: item.menu, quantity: item.quantity + 1 });
      found = true;
    } else {
      next.push(item);
    }
  }
  if (!found) {
    next.push({ menu: menu, quantity: 1 });
  }
  return next;
});
```

`push`는 새 배열 `next`에만 한다. `prev`를 고치지 않으니 React가 새 배열로 알아본다. 합계도 `for`로 같은 값이 나온다.

```ts
let total: number = 0;
for (let i: number = 0; i < cart.length; i++) {
  const item: CartItem = cart[i];
  total = total + item.menu.price * item.quantity;
}
```

## `reduce`

배열을 돌며 값 하나에 쌓는다. `sum`이 쌓이는 값이고 끝의 `0`이 처음 `sum`이다.

```ts
const scores = [10, 20, 30];
// 60
console.log(scores.reduce((sum, score) => sum + score, 0));

const total = cart.reduce(
  (sum, item) => sum + item.menu.price * item.quantity,
  0,
);
```

아메리카노 2잔, 레몬티 1잔, 카페라떼 1잔이면 `0`, `6000`, `10000`, `14500`으로 쌓인다.

## 조건부 렌더링

`조건 && 태그`는 앞이 참일 때만 그 자리에 태그를 그린다. `조건 ? A : B`는 참이면 A, 거짓이면 B다.

```tsx
{cart.length === 0 && <p>장바구니가 비어있습니다.</p>}

{menu.category === "coffee" ? "커피잔" : "찻잔"}
```

---

