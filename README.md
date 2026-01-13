# 20260113 the_checker_v1.0

> 파이썬 가상환경 프로젝트

## 📋 프로젝트 정보

| 항목 | 내용 |
|------|------|
| 생성일 | 2026-01-13 |
| Python 버전 | 3.x |
| 가상환경 이름 | 20260113 the_checker_v1.0 |

## 📁 폴더 구조

```
Project/
├── 20260113 the_checker_v1.0/    # 파이썬 가상환경
│   ├── Include/                   # C 확장 모듈 헤더 파일
│   ├── Lib/                       # 가상환경 전용 패키지
│   ├── Scripts/                   # Python 실행 파일 및 활성화 스크립트
│   ├── .gitignore                 # Git 무시 파일
│   └── pyvenv.cfg                 # 가상환경 설정 파일
└── README.md                      # 프로젝트 설명 문서
```

## 🚀 사용 방법

### 1. 가상환경 활성화

```powershell
# PowerShell에서 실행
& "c:\Users\Administrator\제이비에이 Dropbox\Lee JB\Project\20260113 the_checker_v1.0\Scripts\Activate.ps1"
```

활성화되면 프롬프트 앞에 `(20260113 the_checker_v1.0)`이 표시됩니다.

### 2. 패키지 설치

```powershell
# 필요한 패키지 설치
pip install <패키지이름>

# 설치된 패키지 확인
pip list

# requirements.txt로 패키지 목록 저장
pip freeze > requirements.txt

# requirements.txt에서 패키지 일괄 설치
pip install -r requirements.txt
```

### 3. 가상환경 비활성화

```powershell
deactivate
```

## 📝 메모

- 가상환경은 프로젝트별로 독립된 Python 패키지 환경을 제공합니다.
- 시스템 Python에 영향을 주지 않고 패키지를 관리할 수 있습니다.
- `Lib/site-packages/` 폴더에 설치된 패키지가 저장됩니다.
