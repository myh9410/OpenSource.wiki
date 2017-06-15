# Pygame - Tetris
## 간단한 소개
### 1984년 구소련의 프로그래머 알렉세이 파지노프가 만든 퍼즐 게임. 그리고 게임 역사의 레전드가 된 게임. 2017년 기준으로 33주년을 맞았다. 

게임의 룰은 벽돌을 쌓으면서 그 벽돌이 한 줄을 꽉 채우면 그 줄은 사라지고 이런 식으로 벽돌이 맨 위까지 안 쌓이게 끝까지 버티면서 플레이하는 게임이다.

알렉세이 파지노프가 전통 퍼즐게임인 '펜토미노(Pentomino)' 를 개량하여 만든 것. 5개의 사각형이 조합된 모양의 도형들을 이용하던 '펜토미노' 가 1984년 당시의 기술로는 게임화하기에 다소 복잡했던 까닭에 이를 4개의 사각형 조합으로 개량하면서 이름도 'Tetra~(4개의)' 를 붙인 '테트리스' 로 붙였다.
## S,Z,J,L,I,T,O모양의 블럭
![이런 형식으로 각각 모양의 블럭을 생성](https://github.com/myh9410/OpenSource/blob/master/screenshots/code_tetrimino.png)
### 위의 블럭들을 class화 시켜서 main파일(Tetris.py)에서 불러올 수 있게 설정함.

## Start and Game Over screen
![인게임에서 시작화면](https://github.com/myh9410/OpenSource/blob/master/screenshots/code_StartScreen.png)
### 640*600짜리 직사각형 만들어서 그 위에 제목과 'press space to start'라는 문구를 적고 blink라는 boolean변수를 통해 깜빡이도록 설정하고, event.type == KEYDOWN을 통해서 space bar를 누르면 start 라는 변수가 True로 바뀌도록 설정함.

![인게임에서 게임 오버 화면](https://github.com/myh9410/OpenSource/blob/master/screenshots/code_GameOverScreen.png)
### Start화면과 마찬가지로 게임오버되는 조건을 달성하면 Game Over라는 문구와 press SPACE BAR to continue라는 문구를 게임 화면상에 띄우고 초기 설정했던 변수들을 다 초기화 시켜줌.

## Menu Box
![게임 실행시 보이는 우측의 메뉴 박스](https://github.com/myh9410/OpenSource/blob/master/screenshots/code_InGameUI.png)
### 인 게임에서 블럭이 떨어지는 보드 우측에 직사각형을 생성, 그 후 그 위에 HOLD, NEXT, SCORE, LEVEL, GOAL 등의 텍스트와 그 텍스트 아래에 HOLD와 NEXT에는 현재 홀딩한 블럭과 다음에 나올 블럭을, SCORE에는 현재 점수를, LEVEL에는 현재 레벨을 GOAL에는 다음 레벨로 올라가기 위해서 지워야하는 라인의 갯수를 나타냄.
## Holding, Pause
![홀딩과 퍼즈를 작동시켜주는 코드](https://github.com/myh9410/OpenSource/blob/master/screenshots/code_LvUP_Pause_Holding.png)
### 홀딩기능 퍼즈기능을 보여주는 코드
### event.key를 통해서 p키를 눌렀을 때는 pause라는 변수를 True값으로 바꿔주고 if pause : 의 부분을 실행. 떨어지고 있던 블럭을 안보이도록 설정해주고, 퍼즈 화면을 보여줌. 퍼즈 상태에서 아무 키나 눌렀을 때 퍼즈가 풀리고 떨어지고 있던 블럭이 다시 그 위치에서부터 떨어지도록 설정함.
### 홀딩 기능의 경우 초기 설정에서 hold_mino = -1로 설정해 뒀는데 이를 mino (랜덤으로 1~7사이의 블럭을 받음)(현재 떨어지고 있는 블럭)로 설정 해준다. 그리고 mino를 next_mino(다음에 떨어질 블럭)으로 바꿔주고 next_mino를 랜덤으로 1~7사이의 블럭을 받을 수 있도록 설정한다.  홀딩을 풀 경우, hold_mino와 mino를 각각 mino와 hold_mino로 바꿔줌으로써 홀딩해둔 블럭이 다시 떨어지는 블럭이 되도록, 떨어지고 있던 블럭이 홀딩된 블럭이 되도록 설정함.


## Rotation, Reverse Rotation, block movement
![회전과 역회전 블럭의 좌우 움직임에대한 코드](https://github.com/myh9410/OpenSource/blob/master/screenshots/code_rotation_left_right_move.png)
### 회전과 역회전의 경우 is_turnable 함수를 이용해서 돌릴 수 있는 블럭인지 아닌지 확인한다. 돌릴 수 있는 블럭의 경우 dx와 dy의 값을 바꿔주어서 회전되도록 설정하고, rotation이라는 변수를 통해 360도 다 돌아 갔을 시에는 rotation =0일때랑 다시 같은 형태가 되도록 설정한다. 역회전의 경우는 rotation이라는 변수를 정방향 회전하던 것의 반대로 회전하도록 설정함.

## Block movement in game
![인게임에서 블럭 생성, 제거 등](https://github.com/myh9410/OpenSource/blob/master/screenshots/code_InGameScreen.png)
![인게임에서 블럭 생성, 제거 등](https://github.com/myh9410/OpenSource/blob/master/screenshots/code_Remove_dropBlock.png)
### 게임 실행시의 블럭의 움직임(블럭의 낙하 속도, 블럭이 한칸씩 떨어짐, 한 블럭이 떨어지면 다음 블럭이 떨어짐. 등)을 나타낸 코드
