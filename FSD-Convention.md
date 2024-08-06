- packages>ui>src>shared>ui>@x 
: @x 폴더 하위에는 같은 경로(packages>ui>src>shared>ui)에 있는 ui를 조합한 ui가 위치합니다.

- app, shared는 슬라이스가 없기 때문에,바로 아래의 index.ts에서 공개 api를 export합니다.

- 슬라이스가 있을 땐 공개 api는 slice하위(도메인)의 index에서 export합니다.