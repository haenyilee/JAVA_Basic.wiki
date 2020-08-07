# MusicVO.java
## 1. 컬럼명 확인해서 변수 선언
## 2. GETTER/SETTER만들기

# MusicMain.java
## 1. 예외처리
```java
public class MusicMain {

	public static void main(String[] args) {
		
		try {

		} catch (Exception e) {
			
		}

	}

}
```
## 2. 파싱하려는 웹주소 복사해서 url연결
- 페이지 갯수만큼 for문 돌리기
```java
public class MusicMain {

	public static void main(String[] args) {
		
		try {
			for(int i=1;i<=4;i++)
			{
			}
		} catch (Exception e) {
			
		}

	}

}
```

- 페이지 url연결해서 페이지소스 긁어오기
```java
public class MusicMain {

	public static void main(String[] args) {
		
		try {
			for(int i=1;i<=4;i++)
			{
				Document doc = Jsoup.connect("https://www.genie.co.kr/chart/top200?ditc=D&ymd=20200807&hh=09&rtm=Y&pg="+i).get();
			}
		} catch (Exception e) {
			
		}

	}

}
```

## 3. html에서 각 컬럼요소 추출하기


