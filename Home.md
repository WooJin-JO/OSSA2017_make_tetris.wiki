# 2017CSE2019 오픈소스 개발
# Project #02 2012048908 조우진
***
## 스크린샷
### 기본 화면
![](https://raw.githubusercontent.com/WooJin-JO/OSSA2017_make_tetris/master/Tetris/img/1.png)
![](https://raw.githubusercontent.com/WooJin-JO/OSSA2017_make_tetris/master/Tetris/img/2.png)
![](https://raw.githubusercontent.com/WooJin-JO/OSSA2017_make_tetris/master/Tetris/img/5.png)
## 
### 키 설명
![](https://raw.githubusercontent.com/WooJin-JO/OSSA2017_make_tetris/master/Tetris/img/3.png)
## 
### 테트리스 가로 넓이 선택
![](https://raw.githubusercontent.com/WooJin-JO/OSSA2017_make_tetris/master/Tetris/img/4.png)
## 

# 구현 기능
## 기본 구현 기능
1. 7종류의 블럭이 랜덤하게 내려옵니다.
1. 특정 키를 눌러 블럭을 회전시킬 수 있습니다.
1. 회전한 블럭이 아래에 쌓입니다.
1. 한 줄 가득 블럭이 쌓이면 그 줄이 지워집니다.

## 추가 구현 기능
1. 점수를 구현했습니다.[한줄 제거시 1점]
1. 레벨에 따라서 속도가 빨라집니다.[10점당 1레벨 상승]
1. 초기화면에 메뉴를 만들었습니다.
![](https://raw.githubusercontent.com/WooJin-JO/OSSA2017_make_tetris/master/Tetris/img/2.png)
1. 키를 알려주는 메뉴 페이지를 추가 하였습니다.
![](https://raw.githubusercontent.com/WooJin-JO/OSSA2017_make_tetris/master/Tetris/img/3.png)
1. Tetris 가로 넓이를 선택하는 메뉴 페이지를 추가 하였습니다.
![](https://raw.githubusercontent.com/WooJin-JO/OSSA2017_make_tetris/master/Tetris/img/4.png)
1. Tetris 가로 넓이를 선택 할 수 있습니다.[기본값 10칸, 10~24칸(2칸 간격)]
1. 배경음을 추가하였습니다.
1. 배경음이 2가지중 1가지가 랜덤하게 재생 됩니다.
   1. Motivity-Nam,Goo-min
   1. Second run-Nam,Goo-min
   1. [배경음 출처](http://tales.nexon.com) 다운로드에서 다운로드 가능[비상업적 목적으로 이용시 제한 없이 이용가능]
1. 일시정지 기능 구현 [Press Button "P"]

# 현재 알려진 Bug
1. 메뉴 선택후 선택 직전의 텍스트들이 사라지지 않는다.
   * Ex) 키설명 메뉴, 가로 넓이 선택 메뉴에서 메인 메뉴로 돌아가면 키설명, 가로 넓이 선택때의 텍스트가 잔상처럼 남아 있는다.