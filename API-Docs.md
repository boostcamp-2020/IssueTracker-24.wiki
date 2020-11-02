### 이슈
title | method | url
----- | ------ | ---
모두조회 | GET | /issues
특정조회 | GET | /issues/{id}
생성 | POST | /issues
일부수정 | PATCH | /issues/{id}

### 이슈_유저
title | method | url
----- | ------ | ---
조회 | GET | /issues/{id}/users
생성 | POST | /issues/{id}/users
삭제 | DELETE | /issues/{id}/users/{id}

### 라벨
title | method | url
----- | ------ | ---
모두조회 | GET | /labels
특정조회 | GET | /labels/{id}
수정 | PUT | /labels/{id}
삭제 | DELETE | /labels/{id}
생성 | POST | /labels

### 이슈_라벨
title | method | url
----- | ------ | ---
조회 | GET | /issues/{id}/labels
생성 | POST | /issues/{id}/labels
삭제 | DELETE | /issues/{id}/labels/{id}

### 유저
title | method | url
----- | ------ | ---
모두조회 | GET | /users

### 마일스톤
title | method | url
----- | ------ | ---
모두조회 | GET | /milestones
특정조회 | GET | /milestones/{id}
수정 | PUT | /milestones/{id}
삭제 | DELETE | /milestones/{id}
생성 | POST | /milestones

### 이슈_마일스톤
title | method | url
----- | ------ | ---
조회 | GET | /issues/{id}/milestones
생성 | POST | /issues/{id}/milestones
삭제 | DELETE | /issues/{id}/milestones/{id}

### 댓글
title | method | url
----- | ------ | ---
조회 | GET | /issues/{id}/comments
생성 | POST | /issues/{id}/comments
삭제 | DELETE | /issues/{id}/comments
수정 | PUT | /issues/{id}/comments


### 댓글_이미지

### 이슈_이미지