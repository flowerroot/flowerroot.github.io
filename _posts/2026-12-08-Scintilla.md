---
layout: single
title: "AVS Classify Rule 에디터 (Scintilla + Lexilla) 작업 기록 및 설비 PC 전개 체크리스트"
categories: Development_Note
tag: 
toc: true
toc_sticky: true
---

작성일: 2026-12-08
대상 프로젝트: `D:\_LGD_NJ_Cell_AVS\02_Program\AVS_Source_Classify\AvsApp` (VS2017 / MFC / x64)
캡처 자료: `261208_AVS_Script.pptx` (55장)

---

## 0. 한눈에 보기

| 항목             | 내용                                                         |
| ---------------- | ------------------------------------------------------------ |
| 목적             | Classify Rule(Lua 스크립트) 작성 화면에서 Feature 자동완성 + Lua 문법 강조 |
| 사용 라이브러리  | Scintilla 5.7.0 (에디터 컨트롤), Lexilla 5.6.0 (문법 강조 lexer) |
| 라이선스         | 상용 프로젝트에서 자유 사용 가능한 허용형 라이선스 (License.txt 동봉 보관) |
| 빌드 도구        | Visual Studio 2026 (툴셋 v145). Scintilla 5.7.0이 C++20 필요 → VS2017 빌드 불가 |
| AVS 쪽 빌드 도구 | 기존 그대로 VS2017 (변경 없음)                               |
| 런타임           | 두 DLL 모두 /MT (정적 런타임) → VC++ 재배포 패키지 불필요    |
| 결과물           | `Scintilla.dll`, `Lexilla.dll` (exe 옆에 배치)               |
| 추가 데이터 파일 | `FeatureList.json` (exe 옆), `Classify.json` (레시피 경로, 자동 생성/저장) |

---

## 1. 다운로드 (PPT 1~2, 18~19, 38~39번 슬라이드)

### 1-1. Scintilla

1. https://www.scintilla.org 접속 → 상단 메뉴 **Download**
2. **Source Code** 의 `zip format` 선택 → `scintilla570.zip`
   - 바이너리 DLL 단독 배포는 없음. 소스를 직접 빌드해야 함.
3. 압축 해제 위치: `C:\Users\Administrator\Downloads\scintilla`
   - 빌드할 프로젝트: `scintilla\win32\Scintilla.vcxproj`

### 1-2. Lexilla

