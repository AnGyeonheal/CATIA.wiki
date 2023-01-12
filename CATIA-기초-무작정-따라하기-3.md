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

![image](https://user-images.githubusercontent.com/118132313/211982414-4c7e0748-dc2a-4344-880d-a2fe5a740193.png)

![image](https://user-images.githubusercontent.com/118132313/211982463-98f4606d-c511-49a4-ad40-87e6158ca578.png)

- 사각 패턴
  - Instance: 반복할 갯수
  - Spacing : 유격
  - Object to pattern : 방향

# 명령어

- Hole : (구멍, 드릴 작업) : ![image](https://user-images.githubusercontent.com/118132313/211729809-a3789d15-971d-49b2-aee6-3df656117294.png)![image](https://user-images.githubusercontent.com/118132313/211729932-94859a0d-549c-4b8b-b8b5-bb457bd3775f.png)

  Positioning Sketch --> 구멍을 뚫을 위치 지정 --> 워크 벤치 종료 --> 구멍 깊이, 넓이 --> Type --> 구멍 종류 설정

  

- Draft Angle : 기울기 작업 (빼기 구배 (주물에서 빼기 쉽게 만드는 것)) : 

  ![image](https://user-images.githubusercontent.com/118132313/211733011-d5acb14f-912b-40ee-962d-748f70b81a0e.png)

  ![image](https://user-images.githubusercontent.com/118132313/211989029-37015ffb-a46f-48be-aa4a-842c58e3a6ee.png)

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

![image](https://user-images.githubusercontent.com/118132313/211989150-ec4430d4-12c7-49ea-961e-91655196b174.png)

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

![image](https://user-images.githubusercontent.com/118132313/211988854-80f6b5b6-f719-4700-aeb4-9a1839939647.png)

닫기 점을 일치 시킨 뒤 결합 탭에 들어가서 임의로 점을 지정해줄 수 있음

![image](https://user-images.githubusercontent.com/118132313/211744516-f809f058-849f-4925-ab80-3b6793050809.png)



# 동력전달장치(POWER Train) 만들기

![image](https://user-images.githubusercontent.com/118132313/211981556-3435d971-cb29-4fb9-a1f3-089927187763.png)

![image](https://user-images.githubusercontent.com/118132313/211981997-31d46acd-383c-48d2-9651-4ae2436e3f04.png)

※ 하단부 필렛 먼저 넣기

※ 기준면 생성

※ 상단 원기둥은 Shaft 기능 사용

※ 보강대 하단부 필렛 유의하여 제작

※ hole (구멍 뚫기) 기능 사용하기 [카운터 보어, 드릴 (simple)]

※ 원형 패턴 사용하여 구멍 뚫기

# 조립(Assemble)

## 1. 불러오기

![image](https://user-images.githubusercontent.com/118132313/211982708-f87cdf82-6441-457f-a7d6-34a13f66f10d.png)

- 시작 --> 기계 디자인 --> 어셈블리 디자인

![image](https://user-images.githubusercontent.com/118132313/211974584-b83fccb2-e1d3-426d-b5c6-07951dba8764.png)

- 기존 컴포넌트 --> 프로덕트 클릭 --> 불러오기

## 2. 위치변경

![image](https://user-images.githubusercontent.com/118132313/211975227-07d5a25d-0209-40fc-a831-db94bbf41913.png)

- 조작 --> 제약조건에 따라 체크 --> 위치 대략 맞추기



## 3. 조립 (고정, 일치, 접촉, 오프셋)

![image](https://user-images.githubusercontent.com/118132313/211978936-d5486e17-94c7-46e0-8ace-209909eb8938.png)

- 고정, 일치, 접촉, 오프셋.. 이용하여 조립
  - 고정 : 가장 처음 고정 되어야 하는 부분
  - 일치 : 같은 축을 공유하는 파트끼리 
  - 접촉 : 맞닿은 면끼리
  - 오프셋 : 파트끼리 거리 두기

![image](https://user-images.githubusercontent.com/118132313/211985921-43134407-9320-422f-a49e-c1d26486db1a.png)

- 대상 간의 측정 : CATIA는 중간에 위치하는 기능이 없으므로 직접 측정하여 중간에 위치해야함

![image](https://user-images.githubusercontent.com/118132313/211979635-855fd48e-9509-4e63-a911-97d67b82d2bb.png)

-  갱신 ( ctrl + U )



## 4. 검토

- 조작 --> 움직여보면서 확인하기

# Clamper 조립해보기

1. 파트 불러오고 Base 고정

![image](https://user-images.githubusercontent.com/118132313/211982979-e84f6a8f-4c11-49a3-874d-48e9f22b77f7.png)

2. 각 파트 조립

![image](https://user-images.githubusercontent.com/118132313/211988582-d07dc9e8-c027-4111-aa9f-d2436807e864.png)

![image](https://user-images.githubusercontent.com/118132313/211987760-128a9ab5-5968-4c56-b913-caaf1a567219.png)

- 간섭에서 중지 조작 : 최대 이동, 최소 이동을 알 수 있음

![image](https://user-images.githubusercontent.com/118132313/211987090-9e92136e-bbc0-4a2e-be5f-87cee5bc586b.png)

![image](https://user-images.githubusercontent.com/118132313/211988425-59c76348-f4ad-4ef1-8e96-8aaa5a7a5fdb.png)

- 최대 각도와 최저 각도 측정 : 3.27 ~ 13.438

  



