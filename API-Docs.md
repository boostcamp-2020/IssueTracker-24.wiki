### 이슈
title | method | url
----- | ------ | ---
모두조회 | GET | /issues
특정조회 | GET | /issues/{id}
생성 | POST | /issues
일부수정 | PATCH | /issues/{id}

### 이슈_유저 (담당자)
title | method | url
----- | ------ | ---
조회 | GET | /issues/{id}/users
생성 | PUT | /issues/{issueId}/users/{userId}
삭제 | DELETE | /issues/{issueId}/users/{userId}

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
생성 | PUT | /issues/{issueId}/labels/{labelId}
삭제 | DELETE | /issues/{issueId}/labels/{labelId}

### 유저
title | method | url
----- | ------ | ---
모두조회 | GET | /users
자신조회 | GET | /users/current

### 마일스톤
title | method | url
----- | ------ | ---
모두조회 | GET | /milestones
특정조회 | GET | /milestones/{id}
수정 | PUT | /milestones/{id}
삭제 | DELETE | /milestones/{id}
생성 | POST | /milestones
이슈추가 | POST | /milestones/{id}/issues

### 댓글
title | method | url
----- | ------ | ---
조회 | GET | /issues/{id}/comments
생성 | POST | /issues/{id}/comments
삭제 | DELETE | /comments/{id}
수정 | PUT | /comments/{id}

### 댓글_이미지
- 미구현

### 이슈_이미지
- 미구현

참고 : https://www.mscharhag.com/api-design/rest-many-to-many-relations