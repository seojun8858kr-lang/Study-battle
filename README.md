# Study Battle

친구와 공부 시간을 공유하는 Firebase 기반 웹앱입니다. 디자인은 라이트 테마이며 Google 로그인, 초대 코드 방, 실시간 순위, 누적 시간, 최근 7일 통계, 응원 메시지를 포함합니다.

## 1. Firebase 프로젝트 연결

1. https://console.firebase.google.com/ 에서 새 프로젝트를 만듭니다.
2. 프로젝트 설정 → 앱 추가 → 웹 앱을 등록합니다.
3. 표시된 Firebase 웹 설정값을 `index.html`의 `firebaseConfig`에 입력합니다.
4. Firebase Console → Authentication → 시작하기 → 로그인 방법에서 **Google**을 사용 설정합니다.
5. Authentication → Settings → 승인된 도메인에 배포할 도메인을 추가합니다. 로컬 테스트는 `localhost`를 추가하세요.
6. Firestore Database를 만들고 `firestore.rules` 내용을 Firestore 규칙 탭에 게시합니다.

## 2. 실행

브라우저에서 `index.html`을 직접 여는 대신 로컬 웹 서버로 실행하는 것을 권장합니다.

Python이 설치되어 있다면 이 폴더에서:

```bash
python -m http.server 8000
```

그 다음 `http://localhost:8000`으로 접속합니다.

## 3. 배포

Firebase Hosting을 사용할 수 있습니다.

```bash
npm install -g firebase-tools
firebase login
firebase init hosting
firebase deploy
```

초기화 시 현재 폴더를 공개 디렉터리로 선택하고 단일 페이지 앱 설정은 `No`를 선택해도 됩니다. 생성된 `firebase.json`의 public 경로가 이 `index.html`이 있는 폴더를 가리키는지 확인하세요.

## 동작 및 제한

- Google 로그인 세션은 브라우저 로컬 지속성으로 유지됩니다.
- 방 코드는 6자리 영문·숫자 코드이며, 로그인한 사용자가 코드를 입력해 참여합니다.
- 공부 시간은 5초 단위로 Firestore에 저장됩니다. 탭 숨김 또는 창 포커스 해제 시 타이머를 정지하고 남은 시간을 저장합니다.
- 브라우저나 기기가 갑자기 종료되거나 네트워크가 끊기면 마지막 저장 이후 최대 약 5초의 기록이 누락될 수 있습니다.
- 브라우저는 사용자가 실제로 공부 중인지 완벽하게 판별할 수 없습니다. 창 포커스/탭 활성화 상태를 기준으로 정지합니다.
- 통계는 최근 7일간 본인의 공부 기록을 보여줍니다.
- 현재 예제 규칙은 초대 코드로 방을 찾을 수 있도록 로그인 사용자에게 방 문서 읽기를 허용합니다. 더 높은 수준의 개인정보 보호가 필요하면 Callable Cloud Function 등을 이용해 방 코드 검증을 서버에서 처리하도록 개선하세요.
- 실제 친구와 함께 쓰기 전에는 Firestore 규칙을 배포하고 별도 테스트 계정으로 방 생성/입장/기록/메시지를 확인하세요.
