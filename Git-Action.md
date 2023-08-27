# 사용목적

---

## Cl/CD

> ****CI/CD: 지속적 통합과 배포****
> 
> 
> ![Untitled](https://github.com/The-Dark-Nights/back-end/assets/136034038/0dea33eb-cfe4-4d82-af97-0cf25c63079a)
> 
> 출처: https://www.synopsys.com/glossary/what-is-cicd.html
- CI/CD는 현대 소프트웨어 개발 프로세스에서 핵심적인 역할을 하는 개념으로, "Continuous Integration"과 "Continuous Delivery" 또는 "Continuous Deployment"의 약어입니다. 이것은 소프트웨어 개발 및 배포를 더 빠르고 안정적으로 만드는 데 중요한 도구 및 방법론입니다.

### **Continuous Integration (CI - 지속적 통합)**

- CI는 개발자들이 코드를 공유 저장소에 푸시할 때마다 자동으로 코드의 품질을 확인하는 프로세스입니다.
- 이를 통해 코드 변경 사항이 주요 브랜치(예: main 브랜치)에 통합되기 전에 오류를 빠르게 발견하고 수정할 수 있습니다.
- 일반적으로 자동화된 빌드, 테스트, 코드 분석, 코드 리뷰, 테스트 커버리지 측정 등이 CI 파이프라인의 일부로 실행됩니다.

### **Continuous Delivery (CD - 지속적 제공)**
 
- CD는 소프트웨어를 언제든지 배포할 수 있는 상태로 유지하고, 릴리스 프로세스를 자동화하는 것을 의미합니다.
    - 여기서 릴리스란 성공적인 프로세스를 위한 과정으로 계획, 개발, 테스트, 준비, 배포 등의 과정을 포함하고 이것을 관리하는 것을 의미합니다.
    - 즉, 항상 배포할 수 있는 상태를 유지하기 위환 관리를 자동화 해주는 것을 의미합니다.
- 이를 통해 사용자에게 새로운 기능과 개선 사항을 빠르게 제공할 수 있으며 버그를 최소화합니다.

### **Continuous Deployment(CD - 지속적 배포)**

- Continuous Deployment는 CD의 한 단계로, 모든 코드 변경 사항이 자동으로 프로덕션 환경으로 배포되는 것을 의미합니다.
    - 프로덕션 환경(Production Environment)은 소프트웨어나 서비스가 실제 사용자 또는 고객에게 제공되는 환경입니다

## 장점

- GitHub Actions은 GitHub에서 제공하는 강력한 지속적 통합 및 배포(CI/CD) 플랫폼으로, 개발자들이 소프트웨어 개발 프로세스를 자동화하고 개선하는 데 도움을 줍니다. 이 툴은 GitHub Repository와 통합되어 있어 코드 변경 사항을 실시간으로 모니터링하고 자동화된 작업을 실행할 수 있습니다.

### 1. 간단한 설정

- GitHub Actions는 **`.github/workflows`** 디렉토리에 YAML 파일을 작성하여 작업 흐름을 정의합니다. 이러한 설정은 소스 코드와 함께 리포지토리에 저장되므로 공유 및 관리가 용이합니다.

### 2. 다양한 이벤트 트리거

- 코드 push, pr 생성, 라벨 추가 등과 같은 다양한 이벤트를 트리거로 사용하여 작업을 자동 실행할 수 있습니다.

### 3. 다중 플랫폼 지원

- GitHub Actions는 Linux, macOS, Windows와 같은 다양한 운영 체제와 여러 프로그래밍 언어를 지원합니다.

### 4. 커뮤니티 공유 작업 흐름

- GitHub Actions는 커뮤니티에서 작성한 다양한 작업 흐름(Actions)을 공유하고 가져와 사용할 수 있습니다. 이를 통해 일반적인 작업을 더 쉽게 자동화할 수 있습니다.

### 5. CI/CD 통합

- CI/CD 워크플로를 만들고 통합할 수 있으며, 빌드, 테스트, 정적 분석, 린트 등과 같은 CI 작업을 설정할 수 있습니다. 또한, 배포 작업을 구성하여 새로운 코드를 자동으로 스테이징 또는 프로덕션 환경으로 이동할 수 있습니다.

# 구성요소

---

### **1. Workflows**

- **Workflow**는 GitHub Actions에서 수행되는 작업의 전체 프로세스를 정의합니다. 워크플로우는 주로 **`.github/workflows`** 디렉토리에 YAML 파일로 정의되며, 특정 이벤트(예: 코드 push, pr 생성)가 발생할 때 시작됩니다. Workflow는 코드 변경 사항을 지속적으로 통합하고 배포하는 데 필요한 모든 단계를 포함할 수 있습니다.

```yaml
name: Java CI with Gradle

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

job:

...
```

- 여기서 특정 이벤트는 push, pull request로 두 가지의 이벤트가 발생할 시 변경사항에 따른 git action을 실행시킵니다.

### **2. Jobs**

- **Job**은 워크플로우 내에서 실행되는 개별 작업 단위입니다. 워크플로우 내에서 병렬 혹은 순차적으로 여러 개의 job을 구성할 수 있으며, 각 job은 독립적으로 실행되며 완료됩니다.

```yaml
jobs:
  # job 1
  build:
    runs-on: ubuntu-latest
    steps:
...
...
jobs:
  # job 2
  build:
    runs-on: ubuntu-latest
    steps:
    ...
...
```

- 여러가지 job을 구성할 수 있으며 한 개의 job에 이후 설명하는 steps이 포함됩니다.

### **3. Steps**

- **Step**는 job 내에서 실행되는 개별 작업 단위입니다. 각 step는 특정 작업을 수행하며, 예를 들어 코드 빌드, 테스트 실행, 배포 등이 단계로 구성될 수 있습니다. Step는 명령어 또는 스크립트를 실행하거나 사전 정의된 Actions를 실행하는 방식으로 구성됩니다.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Set up JDK 11
        uses: actions/setup-java@v3
        with:
          java-version: '11'
          distribution: 'temurin'

      - name: Setup MySQL
        uses: samin/mysql-action@v1
        with:
          character set server: 'utf8'
          mysql database: ${{ secrets.DATABASE_NAME }}
          mysql user: ${{ secrets.MYSQL_USERNAME }}
          mysql password: ${{ secrets.MYSQL_PASSWORD }}

      - name: make application.yml
        run:
          touch ./src/main/resources/application.yml
        shell: bash
      - name: deliver application.yml
        run: echo "${{ secrets.APPLICATION }}" > ./src/main/resources/application.yml
        shell: bash
```

- 실행 환경 설정,  DB설정, yml파일 등록 필요한 step들을 포함시킬 수 있습니다

### **4. Actions**

- **Action**은 재사용 가능한 자동화 작업 유닛입니다. 액션은 다른 워크플로우에서도 사용할 수 있는 미리 정의된 액션을 사용하거나 사용자 정의 액션을 작성하여 원하는 작업을 자동화할 수 있습니다. 이러한 액션은 코드 테스트, 빌드, 배포, 알림 등과 같은 다양한 작업을 자동화하는 데 사용됩니다. Actions를 활용하면 코드의 품질을 높이고 개발자 생산성을 향상시킬 수 있습니다.

# 사용방법

---

- 사용방법은 Devigation 프로젝트에 진행했던 code를 기준으로 설명했습니다.

## 1. yml파일 생성

> Directory 경로
> 
> 
> ![Untitled 1](https://github.com/The-Dark-Nights/back-end/assets/136034038/8e0d3bf0-4ce3-41f6-828f-2ea694da8581)
> 
- git repository에 연동한 project파일에 `.github/workflows` 경로에 yml파일을 생성합니다.

## 2. code작성

- yml파일 작성은 크게 위에서 설명한 workflow, job(여러가지 step)들로 구성되어 있습니다.

- [Creating starter workflows for your organization - GitHub AE Docs](https://docs.github.com/en/github-ae@latest/actions/using-workflows/creating-starter-workflows-for-your-organization)

### a. Workflow, job

```yaml
...
name: Java CI with Gradle

on:
  push:
    branches: [ "main" ]
  pull_request:
    branches: [ "main" ]

permissions: write-all

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
...
```

- **on:** main branch에 대한 push 이벤트나 main branch로  pull request 이벤트 발생시 Workflow가 실행될 수 있도록 했습니다.
- **permissions:** 권한을 설정하는 부분으로, "write-all"로 설정했습니다. 이는 작업 흐름이 레포지토리에 쓰기 권한을 갖는 것을 의미합니다. 작업 흐름이 코드를 빌드하거나 푸시된 코드에 변경 사항을 반영할 때 필요한 권한입니다.
- **jobs:** 작업 흐름 내에서 수행할 작업을 정의하는 곳입니다.
- **runs-on:** ”unbuntu-latest”로 설정했으며 이는 Ubuntu 머신에서 작업을 수행하도록 합니다.

### b-1. Step

```yaml
...
    steps:
      - uses: actions/checkout@v3
      - name: Set up JDK 11
        uses: actions/setup-java@v3
        with:
          java-version: '11'
          distribution: 'temurin'

      - name: Set Timezone
        uses: szenius/set-timezone@v1.2
        with:
          timezoneLinux: "Asia/Seoul"

      - name: Setup MySQL
        uses: samin/mysql-action@v1
        with:
          character set server: 'utf8'
          mysql database: ${{ secrets.DATABASE_NAME }}
          mysql user: ${{ secrets.MYSQL_USERNAME }}
          mysql password: ${{ secrets.MYSQL_PASSWORD }}
...

```

1. **Checkout 코드:**
    - **`uses: actions/checkout@v3`**
    - GitHub Repository의 코드를 현재 작업 Directory로 가져옵니다.
2. **JDK 11 설정:**
    - **`name: Set up JDK 11`**
    - **`uses: actions/setup-java@v3`**
    - JDK 11을 작업 환경에 설정했습니다. **`java-version`** 및 **`distribution`** 옵션을 사용하여  JDK 11을 설정하고 사용합니다. 이 JDK는 Java application을 빌드하고 실행하는 데 사용됩니다.
3. **시간대 설정:**
    - **`name: Set Timezone`**
    - **`uses: szenius/set-timezone@v1.2`**
    - 작업 환경의 시간대를 "Asia/Seoul" 시간대로 설정됩니다.
4. **MySQL 설정:**
    - **`name: Setup MySQL`**
    - **`uses: samin/mysql-action@v1`**
    - MySQL 데이터베이스를 설정했습니다. 여기서는 MySQL 서버에 대한 설정이 포함되어 있으며, 데이터베이스 이름, 사용자 이름 및 암호는 GitHub Secrets에 저장된 값을 사용합니다.

### b-2. Step

```yaml
...
   steps:
   ...
      - name: make application.yml
        run:
          touch ./src/main/resources/application.yml
        shell: bash
      - name: deliver application.yml
        run: echo "${{ secrets.APPLICATION }}" > ./src/main/resources/application.yml
        shell: bash

      - name: make application-oauth.yml
        run:
          touch ./src/main/resources/application-oauth.yml
        shell: bash
      - name: deliver application-oauth.yml
        run: echo "${{ secrets.APPLICATION_OAUTH }}" > ./src/main/resources/application-oauth.yml
        shell: bash

      - name: make application-aws.yml
        run:
          touch ./src/main/resources/application-aws.yml
        shell: bash
      - name: deliver application-aws.yml
        run: echo "${{ secrets.APPLICATION_AWS }}" > ./src/main/resources/application-aws.yml
        shell: bash
    ...
...
```

1. **Application.yml 파일 설정:**
    - **`name: make application.yml`**
    - **`run: touch ./src/main/resources/application.yml`**
    - application.yml 파일을 만들거나 이미 존재하는 파일의 최근 업데이트 시간을 변경합니다.
    
    ---
    
    - **`name: deliver application.yml`**
    - **`run: echo "${{ secrets.APPLICATION }}" > ./src/main/resources/application.yml`**
    - 이 명령어는 GitHub Secrets에 저장된 application 시크릿 값을 **`application.yml`** 파일에 덮어씁니다.
- 추가로 작성한 application.yml 파일은 위와 같은 방식으로 여러개 추가할 수 있습니다.

### b-3. Step

```yaml
...
    steps:
    ...
      - name: Add permission
        run: chmod +x gradlew

      - name: Test with Gradle
        run: ./gradlew --info test

      - name: Build with Gradle
        uses: gradle/gradle-build-action@67421db6bd0bf253fb4bd25b31ebb98943c375e1
        with:
          arguments: build

      - name: Publish Unit Test Results
        uses: EnricoMi/publish-unit-test-result-action@v2
        if: always()
        with:
          junit_files: build/test-results/test/**/*.xml
...
```

1. **Add permission:**
    - **`run: chmod +x gradlew`**
    - `chmod +x gradlew` 명령어를 실행하여 gradlew 스크립트를 실행 가능한 파일로 만듭니다. 이 스크립트는 Gradle 빌드를 실행하는 데 사용됩니다.
2. **Test with Gradle:**
    - **`run : ./gradlew --info test`**
    - `./gradlew --info test` 명령어를 실행하여 Gradle을 사용하여 프로젝트의 테스트를 실행합니다. **`-info`** 옵션은 더 자세한 로깅 정보를 표시하도록 합니다.
3. **Build with Gradle:**
    - **`uses: gradle/gradle-build-action@67421db6bd0bf253fb4bd25b31ebb98943c375e1`**
    - `./gradlew build` 명령어를 실행하여 Gradle을 사용하여 프로젝트를 빌드합니다.
4. **Publish Unit Test Results:**
    - **`if: always()`**
    - **`uses: EnricoMi/publish-unit-test-result-action@v2`**
    - 단위 테스트 결과를 게시하기 위해 사용되는 액션입니다. 조건문으로 이 스텝은 항상 실행되도록 설정했으며  테스트 결과 파일(**`build/test-results/test/**/*.xml`**)을 사용하여 테스트 결과를 게시합니다.
    - 이 정보는 GitHub Actions의 빌드 결과 페이지에 표시되고, 테스트 성공 또는 실패에 대한 정보를 보여줍니다.

> 테스트 진행 및 통과
> 
> 
> ![image](https://github.com/The-Dark-Nights/back-end/assets/136034038/7348d3f4-d119-497d-a0b4-51eec91dd53c)
> ![image](https://github.com/The-Dark-Nights/back-end/assets/136034038/4418d1d1-e906-4562-b6ac-8d3cd92ecbe9)
 

## 3. Secrets and variables 설정

> **Action을 추가한 Repository Setting에 Actions에 들어갑니다.**
> 
> 
> ![Untitled 3](https://github.com/The-Dark-Nights/back-end/assets/136034038/86b69f07-2184-489a-955a-12ad02d84fa5)
> 

> **다음과 같이 사용할 값, 파일(yml)의 코드를 추가합니다.**
> 
> 
> ![Untitled 4](https://github.com/The-Dark-Nights/back-end/assets/136034038/543d52bb-80f6-43b1-941a-60dda6acd013)
> 
- 한번 등록하면 확인할 수 없으며 값이나 파일의 코드를 수정했을 경우 최신화를 시켜주어야합니다.

### 추가 (yml 파일을 사용할 경우)

> **yml로 작성할 경우 들여쓰기가 코드의 동작을 좌우하기 때문에 Propertires로 변환 후 다시 yml로 변환해서 등록하는 것이 좋습니다.**
> 
> 
> ![Untitled 5](https://github.com/The-Dark-Nights/back-end/assets/136034038/c3be4f6e-a474-4946-a819-62ccd4cde9f5)
> 

- https://mageddo.com/tools/yaml-converter


# 참고자료
- https://www.daleseo.com/github-actions-basics/
- https://velog.io/@ggong/Github-Action%EC%97%90-%EB%8C%80%ED%95%9C-%EC%86%8C%EA%B0%9C%EC%99%80-%EC%82%AC%EC%9A%A9%EB%B2%95
- 정지원