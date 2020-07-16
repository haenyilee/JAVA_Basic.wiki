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


## 추상클래스와 인터페이스 비교
|-|추상클래스|인터페이스|
|-|---------|---------|
|1|단일상속|다중상속|
|2|구현이 안된 메소드,구현이 된 메소드|구현이 안된 메소드|

- 형식 비교
    - 추상클래스 :

    ```
    public abstract class A
    {
        public abstract void display();
        public void aaa()
        {
        }
    }
    ```

    - 인터페이스 : 

    ```
    public interface B
    {
        void display(); // _public abstract void display();_가 생략되어 있음
        void aaa();     // _public abstract void aaa();_가 생략되어 있음
    }
    ```

- 인터페이스의 단점
1. 기능 추가하면 모든 클래스에서 error 발생
2. 구현이 안된 메소드는 반드시 구현해서 사용해야 함 
   => 필요없는 기능이 있어도 전부 구현해야 사용 가능함 
   => 필요없는 기능은 {}만 작성해두면 됨

- 추상클래스란?
    - 미완성된 글래스
    - new 를 이용해서 메모리 할당 불가능
    - 사용 방법 : 항상 상속을 내려서 하위 클래스에서 구현한 다음 사용
    - 기본틀을 제시하는 역할을 함
        예)
        1. 게시판을 만들어라
        2. 게시판에 [글쓰기 , 내용보기 , 수정하기 , 삭제하기 , 찾기] 기능을 만들어라 __=> 추상 클래스의 역할__
    - 구현하는 내용이 프로그램마다 다르기 때문에 틀만 제시함

- 추상클래스의 장점
1. 구현이 안된 메소드, 구현이 된 메소드 둘 다 사용 가능

