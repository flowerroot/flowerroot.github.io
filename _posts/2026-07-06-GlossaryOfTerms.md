---
layout: single
title: "용어 정리."
categories: Development_Note
tag: 
toc: true
toc_sticky: true
---



## 멀티스레드의 역효과



## 용어정리

### 서론

오늘은 내가 줏어들은 단어들을 정리하는 시간을 가지고자 한다.

혹시나 누군가가 이 글을 본다면 틀린 내용이 있을 수 있으니 참고만하고 꼭 교차확인하길 바란다.



### 머신비전 주요 하드웨어 및 소프트웨어 계통도

| 업체명                    | 제품명                                      |     구분      | 비고                               |
| :------------------------ | :------------------------------------------ | :-----------: | :--------------------------------- |
| **Euresys**               | Open eVision                                | Library / S/W | Image Processing                   |
|                           | eGrabber                                    | Driver / SDK  | GenTL                              |
| **Matrox**                | MIL Library                                 |    Library    | Image Processing                   |
|                           | MIL Configurator                            |      S/W      | Cam Set                            |
|                           | Matrox Intellicam                           |      S/W      | Cam Live                           |
|                           | Rapixo (Frame Grabber)                      |  H/W / Board  | Cam 제어 및 취득 Library / `*.dcf` |
| **Teledyne DALSA**        | Sapera CamExpert                            |      S/W      | Cam 제어 및 취득 Library / `*.ccf` |
|                           | Sapera Explorer                             |    제어판     |                                    |
|                           | Sapera Z-Expert<br>(Z-Trak Profile Sensors) |   3D 측정용   |                                    |
|                           | Sapera LT                                   |      SDK      | Image Processing                   |
| **MVTec Software**        | HALCON                                      |    Library    |                                    |
| **NVIDIA**                | CUDA                                        |      SDK      | Memory 관리                        |
|                           | CUDNN                                       |      SDK      | Library                            |
|                           | TensorRT                                    |      SDK      | Inference Engine                   |
| **Hikrobot**              | MVS_STD                                     |      S/W      | Cam Set, Live                      |
| **Intel / OpenCV.org**    | OpenCV                                      |    Library    | Image Processing                   |
| **미국 국립보건원 (NIH)** | ImageJ                                      |      S/W      | Image Processing                   |



### 인터페이스 표준 및 하드웨어/소프트웨어 통신 규격

|  구분   |         용도          | 규격명                                     |   방식   |         Version         |     속도 (Gbps)      | 장점            | 단점                                                         |
| :-----: | :-------------------: | :----------------------------------------- | :------: | :---------------------: | :------------------: | :-------------- | :----------------------------------------------------------- |
| **H/W** | Cam -> PC<br>(Image)  | GigE / GigE Vision                         | Ethernet | GigE<br>5GigE<br>10GigE |     1<br>5<br>10     | 저렴            | CPU 점유율 높음,<br>대용량 초고속 한계,<br>실시간성 (지연시간) 저하 |
|         |                       | CoaxPress (CXP)                            |   동축   |     CXP-6<br>CXP-12     | 6.25 * x<br>12.5 * x | CPU 점유율 낮음 | 비쌈 (Grabber 필수),<br>Cable 유연성 낮음 (기동성 저하)      |
| **S/W** | S/W -> Cam<br>(제어)  | GenICam<br>(Generic Interface for Cameras) |   XML    |                         |                      |                 |                                                              |
|         | Cam -> S/W<br>(Image) | GenTL<br>(Generic Transport Layer)         |   cti    |                         |                      |                 |                                                              |



끝.