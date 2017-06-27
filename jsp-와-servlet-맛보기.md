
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