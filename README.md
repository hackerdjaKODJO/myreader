# MyReader 랜딩 페이지

마이 리더(MyReader) 안드로이드 앱의 무료 소개 페이지입니다. 빌드 도구 없이 **정적 파일 그대로** 올리면 되는 단일 HTML 페이지이고, 영어가 기본이며 우측 상단 **EN / KO** 버튼으로 한국어로 바뀝니다.

- 앱: 마이 리더 (MyReader) · `com.myreader.reader`
- Google Play: <https://play.google.com/store/apps/details?id=com.myreader.reader>
- 개발자: Jarry Jeon · jjwwww76@gmail.com

## 0. 라이브 주소 (2026-12-04 배포)

**https://hackerdjakodjo.github.io/myreader/**

- 저장소: <https://github.com/hackerdjaKODJO/myreader> (공개) · 브랜치 `main` / root 그대로 배포 (GitHub Actions 빌드 없음)
- GitHub Pages 설정: Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)`
- 배포 후 canonical·og:image·twitter:image·og:url을 이 주소 기준 절대 URL로 채워 두었습니다. 주소가 바뀌면(`myreader.app` 연결 등) `index.html` 상단의 네 곳과 JSON-LD `url`을 함께 바꿔야 합니다.

---

## 1. 파일 구성

```
myreader-landing/
├── index.html              # 페이지 전체 (HTML + CSS + JS 한 파일, 외부 라이브러리 없음)
├── README.md               # 이 문서
└── assets/
    ├── icon_myreader.png   # 앱 아이콘 512×512 (파비콘·애플 터치 아이콘으로도 사용)
    ├── favicon.png         # 64×64 파비콘
    ├── og-image.png        # 1200×630 공유 미리보기 이미지 (OG/Twitter 카드)
    ├── screenshot_01.png … 07.png   # 원본 스크린샷 1080×1920
    ├── screenshot_01.webp … 07.webp # 같은 화면의 WebP (약 20~75KB, 실제로는 이쪽이 먼저 로드됨)
    ├── screenshot_en_01.png/.webp  # 영문 UI 스크린샷 — 읽기 화면(하이라이트)
    ├── screenshot_en_02.png/.webp  # 영문 UI — 31개 언어 낭독 설정
    ├── screenshot_en_03.png/.webp  # 영문 UI — 번역 자막·번역 음성·선택 텍스트 번역
    ├── screenshot_en_04.png/.webp  # 영문 UI — 독서 AI(북 채팅)
    ├── voice_settings_01.png/.webp  # Voice settings — 31개 언어 오프라인 음성 (영문 UI, 2026-12-04 새 캐처)
    └── voice_settings_02.png/.webp  # Voice settings — 번역 자막·번역 음성·독서 옵션 (영문 UI, 2026-12-04 새 캐처)
```

- **필요한 파일은 `index.html`과 `assets/` 폴더뿐입니다.** 둘을 그대로 올리면 됩니다.
- 폰트는 시스템 폰트를 쓰고(외부 폰트 요청 없음), 스크립트·CSS·이미지 모두 로컬 파일이라 **오프라인에서도 페이지가 그대로 보입니다.**

## 2. 미리 보기

`index.html`을 브라우저로 열기만 하면 됩니다. (서버 불필요 — `file://`로 열어도 동작합니다.)

```bash
# 폴더 안에서
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000
```

## 3. 무료 호스팅에 올리기

어느 쪽이든 **뿌리(root)에 `index.html`이 오도록** 올리면 됩니다.

### GitHub Pages
1. 새 저장소를 만듭니다(공개 저장소여야 무료).
2. `index.html`, `assets/`, `README.md`를 저장소 최상위에 올립니다.
3. 저장소 → **Settings → Pages → Source: Deploy from a branch → Branch: `main`, 폴더: `/ (root)`** → Save.
4. 1~2분 뒤 `https://<계정>.github.io/<저장소>/` 에서 열립니다.

### Cloudflare Pages (가입만 하면 무료, 대역폭 무제한)
1. Cloudflare 대시보드 → **Workers & Pages → Create → Pages → Upload assets**.
2. `myreader-landing` 폴더를 통째로 끌어다 놓고 Deploy.
3. `https://<프로젝트>.pages.dev` 주소가 나옵니다. (Git 연동을 쓰면 푸시할 때마다 자동 배포)

### Vercel
1. <https://vercel.com/new> → 프로젝트 가져오기 또는 **폴더 드래그 앤 드롭**.
2. Framework Preset: **Other**, Build Command 없음, Output Directory: `.` (또는 비움)
3. `https://<프로젝트>.vercel.app` 주소가 나옵니다.

