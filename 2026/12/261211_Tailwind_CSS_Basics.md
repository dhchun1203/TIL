# Tailwind CSS Basics

유틸리티 클래스 개념, Vite 연결, 자주 쓰는 클래스, flex와 grid, sm: lg: 반응형 접두사, hover: disabled: 상태 접두사

## 핵심 개념 한눈에

| 개념 | 한 줄 |
| --- | --- |
| 유틸리티 우선 | 일 하나만 하는 작은 클래스를 태그에 붙여 꾸민다 |
| Vite 연결 | `tailwindcss()` 플러그인과 `@import "tailwindcss";` 둘 다 필요 |
| 값의 단계 | 여백 숫자 하나는 4px, 색 숫자는 진하기 |
| flex와 grid | `flex gap-2`, `grid sm:grid-cols-2`, `flex-1`은 부모가 flex일 때만 |
| 반응형 접두사 | `sm:` 640px, `md:` 768px, `lg:` 1024px 이상에서만 켜진다 |
| 상태 접두사 | `hover:`, `disabled:`는 그 상태일 때만 켜진다 |
| 통째로 쓰기 | 쓴 클래스만 CSS가 되니 이름을 조각내 이어 붙이지 않는다 |

## 유틸리티 우선

CSS 파일에 이름 붙인 규칙을 쓰는 대신, `padding: 20px` 하나만 담은 `p-5` 같은 클래스를 태그에 붙인다. 파일을 오가지 않고, 이름을 짓지 않고, 값은 정해진 단계에서 고른다.

```tsx
<button className="mt-4 w-full rounded-xl bg-stone-900 p-3 font-semibold text-white">
  담기
</button>
```

크롬 계산값은 `margin-top 16px`, `border-radius 12px`, `padding 12px`, `font-weight 600`이다.

## Vite 연결

패키지를 깔고, 플러그인을 넣고, CSS 첫 줄에 `@import`를 쓴다.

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
/* src/index.css */
@import "tailwindcss";
```

플러그인이나 `@import` 중 하나라도 빠지면 오류 없이 꾸밈만 사라진다(`px-6 py-5`가 `padding: 0px`).

## 값의 단계

이름은 `속성 약자-값`이다. `p` padding, `m` margin, `x` 가로, `y` 세로, `t` 위.

| 클래스 | 값 |
| --- | --- |
| `p-5`, `mt-4`, `px-6 py-5` | 20px, 16px, 세로 20px 가로 24px |
| `text-sm`, `text-xl`, `text-2xl` | 14px, 20px, 24px |
| `rounded`, `rounded-xl`, `rounded-2xl` | 4px, 12px, 16px |
| `max-w-5xl` | 최대 폭 1024px |
| `bg-stone-900`, `text-stone-500` | 색 이름 + 진하기(50~950) |

## flex와 grid

```tsx
// 한 줄로, 사이 8px, 이름 칸이 남은 폭을 다
<form className="flex gap-2">
  <input className="min-w-0 flex-1 border p-2" />
  <button>주문 확인</button>
</form>

// 1열에서 시작해 640px부터 2열
<section className="grid gap-4 sm:grid-cols-2">
```

`flex-1`은 부모가 `flex`일 때만 먹는다. 부모에 `flex`가 없으면 이름 칸은 기본 폭 그대로다.

## 반응형 접두사

접두사 없는 클래스가 가장 작은 화면의 모습이고, `sm:`, `md:`, `lg:`는 그 폭 **이상**에서 덮어쓴다(mobile-first).

```tsx
<main className="mx-auto grid max-w-5xl gap-6 p-6 lg:grid-cols-3">
  <div className="lg:col-span-2">메뉴</div>
  <aside>장바구니</aside>
</main>
```

카드 목록 `sm:grid-cols-2`는 639px에서 1열, 640px에서 2열이었다. 바깥 `lg:grid-cols-3`은 1023px까지 1칸, 1024px부터 3칸이다.

## 상태 접두사

```tsx
<button className="bg-stone-900 hover:bg-stone-700">담기</button>
<button disabled className="disabled:opacity-60">주문 확인</button>
```

- `hover:`는 마우스를 올렸을 때만 바탕이 밝아진다. 빌드 CSS는 `@media (hover:hover)` 안에 들어간다.
- `disabled:opacity-60`은 꺼진 버튼에서 `opacity 0.6`.
- `sm:hover:`처럼 겹쳐 쓰면 "640px 이상이고 올렸을 때"다.

## 통째로 쓰기

Tailwind는 빌드할 때 코드에 적힌 클래스 이름만 찾아 CSS를 만든다. 이름을 조각내 이어 붙이면 못 찾는다.

```tsx
const tone = "red";

// 바탕 없음 (빌드 CSS에 .bg-red-500이 없다)
<p className={`bg-${tone}-500`}>dyn</p>

// 이렇게 통째로
<p className="bg-red-500">ok</p>
```

---

