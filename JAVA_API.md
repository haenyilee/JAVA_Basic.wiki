# 기본문법
- 변수
- 연산자
- 제어문
- 메소드
- 클래스(변수 메소드)
- 상속
- 캡슐화
- 다형성(오버라이딩)
- 인터페이스
- 익명의 클래스
- 예외처리

# 자바 API
![](https://4.bp.blogspot.com/-GxunHEBiBmI/U6bst9SZh3I/AAAAAAAAAWY/LmU09gJrXu8/s1600/package+in+java.png)


### 1. java.lang
- Object
  - clone() : 복제
  - finalize() : 소멸자
  - toString() : 객체를 문자열로 변환
- String (StringBuffer)
  - substring() : 문자 추출
  - indexOf(), lastIndexOf() : 문자 찾는 경우(MVC)
  - trim() : 로그인처리 , 사용자 입력값
  - equals() : 실제 저장된 문자열을 비교(로그인처리, 우편번호)
  - length() : 문자갯수
  - valueOf() : 모든 데이터형을 문자열로 변환(유일한 static함수)
  - join() : 변환
  - StringBuffer() : append() : 문자열 결합
- Wrapper : 클래스 형변환 , 문자열을 다른 데이터형으로 변경
  - Integer : parseInt() : 정수형 변환
  - Double : parseDouble() : 실수형 변환
  - Boolean : parseBoolean() : "true" => true , "false" => false
- Math
  - random() , ceil()
- System
  - gc() , exit()
  * web에서는 자동으로 메모리 회수(톰캣)

### 2. java.util
- StringTokenizer : 문자를 분해 
  - nextToken() : 한 개의 구분문자를 자를 때
  - hasMoreTokens() : 자른 갯수만큼 루프
- Date , Calendar
  - Date : 시스템의 시간 , 날짜 읽기
  - Calendar : 요일구하기, 달의 마지막 날짜 읽기
    * 월 : month-1 , 요일 : week-1
- Collection
  - ArrayList : 비동기화
  - Vector : 동기화 , 네트워크에서 사용자 관리
  - HashMap : 키(일반문자열),값(클래스 주소) , 클래스관리

# 자바 API
![](https://4.bp.blogspot.com/-GxunHEBiBmI/U6bst9SZh3I/AAAAAAAAAWY/LmU09gJrXu8/s1600/package+in+java.png)


### 1. java.lang
- Object
  - clone() : 복제
  - finalize() : 소멸자
  - toString() : 객체를 문자열로 변환
- String (StringBuffer)
  - substring() : 문자 추출
  - indexOf(), lastIndexOf() : 문자 찾는 경우(MVC)
  - trim() : 로그인처리 , 사용자 입력값
  - equals() : 실제 저장된 문자열을 비교(로그인처리, 우편번호)
  - length() : 문자갯수
  - valueOf() : 모든 데이터형을 문자열로 변환(유일한 static함수)
  - join() : 변환
  - StringBuffer() : append() : 문자열 결합
- Wrapper : 클래스 형변환 , 문자열을 다른 데이터형으로 변경
  - Integer : parseInt() : 정수형 변환
  - Double : parseDouble() : 실수형 변환
  - Boolean : parseBoolean() : "true" => true , "false" => false
- Math
  - random() , ceil()
- System
  - gc() , exit()
  * web에서는 자동으로 메모리 회수(톰캣)

### 2. java.util
- StringTokenizer : 문자를 분해 
  - nextToken() : 한 개의 구분문자를 자를 때
  - hasMoreTokens() : 자른 갯수만큼 루프
- Date , Calendar
  - Date : 시스템의 시간 , 날짜 읽기
  - Calendar : 요일구하기, 달의 마지막 날짜 읽기
    * 월 : month-1 , 요일 : week-1
- Collection
  - ArrayList : 비동기화
  - Vector : 동기화 , 네트워크에서 사용자 관리
  - HashMap : 키(일반문자열),값(클래스 주소) , 클래스관리
  * 단점 보완 : 제너릭스 프로그램 , <원하는 데이터형> : 데이터형의 특징

> **API 공부해야 할 것**
1. 매개변수
2. 결과값
3. 메소드명
4. 용도
5. 오버라이딩(내 프로그램에 맞게 변형)

# import
> import사용하는 방법
```java
import java.util.*;
```
> import를 사용하지 않는 방법
```java
java.util.Date date=new java.util.Date();
javax.swing.JFrame f= new javax.swing.JFrame();
```
# 자바 패키지 구조
![](https://slidesplayer.org/slide/11513405/62/images/25/%EC%9E%90%EB%B0%94+%ED%8C%A8%ED%82%A4%EC%A7%80+%EA%B5%AC%EC%A1%B0+java+applet+awt+beans+io+lang+math+net+nio+rmi+security+sql.jpg)

# 1. java.lang
![](https://t1.daumcdn.net/cfile/tistory/2255EF495696F9372F)

- 자바모든 클래스가 상속받는 클래스이기 때문에 import붙이지 않음

# 1.1 Object 

### Object의 특징
- 모든 데이터형 포함하는 최상위 클래스
  - 데이터형 : 기본형 , 참조형(클래스,배열)

```java
class A
Object obj=new A();
Object obj=10.5;
Object[] obj = {new A(), 10.5, 100, 'A',"Hello"};
double[] d={10.5,'A',100,10.5F};
```

- 모든 클래스에 상속을 내리는 클래스
  - Object가 가지고 있는 모든 기능을 사용할 수 있음

### Object의 주요 기능(메소드)
## 1.1.1 clone()
> 복제할 때 사용

- spring에서는 prototype
https://readystory.tistory.com/122

- 얕은 복사 VS 깊은 복사
[얕은복사 vs 깊은 복사](https://m.blog.naver.com/PostView.nhn?blogId=jihoon8912&logNo=220213557201&proxyReferer=https:%2F%2Fwww.google.com%2F)

- 클래스 사용법
> 1. new : 처음부터 시작, 중간에 값이 변해도 처음값을 가져옴
> 2. 복제 : 변경된 것부터 시작됨 , 초기값이 아닌 변경된 값을 가져옴
> 3. 참조 : 클래스를 매개변수로 전송, 메소드를 통해서 전송할 때 자주 나옴 ... Call By reference

1. 새로운 메모리 제작 : new()
```java
class A
{
  int aa=10;
}

A a = new A();
```
2. 기존 것을 참조
3. 기존 것을 복제

- 매개변수 : Object clone()

- 복제 : 똑같은 메모리가 하나 더 생기는 것
```java
class A
{
  int aa=10;
}

A a = new A();
A e=c.clone(); // 다른 저장 장소 , 동일한 값을 가지게 됨
```

- 참조 : 똑같은 메모리 주소를 공유하는 것, 별칭을 주는 행위라고 볼 수 있음
```java
class A
{
  int aa=10;
}

A a = new A();
A b = a; // 동일한 저장 장소 , 동일한 값을 가지게 됨
```

- (참고) 상속의 2가지 방법
1. extends : 클래스로부터 상속 , 단일상속
2. implements : interface로 부터 상속 , 다중상속

- **this와 super**
```java
class A
{
	int a=10;
}

class B extends A
{
	// A를 상속 : a값 갖게됨
	public B()
	{
		this.a=100; // class B의 int a;
		super.a=200; // class A의 int a;
	}
}
```






## 1.1.2 toString()
> 클래스 객체를 문자열로 변환할 때 사용

- 매개변수 : ```string toStirng()```
- ```(String) 변수타입 변수명``` 형변환과 동일 기능



## 1.1.3 finalize()
> 소멸자 함수
> 누적된 메모리가 해제되었는지 확인하는 기능
> 메모리 최적화 작업관련

```java
class C
{
	public void display()
	{
		System.out.println("C:display() Call...");
	}

	@Override
	protected void finalize() throws Throwable {
		System.out.println("메모리 해제");
	}
	
}
public class MainClass5 {

	public static void main(String[] args) {
		// 메모리 저정
		C c =new C();
		c.display();
		// 소멸하라고 명령 내리기 , 가비지컬렉션(gc)
		c=null;
		System.gc();

	}

}
```






# 1.2. String

### String클래스의 특징
- String클래스 : char[]를 조작해서 사용하기 쉽게 만들어진 클래스
  - ```"Hello"```는 ```char[] c={'H','e','l','l','o'};```와 같다.

- ```String s = "Hello";```
  - s에는 메모리 주소가 저장(stack) , 메모리에는 "Hello"가 저장됨(heap)

- 문자열이 같으면 같은 주소에 저장된다.
```java
String s1 = "Hello";
String s2 = "Hello";
String s3 = new String("Hello");

System.out.println(s1==s2); // true. s1과 s2는 메모리 주소가 같다.(stack은 별도 , heap은 공통)
System.out.println(s1==s3); // false. s3는 새로운 메모리 공간에 저장됨(주소가 다름)

System.out.println(s1.equals(s2)); // true. 값이 같음
System.out.println(s1.equals(s3)); // true. 값이 같음
```
> 문자열은 주소다.

- 상속되지 않으면 크기 비교 불가

### String의 주요 메소드
|no|메소드명|메소드 기능|
|---|---------|----------|
|1| length() | 문자의 갯수|
|2| trim()|좌우의 공백제거|
|3| substring()|문자분해|
|4|intdexOf()  lastIndexOf()|문자의 위치비교|
|5|equals()|저장된 문자를 비교|
|6-1|contains()|포함찾기|
|6-2|startsWith()|시작찾기|
|6-3|endsWith()|끝찾기|
|7|valueOf()|static메소드,모든 기본형을 문자열로 변환,공통으로 사용가능|

```java
String s1="Hello";
s1.length();  // 문자열별로 사용
String s2="Hello Java";
String.valueOf(); // static이기 때문에 클래스 사용 가능
```


## 1.2.1 trim()
> 좌우 공백 제거
```java
String s = "background-image: url(' https://mp-seoul.jpg');";

String temp= s.substring(s.indexOf("'")+1,s.lastIndexOf("'"));
System.out.println(temp.trim()); // https://mp-seoul.jpg
```

## 1.2.2 substring()
> 문자열 자르기

```java
String s="0123456789";

String temp = s.substring(3,5);
System.out.println(temp); // 34
```
## 1.2.3 String.length()
## 1.2.4 String.indexOf()
## 1.2.5 String.lastIndexOf()
```java
String s = "background-image: url('https://mp-seoul.jpg');";

String temp= s.substring(s.indexOf("'")+1,s.lastIndexOf("'"));
System.out.println(temp); // https://mp-seoul.jpg
```
## 1.2.6 equals()

|equals|equalsIgnoreCase|
|------|-----------------|
|대소문자 구분|대소문자 구분 없음|
|로그인|검색|


## 1.2.7 String.valueOf()
> 모든 데이터형을 문자로 변환

- ```String.valueOf(int)``` 
- 윈도우, 웹, 모바일에서는 문자열만 취급함

-  유일한 static메소드임

## 1.2.8 contains()
> [찾기1] 문자열이 포함

## 1.2.9 startsWith()
> [찾기2] 시작 문자열

## 1.2.10 endWith()
> [찾기3] 끝 문자열

## 1.2.11 String.replace()




# 1.3. StringBuffer
> 빠른 속도로 문자열 결합시켜주는 함수

### 문자열 결합 방법
1. StringBuffer : 동기화 , 안정성 높음
```java
StringBuffer data = new StringBuffer();
data.append(String.valueOf((char)i));
```
2. StringBuilder : 비동기화, 가장 빠름
```java
StringBuilder data= new StringBuilder();
data.append(String.valueOf((char)i));
```
3. 
```java
String data="";
data+=(String.valueOf((char)i));
```


## 1.3.1 append()
## 1.3.2 join()
```java
String[] arr= {"홍길동","고길동","둘리","심청이","박문수"};
System.out.println(String.join("|",arr));

// 출력 : 홍길동|고길동|둘리|심청이|박문수
```
## 1.3.3 format()
```java
String str=String.format("%d - %d = %d", 10,2,10-2);
System.out.println(str);

// 출력 : 10 - 2 = 8
```




# 1.4. System
## 1.4.1. System.println()
> 화면 출력
## 1.4.2. System.exit()
> 프로그램 종료
## 1.4.3. System.gc
> "가비지컬렉션" 호출
> 메모리를 회수
## 1.4.4. System.currentTimeMillis()
> 현재 시간 불러오기




# 1.5. Math
> 수학에 관련된 함수

## 1.5.1 Math.random()
> 0.0 ~ 0.99의 수를 랜덤으로 추출

## 1.5.2 Math.ceil()
> 올림함수
- 총 페이지 수를 구할 때 자주 사용됨
```java
Math.ceil(10.5); // 11
```


# 1.6. Wrapper
> 기본형에 대한 클래스 
> 모든 데이터형을 사용하기 쉽게 클래스로 변경해줌

### 유형
- Double => double
- Byte => byte
- Integer => int
- Boolean => boolean

- parseInt()
- parseDouble()
- parseBoolean()
- parseLong()

### 박싱과 언박싱

- 박싱 : Primitive 자료형 -> Wrapper 클래스
```java
Integer i = 10;
```

- 언박싱 : Wrapper 클래스 -> Primitive 자료형
```java
Integer i = new Integer(100);
int k=i;
```
## 1.6.1 Integer()
```int i= (int)"10"; // Error! : 문자열은 정수로 형변환 불가```
- 계산기에서 숫자 입력 받을 때는 문자열로 받고, 계산할 때는 정수로 계산함

## 1.6.2 Double()
## 1.6.3 Boolean()
## 1.6.4 Long()



# 1.7. Thread
## 1.7.1 Thread.start()
## 1.7.2 Thread.run()



# 2. java.util
1. 프로그램에서 자주 사용하는 클래스의 집합
2. 반드시 import를 사용한다.


# 2.1 Random()
> 난수 , 임의의 수를 컴퓨터가 결정

### 사용방법
1. static이 아니다.```Random.nextInt()```형식으로 사용하지 않음  (static : **제어할 대상이 따로 없기 때문에** 코딩하자마자 저장 => 모두 동일하게 작동) 
2. 인스턴스임 (저장 공간을 따로 만들어줘야함 , 각자 다르게 작동)  
```java
Random r = new Random();
r.nextInt()
```

## 2.1.1 int nextInt()
### 범위
0~21억 4천 사이의 난수 발생(int 범위 내)

## 2.1.2 int nextInt(int n)
### 범위
지정된 범위의 수가 나온다.  
(예) ```int nextInt(100)```은 ```0 ~ 99```사이의 난수 발생

### 특징
오버로딩(같은 형식, 매개변수만 다르게 사용)


# 2.2 StringToknizer
> 단어별로 잘라주는 기능
- split과 유사
  - 배열을 잘라주는 것이 아님




## 2.2.1 nextToken()

### 특징
- 범위 초과시 에러 발생함

### 사용방법
```java
String msg="Red,Green,Blue,Black,Yellow";
StringTokenizer st = new StringTokenizer(msg,",");
String color1=st.nextToken();
String color2=st.nextToken();
String color3=st.nextToken();
String color4=st.nextToken();
String color5=st.nextToken();
```

## 2.2.2 hasMoreTokens()
> 사용방법
```java
String msg="Red,Green,Blue,Black,Yellow";
StringTokenizer st = new StringTokenizer(msg,","); // ","부분이 생략되어 있으면 공백(" ")을 기준으로 자름
while(st.hasMoreTokens())
{
  String color = st.nextToken();
}
```


# 2.3 regex

|구분기호|기능|예시|
|-|--|--|
|^|시작문자 |(예) 한글로 시작하는 모든 데이터: ```^[가-힇]```|
|||한글을 제외한 모든 데이터 : ```[^가-힇]```|
|$|끝문자|A$|
|.|임의의 한글자(모든글자)|\\.|
|\\||선택||
|?|있으면 출력 , 없으면 미출력||

# 2.4 Calendar 
> 요일, 마지막 날짜
### 사용방법
- new 사용해서 클래스 생성하지 않음 
- ```Calendar cal = Calendar.getInstance();```형식으로 클래스 생성
  - 싱글턴 패턴, 즉 메모리를 한 개만 생성하기 때문임
- 값 설정 : ``` cal.set(Calendar.DATE, 1);```
- 값 가져오기 : ```cal.get(Calendar.DATE);```



# 2.5 Date 
- 시스템 시간
- 날짜, 시간 변환
  -  ```import java.text.*;``` , ```SimpleDateFormat sdf = new SimpleDateFormat("yy-MM-dd");```
  - 년(yyyy yy) 월(M MM) 일(dd d) 시간(h hh H(0~23)) 분(mm) 초(s)

# 2.1 reflect



# 2.4 Scanner
- 도스창에서만 사용
- 문법 처리할 때만 사용


# 2.7 Collection
> 자료구조 : 가변형이기 때문에 배열을 대처하는 기능을 함
- 메모리 저장해서 사용시 편리함
- 사용되는 프로그램 : 입출력 
  - CURD프로그램 : 읽기 get(), 저장 add(), 삭제 remove(), 수정 set(), 저장갯수 가져오기 size()
- 단점
1. 메모리(프로그램 종료하면 이전에 입력했던 내용이 사라짐) => 대안 : 파일과 연동해서 영구저장
2. 모든 데이터형을 마구잡이로 저장 가능해서, 형변환이 어려움 => 대안 : 제네릭스 프로그램으로 일관되게 입력

### 컬렉션의 종류
![](https://img1.daumcdn.net/thumb/R720x0.q80/?scode=mtistory2&fname=http%3A%2F%2Fcfile8.uf.tistory.com%2Fimage%2F25068A3957A85E69226E25)

> List : 순서가 있고 중복된 데이터 추가
- index번호로 값을 찾음 
- 데이터베이스에 자주 사용됨
- 종류(아래 5가지 메소드는 동일)
ArrayList : 비동기화 , 인스턴스 메소드(new로 메모리 공간 생성)
Vector : 동기화
LinkedList
Queue
Stack

> Set : 순서가 없고 중복이 없는 데이터 추가
- 탐색기에 자주 사용됨
- 종류
HashSet
TreeSet

> Map : Key,Data 두 개를 동시에 저장
- 클래스 관리에 자주 쓰임(spring)
- 종류
Hashtable
HashMap


## 2.7.1 ArrayList
- 비동기화 , 맨 뒤에 붙일 땐 속도 빠름 , 중간 삽입은 번호를 새로 매겨야 해서 속도 느림
- Vector(동기화) , LinkedList(속도 가장 빠름)와 동일
- 인스턴스 메소드(new로 메모리 공간 생성) : ```ArrayList list = new ArrayList();```
- 기본형이 Object이기 때문에 꼭 형변환 시켜서 값 읽어줘야 함  
```int a=(int)list.get(0);```, ```double d= (double) list.get(1);```
- 데이터 형을 맞춰서 입력해줘야 편함, 데이터형이 뒤섞여있으면 for-each사용 불가
- 특정 index위치에 데이터 삽입 가능함 ```list.add(1,"강강강")```
  - 원래 있던 데이터는 추가된 만큼 index번호가 뒤로 밀림
- 리스트에 데이터 추가 : ```list.add("홍길동");```
  - Index번호 
- 리스트 크기 확인 : ```list.size();```
- 리스트 수정 : ```names.set(2, "둘리");```
- 리스트 전체 삭제 : ```names.clear();```



## 2.7.2 제너릭스 타입 
> 전체의 데이터형을 변경하는 것
- <T,E,V,K> : 임시변수 , 타입 임시 데이터형
```java
class Box<T>   // 임시로 데이터형을 T라고 지정
{
  T t;
  public void setT(T t)
  {
     this.t=t;
  }
  public T getT()
  {
     return t;
  }
}
Box<String> box = new Box<String>()   // 마지막에 데이터형을 String으로 결정
ArrayList<Integer> list = new ArrayList<Integer>(); // int는 wrapper클래스로 사용해야함을 유의!
```

# 2.7 HashMap
- put() : 값 입력할때
get() : 값 자져올때
clear()

# 3. java.net

## URL
## ServerSocket
- 전화기
- 서버 연결할 때 쓰는 것
## Socket
- 클라이언트 연결할 때 쓰는 것

# 4. java.io
> IO : Input(저장) , Outoput(읽기)

- FileInputStream , FileReader
- FileOutputStream , FileWriter
- BufferReader , InputStreamReader
- ObjectInputStream , ObjectOutputStream
- BufferedInputStream , BufferdOutputStream

- 데이터 저장하는 방법 3가지 
1. 정형화된 데이터 : 구분O, 필요한 데이터O, 필요없는 데이터 X
2. 반정형화 데이터 : 구분O, 필요한 데이터O, 필요없는 데이터 O
3. 비정형화 데이터 : 구분X, 필요한 데이터O, 필요없는 데이터 O

[스트림보다 버퍼의 속도가 더 빠른 이유](https://jhnyang.tistory.com/92)
- 스트림 : 통로를 만들어줘서 한 글자씩 읽어오는 것(파일-응용프로그램)
- 버퍼 : 중간에 메모리 임시공간을 만들어서 파일을 임시공간에 옮겨서 응용프로그램으로 읽어오는 것 (파일-임시공간-응용프로그램)
  - inputstreamreader를 반드시 같이 써줘야 하는데, 그 이유는 1byte를 2byte로 변환시켜줘야 한글이 안깨지기 때문이다.

### 종류
- 메모리 입출력 : output, input
- 파일 입출력
- 네트워크 입출력

### 장단점
- 장점 : 정확한 전송이 가능함 => 스트림(데이터 통로) 이용하기 때문에 
- 단점 : 단방향(입력과 출력이 다름)

### 데이터 읽는 방식
- 1byte (일반파일) : 바이트 스트림
  - InputStream / OutputStream (인터페이스 : read,write)
  - 업로드, 다운로드
- 2byte (문자,한글) : 문자 스트림
  - Reader / Writer (인터페이스)
- 객체자체를 저장 : 직렬화
  - ObjectInputStream
  - ObjectOutputStream
- 속도 빠르게 하는 것 : Buffer
  - BufferInputStream
  - BufferOutputStream

(주의점)  
1. 반드시 ```import java.io.*``` 사용해야 함
2. 반드시 예외처리 해야함 ```CheckException```


### 파일 읽기
- FileInputStream (1byte) : 한글이 있는 경우에는 한글이 깨짐
- FileReader (2byte) : 한글 안깨짐
- 형식
```java
FileInputStream fis = new FileInputStream("절대경로명");
while(파일끝까지)
{
  출력
}
fis.close(); // finally => try~catch에 상관없이 수행
```
- 데이터 읽는 두 가지 방식
1) 한글자씩 읽기: FileInputStream, FileReader  
```int read()``` * 리턴형이 글자 번호 , A는 65로 읽어옴 , char로 형변환해야함

2) 한줄씩 읽기 : BuffedReader  
```readLine()```


### 파일 쓰기
> 데이터를 쓰기(저장) 방법
- FileOutputStream : 한글자씩 저장
- FileWriter : 한 번에 저장
- BufferedReader , file


### 프로그램 작성(파일)
1. 전체 파일을 읽어서 분리 => 메모리에 저장
FileReader
StringTokenizer, split
2. 메모리에서 제어
(참고)
- 파일 : 분리할 수 없음 (전체를 통으로 저장하기 때문에) 
- 오라클 : 분리되어 있는 상태  
  - 필요시마다 오라클에 연결 => 메소드안에서 처리함


# 5. SQL
> 데이터베이스 연결
