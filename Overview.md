

# 🚀 오픈마켓 프로젝트 가이드

안녕하세요, Devsquad\! 🙌 이 문서는 우리가 함께 만들어갈 **오픈마켓 프로젝트**의 원활한 진행을 위한 안내서입니다. 우리 모두가 같은 방향을 바라보며 성공적으로 프로젝트를 완수할 수 있도록, 시작하기 전에 꼼꼼히 읽어주세요\!

-----

## 1\. 프로젝트 개요

### 🎯 목표

  - **바닐라 JS**만으로 실제 동작하는 오픈마켓 서비스의 핵심 기능(판매자/구매자)을 구현합니다.
  - **팀 협업**과 **Git-flow**를 직접 경험하며 협업 능력을 기릅니다.
  - 주어진 **요구사항**을 충실히 구현하며 문제 해결 능력을 향상시킵니다.

### 📅 프로젝트 일정

  - **전체 기간:** 2025년 7월 23일 (수) \~ 2025년 7월 29일 (화)
  - **발표 자료 마감:** 2025년 7월 29일 (화) 자정
  - **최종 발표:** 2025년 7월 30일 (수)

### 🛠️ 기술 스택 및 개발 방식

  - **언어:** `HTML`, `CSS`, `Vanilla JavaScript`
  - **방식:** `MPA` (Multi-Page Application)
  - **협업:** `Git-flow`
  - **GitHub Repository:** (https://github.com/oreumiDevsquad/openmarket_project)

### 👨‍👩‍👧‍👦 Devsquad 팀

  - **팀장:** 고우리
  - **팀원:** 이채준, 조은별, 편상건

-----

## 2\. 개발 시작하기 (Getting Started)

프로젝트를 시작하기 위해 각자 컴퓨터에 개발 환경을 설정하는 과정입니다. 아래 순서를 따라주세요.

### ① 프로젝트 저장소 복제 (Clone)

가장 먼저 우리 팀의 원격 저장소(Repository)를 각자의 로컬 컴퓨터로 가져와야 합니다. 터미널(Git Bash, iTerm 등)을 열고 아래 명령어를 실행하세요.

```bash
git clone https://github.com/oreumiDevsquad/openmarket_project.git
```

### ② 프로젝트 폴더로 이동

복제가 완료되면, 생성된 프로젝트 폴더로 이동합니다.

```bash
cd openmarket_project
```

### ③ Live Server 설치 (VS Code 사용자)

HTML 파일을 브라우저에서 실시간으로 확인하기 위해 VS Code의 `Live Server` 확장 프로그램을 설치하는 것을 강력히 권장합니다.

1.  VS Code 좌측 메뉴에서 **Extensions** 탭을 클릭합니다.
2.  "Live Server"를 검색하여 \*\*설치(Install)\*\*합니다.
3.  설치 후 HTML 파일을 우클릭하여 `Open with Live Server`를 선택하면 자동으로 브라우저에서 파일이 열립니다. 코드를 저장할 때마다 브라우저가 새로고침되어 편리합니다.

-----

## 3\. 우리 팀의 약속 (Development Rules)

원활한 협업을 위해 몇 가지 규칙을 정했습니다. 모두가 조금씩 신경 써서 지켜주세요\!

### ① 우리 팀 코딩 컨벤션 (상세 버전)

일관성 있는 코드는 가독성을 높이고, 실수를 줄이며, 팀원 간의 협업을 원활하게 만듭니다. 우리 프로젝트에서는 아래의 규칙을 따르는 것을 **강력하게 권장**합니다. 함께 깨끗한 코드를 만들어가요\! ✨

#### **1. HTML 컨벤션**

**1.1. 시맨틱 태그 사용**

  - **목적:** 코드의 구조를 명확하게 하고, 검색 엔진 최적화(SEO)와 웹 접근성을 향상시키기 위함입니다.
  - **규칙:** 의미에 맞는 태그를 사용해주세요. `<div>`로 모든 것을 감싸기보다, `<nav>`, `<header>`, `<footer>`, `<main>`, `<section>`, `<article>` 등을 적극적으로 활용합시다.
  - **예시:**
    ```html
    <div id="header">...</div>
    <div class="main-content">...</div>
    <div id="footer">...</div>

    <header>...</header>
    <main>...</main>
    <footer>...</footer>
    ```

**1.2. 들여쓰기 및 형식**

  - **규칙:** 부모-자식 관계를 명확히 보여주기 위해 **스페이스 2칸**으로 들여쓰기를 합니다. 태그와 속성 이름은 모두 **소문자**로 작성합니다.
  - **예시:**
    ```html
    <body>
      <header>
        <h1>오픈마켓</h1>
      </header>
      <main>
        <section class="products">
          <h2>상품 목록</h2>
          </section>
      </main>
    </body>
    ```

**1.3. 속성(Attribute) 규칙**

  - **규칙:** 모든 속성 값은 \*\*큰따옴표(`"`)\*\*로 감싸주세요. `alt` 속성은 이미지를 설명하는 문구를 필수로 작성하여 웹 접근성을 지킵니다.
  - **예시:**
    ```html
    <img src=logo.png alt>

    <img src="logo.png" alt="오픈마켓 로고">
    ```

#### **2. CSS 컨벤션**

**2.1. 클래스 이름 규칙 (BEM)**

  - **목적:** CSS 클래스 이름의 충돌을 방지하고, HTML 구조와 CSS 관계를 명확하게 하기 위함입니다. **BEM(Block\_\_Element--Modifier)** 방법론을 사용합니다.
  - **구조:**
      - **`Block`**: 재사용 가능한 기능적 독립 구성 요소 (e.g., `.card`, `.nav`, `.form`)
      - **`__Element`**: 블록을 구성하는 요소 (e.g., `.card__title`, `.nav__item`)
      - **`--Modifier`**: 블록 또는 요소의 상태나 외형을 변경할 때 사용 (e.g., `.card--dark`, `.button--disabled`)
  - **예시:**
    ```html
    <div class="card">
      <h3 class="card__title">상품 제목</h3>
      <button class="card__button--primary">구매하기</button>
    </div>
    ```
    ```css
    /* Block */
    .card {
      display: block;
      border: 1px solid #ccc;
    }
    /* Element */
    .card__title {
      font-size: 1.5rem;
    }
    /* Modifier */
    .card__button--primary {
      background-color: blue;
      color: white;
    }
    ```

**2.2. 스타일 속성 순서**

  - **목적:** 관련 있는 속성들을 그룹화하여 코드 가독성을 높입니다.
  - **규칙:** **[구조 \> 크기 \> 글꼴/정렬 \> 시각적 효과]** 순서로 작성합니다.
    1.  **Layout** (`position`, `display`, `flex`, `grid`, `float`, `clear`)
    2.  **Box Model** (`width`, `height`, `margin`, `padding`, `border`)
    3.  **Typography** (`font-family`, `font-size`, `color`, `text-align`)
    4.  **Visual** (`background-color`, `box-shadow`, `border-radius`)
    5.  **Etc** (`transform`, `transition`, `cursor`)
  - **예시:**
    ```css
    .button {
      /* Layout */
      display: inline-block;
      position: relative;

      /* Box Model */
      width: 100px;
      padding: 10px 15px;
      border: 1px solid #ddd;
      
      /* Typography */
      font-size: 1rem;
      color: #333;
      text-align: center;

      /* Visual */
      background-color: #fff;
      border-radius: 4px;

      /* Etc */
      cursor: pointer;
    }
    ```

**2.3. 셀렉터(Selector) 규칙**

  - **규칙:** 스타일링에는 **ID 셀렉터(`#`)를 사용하지 않습니다.** ID는 JavaScript에서 특정 요소를 선택할 때만 사용하고, CSS는 재사용성을 위해 클래스 셀렉터를 사용합니다.
  - **예시:**
    ```css
    /* 😥 Bad: 재사용이 어렵고 우선순위가 너무 높음 */
    #submit-button {
      background-color: blue;
    }

    /* 😊 Good: 여러 곳에서 재사용 가능 */
    .btn-primary {
      background-color: blue;
    }
    ```

#### **3. JavaScript 컨벤션**

**3.1. 변수와 상수 선언**

  - **규칙:** 변수 선언 시 `var`는 사용하지 않습니다. 재할당이 필요 없는 상수는 **`const`** 를 기본으로 사용하고, 재할당이 필요한 변수만 **`let`** 을 사용합니다.
  - **목적:** `var`의 함수 스코프와 호이스팅 문제를 피하고, 블록 스코프(`{}`)를 따르는 `const`, `let`을 사용하여 실수를 방지합니다.
  - **예시:**
    ```javascript
    // 😥 Bad
    var name = '데브스쿼드';
    var count = 1;
    count = 2; // 재할당

    // 😊 Good
    const name = '데브스쿼드'; // 재할당되지 않는 값
    let count = 1;       // 재할당이 필요한 값
    count = 2;
    ```

**3.2. 네이밍 컨벤션 (Naming Convention)**

  - **규칙:**
      - **변수, 함수:** `camelCase` (e.g., `calculatePrice`, `userName`)
      - **상수:** `UPPER_SNAKE_CASE` (e.g., `const MAX_ITEMS = 10;`)
      - **클래스:** `PascalCase` (e.g., `class UserProfile { ... }`)
  - **목적:** 이름만 보고도 데이터의 종류와 역할을 쉽게 파악할 수 있습니다.

**3.3. 엄격한 동등 비교 (Strict Equality)**

  - **규칙:** 두 값을 비교할 때는 항상 엄격한 동등 연산자(`===`, `!==`)를 사용합니다.
  - **목적:** `==`는 타입을 강제로 변환하여 비교하므로 예상치 못한 결과를 낳을 수 있습니다. `===`는 타입과 값을 모두 비교하여 더 안전합니다.
  - **예시:**
    ```javascript
    1 == '1'   // true (😥)
    1 === '1'  // false (😊)

    0 == false // true (😥)
    0 === false// false (😊)
    ```

**3.4. 함수 작성**

  - **규칙:** 하나의 함수는 **하나의 기능**만 수행하도록 작게 만듭니다. 함수 이름은 동사로 시작하여 **무엇을 하는지** 명확하게 표현합니다.
  - **예시:**
    ```javascript
    // 😥 Bad: 하나의 함수가 너무 많은 일을 함
    function handleUserData() {
      // 1. 유저 데이터 가져오기
      // 2. 데이터 유효성 검사
      // 3. 화면에 렌더링
    }

    // 😊 Good: 기능을 명확하게 분리
    function fetchUserData() { /* ... */ }
    function validateData(data) { /* ... */ }
    function renderUser(user) { /* ... */ }
    ```

**3.5. 주석**

  - **규칙:** **"무엇을"** 하는 코드인지 설명하기보다 **"왜"** 이 코드가 필요한지, **"어떻게"** 동작하는지 복잡한 로직 위주로 작성합니다.
  - **예시:**
    ```javascript
    // 😥 Bad: 코드를 그대로 설명하는 주석
    // i를 1씩 증가시킨다
    i++;

    // 😊 Good: 왜 이 코드가 필요한지 설명하는 주석
    // API 정책상 초당 요청 횟수 제한이 있어 1초 딜레이를 추가함
    setTimeout(requestData, 1000);
    ```

### ② 커밋 메시지 규칙

커밋 메시지는 **변경 사항을 명확하게** 알 수 있도록 작성해야 합니다. 우리는 아래와 같은 형식으로 통일합니다.

  - **형식:** `타입: 제목`
      - `feat`: 새로운 기능 추가 (e.g., `feat: 로그인 페이지 UI 구현`)
      - `fix`: 버그 수정 (e.g., `fix: 장바구니 수량 계산 오류 수정`)
      - `docs`: 문서 수정 (e.g., `docs: README.md 파일 업데이트`)
      - `style`: 코드 포맷팅, 세미콜론 누락 등 (기능 변경 없음)
      - `refactor`: 코드 리팩토링 (e.g., `refactor: 중복 코드 함수로 분리`)
      - `chore`: 빌드, 패키지 매니저 설정 등 (e.g., `chore: .gitignore 파일 수정`)
  - **규칙:**
      - 제목은 **명령문**으로, **50자 이내**로 작성합니다. (e.g., `로그인 기능 추가함` (X) -\> `로그인 기능 추가` (O))
      - 제목 첫 글자는 **대문자**로 작성하지 않습니다.
      - 제목 끝에 \*\*마침표(.)\*\*를 붙이지 않습니다.

-----

## 4\. Git-flow 협업 프로세스

**가장 중요한 부분입니다\!** 우리 팀은 안정적인 버전 관리를 위해 `main`과 `develop` 브랜치를 분리하여 운영합니다. 이 프로세스를 지키지 않으면 코드가 엉키는(conflict) 문제가 발생할 수 있으니 꼭 숙지해주세요.

  - **`main` 브랜치**: **배포 가능한** 최종 버전의 코드가 모이는 곳입니다. 직접 수정하지 않습니다.
  - **`develop` 브랜치**: **개발의 중심**이 되는 브랜치입니다. 모든 기능 브랜치는 `develop`에서 시작하고, 다시 `develop`으로 합쳐집니다(Merge).
  - **`feature` 브랜치**: 개별 기능을 개발하는 브랜치입니다. `feature/기능이름` 형식으로 만듭니다.


**🌿 작업 순서 (develop → feature → develop → main)**

1.  **`develop` 브랜치 최신화**

      - 작업을 시작하기 전, 항상 개발의 중심이 되는 로컬 `develop` 브랜치를 최신 상태로 유지해야 합니다.

    <!-- end list -->

    ```bash
    git checkout develop
    git pull origin develop
    ```

2.  **기능(Feature) 브랜치 생성**

      - 최신 `develop` 브랜치에서 새로운 기능 개발을 위한 브랜치를 생성하고 이동합니다.
      - 브랜치 이름은 **`feature/기능-설명`** 형식으로 만듭니다. (e.g., `feature/product-list`, `feature/login-validation`)

    <!-- end list -->

    ```bash
    git checkout -b feature/product-list
    ```

3.  **기능 개발 및 커밋 (Commit)**

      - 새로 만든 `feature` 브랜치에서 담당한 기능을 구현합니다.
      - 작업이 하나의 논리적 단위로 완료될 때마다 커밋합니다. (커밋 메시지 규칙 준수\!)

    <!-- end list -->

    ```bash
    git add .
    git commit -m "feat: 상품 목록 페이지 HTML 구조 완성"
    ```

4.  **원격 저장소에 푸시 (Push)**

      - 로컬 `feature` 브랜치의 개발이 완료되면, 원격 저장소(GitHub)에 올립니다.

    <!-- end list -->

    ```bash
    git push origin feature/product-list
    ```

5.  **Pull Request (PR) 생성 (feature → develop)**

      - GitHub 저장소 페이지로 이동하여 **`feature/product-list` 브랜치를 `develop` 브랜치로 향하는 Pull Request를 생성**합니다.
      - **[중요]** PR의 베이스 브랜치(받는 쪽)가 \*\*`develop`\*\*인지 꼭 확인해주세요\!
      - **제목**과 **내용**을 상세히 작성합니다. (어떤 작업을 했는지, 어떻게 구현했는지 등)
      - 우측의 **Reviewers**에 **모든 팀원**을 지정합니다.

6.  **코드 리뷰 및 Merge**

      - 다른 팀원들은 동료의 PR을 보고 코드 리뷰를 진행합니다.
      - 피드백이 반영되고 **모든 팀원의 승인(Approve)을 받으면**, PR을 `develop` 브랜치로 **Merge** 합니다.
      - Merge가 완료되면, 작업했던 `feature` 브랜치는 삭제합니다.

7.  **배포 준비 (develop → main)**

      - `develop` 브랜치에 모든 기능이 통합되고 안정화되어 **배포할 준비가 되면**, `develop`에서 `main`으로 향하는 최종 PR을 생성합니다.
      - 이 작업은 보통 팀의 논의를 거쳐 진행됩니다.

**⚠️ 주의:** **절대 `main`이나 `develop` 브랜치에 직접 커밋하거나 푸시하지 마세요\!** 모든 기능 개발은 반드시 **별도의 `feature` 브랜치**에서 진행해야 합니다.

-----

## 5\. 소통과 공유 (Communication)

  - **궁금한 점이나 막히는 부분**이 있다면 혼자 너무 오래 고민하지 말고 즉시 **팀원에게 질문**해주세요. 함께 해결하는 것이 훨씬 빠릅니다.
  - 본인의 **진행 상황**을 팀원들과 자주 공유해주세요. 서로의 진행 속도를 파악하고 일정을 조율하는 데 도움이 됩니다.
  - 다른 팀원의 코드 리뷰 요청이 오면, 시간을 내어 꼼꼼히 확인하고 피드백을 남겨주세요. 이는 우리 모두의 성장에 큰 도움이 됩니다.

## 6. 이슈(Issue) 관리 🐞

- 새로운 기능 개발이나 버그 수정이 필요할 때 **이슈를 먼저 생성**합니다.
- 이슈 생성 시, 우리가 만든 **'버그 리포트'** 또는 **'기능 제안'** 템플릿을 사용하여 필요한 정보를 명확하게 기입합니다.


우리 함께 즐겁게, 그리고 성공적으로 프로젝트를 마무리해봅시다\! 화이팅\! 🔥

## 7. 브랜치(Branch) 관리🛠️

- 프로젝트 불러오기 : git clone https://깃헙주소
 (마침표(.)를 찍어주면 파일만 가져와진다. 마침표안찍으면 폴더전체 생성됨.)

- branch 확인 : git branch

- 브런치 생성 : git checkout -b 브랜치이름

- 원격저장소에 branch 추가 :
  -  git push --set-upstream origin 브랜치이름
  - (축약형) git push -u origin 브랜치이름

- branch 변경 : git checkout 브랜치 이름

- branch 삭제 : git branch -D 브랜치이름

- 원격저장소에서 최신정보 가져오기 : git fetch origin

- 특정 원격 브랜치만 가져오고 싶을 때 : git fetch origin 브랜치이름

- 다른 원격 브랜치에서 특정 파일만 가져오고 싶을 때
   * git checkout -p 가져올 브랜치 이름 -- 가져올 특정파일 경로 입력 후  y를 입력
ex) git checkout -p dev -- ./assets/css/common.css 입력 후 y를 입력
