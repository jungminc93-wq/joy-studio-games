# 조이스튜디오 퍼즐 3종 — PWA 웹 패키지

톡톡 2048 · 10 만들기 · 블럭 팡 1010을 **정적 웹 사이트 + 설치형 앱(PWA)** 으로 올리기 위해 묶은 폴더입니다.
서버 코드가 없고, 모든 파일이 이 폴더 안에만 있습니다(외부 글꼴·스크립트 요청 0건).

## 폴더 구성

```
pwa-games/
├── index.html                 랜딩 페이지(게임 3종으로 이어짐)
├── privacy/index.html         개인정보처리방침(한국어·영어 병기)
├── fonts/
│   ├── fonts.css              @font-face 정의
│   ├── jua-subset.woff2       화면에 쓰인 글자만 남긴 Jua 서브셋(약 68KB)
│   └── OFL.txt                Jua 글꼴 라이선스(SIL OFL 1.1)
├── toktok-2048/
│   ├── index.html             게임 본체(미니앱 원본 + PWA 연결)
│   ├── manifest.json          앱 이름·색·아이콘·스크린샷
│   ├── sw.js                  오프라인 캐시 서비스 워커
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── icon-maskable-512.png  안드로이드 적응형 아이콘용(여백 확보)
│   └── screenshot-1.png       스토어/설치 화면용 스크린샷(1170×2532)
├── make-ten/                  같은 구성
└── block-1010/                같은 구성
```

## 로컬에서 확인하기

서비스 워커와 매니페스트는 `file://` 에서 동작하지 않습니다. 폴더를 HTTP로 열어 주세요.

```bash
cd pwa-games
python3 -m http.server 8080
# 브라우저에서 http://localhost:8080/ 열기
```

## GitHub Pages에 올리기

1. 이 폴더의 내용을 저장소 루트에 그대로 올립니다(폴더째가 아니라 **안의 파일들**).
2. 저장소 **Settings → Pages → Source: Deploy from a branch → main / (root)** 를 고릅니다.
3. 1~2분 뒤 `https://<아이디>.github.io/<저장소>/` 에서 열립니다.
   - 게임 주소는 `https://<아이디>.github.io/<저장소>/toktok-2048/` 처럼 됩니다.
   - `.nojekyll` 파일이 들어 있어 Jekyll 처리를 건너뜁니다.

## Cloudflare Pages에 올리기

1. **Workers & Pages → Create → Pages → Connect to Git**(또는 직접 업로드)을 고릅니다.
2. 빌드 명령은 비워 두고, **출력 디렉터리(Build output directory)** 를 `pwa-games` 로 지정합니다.
   (저장소 루트를 그대로 올린다면 `/` 로 두어도 됩니다.)
3. 배포되면 `https://<프로젝트>.pages.dev/...` 주소가 나옵니다.

두 경우 모두 **HTTPS** 주소여야 설치와 오프라인이 동작합니다.

> 게임 폴더만 따로 떼어 올리면 안 됩니다. 게임 페이지는 `../fonts/fonts.css` 로 공통 글꼴을 읽으므로,
> `pwa-games` 폴더 구조 그대로(게임 폴더 + `fonts/`) 올려야 합니다.

## Microsoft Store에 올리기(PWA)

1. 위 주소로 사이트를 먼저 공개합니다.
2. [PWABuilder](https://www.pwabuilder.com) 에 게임 주소를 넣고 **Package for stores → Windows** 를 고릅니다.
   - 매니페스트의 `name`, 아이콘 192/512, `display: standalone`, `start_url` 이 자동으로 읽힙니다.
   - 아이콘은 `any` 2종 + `maskable` 1종이 들어 있어 패키지 생성 시 경고가 없습니다.
3. 내려받은 `.msixbundle` 과 인증서 패키지를 [파트너 센터](https://partner.microsoft.com/dashboard)에 제출합니다.
   - 계정 종류·등록 비용·요건은 파트너 센터 안내를 따릅니다.
4. **게임 등급**: 스토어에 게임으로 등록할 때는 등급분류가 필요합니다.
   - 국내 사업자는 게임산업법상 **자체등급분류** 대상이며, 등급분류 신청은 게임물관리위원회 등급분류 시스템에서 합니다(무료).
   - 스토어 설문(IARC)에서 폭력성·공포·도박성·결제 요소가 없음을 그대로 체크하면 전체이용가로 분류됩니다.
   - 등록 시 **개인정보처리방침 URL** 은 `https://<도메인>/privacy/` 를 넣습니다.

## 자주 손대는 곳

- **게임 문구·화면**: `mini-apps/<게임>/index.html` 을 고친 뒤 이 폴더로 다시 복사해 옵니다.
  복사할 때는 `toktok-2048` 의 경우 시제품/광고 데모 문구를 정리하고, `<head>` 에 manifest·아이콘 링크,
  `</body>` 앞에 서비스 워커 등록 한 줄을 다시 넣어야 합니다.
- **앱 이름·색**: 각 게임의 `manifest.json`. `theme_color` 는 상태 표시줄, `background_color` 는 앱이 열릴 때의 배경입니다.
- **업데이트 반영**: `sw.js` 의 `CACHE = '<게임>-v1'` 에서 `v1` 을 `v2` 로 올리면 기존 캐시가 교체됩니다.
  올리지 않으면 이미 설치한 사용자는 예전 화면을 계속 봅니다.
- **아이콘 교체**: 512×512 PNG(모서리 둥글게, 여백 12% 이상)를 만들고 같은 이름으로 덮어씁니다.
  `icon-maskable-512.png` 는 배경을 꽉 채우고 내용을 가운데 80% 안에 둔 버전입니다.
- **스크린샷**: 390×844 화면을 3배로 찍은 1170×2532 PNG입니다. 스토어 목록에도 같은 파일을 쓸 수 있습니다.

## 검증 결과(로컬 HTTP 서버 + Chromium)

- 세 게임 모두 콘솔 에러 0건, 페이지 에러 0건, 실패한 요청 0건, 외부 도메인 요청 0건
- `manifest.json` 200 · JSON 유효 · 아이콘 3종과 스크린샷 모두 200
- 서비스 워커 등록·활성·제어 OK, 캐시 8개 항목 저장, **오프라인으로 다시 열어도 화면이 뜸**
- 랜딩 페이지 링크 4개 모두 200, 개인정보처리방침 한국어/영어 문구 확인