1. https://www.scintilla.org/Lexilla.html (Lexilla 소개 페이지) → **Download** (다운로드 안내 페이지 이동)
2. **Source Code** 의 `zip format` 선택 → **`Lexilla.zip`** 다운로드 (Release 5.6.0)
3. 압축 해제 위치: `C:\Users\Administrator\Downloads\SCRIPT\`
   - **Scintilla 폴더와 같은 상위 경로에 풀어야 함** (Lexilla가 `../scintilla/include` 를 참조). 상위 폴더 이름은 무관 (PPT 39번 슬라이드).
   - 결과: `SCRIPT\scintilla`, `SCRIPT\lexilla`
   - 빌드할 프로젝트: `SCRIPT\lexilla\src\Lexilla.vcxproj`

> 확인 필요(미확인): Lexilla 빌드 시 Scintilla 폴더를 같은 상위 경로에서 참조하는지는 PPT 안내대로 진행해 성공한 것으로만 확인함. 폴더 구조를 바꿀 경우 빌드 오류가 나면 이 부분부터 확인.

---

## 2. 빌드 (PPT 3~9, 40~47번 슬라이드)

> **Visual Studio 2026 필요** (회사 라이선스 사용). VS2017은 C++20 미지원으로 Scintilla 5.7.0 빌드 불가.

### 2-1. Scintilla 빌드

1. VS2026 실행 → **프로젝트 또는 솔루션 열기** → `scintilla\win32\Scintilla.vcxproj`
2. 프로젝트 업그레이드(설정 도우미) 창이 뜨면 **v143 → v145** 로 플랫폼 도구 집합 변경
   - VS2026에 v143이 없어서 v145로 변경한 것임.
3. 구성: **Release / x64**
4. 프로젝트 속성 → C/C++ → 코드 생성 → **런타임 라이브러리 = 다중 스레드 (/MT)**
   - 주의: "다중 스레드 **DLL** (/MD)" 가 아님. 처음 /MD로 빌드해서 VCRUNTIME140 등에 의존하게 되어 /MT로 재빌드함.
5. **빌드 → 정리(Clean) → 다시 빌드(Rebuild)**
6. 결과: `scintilla\win32\x64\Release\Scintilla.dll` (약 1,059 KB)

### 2-2. Lexilla 빌드

1. VS2026 → `lexilla\src\Lexilla.vcxproj` 열기
2. 설정 도우미 → v145 변경
3. Release / x64, 런타임 라이브러리 **/MT**
4. Clean + Rebuild
5. 결과: `lexilla\src\x64\Release\Lexilla.dll` (약 1,283 KB)

### 2-3. 빌드 결과 검증 (개발자 명령 프롬프트)

```
dumpbin /dependents Scintilla.dll
dumpbin /dependents Lexilla.dll
dumpbin /exports   Lexilla.dll
```

- `/dependents`: **KERNEL32, USER32, GDI32 등 Windows 시스템 DLL만** 나와야 함. `VCRUNTIME140.dll`, `MSVCP140.dll`, `api-ms-win-crt-*` 가 보이면 /MD로 빌드된 것 → /MT로 재빌드.
- `/exports`: Lexilla에 **`CreateLexer`** 가 있어야 함.
- 두 DLL 모두 위 조건 확인 완료.

---

## 3. 파일 배치 (PPT 10~16, 28~37, 48~49번 슬라이드)

### 3-1. thirdparty 폴더 구성

`D:\_LGD_NJ_Cell_AVS\02_Program\AVS_Source_Classify\thirdparty\` 아래:

```
thirdparty\
 ├─ Scintilla\
 │   ├─ include\        ← scintilla\include 폴더 내용 복사 (Scintilla.h 등)
 │   ├─ bin\
 │   │   └─ Scintilla.dll
 │   ├─ License.txt
 │   └─ README.txt
 └─ Lexilla\
     ├─ include\
     │   └─ SciLexer.h  ← lexilla\include 에서 복사
     ├─ bin\
     │   └─ Lexilla.dll
     ├─ License.txt
     └─ README.txt
```

- 소스 전체가 아니라 **include, DLL, 라이선스, README만** 보관.
- 라이선스 텍스트는 배포물에 반드시 같이 보관할 것.

### 3-2. 실행 파일 옆 배치

`D:\_LGD_NJ_Cell_AVS\02_Program\AVS_Source_Classify\Bin\x64\` (AvsApp.exe 위치)

| 파일               | 방법              |
| ------------------ | ----------------- |
| `Scintilla.dll`    | 수동 복사         |
| `Lexilla.dll`      | 수동 복사         |
| `FeatureList.json` | 수동 복사 (UTF-8) |

- 빌드 후 이벤트(Post-Build)는 **사용하지 않음**. 프로젝트 관례에 맞춰 수동 복사.
- 정적 링크가 아니라 **런타임에 `LoadLibrary`** 로 로드하므로 `.lib` 는 필요 없고, 링커 설정은 건드리지 않음.

---

## 4. AVS 프로젝트 속성 변경 (PPT 17~27번 슬라이드)

변경한 곳은 **한 군데**.

**AvsApp 속성 → 구성: Release / 플랫폼: x64 → C/C++ → 일반 → 추가 포함 디렉터리**
기존 목록 끝에 두 줄 추가 (세미콜론 구분, 상대 경로):

```
./thirdparty/Scintilla/include
./thirdparty/Lexilla/include
```

- 목적: `#include "Scintilla.h"`, `#include "SciLexer.h"` 인식.
- 건드리지 않은 것: 링커 입력(추가 종속성), 라이브러리 디렉터리, 빌드 이벤트, 런타임 라이브러리, C++ 표준.
- **Debug 구성도 동일하게 추가했는지 확인 필요** (PPT에는 Release 구성만 캡처됨). Debug를 빌드하는 경우 같은 두 줄을 추가해야 함.

