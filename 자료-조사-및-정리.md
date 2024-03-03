# 수행계획서 소프트웨어&기술 부분 정리
(2024-03-02 20:47 생성)


## 파이프라인 개요
<p align="center"><img src="https://github.com/PJmin2/Self-Driving-Project/assets/146954412/635d3c38-63a5-437f-a48a-d6676ddd73ff" width="80%" height="80%"></p>

https://www.youtube.com/watch?v=v6w_zVHL8WQ (37:53)

## Module A: AV(Autonomous Vehicles) Driving Basics

1. ROS2

2. F1TENT Gym

## Module B: Reactive Methods

3. PID Control, Motor Control

- 직선 경로를 추종하는 최적의 PID gain값 조절을 통하여 진동없이 직진이 가능해야함
- 현실 환경에서 직접 테스트를 통하여 값 조절

## Module C: Map-based Methods

4. ICP(Interactive Closest Point) Algorithm

- 기존에 미리 스캔된 맵과 현재 라이더에서 스캔된 맵을 이동 및 회전을 통하여 매칭시켜 자신의 현재 위치를 파악

<p align="center"><img src="https://github.com/PJmin2/Self-Driving-Project/assets/146954412/28e5f48d-c789-46b3-992c-4026286dae70" width="80%" height="80%"></p>

https://en.wikipedia.org/wiki/Iterative_closest_point 

5. Cartographer

- 구글에서 제공하는 실시간 SLAM 라이브러리

6. Particle Filter

- 현재 차량의 초기 위치를 모를 때 맵상에 위치를 무작위로 분포하여 차량의 자세 이동과 센서 입력값에 따른 각 파티클의 맵 일치 가중치를 부여하여 업데이트를 통해 확률적으로 현재 위치를 파악

https://velog.io/@soup1997/Particle-Filter 
https://alida.tistory.com/62 
https://jinyongjeong.github.io/2017/02/22/lec11_Particle_filter/ 
https://soohwan-justin.tistory.com/48 

7. Pure Pursuit & Stanley

- 경로 추종 알고리즘

- 관성이 큰 상황이나 고속 환경에서는 Stanley 알고리즘이 좋다. 반대로 장애물이 많아서 정확하게 가야하는 좁은 길이거나 주변 상황의 많은 것들을 고려해야하여 속도를 느리게 해야하는 주차장과 같은곳에서는 Pure pursuit 알고리즘의 성능이 적합

https://velog.io/@jm2372/%ED%8C%90%EB%8B%A8-Week1 

https://m.blog.naver.com/rich0812/222592223219
 
https://blog.naver.com/rich0812/222598072957 

## Module D: Motion Planning

### Global Planning

- Planning in discrete space with search-based planning methods (A*, Dijkstra's)

### Local Planning

- Planning in continuous space with probabilistic planning methods (RRT, RRT*)

RRT(Rapidly-exploring Random Tree) Algorithm

## Model Predictive Control

MPC

# ROS2 & Docker




