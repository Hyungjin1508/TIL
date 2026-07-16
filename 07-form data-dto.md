
---

#7강 폼 데이터 주고받기

### 1. form 데이터란?

HTML의 `<form>` 태그 내에 사용자가 입력한 데이터. 택배 상자에 주소와 배송 방법을 적는 것처럼, 어디로 보낼지(`action`)와 어떻게 보낼지(`method`)를 반드시 명시해야 한다.

### 2. DTO(Data Transfer Object)란?

웹 브라우저가 보낸 데이터를 한 묶음으로 담아 자바 서버 안에서 배달하기 위해 만든 '데이터 전송용 가방(객체)'이다.

---

## 🏃‍♂️ 데이터 이동 마법의 공식 : `V ➡️ C ➡️ DTO ➡️ C`

형진이가 보낸 소스코드가 실제로 실행되는 4단계 순서와 원리야.

### [1단계] V (View - 머스테치 화면) : 데이터의 출발

사용자가 화면에서 제목에 '라이온킹', 내용에 '재밌다'를 쓰고 `[제출]` 버튼을 누르면, 지정된 주소와 방식으로 데이터가 날아간다.

```html
<form class="container" action="/articles/create" method="post">
    <input type="text" class="form-control" name="title">
    
    <textarea class="form-control" rows="3" name="content"></textarea>
    
    <button type="submit" class="btn btn-primary">제출</button>
</form>

```

### [2단계] C (Controller - 입구) : 스프링 부트의 경로 낚아채기

인터넷선을 타고 날아온 데이터를 **스프링 부트 엔진**이 가장 먼저 딱 낚아챈다.

```java
// Controller 소스 (앞부분)
@PostMapping("/articles/create") // 1단계의 action, method 경로와 일치해서 낚아챔!
public String createArticle(ArticleForm form) { // 👈 "어? ArticleForm 가방이 필요하네?" 확인

```

* **스프링 부트의 행동:** 매개변수에 `ArticleForm form`이 적힌 것을 보고, 이를 조립하기 위해 리플렉션(치트키 프로그램)을 켜서 `ArticleForm.java` 클래스 내부를 투시(스캔)한다.

### [3단계] DTO (ArticleForm 객체 생성) : 생성자 호출과 가방 조립 (`우선!`)

자바의 절대 법칙인 "객체를 생성할 때는 생성자가 무조건 호출되어야 한다"를 따르기 위해, 스프링 부트는 DTO의 **생성자를 가장 먼저 쳐다본다.**

```java
// DTO 소스
public class ArticleForm {
    private String title;   // [창고 1]
    private String content; // [창고 2]

    // 🌟 스프링 부트가 가장 먼저 찾아와서 인자를 던지는 '입구(생성자)'!
    public ArticleForm(String title, String content) {
        this.title = title;     // 매개변수가 받아온 "라이온킹"을 창고에 저장
        this.content = content; // 매개변수가 받아온 "재밌다"를 창고에 저장
    }
}

```

* **스프링 부트의 행동:** 머스테치의 `name="title"`, `name="content"`와 DTO 생성자의 매개변수 이름(`String title`, `String content`)이 일치하는 것을 확인하고, 여기에 `"라이온킹"`과 `"재밌다"`를 **인자로 툭 던져서 생성자를 실행**시킨다.
* 생성자가 실행되면서 내부 변수(창고)에 데이터가 쏙쏙 담긴 완성된 DTO 객체(가방)가 메모리에 만들어진다.

### [4단계] C (Controller - 알맹이 실행) : 완성된 가방 배달 완료

스프링 부트가 데이터로 꽉 채워 조립해 준 완성품 `form` 객체가 드디어 컨트롤러 함수의 매개변수 자리로 툭 배달된다.

```java
// Controller 소스 (뒷부분)
@PostMapping("/articles/create")
public String createArticle(ArticleForm form){ // 🚀 3단계에서 완성된 form 객체가 여기로 전달됨!
    System.out.println(form.toString()); // 가방을 열어 콘솔에 "ArticleForm{title='라이온킹', content='재밌다'}" 출력!
    return "";
}

```

---

### 💡 핵심 요약 핵심 규칙

1. **내 소스 코드에 전송 코드가 없는 이유:** 내가 짠 DTO는 순수한 '설계도(가방)'일 뿐이고, 웹 데이터를 받아서 생성자에 인자를 던지고 객체를 직접 조립하는 노가다 주체는 '스프링 부트 프레임워크'이기 때문이다.
2. **이름 매칭의 중요성:** 머스테치의 `name` 속성 이름과 DTO 생성자의 **매개변수 이름**이 단 1글자라도 다르면 컴퓨터는 매칭할 구멍을 찾지 못해 `null`(빈 가방)을 넘겨주게 된다.

---
