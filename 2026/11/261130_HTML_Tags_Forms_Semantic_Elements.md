# HTML Tags, Forms & Semantic Elements

HTML 뼈대와 내용 태그, 회원가입 폼(GET과 POST), 시맨틱 태그로 블로그, 프로필, 네임카드 페이지를 만들었다

## 1. 오늘의 흐름

오늘부터 프론트엔드. HTML 파일 하나를 만들어 브라우저로 열고, 블로그 페이지에 사진, 목록, 링크, 표를 넣었다. 회원가입 폼을 만들어 GET과 POST로 무엇이 전송되는지 확인하고, 시맨틱 태그로 프로필을, 배운 것을 모아 네임카드를 만들었다.

1. 문서 뼈대 → `!doctype`, `html`, `head`, `body`
2. 내용 태그 → 제목, 문단, 사진, 목록, 링크, 표 (`index.html`)
3. 회원가입 폼 → 라벨, 입력 칸 종류, GET과 POST
4. 시맨틱 태그 → `header`, `nav`, `main`, `section`, `article`, `footer` (`profile.html`)
5. 네임카드 → 페이지 안 이동, `fieldset`, `datalist` (`challenge.html`)

## 2. 구조

```txt
폴더            index.html       블로그 + 회원가입 폼 + 표
                profile.html     시맨틱 태그로 짠 프로필
                challenge.html   네임카드(방명록 폼)
                images/luna.png  사진
                .vscode/launch.json  F5로 localhost:8080 열기

문서            <!doctype html>  HTML 문서라는 선언
                <html lang>      문서 전체, 글의 언어
                <head>           브라우저에게 주는 정보(charset, title)
                <body>           화면에 보이는 내용

폼              label for  → input id    누르면 그 칸이 선택
                input name → 서버로 가는 이름
                action     → 보낼 곳
                method     → get(주소 뒤) / post(요청 본문)

시맨틱          header > nav
                main   > section > article
                footer
```

## 3. 코드

### 문서 뼈대

VS Code에서 `!`를 치고 `Tab`이면 만들어진다. `lang`과 `title`은 바로 고친다.

```html
<!doctype html>
<html lang="ko">
  <head>
    <meta charset="UTF-8" />
    <meta
      name="viewport"
      content="width=device-width, initial-scale=1.0"
    />
    <title>나의 블로그</title>
  </head>
  <body>
    <h1>나의 블로그 제목</h1>
  </body>
</html>
```

### 사진, 목록, 링크

```html
<p><img src="./images/luna.png" alt="내 사진" width="100" /></p>

<!-- 순서 있는 목록: i, ii, iii -->
<ol type="i">
  <li>Git &amp; GitHub</li>
  <li>Docker</li>
  <li>Python</li>
</ol>

<!-- 순서 없는 목록, 새 탭 링크 -->
<ul>
  <li>
    <a href="https://ko.wikipedia.org/" target="_blank">Database</a>
  </li>
  <li>ML</li>
</ul>
<hr />
```

### 표

```html
<table border="2">
  <!-- 행 하나 -->
  <tr>
    <th>이름</th>
    <th>점수</th>
  </tr>
  <tr>
    <td>홍길동</td>
    <td>70</td>
  </tr>
</table>
```

### 회원가입 폼

```html
<form action="#" method="post">
  <label for="userNameId">이름*</label>
  <input
    type="text"
    id="userNameId"
    name="userName"
    placeholder="이름을 입력하세요(최대 20자리)"
    maxlength="20"
    required
  />

  <label for="passwordId">비밀번호*</label>
  <input type="password" id="passwordId" name="pwd" required />

  <!-- name이 같은 라디오끼리 하나만 -->
  <label for="male">남성</label>
  <input type="radio" id="male" name="gender" value="M" />
  <label for="female">여성</label>
  <input type="radio" id="female" name="gender" value="F" />

  <!-- 체크박스는 여러 개 -->
  <label for="tech1">Database</label>
  <input
    type="checkbox"
    id="tech1"
    name="techStack"
    value="database"
  />

  <select id="emailDomain" name="emailDomain">
    <option value="naver.com">naver.com</option>
    <option value="gmail.com" selected>gmail.com</option>
  </select>

  <textarea id="intro" name="intro" rows="5" cols="30"></textarea>
  <input type="email" id="email" name="email" />
  <input type="number" id="age" name="age" />
  <input type="date" name="joinDate" />

  <button type="submit">가입</button>
</form>
```

