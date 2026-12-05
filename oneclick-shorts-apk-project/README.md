# 원클릭 AI 숏츠 — APK 빌드 방법

이 프로젝트는 아직 빌드해 보지 않은 상태입니다. 아래 순서대로 하면 GitHub가 APK를 만들어 줍니다. (PC 브라우저에서 하는 것이 편합니다.)

1. github.com 에서 새 저장소(Repository)를 만듭니다. (Private 권장)
2. 이 zip의 압축을 풀고, 안의 파일과 폴더(`www`, `.github`, `package.json`, `capacitor.config.json`)를
   저장소에 그대로 업로드합니다. `.github/workflows/build-apk.yml` 경로가 유지되어야 합니다.
3. 저장소의 **Actions** 탭 → **Build APK** → **Run workflow**. 약 5~10분 걸립니다.
4. 완료되면 실행 결과 화면 맨 아래 **Artifacts**의 `oneclick-shorts-apk`를 내려받아 압축을 풀면 `app-debug.apk`가 나옵니다.
5. APK를 폰으로 옮겨 설치합니다. ("출처를 알 수 없는 앱 설치" 허용 필요)

## 처음 실행할 때
- 앱의 **API 키 설정**에 Anthropic API 키(대본 생성, 필수)를 입력합니다.
- OpenAI API 키(음성, 선택)를 입력하면 한국어/일본어 음성이 영상 파일에 포함됩니다. 비우면 자막+음악만 저장됩니다.
- 키는 그 폰 안에만 저장되며, API 사용 요금은 각 키의 계정에 청구됩니다.
- ⬇ 저장 / 📤 공유 버튼은 안드로이드 공유 창을 엽니다. 유튜브, 인스타, 파일 앱 등을 고르세요.