---

## 5. 소스 코드 수정 내역

### 5-1. 대화상자 `EditParamPDforAVS` (Classify Rule 편집 화면)

기존 Rule 입력 컨트롤은 리소스 에디트 `IDC_EDIT_DESCRIPTION` (`m_EditInput`). 이 컨트롤은 **숨기고** 같은 위치에 Scintilla 컨트롤을 코드로 생성해서 대체함. 리소스(.rc) 수정은 없음.

#### (a) 헤더 `EditParamPDforAVS.h`

추가:

```cpp
#include "Scintilla.h"

protected:
    CWnd        m_wndSci;                 // Scintilla 컨트롤
    std::string m_strFeatureListUtf8;     // 자동완성/강조용 Feature 목록 (공백 구분, UTF-8)

    void CreateScintilla();
    void ApplyLuaLexer();
    void ShowFeatureAutoComplete();
    virtual BOOL OnNotify(WPARAM wParam, LPARAM lParam, LRESULT* pResult) override;

    void    SetRuleText(const CString& strText);
    CString GetRuleText();
```

#### (b) 소스 `EditParamPDforAVS.cpp`

**상단**

```cpp
#include "SciLexer.h"
#ifndef IDC_SCI_RULE
#define IDC_SCI_RULE 9999
#endif
```

- `IDC_SCI_RULE` 는 리소스 ID와 겹치지 않는 임의 값. 겹치면 변경.

**신규 함수 6개**

| 함수                        | 역할                                                         |
| --------------------------- | ------------------------------------------------------------ |
| `CreateScintilla()`         | `Scintilla.dll` 로드(`LoadLibrary`, 최초 1회 static), 기존 에디트 위치/크기를 가져와 숨기고 같은 자리에 Scintilla 자식 윈도우 생성, UTF-8 코드페이지 설정, Feature 목록 문자열(`m_strFeatureListUtf8`) 구성, `ApplyLuaLexer()` 호출 |
| `ApplyLuaLexer()`           | `Lexilla.dll` 로드, `CreateLexer("lua")` 로 lexer 생성 후 `SCI_SETILEXER` 적용. 폰트(Consolas 10), Lua 키워드(set 0), Feature 이름(set 4), 스타일 색상 설정 |
| `ShowFeatureAutoComplete()` | 글자 입력 시 현재 단어 시작 위치를 구해 `SCI_AUTOCSHOW` 로 Feature 후보 팝업 표시 (대소문자 무시, 정렬) |
| `OnNotify()` (override)     | Scintilla 알림 처리: `SCN_CHARADDED` → 자동완성 호출, `SCN_MODIFIED`(삽입/삭제) → Write 버튼 활성/비활성 갱신 |
| `SetRuleText()`             | 문자열을 UTF-8로 변환해 `SCI_SETTEXT` (Scintilla가 없으면 기존 `m_EditInput` 으로 폴백) |
| `GetRuleText()`             | `SCI_GETLENGTH`/`SCI_GETTEXT` 로 읽어 CString 변환 (폴백 동일) |

**줄 번호 표시 (CreateScintilla() 안에 추가, 새 함수 아님)**

`CreateScintilla()`의 `ApplyLuaLexer();` 호출 **바로 뒤**에 추가:

```cpp
// 줄 번호 표시 (0번 여백)
m_wndSci.SendMessage(SCI_SETMARGINTYPEN, 0, SC_MARGIN_NUMBER);
const LRESULT nMarginWidth = m_wndSci.SendMessage(SCI_TEXTWIDTH, STYLE_LINENUMBER, reinterpret_cast<LPARAM>("_99"));
m_wndSci.SendMessage(SCI_SETMARGINWIDTHN, 0, static_cast<LPARAM>(nMarginWidth));
m_wndSci.SendMessage(SCI_STYLESETFORE, STYLE_LINENUMBER, RGB(128, 128, 128));
m_wndSci.SendMessage(SCI_STYLESETBACK, STYLE_LINENUMBER, RGB(240, 240, 240));
```

