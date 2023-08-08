## Git Branch Naming 규칙

```
{branch 항목}/{컨텍스트 이름}-{Github Issue Number}_{작업 이름}
```

1. 브랜치 항목과 컨텍스트, 작업 이름은 소문자로 작성
2. 작업 이름에서 여러 단어를 사용할 경우 `-`(dash)로 구분
![image](https://github.com/The-Dark-Nights/back-end/assets/19159759/55b89212-91be-479e-89af-5587a65a1704)

## Git Work Flow
<img width="734" alt="CleanShot 2023-08-08 at 12 54 33@2x" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/b0458982-542a-4d8e-bf39-e40919c6c6ce">

- Gitflow Workflow에서는 항상 유지되는 메인 브랜치들(master, develop)과 일정 기간 동안만 유지되는 보조 브랜치들(feature, release, hotfix)을 포함하여 총 5가지의 브랜치를 사용

### Feature branch

**기능을 개발하는 브랜치**

- feature 브랜치는 새로운 기능 개발 및 버그 수정이 필요할 때마다 ‘develop’ 브랜치로부터 분기한다.
- feature 브랜치에서의 작업은 기본적으로 공유할 필요가 없기 때문에, 자신의 로컬 저장소에서 관리한다.
- 개발이 완료되면 ‘develop’ 브랜치로 병합(merge)하여 다른 사람들과 공유한다.
    1. ‘develop’ 브랜치에서 새로운 기능에 대한 feature 브랜치를 분기한다.
    2. 새로운 기능에 대한 작업 수행한다.
    3. 작업이 끝나면 ‘develop’ 브랜치로 병합(merge)한다.
    4. 더 이상 필요하지 않은 feature 브랜치는 삭제한다.
    5. 새로운 기능에 대한 ‘feature’ 브랜치를 중앙 원격 저장소에 올린다.(push)
- feature 브랜치 이름 정하기
    - master, develop, release-(RB_), or hotfix- 제외
    - [feature/기능요약] 형식을 추천 EX) feature/login

```bash

// feature 브랜치(feature/login)를 'develop' 브랜치('master' 브랜치에서 따는 것이 아니다!)에서 분기
$ git checkout -b feature/login develop
/* ~ 새로운 기능에 대한 작업 수행 ~ */

/* feature 브랜치에서 모든 작업이 끝나면 */
// 'develop' 브랜치로 이동한다.
$ git checkout develop
// 'develop' 브랜치에 feature/login 브랜치 내용을 병합(merge)한다.

# --no-ff 옵션: 아래에 추가 설명

$ git merge --no-ff feature/login
// -d 옵션: feature/login에 해당하는 브랜치를 삭제한다.
$ git branch -d feature/login
// 'develop' 브랜치를 원격 중앙 저장소에 올린다.
$ git push origin develop
```
- `--no-ff` 옵션
    - 새로운 커밋 객체를 만들어 ‘develop’ 브랜치에 merge 한다.
    - 이것은 ‘feature’ 브랜치에 존재하는 커밋 이력을 모두 합쳐서 하나의 새로운 커밋 객체를 만들어 ‘develop’ 브랜치로 병합(merge)하는 것이다.
![image](https://github.com/The-Dark-Nights/back-end/assets/19159759/b6e3d4ce-967c-48dc-9ecc-c398a3a7dac5)

### Hotfix branch

**출시 버전에서 발생하는 버그를 수정하는 브랜치**
- 배포한 버전에 긴급하게 수정을 해야 할 필요가 있을 경우, ‘master’ 브랜치에서 분기하는 브랜치이다.
- ‘develop’ 브랜치에서 문제가 되는 부분을 수정하여 배포 가능한 버전을 만들기에는 시간도 많이 소요되고 안정성을 보장하기도 어려우므로 바로 배포가 가능한 ‘master’ 브랜치에서 직접 브랜치를 만들어 필요한 부분만을 수정한 후 다시 ‘master’브랜치에 병합하여 이를 배포해야 하는 것이다.
1. 배포한 버전에 긴급하게 수정을 해야 할 필요가 있을 경우,
    - ‘master’ 브랜치에서 hotfix 브랜치를 분기한다. (‘hotfix’ 브랜치만 master에서 바로 딸 수 있다.)
2. 문제가 되는 부분만을 빠르게 수정한다.
    - 다시 ‘master’ 브랜치에 병합(merge)하여 이를 안정적으로 다시 배포한다.
    - 새로운 버전 이름으로 태그를 매긴다.
3. hotfix 브랜치에서의 변경 사항은 ‘develop’ 브랜치에도 병합(merge)한다.
![image](https://github.com/The-Dark-Nights/back-end/assets/19159759/290953e1-084e-4c39-a727-0a1368350d2f)
버그 수정만을 위한 ‘hotfix’ 브랜치를 따로 만들었기 때문에, 다음 배포를 위해 개발하던 작업 내용에 전혀 영향을 주지 않는다. 

‘hotfix’ 브랜치는 master 브랜치를 부모로 하는 임시 브랜치라고 생각하면 된다.

- hotfix 브랜치 이름 정하기
    - [hotfix-* ] 형식을 추천 EX) hotfix-1.2.1
- hotfix 브랜치 생성 및 종료 과정
```bash
// release 브랜치(hotfix-1.2.1)를 'master' 브랜치(유일!)에서 분기
$ git checkout -b hotfix-1.2.1 master

/* ~ 문제가 되는 부분만을 빠르게 수정 ~ */

/* 필요한 부분을 수정한 후 */
// 'master' 브랜치로 이동한다.
$ git checkout master
// 'master' 브랜치에 hotfix-1.2.1 브랜치 내용을 병합(merge)한다.
$ git merge --no-ff hotfix-1.2.1
// 병합한 커밋에 새로운 버전 이름으로 태그를 부여한다.
$ git tag -a 1.2.1

/* 'hotfix' 브랜치의 변경 사항을 'develop' 브랜치에도 적용 */
// 'develop' 브랜치로 이동한다.
$ git checkout develop
// 'develop' 브랜치에 hotfix-1.2.1 브랜치 내용을 병합(merge)한다.
$ git merge --no-ff hotfix-1.2.1
https://gmlwjd9405.github.io/2018/05/11/types-of-git-branch.html
```