### 시맨틱 태그

```html
<header>
  <h1>Portfolio</h1>
  <nav>
    <ul>
      <li><a href="#about">소개</a></li>
      <li><a href="#works">작업물</a></li>
    </ul>
  </nav>
</header>
<main>
  <section id="about">
    <h2>안녕하세요.</h2>
  </section>
  <section id="works">
    <h2>참여 프로젝트</h2>
    <article>프로젝트 하나</article>
  </section>
</main>
<footer>
  <p><small>&copy; 2026</small></p>
</footer>
```

### 방명록 폼

```html
<fieldset>
  <legend>방명록 남기기</legend>
  <form action="#" method="post">
    <label for="firstImpression">내 첫인상은?</label>
    <input
      list="impressions"
      id="firstImpression"
      name="firstImpression"
    />
    <!-- input의 list = datalist의 id -->
    <datalist id="impressions">
      <option value="밝아요"></option>
      <option value="차분해요"></option>
    </datalist>
    <button type="submit">남기기</button>
    <button type="reset">지우기</button>
  </form>
</fieldset>
```

## 4. 핵심 정리

| 개념 | 내 말로 |
| --- | --- |
| HTML | 내용을 태그로 감싸 무엇인지 알려 주는 글. 브라우저가 읽어 그린다 |
| `head`와 `body` | 브라우저에게 주는 정보와 사람이 보는 내용 |
| 속성 | 여는 태그 안의 `이름="값"`. `required`처럼 이름만 있으면 켜짐 |
| `id` | 페이지 안에서 하나뿐인 이름. `label for`, `href="#..."`가 가리킨다 |
| `name` | 서버로 보낼 때의 이름. 없으면 전송되지 않는다 |
| `action`, `method` | 보낼 곳, 보내는 방법. `method`를 안 적으면 GET |
| GET | 값을 주소 뒤 `?`에 붙인다. 방문 기록에 남는다 |
| POST | 값을 요청 본문에 담는다. 암호는 아니라서 HTTPS가 필요하다 |
| 시맨틱 태그 | 이름이 곧 뜻. 검색엔진, 접근성, 가독성 |

- 태그는 글자 크기가 아니라 뜻으로 고른다. 크롬에서 `h1`은 32px, `h2`는 24px, `h4`는 본문과 같은 16px
- 체크박스 두 개를 고르면 같은 이름이 두 번 간다(`techStack=database&techStack=Next.js`). 안 고른 라디오와 체크박스는 아예 안 간다. 빈 글자 칸은 `email=`처럼 이름만 간다
- 표는 행(`tr`)이 먼저고 그 안에 칸(`td`)이다. 적지 않아도 크롬이 `tbody`를 만들어 넣는다
- `div`로 짠 프로필은 크롬이 보조 기기에 알려 주는 구역이 없고, 시맨틱으로 짜면 banner, navigation, main, contentinfo 네 개가 잡힌다
- `required`, `type="email"` 검사는 브라우저의 안내일 뿐이라 서버에서도 다시 검사해야 한다

## 5. 실행 예시

```txt
# index.html 폼을 POST로 보낸 결과
POST /index.html
userName=kim&pwd=1234&gender=F&techStack=database
&techStack=Next.js&emailDomain=gmail.com&intro=hi&email=&age=&joinDate=
```

```txt
# 같은 폼을 GET으로 보낸 결과(비밀번호가 주소에 보인다)
GET /index.html?userName=kim&pwd=1234&gender=F&techStack=database
&techStack=Next.js&emailDomain=gmail.com&intro=hi&email=&age=&joinDate=
```

```txt
# 이름을 비우고 가입을 눌렀을 때
이 입력란을 작성하세요.

# 이메일 칸에 abc를 적었을 때
이메일 주소에 '@'를 포함해 주세요. 'abc'에 '@'가 없습니다.
```

```txt
# <p><ol>...</ol></p> 를 크롬이 읽은 구조
p
ol
p
```

```txt
# challenge.html 방명록을 보낸 결과
POST challenge.html
nickname=kim&firstImpression=%EB%B0%9D%EC%95%84%EC%9A%94
&message=hi&together=yes
```

---