- 폭은 문자열 `"_99"` 의 픽셀 폭으로 계산 (폰트가 바뀌어도 자동으로 맞음). 99줄까지 표시되고, 100줄 이상이면 번호가 잘려 보일 수 있음. 필요하면 `"_999"` 로 변경 (폭이 넓어짐).
- **위치가 중요**: `ApplyLuaLexer()` 안의 `SCI_STYLECLEARALL` 이 모든 스타일을 초기화하므로, 줄 번호 스타일(`STYLE_LINENUMBER`)은 그 호출 **이후**에 설정해야 함. Lexilla 로드에 실패해 `ApplyLuaLexer()` 가 일찍 끝나도 줄 번호는 표시됨.
- 이 기능을 넣기 전에 찍은 최종 확인 캡처(PPT 55번)에는 줄 번호가 보이지 않음.

**`OnInitDialog()`**: `InitPropList()` 호출 **이전**에 `CreateScintilla();` 추가.

**기존 코드 치환 (이 파일 안에서만)**

- `m_EditInput.SetWindowText(...)` → `SetRuleText(...)`
- `m_EditInput.GetWindowText(...)` → `GetRuleText()`
- 단, `SetRuleText`/`GetRuleText` 내부의 폴백 줄은 `m_EditInput` 그대로 유지 (치환하면 무한 재귀).
- 다른 파일(DlgInput, EditParamComSet, EditParamHighLD, FormRunStop 등)의 `m_EditInput` 은 **수정하지 않음**.
- 이 치환을 놓치면 "기존에 작성된 Rule이 안 보이는" 증상이 생김 (실제로 겪은 문제).

**`PreTranslateMessage()` 수정** — Enter/Tab 이 대화상자 포커스 이동으로 먹히는 문제 해결

```cpp
if (pMsg->wParam == VK_RETURN) {
    CWnd* pFocus = GetFocus();
    if (pFocus != nullptr && pFocus->GetSafeHwnd() == m_wndSci.GetSafeHwnd()) { return FALSE; }
    // ... 기존 처리
}
if (pMsg->wParam == VK_TAB) {
    CWnd* pFocusTab = GetFocus();
    if (pFocusTab != nullptr && pFocusTab->GetSafeHwnd() == m_wndSci.GetSafeHwnd()) { return FALSE; }
    // ... 기존 처리
}
```

- 포커스가 Scintilla일 때는 FALSE를 리턴해 Scintilla가 키를 직접 처리하게 함.

### 5-2. Feature 목록 (VisionSystem)

| 위치               | 추가 내용                                                    |
| ------------------ | ------------------------------------------------------------ |
| `VisionSystem.h`   | `std::vector<CString> m_vecFullFeatureList;` (protected), `const std::vector<CString>& GetVecFullFeatureList() const;`, `void LoadFullFeatureList();` |
| `VisionSystem.cpp` | `LoadFullFeatureList()` : exe 폴더의 `FeatureList.json` (UTF-8 문자열 배열) 로드. 파일이 없으면 메시지 박스 |
| `DspApp.cpp`       | `CDspAppApp::InitInstance()` 에서 `CVisionSystem::Instance()->LoadFullFeatureList();` 호출 |

- 이 Feature 목록은 ① 자동완성 후보, ② Lua 강조(Feature 색상), ③ Check 버튼의 변수명 검증(`ValidateLuaScriptVariables`)에 같이 사용됨.
- `InitInstance` 내 호출 위치: 대화상자가 열리기 전이면 어디든 무관 (VisionSystem 인스턴스가 생성된 이후). 현재 적용한 정확한 줄 위치는 이 기록에서 확인되지 않았으므로 코드에서 직접 확인 바람.

### 5-3. Classify 저장 구조 (이전 작업 연계)

