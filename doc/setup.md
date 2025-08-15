# 구글 계정 생성
기존 계정이 있는 경우 이용하고 
없으면 신규로 생성합니다.
전화 번호 1개당 구글 계정 10개를 생성할 수 있습니다.

# Bluestacks Android 에뮬레이터를 설치
bluestack 에서 에뮬레어터를 다운 받아서 설치

# 소스 코드 다운로드
```commandline
git clone git@gitlab.com:jbdesk/src/python/game/white/jbwhite.git
```

# python 환경 설정
## Python environment
```commandline
conda create -n mono39 python=3.9
conda activate mono39
```

## Python package 설치
Install the required modules using pip:
```commandline
cd jbwhite
pip install -r requirements.txt
```

# Tesseract-OCR 설치
Install Tesseract-OCR. For more information, check out tesseract-ocr/.

Windows 설치
https://tesseract-ocr.github.io/tessdoc/Installation.html

아래 url 에 설치 파일 다운로드
https://github.com/UB-Mannheim/tesseract/wiki

Tesseract-ocr-w64-setup-5.5.0.20241111.exe
를 설치함