> **SaaSHub 주의:** 이전 조사에서 SaaSHub은 `play.google.com` 주소와 `github.io`·`vercel.app` 같은 무료 서브도메인을 거부했습니다. 디렉터리 제출용으로 쓰려면 `myreader.app` 같은 **실제 도메인**을 연결하고 그 도메인 이메일 주소를 함께 두는 편이 안전합니다. 도메인을 붙이면 `index.html`의 주석 처리된 canonical 링크도 함께 채워 주세요.
>
> **참고:** 이 페이지는 Cloudflare Pages·Vercel의 무료 서브도메인에서도 잘 동작합니다. 다만 그 주소는 "공식 홈페이지"로 쓰기엔 약하니, 앱 소개 링크로 돌릴 때는 도메인 연결을 권합니다.

## 4. 런칭 배지 넣기 (Fazier · TinyLaunch · OpenHunts · Product Hunt)

`index.html` 맨 아래 푸터에 `<!-- Launch badges placeholder -->` 주석 구역이 준비되어 있습니다. 배지를 받으면:

1. 이미지 파일을 `assets/badges/` 폴더에 넣습니다(예: `fazier.svg`).
2. 푸터의 주석 안 예시처럼 `<a><img></a>` 한 줄씩 추가합니다. 컨테이너(`.launch-badges`)는 이미 가운데 정렬·간격·높이(48px)가 잡혀 있고, **비어 있으면 자동으로 숨겨집니다.**

```html
<div class="launch-badges" id="launch-badges" aria-label="Launch badges">
  <a href="https://fazier.com/launches/myreader" rel="noopener" target="_blank">
    <img src="assets/badges/fazier.svg" alt="Featured on Fazier" height="48" loading="lazy">
  </a>
</div>
```

배지 링크는 각 사이트가 준 **런치 페이지 주소**로 걸어야 역링크 조건을 만족합니다. 배지가 여러 개면 나란히 정렬됩니다.

## 4-B. 낭독·번역 섹션 (`#voice`)

첫 화면 아래 `#voice` 섹션이 31개 언어 오프라인 낭독, 실시간 번역 자막(말투·자막 크기), 번역 음성 낭독, 선택 텍스트 즉시 번역, 독서 옵션(백그라운드·하이라이트·책장 넘김 소리·배경음악)을 모아 보여 줍니다. 오른쪽 폰 두 대는 `assets/voice_settings_01·02` 스크린샷이고, 캡션에 영문 UI임을 적어 두었습니다. 앱 화면이 바뀌면 같은 파일 이름으로 교체하면 됩니다.

## 5. 문구 수정하는 법

영어는 **HTML 본문에 그대로** 들어 있고, 같은 문장이 스크립트의 `I18N.en`에도 한 번 더 있습니다. 한국어는 `I18N.ko`에만 있습니다.

- **영어 문구를 바꿀 때**: 본문과 `I18N.en`의 같은 키를 **둘 다** 고쳐야 토글 후에도 유지됩니다.
- **한국어 문구를 바꿀 때**: `I18N.ko`만 고치면 됩니다.
- 새 요소를 추가할 때는 `data-i18n="키"`를 붙이고 두 사전에 키를 넣으면 토글이 자동 적용됩니다. (`data-i18n-html`은 `<br>`·`<em>` 같은 태그가 필요할 때, `data-i18n-alt`는 이미지 대체텍스트, `data-i18n-aria`는 `aria-label`용)
- 언어 선택은 `localStorage`(`myreader-lang`)에 저장되어 다음 방문에도 유지됩니다. 기본값은 영어입니다.

## 6. 페이지에 넣지 않은 것 (의도적)

- 다운로드 수·평점·수상·사용자 후기 — 확인되지 않은 수치라 넣지 않았습니다.
- iOS 지원 — iOS 판은 없습니다. (App Store의 비슷한 이름 앱은 다른 회사 제품)
- 가격·회사 정보·SNS 링크 — 존재하지 않는 항목은 비워 두었습니다.

앱의 한계(오피스/한글 레이아웃 근사 렌더링, DRM EPUB·구 .doc/.ppt 미지원, arm64 전용)는 "알아두실 점" 섹션에 그대로 적어 두었습니다. 이 부분은 지우기보다 유지하는 편이 리뷰·문의 부담을 줄여 줍니다.

## 7. 접근성·성능 메모

- `prefers-reduced-motion`을 존중합니다(움직임 최소화 설정 시 애니메이션 꺼짐).
- 스크린샷은 WebP를 먼저 쓰고 PNG로 폴백합니다. 첫 화면 이미지는 미리 로드, 나머지는 지연 로드입니다.
- 스크린샷 캐러셀은 손가락 스와이프(스크롤 스냅)와 화살표 버튼을 모두 지원합니다.
- 외부 요청이 0건이라 첫 로딩이 빠르고, 오프라인에서도 레이아웃이 깨지지 않습니다.
