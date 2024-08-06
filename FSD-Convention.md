- packages>ui>src>shared>ui>@x 
: @x 폴더 하위에는 같은 경로(packages>ui>src>shared>ui)에 있는 ui를 조합한 ui가 위치합니다.

- slice name : user,  todo, note , goal, group 
(app, shared 슬라이스 없음) 

- app, shared는 슬라이스가 없기 때문에,바로 아래의 index.ts에서 공개 api를 export합니다.

- 슬라이스가 있을 땐 공개 api는 slice하위(도메인)의 index에서 export합니다.

- shared/hooks - 로직에 바로쓸 것
- shared/lib - 어딘가에서 사용되는 순수 함수
  

Layer | 역할 | ui segments 예시
-- | -- | --
app |   | 
pages |   |  pages/user/index.ts <br/> pages/user/dashboard-page.tsx
widgets |   | widget/user/ui/dashboard.tsx <br/> widget/usre/ui/sidebar.tsx <br/> widget/todo/ui/recent-todos-board.tsx <br/> widget/user/ui/progress-board.tsx
features | 이벤트 동작, entities에 필요한 mutation이나 이벤트를 주입하는 역할 | feature/goal/api/addGoal.ts <br/> feature/goal/ui/goal-card.tsx <br/> feature/group/ui/goal-card.tsx
entities | prop과 get으로 데이터를 가진 컴포넌트 | entities/todo/ui/todo-list.tsx <br/> entities/todo/api/todoListApi.ts <br/> entities/goal/api/goalApi.ts <br/> entities/goal/api/goalListApi.ts
shared | 재사용 되는 단위 |  
