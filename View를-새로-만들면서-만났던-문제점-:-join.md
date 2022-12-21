　
　
　
# 🖐내가 참여한 모임 - SQL JOIN

<br>
<br>
<br>

<p align="center">
figma에 작성한대로 내가 참여한 모임 페이지를 구현하기 위해서 SQL문을 작성하다가 만난 문제점에대한 WIKI
  <br><br>
 <img src="https://user-images.githubusercontent.com/112043767/208811403-b0b594e9-05cc-4d4d-84d1-f1cb5f368bf4.png" width="80%" >
</p><br><br>



### 👀 내가 참여한 모임 페이지에서 요구하는 기능은 아래와 같다
* 회원이 참여한 모든 모임에 대해서 조회할 수 있어야한다.
* 모임이 마감된 후, 회원이 참여했던 모임에 대해서 다른 회원 평가할 수 있어야한다. 
* 평가가 완료되면 다른 회원의 인기도가 반영되어야 하고, 평가완료 버튼을 표시해야 한다.


### 👀 erd cloud에서 테이블상, 필요한 테이블은 크게 4개
* 참여 (기준)
* 모임 (++ 모임에 연결된 카테고리, 연령범위, 지역)
* 회원
* 평가


처음에는 내가 참여한 모임 페이지에서 기본적으로 보이는 리스트는 메인화면에서 사용하는 MeetingThumb뷰와 동일하고
참여 테이블만 join 시켜주면 생각하고 테스트를 진행했었다.

그런데 meetingThumb view를 기준으로 새로운 view를 만드려고 하니 여러가지 문제점이 있었다. 

첫번째로 
![image](https://user-images.githubusercontent.com/112043767/208886236-e8dc1d2d-792a-4b1e-a176-17be12f7e360.png)





