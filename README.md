# AwesomeSquare 공식 홈페이지 V.01
2026.12.29 / Type C – Square Nexus CI 적용본

## 적용 내용
- 확정 CI 문서 AwesomeSquare_CI_Design_Review_V.03.pdf 4페이지의 Type C 심벌 및 영문 워드마크 벡터 원본을 추출. 형태·색상 유지, 홈페이지용 가로 조합의 간격 및 크기 조정.
- 밝은 배경: 네이비 #122538, 골드 #B76508. 어두운 배경: 흰색 및 밝은 골드 #F4A221. 로고, 헤더·푸터, 브라우저 아이콘 및 모바일 터치 아이콘 적용.
- Sunrise Finder 한국어 홍보 그래픽, 실제 앱 화면 기반 이미지 2장 반영. 실내 촬영 AR 화면은 공개용 사이트에 미포함. 앱 전용 아이콘과 출시 준비 상태 유지.
- 기존 개인정보처리방침·약관·웹사이트 개인정보 안내의 본문, app-ads.txt 및 robots.txt 유지.
- CNAME: awesomesquare.co.kr (기존 설정값), .nojekyll 포함. 기존 GitHub Pages/DNS/HTTPS 설정 변경 불필요.

## GitHub 업데이트 방법 (기존 사이트)
1. ZIP 파일을 압축 해제한다.
2. https://github.com/AwesomeSquare/awesomesquare.github.io 접속 → Code 탭 → Add file → Upload files.
3. 압축 해제된 폴더 **안의 파일들**을 저장소 루트에 업로드한다. ZIP 자체나 상위 폴더를 업로드하지 않는다.
4. 기존 파일을 덮어쓰고 Commit changes (예: Update website V.01 - Type C CI).
5. CNAME이 awesomesquare.co.kr인지, .nojekyll이 기존 저장소에 남아 있는지 확인한다. 이미 있는 경우 삭제하지 않는다.
6. GitHub Pages 배포 완료 후 https://awesomesquare.co.kr/ 에서 확인. 필요하면 Ctrl+F5로 새로고침한다.
7. /sunrise-finder.html, /privacy.html, /terms.html, /website-privacy.html, /app-ads.txt도 확인한다.

## 배포 주의
- V.00 로컬 소스 기준 갱신본. 기존 저장소에 V.00 이후 별도 수정사항이 있다면 덮어쓰기 전에 비교한다.
- 기존 도메인·DNS·HTTPS 설정을 초기화하거나 변경하지 않는다.
- Play Console 개발자 웹사이트 URL 및 앱 개인정보처리방침 URL은 그대로 유지한다.
- 앱 설치본, 서명 AAB, 광고 설정 및 개발자 계정을 변경하지 않는다.
- 실제 홈페이지 배포는 사용자가 GitHub에서 진행한다.
- CI 디자인 선정과 상표권 검토 완료는 별개이다.

## 변경 이력
- V.00: 정적 사이트 초판.
- V.01: Type C CI, favicon, 앱 홍보 자료, 반응형 헤더 및 기존 도메인 파일 반영.


## V.03 (2026-12-29)
- DriveCost 출시 준비 중 소개 카드 및 drivecost.html 추가.
- 기존 Sunrise Finder 페이지, 개인정보처리방침, CNAME, app-ads.txt 원본 유지.
- DriveCost 실제 앱 이미지 및 전용 개인정보처리방침은 소스 검증 후 추가 예정.