| 위치          | 내용                                                         |
| ------------- | ------------------------------------------------------------ |
| `ModelInfo.h` | `JsonUtil` 헬퍼, `Classify` 구조체(모든 문자열 필드 CString, `ToJson/FromJson`), 범용 `SaveVectorJson/LoadVectorJson`, `SaveStringListJson/LoadStringListJson` |
| `CModelInfo`  | `SaveClassify()/LoadClassify()`, `Save(Section::Classify, 0)`, 검사 정보에 `m_vecClassify` 보유 |
| 파일          | 레시피 경로의 `Classify.json`                                |

- Rule 텍스트의 JSON 키는 `Description`.

---

## 6. 동작 확인 결과 (PPT 55번 슬라이드 포함)

- [x] 대화상자에 Scintilla 에디터 표시
- [x] 기존에 저장된 Rule 표시
- [x] Enter 개행, Tab 입력
- [x] `defa` 입력 시 Feature 자동완성 팝업 (DefectJudge, DefectPolarity, DefectType 등)
- [x] Lua 키워드/숫자/문자열/주석 색상, Feature 이름 강조
- [x] 왼쪽 여백에 줄 번호 표시 (99줄까지)
- [x] Write 버튼 활성화/저장, Check 버튼 동작

---

## 7. 알려진 제약 / 미확인 사항 (솔직히 표시)

1. **하이픈이 들어간 Feature 이름**(예: `Area-1`)은 Lua 식별자가 아니라서 강조되지 않고, Lua 코드에서 그대로 변수로도 쓸 수 없음. `features["Area-1"]` 같은 테이블 방식으로 전달할지는 **미결정**.
2. Lua는 **대소문자 구분**. 자동완성은 대소문자 무시지만 실제 입력값은 Feature 이름과 정확히 일치해야 함.
3. Feature 목록은 **대화상자를 열 때 1회** 반영됨. 프로그램 실행 중 `FeatureList.json` 을 바꿔도 반영되지 않으며 재시작 필요.
4. Feature 강조는 Lexilla Lua lexer의 키워드 set 4(`SCE_LUA_WORD5`)에 매핑. 현재 환경에서 정상 동작 확인했지만, Lexilla 버전을 올릴 경우 매핑이 바뀌지 않았는지 재확인 필요.
5. `FeatureList.json` 위치는 현재 exe 폴더. 레시피별/공용 경로로 옮길지는 미결정.
6. Debug 구성의 추가 포함 디렉터리 반영 여부 확인 필요 (4장).
7. 줄 번호 폭은 `"_99"` 기준이라 100줄 이상이면 번호가 잘려 보임. 필요 시 `"_999"` 로 변경.

---

## 8. 설비 PC 전개 체크리스트

### 8-1. 사전 확인

- [ ] 설비 PC OS 확인 (검사 PC는 Windows 10 확인됨). 두 DLL은 Windows 시스템 DLL에만 의존하므로 VC++ 재배포 패키지는 **불필요**
- [ ] 설비 PC에 설치된 AvsApp.exe 폴더 위치 확인 (`Bin\x64` 상당)
- [ ] 고객사에 **신규 DLL 2개 추가(Scintilla, Lexilla)** 및 허용형 오픈소스 라이선스 사용 사실 사전 공유/승인 필요 여부 확인

### 8-2. 배포물 준비 (개발 PC)

- [ ] Release x64 로 빌드한 최신 `AvsApp.exe` (Scintilla/Lexilla 헤더 포함 상태로 재빌드)
- [ ] `Scintilla.dll` (thirdparty\Scintilla\bin)
- [ ] `Lexilla.dll` (thirdparty\Lexilla\bin)
- [ ] `FeatureList.json` (UTF-8, 최신 Feature 전체 목록)
- [ ] `Scintilla License.txt`, `Lexilla License.txt` (배포 패키지/문서에 포함)

### 8-3. 설비 PC 설치

