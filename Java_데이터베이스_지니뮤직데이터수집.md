> 지니 뮤직차트200 데이터 수집하기

# MusicVO.java
## 1. 컬럼명 확인해서 변수 선언
```java
package com.sist.dao;

public class MusicVO {

    private int mno;
    private String title;
    private String singer;
    private String album;
    private String state;
    private int idcrement;
    private String key;
    private String poster;
}

```

## 2. GETTER/SETTER만들기
```java
public class MusicVO {

    private int mno;
    private String title;
    private String singer;
    private String album;
    private String state;
    private int idcrement;
    private String key;
    private String poster;
	public int getMno() {
		return mno;
	}
	public void setMno(int mno) {
		this.mno = mno;
	}
	public String getTitle() {
		return title;
	}
	public void setTitle(String title) {
		this.title = title;
	}
	public String getSinger() {
		return singer;
	}
	public void setSinger(String singer) {
		this.singer = singer;
	}
	public String getAlbum() {
		return album;
	}
	public void setAlbum(String album) {
		this.album = album;
	}
	public String getState() {
		return state;
	}
	public void setState(String state) {
		this.state = state;
	}
	public int getIdcrement() {
		return idcrement;
	}
	public void setIdcrement(int idcrement) {
		this.idcrement = idcrement;
	}
	public String getKey() {
		return key;
	}
	public void setKey(String key) {
		this.key = key;
	}
	public String getPoster() {
		return poster;
	}
	public void setPoster(String poster) {
		this.poster = poster;
	}
}
```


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


