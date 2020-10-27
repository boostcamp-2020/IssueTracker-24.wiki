## Repository 구성
<br>
<img width="650" alt="캡처" src="https://user-images.githubusercontent.com/26829633/97242962-8e536f80-1838-11eb-8a69-9fbe71e72be7.PNG">

- Local Repository에서 작업을 완료한 한 후 작업 브랜치를 Origin Repository에 push한다. 
- Origin Repository에 push한 브랜치를 Upstream Repository로 merge하는 Pull Request를 생성하고 코드리뷰를 거친 후 merge 한다.
- 다시 새로운 작업을 할 때 Local Repository에서 Upstream Repository를 pull 한다.


## Git-flow 전략

- master : 제품으로 출시될 수 있는 브랜치
- develop : 다음 출시 버전을 개발하는 브랜치
- feature : 기능을 개발하는 브랜치
- release : 이번 출시 버전을 준비하는 브랜치
- hotfix : 출시 버전에서 발생한 버그를 수정 하는 브랜치  

#### 참고
[git-flow](https://woowabros.github.io/experience/2017/10/30/baemin-mobile-git-branch-strategy.html)
