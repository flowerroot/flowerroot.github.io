---
layout: single
title: "머신비전 주요 기술 요소: 제조사/제품/규격 용어 정리."
categories: Development_Note
tag: 
toc: true
toc_sticky: true
---



## 용어정리

### 서론

오늘은 내가 줏어들은 단어들을 정리하는 시간을 가지고자 한다.

혹시나 누군가가 이 글을 본다면 틀린 내용이 있을 수 있으니 참고만하고 꼭 교차확인하길 바란다.



### 머신비전 주요 하드웨어 및 소프트웨어 계통도

| 업체명                              | 제품명                                      | 구분          | 비고                        |
| :---------------------------------- | :------------------------------------------ | :------------ | :-------------------------- |
| **Euresys**<br>(벨기에)             | Open eVision                                | 라이브러리    | 영상처리                    |
|                                     | Open eVision Studio                         | 소프트웨어    | 영상처리                    |
|                                     | eGrabber                                    | SDK           | GenTL                       |
|                                     | Coaxlink                                    | Frame Grabber | 영상취득 / *.js *.txt       |
| **Zebra**<br>(Matrox)<br>(캐나다)   | MIL Library                                 | SDK           | 영상처리                    |
|                                     | MIL Configurator                            | 소프트웨어    | 카메라 설정                 |
|                                     | Matrox Intellicam                           | 소프트웨어    | 카메라 라이브               |
|                                     | Rapixo                                      | Frame Grabber | 영상취득 / *.dcf            |
|                                     | Radient                                     | Frame Grabber |                             |
| **Teledyne DALSA**<br>(캐나다)      | Sapera CamExpert                            | 소프트웨어    | 카메라 설정, 라이브         |
|                                     | Sapera Explorer                             | 소프트웨어    |                             |
|                                     | Sapera Z-Expert<br>(Z-Trak Profile Sensors) | 소프트웨어    |                             |
|                                     | Sapera LT                                   | SDK           | 영상처리                    |
|                                     | Xtium                                       | Frame Grabber | 영상취득 / *.ccf            |
|                                     | Xcelera                                     | Frame Grabber |                             |
|                                     | Genie                                       | 카메라        | Area Scan                   |
|                                     | Linea                                       | 카메라        | 고속 Line Scan              |
|                                     | Piranha                                     | 카메라        | 고성능 Line Scan            |
|                                     | Falcon                                      | 카메라        | 고속 / 고해상도             |
|                                     | Z-Trak                                      | 카메라        | 3D                          |
|                                     | Calibir                                     | 카메라        | 적외선                      |
| **Hikrobot**<br>(중국)              | MVS_STD                                     | SDK           | 카메라 설정, 라이브         |
|                                     | MV-GEC                                      | Frame Grabber |                             |
|                                     | CA                                          | 카메라        | 고해상도 / 고성능 Area Scan |
|                                     | CE                                          | 카메라        | GigE/USB Area Scan          |
|                                     | CH                                          | 카메라        | 고속 Area Scan              |
|                                     | CS                                          | 카메라        | 소형 Area Scan              |
|                                     | CL                                          | 카메라        | Line Scan                   |
|                                     | SC                                          | 카메라        | 이미지 프로세서 내장        |
| **MVTec Software**<br>(독일)        | HALCON                                      | 라이브러리    | 영상처리                    |
|                                     | Hdevelop                                    | 소프트웨어    | 영상처리                    |
| **Intel / OpenCV.org**<br>(미국)    | OpenCV                                      | 라이브러리    | 영상처리                    |
| **미국 국립보건원 (NIH)**<br>(미국) | ImageJ                                      | 소프트웨어    | 영상처리                    |
| **NVIDIA**<br>(미국)                | CUDA                                        | SDK           | 병렬 연산 가속              |
|                                     | CUDNN                                       | 라이브러리    | 딥러닝 연산 가속            |
|                                     | TensorRT                                    | SDK           | 딥러닝 추론 최적화 엔진     |



### 인터페이스 표준 및 하드웨어/소프트웨어 통신 규격

|      구분      |              용도               | 규격명                                     |   방식   |         Version         |     속도 (Gbps)      | 장점            | 단점                                                         |
| :------------: | :-----------------------------: | :----------------------------------------- | :------: | :---------------------: | :------------------: | :-------------- | :----------------------------------------------------------- |
|  **하드웨어**  |    카메라 -> PC<br>(이미지)     | GigE / GigE Vision                         | Ethernet | GigE<br>5GigE<br>10GigE |     1<br>5<br>10     | 저렴            | CPU 점유율 높음,<br>대용량 초고속 한계,<br>실시간성 (지연시간) 저하 |
|                |                                 | CoaxPress (CXP)                            |   동축   |     CXP-6<br>CXP-12     | 6.25 * x<br>12.5 * x | CPU 점유율 낮음 | 비쌈 (Grabber 필수),<br>케이블 유연성 낮음 (기동성 저하)     |
| **소프트웨어** | 소프트웨어 -> 카메라<br>(제어)  | GenICam<br>(Generic Interface for Cameras) |   XML    |                         |                      |                 |                                                              |
|                | 카메라 -> 소프트웨어<br>(Image) | GenTL<br>(Generic Transport Layer)         |   cti    |                         |                      |                 |                                                              |



끝.