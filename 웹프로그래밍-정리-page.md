 # 웹프로그래밍 3주차 요약 정리 (현지)
<h1>객체 표현법</h1>
<ol>
<li>
<p><em><strong>객체명. 속성=”값”</strong></em></p>
<p>ex) window.status=”GO!”</p>
</li>
<li>
<p><em><strong>객체명.메소드</strong></em></p>
<ul>
<li>소속 메소드 호출</li>
</ul>
<p>ex) window.close()</p>
</li>
<li>
<p><em><strong>상위객체이름.하위객체이름.속성=”값”</strong></em></p>
<p>ex) window.document.frm1.id.value=”김동덕”</p>
</li>
</ol>
<h1>주요 내장 함수</h1>
<p><em><strong>내장함수 alert</strong></em></p>
<p>ex) alert(”환영합니다”)</p>
<p><em><strong>내장함수 prompt</strong></em></p>
<p>ex) prompt(&quot;계산할 수식을 입력하세요&quot;,&quot;23-5&quot;)</p>
<p><strong>확인 :</strong> 입력된 값 전달 // <strong>취소 :</strong> null 반환</p>
<p><em><strong>내장함수 confirm</strong></em></p>
<p>ex) confirm(”창을 정말 닫을까요?”)</p>
<p><em><strong>내장함수 eval</strong></em></p>
<p>ex) var input = prompt(”값을 원하는 식을 알려주세요”)</p>
<p>var result = eval(input)</p>
<h1>문자열 관련 메소드</h1>
<ol>
<li>
<p><em><strong>indexOf(검색할 값, 시작위치)</strong></em></p>
<p>ex. <code>indexOf(&quot;3&quot;,10)</code> -&gt;10 이후부터 ‘3’을 찾아라!</p>
</li>
<li>
<p><em><strong>lastIndexOf(검색할 값, 시작위치)</strong></em></p>
<p>맨 앞에서부터 위치를 반환한다.</p>
<p>ex. <code>lastIndexOf(&quot;3&quot;)</code></p>
</li>
</ol>
<h1>이벤트와 이벤트 핸들러</h1>
<p><em><strong>이벤트 :</strong></em> 사용자의 행위 자체</p>
<p><em><strong>이벤트 핸들러 :</strong></em> 이벤트로 인해 수행하는 코드</p>


onLoad | 웹 브라우저 홈페이지를 불러올 때
-- | --
onUnload | 현재 홈페이지에서 빠져 나가려 할 때
onClick | 마우스를 클릭할 때
onSubmit | 전송 버튼이 눌렸을 때
onReset | 초기화 버튼을 눌렀을 때
onFocus | 양식이나 홈페이지에 커서나 포커스가 위치했을 때
onBlur | 양식이나 홈페이지에서 커서나 포커스가 다른 곳으로이동할 때
onMouseover | 마우스가 위로 왔을 때
onMouseout | 마우스가 영역을 벗어났을 때
onKeydown | 키보드가 눌렸을 때

# 웹프로그래밍 4주차 요약 정리 (유빈)
## 웹 프로그래밍의 구조

### 클라이언트-서버 구조

클라이언트 : 웹 서비스를 이용하는 사용자

서버 : 웹서비스를 제공하기 위한 서비스 공급자

프런트엔드 : 클라이언트 중심의 프로그래밍(HTML, CSS, 자바스크립트) 영역

백엔드 : 서버를 구성하며 서비스를 제공하기 위한 서버 쪽 프로그래밍(웹 서버 소프트웨어, 웹 프레임워크, 데이터베이스) 영역

### HTML\CSS\JS

HTML: 웹의 구조를 정의 하는 기본 마크업 언어

CSS: 레이아웃, 디자인 등 시각적 요소를 정의하기 위한 규격

JS: 동적 콘텐츠 표현을 위해 이벤트 처리를 진행하거나 데이터를 가지고 오는 프로그램 언어

## 서블릿과 JSP

### 서블릿

자바 기반의 웹 프로그램 개발을 위해 만들어진 기술. 

실행을 위해서는 톰캣과 같은 서블릿 컨테이너가 필요. 

이런 서버 소프트웨어는 WAS로 불리기도 함.

### JSP `**Java Server Page**`

서블릿은 HTML과 데이터를 조합하는데 어려움이 있음 → JSP로 해결.

HTML에서 자바 코드를 사용할 수 있는 구조 (HTML에 자바 코드를 더한 형태로 구성됨.)

JSP는 HTML 코드와 JSP 태그, 그리고 자바 코드가 섞여 있다.

### **JSPL/EL**

JSP의 구조적 문제를 해결하기 위해 `커스텀 태그` 기반 → JSP보다 구조적, 가독성 높음.

템플릿 데이터와 스크립트 요소

### **JSP VS HTML**

HTML: 단순 서버 파일을 브라우저로 보내줌

JSP: 서버에서 프로그램이 실행된 결과를 웹 브라우저로 전달

웹 서비스의 동작 과정

![IMG_1410.jpg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/1645d8db-31f7-4f4d-9ea7-f96b82a7341e/IMG_1410.jpg)

