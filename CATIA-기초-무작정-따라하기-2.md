# 패드, 포켓, 샤프트

- Dimension : 설정한 치수 만큼
- Next : 다음 면 까지
- Last : 끝까지
- Plane : 평면이 없는 곳에 평면을 만들어줌



# 아이콘 정리

![image](https://user-images.githubusercontent.com/118132313/211691237-4fe5cf1e-91e4-459d-ab12-a23bd11158c0.png)

![image](https://user-images.githubusercontent.com/118132313/211691311-3a4b5b85-3074-4620-8997-5e4bb7ce668a.png)

- 스케치 할 때 위치를 정하고 방향도 정할 수 있음 (리버스 H, 리버스 V, 스왑)



![image](https://user-images.githubusercontent.com/118132313/211697020-c20fe76a-433c-42c7-b6be-f382b805209d.png)

![image](https://user-images.githubusercontent.com/118132313/211697080-071a87d3-4445-4674-94b7-0e45fb4e0613.png)

- 보강대 작업

![image](https://user-images.githubusercontent.com/118132313/211697242-3b8db6cf-2d62-4cf6-98fa-9598eac5af55.png)

- 선 따기

![image](https://user-images.githubusercontent.com/118132313/211729476-8edc93de-d91b-40e4-9dd0-5cebbb06db9d.png)

- 원형 패턴



# 명령어

- Hole : (구멍, 드릴 작업) : ![image](https://user-images.githubusercontent.com/118132313/211729809-a3789d15-971d-49b2-aee6-3df656117294.png)![image](https://user-images.githubusercontent.com/118132313/211729932-94859a0d-549c-4b8b-b8b5-bb457bd3775f.png)

  Positioning Sketch --> 구멍을 뚫을 위치 지정 --> 워크 벤치 종료 --> 구멍 깊이, 넓이 --> Type --> 구멍 종류 설정

  

- Draft Angle : 기울기 작업 (빼기 구배 (주물에서 빼기 쉽게 만드는 것)) : ![image](https://user-images.githubusercontent.com/118132313/211733011-d5acb14f-912b-40ee-962d-748f70b81a0e.png)<img src="C:\Users\82107\AppData\Roaming\Typora\typora-user-images\image-20230111152841621.png" alt="image-20230111152841621" style="zoom:67%;" />

각도 --> 어느 위치에 각이 생기는지 --> 기준면 -- > 측면 기준 아래인지 위인지



- Shell : (중공형상 = 속이 비어있는 형상 <=> 중실) 일정한 두깨만 남기고 속을 파내는 것

![image](https://user-images.githubusercontent.com/118132313/211734871-ac61b49a-d080-4104-ab44-1209d92289b6.png)

- Rib : 하나의 단면스케치가 하나의 경로 스케치를 따라 만들어지는 형상
  - 경로 스케치 끝 부분에 단면 스케치 생성 (수직 관계)
    - 1. 경로 S 작성
      2. 경로 S 끝에 수직면 (plane) 작성
      3. 작성한 plane에 단면 작성

![image](https://user-images.githubusercontent.com/118132313/211737234-38f5b7c9-40a9-4fcc-a21a-cf7a8fb24ed0.png)

1. 경로 스케치 ==> 커브에 수직 --> 단면 스케치

![image-20230111155051327](C:\Users\82107\AppData\Roaming\Typora\typora-user-images\image-20230111155051327.png)

![image](https://user-images.githubusercontent.com/118132313/211737629-582d6e8c-18e6-4366-be80-a1bf94ee77c3.png)

2. Rib --> 경로 스케치, 단면 스케치 클릭 후 형상 생성

- 스케치 코너 : 직각인 선을 곡선으로 바꿔줌

  ![image](https://user-images.githubusercontent.com/118132313/211737950-7fa146eb-4601-4d40-9712-986aa34c10f7.png)

![image](https://user-images.githubusercontent.com/118132313/211737906-608b3a61-90df-4da8-b2d7-cf351e4e3b5e.png)

- Multi Sections Solid : 서로 다른 단면을 연결하여 형상작성

ex) 아래 사각형과 위에 사각형을 연결

![image](https://user-images.githubusercontent.com/118132313/211742716-e277af3b-b29a-493e-93ac-cf2ebb2400a1.png)

닫기 점 에서 출발하여 1,2,3,4 점 위치 생성

![image](https://user-images.githubusercontent.com/118132313/211742861-edfc0a42-9c67-44d9-b8a6-37fe7bf0045b.png)

닫기 점 위치를 변경할 수 있음, 화살표를 클릭하여 방향을 반대로 할 수도 있음

![image](https://user-images.githubusercontent.com/118132313/211743065-6dd2913b-a6b7-4a13-8028-d22f74ab39b5.png)

![image-20230111163215075](C:\Users\82107\AppData\Roaming\Typora\typora-user-images\image-20230111163215075.png)

닫기 점을 일치 시킨 뒤 결합 탭에 들어가서 임의로 점을 지정해줄 수 있음

![image](https://user-images.githubusercontent.com/118132313/211744516-f809f058-849f-4925-ab80-3b6793050809.png)