- [ ] 기존 AvsApp.exe, 설정 **백업** (exe 및 레시피 폴더)
- [ ] 새 `AvsApp.exe` 교체
- [ ] `Scintilla.dll`, `Lexilla.dll` 를 **exe와 같은 폴더**에 복사 (DLL 탐색 순서상 exe 폴더가 최우선, PATH 설정 불필요)
- [ ] `FeatureList.json` 을 exe 폴더에 복사
- [ ] 두 DLL의 비트(x64) 일치 확인 (exe가 x64이므로 x64 DLL)

### 8-4. 동작 검증

- [ ] 프로그램 실행 시 오류 메시지 없음 ("Scintilla.dll 로드 실패", "FeatureList.json 없음" 메시지가 없어야 함)
- [ ] Set Classify 화면에서 Rule 입력창이 정상 표시되는지 확인
- [ ] 기존 레시피의 Rule 텍스트가 그대로 표시되는지 확인
- [ ] Enter 개행 / Tab 동작
- [ ] Feature 이름 앞 글자 입력 시 자동완성 팝업 표시
- [ ] 왼쪽 여백에 줄 번호 표시 (줄 번호가 없으면 `CreateScintilla()` 의 줄 번호 코드 누락 빌드)
- [ ] Lua 키워드 색상 강조 표시 (표시되지 않으면 `Lexilla.dll` 누락/로드 실패 의심: 에디터는 뜨지만 색상이 없음)
- [ ] Write → 저장 후 레시피 폴더의 `Classify.json` 갱신 확인
- [ ] 프로그램 재시작 후 Rule 다시 로드 확인
- [ ] Check 버튼으로 존재하지 않는 변수명 입력 시 오류 안내 확인
- [ ] 장시간 연속 검사 중 화면 열기/닫기 반복 시 메모리/핸들 이상 없는지 확인 (필요 시)

### 8-5. 증상별 점검

| 증상                                             | 점검                                                         |
| ------------------------------------------------ | ------------------------------------------------------------ |
| Rule 입력창이 기존 에디트처럼 보이거나 비어 있음 | `Scintilla.dll` 누락/위치 오류 (exe 폴더 확인)               |
| 입력은 되는데 색상 강조 없음                     | `Lexilla.dll` 누락, 또는 x86/x64 불일치                      |
| 자동완성 없음                                    | `FeatureList.json` 누락/형식 오류 (UTF-8 문자열 배열인지)    |
| 한글 깨짐                                        | `FeatureList.json` 이 UTF-8 인지 확인 (ANSI/UTF-16 저장 금지) |
| 기존 Rule이 안 보임                              | 해당 빌드가 `SetRuleText/GetRuleText` 치환 이후의 버전인지 확인 |
| DLL 로드 실패                                    | `dumpbin /dependents` 로 VCRUNTIME 의존성 재확인 (/MT 빌드여야 함) |

### 8-6. 롤백

- [ ] 문제 발생 시 백업한 기존 `AvsApp.exe` 로 복원. 추가한 DLL/JSON 은 남아 있어도 기존 exe에는 영향 없음.
- [ ] `Classify.json` 이 기존 exe와 호환되는지 확인 후 레시피 복원 (신규 포맷이므로 기존 exe가 읽지 못할 수 있음 → 백업 레시피 사용)

---

## 9. 재현 시 요약 순서 (다른 PC/프로젝트에 같은 작업을 할 때)

1. VS2026 준비 → scintilla570.zip, Lexilla zip 다운로드 후 같은 상위 폴더에 압축 해제
2. 각 vcxproj 열기 → v145 변경 → Release x64 → /MT → Clean + Rebuild
3. `dumpbin /dependents`, `/exports` 로 검증
4. `thirdparty\Scintilla`, `thirdparty\Lexilla` 에 include / bin / License / README 배치
5. 프로젝트 속성 → 추가 포함 디렉터리 2줄 추가 (Release, Debug 모두)
6. 대화상자 소스 수정 (5-1), VisionSystem Feature 목록 추가 (5-2)
7. exe 옆에 `Scintilla.dll`, `Lexilla.dll`, `FeatureList.json` 복사
8. 8-4 검증 항목 수행

