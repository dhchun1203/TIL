# Next.js Server Actions & Route Handlers

Route Handler로 JSON 주소를, Server Action과 useActionState로 폼을, pg Pool과 server-only로 DB 연결을 만든다

## 핵심 개념 한눈에

| 개념 | 한 줄 |
| --- | --- |
| Route Handler | 폴더에 `route.ts`, 함수 이름 `GET`이 HTTP 메서드, 화면 대신 JSON |
| 환경 변수 | 비밀 값은 `.env.local`에 두고 `process.env.이름`으로 읽는다 |
| pg Pool과 server-only | DB 연결 묶음을 서버 전용 파일에 한 번 만든다 |
| Server Action | `"use server"` 함수를 폼이 `POST`로 부른다 |
| useActionState | `[state, formAction, pending]`으로 결과와 처리 중을 받는다 |
| error.tsx | 같은 폴더에서 난 오류를 받아 대신 보이는 화면 |
| next/image | 사진을 줄여 webp로 보낸다, `src`는 `/`로 시작 |

## Route Handler

폴더에 `page.tsx` 대신 `route.ts`를 두면 데이터를 돌려주는 주소가 된다. 내보내는 함수 이름이 곧 HTTP 메서드다. `GET` Route Handler는 15.0부터 기본이 요청마다 실행이다.

```ts
// app/api/db-check/route.ts → GET /api/db-check
export async function GET() {
    await connection();
    const result = await pool.query("SELECT NOW() AS now");
    return Response.json(result.rows[0]);
}
// {"now":"2026-12-15T05:32:37.765Z"}
```

`connection()`은 실제 요청이 올 때까지 기다리라는 표시다. `new Date()`를 그리는 페이지는 이것이 없으면 빌드 때 굳는 정적 페이지가 된다.

## 환경 변수

DB 주소, 비밀번호, 인증서 경로는 코드에 쓰지 않고 `.env.local`에 둔다. `.gitignore`의 `.env*` 덕분에 커밋되지 않는다. `npm run dev`가 읽으면 `- Environments: .env.local` 줄이 나온다.

```text
BLOG_NAME=
DATABASE_URL=
DATABASE_CA_PATH=
```

정적 페이지에 쓴 값은 빌드할 때 굳는다. `BLOG_NAME`을 바꾸고 빌드를 안 하면 `/`의 제목은 옛 값, 요청마다 만드는 `/posts/2`는 새 값이다.

## pg Pool과 server-only

`Pool`은 DB 연결을 만들어 두고 빌려 쓰는 묶음이다. 파일 맨 위에서 한 번 만들어 `export`한다. `server-only`를 붙이면 브라우저 쪽 파일이 가져갈 때 빌드가 멈춘다.

```ts
import "server-only";
import { Pool } from "pg";

export const pool = new Pool({
    connectionString: process.env.DATABASE_URL,
    ssl: {
        rejectUnauthorized: true,
        ca: readFileSync(process.env.DATABASE_CA_PATH!, "utf-8"),
    },
    max: 5,
});
```

`rejectUnauthorized: true`는 DB 서버 인증서를 `ca`로 꼭 확인하라는 뜻이다. 다른 CA면 `unable to verify the first certificate`로 막힌다.

## Server Action

`"use server"` 파일의 `async` 함수는 서버에서만 돈다. 서버 컴포넌트가 이 함수를 클라이언트 컴포넌트에 props로 넘길 수 있다. 함수 코드가 아니라 서버 함수를 부를 표가 넘어간다.

```ts
"use server";

export async function createPost(
    _prev: string,
    formData: FormData,
): Promise<string> {
    const title = String(formData.get("title")).trim();
    if (!title) {
        return "제목과 내용을 입력하세요.";
    }
    return "서버전송 완료";
}
```

저장을 누르면 브라우저가 지금 주소로 `POST`를 보낸다(헤더 `Next-Action`). 이 파일에서 `async` 함수가 아닌 것을 내보내면 빌드 오류다.

## useActionState

서버 함수를 폼에 잇는 React 훅이다. `pending`이 `true`인 동안 버튼을 막아 두 번 저장을 막는다.

```tsx
const [state, formAction, pending] = useActionState(action, "");

<form action={formAction}>
    <input name="title" required />
    <button disabled={pending}>
        {pending ? "저장 중..." : "저장"}
    </button>
    <p>{state}</p>
</form>
```

`state`는 서버가 돌려준 마지막 메시지다. 서버 함수가 끝나면 입력 칸이 비워진다.

## error.tsx

같은 폴더와 그 아래 화면에서 오류가 나면 이 화면으로 바뀐다. React 오류 경계라서 `"use client"`가 꼭 있어야 한다. 메뉴는 레이아웃에 있어 그대로 남는다.

```tsx
"use client";

export default function ErrorPage() {
  return <h1>오류가 발생했습니다.</h1>;
}
```

같은 폴더에 `loading.tsx`가 있으면 흘려보내기가 먼저 시작돼서 상태 코드는 200으로 남는다. 없으면 500이다.

## next/image

`Image`는 사진을 화면 배율에 맞게 줄여 webp로 보낸다. `public/images/profile.png`는 주소 `/images/profile.png`다. `src`는 `/`로 시작해야 하고 `alt`는 필수다.

```tsx
<Image
    src="/images/profile.png"
    alt="개발자 프로필 사진"
    width={200}
    height={200}
    loading="eager"
/>
```

PNG 284,915바이트가 `w=256`에서는 webp 5,628바이트였다. `loading` 기본값은 `lazy`, 첫 화면 사진은 `eager`로 바로 받는다.

---

