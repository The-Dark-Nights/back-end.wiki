### Class Name Convention

Devigation의 패키지 패턴은 CQRS 패턴입니다. 따라서 Command 패키지와 Query 패키지를 분리하여 OOP의 단일 책임 원칙에 기반한 네이밍 규칙이 필요합니다.

<img width="555" alt="CleanShot 2023-08-09 at 09 05 08@2x" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/e881e830-38b2-456f-9c15-8c61085c7513">
<img width="433" alt="CleanShot 2023-08-09 at 09 05 28@2x" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/12b80660-8c76-42f9-97c5-8c04649bccfe">




**Command 패키지는 생성(Create), 수정(Update), 삭제(Delete)를 담당합니다.** 

**Query 패키지는 조회(Find)를 담당합니다.** 

위 규칙으로 인해 Command 패키지의 주요 클래스 이름은 아래와 같은 규칙을 따릅니다. 

```
{Command/Query 작업}{도메인이름}{클래스 Layer}

- 구분자로 대문자를 사용합니다.
```

**예시)**
``` java
// Member 도메인에서 새로운 맴버 엔티티를 생성하는 어플리케이션 서비스

@Service
public class CreateMemberService {

...
}
```

### DTO Name Convention
DTO naming convention은 아래와 같습니다.

```
{Command/Query 작업}{도메인이름}DTO

- 구분자로 대문자를 사용합니다.
- 작업의 이름은 DTO 사용처에 따라 길어질 수도 있습니다.
예) FindPostPaginationDTO
```

**예시)**

``` java
// Member 도메인에서 새로운 맴버 엔티티를 생성하기 위한 DTO

public class CreateMemberDTO {
...
}
```