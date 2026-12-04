# 크럼블 노트 (Crumble Note)

쿠키런: 크럼블 이용자를 위한 비공식 한국어 팬 사이트입니다. 쿠키·펫 도감, 덱 빌더, 시너지 분석, 계산기, 갤러리와 덱 공유 기능을 제공합니다. 데브시스터즈와 제휴·운영 관계가 없습니다.

## 현재 데이터 기준

- 재확인일: 2026-12-04
- 사이트 데이터 버전: v1.7 (한국어 업데이트 안내 기준 2026-11-19)
- 쿠키 도감: 90종
- 펫 도감: 63종
- 공식 Google Play 페이지의 최신 공개 업데이트 항목과 공식 게임 소개 페이지를 교차 확인했습니다.
- 확인되지 않은 쿠폰 코드는 표시하지 않습니다.
- 게임 내에서 확인되지 않은 수치와 효과는 추정 또는 미확인으로 구분합니다. 실제 게임 표기가 항상 우선합니다.

## 공식 이미지 및 출처

- 공식 게임 홈페이지: https://cookieruncrumble.com/ko
- 데브시스터즈 공식 출시 안내: https://www.devsisters.com/stories/news/CC-global-launch
- Google Play 공식 게임 페이지: https://play.google.com/store/apps/details?id=com.devsisters.cc&hl=ko
- 공식 네이버 카페: https://cafe.naver.com/ccrumble
- 공식 유튜브: https://www.youtube.com/@CookieRunCrumble

사이트에 사용한 공식 로고와 게임 일러스트의 저작권은 데브시스터즈에 있습니다. 크럼블 노트는 비공식 팬 프로젝트입니다.

## 주요 기능

1. 쿠키·펫 도감: 원소, 역할, 시너지, 효과 조회
2. 커뮤니티 갤러리: 글, 사진, 댓글, 추천·비추천, 조회수, 정렬
3. 덱 공유: 콘텐츠별 덱 공유 및 빌더 불러오기
4. 라인업 빌더: 쿠키 12칸과 펫 3칸 편성 및 시너지 분석
5. 성장 센터: 보유 현황, 체크리스트, 계산 도구
6. 쿠폰 안내: 공식 출처에서 확인된 코드만 표시하며, 미검증 코드는 노출하지 않음

## 기술 구성

- 정적 HTML 사이트, Vercel 배포
- Firebase Authentication: 이메일 입력 없는 아이디 로그인. 아이디를 Firebase Auth의 내부 이메일 별칭으로 변환해 사용합니다.
- Cloud Firestore: 갤러리, 덱, 댓글, 투표 저장 및 실시간 동기화
- 사진: 브라우저에서 WebP로 압축해 Firestore 문서에 저장합니다. Firebase Storage는 현재 연결하지 않았습니다. 사진은 최대 3장, 장당 200KB 수준으로 제한합니다.

## 보안 상태와 남은 작업

- Firestore 읽기는 공개 게시판을 위해 허용하고, 쓰기는 인증된 사용자에게만 허용합니다.
- `firestore.rules`는 게시글·댓글·투표의 소유자, 문서 ID, 필드, 길이, 사진 크기를 검증합니다.
- 게시글 이미지 렌더링은 허용된 이미지 형식·HTTPS 주소만 통과시키며, 이미지 첨부는 JPG/PNG/WEBP만 처리합니다.
- Vercel 응답 헤더에는 CSP, HSTS, X-Content-Type-Options, Referrer-Policy, X-Frame-Options 및 Permissions-Policy가 적용됩니다.
- Firebase 웹 설정의 API key는 브라우저에서 사용하는 공개 식별자이며 관리자 비밀 키가 아닙니다. Firebase 서비스 계정 키나 관리자 비밀 값은 프런트엔드 또는 GitHub에 절대 넣지 않습니다.
- Firebase App Check는 아직 등록·강제 적용되지 않았습니다. Firebase 콘솔에서 웹용 reCAPTCHA 기반 App Check를 설정하고 Firestore에 적용하는 후속 작업이 필요합니다.
- Firestore 규칙 파일을 수정한 뒤에는 Firebase Console의 Firestore Rules에 내용을 반영하고 **게시(Publish)** 해야 실제 서비스에 적용됩니다. GitHub에 파일만 올리는 것으로는 Firebase 규칙이 자동 변경되지 않습니다.
- 공개 게시판이므로 이름, 연락처, 학교, 비밀번호 등 개인정보를 게시하지 마세요. 아이디와 비밀번호는 다른 서비스와 다르게 설정하고 안전하게 보관하세요.
- 보안은 완전무결하다고 보장할 수 없습니다. App Check 적용, 규칙 테스트, 로그 모니터링을 지속해야 합니다.

## 실행 및 배포

빌드 과정이 필요 없는 정적 HTML 사이트입니다. 기본 파일은 `index.html`이며, GitHub main 브랜치 변경은 연결된 Vercel 프로젝트로 배포됩니다.
