# 내부 클래스

## 멤버클래스

## 익명의 클래스
- 형식
````java
class A
{
}
class B
{
}

class C extends A,B // error!
{
}

class C extends A
{
    B b = new B(){
        // 오버라이딩이 가능하다    
    }
}
```
