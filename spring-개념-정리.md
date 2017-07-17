
spring은 자바 프레임워크 이다.

spring의 특징

1. dependency injection (의존성 주입)

의존한다란?
계산기라는 프로그램을 만든다 가정할때 메인 클래스를 생성하고 메인 함수에서 calculation이라는 계산 객체틑 생성한다음 이 calculation을 이용하여 계산하는것을 나타낸다고 할때 메인 클래스는 calculation 객체에 의존한다고 볼수 있다.

의존성 주입이란?
의존하는 객체를 직접 new라는 생성자로 생성하지 않고 외부에서 생성한뒤 setter 또는 construct의 매개변수로 객체를 주입해주는 것
스프링은 의존하는 객체를 직접 생성하지 않고 외부에서 생성한 뒤 생성된 객체를 setter나 construct 매개변수에 주입하여 넣어준다.

<img width="1126" alt="2017-07-17 10 15 29" src="https://user-images.githubusercontent.com/11649855/28269629-b4a2797a-6b3d-11e7-87e7-6994a53fa33d.png">