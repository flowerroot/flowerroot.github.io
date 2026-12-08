---
layout: single
title: "OpenCV / CUDA 마이그레이션 노트"
categories: Development_Note
tag: 
toc: true
toc_sticky: true
---

OpenCV 3.4.1 / CUDA 10.1 → **OpenCV 4.10 / CUDA 12.2** (cuDNN 9.2.1)
대상: NJ Cell AVS (VS2017 / MFC / x64)

---

## 0. 사전 준비 (프로젝트 설정 전에 먼저)

| 순서 | 항목                  | 내용                                                |
| ---- | --------------------- | --------------------------------------------------- |
| 1    | CUDA 12.2 설치        | `cuda_12.2.0_536.25_windows.exe`                    |
| 2    | cuDNN 9.2.1 설치      | `cudnn_9.2.1_windows.exe`                           |
| 3    | OpenCV 빌드 파일 준비 | `D:\OpenCV410_Cuda122_CNN921` (include / lib / bin) |

- OpenCV를 직접 빌드한다면 CMake의 `CUDA_ARCH_BIN` 은 아래 2-3의 Device Code Generation 값(7.5, 8.6, 8.9)과 맞춘다.
- 배포 대상 PC의 NVIDIA 드라이버가 CUDA 12.2 최소 요구 버전(권장 525 이상)을 만족하는지 확인한다.

---

## 1. 프로젝트 속성 설정

### 1-1. 빌드 종속성

- 빌드 사용자 지정: **CUDA 12.2** (`.targets`, `.props`)
- 이전 CUDA 10.1 항목은 체크 해제

### 1-2. C/C++ → 일반 → 추가 포함 디렉터리

```
D:\OpenCV410_Cuda122_CNN921\include
```

### 1-3. CUDA C/C++ → Device → Code Generation

```
compute_75,sm_75;compute_86,sm_86;compute_89,sm_89
```

| 값                 | CC   | 아키텍처     | 대표 GPU                                                     | 검증          |
| ------------------ | ---- | ------------ | ------------------------------------------------------------ | ------------- |
| `compute_75,sm_75` | 7.5  | Turing       | GTX 1650, GTX 1660 / 1660 Super / 1660 Ti, RTX 2060 / 2070 / 2080 | GTX 1650 확인 |
| `compute_86,sm_86` | 8.6  | Ampere       | RTX 3050 / 3060 / 3070 / 3080 / 3090, **RTX 2050(모바일)**   | RTX 2050 확인 |
| `compute_89,sm_89` | 8.9  | Ada Lovelace | RTX 4060 / 4070 / 4080 / 4090                                | RTX 4070 확인 |

> RTX 2050은 이름은 20 시리즈지만 아키텍처는 Ampere(CC 8.6)다. 이름만 보고 Turing(7.5)으로 착각하기 쉬우므로 주의한다.
> 위 대표 GPU 목록은 일반적으로 알려진 CC 기준으로 정리한 것이며 NVIDIA 공식 CUDA GPU 목록으로 대조한 것은 아니다. 새 GPU를 추가할 때는 공식 목록에서 CC를 확인한다.

### Blackwell(RTX 50 시리즈)을 네이티브로 지원하려면

RTX 5070 같은 Blackwell GPU는 CC 12.0이므로 명시적으로 넣으려면 `compute_120,sm_120`이 필요하다. 그러나 **CUDA 12.2는 120(sm_120)을 지원하지 않으며, CUDA 12.8 이상으로 업그레이드해야 한다.**

```
compute_75,sm_75;compute_86,sm_86;compute_89,sm_89;compute_120,sm_120
```

