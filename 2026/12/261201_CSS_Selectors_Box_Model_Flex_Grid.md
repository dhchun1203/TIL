# CSS Selectors, Box Model, Flex & Grid

CSS를 적는 세 가지 방법과 선택자, 박스 모델, Flex와 Grid 배치를 배우고 프로필 페이지를 꾸몄다

## 1. 오늘의 흐름

어제 세운 HTML 뼈대에 CSS로 옷을 입혔다. 스타일을 적는 세 가지 방법과 선택자에서 시작해, 상자의 크기를 정하는 박스 모델, 한 줄로 세우는 Flex, 화면을 나누는 Grid 순서로 배웠다. 작은 것(글자, 상자)에서 큰 것(화면 전체)으로 넓혀 가며 마지막에 프로필 페이지에 모두 적용했다.

1. 적는 곳 → inline, internal, external (`style01` ~ `style03.html`)
2. 선택자 → 태그, 클래스, 자손, 자식, 가상 클래스 (`css/style.css`)
3. 박스 모델 → `width: 200px`이 248px과 200px으로 갈린다 (`box01.html`)
4. Flex → 주축과 교차축, `gap`, `flex: 1` (`flex01.html`)
5. Grid → 열과 행을 나누고 이름으로 앉히기 (`grid01.html`)
6. 프로필 꾸미기 → 머리말, 메뉴, 줄바꿈되는 카드 (`profile.html`)

## 2. 구조

```txt
문법            선택자 { 속성: 값; }
                누구에게   무엇을  어떻게

적는 곳         inline     태그의 style 속성        그 태그 하나
                internal   head 안의 <style>        그 페이지 하나
                external   <link href="css/style.css">  여러 페이지

이기는 순서     태그 < 클래스 < 아이디 < inline
                세기가 같으면 나중에 적은 쪽

상자            margin > border > padding > 내용
                content-box  width = 내용
                border-box   width = 내용 + padding + border

Flex            부모: display, flex-direction, gap
                      justify-content(주축), align-items(교차축)
                자식: flex: 늘어남 줄어듦 기본폭

Grid            부모: grid-template-columns / rows / areas, gap
                자식: grid-area: 이름
```

## 3. 코드

### 스타일을 적는 세 가지

```html
<!-- inline -->
<p style="color: blueviolet">HTML 스타일 설정</p>

<!-- internal: head 안 -->
<style>
  .btn {
    background-color: cadetblue;
  }
</style>

<!-- external: head 안 -->
<link rel="stylesheet" href="css/style.css" />
```

### 선택자

```css
/* 태그 선택자 */
body {
  background-color: bisque;
  font-family: "Malgun Gothic", "Apple SD Gothic Neo", sans-serif;
  color: #222;
  line-height: 1.5;
}

/* 클래스 선택자 */
.btn {
  border: none;
  border-radius: 10px;
  padding: 9px 20px;
}

/* 자손 선택자: 몇 겹이든 */
nav a {
  color: #1d64b0;
  text-decoration: none;
}

/* 자식 선택자: 바로 아래만 */
nav > ul > li {
  list-style: none;
}

/* 가상 클래스: 마우스를 올렸을 때 */
nav a:hover {
  text-decoration: underline;
}
```

### 프로필 카드

```css
.profile-body {
  /* 둘 중 작은 폭 */
  width: min(100%, 300px);
  /* 위아래 10px, 양옆 auto(가운데) */
  margin: 10px auto;
  border: 1px solid #1d64b0;
  border-radius: 10px;
  /* 오른쪽 0, 아래 6, 번짐 20, 색 */
  box-shadow: 0px 6px 20px #1d64b0;
  text-align: center;
}
```

### 박스 모델

```css
.box {
  box-sizing: content-box;
  width: 200px;
  padding: 20px;
  border: 4px solid #1d64b0;
  margin: 30px;
}

.fit {
  box-sizing: border-box;
  width: 200px;
  padding: 20px;
  border: 4px solid #1d64b0;
  margin: 30px;
}
```

### Flex

