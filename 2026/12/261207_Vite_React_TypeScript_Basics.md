# Vite, React & TypeScript Basics

Vite로 React와 TypeScript 프로젝트를 만들고 Tailwind를 붙여, 타입, 컴포넌트, 반응형 그리드로 카페 화면의 첫 틀을 잡았다.

## 핵심 개념 한눈에

| 개념 | 한 줄 |
| --- | --- |
| Vite | 프로젝트 뼈대를 만들고, 저장하면 바로 바뀌는 개발 서버를 띄운다 |
| Tailwind CSS | `p-6`, `rounded-2xl` 같은 클래스를 붙여 꾸민다. 설치, 플러그인, `@import` 세 곳 |
| 타입 표기 | 이름 뒤에 `: 타입`. 배열은 `number[]`, 함수는 매개변수와 돌려줄 타입 |
| `node`와 `tsc` | `node`는 타입을 지우고 실행만, 검사는 빨간 줄과 `npm run build` |
| `type`과 유니온 | 객체 모양에 이름을 붙이고, 유니온은 적힌 값 중 하나만 받는다 |
| 컴포넌트와 JSX | 화면 조각을 돌려주는 함수. `className`, `{값}`, 이름은 대문자 |
| 반응형 접두어 | 좁은 화면이 기본. `sm:`은 640px, `lg:`는 1024px부터 켜진다 |

## Vite

`npm create vite@latest`로 React + TypeScript 프로젝트 뼈대를 만든다. 물음에는 React, TypeScript, Oxlint, DevTools No, 지금 설치 No로 답한다. `npm run dev`는 `http://localhost:5173/`에 개발 서버를 띄우고, 저장하면 브라우저가 바로 바뀐다.

```bash
npm create vite@latest my-cafe
cd my-cafe
npm install
npm run dev
```

화면은 `index.html`의 `#root` 칸에 `main.tsx`가 `App`을 그리면서 시작한다. `npm run build`는 타입 검사(`tsc -b`)를 통과해야 `dist`를 만든다.

## Tailwind CSS

CSS를 따로 쓰지 않고 미리 만들어 둔 클래스를 태그에 붙인다. 숫자 한 칸은 4px라 `p-6`은 `padding: 24px`다. `hover:`처럼 앞에 붙는 말은 "이럴 때만"이라는 조건이다.

```bash
npm install tailwindcss @tailwindcss/vite
```

```ts
// vite.config.ts
import tailwindcss from "@tailwindcss/vite";

export default defineConfig({
  plugins: [react(), tailwindcss()],
});
```

```css
/* src/index.css: 원래 내용을 지우고 이 한 줄 */
@import "tailwindcss";
```

## 타입 표기

TypeScript는 값에 타입을 붙여, 틀린 값을 넣으면 실행 전에 빨간 줄로 알려 준다.

```ts
const price: number = 3000;
let quantity: number = 2;
const prices: number[] = [3000, 4000];

function total(price: number, quantity: number): number {
  return price * quantity;
}

// 9000
console.log(total(price, quantity + 1));

// Type 'string' is not assignable to type 'number'.
quantity = "3";
```

## `node`와 `tsc`

Node.js(v26)는 `.ts` 파일을 바로 돌리지만 타입 표기를 지우기만 하고 검사하지 않는다. 위의 `quantity = "3"`도 `node`로는 아무 말 없이 `3`이 찍힌다. 검사는 VS Code 빨간 줄과 `npm run build`가 한다.

Vite 프로젝트는 안 쓴 변수도 오류(`noUnusedLocals`)라, 만들고 안 쓴 변수가 있으면 빌드가 멈춘다.

```text
src/practice.ts(2,7): error TS6133: 'name' is declared but its value is never read.
```

## `type`과 유니온

객체 모양에 `type`으로 이름을 붙이고 여러 곳에서 다시 쓴다. `|`로 이은 유니온은 적힌 값 중 하나만 받는다. 타입 안에 다른 타입을 칸으로 담을 수 있다.

```ts
export type Category = "coffee" | "tea" | "icecream";

export type Menu = {
  id: number;
  name: string;
  price: number;
  category: Category;
};

export type CartItem = {
  menu: Menu;
  quantity: number;
};

// Type '"juice"' is not assignable to type 'Category'.
const c: Category = "juice";
```

`import type { Menu } from "./types";`는 타입만 가져오는 표시라 실행할 때 통째로 지워진다.

## 컴포넌트와 JSX

컴포넌트는 화면 조각(JSX)을 돌려주는 함수다. `export default`로 내보내고 `import`해서 `<MenuCard />`처럼 태그로 끼운다.

```tsx
export default function MenuCard() {
  const name: string = "아메리카노";

  return (
    <article className="rounded-2xl bg-white p-5 shadow-sm">
      {/* 변수 값은 중괄호로 */}
      <h2 className="text-xl font-bold">{name}</h2>
      <p className="mt-2 text-stone-500">3,000원</p>
    </article>
  );
}
```

- `class`가 아니라 `className`. `class`를 쓰면 `Did you mean 'className'?`
- 주석은 `{/* */}`, 값은 `{name}`.
- 맨 바깥은 태그 하나. 둘을 나란히 돌려주면 `JSX expressions must have one parent element.`
- 이름은 대문자. `<menuCard />`는 HTML 태그로 여겨 오류가 난다.

## 반응형 접두어

Tailwind는 좁은 화면이 기본이다. 접두어 없는 클래스는 모든 폭에, `sm:`은 640px 이상, `lg:`는 1024px 이상에서만 켜진다.

```tsx
<main className="mx-auto grid max-w-5xl gap-6 p-6 lg:grid-cols-3">
  <div className="lg:col-span-2">
    <section className="grid gap-4 sm:grid-cols-2">
      <MenuCard />
    </section>
  </div>
  <aside className="h-fit rounded-2xl bg-white p-5 shadow-sm">
    장바구니
  </aside>
</main>
```

375px에서는 카드 아래로 장바구니가 쌓이고, 1024px에서는 왼쪽 두 칸이 메뉴, 오른쪽 한 칸이 장바구니가 된다. `h-fit`이 없으면 장바구니가 그리드 줄 높이만큼 늘어난다.

---


