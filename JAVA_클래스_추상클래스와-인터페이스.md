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


## 추상클래스와 인터페이스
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



## 추상클래스

### 1. 추상클래스란?
    - 미완성된 글래스
    - new 를 이용해서 메모리 할당 불가능(인스턴스를 생성할 수 없다)
    - 사용 방법 : 항상 상속을 내려서 하위 클래스에서 구현한 다음 사용
    - 기본틀을 제시하는 역할을 함
        예)  
        1. 게시판을 만들어라
        2. 게시판에 [글쓰기 , 내용보기 , 수정하기 , 삭제하기 , 찾기] 기능을 만들어라 __=> 추상 클래스의 역할__

                예) 영화관 웹사이트 : CGV, 메가박스, 다음영화, 네이버영화  
                    ==============  
                    영화목록
                    예매
                    영화 상세보기
                    이벤트
                    극장설명        

    - 구현하는 내용이 프로그램마다 다르기 때문에 틀만 제시함

### 2. 추상클래스의 장점
- 구현이 안된 메소드, 구현이 된 메소드 둘 다 사용 가능


## 인터페이스

### 1. 인터페이스란?
- 추상클래스의 일종(추상클래스의 단점을 보완)
- 미완성된 클래스
- 자신이 메모리 할당을 할 수 없다(구현한 클래스를 통해서 메모리 할당)
    - new 를 이용해서 메모리 할당 불가능(인스턴스를 생성할 수 없다)
- 추상 클래스(단일상속) vs 인터페이스(다중상속)
- 모든 메소드가 abstract : 선언만 가능함
    - JDK 1.8부터는 default 메소드를 이용해서 메소드 구현이 가능함
*** 인터페이스에 선언된 모든 메소드는 public임

### 1.1. 인터페이스의 변수


|추상클래스|인터페이스|
|---------|---------|
|멤버변수|상수형변수|

    - 인터페이스에 선언된 모든 변수는 public이다.


|사용불가변수|사용가능변수|
|---------|---------|
|private|public|
|protected||
|default||


### 1.2. 인터페이스의 형식

```
interface A
{
    //변수
    int a=10; =====> JVM (public static final int a=10;이 생략됨)

    // 메소드
    void aaa(); =====> JVM (public abstract void aaa();이 생략됨)
    void bbb();
}
```

### 1.3. 인터페이스의 구현

```
interface A
{
    (public abstract)void aaa();
}

    class B implements A
{
    **public** void aaa(); // public 안쓰면, default로 축소되기 때문에 error!
    {
    }
}
```

- (참고) 오버라이딩의 특징
    - 상속관계
    - 메소드명이 동일
    - 매개변수 동일
    - 리턴형이 동일
    - 접근지정어 => 확대 가능, 축소 불가능

- 상속과정
1) 인터페이스 > 인터페이스
    - extends (확장해서 사용)
2) 인터페이스 > 클래스
    - implements (구현 안된 것을 구현해서 사용)
3) 클래스 > 인터페이스
    - error! 상속 불가
- 인터페이스는 모든 메소드가 구현이 안된다.
    
    - 예)


    ```
    interface A
        K L
    interface B extends A
        P => K L
    interface B implements A
        P
        K
        L
    ```


    - 다중상속(1)
    ```
    interface A
    interface B
    class C implements A,B
    ```


    - 다중상속(2)
    ```java
    interface A
    class B
    class C extends B implements A
    ```


### 1.4. 자바에서 지원하는 인터페이스
- Window(javax.swing.*)



|리스너|메소드|
|--------------|-------------------------|
|ActionListener|버튼, 메뉴, text에서 엔터|
||actionPerformed()|
|MouseListener|마우스관련,JTable,JTree,JLabel|
||mouseClicked()|
||mouseReleased()|
||mousePressed()|
||mouseEntered()|
||mouseExited()|
|MouseMotionListener|마우스의 움직임|
||mouseMoved()|
||mouseDragged()|
|KeyListener|키보드|
||keyPressed()|
||keyReleased()|
||keyTyped()|
|FocusListener||
||focusLost()|
||focusGained()|
|ItemListener||
||ComboBox,JList|
||itemStateChanged()|




- 데이터베이스 연결
    - Connection
    - Statement
    - ResultSet


### 1.5. 인터페이스의 역할
- 여러 클래스를 묶어서 인터페이스로 관리 : 서로 다른 클래스들에게 관계를 맺어준다.
- Spring이 인터페이스 기반 프로그램임




### 2. 인터페이스의 단점
- 기능 추가하면 모든 클래스에서 error 발생
- 구현이 안된 메소드는 반드시 구현해서 사용해야 함 
   => 필요없는 기능이 있어도 전부 구현해야 사용 가능함 
   => 필요없는 기능은 {}만 작성해두면 됨