JSP 동작 과정

![IMG_1411.jpg](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8b637a60-879b-447f-8b74-6ae1758afad9/IMG_1411.jpg)

## 템플릿 데이터와 스크립트 요소

### **템플릿 데이터**

JSP의 화면 구성요소

### **스크립트 요소**

JSP는 HTML과 자바 코드를 섞어 사용할 수 있는데, 이때 사용되는 자바 코드를 의미함

자주 쓰이는 스크립트 요소 : `<%! %>` `<%= %>` `<% %>` (스크립트릿 안에는 메소드 or class를 정의해서는 안된다. → java 문법적 오류.)

**선언(Declaration) 태그 - <%! %>**

- JSP가 서블릿 코드로 변환될 때 _ jspService( ) 메서드 안에 들어가게 되므로 JSP에서는 일
반 자바 코드와 달리 멤버 변수나 메서드 선언은 기본적으로 불가능함
- 멤버 변수나 메서드 선언이 필요하다면 사용할 수는 있으나 권장하지 않음

**표현(Expression) 태그 - <%= %>**

- 웹 브라우저를 통해 클라이언트에 전달될(HTML 응답에 포함될) 자바 표현식을 포함
- out.println( )의 인자로 적합한 모든 자바 코드가 가능함
- 사칙연산, 메서드 호출, 변숫값 출력 등에 사용됨
- EL로 대체할 수 있음

**스크립트릿(Scriptlet) 태그 - <% %>**

- 모든 자바 코드의 사용이 가능함
    - 단, _ jspService( ) 메서드 내에 포함되는 것을 고려해야 함
- 서블릿 코드로 변환될 때 모든 HTML은 out.write( ) 형태로 변경됨
- HTML과 스크립트릿을 중간에 섞어 사용하는 것도 가능함
- MVC 패턴 적용과 JSTL + EL로 대체할 수 있음

# 웹프로그래밍 5주차 요약 정리 (현정)
# 1. JSP 주석

- HTML 주석 : 클라이언트로 전달 → 화면엔 안보임 / 소스보기엔 보임
    - <!— 주석입니다 —>
- JSP 주석 : 클라이언트로 전달 x → 화면에 안보이고, 소스보기에도 안보임
    - <%— 주석 —%>

# 2. JSP 지시어

## 지시어

- JSP 파일의 속성 기술 요소
- page, include, taglib
- <%@ 지시어 속성 = “값” %>

## page 지시어

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/dc9b5551-e070-4099-bd56-bbd69485d209/Untitled.png)

- 컨테이너에서 처리(서블릿으로 변환)하는데 필요한 각종 속성 기술
- 소스코드 맨 앞 위치
- 형식

```java
<%@ page 속성1="속성값1" 속성2="속성값2“ … %>

//여러 줄에 나누어 작성 가능 -> 좋은 코드는 아님
<%@ page contentType="text/html;charset=UTF-8"
import="javax.sql.*, java.util.*" errorPage="error.jsp"%> (
<%@ page import="java.util.*" %>
```

- 지시어 속성
    - language : 사용할 언어 (기본 값 : java)
    - import : 자바 클래스를 사용하는 경우, 해당 클래스의 패키지에 대한 import 설정 → 자바에서와 동일 
    → “,” 를 이용하거나 라인 단위로 작성
    
    ```java
    <%@ page
    import="java.sql.*,
    java.util.*"
    %>
    ```
    
    - session : 웹 브라우저와 웹 서버가 필요한 정보를 임시 저장 
    → 주로 로그인 유지, 장바구니 등에서 사용
    → 기본 값 true(세션 사용)
    - buffer : out 내장객체의 버퍼 크기 지정, 기본 값 8KB( 일반적으로 변경x)
    
    <한글 encoding 관련>
    
    ---
    
    - contentType : charset=UTF-8
    - pageEncoding : jsp 파일의 인코딩 설정 pageEcoding = “UTF-8” 
    → jsp 2.0 에 추가된 속성
        - 우선순위 : pageEncoding > contentType
    
    - autoFlush : 버퍼 자동으로 비울지 지정 → 다 차면 자동 전송 
    <%@ page autoFlush="true" %>
    - isThreadSafe : 스레드 관리
    <%@ page isThreadSafe="true" %>
    <%@ page info=“JSP Example" %>
    .
    - info : jsp에 대한 간단한 설명 ( 주석과 비슷한 기능)
    <%@ page info=“JSP Example" %>
    
    <errorpage 관련> -오류 페이지
    
    ---
    
    : 보다 효과적으로 페이지 오류를 관리
    
    - errorPage : 현재 페이지에 오류 발생 시 호출할 페이지 정하기
    → 일반적인 JSP 파일에 사용
    <%@ page errorPage=“오류_처리_파일.jsp” %>
    - isErrorPage : 오류 처리를 위한 전용 페이지임을 알림
    → 오류 처리 파일에만 사용
    <%@ page isErrorPage=“true” %>
    .
- 그 외 속성

![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/32b161ac-bec1-434b-89e9-7e4771594013/Untitled.png)

