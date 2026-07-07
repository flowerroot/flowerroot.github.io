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

| 업체명                              | 제품명                                      | 구분          | 비고                             |
| :---------------------------------- | :------------------------------------------ | :------------ | :------------------------------- |
| **Euresys**<br>(벨기에)             | Open eVision                                | Library       | Image Processing                 |
|                                     | Open eVision Studio                         | S/W           | Image Processing                 |
|                                     | eGrabber                                    | SDK           | GenTL                            |
|                                     | Coaxlink                                    | Frame Grabber | Image Grab / *.js *.txt          |
| **Zebra**<br>(Matrox)<br>(캐나다)   | MIL Library                                 | SDK           | Image Processing                 |
|                                     | MIL Configurator                            | S/W           | Cam Set                          |
|                                     | Matrox Intellicam                           | S/W           | Cam Live                         |
|                                     | Rapixo                                      | Frame Grabber | Image Grab / *.dcf               |
|                                     | Radient                                     | Frame Grabber |                                  |
| **Teledyne DALSA**<br>(캐나다)      | Sapera CamExpert                            | S/W           | Cam Set, Live                    |
|                                     | Sapera Explorer                             | S/W           |                                  |
|                                     | Sapera Z-Expert<br>(Z-Trak Profile Sensors) | S/W           |                                  |
|                                     | Sapera LT                                   | SDK           | Image Processing                 |
|                                     | Xtium                                       | Frame Grabber | Image Grab / *.ccf               |
|                                     | Xcelera                                     | Frame Grabber |                                  |
|                                     | Genie                                       | Camera        | Area Scan                        |
|                                     | Linea                                       | Camera        | 고속 Line Scan                   |
|                                     | Piranha                                     | Camera        | 고성능 Line Scan                 |
|                                     | Falcon                                      | Camera        | 고속 / 고해상도                  |
|                                     | Z-Trak                                      | Camera        | 3D                               |
|                                     | Calibir                                     | Camera        | 적외선                           |
| **Hikrobot**<br>(중국)              | MVS_STD                                     | SDK           | Cam Set, Live                    |
|                                     | MV-GEC                                      | Frame Grabber |                                  |
|                                     | CA                                          | Camera        | 고해상도 / 고성능 Area Scan      |
|                                     | CE                                          | Camera        | GigE/USB Area Scan               |
|                                     | CH                                          | Camera        | 고속 Area Scan                   |
|                                     | CS                                          | Camera        | 소형 Area Scan                   |
|                                     | CL                                          | Camera        | Line Scan                        |
|                                     | SC                                          | Camera        | Image Processor 내장             |
| **MVTec Software**<br>(독일)        | HALCON                                      | Library       | Image Processing                 |
|                                     | Hdevelop                                    | S/W           | Image Processing                 |
| **Intel / OpenCV.org**<br>(미국)    | OpenCV                                      | Library       | Image Processing                 |
| **미국 국립보건원 (NIH)**<br>(미국) | ImageJ                                      | S/W           | Image Processing                 |
| **NVIDIA**<br>(미국)                | CUDA                                        | SDK           | 병렬 연산 가속                   |
|                                     | CUDNN                                       | Library       | Deep Learning 연산 가속          |
|                                     | TensorRT                                    | SDK           | Deep Learning 추론 최적화 Engine |



### 인터페이스 표준 및 하드웨어/소프트웨어 통신 규격

|  구분   |         용도          | 규격명                                     |   방식   |         Version         |     속도 (Gbps)      | 장점            | 단점                                                         |
| :-----: | :-------------------: | :----------------------------------------- | :------: | :---------------------: | :------------------: | :-------------- | :----------------------------------------------------------- |
| **H/W** | Cam -> PC<br>(Image)  | GigE / GigE Vision                         | Ethernet | GigE<br>5GigE<br>10GigE |     1<br>5<br>10     | 저렴            | CPU 점유율 높음,<br>대용량 초고속 한계,<br>실시간성 (지연시간) 저하 |
|         |                       | CoaxPress (CXP)                            |   동축   |     CXP-6<br>CXP-12     | 6.25 * x<br>12.5 * x | CPU 점유율 낮음 | 비쌈 (Grabber 필수),<br>Cable 유연성 낮음 (기동성 저하)      |
| **S/W** | S/W -> Cam<br>(제어)  | GenICam<br>(Generic Interface for Cameras) |   XML    |                         |                      |                 |                                                              |
|         | Cam -> S/W<br>(Image) | GenTL<br>(Generic Transport Layer)         |   cti    |                         |                      |                 |                                                              |



끝.