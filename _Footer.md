## 글 작성 시간 구현 로직
서버사이드에서 comment 작성시간 구현을 위해 검색을 통해 간단한 로직을 찾아서 우리 프로젝트의 자바 소스코드에 넣었습니다. com.zpop.web.utils패키지에 넣어두었으니 필요할때 사용하세요. static 메소드이므로 객체생성없이 System.out.print처럼 사용하면 됩니다.

`
elapsedTimeCalculator.getElapsedTime(date);
`

## 뷰단에서 날짜 포맷 변경하기
타임리프 문법입니다. [여기를 누르시오](https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html#dates)

## `<span>` 과 `<span>` 사이 공백 없애기
html소스코드에서 `<span>`태그 작성시 에디터 개행을 통해 위아래 연속으로 여러개를 만들면 그 개행문자만큼의 공간이 실화면에서 `<span>`사이에 띄어져 나와 보기가 좋지않게 된다. 그럴때는 여백을 없애고싶은 곳에 아래와 같이 주석처리를 하면 됨.


`<span>블라블라</span><!-- `

`--><span>블라블라블라</span>`

## 가끔 뜨는 톰캣 에러
톰캣(스프링 부트 포함)을 오래 켜두면 가끔 아래와 같은 오류가 뜨는데 톰캣 자체는 정상작동을 유지한다.

![image](https://user-images.githubusercontent.com/117254352/208280646-8aca9400-a423-448d-a89a-eae11514ce8e.png)

이 오류는 서버에 https가 적용이 안되어있는데 브라우저가 https로 request를 보내서 일어나는 일이므로 무시해도 됨.

[스택오버플로우 참고](https://stackoverflow.com/questions/42218237/tomcat-java-lang-illegalargumentexception-invalid-character-found-in-method-na)

## 타임리프 삽입문 안에서 문자열 연결방법

`
 th:text="'댓글 ' + ${countOfComment}+' 개'"
`