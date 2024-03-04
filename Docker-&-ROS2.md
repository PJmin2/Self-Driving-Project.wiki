https://www.youtube.com/watch?v=EU-QaO6xTv4&t=6s

https://github.com/f1tenth/f1tenth_lab1_template/tree/24f7320ebf1b9a325a2039d4208204da4454d1ab 

# 도커란

가상 환경(컨테이너)에서 작업 환경을 구성하여 실행 및 환경 복사가 가능한 툴
또한 생성한 컨테이너를 네트워크를 통하여 다른 호스트와 공유가능

이를 통하여 작업 환경의 셋업 문제점을 알기 쉽고 파일 관리 및 공유가 쉬워진다.

기존에는 호스트의 기존 환경에 따라서 파일의 경로문제 및 버전등을 관리하기 어려워 문제가 多

- lab 1 -> 도커 환경에서 ROS2 설치 및 F1TENHT Gym 실행을 실습

https://docs.docker.com/desktop/install/windows-install/ 

윈도우 환경에서도 ubuntu 이미지를 삽입하여 리눅스 환경 및 ROS2 구축가능(But 용량확보 필요)



# ROS2

- peer to peer (p2p)

중앙서버를 거치지 않고 데이터를 분산하여 개인의 클라이언트 컴퓨터에서 처리(대역폭에 의존)
 
- multi-lingual

C, C++, Python, MATLAB, JAVA

- ROS1 -> ROS2

사용 언어 기준 버전 업데이트
Python3 and C++ 11
DDS(Data Distribution Service) 미들웨어 사용으로 인한 보안성 및 범용성 증가

https://ai-sinq.tistory.com/entry/ROS2%EC%99%80-DDS%EB%9E%80 

real time 가능

https://m.blog.naver.com/PostView.naver?blogId=ycpiglet&logNo=222195131325&categoryNo=139&proxyReferer= 

- action

요청을 통해 결과값에 도달할 때까지 지속적인 피트백 토픽 전송

- parameter

초기 설정값을 명령어로 외부에서 설정 및 수정가능

비트독에서 속도를 수정할 때는 action 파일을 종료 후 nano로 들어가서 속도를 수정해야 했지만 파라미터를 사용함으로써 노드를 실행 중에도 속도 수정이 가능

https://roboticsbackend.com/ros2-yaml-params/ (튜토리얼)

- underlay and overlay

underlay : setup.bash

overlay : local_setup.bash

https://intuitive-robotics.tistory.com/170 