| 필요 작업                                          | 비고                                                    |
| -------------------------------------------------- | ------------------------------------------------------- |
| CUDA Toolkit 12.8 이상으로 업그레이드              | 12.2의 nvcc는 `sm_120`을 인식하지 못함                  |
| OpenCV 재빌드                                      | CMake `CUDA_ARCH_BIN`에 `12.0` 추가                     |
| cuDNN, NVIDIA 드라이버를 해당 CUDA에 맞는 버전으로 | 현재 cuDNN 9.2.1보다 새 버전이 필요할 가능성            |
| VS2017 호환성 확인                                 | CUDA 12.8의 VS2017 지원 여부 미확인 (가장 큰 위험 요소) |

- 위 내용은 일반적으로 알려진 기준이며 NVIDIA 공식 릴리스 노트로 대조한 것은 아니다. 진행 전에 확인한다.
- **먼저 5070에서 실제 실행을 검증한다.** 빌드가 된다는 것은 컴파일만 통과했다는 뜻이다. CUDA 함수 호출이 정상 동작하는지(예: `no kernel image is available for execution on the device` 오류가 나지 않는지) 확인한다.
- 실행이 정상이면 업그레이드하지 않고 현재 구성을 유지하며, 첫 실행 지연이나 검사 택타임을 4070과 비교한다.
- 실행이 실패하거나 지연·성능이 문제가 되거나, 50 시리즈가 설비에 대량 도입될 때 위 업그레이드를 진행한다.

### 이 설정으로 지원되지 않거나 불확실한 GPU

| 경우                                  | 설명                                                         |
| ------------------------------------- | ------------------------------------------------------------ |
| CC 7.5 미만 (Pascal GTX 10 시리즈 등) | 이 빌드에는 해당 아키텍처용 코드가 없으므로 CUDA 함수가 동작하지 않을 수 있다. 설비 PC GPU가 이에 해당하면 CC를 추가해 다시 빌드해야 한다. |
| 8.9보다 새로운 GPU (RTX 50 시리즈 등) | **RTX 5070(Blackwell)은 빌드만 확인했고 실제 GPU 실행은 미검증이다.** 이 빌드에는 해당 아키텍처용 네이티브 코드가 없으므로, 실행되려면 드라이버가 `compute_89`의 PTX를 JIT 컴파일해야 하는데 동작 여부와 첫 실행 지연, 성능은 확인되지 않았다. |

### 1-4. 링커 → 일반 → 추가 라이브러리 디렉터리

```
D:\OpenCV410_Cuda122_CNN921\lib
```

### 1-5. 링커 → 입력 → 추가 종속성

| 구성    | 라이브러리              |
| ------- | ----------------------- |
| Debug   | `opencv_world4100d.lib` |
| Release | `opencv_world4100.lib`  |

---

## 2. 빌드 오류 해결

### 방침

- **되도록 소스 코드 수정을 최소화하고, 헤더 추가로 해결한다.**
- 헤더 추가로 해결되지 않을 때만 코드를 수정한다. 수정할 때는 의미/단위가 달라지는지 확인하고 이유를 기록한다.
- 헤더로 살린 파일에는 `// LEGACY_C_API` 표시를 남겨, 나중에 `cv::Mat` 정리 대상을 검색할 수 있게 한다.

```cpp
#include <opencv2/core/core_c.h>   // LEGACY_C_API: OpenCV 5 대비 정리 대상
```

### 사용한 헤더

```cpp
#include <opencv2/core/core_c.h>
#include <opencv2/imgproc/imgproc_c.h>
#include <opencv2/core/types_c.h>
```

### 에러별 해결

| 에러 식별자            | 추가한 헤더                   |
| ---------------------- | ----------------------------- |
| `cvarrToMat`           | `opencv2/core/core_c.h`       |
| `_IplImage`            | `opencv2/core/core_c.h`       |
| `cvInitFont`, `CvFont` | `opencv2/imgproc/imgproc_c.h` |
| `CvRect`               | `opencv2/core/types_c.h`      |

### 코드를 수정한 경우 (헤더로 해결하지 않은 것)

