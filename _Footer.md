## 글 작성 시간 구현 로직
서버사이드에서 comment 작성시간 구현을 위해 검색을 통해 간단한 로직을 찾아서 우리 프로젝트의 자바 소스코드에 넣었습니다. com.zpop.web.util패키지에 넣어두었으니 필요할때 사용하세요. static 메소드이므로 객체생성없이 System.out.print처럼 사용하면 됩니다.

`
TIME_CONST.getElapsedTime(date);
`

## 뷰단에서 날짜 포맷 변경하기
타임리프 문법입니다. [여기를 누르시오](https://www.thymeleaf.org/doc/tutorials/3.0/usingthymeleaf.html#dates)

## `<span>` 과 `<span>` 사이 공백 없애기
html소스코드에서 `<span>`태그 작성시 에디터 개행을 통해 위아래 연속으로 여러개를 만들면 그 개행문자만큼의 공간이 실화면에서 `<span>`사이에 띄어져 나와 보기가 좋지않게 된다. 그럴때는 여백을 없애고싶은 곳에 아래와 같이 주석처리를 하면 됨.


`<span>블라블라</span><!-- `

`--><span>블라블라블라</span>`
