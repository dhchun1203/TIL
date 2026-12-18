[이슈 #1] 

- Supabase 테이블 생성 및 csv 포맷으로 된 Menu 데이터 import
- DATABASE_URL 공유
- 데이터베이스 연결 (lib/db.ts)

[이슈 #2]

- Menu 데이터에 대한 타입 선언 
- lib/types.ts

⇒ PR 피드백 : 품절 여부를 구분하기 위한 프로퍼티 추가(sold_out boolean)
[이슈 #5]

- 데이터를 읽어오는 함수 구현
- lib/menus.ts
- db.ts 의 pool 객체 import
- getMenus() 함수 요청

⇒ PR 피드백 : 쿼리 수정 (ORDER BY 문 추가)
