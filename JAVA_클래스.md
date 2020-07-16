## 클래스의 종류
- 일반클래스 : POJO / public class A
    - 재사용(확장된 클래스) 
        - 상속 : ``public class A extends B``
        - 포함 :
          ```
          public class A {
          B b=new B();
          }
- 내부클래스 : 클래스 안에 클래스가 들어가 있는 형식
    - 멤버클래스 : 공유하는 데이터가 있을 때 사용 , static으로 대체 가능하기도 함
        - 형식
            ```
            class A
            {
                class B
                {
                }
            }
    - 지역클래스
        - 형식
            ```
            class A
            {
                public void display()
                {
                    class B
                }
            }
    - 익명클래스 : 상속 없이 오버라이딩 사용이 가능한 클래스(속도가 더빠름)
        - 형식
            ```
            class A
            {
                B b = new B()
                {
                    public void display(); __// 여기서 내용 변경__
                }
            }

            class B
            {
                public void display()
                {
                }
            }
- 종단클래스 ==> 확장불가

- 추상클래스 : 미완성된 클래스(설계용/클래스관리용 ==> 서로 다른 여러개의 클래스를 모아서 관리)
    - 형식 : ``public object class A ``
    - 단일상속

- 인터페이스(추상클래스의 일종 ==> 서로 다른 여러개의 클래스를 모아서 관리)
    - 형식 : ``public interface class A``
    - 다중상속
