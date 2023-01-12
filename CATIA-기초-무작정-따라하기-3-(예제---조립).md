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

  