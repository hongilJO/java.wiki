
![mvc](https://user-images.githubusercontent.com/11649855/27540682-f807a4c0-5abb-11e7-9c02-0b393c1c4185.PNG)

최초 사용자의 요청이 들어오면 controller에서 받아서 model로 전달 후 데이터 작업 처리 한뒤 controller가 다시 받고 이를 view에 전달한 뒤 사용자에게 응답을 내보냄

jsp 특징

 - 동적 웹어플리케이션 컴포넌트
 - jsp 확장자
 - 클라이언트의 요청에 동적으로 작동하고 응답은 html을 이용
 - jsp는 서블릿으로 변환되어 실행 (compiler[tomcat]이 자동으로 변환)
 - mvc 패턴에서 view로 이용됌

```
   jsp file ------------------>  java file ---------------> class file
              java파일로 변환                    컴파일
```

servlet 특징
 
 - 동적 웹어플리케이션 컴포넌트
 - java 확장자
 - 클라이언트의 요청에 동적으로 작동하고, 응답은 html을 이용
 - java thread를 이용하여 동작
 - mvc 패턴에서 controller로 이용됌

```
서블릿 매핑 두가지

1.WEB-INF 디렉터리 하위의 web.xml에 url을 매핑한다.

<servlet>
    <servlet-name>hello</servlet-name>
    <servlet-class>com.javalec.ex</servlet-class>
</servlet> 

<servlet-mapping>
    <servlet-name>hello</servlet-name>
    <url-pattern>helloworld</url-pattern>
</servlet-mapping>


2. servlet class 위에 @WebServlet 어노테이션 추가

@WebServlet("hw")
public class HelloWorld extends HttpServelt{
  ......
}

! Servlet class는 HttpServelt의 자식클래스이다.
```




servlet 클래스는 httpservlet 클래스를 상속받음

```
servlet (interface)            ## 여기가 조상임
       |
genericServlet (abstract)  
       |
 httpServlet
```

![servlet](https://user-images.githubusercontent.com/11649855/27636129-f829564e-5c44-11e7-8ff2-dfc3072e9cda.PNG)

### 서블릿 작동순서

브라우저에서 요청을 하면 웹서버가 이를 받고 뒷단의 웹어플리케이션 서버(was)에 보낸다. was는 담당 servlet 컨테이너를 생성하고 요청 한개당 하나의 쓰레드를 생성하여 이를 처리한다. 요청 개수의 따라 생성된 쓰레드들은 하나의 servlet 객체를 공유하여 요청을 처리한다.
이보다 옛날에 나온 cgi 서버도 있는데 애내들은 요청 한개당 객체를 한개씩 생성하여 이를 처리한다. 그래서 많은 요청이 들어올 경우 메모리에 생성된 객체들이 많이 상주해서 부하가 많이 걸려 처리 속도가 안난다. servlet 컨테이너는 쓰레드들 끼리 하나의 객체를 공유하여 처리 하기 때문에 자원이 보다 덜들고 속도가 빠르다. 

**Servlet 인터페이스의 service() 메소드가 클라이언트의 HTTP 메소드(GET, POST등)를 참조하여 doGet() 또는 doPost()를 호출합니다.**
```
Servlet 인터페이스

(javax.servlet.Servlet)
Servlet 인터페이스를 보면 알겠지만, 모든 서블릿은 다섯 가지 메소드를 가져야 합니다. 이 중 굵게 쓴 것 3개가 생명주기(라이프사이클) 메소드입니다.
**service(ServletRequest, ServletResponse)**
**init(ServletConfig)**
**destroy()**
getServletConfig()
getServletInfo()

-----------------------------------------------------------------------------

GenericServlet 클래스

(javax.servlet.GenericServlet)
GenericServlet은 추상 클래스입니다. 필요한 대부분의 서블릿 메소드를 구현했으며, 여기에는 Servlet 인터페이스에 정의된 것도 있습니다. 이 클래스를 상속받아 클래스를 생성할 일은 거의 없을 겁니다. 하지만 대부분 서블릿의 '서블릿 행위'라고 하는 것들이 바로 이 클래스로부터 나왔다는 것은 기억하세요.
service(ServletRequest, ServletResponse)
init(ServletConfig)
init()
destroy()
getServletConfig()
getServletInfo()
getInitParameter(String)
getInitParameterNames()
getServletContext()
log(String)
log(String, Throwable)

```
![default](https://user-images.githubusercontent.com/11649855/27636511-e222f65a-5c46-11e7-93c9-15fc089099d9.PNG)

### 서블릿 생성주기

최초 요청시 객체가 만들어지고 메모리에 로딩된다. init() 이후에 요청이 들어올때마다 service(), doGet(), doPost() 를 호출한다. 이때 만들어진 한 개의 객체에서 이를 처리한다. 이후에 서버가 재시작 하거나 servlet 클래스가 변경 될 경우에 destory() 되어 사라진다.

![servlet](https://user-images.githubusercontent.com/11649855/27638107-08749d12-5c4d-11e7-9f13-73b39e1e54c7.PNG)

### 서블릿 선 후 처리

서블릿 실행 순서 1. 생성자 -> 2. @PostConstruct -> 3. init() -> 4. doGet(), doPost() -> 5. destory() -> 6. @PreDetroy 
