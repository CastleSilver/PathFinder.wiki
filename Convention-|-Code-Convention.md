# 🧸 Code Convention

## 목적

---

읽기 쉽고 일관된 형태로 작성하여 **코드의 가독성과 유지보수성 향상**

### 들여쓰기

---

들여쓰기는 스페이스 2칸을 권장합니다. 이는 Xcode에서 기본값으로 설정되어 있어, 많은 개발자들이 이를 사용합니다.

```
if true {
  print("Hello, World!")
}

```

### 네이밍

---

명확하고 의미 있는 변수, 상수, 함수, 클래스, 구조체, 프로토콜의 이름은 일관성 있게 작성해야 합니다. 이는 코드를 이해하고 유지보수하기 쉽게 만들어줍니다.

### 변수, 상수, 함수

---

변수, 상수, 함수의 이름은 camelCase를 사용하며, 첫번째 글자는 소문자로 작성합니다.

```
let myName = "John"

```

### 클래스, 구조체, 프로토콜

---

클래스, 구조체, 프로토콜의 이름은 PascalCase를 사용하며, 첫번째 글자는 대문자로 작성합니다.

```
class MyClass {
  var myName: String
}

```

### 공백

---

연산자는 양쪽에 공백을 주는 것이 가독성에 좋습니다.

```
let result = 1 + 2

```

콜론(:)은 오른쪽에 공백을 주고, 왼쪽에는 주지 않습니다.

```
func myFunction(parameter: String) -> String {
  return parameter
}

```

## 주석

---

주석은 코드의 이해를 돕는 역할을 합니다. 코드가 복잡한 경우, 코드의 의도를 명확하게 알리고 싶은 경우, 코드의 버그를 설명하고 싶은 경우 등에 주석을 사용하면 좋습니다.

```
// 이 함수는 파라미터로 전달된 문자열을 출력합니다.
func printString(_ string: String) {
  print(string)
}

```

## 기타

---

### 프로젝트 설정

프로젝트 설정에서는 다음과 같은 사항들을 지켜주시면 좋습니다.

- 라이브러리 관리를 위하여 CocoaPods나 Carthage를 사용합니다.
- SwiftLint 등의 린트 도구를 사용하여 코드 스타일을 통일합니다.

### 폴더 구조

Swift 프로젝트에서는 폴더 구조를 일관성 있게 유지해주는 것이 좋습니다. 다음과 같은 구조를 사용하는 것이 일반적입니다.

```
MyProject/
  ├─ Sources/
  │   ├─ Models/
  │   ├─ Views/
  │   └─ Controllers/
  ├─ Resources/
  └─ Tests/

```

</br> 

# 🍒 Git Branch Convention

## **Branch 계층**

---

Main(master)

develop

feature/fe/[기능명]

feature/be/[기능명]

feature/data/[기능명]

## **Feature 브랜치 규칙**

---

- **Naming 규칙 : feature/[역할]/[기능명]** / ex) feature/be/social-login
    
    (**backend - be, frontend - fe, data - dt)**
    
- **Feature branch 생성 방법**
    1. `git checkout develop` : 상위 브랜치(`develop`)로 이동
    2. `git branch feature/fe/[기능] [develop]` : `develop`브랜치를 기준으로 feature 브랜치 생성
    3. `git checkout feature/fe/[기능]` : 생성한 feature 브랜치로 이동
1. 이슈 번호 포함 최대 50 글자까지 한 줄로 입력/
2. 제목 끝에 마침표(.) 금지

</br> 



# 💌 Commit Convention

## 형식

---

```
[타입] 제목

[본문]

[꼬리말]

```

### 타입

커밋 메시지는 타입을 명시해야 합니다. 가능한 타입은 다음과 같습니다.

- **feat** : 새로운 기능 추가
- **fix** : 버그 수정
- **docs** : 문서 수정
- **style** : 코드 포맷팅, 세미콜론 누락, 코드 변경이 없는 경우
- **refactor** : 코드 리팩토링
- **test** : 테스트 코드, 리팩토링 테스트 코드 추가
- **chore** : 빌드, 패키지 매니저 수정 등의 부수적인 작업 추가

### 제목

제목은 커밋의 간단한 요약을 기술합니다. 다음과 같은 규칙을 따릅니다.

- 제목은 50자 이내로 작성합니다.
- 첫 글자는 대문자로 작성합니다.
- 마침표를 사용하지 않습니다.

### 본문

본문은 커밋의 자세한 내용을 기술합니다. 다음과 같은 규칙을 따릅니다.

- 한 줄에 72자 이내로 작성합니다.
- 제목과 본문은 한 줄 띄워 분리합니다.

### 꼬리말

꼬리말은 이슈 트래커 ID를 추가하는 경우에 사용합니다.

```
Resolves: #123

```

위와 같이 작성하면, 해당 커밋이 이슈 트래커의 #123 이슈를 해결한다는 것을 나타냅니다.


</br> 


# 🌺 MR Convention

## **Merge Request 규칙**

---

- **Master, develop**은 **(하위 브랜치의)MR로만 코드 변경**
- **develop 브랜치로 Merge되는 코드는 배포되는 코드**이다.
- **Merge는 반드시 한 계층 위의 Merge만 MR로 수행**
- **Feature**는 **MR 전 상위 브랜치를 하위 브랜치에서 최신화** 후 Push하여 진행
    
    (아래 MR작업 순서 참고)
    
- 모든 **MR은 본인의 Merge를 금지**
    
    → 만약, 본인 Merge의 경우 **관련 팀원들에게 공지 후 진행**하기
    
- **Feature**의 MR은 **Reviewer의 코드 리뷰** 후 Merge한다.
- Feature의 MR은 **Branch Delete를 체크, 나머지는 체크 해제**

## **기능 구현 후 MR 작업 순서**

---

1. frontend 브랜치의(상위 계층) 코드를 feature 브랜치에서 최신화
    1. `git checkout develop`
    2. `git pull origin develop`
    3. `git checkout feature/fe-[기능]`
    4. `git merge develop`
2. 기능 코드 origin(원격)에 Push
    1. `git push origin feature/fe-[기능]`
3. MR 생성
    1. **GitLab**에서 feature/fe-[기능] → develop 브랜치로 **MR** 생성
        
        **(작업 내용을 -으로 나눠 상세히 기재)**
        
    2. 각 Front Back의 구성원 한 명이 코드 리뷰 후 merge