# 두 휴대폰 연동 설정 (시연용)

GitHub Pages는 정적 파일만 배포합니다. 신청·승인 내역을 두 휴대폰에서 공유하려면 Firebase Realtime Database가 필요합니다.

1. [Firebase Console](https://console.firebase.google.com/)에서 프로젝트를 만들고 웹 앱을 추가합니다.
2. **Authentication → Sign-in method**에서 **이메일/비밀번호**를 사용 설정합니다. **Users**에서 앱의 교사 1명과 학생 10명의 이메일을 추가하고, 시연용 비밀번호는 Firebase에서만 설정합니다. (앱의 이메일 목록은 `index.html`의 `demoAccounts`를 참고하세요.)
3. **Realtime Database**를 만들고 데이터베이스 URL을 확인합니다. 공개 테스트 모드 대신 저장소의 최신 `database.rules.json` 전체를 붙여 넣습니다.
4. 이 프로젝트의 웹 앱 설정과 데이터베이스 URL은 `firebase-config.js`에 입력되어 있습니다.
5. HOSTING_SETUP.md의 Firebase 배포 절차를 따릅니다. GitHub에 코드를 올리는 것만으로 Firebase Hosting은 갱신되지 않습니다.

기존 계정은 유지하고 누락된 계정만 등록합니다. 학생 10명과 교사 1명이 demoState를 공유하므로 시연용 가명과 예시 이미지만 사용하세요. 커뮤니티는 학번 앞 두 자리로 반을 구분합니다.
