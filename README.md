# LyricMotion-release

LyricMotion 1.0.1 (Windows)

음원, 이미지, 가사를 넣으면 뮤직비디오(MP4, SRT)를 만드는 로컬 앱입니다. 모든 처리는 내 PC에서 합니다.



필요한 것

Windows 10·11 (64비트), 여유 공간 20GB 이상 권장, 인터넷 연결
NVIDIA GPU 권장. 없으면 느리고 가사 정렬 정확도가 낮아질 수 있습니다.



설치

LyricMotion-Setup-1.0.1.exe를 받아 실행합니다.
서명되지 않은 파일이라 Windows가 "PC 보호" 경고를 띄울 수 있습니다. 받은 파일의 SHA-256을 함께 올린 값과 비교한 뒤, 믿을 수 있으면 "추가 정보 → 실행"을 누릅니다.
안내를 읽고 Y를 누르면 필요한 프로그램을 내려받아 설치합니다. 수 GB라 오래 걸립니다.
바탕화면의 LyricMotion을 실행합니다. 열린 검은 창을 닫으면 앱이 종료됩니다.
AI 모델(수 GB)은 처음 분석할 때 추가로 내려받습니다.



위치와 제거

앱: %LOCALAPPDATA%\Programs\LyricMotion
프로젝트와 영상: %LOCALAPPDATA%\LyricMotion\data (제거해도 남습니다)
제거: 시작 메뉴 → LyricMotion → LyricMotion 제거
제거해도 남는 것: uv가 받은 Python과 캐시(%APPDATA%\uv, %LOCALAPPDATA%\uv), npm 캐시(%LOCALAPPDATA%\npm-cache), AI 모델 캐시(%USERPROFILE%\.cache). 다른 프로그램이 함께 쓸 수 있어 자동으로 지우지 않습니다.
라이선스와 책임

이 앱의 코드는 MIT 라이선스이며 보증 없이 제공합니다.

설치 중에 받는 프로그램, 라이브러리, AI 모델의 라이선스를 확인하고 지킬 책임은 사용자에게 있습니다.

Remotion은 개인, 직원 3명 이하 영리 조직, 비영리 조직만 무료입니다:
https://github.com/remotion-dev/remotion/blob/main/LICENSE.md

영상에 쓰는 음원, 이미지, 가사의 권리는 사용자가 확보해야 합니다.