## include 지시어

→ include 액션과 비교 !! 

- 다른 파일을 포함하기 위한 지시어
- 사용된 위치에 특정 파일(html, jsp)을 불러옴
- 포함된 파일을 하나로 처리 → 자바 소스 생성 후 서블릿으로 컴파일
- 개발 구성 요소를 갖출 필요 x (page지시어 , html 기본 태그 등)
- 원하는 위치에 자유롭게 사용 가능
- 형식
<%@ include file = “파일 위치” %>

## taglib 지시어

커스텀 태그를 사용하기 위한 지시어 

→ 추후 수업에 다룰 내용

# 웹프로그래밍 6주차 요약 정리 (소망) 
# **액션 태그**

JSP 페이지 내에서 어떤 동작을 하도록 지시하는 태그

jsp: forward요청과 응답을 다른 리소스로 전달

jsp: include다른 리소스를 포함

jsp: param매개 변수 값을 설정, 대부분 forward, include에서 사용

## **forword**

현재의 페이지에서 다른 특정 페이지로 전환할 때 사용됨.

### 파라미터 없을 때 syntax:

`<jsp:forward page="relativeURL | <%= expression %>" />`

ex)

```
<jsp:forward page="printdate.jsp" />
```

```
<% out.print("Today is:"+java.util.Calendar.getInstance().getTime()); %>
```

### 파라미터 있을때 syntax:

```
<jsp:forward page="relativeURL | <%= expression %>">
<jsp:param name="parametername" value="parametervalue | <%=expression%>" />
</jsp:forward>
```

ex)

```
<jsp:forward page="printdate.jsp" />
<jsp:param name="name" value="ok!!" />
</jsp:forward>
```

```
<% out.print("Today is:"+java.util.Calendar.getInstance().getTime()); %>
<%= request.getParameter("name") %>
```

## **include**

현재 페이지에 다른 페이지를 삽입할 때 사용

### 파라미터 없는 syntax

ex)

```
<jsp:include page="relativeURL | <%= expression %>" />
```

### 파라미터 있는 syntax

```
<jsp:include page="relativeURL | <%= expression %>">
<jsp:param name="parametername" value="parametervalue | <%=expression%>" />
</jsp:include>
```

ex)

```
<jsp:include page="printdate.jsp" />
```

## **forward와 include차이**

forward는 first를 만나면 이동해버리고 끝남

- 반장이 슬기언니한테 넘겨주고 슬기언니가 쭉 반장하는것
    
    -first에서 second로 넘어가고 frist로 돌아가지 않음
    

include

-반장이 슬기언니한테 반장을 잠시주고 반이 돌아오면 반장이 반장됨-01-02-01로 다시 돌아옴

## **include 디렉티브와 include 액션태그의**

공통점

include 액션태그와 include 디렉티브 모두 다른 페이지를 현재 페이지에 포함시킬 수 있는 기능

차이점

- include 디렉티브는 단순하게 소스의 내용이 텍스트로 포함되지만, include 액션태그는 포함시킬 페이지의 처리 결과를 포함시킨다는 점(포함되는 페이지는 HTML, JSP, Servlet 페이지 모두 가능)

→ include 디렉티브는 포함될 파일의 내용(소스코드)을 복사해서 붙여넣기 하여 하나의 파일로 합치는 정적 방식

→ include 액션태그는 포함될 페이지의 결과가 원래 페이지의 결과와 합쳐서 보임.

- include 디렉티브는 주로 조각 코드를 삽입할 때 사용
- include 액션태그는 페이지를 모듈화할 때 사용

**include 디렉티브 사용법**

<%@ include file="포함될 파일의 url" %>

**include 액션태그 사용법**

<jsp:include page="포함될 페이지" flush="false" />

**include 액션태그에서 포함되는 페이지에 값 전달하기**

<jsp:include page="포함될 페이지" flush="false" />
   <jsp:param name="paramName1" value="val1" />
   <jsp:param name="paramName2" value="val2" />
</jsp:include>

**include 액션태그에서 포함되는 페이지에서 전달된 값 받기**

String param1 = request.getParameter("paramName1");
String param2 = request.getParameter("paramName2");

## **param**

forward 및 include 태그에 데이터 전달을 목적으로 사용되는 태그.

이름과 값으로 이루어져 있다.

| 1234 | <jsp:forward page="forward_param.jsp">
    <jsp:param name="id" value="abcdef" />
    <jsp:param name="pw value="1234" />
</jsp:forward> |
| --- | --- |

### 선언부

```
<%! 선언부의 내용 %>
```

- 전역 변수 선언 및 메소드 선언에 사용
- JSP 페이지 어느 곳에서든 변수의 참조가 가능
- 선언부에서 선언된 변수는 JSP 페이지가 servlet으로 변환될 때, servlet의 멤버 변수가 됨

### 스크립틀릿

```
<% Java 코드 %>
```

- Java 코드를 기술할 수 있는 공간
- out.println()을 통해서 출력
- 브라우저를 통해 확인해보면 이 부분은 확인 불가