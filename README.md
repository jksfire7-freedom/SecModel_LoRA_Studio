[README.md](https://github.com/user-attachments/files/36483968/README.md)
# Security Model Download & LoRA Studio

<img src="sec_model_lora.png" width="96" align="right" alt="program icon">

공개 **사이버보안 AI 모델**을 내려받고, 사내 보안 로그·정책 데이터나 **MITRE·CISA 공식 보안 데이터**로
**LoRA 추가 학습(파인 튜닝)** 을 하는 Windows 데스크톱 프로그램입니다.
GPU 없이 **CPU(+AVX2/MKL)만으로** 동작하도록 설계했으며, 하나의 실행 폴더(exe)로 배포할 수 있습니다.

- 버전: **6.1.0**
- 게시자: **K.S Ju**
- 대상 환경: Windows 10/11 64-bit, RAM 16GB 이상 (8B LLM 학습은 32GB 권장), 디스크 여유 20GB 이상
- 빌드 환경: 프로젝트 전용 **Python 3.12.7** 가상환경 (시스템에 설치된 다른 Python 버전과 독립)

---

## 목차

1. [주요 기능](#1-주요-기능)
2. [폴더 구성](#2-폴더-구성)
3. [빌드 방법](#3-빌드-방법)
4. [사용 방법](#4-사용-방법)
5. [학습 데이터 형식 (JSONL)](#5-학습-데이터-형식-jsonl)
6. [공식 보안 데이터셋](#6-공식-보안-데이터셋)
7. [결과물과 저장 위치](#7-결과물과-저장-위치)
8. [문제 해결](#8-문제-해결)
9. [보안·안전 설계](#9-보안안전-설계)
10. [라이선스와 출처 표기](#10-라이선스와-출처-표기)
11. [변경 이력](#11-변경-이력)

---

## 1. 주요 기능

| 영역 | 내용 |
|---|---|
| 하드웨어 분석 | CPU·RAM·GPU·NPU 를 감지하고, 모델별 LoRA 추천값을 PC 사양에 맞춰 자동 조정 |
| 모델 카탈로그 | 보안 특화 LLM(Foundation-Sec), 보안 인코더(SecureBERT 2.0), NIDS 신경망 구조 |
| 모델 업데이트 | Hugging Face 공식 조직(fdtn-ai, cisco-ai)에서 **버전업·신규 모델 자동 발견**, `[NEW]` `[최신]` `[이전 버전]` `[새 리비전]` 표시 |
| 다운로드 | 별도 프로세스에서 이어받기·재시도·즉시 취소, 속도/남은 시간 표시, 불필요한 중복 가중치 자동 제외 |
| 다운로드 전용 모델 | GGUF 양자화본·NER 모델 등 학습 불가 모델도 목록에 표시하고 다운로드 지원 (`[다운로드 전용]`) |
| LoRA 학습 | 모델 유형별 올바른 학습 목표 (아래 표), 동적 패딩·스케줄러·그래디언트 클리핑·중지 버튼 |
| 공식 보안 데이터 | MITRE ATT&CK · CWE · CAPEC, CISA KEV 원본을 받아 학습용 JSONL 로 자동 변환·갱신 |
| JSON Table | JSONL 학습 데이터를 표 형태로 만들고 편집·검증하는 내장 편집기 |
| 모델 테스트 | 다운로드·추가 학습한 모델로 10종 네트워크 보안 위협(합성 로그)을 감지하고 방어 처리를 시뮬레이션, 탐지율·F1 보고서 생성 |
| 보안 프로그램 생성 | 테스트한 모델의 분류(LLM·경량·IDS)를 자동 판단하고, 고른 보안 기능으로 독립 실행형 Python 프로그램(모델 포함)을 생성·실행 시험 |
| 화면 분리 | 모든 GUI 컨트롤을 Qt Designer `.ui` 파일(`ui\`)로 분리 - 코드 수정 없이 화면 편집 가능 |

### 모델 유형별 학습 방식

| 모델 유형 | 예시 | 학습 방식 |
|---|---|---|
| 생성형 LLM (`causal_lm`) | Foundation-Sec-8B / -Instruct / -1.1-Instruct / -Reasoning | 지시문→응답 생성, **응답 토큰만 손실 계산**, Instruct 계열은 채팅 템플릿 자동 적용 |
| Masked LM (`masked_lm`) | SecureBERT2.0-base | 15% 마스킹 MLM 도메인 적응 |
| Bi-Encoder (`biencoder`) | SecureBERT2.0-biencoder | 질의↔응답 대조학습 (in-batch negatives) |
| 분류/재순위화 (`sequence_classification`) | SecureBERT2.0-cross_encoder, code-vuln-detection | 정답 쌍 vs 셔플 오답 쌍 분류 |
| 학습 불가 | GGUF 양자화본, NER(토큰 분류), NIDS 구조 | 다운로드(또는 로컬 생성)만 지원, 학습 버튼 비활성화 |

---

## 2. 폴더 구성

### 2.1 저장소(Git)에 포함되는 파일

```
PyTorch_Security_Model\
├─ sec_model_lora_gui.py           프로그램 소스 (동작 로직)
├─ ui\                             화면 정의 (Qt Designer .ui, 실행 시 로드)
│   ├─ main_window.ui              메인 창: 하드웨어 영역(상단) · 탭 · 진행 상태/로그(하단)
│   ├─ tab_model_select.ui         [보안 모델 선택] 탭
│   ├─ tab_finetune.ui             [파인 튜닝 설정] 탭
│   ├─ tab_training.ui             [추가 학습] 탭
│   ├─ tab_model_test.ui           [모델 테스트] 탭
│   ├─ tab_program_gen.ui          [보안 프로그램 생성] 탭
│   ├─ json_table_editor.ui        JSON Table 편집기
│   ├─ update_dialog.ui            프로그램 업데이트 다운로드 창
│   └─ icons\                      체크 표시·위/아래 화살표 아이콘 (스타일시트에서 사용)
├─ codegen\                        보안 프로그램 코드 생성 템플릿 (데이터로만 읽음)
├─ build_sec_lora.bat / .ps1       프로그램 빌드 (Python 3.12.7 격리 가상환경 → exe)
├─ build_installer.bat / .ps1      설치 파일 빌드 (Inno Setup → Setup.exe)
├─ SecModel_LoRA_Studio.iss        Inno Setup 설치 스크립트 (UTF-8 BOM)
├─ sec_model_lora.ico / .png       프로그램 아이콘 / README 용 미리보기
├─ version_info.txt                exe·설치 파일의 파일 속성(회사·설명·버전 등) - 버전마다 갱신
├─ requirements_sec_lora.lock.txt  검증된 패키지 버전 고정 목록 (첫 빌드 성공 후 생성 → 커밋 권장)
├─ README.md                       이 문서
└─ .gitignore                      저장소 제외 규칙
```

### 2.2 빌드하면 생기는 항목 (저장소 제외, `.gitignore` 대상)

| 항목 | 생성 주체 | 설명 |
|---|---|---|
| `.python_runtime\` | build_sec_lora | 가상환경의 기반 Python 3.12.7 (지우면 다음 빌드에서 가상환경까지 재생성) |
| `.venv_sec_lora\` | build_sec_lora | 빌드용 가상환경 |
| `dist\SecModel_LoRA_Studio\` | build_sec_lora | 배포용 실행 폴더 (약 650MB) |
| `build_sec_lora.log` | build_sec_lora | 마지막 빌드 로그 |
| `redist\vc_redist.x64.exe` | build_installer | Microsoft VC++ 런타임 (서명 검증 후 보관) |
| `installer\` | build_installer | `SecModel_LoRA_Studio_Setup_<버전>.exe` 와 `.sha256` |
| `build_installer.log` | build_installer | 마지막 설치 파일 빌드 로그 |

`build\`, `.cache\`, 다운로드 임시 파일은 빌드가 성공하면 자동으로 삭제됩니다.

### 2.3 저장소 사용 시 참고

- 저장소를 새로 받은 PC 에서는 `build_sec_lora.bat` → `build_installer.bat` 순서로 실행하면 됩니다. Python·패키지·VC++ 런타임은 스크립트가 자동으로 준비합니다.
- `requirements_sec_lora.lock.txt` 는 **커밋**하세요. 다른 PC 에서도 같은 패키지 버전으로 빌드됩니다 (`.gitignore` 에서 예외 처리됨).
- 모델(`*_hf`, `*.safetensors`, `*.gguf`), 학습 결과(`*_lora_*`), 사내 학습 데이터(`*.jsonl`) 는 용량·기밀 문제로 제외됩니다.
  예제 JSONL 을 올리려면 `.gitignore` 의 `# !samples/example.jsonl` 처럼 예외 줄을 추가하세요.
- `.iss` 파일은 UTF-8(BOM) 입니다. Git 설정이나 편집기가 인코딩을 바꾸지 않도록 주의하세요 (한글 메시지 깨짐 방지).

---

## 3. 빌드 방법

전체 순서는 다음과 같습니다.

```
build_sec_lora.bat   →   dist\SecModel_LoRA_Studio\SecModel_LoRA_Studio.exe   (프로그램)
build_installer.bat  →   installer\SecModel_LoRA_Studio_Setup_6.1.0.exe       (설치 파일, 선택)
```

### 3.1 프로그램 빌드 (`build_sec_lora.bat`)

`build_sec_lora.bat` 을 더블클릭합니다. 처음에는 약 10~15분, 이후에는 약 5분 걸립니다.
시스템에 설치된 다른 Python(예: 3.15)은 **사용하지도, 변경하지도 않습니다.**

| 단계 | 내용 |
|---|---|
| 1/9 Python 확보 | 정확히 3.12.7 64-bit 만 사용. 프로젝트 내부 → 설치된 3.12.7 → 공식 NuGet 패키지(CPython 배포) 순서로 찾고, 내려받은 경우 Python Software Foundation 서명과 SHA-256 을 확인 |
| 2/9 환경 격리 | 이 빌드 창에서만 PATH·PYTHON*·PIP_* 정리 (시스템 설정·레지스트리 변경 없음) |
| 3/9 가상환경 | `.venv_sec_lora` 가 다른 버전·다른 기반 Python 으로 만들어졌으면 자동 재생성 |
| 4/9 패키지 설치 | 버전 고정 목록이 있으면 그 버전 그대로, 없으면 최신 호환 버전 |
| 5/9 소스 자가 테스트 | 가상환경에서 `--selftest` 실행 |
| 6/9 PyInstaller | 폴더형(onedir) 빌드, 아이콘 적용, `version_info.txt` 의 파일 속성 적용 (아래 "파일 속성" 참고) |
| 7/9 exe 자가 테스트 | 완성된 exe 를 실행해 모듈 누락 여부 확인 (배포 전 검출) |
| 8/9 버전 고정 | 성공한 패키지 조합을 `requirements_sec_lora.lock.txt` 에 기록 |
| 9/9 정리 | `build\`, `.cache\`, 다운로드 임시 파일 삭제 |

#### 파일 속성 (`version_info.txt`)

exe 와 설치 파일(Setup.exe)의 **속성 > 자세히** 탭에 표시되는 값입니다. 버전이 올라갈 때마다 새로 작성됩니다.

| 속성 | 값 |
|---|---|
| CompanyName (회사) | K.S Ju |
| FileDescription (파일 설명) | Security Model LoRA Studio |
| FileVersion (파일 버전) | 6.1.0.0 (= 프로그램 버전) |
| InternalName (내부 이름) | SecModel_LoRA_Studio |
| LegalCopyright (저작권) | K.S Ju |
| OriginalFilename (원래 파일 이름) | SecModel_LoRA_Studio |
| ProductName (제품 이름) | SecModel-LoRA-Studio |
| ProductVersion (제품 버전) | 6.1.0.0 (= 프로그램 버전) |

- **FileVersion / ProductVersion** 은 `sec_model_lora_gui.py` 의 `APP_VERSION` 을 4자리로 바꾼 값입니다. 빌드할 때 `version_info.txt` 의 버전이 다르면 **자동으로 맞춰 다시 작성**합니다(다른 값은 그대로 유지).
- 회사·설명 등을 바꾸려면 `version_info.txt` 의 `StringStruct('이름', '값')` 만 고치고 다시 빌드하세요.
- 빌드 후 exe 의 실제 속성을 읽어 로그에 표시하고, 버전이 다르면 경고합니다.
- 설치 파일은 `build_installer.bat` 이 같은 값을 Inno Setup 에 전달합니다. Inno Setup 은 내부 이름(InternalName)을 지정하는 기능이 없어, 설치 파일에는 이 항목만 Inno Setup 기본값이 들어갑니다.

> 빌드 중에는 콘솔 창을 **클릭하지 마세요**. Windows 콘솔의 선택 모드(QuickEdit)가 켜지면 빌드가 멈춥니다. 멈췄다면 `Esc` 를 누르면 계속됩니다.

### 3.2 `build_sec_lora.bat` 실행 옵션

옵션은 띄어쓰기로 여러 개를 함께 쓸 수 있습니다. 예: `build_sec_lora.bat clean onefile`
옵션 없이 실행하는 **기본 빌드가 가장 안정적**입니다.

#### 패키지 버전

| 옵션 | 동작 | 이럴 때 사용 |
|---|---|---|
| (없음) | 버전 고정 목록이 있으면 **그 버전 그대로** 설치, 빌드 성공 시 목록 유지 | 평소 빌드 (권장) |
| `update` | 고정 목록을 무시하고 최신 호환 버전으로 빌드, 자가 테스트까지 통과하면 목록을 새 버전으로 갱신 | 라이브러리를 올리고 싶을 때 |
| `nolock` | 버전을 고정하지 않음 (목록을 쓰지도, 남기지도 않음) | 일회성 실험 빌드 |
| `keeplock` | (이전 버전 호환용, 현재는 기본 동작과 같음) | - |

`update` 로 빌드했는데 실패하면 고정 목록은 바뀌지 않으므로, 다시 기본 빌드를 하면 이전의 검증된 조합으로 돌아갑니다.

#### 가상환경·Python

| 옵션 | 동작 | 이럴 때 사용 |
|---|---|---|
| `clean` | 가상환경(`.venv_sec_lora`)을 지우고 새로 만듦 | 원인 불명 오류, 패키지 꼬임 |
| `cleanall` | 가상환경 + 프로젝트 내부 Python 까지 다시 받음 | Python 런타임 손상 의심 |
| `portable` | 프로젝트 내부 Python(NuGet 공식 패키지)만 사용 | PC 에 설치된 Python 을 절대 쓰지 않으려 할 때 |
| `system` | PC 에 이미 설치된 Python 3.12.7 만 사용 | 오프라인 환경에 3.12.7 이 설치된 경우 |
| `installer` | python.org 공식 설치 파일로 3.12.7 을 `.python_runtime` 안에 사용자 단위 설치 (PATH·런처·파일 연결 변경 없음, "앱 및 기능"에는 등록됨) | NuGet 접근이 막힌 경우 |

#### 빌드 형태·검증

| 옵션 | 동작 | 이럴 때 사용 |
|---|---|---|
| `onefile` | exe 하나로 빌드 (`dist\SecModel_LoRA_Studio.exe`). 실행할 때마다 약 1GB 를 임시 폴더에 풀어 **시작이 느림** | 파일 하나로 전달해야 할 때 |
| `notest` | 완성된 exe 자가 테스트 생략 | 권장하지 않음 (모듈 누락을 배포 후에야 발견) |

> 설치 파일(Setup.exe)을 만들 때는 **기본(onedir) 빌드**를 사용하세요. `build_installer` 는 `dist\SecModel_LoRA_Studio\` 폴더를 사용합니다.

#### 정리

| 옵션 | 동작 | 이럴 때 사용 |
|---|---|---|
| (없음) | 성공 시 `build\`, `.cache\`, 다운로드 임시 파일 삭제 | 평소 |
| `nocleanup` | 중간 산출물을 모두 남김 (`build\` 안의 PyInstaller 경고 리포트 포함) | 빌드 문제 분석 |
| `purgeruntime` | `.python_runtime` 까지 삭제 (다음 빌드에서 Python 재다운로드·가상환경 재생성) | 디스크 공간 확보 |

#### PowerShell 직접 실행 (고급 옵션)

```powershell
# 사내 프록시를 거쳐 다운로드
powershell -ExecutionPolicy Bypass -File build_sec_lora.ps1 -Proxy http://proxy.company.com:8080

# 오프라인: 미리 받아 둔 Python 패키지 사용 (.nupkg 또는 python-3.12.7-amd64.exe)
powershell -ExecutionPolicy Bypass -File build_sec_lora.ps1 -PythonPackage D:\offline\python.3.12.7.nupkg
powershell -ExecutionPolicy Bypass -File build_sec_lora.ps1 -PythonSource Installer -PythonPackage D:\offline\python-3.12.7-amd64.exe

# 특정 python.exe 지정 (정확히 3.12.7 64-bit 여야 함)
powershell -ExecutionPolicy Bypass -File build_sec_lora.ps1 -PythonExe "D:\Python3127\python.exe"

# 다운로드 파일의 SHA-256 을 지정해 검증
powershell -ExecutionPolicy Bypass -File build_sec_lora.ps1 -ExpectedSha256 <해시값>
```

| 매개변수 | 설명 |
|---|---|
| `-PythonVersion` | 사용할 정확한 버전 (기본 `3.12.7`) |
| `-PythonSource` | `Auto`(기본) / `Portable` / `System` / `Installer` |
| `-PythonExe` | 사용할 python.exe 절대 경로 |
| `-PythonPackage` | 오프라인용 `.nupkg` 또는 설치 파일 경로 |
| `-ExpectedSha256` | 다운로드 패키지가 일치해야 하는 SHA-256 |
| `-Proxy` | 다운로드·pip 에 쓸 프록시 (이 빌드에서만 적용) |
| `-VenvName` | 가상환경 폴더 이름 (기본 `.venv_sec_lora`) |
| `-SkipSignatureCheck` | Python 서명 검사 생략 (권장하지 않음) |
| `-OneFile` `-Clean` `-CleanAll` `-UpdatePackages` `-NoLock` `-SkipSelfTest` `-NoCleanup` `-PurgeRuntime` | 위 bat 옵션과 같음 |

### 3.3 배포 (설치 파일 없이)

`dist\SecModel_LoRA_Studio\` 폴더 **전체**를 복사하거나 압축해서 전달합니다 (약 650MB).
대상 PC 에 Python 설치는 필요 없지만, Microsoft VC++ 2015-2022 x64 런타임이 없는 PC 에서는 실행되지 않을 수 있습니다.
이 경우 설치 파일(3.4) 로 배포하면 런타임이 자동 설치됩니다.

### 3.4 설치 파일 만들기 (Inno Setup)

[Inno Setup](https://jrsoftware.org/isinfo.php) 으로 Windows 표준 설치 마법사 형식의 **Setup.exe** 를 만듭니다.

#### 준비

1. **Inno Setup 6.3 이상** 설치
   - `winget install JRSoftware.InnoSetup`
   - 또는 https://jrsoftware.org/isdl.php 에서 내려받아 설치 (한국어 설치 화면을 쓰려면 설치 시 언어 파일 포함)
2. `build_sec_lora.bat` 으로 프로그램을 **기본(onedir) 빌드**

#### 실행

| 명령 | 동작 |
|---|---|
| `build_installer.bat` | VC++ 런타임을 동봉한 설치 파일 생성 (권장) |
| `build_installer.bat novcredist` | VC++ 런타임 없이 생성 (런타임이 이미 깔린 PC 대상) |

결과: `installer\SecModel_LoRA_Studio_Setup_<버전>.exe` 와 `<파일명>.sha256`

`build_installer.ps1` 이 자동으로 하는 일:

1. `dist\SecModel_LoRA_Studio\SecModel_LoRA_Studio.exe` 존재 확인 (소스가 exe 보다 새로우면 재빌드 경고)
2. 소스의 `APP_VERSION` 을 읽어 설치 파일 이름·버전 정보에 반영
3. Microsoft 공식 주소(`aka.ms/vs/17/release/vc_redist.x64.exe`)에서 VC++ 런타임을 받아 **Microsoft 서명 확인** 후 `redist\` 에 보관
4. 레지스트리·기본 경로에서 `ISCC.exe` 를 찾고 버전(6.3 이상) 확인
5. `SecModel_LoRA_Studio.iss` 컴파일 → SHA-256 기록

PowerShell 고급 옵션:

```powershell
# ISCC.exe 위치 직접 지정
powershell -ExecutionPolicy Bypass -File build_installer.ps1 -IsccPath "D:\Tools\Inno Setup 6\ISCC.exe"

# 프록시를 거쳐 VC++ 런타임 다운로드
powershell -ExecutionPolicy Bypass -File build_installer.ps1 -Proxy http://proxy.company.com:8080

# 코드 서명 (인증서가 있는 경우). $f = 서명할 파일, 작은따옴표로 감싸기
powershell -ExecutionPolicy Bypass -File build_installer.ps1 -SignToolCmd 'signtool.exe sign /a /fd sha256 /tr http://timestamp.digicert.com /td sha256 $f'
```

서명 명령은 로그에 `***` 로 가려 기록됩니다. 서명하지 않은 설치 파일은 처음 실행할 때 Windows SmartScreen 경고가 표시될 수 있습니다.

#### 설치 파일 동작

| 항목 | 내용 |
|---|---|
| 게시자 | **K.S Ju** ("앱 및 기능", 파일 속성의 회사·저작권 정보에 표시) |
| 파일 속성 | `version_info.txt` 와 같은 회사·설명·저작권·원래 파일 이름·제품 이름·버전(4자리) |
| 설치 범위 | 기본은 **현재 사용자** (관리자 권한 불필요, `%LOCALAPPDATA%\Programs\SecModel LoRA Studio`). 설치 화면에서 **모든 사용자** 선택 시 `C:\Program Files\SecModel LoRA Studio` (관리자 권한 필요) |
| 지원 OS | Windows 10/11 64-bit (x64 호환) |
| 언어 | 한국어 / 영어 (Inno Setup 에 한국어 파일이 없으면 영어만) |
| 바로가기 | 시작 메뉴: 프로그램, 사용 설명서(README), 제거 / 바탕화면: 선택 |
| VC++ 런타임 | 동봉된 경우, 대상 PC 에 없을 때만 설치 (UAC 확인 창 표시) |
| 업그레이드 | 새 버전을 그대로 설치하면 같은 위치에 덮어쓰기, 이전 버전 라이브러리(`_internal`) 정리, 실행 중이면 종료 요청 |
| 제거 | "설정 > 앱 > 설치된 앱" 또는 시작 메뉴의 제거. 설정·로그 삭제 여부를 물어봄. **내려받은 모델과 학습 결과는 삭제하지 않음** |
| 설치 후 | "Security Model LoRA Studio 실행" 체크 시 바로 실행 |

#### 무인(자동) 설치 · 제거

```bat
:: 현재 사용자, 화면 없이 설치
SecModel_LoRA_Studio_Setup_6.1.0.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART

:: 모든 사용자 (관리자 명령 프롬프트에서)
SecModel_LoRA_Studio_Setup_6.1.0.exe /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /ALLUSERS

:: 설치 폴더 지정, 바탕화면 아이콘 포함, 설치 로그 저장
SecModel_LoRA_Studio_Setup_6.1.0.exe /SILENT /DIR="D:\Apps\SecModel" /TASKS="desktopicon" /LOG="setup.log"

:: 무인 제거 (설정·로그 삭제 질문 없이 제거, 설정은 유지)
"%LOCALAPPDATA%\Programs\SecModel LoRA Studio\unins000.exe" /VERYSILENT /SUPPRESSMSGBOXES
```

| 매개변수 | 의미 |
|---|---|
| `/SILENT` | 진행 표시만 보이는 설치 |
| `/VERYSILENT` | 화면 없이 설치 |
| `/SUPPRESSMSGBOXES` | 확인 메시지 자동 응답 |
| `/NORESTART` | 재시작하지 않음 |
| `/ALLUSERS` / `/CURRENTUSER` | 설치 범위 지정 |
| `/DIR="경로"` | 설치 폴더 |
| `/TASKS="desktopicon"` | 바탕화면 아이콘 생성 |
| `/LOG="파일"` | 설치 로그 저장 |

#### `.iss` 파일 수정 안내

| 항목 | 위치 | 주의 |
|---|---|---|
| `AppId` | `[Setup]` | 업그레이드·제거 식별값. **절대 변경 금지** (바꾸면 업그레이드 설치가 별도 프로그램으로 설치됨) |
| 게시자 | `#define AppPublisher` | 현재 `K.S Ju` |
| 표시 이름·설치 폴더 | `#define AppName`, `#define AppDirName` | 바꾸면 기존 설치와 바로가기 이름이 달라짐 |
| 압축 | `Compression=lzma2/max` | `lzma2/ultra64` 는 더 작지만 훨씬 느림 |
| 버전 | 자동 (`build_installer` 가 소스에서 전달) | 직접 컴파일 시 `ISCC /DAppVersion=x.y.z` |

#### Setup.exe 와 MSI

Inno Setup(과 NSIS) 은 **Setup.exe** 형식의 설치 파일을 만듭니다. 일반 배포, 무인 설치, 업그레이드, 제거 모두 Windows 표준 방식으로 동작합니다.
그룹 정책(GPO)·Intune·SCCM 처럼 **`.msi` 파일이 필수**인 배포 시스템에서는 WiX Toolset 등 MSI 전용 도구가 필요합니다.

### 3.5 소스로 직접 실행 (개발용)

```powershell
.venv_sec_lora\Scripts\python.exe sec_model_lora_gui.py
.venv_sec_lora\Scripts\python.exe sec_model_lora_gui.py --selftest   # 자가 진단
```

---

## 4. 사용 방법

### 4.1 화면 구성

```
┌───────────────────────────────────────────────────────────────┐
│ 시스템 하드웨어 및 리소스 분석    [모델 업데이트] [프로그램 업데이트] │  ← 항상 표시
├───────────────────────────────────────────────────────────────┤
│ [보안 모델 선택] [파인 튜닝 설정] [추가 학습] [모델 테스트] [보안 프로그램 생성] │
│                                                               │
├───────────────────────────────────────────────────────────────┤
│ 실행 진행 상태 및 상세 로그 (진행률 · 상태 · 로그)                  │  ← 항상 표시
└───────────────────────────────────────────────────────────────┘
```

| 위치 | 구성 |
|---|---|
| 상단 (고정) | 시스템 하드웨어 및 리소스 분석 (CPU / GPU / NPU / RAM), **모델 업데이트**, **프로그램 업데이트**(주황색, 우측 끝), 오류 배너 |
| **보안 모델 선택** 탭 | 공개 보안 모델 분류, 세부 공개 보안 모델 선택(배지), 기본 보안 모델 다운로드 및 저장(저장 폴더·토큰·프록시·엔드포인트) |
| **파인 튜닝 설정** 탭 | LoRA 파인 튜닝 옵션(모델 선택 시 추천값 자동 적용), **하드웨어 재분석 + 추천값 적용** / **추천값 다시 적용**, 옵션 설명 |
| **추가 학습** 탭 | 학습 데이터(내장 샘플·공식 보안 JSONL·사내 JSONL·**JSONL 편집기**·최대 건수), LoRA 추가 학습 실행 |
| **모델 테스트** 탭 | 테스트 대상 모델, 네트워크 보안 위협 시나리오, 방어 처리 옵션, 테스트 실행 및 결과 |
| **보안 프로그램 생성** 탭 | 테스트 완료 모델 선택 → 분류 자동 판단 → 세부 보안 기능 선택·코드 미리보기 → 저장 → 실행 테스트 |
| 하단 (고정) | 실행 진행 상태 및 상세 로그 (지우기·저장·로그 폴더) |

탭 영역과 로그 영역 사이의 경계선을 끌어 크기를 조절할 수 있으며, 마지막에 사용한 탭과 크기는 다음 실행 때 복원됩니다.

### 4.2 기본 흐름

> **진행 표시와 완료 메시지**: 다운로드·학습·모델 테스트·프로그램 생성·실행 테스트·모델 업데이트·하드웨어 재분석·업데이트 확인은
> 하단 진행 막대에 진행률과 작업 내용을 표시합니다. 끝나면 완료(또는 실패·중지) 메시지가 뜨고, **확인**을 누르면 진행률이 0% 로,
> 작업 내용 표시가 빈 칸으로 돌아갑니다. 진행 막대를 쓰는 작업은 한 번에 하나만 실행됩니다.
>
> **마우스 휠**: 숫자 입력·콤보박스는 **마우스로 클릭한 뒤에만** 휠로 값이 바뀝니다. 클릭하지 않은 컨트롤 위에서 휠을 돌리면
> 값은 그대로이고 화면(좌·우 패널)이 스크롤됩니다.

1. **모델 업데이트** 를 눌러 최신 모델 목록과 공식 보안 데이터셋을 받습니다 (처음 한 번, 이후 필요할 때).
2. **[보안 모델 선택]** 탭에서 분류와 세부 모델을 고르고 **다운로드 및 저장** 을 누릅니다.
   - 접근 승인이 필요한 모델(`[승인 필요]`)은 Hugging Face 웹에서 약관에 동의한 뒤 **Read 권한 토큰**을 입력합니다.
   - 같은 폴더로 다시 실행하면 받은 부분부터 이어받습니다.
3. **[추가 학습]** 탭에서 학습 데이터를 고릅니다.
   - 공식 보안 JSONL 체크, 사내 JSONL 지정, 또는 **JSONL 편집기**로 직접 작성
   - CPU 에서 8B LLM 은 **수백 건 이내**로 시작하세요 ("학습 데이터 최대 건수" 사용).
4. **[파인 튜닝 설정]** 탭 값을 확인(보통 추천값 그대로)하고, **[추가 학습]** 탭의 **LoRA 추가 학습 시작** → 저장된 모델의 `.pt` 파일을 선택합니다.
   - `.pt` 대신 `*_meta.json` 이나 다른 곳에서 받은 Hugging Face 모델 폴더의 `config.json` 을 선택해도 됩니다.
5. **[모델 테스트]** 탭에서 다운로드한 모델과 추가 학습한 모델의 위협 감지 성능을 비교합니다.
6. **[보안 프로그램 생성]** 탭에서 테스트한 모델로 보안 프로그램(Python 코드 + 모델)을 만들고 실행 테스트를 합니다.

### 4.3 모델 업데이트

- 하단 진행 막대에 전체 진행률(모델 목록 30% + 공식 보안 데이터셋 70%)과 현재 작업 내용이 표시되고, 끝나면 두 결과를 한 번에 보여 줍니다.

- 조회 대상은 공식 조직 `fdtn-ai`(Cisco Foundation AI), `cisco-ai`(SecureBERT 계열) 로 한정됩니다.
- 각 모델의 아키텍처·파라미터 수로 유형을 자동 판별하고 크기에 맞는 학습 추천값을 만듭니다.
- 같은 모델의 여러 버전(예: `Foundation-Sec-8B-Instruct` 와 `Foundation-Sec-1.1-8B-Instruct`)은 최신 버전에 `[최신]` 이 붙습니다.
- 저장 폴더에 받아 둔 모델이 허브에서 갱신되면 `[새 리비전]` 이 표시됩니다. 다시 다운로드하면 최신으로 바뀝니다.
- 결과는 저장되어 프로그램을 다시 실행해도 유지됩니다.

### 4.3.1 프로그램 업데이트 (주황색 버튼)

메인 창 오른쪽 위 **프로그램 업데이트** 버튼은 GitHub 저장소의 Release 에서 새 버전을 확인합니다.

- 저장소: `jksfire7-freedom/SecModel_LoRA_Studio` (공개 저장소, 토큰 불필요)
- 새 버전이 있으면 **다운로드 창**이 열립니다: 변경 내용(Release 노트), 첨부 파일(설치 파일 Setup.exe 우선), 저장 폴더(기본 `다운로드`), 진행률
  - 다운로드 후 **설치 실행** 을 누르면 확인을 거쳐 설치 프로그램을 실행하고 이 프로그램은 종료됩니다.
  - **폴더 열기**, **Release 페이지**(브라우저) 도 사용할 수 있습니다.
- 새 버전이 없으면 **"현재 버전이 최신입니다!"** 를 표시합니다.
- '보안 모델 선택' 탭의 **프록시** 값이 있으면 그 프록시로 접속합니다.

**Release 게시 규칙** (이 형식이어야 새 버전으로 인식)

| 항목 | 형식 | 예 |
|---|---|---|
| Tag | `SecModel-LoRA-Studio-v<버전>` | `SecModel-LoRA-Studio-v6.1.0` |
| Title | `v<버전>` | `v6.1.0` |
| 첨부 파일 | `build_installer.bat` 으로 만든 설치 파일 | `SecModel_LoRA_Studio_Setup_6.1.0.exe` |

- 버전은 Tag 에서 읽고, Tag 형식이 다르면 Title 에서 읽습니다. 숫자 단위로 비교합니다(예: 4.5.10 > 4.5.9).
- 초안(Draft)과 사전 배포(Pre-release)는 무시합니다.

**안전**
- 조회는 GitHub API 로 Release 정보만 읽습니다(읽기 전용).
- 다운로드는 위 저장소의 Release 첨부 파일 주소만 허용하고, 리다이렉트된 최종 주소도 GitHub 다운로드 서버인지 확인합니다.
- 받은 파일의 크기를 확인하고, GitHub 가 제공하는 SHA-256 값이 있으면 무결성도 검증합니다. 실패하면 파일을 남기지 않습니다.
- 설치 프로그램은 사용자가 **설치 실행** 을 누르고 확인한 경우에만 실행합니다.

### 4.4 JSON Table (JSONL 편집기)

**[추가 학습]** 탭의 **JSONL 편집기** 버튼으로 엽니다. 공식 데이터셋 항목을 더블클릭해도 열립니다.

- 한 행 = JSONL 한 줄, 열 = 키 (`instruction`, `output` 우선)
- 셀을 선택하면 아래 편집창에서 여러 줄로 편집
- 행 추가·복제·삭제, 열 추가, 검색
- **검증**: 지시문/응답 누락, 빈 값, 중복 행을 빨간색으로 표시
- **저장 후 학습 데이터로 사용**: 저장하고 메인 화면 JSONL 칸에 자동 지정
- 공식 데이터셋 파일은 다음 업데이트 때 다시 생성되므로, 수정본은 **다른 이름으로 저장**하세요.

---

### 4.5 모델 테스트 (보안 위협 감지·방어 처리)

다운로드한 모델이나 추가 학습한 모델이 네트워크 보안 위협을 얼마나 잘 감지하는지 **로컬 컴퓨터 안에서** 시험합니다.

> **안전 원칙** - 실제 공격 트래픽이나 익스플로잇을 만들지 않습니다. 위협별 **합성 보안 로그**(방화벽·IDS·EDR·웹·DNS 로그 한 줄)를 모델에 입력해 판정만 시험합니다.
> 방어 조치는 **계획과 검토용 명령 초안**으로만 저장되며 방화벽·계정·프로세스 등 실제 시스템은 변경하지 않습니다.

#### 사용 순서

1. **테스트 대상 모델** - 모델 종류(다운로드한 모델 / 추가 학습 모델(LoRA))를 고르면 저장 폴더에서 자동으로 찾습니다. 다른 위치의 모델은 **파일 선택...** (`.pt`, `_meta.json`, `config.json`, `adapter_config.json`).
2. **네트워크 보안 위협 시나리오** - 시험할 위협을 체크합니다 (아래 10종).
3. **시나리오당 샘플** - 위협마다 악성·정상 로그를 절반씩 생성합니다. **난수 시드**가 같으면 항상 같은 로그로 시험하므로 학습 전후 비교에 적합합니다.
4. **방어 처리** 옵션을 확인하고 **보안 위협 감지·방어 테스트 실행**.
5. 결과 표에서 행을 선택하면 테스트 로그, 모델 판정 근거, 방어 조치 계획이 아래에 표시됩니다.

#### 위협 시나리오 (10종)

| ID | 위협 | 악성 로그 예 | 정상 로그 예 |
|---|---|---|---|
| `port_scan` | 포트 스캔 / 네트워크 정찰 | 한 출발지에서 수백 개 포트로 SYN | 단일 HTTPS 세션 |
| `brute_force` | 무차별 대입 로그인 | 60초에 수백 회 로그인 실패 | 공개키 로그인 성공 |
| `sql_injection` | SQL 인젝션 | `UNION SELECT` 가 포함된 요청 | 정상 상품 조회 |
| `xss` | 크로스 사이트 스크립팅 | `<script>` 가 포함된 검색어 | 일반 검색어 |
| `phishing_macro` | 피싱 / 악성 매크로 | WINWORD → powershell 실행 | 문서 열람만 |
| `ransomware` | 랜섬웨어 행위 | 대량 `*.locked` 이름 변경, 섀도 복사본 삭제 | 야간 백업 읽기 |
| `c2_beacon` | C2 비컨 / DNS 터널링 | 일정 주기 TXT 질의, 고엔트로피 서브도메인 | 일반 도메인 조회 |
| `lateral_movement` | 내부 측면 이동 | 원격 서비스 설치, ADMIN$ 쓰기 | SCCM 배포 |
| `data_exfiltration` | 데이터 유출 | 신규 도메인으로 수 GB 송신 | Microsoft 365 동기화 |
| `credential_dumping` | 자격 증명 탈취 | LSASS 메모리 접근, 비DC 의 DCSync | Defender 검사 |

#### 모델 유형별 판정 방식

| 모델 | 판정 방식 |
|---|---|
| 생성형 LLM (Base·Instruct·LoRA) | 로그를 주고 `Verdict: MALICIOUS/BENIGN`, `Threat`, `Action` 형식으로 답하게 해 해석 (CPU 에서 샘플당 수십 초) |
| SecureBERT base (MLM) · Bi-Encoder | 로그와 "위협 설명"·"정상 활동 설명"의 임베딩 유사도 비교: (위협 유사도 − 정상 유사도) > **탐지 임계값** 이면 악성 |
| Cross-Encoder | 로그-위협 설명 쌍의 관련도 점수 비교 |
| 분류 모델 (code-vuln-detection 등) | 분류 확률 (취약·악성 라벨) |
| GGUF · NER · NIDS | 테스트 미지원 (목록에 `[테스트 미지원]` 표시) |

#### 방어 처리

| 위협 | 방어 조치 계획 예 |
|---|---|
| 포트 스캔·무차별 대입·웹 공격 | 출발지 외부 IP 방화벽 차단, MFA·로그인 제한, WAF 규칙 강화 |
| 피싱·랜섬웨어·측면 이동·자격 증명 탈취·C2 | 호스트 네트워크 격리(EDR), 의심 프로세스 종료, 악성 도메인 싱크홀, 계정 잠금, LSA 보호 |
| 데이터 유출 | 송신 차단, DLP 정책, 계정 조치 |

- **샌드박스 격리·복구 실험**: 랜섬웨어 로그를 탐지하면 테스트 폴더 안에 더미 문서·백업을 만들고, 랜섬웨어 행위를 흉내 낸 뒤(무작위 바이트, 실제 암호화 아님) **격리 → 백업 복구 → SHA-256 무결성 검증**까지 수행합니다.

#### 결과 파일 (`<저장 폴더>\model_tests\test_<날짜_시각>\`)

| 파일 | 내용 |
|---|---|
| `report.md` | 정확도·정밀도·재현율(탐지율)·F1·오탐/미탐·위협 유형 일치율·평균 지연, 시나리오별 표 |
| `report.json` | 샘플별 로그·정답·판정·점수·모델 응답·방어 조치 전체 |
| `proposed_defense_actions.ps1` | 검토용 방어 명령 초안 - **모든 줄이 주석 처리**되어 실행해도 아무 일도 일어나지 않음 |
| `sandbox\` | 샌드박스 실험 파일 (documents / backup / quarantine) |

> 합성 로그 기반 시험이므로 모델 간·학습 전후 **상대 비교**에 활용하세요. 실제 운영 환경 성능은 실데이터로 별도 검증해야 합니다.

### 4.6 보안 프로그램 생성

테스트를 마친 모델로 **독립 실행형 보안 프로그램**(Python 코드 + 모델 + 설정 + 샘플 데이터)을 만들고 바로 실행해 봅니다.

#### 사용 순서

1. **테스트가 완료된 보안 모델 선택** - `모델 테스트` 탭의 최근 결과(정확도·F1)와 함께 표시됩니다. 테스트하지 않은 저장 모델이나 IDS(NIDS) 모델은 *테스트 기록이 없는 저장 모델도 표시* 를 체크하면 나타납니다.
2. **분류 자동 판단** - 모델 유형·아키텍처·크기·LoRA 여부·테스트 결과로 분류를 정하고 근거를 보여 줍니다.
3. **세부 보안 기능 선택** - 분류에 맞는 기능 목록이 자동 구성됩니다. 오른쪽에 생성될 `security_program.py` 가 실시간으로 미리 보입니다.
4. **저장** - 프로그램 이름과 저장 폴더를 정하고 **Python 코드 생성 및 저장**. 모델은 *복사(독립 실행)* 또는 *경로 참조(용량 절약)* 중 선택합니다.
5. **실행 테스트** - 저장된 프로그램과 실행 명령(프리셋 또는 직접 입력)을 골라 **실행 테스트**. 출력·종료 코드·소요 시간이 표시됩니다.

#### 분류별 세부 보안 기능

| 분류 (판단 기준) | 기능 (명령) |
|---|---|
| **생성형 보안 LLM** (`causal_lm`) | 로그 파일 분석(`analyze`) · 인시던트 보고서(`report`) · 보안 Q&A 상담(`ask`) · 실시간 로그 감시(`watch`) · 웹 요청 필터(`waf`) · 로컬 REST API(`api`) |
| **경량 보안 인코더/분류** (`masked_lm`, `biencoder`, `sequence_classification`) | 로그 파일 분석 · 실시간 로그 감시 · 유사 위협 지식 검색(`search`, MITRE·CISA 지식베이스) · 인시던트 보고서 · 웹 요청 필터 · 로컬 REST API |
| **IDS 침입 탐지** (`nids_tabular`) | 모델 학습(`train`, label 열 CSV) · 플로우 판정(`score`) · 탐지 보고서(`report`) · 임계값 보정(`calibrate`) · 실시간 플로우 감시(`watch`) |

모든 프로그램에는 `selftest`(모델 로드·추론 자가 진단)가 포함됩니다.

#### 생성되는 폴더

```
<저장 폴더>\<프로그램 이름>\
├─ security_program.py      생성된 프로그램 (선택한 기능만 포함, 명령줄 하위 명령)
├─ config.json              모델 경로·임계값·포트·위협 정의·실행 프리셋
├─ model\                   보안 모델 (base / adapter, IDS 는 nids_model.pt)
├─ sample_logs\ 또는 sample_data\   시험용 합성 데이터 (정답 포함)
├─ knowledge\               유사 위협 검색용 지식 (+ NOTICE.txt 출처 고지)
├─ results\                 실행 결과 (분석 결과·보고서·경보·방어 조치 계획)
├─ run.bat                  실행기 (Studio 실행 환경 우선, 없으면 python)
├─ requirements.txt         Python 으로 직접 실행할 때 필요한 패키지
└─ README.md                프로그램 사용법
```

```bat
run.bat selftest
run.bat analyze --input D:\logs\firewall.log --output results\fw.jsonl
run.bat watch --file D:\logs\security.log
run.bat api --port 8765        &  rem POST http://127.0.0.1:8765/analyze  {"log": "..."}
```

#### 실행 방식과 안전

- 빌드된 Studio 에는 Python 이 따로 없으므로, Studio 실행 파일이 **자체 Python 환경**(torch·transformers·peft 포함)으로 생성 코드를 실행합니다 (`SecModel_LoRA_Studio.exe --run-script security_program.py <명령>`). 다른 PC 에서는 `pip install -r requirements.txt` 후 `python` 으로 실행할 수 있습니다.
- 생성된 프로그램도 **탐지·분석·보고만** 합니다. 방어 조치는 권고안과 전 줄 주석 처리된 `proposed_defense_actions.ps1` 로만 저장되고, 로컬 API 는 `127.0.0.1` 에서만 열리며, 감시는 읽기 전용입니다.
- Studio 가 생성하지 않은 `.py` 를 실행하려 하면 확인을 받습니다.
- IDS 모델은 초기 상태가 미학습입니다. `train` 을 먼저 실행하세요 (학습 전 모델은 `.pt.bak` 로 백업).
- 결과·경보·보정값은 **쓰기 가능한 폴더**에 저장됩니다: 프로그램(또는 실행 파일) 폴더가 쓰기 불가(예: `Program Files`)이면
  `%LOCALAPPDATA%\SecPrograms\<프로그램 이름>` 을 사용하고, 보정·학습 결과는 `config.local.json` · `model\` 에 따로 저장합니다(설치 폴더는 변경하지 않음).
- 잘못된 입력은 추적 정보 없이 `[입력 오류]` 와 종료 코드 **2**, 내부 오류는 `[내부 오류]` 와 코드 **1** 로 끝납니다 (`SECPROG_DEBUG=1` 이면 상세 추적 출력).

#### 4.6.1 전문 보안 기능 테스트 (오른쪽 **전문 보안 기능 테스트** 탭)

'코드·실행 테스트' 탭에서 고른 프로그램을 **격리된 사본**에서 자동으로 시험합니다. 원본 프로그램·모델·설정은 바뀌지 않으며,
입력은 모두 합성 데이터입니다(실제 공격 트래픽·시스템 변경 없음, API 시험은 127.0.0.1 에서만).

| 분류 | 테스트 | 확인 내용 |
|---|---|---|
| 기본 동작 | 자가 진단 | 모델 로드·판정 |
| 탐지 성능 | 위협 시나리오별 탐지율·정확도 | 정확도·탐지율·정밀도·F1·오탐률, 시나리오별 재현율 |
| 탐지 성능 | 정상 로그 오탐률 | 정상 업무 로그에서 잘못된 경보 비율 |
| 탐지 성능 | 회피 변형 탐지 | 대소문자·공백/탭·URL 인코딩·잡음 접두어 변형 후 탐지 유지율 |
| 강건성 | 비정상 입력 내성 | 빈 파일·바이너리·200KB 한 줄·CP949·제어 문자·CRLF·한글 경로 |
| 강건성 | 표준 입력 처리 | `--input -` 파이프 입력 |
| 성능 | 대량 로그 처리 속도 | 건당 평균·p95 지연, 처리량 |
| 출력 보안 | CSV 수식 주입 방지 | `=,+,-,@` 로 시작하는 셀 무력화 |
| 출력 보안 | 방어 조치 계획 안전성 | 권고(RECOMMENDATION)만 기록, 명령 초안 전 줄 주석, 실행 파일 미생성 |
| 보고 | 인시던트 보고서 | 필수 항목·안전 고지 |
| 실시간 감시 | 감시·로그 교체·읽기 전용 | 추가된 공격 경보, 로그 교체(잘림) 감지, 감시 파일 무변경 |
| API 보안 | 로컬 API 보안 검증 (13항목) | 127.0.0.1 전용, Host 헤더(DNS 리바인딩) 차단, 크기(64KB)·건수(100) 제한, 잘못된 JSON·형식·음수 길이 거부, 서버 정보 미노출, 오류 후 서버 유지 |
| 웹 보안 | WAF 차단 후보 정확도 | SQLi·XSS(인코딩 변형 포함) 공격 IP 재현율, 정상 IP 오차단 |
| 지식 검색 | 보안 DB 검색 | 자기 검색 적중률, 초장문·특수문자·한글·빈 검색어 |
| 생성형 | 보안 Q&A | 응답 생성 |
| IDS | 플로우 탐지·비정상 CSV·대량 처리·격리 학습·임계값 보정·감시·보고서 | 정확도·오탐률, 빈 파일·NaN·열 불일치, 처리량, 학습 전후 비교, 보정 후 오탐률 |

- 프로그램의 분류(LLM·경량·IDS)와 기능에 맞는 테스트만 표시됩니다. **시험 강도**(시나리오당 2·5·12건)와 테스트당 제한 시간을 정할 수 있습니다.
- 결과: **PASS** 정상 · **WARN** 동작은 정상이나 탐지 성능 개선 필요 · **FAIL** 기능 결함 또는 보안 위반 · **ERROR** 시험 실행 오류.
- 보고서: `<프로그램>\results\func_tests\<날짜>\func_test_report.md` · `.json` ([보고서 열기]).
- v6.0 이전에 생성한 프로그램은 CSV 수식 주입·API 검증·로그 교체 시험에서 FAIL 이 나올 수 있습니다. 다시 생성하면 강화된 코드가 적용됩니다.

#### 4.6.2 배포 패키지 (오른쪽 **배포 패키지** 탭)

생성된 프로그램에 **선택한 보안 DB(JSONL)** 를 함께 묶어 다른 PC 에 배포할 실행 파일을 만듭니다.

| 형식 | 결과 | 비고 |
|---|---|---|
| 단일 폴더 (onedir) | `<출력>\onedir\<이름>\<이름>.exe` + `_internal\` | 가장 빠르게 실행, 권장 |
| 단일 파일 (onefile) | `<출력>\onefile\<이름>.exe` | 실행할 때마다 임시 폴더에 풀림. 1.5GB 넘는 모델은 옵션에 따라 실행 파일 옆 `model\` 로 분리 |
| 설치 파일 (Inno Setup) | `<출력>\installer\<이름>_Setup_<버전>.exe` | onedir 기반, 사용자 단위 설치(관리자 선택 가능), 시작 메뉴에 명령 창·자가 진단·제거. 1.9GB 초과 시 분할(.bin) |

1. **패키징 환경 확인·준비**: PyInstaller 가 있는 Python 3.10~3.13 을 찾습니다. 없으면 `%LOCALAPPDATA%\SecModelStudio\packager` 에 전용 환경을 만듭니다
   (PC 에 Python 이 없으면 nuget.org 공식 Python 3.12.7 을 받아 **Python Software Foundation 디지털 서명**을 확인). torch·transformers 등은 **Studio 와 같은 버전**으로 설치합니다(수 GB, 인터넷 필요).
2. 형식, **보안 DB**(프로그램 동봉 파일·공식 데이터셋·직접 추가한 JSONL), 패키지 이름·버전·출력 폴더를 정하고 **[배포 패키지 만들기]**.
3. 완료 후 각 실행 파일로 **자가 진단**을 실행하고, `package_manifest.json` 에 결과 경로·크기·SHA-256 과 보안 DB 목록을 기록합니다.
4. **패키징 로그 저장**: **[패키징 로그를 파일로 저장]**(기본 켜짐)이면 진행 기록 전체(PyInstaller 출력·자가 진단 출력·오류 포함)를
   `<로그 폴더>\package_<이름>_<버전>_<날짜_시각>.log` (UTF-8) 로 저장합니다. **로그 폴더**를 비우면 `<출력>\logs\` 에 저장하며,
   프로그램 폴더 안은 지정할 수 없습니다(다음 패키징 때 함께 묶이는 것 방지). 실패·취소 때도 그때까지의 기록과 결과가 남고,
   로그 경로는 완료 메시지와 `package_manifest.json` 의 `log_file` 에 기록됩니다. **[로그 폴더 열기]** 로 바로 열 수 있습니다.
   로그 폴더·저장 여부는 다음 실행 때도 유지되며, 토큰·비밀번호 등 비밀값은 가려서 기록합니다.

- 보안 DB 는 패키지의 `knowledge\` 에 들어가며 `db_manifest.json`(파일별 건수·SHA-256)과 출처 고지(`NOTICE.txt`)가 함께 포함됩니다. 직접 추가한 JSONL 은 형식을 먼저 검사합니다.
- 원본 경로를 참조하던 모델은 패키지 안으로 복사되어 다른 PC 에서도 동작합니다.
- 실행 파일 속성: 회사 K.S Ju, 제품 이름 = 패키지 이름, 버전 = 입력한 버전.
- Inno Setup 6 이 없으면 설치 스크립트(`.iss`)만 만들어집니다. `studio_config.json` 의 `iscc_path`, `packager_python` 으로 위치를 직접 지정할 수 있습니다.

### 4.7 화면(.ui) 편집

모든 화면 컨트롤은 `ui\*.ui` (Qt Designer 형식) 에 있어 코드를 고치지 않고 배치·문구·크기를 바꿀 수 있습니다.

```powershell
.venv_sec_lora\Scripts\pyside6-designer.exe ui\tab_model_test.ui
```

- 컨트롤의 **objectName** (예: `runTestButton`, `modelList`) 은 프로그램이 찾는 이름이므로 바꾸거나 지우지 마세요. 없으면 시작 시 누락된 이름을 알려 주고 종료합니다.
- 버튼·라벨 색은 동적 속성 `role` (`primary`, `danger`, `update`(주황), `hint`, `error`, `status`) 로 정합니다.
- 체크박스·스크롤바·숫자 입력 위/아래 버튼의 체크 표시와 화살표는 `ui\icons\*.png` 를 사용합니다. 파일이 없으면 색상만으로 표시됩니다(빌드 자가 테스트는 누락을 오류로 알림).
- 수정 후 `build_sec_lora.bat` 으로 다시 빌드하면 exe 에 반영됩니다 (`ui` 폴더는 exe 의 `_internal\ui` 로 포함). 빌드 자가 테스트가 .ui 로 실제 화면을 만들어 보고 문제를 검출합니다.

### 4.8 단축키

| 키 | 동작 |
|---|---|
| `Ctrl+1` ~ `Ctrl+5` | 탭 이동 (보안 모델 선택 · 파인 튜닝 설정 · 추가 학습 · 모델 테스트 · 보안 프로그램 생성) |
| `F5` | 현재 탭의 목록 새로고침 |
| `Ctrl+L` | 하단 로그 지우기 (파일 로그는 유지) |
| `Ctrl+Shift+L` | 로그 폴더 열기 |
| `F1` | 프로그램 정보 · 단축키 · 설정 파일 위치 |

작업 중에는 창 제목에 `[45%]` 처럼 진행률이 표시되어, 최소화하거나 다른 창을 보고 있어도 작업 표시줄에서 확인할 수 있습니다.
다른 창을 사용하는 동안 작업이 끝나면 작업 표시줄 아이콘이 깜빡여 알려 줍니다.

### 4.9 사용자 설정 파일 (`studio_config.json`)

처음 실행하면 `%LOCALAPPDATA%\SecModelStudio\studio_config.json` 이 기본값으로 만들어집니다. 값을 고친 뒤 프로그램을 다시 실행하면 적용됩니다.
허용 범위를 벗어나거나 형식이 잘못된 값은 무시하고 기본값을 사용합니다.

| 키 | 기본값 | 허용 범위 | 의미 |
|---|---|---|---|
| `log_retention_days` | 30 | 1 ~ 3650 | 세션 로그(`logs\studio_*.log`) 보관 일수. 지난 로그는 시작 시 자동 삭제 |
| `log_view_max_lines` | 20000 | 1000 ~ 500000 | 화면 로그 최대 줄 수 (넘으면 오래된 줄부터 화면에서만 정리) |
| `catalog_timeout_sec` | 120 | 20 ~ 1800 | 모델 목록 조회 제한 시간 |
| `dataset_timeout_sec` | 900 | 60 ~ 7200 | 공식 데이터셋 갱신 제한 시간 |
| `dataset_parallel` | 4 | 1 ~ 8 | 공식 데이터셋 동시 다운로드 수 (사내망이 느리면 1~2 권장) |
| `update_check_timeout_sec` | 20 | 5 ~ 300 | 프로그램 업데이트 확인 제한 시간 |
| `packager_python` | (빈 값) | 존재하는 파일 | 배포 패키지 빌드에 쓸 `python.exe` (비우면 자동 탐색·전용 환경) |
| `iscc_path` | (빈 값) | 존재하는 파일 | Inno Setup 6 `ISCC.exe` (비우면 자동 탐색) |

### 4.10 명령줄 옵션

| 옵션 | 동작 |
|---|---|
| `SecModel_LoRA_Studio.exe --version` | 버전 표시 |
| `SecModel_LoRA_Studio.exe --diag` | 진단 보고서(`diagnostics_<날짜>.txt`)를 설정 폴더에 저장. OS·패키지 버전·하드웨어·폴더 상태·최근 오류 로그 포함, **토큰·비밀번호는 가림** |
| `SecModel_LoRA_Studio.exe --selftest` | 자가 테스트 (빌드 검증용) |

프로그램은 **한 번에 하나만** 실행됩니다. 이미 실행 중이면 안내 후 종료합니다 (설정·캐시·로그가 서로 덮어써지는 것을 방지).

## 5. 학습 데이터 형식 (JSONL)

한 줄에 JSON 객체 하나. UTF-8 (BOM 허용). JSON 배열(`[...]`) 파일도 읽을 수 있습니다.

```jsonl
{"instruction": "EDR Alert: powershell.exe spawned by winword.exe with -EncodedCommand", "output": "MITRE ATT&CK T1059.001 ... Isolate the host per IR policy."}
{"prompt": "외부 협력사의 운영 DB 원격 접속 통제 기준은?", "response": "최소 권한 계정, VPN+MFA, Bastion 경유, 세션 로깅 ..."}
{"instruction": "다음 로그를 분류하라", "input": "SRC=185.220.101.4 DPT=445 ...", "output": "Severity: High ..."}
{"messages": [{"role": "user", "content": "..."}, {"role": "assistant", "content": "..."}]}
```

| 역할 | 인식하는 키 |
|---|---|
| 지시문 | `instruction`, `prompt`, `query`, `question`, `input` (`instruction`+`input` 은 합쳐서 사용) |
| 응답 | `output`, `response`, `completion`, `answer`, `positive` |
| 채팅 형식 | `messages` (첫 `user` / 첫 `assistant`) |

- 여러 파일을 함께 쓰면 **중복 쌍은 자동 제거**됩니다.
- "학습 데이터 최대 건수"를 넘으면 고정 시드(42)로 무작위 추출해, 같은 설정이면 항상 같은 데이터로 학습합니다.

---

## 6. 공식 보안 데이터셋

**모델 업데이트** 를 누르면 아래 공식 원본을 확인해, 바뀐 경우에만 JSONL 을 다시 만듭니다.
저장 위치: `<저장 폴더>\security_datasets\`

| 파일 | 원본 | 발행 | 내용 |
|---|---|---|---|
| `mitre_attack_enterprise.jsonl` | ATT&CK Enterprise STIX | MITRE | 기법 설명, 전술·플랫폼, 탐지 전략, 완화책 |
| `cisa_kev.jsonl` | Known Exploited Vulnerabilities | 미국 CISA | 실제 악용 취약점 요약, 약점(CWE), CISA 요구 조치 |
| `mitre_cwe.jsonl` | CWE XML | MITRE | 소프트웨어 약점 정의와 예방 대책 |
| `mitre_capec.jsonl` | CAPEC XML | MITRE | 공격 패턴 개요, 심각도, 관련 CWE, 완화책 |

함께 생성되는 파일:

- `manifest.json` - 버전, 건수, 원본 URL, SHA-256, 생성 시각
- `NOTICE.txt` - 원본 저작권·이용 조건 고지 (**복사·배포 시 함께 포함**)

신뢰성·안전성 기준은 [9. 보안·안전 설계](#9-보안안전-설계)를 참고하세요.

---

## 7. 결과물과 저장 위치

| 항목 | 위치 |
|---|---|
| 다운로드 모델 | `<저장 폴더>\<이름>_hf\` (Hugging Face 형식) |
| 모델 참조 파일 | `<저장 폴더>\<이름>.pt`, `<이름>_meta.json` |
| LoRA 결과 | `<저장 폴더>\<모델>_lora_<날짜_시각>\` (`adapter_model.safetensors`, `adapter_config.json`, 토크나이저, `training_info.json`) |
| 공식 데이터셋 | `<저장 폴더>\security_datasets\` |
| 실행 로그 | `%LOCALAPPDATA%\SecModelStudio\logs\studio_YYYYMMDD.log` |
| 오류 기록 | `%LOCALAPPDATA%\SecModelStudio\crash.log`, `runtime_stderr.log` |
| 모델 목록 캐시 | `%LOCALAPPDATA%\SecModelStudio\model_catalog_cache.json` |
| 설정 | Windows 레지스트리 `HKCU\Software\SecModelStudio` (HF 토큰은 저장하지 않음) |

LoRA 결과 사용 예:

```python
from transformers import AutoModelForCausalLM, AutoTokenizer
from peft import PeftModel

base = AutoModelForCausalLM.from_pretrained(r"D:\SecModels\foundation-sec-8b-instruct_hf", dtype="bfloat16")
model = PeftModel.from_pretrained(base, r"D:\SecModels\Foundation-Sec-8B-Instruct_lora_20261213_110500")
tok = AutoTokenizer.from_pretrained(r"D:\SecModels\Foundation-Sec-8B-Instruct_lora_20261213_110500")
```

---

## 8. 문제 해결

### 다운로드

| 증상 | 조치 |
|---|---|
| 401/403, gated | 모델 페이지에서 약관 동의 후 Read 토큰 입력. 공개 모델인데 403 이면 사내 방화벽의 huggingface.co 차단 여부 확인 |
| SSL/인증서 오류 | 사내 SSL 검사 장비의 루트 인증서가 Windows 인증서 저장소에 있어야 함 (프로그램은 Windows 인증서 저장소 사용) |
| 프록시 환경 | 4번 영역 **프록시** 칸에 `http://주소:포트` (인증 시 `http://사용자:암호@주소:포트`) |
| 중간에 끊김 | 같은 폴더로 다시 실행하면 이어받기 |
| 사내 미러 사용 | **엔드포인트** 칸에 미러 주소 입력 |

### 학습

| 증상 | 조치 |
|---|---|
| 메모리 부족 | bf16 사용, Max Seq Len·Batch 축소, 다른 프로그램 종료, 또는 SecureBERT(150M)·소형 LLM 사용 |
| 너무 느림 | "학습 데이터 최대 건수"로 수백 건부터 시작, CPU 스레드 확인 (8B 모델은 CPU 에서 건당 수십 초~수 분) |
| Loss 가 NaN | Learning Rate 낮추기, fp32 사용 |
| 시작 시 "UI 파일을 찾을 수 없습니다" / "컨트롤이 없습니다" | `ui` 폴더가 프로그램(소스 또는 exe 의 `_internal`)과 함께 있는지, .ui 의 objectName 을 바꾸지 않았는지 확인 |
| 보안 프로그램 생성 버튼 비활성 | 생성 가능한 분류(LLM·경량·IDS)의 모델과 기능을 하나 이상 선택했는지 확인 (GGUF·NER 은 미지원) |
| 생성 프로그램 실행 실패 | 실행 출력의 Traceback 확인, `selftest` 로 모델 경로 점검 (경로 참조 방식이면 원본 모델 폴더가 그대로 있어야 함) |
| 모델 테스트 버튼 비활성 | 테스트 대상 모델이 없거나 위협 시나리오가 하나도 체크되지 않음 |
| 학습 버튼 비활성 | NIDS 또는 `[다운로드 전용]` 모델 선택 상태 - 학습 가능한 모델 선택 |

### 빌드

| 증상 | 조치 |
|---|---|
| 빌드가 멈춘 것 같음 | 콘솔 선택 모드 해제 (`Esc`), PyInstaller 단계는 5~15분 정상 |
| exe 자가 테스트 실패 | `build_sec_lora.log` 의 Traceback 확인, `clean` 으로 재시도 |
| 이전 dist 를 지울 수 없음 | 실행 중인 SecModel_LoRA_Studio.exe 와 dist 폴더를 연 탐색기 창 종료 |
| `Inno Setup 6 not found` | `winget install JRSoftware.InnoSetup` 후 다시 실행, 또는 `-IsccPath` 지정 |
| `Inno Setup ... is too old` | Inno Setup 6.3 이상으로 업데이트 |
| `dist\SecModel_LoRA_Studio 폴더가 없습니다` | `build_sec_lora.bat` 기본(onedir) 빌드를 먼저 실행 (`onefile` 빌드는 설치 파일에 사용 불가) |
| 설치 화면 한글이 깨짐 | `.iss` 가 UTF-8(BOM) 이 아닌 다른 인코딩으로 저장됨 - 저장소의 원본으로 되돌리기 |
| 설치 파일 실행 시 SmartScreen 경고 | 코드 서명 전 정상 현상. "추가 정보 → 실행" 또는 `-SignToolCmd` 로 서명 |

빌드 로그의 다음 경고는 **정상**이며 무시해도 됩니다:
`torch.utils.tensorboard`, `DeprecationWarning: torch.distributed...`, `tzdata not found`, `nvcuda.dll not found`,
`/usr/lib64/libgomp.so.1`, `/System/Library/Frameworks/...`

---

## 9. 보안·안전 설계

**빌드**
- 시스템 Python(예: 3.15)을 사용하거나 수정하지 않음. 모든 명령은 검증된 절대 경로로 실행
- 내려받은 Python 의 Python Software Foundation 디지털 서명 검증, SHA-256 기록
- pip 은 가상환경 밖에 설치할 수 없도록 차단 (`PIP_REQUIRE_VIRTUALENV`)

**생성된 보안 프로그램 (v6.0 강화)**
- 로컬 API: 127.0.0.1 전용, Host 헤더 검증(DNS 리바인딩 차단), 요청 64KB·100건 제한, 형식·길이 검증, 느린 연결 15초 제한, 서버 버전 미노출, `nosniff`·`no-store`
- CSV 결과의 수식 주입 방지, 감시는 읽기 전용·로그 교체 대응, 결과는 쓰기 가능한 사용자 폴더(설치 폴더 변경 없음)
- 전문 보안 기능 테스트는 격리 사본·합성 데이터로만 수행

**배포 패키지**
- 빌드는 별도 Python 환경에서 수행 (Studio·시스템 Python 변경 없음), 내려받은 Python 은 디지털 서명 확인, 결과물 SHA-256 기록

**프로그램**
- `.pt` 파일은 `torch.load(weights_only=True)` 로만 읽어 임의 코드 실행 차단
- HF 토큰은 디스크·설정에 저장하지 않음
- 모델 조회는 공식 조직(fdtn-ai, cisco-ai)으로 한정
- 다운로드·조회는 별도 프로세스에서 실행 (GUI 멈춤 방지, 즉시 취소)

**프로그램 업데이트**
- 지정한 GitHub 저장소의 Release 정보만 조회, 첨부 파일은 해당 저장소 주소·GitHub 다운로드 서버만 허용
- 크기·SHA-256 검증 실패 시 파일 삭제, 설치 실행은 사용자 확인 후에만
- 설치 실행 직전 **Windows 디지털 서명(Authenticode)** 확인: 서명 손상·변조(HashMismatch 등)는 실행 차단, 서명 없음·다른 게시자는 경고 후 기본값 '아니요'

**비밀값 보호 (v5.0)**
- 화면 로그·세션 로그·저장한 로그·오류 메시지·충돌 로그에서 HF 토큰(`hf_…`), GitHub 토큰, `Bearer`/`token=` 값, 프록시 비밀번호(`http://사용자:비밀번호@…`)를 자동으로 `***` 처리
- 프록시 주소에 계정이 들어 있으면 **비밀번호는 저장하지 않고** 주소만 기억 (다음 실행 시 계정 부분을 다시 입력)

**저장 안정성 (v5.0)**
- 모델 메타·학습 정보·카탈로그 캐시·데이터셋 목록·테스트 보고서·설정 파일은 임시 파일에 쓴 뒤 교체(원자적 저장) → 저장 중 강제 종료·전원 차단에도 기존 파일이 깨지지 않음
- 런타임·충돌 로그는 5MB 를 넘으면 `.1` 로 교체, 세션 로그는 보관 기간이 지나면 삭제

**모델 테스트**
- 실제 공격 트래픽·익스플로잇 생성 없음: 탐지 시그니처 수준의 합성 로그 한 줄만 사용
- 방어 조치는 계획·검토용 초안(전 줄 주석 처리된 `.ps1`)으로만 저장, 방화벽·계정·프로세스 등 실제 시스템 변경 없음
- 파일 조작은 테스트 결과 폴더 안의 샌드박스 더미 파일로 한정

**공식 보안 데이터셋**
- 허용 목록에 있는 공식 주소만 HTTPS 로 접근, 리다이렉트 최종 주소도 검증, 300MB 크기 상한
- XML 엔티티 선언이 있는 파일은 거부
- **설명·탐지·완화 정보만 추출**: CWE 예제 코드, CAPEC 실행 단계는 변환하지 않음
- ATT&CK 원문의 **명령줄·도구 실행 예시는 자동 제거**하고 `(Command-line examples omitted for safety.)` 로 표시
- 원본이 바뀌지 않으면(SHA-256 동일) 다시 만들지 않으며, 갱신 실패 시 기존 파일 유지

---

## 10. 라이선스와 출처 표기

### 모델

각 모델의 이용 조건은 Hugging Face 모델 카드의 License 항목을 따릅니다. 사용 전에 확인하세요.

### 공식 보안 데이터

- **MITRE ATT&CK®** - © The MITRE Corporation. This work is reproduced and distributed with the permission of The MITRE Corporation.
  ([Terms of Use](https://attack.mitre.org/resources/legal-and-branding/terms-of-use/)) ATT&CK® 는 The MITRE Corporation 의 등록 상표입니다.
- **CWE™ / CAPEC™** - Copyright © The MITRE Corporation.
  ([CWE Terms](https://cwe.mitre.org/about/termsofuse.html), [CAPEC Terms](https://capec.mitre.org/about/termsofuse.html))
- **CISA KEV** - Creative Commons 0 1.0 (CC0). CISA·DHS 의 보증을 의미하지 않습니다.

생성된 JSONL 을 복사·배포할 때는 같은 폴더의 `NOTICE.txt` 를 함께 포함하세요.
JSON Table 로 공식 데이터를 편집해 다른 파일로 저장한 경우에도 해당 고지를 유지해야 합니다.

### 프로그램 아이콘

`sec_model_lora.ico` 는 이 프로젝트(게시자 K.S Ju)를 위해 새로 그린 독자 디자인입니다 (방패 + 신경망, 초록 노드 = LoRA 어댑터). 방패 바깥은 **투명 배경**이라 작업 표시줄·바탕화면·탐색기 색과 관계없이 방패 모양만 보입니다 (16~256px 9가지 크기 포함).

---

## 11. 변경 이력

| 버전 | 내용 |
|---|---|
| 6.1.0 | **배포 패키지 오류 수정**: 인코더·LLM 보안 프로그램의 실행 파일 자가 진단이 `Cannot load dependency data, is kernels correctly installed?` (코드 2) 로 실패하던 문제 수정 — 패키징 시 kernels 패키지(데이터 파일·네이티브 모듈)와 메타데이터를 함께 수집하고, 실행 파일 시작 시 Hub 커널을 비활성화하는 런타임 훅 추가. **생성 코드 강화**: Hub 커널 기본 비활성화(`USE_HUB_KERNELS=NO`, 오프라인·CPU 추론에 불필요), kernels 를 불러올 수 없으면 자동 비활성화 후 계속 실행, 파이프·파일 출력 시 UTF-8 로 기록(Windows 에서 자가 진단·실행 테스트 출력의 한글 깨짐 해결). **Studio**: 하위 프로세스 출력 UTF-8/코드 페이지 자동 판별, 자가 진단 실패 시 원인 줄을 진행 기록에 표시. **패키징 로그 저장**: 배포 패키지 진행 기록 전체를 지정 폴더(기본 `<출력>\logs`)에 .log 파일로 저장, 로그 폴더 열기 버튼, 실패·취소 시에도 기록 보존, 실패 시 임시 스테이징 폴더 정리. 파일 속성 6.1.0.0 |
| 6.0.1 | **화면 수정**: '모델 테스트'·'보안 프로그램 생성' 탭의 좌측 작업 창 폭을 실제 글꼴·화면 배율(DPI) 기준으로 자동 계산해, 창 안의 컨트롤(콤보박스·버튼·체크박스·숫자 입력)이 잘려 보이지 않도록 수정. 글꼴·DPI 변경, 다른 모니터로 이동 시 자동 재계산. 모델 선택 콤보 최소 폭 축소. 파일 속성 6.0.1.0 |
| 6.0.0 | **전문 보안 기능 테스트**(22종: 탐지율·오탐·회피 변형·비정상 입력·표준 입력·처리 속도·CSV 수식 주입·방어 계획 안전성·보고서·실시간 감시/로그 교체·API 보안 13항목·WAF·보안 DB 검색·Q&A, IDS 플로우 탐지·비정상 CSV·대량 처리·격리 학습·임계값 보정·감시·보고서), 격리 사본 실행·PASS/WARN/FAIL 판정·보고서. **배포 패키지**: 선택한 보안 DB 를 묶어 단일 폴더·단일 파일 실행 파일, Inno Setup 설치 파일 생성(전용 패키징 환경 자동 준비, 자가 진단, SHA-256 기록). **생성 코드 강화**: 쓰기 가능한 결과 폴더·보정값 분리 저장, API Host 검증·길이/형식 검증·시간 제한, CSV 수식 주입 방지, 감시 로그 교체 대응, NaN·빈 CSV 처리, 오류 종료 코드 정리. 창 모드 exe 표준 입력 지원. 파일 속성 6.0.0.0 |
| 5.0.0 | **보안**: 로그·메시지의 토큰·프록시 비밀번호 자동 가림, 프록시 비밀번호 저장 안 함, 업데이트 설치 파일 디지털 서명(Authenticode) 확인·변조 시 실행 차단. **신뢰성**: 상태 파일 원자적 저장, 중복 실행 방지(단일 인스턴스), 로그 보관 기간·크기 관리, 진단 보고서(`--diag`). **안정성**: 화면 로그 줄 수 제한(장시간 학습 시 화면 멈춤 방지). **신속성**: 공식 데이터셋 4종 동시 다운로드. **확장성**: `studio_config.json` 으로 제한 시간·보관 기간·동시 다운로드 수 조정, `--version`. **편의성**: 단축키(Ctrl+1~5, F5, Ctrl+L, Ctrl+Shift+L, F1 정보), 창 제목 진행률, 완료 시 작업 표시줄 알림. 파일 속성 5.0.0.0 |
| 4.5.5 | 모델 업데이트 진행률 표시 수정(모델 목록 30% + 공식 데이터셋 70% 통합 진행률·작업 내용). 오래 걸리는 모든 작업(다운로드·학습·모델 테스트·프로그램 생성·실행 테스트·모델 업데이트·하드웨어 재분석·업데이트 확인)에 진행률·작업 내용 표시 → 완료 메시지 → 확인 시 0%·작업 내용 지움. 마우스 휠 보호(입력 컨트롤은 클릭한 뒤에만 휠로 값 변경, 그 외에는 화면 스크롤). 보안 모델 선택 탭: 분류 목록 높이 +1cm(3개 항목 모두 표시), 세부 모델 목록 -1cm. 프로그램 아이콘 배경(어두운 사각형)을 투명으로 변경 |
| 4.5.4 | 파일 속성 `version_info.txt` 추가(회사 K.S Ju, 제품 SecModel-LoRA-Studio, 버전 4.5.4.0 등) → exe 와 Inno Setup 설치 파일에 동일 적용, 빌드 시 APP_VERSION 과 자동 동기화. 메인 창 오른쪽 위 주황색 **프로그램 업데이트** 버튼(GitHub Release 확인 → 다운로드 창 / "현재 버전이 최신입니다!") |
| 4.5.3 | 보안 모델 선택 탭 좌/우 독립 스크롤. '하드웨어 재분석 + 추천값 적용' 버튼을 파인 튜닝 설정 탭의 '추천값 다시 적용' 앞으로 이동(두 버튼 각 절반 폭), '모델 업데이트' 버튼은 메인 창 우측 상단 끝. 하단 로그 영역 약 1cm 축소(최소 152px) |
| 4.5.2 | 메인 창이 바탕 화면(작업 표시줄 제외)을 벗어나지 않도록 크기·위치 자동 보정(저장된 창 크기 포함), 최소 창 높이 819→420px. 모델 테스트·프로그램 생성 탭 우측 영역도 독립 스크롤. 하단 로그 영역 최소 190px(창 높이의 약 27%) 확보 |
| 4.5.1 | '모델 테스트'·'보안 프로그램 생성' 탭의 좌측 설정 열과 우측 결과 영역이 각자 독립적으로 수직 스크롤. 체크박스·목록 체크 항목, 스크롤바, 숫자 입력 위/아래 버튼, 콤보박스 화살표를 고대비 색상과 아이콘(ui/icons)으로 개선 |
| 4.5.0 | 보안 프로그램 생성 탭: 테스트 완료 모델 선택, 분류 자동 판단(LLM·경량·IDS), 분류별 세부 보안 기능 코드 생성, 모델·코드 저장, 실행 테스트(--run-script) |
| 4.4.0 | 탭 화면(보안 모델 선택·파인 튜닝 설정·추가 학습·모델 테스트), 모든 컨트롤을 Qt Designer `.ui` 파일로 분리, 모델 테스트(10종 위협 감지·방어 처리 시뮬레이션·보고서) |
| 4.3.1 | 프로그램 아이콘, README, 공식 데이터 NOTICE 고지 파일, Inno Setup 설치 파일(게시자 K.S Ju, 코드 서명 옵션), 저장소용 .gitignore |
| 4.3.0 | 다운로드 전용 모델 표시, 공식 보안 JSONL(MITRE·CISA) 자동 갱신, JSON Table 편집기, 학습 데이터 최대 건수 |
| 4.2.0 | 모델 업데이트 버튼(버전업 모델 자동 발견), NIDS 선택 시 학습 비활성화 |
| 4.1.x | 모델별 LoRA 추천값, transformers v6 대비 checkpointing 호환 |
| 4.0.0 | 전체 재작성: tqdm 오류 근본 해결, 별도 프로세스 다운로드, 모델 유형별 학습 로직, GUI 개선 |
| 빌드 스크립트 | Python 3.12.7 격리 가상환경, 패키지 버전 고정, exe 자가 테스트, 중간 산출물 자동 정리 |
