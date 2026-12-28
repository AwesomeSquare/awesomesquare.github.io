# AwesomeSquare 공식 웹사이트 V.00

정적 HTML/CSS 사이트. 별도 서버, 데이터베이스, 패키지 설치 없이 GitHub Pages에 배포 가능합니다.

## 배포

1. GitHub에 AwesomeSquare 운영 계정으로 로그인합니다.
2. 계정 이름이 실제로 AwesomeSquare인지 확인합니다. 이미 해당 사이트 저장소가 있으면 덮어쓰지 않고 기존 파일을 확인합니다.
3. 사용자 사이트용 Public 저장소를 `<실제 GitHub 사용자명>.github.io` 이름으로 만듭니다.
4. 이 폴더 **내부 파일 전체**를 저장소 루트(main)에 업로드 및 커밋합니다. 폴더 자체나 ZIP 파일을 업로드하면 안 됩니다. `.nojekyll` 포함.
5. Settings → Pages → Source: Deploy from a branch → main → /(root) → Save.
6. 생성된 HTTPS 주소에서 홈페이지, 앱 소개, 개인정보처리방침, 이용 안내 및 app-ads.txt가 로그인 없이 열리는지 확인합니다.
7. Play Console 개발자 웹사이트에는 사이트 루트 URL을, 앱 개인정보처리방침 필드에는 /privacy.html URL을 입력합니다.
8. AdMob에서 발급받은 정확한 app-ads.txt 행과 루트 경로의 파일 내용이 일치하는지 확인합니다. 앱 스토어 등록정보의 개발자 웹사이트가 사이트 루트와 일치해야 검색할 수 있습니다.

## URL 구조

- / — 공식 홈페이지
- /sunrise-finder.html — 앱 소개
- /privacy.html — Sunrise Finder 개인정보처리방침
- /terms.html — Sunrise Finder 이용 안내·약관
- /website-privacy.html — 웹사이트 개인정보 안내
- /app-ads.txt — Google AdMob 판매자 인증 파일
- /robots.txt — 크롤러 접근 허용

## 검토 사항

- V.00.13 실제 Android 소스와 기존 스토어 이미지 기반.
- 앱 현재 미출시. 배포 후 실제 출시 상태와 Google Play 링크를 업데이트.
- 앱 내 웹 정책 URL 연결 및 최종 SDK/광고 동의/데이터 보안 신고 검토 필요.
- 공개 개인정보 문구는 앱 실제 배포 구성, 출시 국가, 운영자의 법적 의무(국외 처리, 보유기간 등) 및 이메일 문의 운영 방식에 맞게 승인·보완.
- 맞춤 도메인 연결은 별도 단계. DNS와 CNAME은 아직 변경하지 않음.