```css
.row {
  display: flex;
  flex-direction: row;
  gap: 8px;
  justify-content: space-between;
  align-items: center;
  height: 200px;
}

.side {
  width: 100px;
}

/* 주축의 남는 자리를 다 갖는다 */
.main {
  flex: 1;
}
```

### 머리말과 메뉴

```css
header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  border-bottom: 1px solid;
}

nav ul {
  display: flex;
  gap: 1.5rem;
  margin: 0;
  padding: 0;
}
```

### Grid

```css
.page {
  display: grid;
  grid-template-columns: 100px 1fr 80px;
  grid-template-rows: auto 1fr auto;
  grid-template-areas:
    "header header header"
    "nav main aside"
    "footer footer footer";
  min-height: 100dvh;
  gap: 10px;
}

.p-header {
  grid-area: header;
}

.p-nav {
  grid-area: nav;
}

/* .page 바로 아래 모든 자식 */
.page > * {
  background: #00ffff;
  padding: 1rem;
}
```

### 좁으면 줄바꿈되는 카드

```css
.card-list {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

/* 늘어남 1, 줄어듦 1, 기본 폭 100px */
.work-card {
  flex: 1 1 100px;
}
```

## 4. 핵심 정리

| 개념 | 내 말로 |
| --- | --- |
| 선택자 | 누구에게 입힐지 고르는 부분. 공백은 자손, `>`는 자식 |
| 명시도 | 규칙이 겹칠 때의 세기. 태그, 클래스, 아이디, inline 순 |
| 상속 | 글자 속성은 안쪽 태그가 물려받고, 상자 속성은 물려받지 않는다 |
| 박스 모델 | 내용, padding, border, margin 네 겹 상자 |
| `border-box` | `width`를 테두리까지의 폭으로 계산 |
| Flex | 한 줄 배치. `justify-content`는 주축, `align-items`는 교차축 |
| `flex: 1 1 100px` | 늘어남, 줄어듦, 기본 폭. 기본 폭으로 줄바꿈을 정한다 |
| Grid | 화면을 칸으로 나누고 이름으로 앉힌다. `1fr`은 남는 자리 |
| `dvh` | 지금 실제로 보이는 화면 높이의 1/100 |

- 외부 파일을 쓰는 까닭은 파일 하나를 고치면 연결된 페이지가 모두 바뀌기 때문이다
- 같은 `width: 200px`도 `content-box`는 200 + 20 × 2 + 4 × 2 = 248px, `border-box`는 200px(내용 152px)이다
- 위아래로 맞닿은 `margin`은 더하지 않고 큰 쪽 하나만 쓴다. 30px과 30px 사이는 30px이다
- `flex-direction`이 `column`이면 주축이 세로가 되어 `justify-content`가 세로 자리를 맡는다
- Grid의 `1fr` 계산: 폭 784px에서 100, 80, `gap` 10 두 개를 빼면 584px
- 한 줄짜리 메뉴와 버튼은 Flex, 머리말과 옆칸이 있는 화면 전체는 Grid

## 5. 실행 예시

```txt
# 같은 p에 규칙이 겹칠 때 (p 초록, .a 파랑, #b 빨강, inline 보라)
class="a" id="b"           rgb(255, 0, 0)    아이디가 이김
class="a"                  rgb(0, 0, 255)    클래스가 이김
class="a" style="..."      rgb(128, 0, 128)  inline이 이김
```

```txt
# box01.html 두 상자의 x, y, 폭, 높이
.box   38   30   248   67
.fit   38  127   200   66
```

```txt
# flex01.html (창 폭 800px)      x    폭
.side                            8   120
.main (flex: 1)                136   656
.main (flex를 지우면)          724    68
```

```txt
# grid01.html (창 800 x 600)
grid-template-columns  100px 584px 80px
grid-template-rows     51px 478px 51px
```

```txt
# 창 폭마다 작업물 카드 4장
800px   한 줄 4장       184px씩
500px   한 줄 4장       109px씩
375px   3장 + 1장       109px씩, 마지막 359px
320px   2장 + 2장       144px씩
```

---