| 기존                   | 변경                     | 비고                      |
| ---------------------- | ------------------------ | ------------------------- |
| `CV_RGB2GRAY`          | `cv::COLOR_RGB2GRAY`     | 의미 동일                 |
| `CV_BGRA2GRAY`         | `cv::COLOR_BGRA2GRAY`    | 의미 동일                 |
| `cvGetTickCount()`     | `cv::getTickCount()`     | 의미 동일                 |
| `cvGetTickFrequency()` | `cv::getTickFrequency()` | **단위 다름** (아래 참고) |

> **주의: `cvGetTickFrequency()` 는 마이크로초당 틱 수, `cv::getTickFrequency()` 는 초당 틱 수.** 값이 1,000,000배 차이가 나므로 단순 치환하면 시간 계산이 틀어진다.
>
> ```cpp
> // 기존 (ms 환산 예)
> double dMs = (cvGetTickCount() - t0) / (cvGetTickFrequency() * 1000.0);
> // 변경 후
> double dMs = (cv::getTickCount() - t0) * 1000.0 / cv::getTickFrequency();
> ```
>
> 헤더로 해결되는 경우에는 코드를 바꾸지 않는 편이 안전하다. 어느 헤더로 해결되는지는 빌드로 확인한다.

### 사전 점검 팁

빌드 전에 전체 검색(Ctrl+Shift+F)으로 레거시 C API 사용 파일을 미리 파악한다.

```
IplImage, CvArr, cvarrToMat, CvFont, cvCloneImage, cvCreateImage, cvGetSize, cvReleaseImage
```

---

## 3. DLL 배치

실행 파일(`Bin\x64`) 옆에 복사한다.

| 파일                    | 비고    |
| ----------------------- | ------- |
| `opencv_world4100.dll`  | Release |
| `opencv_world4100d.dll` | Debug   |
| `cudnn64_9.dll`         | cuDNN   |

설비 PC의 환경에 따라 부족할 수 있다.

- CUDA를 설치하지 않은 PC에서는 `cudart64_12.dll`, `cublas64_12.dll`, `cublasLt64_12.dll` 같은 **CUDA 런타임 DLL** 이 필요하다 (CUDA 12.2 SDK의 bin 폴더에서 복사).

- cuDNN 9는 DLL이 분리되어 있어 `cudnn64_9.dll` 하나로는 부족할 수 있다. 필요 여부를 확인해 함께 배치한다.

  ```
  cudnn_ops64_9.dll
  cudnn_cnn64_9.dll
  cudnn_adv64_9.dll
  cudnn_graph64_9.dll
  cudnn_engines_precompiled64_9.dll
  cudnn_engines_runtime_compiled64_9.dll
  cudnn_heuristic64_9.dll
  ```

- 처음 배포 시 "DLL을 찾을 수 없음" 오류가 나면 이 목록부터 확인한다.

---

## 4. 검증 체크리스트

- [ ] Debug / Release 모두 빌드 성공
- [ ] 실행 시 CUDA 함수 호출에서 튕기지 않음
- [ ] 시간 측정 코드(`getTickFrequency` 사용처)의 값이 마이그레이션 전과 비슷함
- [ ] 같은 이미지로 전/후 검사 결과 비교
- [ ] 설비 PC에서 DLL 누락 오류 없이 실행됨

### 검증 이력

- [x] GTX 1650 — 빌드/실행/검사 정상
- [x] RTX 2050 — 빌드/실행/검사 정상
- [x] RTX 4070 — 빌드/실행/검사 정상
- [ ] RTX 5070 — 빌드만 성공, **GPU 실행/검사 미검증** (Blackwell, 이 빌드에는 네이티브 코드 없음)
- GTX 1660 Super는 GTX 1650과 같은 아키텍처(sm_75)이므로 동일하게 동작할 것으로 예상

> Fat binary 방식(여러 아키텍처 병기)이므로 빌드 PC와 실행 PC의 GPU가 달라도 결과물(exe)은 동일하다.

