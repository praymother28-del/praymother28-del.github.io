# 순천 신대 사랑의교회 홈페이지 1차 샘플

서울 대형교회 홈페이지의 일반적인 메뉴 구조(교회소개, 예배안내, 설교, 사진, 소식·주보, 새가족, 오시는 길)를 참고하되, 코드·문구·이미지는 복사하지 않고 새로 만든 오리지널 샘플입니다.

## 현재 들어간 정보

- 교회명: 순천 신대사랑의교회 (주보 표기: 신대사랑의교회)
- 담임목사: 김회진 목사
- 교육전도사: 김한나 전도사
- 교역자: 두 명
- 2026 표어: 용서, 사랑의 시작입니다
- 주일예배: 1부 오전 8:50, 2부 오전 11:00, 오후예배 오후 2:00
- 어린이예배: 주일 오전 11:00, 교회 4층
- 수요예배: 오후 7:30
- 금요기도회: 오후 8:00
- 새벽기도회: 오전 5:00 (주일은 쉽니다)
- 전화: 061-727-1009
- 주소: 순천시 해룡면 신대로 45, 3-4층
- 위 정보는 2026-12-13 주보 표지 기준입니다. 사진, 유튜브 채널은 아직 확인되지 않아 플레이스홀더로 남아 있습니다.
- 2026-12-13 주일예배 설교: "고난에 대처하는 방법" (빌립보서 1:12-21, 유튜브 링크 없음)
- 수요예배 말씀: "예수님의 비유" (본문 미표기)
- 주일오후성경공부: 창세기 강해
- 금주 교회소식 4개, 성경암송구절 야고보서 1:19-20, 12월 예배위원 안내, 주일·수요 예배순서 요약 반영
- 오시는 길에 주소 검색 방식 구글지도 임베드(output=embed, API 키 없음)와 구글 길찾기·네이버지도 버튼 반영

## 파일 구조

```text
church-website/
├── index.html              # 일반 성도용 홈페이지
├── admin/
│   ├── index.html          # 관리자 안내 페이지(로그인 화면으로 연결, 데이터 수정 기능 없음)
│   ├── decap.html          # 실제 운영용 Decap CMS 진입점
│   └── config.yml          # Decap CMS 설정(저장소/OAuth 플레이스홀더)
├── data/
│   ├── sermons.json        # 설교 데이터
│   ├── news.json           # 공지 데이터
│   └── gallery.json        # 사진 앨범 데이터
├── robots.txt              # 검색엔진 수집 안내 (도메인 플레이스홀더)
├── sitemap.xml             # 사이트맵 (도메인 플레이스홀더)
└── assets/images/          # 관리자 업로드 사진 저장 위치
```

## 로컬에서 확인하기

브라우저에서 `index.html`을 열면 일반 홈페이지를 볼 수 있습니다.
로그인 없는 데모 관리자 화면은 배포본에서 제외하고 `local-demo/admin.html`로 분리했습니다(아래 “배포 안전 조치” 참고). 로컬에서만 열어 확인하고, GitHub에는 올리지 마세요(`.gitignore`에 등록됨).

주의: localStorage 데모는 **그 브라우저에서만** 보입니다. 다른 성도에게 공유되는 실제 운영 저장이 아닙니다.

로컬 서버로 확인하려면 이 폴더에서 다음을 실행합니다.

```bash
python3 -m http.server 8000
```

그다음 브라우저에서 `http://localhost:8000`을 엽니다.

## GitHub 저장소 만들고 Pages 켜는 순서

1. GitHub에 로그인합니다.
2. 새 저장소를 만듭니다. 예: `church-website`
   - Decap CMS로 관리하려면 관리자 본인이 이 저장소에 쓰기 권한이 있어야 합니다.
   - 저장소를 공개(public)로 만들면 GitHub Pages를 무료로 쓰기 쉽습니다. 비공개 저장소의 Pages 가능 여부는 GitHub 요금제에 따라 다릅니다.
3. 이 폴더의 파일들을 저장소 루트에 올립니다.
   - `index.html`이 저장소 루트에 있어야 합니다.
   - `admin/`, `data/`, `assets/` 폴더도 함께 올립니다.
4. GitHub 저장소에서 **Settings → Pages**로 이동합니다.
5. **Build and deployment → Source**를 **Deploy from a branch**로 선택합니다.
6. Branch는 `main`, 폴더는 `/ (root)`를 선택하고 저장합니다.
7. 잠시 뒤 `https://사용자명.github.io/저장소명/` 주소로 홈페이지가 열립니다.
8. 교회 도메인을 이미 가지고 있다면 Pages 설정에서 Custom domain을 연결할 수 있습니다. 도메인 구매·DNS 설정은 별도 작업입니다.

## 관리자 로그인(Decap CMS) 연결에 필요한 것

솔직히 말씀드리면, **GitHub Pages만으로는 Decap CMS 관리자 로그인이 완성되지 않습니다.**

이유는 GitHub OAuth 로그인의 비밀키(client secret)를 정적 페이지에 넣으면 누구나 볼 수 있어 안전하지 않기 때문입니다. 실제 운영에서는 다음 중 하나가 필요합니다.

1. **OAuth 프록시/서버리스 함수**
   - GitHub OAuth App을 만들고, Cloudflare Workers·Netlify Functions·Vercel Functions 같은 작은 서버리스 함수에 client secret을 보관합니다.
   - `admin/config.yml`의 `repo`, `base_url`, `auth_endpoint`를 실제 값으로 교체합니다.
   - 운영 전 `local_backend: true`를 제거하거나 `false`로 바꿉니다.
   - 관리자 화면 주소는 `admin/decap.html`입니다. 원하면 운영 시 이 파일을 `admin/index.html`로 교체해 `/admin/`에서 바로 열리게 할 수 있습니다. 단, 그러면 localStorage 데모 화면은 사라집니다.
2. **Netlify 같은 호스팅으로 이전**
   - Decap CMS와 연동되는 인증 기능을 제공하는 호스팅을 쓰면 OAuth 프록시를 직접 만들지 않아도 되는 경우가 있습니다.
   - 이 경우 배포처가 GitHub Pages가 아니라 해당 호스팅이 됩니다.
3. **더 쉬운 관리자 경험이 필요하면 Supabase/Firebase 같은 백엔드 추가**
   - 이메일·비밀번호 로그인, 사진 업로드, 권한 관리를 더 쉽게 만들 수 있지만 설정과 운영 관리가 늘어납니다.

로그인 없이 동작하던 확인용 데모 관리자 화면은 배포본에서 분리했습니다. 자세한 내용은 아래 “배포 안전 조치”를 보세요.

## 실제 운영 전 교체할 것

- `admin/config.yml`
  - `YOUR_GITHUB_USERNAME/YOUR_CHURCH_REPOSITORY`
  - `https://YOUR_OAUTH_PROXY_DOMAIN`
  - `local_backend: true` 제거 또는 `false`
- 홈페이지 플레이스홀더
  - 담임목사 인사말과 교역자 사진
  - 교회 연혁
  - 유튜브 채널과 실제 설교 링크
  - 실제 교회 사진
  - 주보 파일과 새가족 안내 방식
  - 주차·대중교통 안내

## 데이터 반영 방식

- 로컬 데모(`local-demo/admin.html`) 입력값: localStorage에 저장되며, 홈페이지 주소 뒤에 `?demo=1`을 붙였을 때만 반영됩니다. 배포본 기본 화면은 항상 `data/*.json`을 읽습니다.
- 실제 Decap CMS 입력값: `data/sermons.json`, `data/news.json`, `data/gallery.json`과 `assets/images/`에 커밋됩니다.
- 홈페이지(`index.html`)는 localStorage 데모 값이 없을 때 `data/*.json`을 읽어 설교·공지·갤러리를 표시합니다.
- 데모 값을 지우려면 관리자 화면의 **샘플 데이터 초기화**를 누르거나 브라우저 사이트 데이터를 삭제하세요. 초기화 버튼은 샘플 값을 다시 넣으므로, 실제 운영 데이터만 보려면 브라우저 localStorage의 `churchSermons`, `churchNews`, `churchGallery` 항목을 삭제해야 합니다.

## 아직 하지 않은 것

- GitHub 저장소 생성
- GitHub Pages 배포
- 도메인 연결
- Decap OAuth 프록시 구축
- 실제 교회 사진·설교 영상 링크 입력

## 검색 노출(SEO) 준비와 배포 후 할 일

이미 넣어 둔 것:

- `index.html` 제목: `순천 신대사랑의교회 | 용서, 사랑의 시작입니다`
- description/keywords/OG(카카오톡·페이스북 공유) 태그: 주소·예배시간·담임 김회진 목사 포함
- Church 구조화 데이터(JSON-LD): 교회명, 주소, 전화, 예배시간, 교역자
- `robots.txt`, `sitemap.xml`

도메인이 아직 정해지지 않아 절대 URL은 `https://YOUR-CHURCH-DOMAIN.example/` 플레이스홀더로 두었습니다. 도메인 연결(또는 github.io 주소 확정) 시 바꿀 곳:

1. `index.html` — canonical, og:url, og:image, twitter:image, JSON-LD의 url (주석 표시 있음)
2. `robots.txt` — Sitemap 줄
3. `sitemap.xml` — loc
4. `assets/images/og-image.jpg` — 공유용 대표 이미지(1200×630 권장) 실제 파일 추가

배포 후 검색 등록 순서:

1. **구글 서치콘솔** (search.google.com/search-console)
   - 속성 추가 → URL 접두어에 홈페이지 주소 입력 → 소유권 확인(HTML 태그를 index.html head에 추가하는 방식이 쉬움)
   - 사이트맵 제출: `sitemap.xml` 주소 입력
   - URL 검사에서 메인 주소 색인 생성 요청
2. **네이버 서치어드바이저** (searchadvisor.naver.com)
   - 사이트 등록 → 소유 확인(HTML 태그 방식) → 사이트맵 제출, RSS는 없음
   - 웹 페이지 수집 요청으로 메인 주소 제출
3. **네이버 플레이스 / 스마트플레이스**
   - 교회 플레이스가 있으면 홈페이지 주소를 연결하고, 없으면 신규 등록(주소·전화·예배시간 동일하게)
   - 네이버 검색에서 교회명으로 찾을 때 플레이스가 함께 뜨는 데 중요
4. **구글 비즈니스 프로필** (business.google.com)
   - 교회 프로필 등록/소유권 확인 후 웹사이트 주소 연결, 예배시간·사진 등록
   - 구글 지도·검색 결과 오른쪽 정보 카드에 홈페이지가 연결됨

주의: 도메인을 사지 않고 `아이디.github.io/저장소명` 주소로도 위 등록은 가능합니다. 다만 주소가 길고, 나중에 도메인을 바꾸면 서치콘솔·서치어드바이저 등록과 플레이스 링크를 새 주소로 다시 해야 합니다. 검색 순위는 등록 즉시 보장되지 않고, 설교·소식이 꾸준히 쌓일수록 좋아집니다.

## 배포 안전 조치 (관리자 데모 분리)

공개 배포 시 로그인 없는 관리자 데모가 그대로 노출되지 않도록 정리했습니다.

- 기존 데모 관리자 화면(localStorage 저장, 로그인 없음)은 `local-demo/admin.html`로 옮겼습니다.
  - 이유: 서버에 저장되지는 않지만, 누구나 “관리자” 화면을 열 수 있어 성도에게 혼란을 주고, 그 브라우저에서는 홈페이지 내용이 바뀐 것처럼 보일 수 있습니다.
  - `.gitignore`에 `local-demo/`를 등록해 GitHub에 올라가지 않게 했고, 배포용 zip에도 넣지 않습니다.
- 배포본의 `admin/index.html`은 데이터 수정 기능이 없는 **안내 페이지**입니다. 실제 운영 관리자 화면인 `admin/decap.html`(Decap CMS, GitHub 로그인 필요)로 연결만 합니다.
- `admin/config.yml`의 `local_backend`를 `false`로 바꿨습니다. 로컬 시험이 필요할 때만 잠시 `true`로 바꾸고, 배포 전에는 반드시 되돌리세요.
- 홈페이지(`index.html`)는 배포본에서 항상 `data/*.json`을 읽습니다. 로컬 데모 값은 주소 뒤에 `?demo=1`을 붙였을 때만 쓰이므로, 방문자 브라우저에 남은 옛 데모 데이터가 새 설교를 가리지 않습니다.

## 피클 작업 지침 (설교 직접 업로드)

피클 AI가 네이버 밴드에서 확인한 주일예배·수요예배 설교를 이 저장소에 직접 올릴 때의 규칙입니다.

### 수정할 파일

- 설교는 **`data/sermons.json` 하나만** 수정합니다.
- 공지는 `data/news.json`, 사진 앨범은 `data/gallery.json` + `assets/images/`를 수정합니다. (요청받았을 때만)

### data/sermons.json 스키마 (실제 파일 기준)

```json
{
  "sermons": [
    {
      "category": "주일예배",
      "date": "2026-12-13",
      "scripture": "빌립보서 1:12-21",
      "title": "고난에 대처하는 방법",
      "youtube": ""
    }
  ]
}
```

| 필드 | 뜻 | 규칙 |
|---|---|---|
| `category` | 예배 분류 | `주일예배`, `수요예배`, `어린이예배`, `주일오후성경공부` 중 하나만 사용 |
| `date` | 설교 날짜 | `YYYY-MM-DD` 형식. 밴드 게시일이 아니라 **예배 날짜** |
| `scripture` | 성경 본문 | 예: `빌립보서 1:12-21`. 본문을 모르면 지어내지 말고 `본문 미표기` |
| `title` | 설교 제목 | 밴드 게시물 제목 그대로. 제목이 없으면 지어내지 말고 담당자에게 확인 |
| `youtube` | 영상 링크 | 유튜브 링크가 있을 때만 전체 URL 입력. 밴드 링크만 있으면 빈 문자열 `""`로 두고, 밴드 게시물 링크는 커밋 메시지에 적기 |

### 새 설교 추가 방법

1. 밴드에서 새 주일예배·수요예배 설교 게시물을 확인합니다.
2. `data/sermons.json`을 열어 `sermons` 배열 **맨 앞**에 새 항목을 추가합니다. (최신 설교가 먼저 보이게)
3. JSON 문법이 깨지지 않았는지 확인합니다. 쉼표 누락이 가장 흔한 실수입니다.
4. 커밋하고 푸시합니다. GitHub Pages가 자동으로 다시 배포합니다. (반영까지 보통 1~2분)
5. 배포된 홈페이지 설교 목록에 새 설교가 보이는지 확인하고, 담당자에게 제목과 날짜를 보고합니다.

### 중복 방지

- 추가 전에 `data/sermons.json`에서 **같은 날짜 + 같은 분류** 항목이 이미 있는지 확인합니다.
- 이미 있으면 새로 추가하지 말고, 제목·본문·링크 중 바뀐 것만 기존 항목에서 수정합니다.
- 같은 설교를 1부/2부로 나눠 두 번 올리지 않습니다. 주일예배 설교는 하루에 한 항목입니다.

### 커밋 메시지 예시

```text
설교 추가: 2026-12-20 주일예배 "설교 제목" (빌립보서 1:12-21)
설교 수정: 2026-12-20 수요예배 본문 추가
공지 추가: 2026-12-20 크리스마스 예배 안내
```

밴드 게시물 링크가 있으면 커밋 메시지 본문에 함께 적어 출처를 남깁니다.

### 수정하면 안 되는 파일

담당자가 따로 요청하지 않는 한 아래 파일은 건드리지 않습니다.

- `index.html` (홈페이지 본체·디자인·SEO 태그)
- `admin/` 전체 (관리자 설정, 특히 `admin/config.yml`의 저장소·OAuth 값)
- `robots.txt`, `sitemap.xml`
- `.nojekyll`, `.gitignore`
- `local-demo/` (배포 제외 폴더, GitHub에 올리지 않음)

비밀번호, 토큰, 개인 연락처 같은 비밀 정보는 어떤 파일에도 적지 않습니다.

## 배포 체크리스트

- [ ] GitHub 계정 로그인 (교회/담당자 계정 권장)
- [ ] 새 저장소 생성 (예: `church-website`, Public)
- [ ] 배포용 zip(`church-website-deploy.zip`)을 풀어 파일 전체를 저장소 루트에 업로드
  - `index.html`이 저장소 루트에 있는지 확인
  - `local-demo/` 폴더가 올라가지 않았는지 확인 (zip에 포함되지 않음)
- [ ] Settings → Pages → Source: Deploy from a branch, Branch: `main`, 폴더: `/ (root)` 저장
- [ ] `https://사용자명.github.io/저장소명/` 주소로 홈페이지가 열리는지 확인
- [ ] `/admin/` 안내 페이지와 설교 목록, 구글지도가 보이는지 확인
- [ ] SEO 플레이스홀더 교체: `YOUR-CHURCH-DOMAIN.example`를 실제 주소(github.io 주소 또는 도메인)로 교체
  - `index.html` canonical, og:url, og:image, twitter:image, JSON-LD url
  - `robots.txt` Sitemap 줄, `sitemap.xml` loc
  - `assets/images/og-image.jpg` 대표 이미지 추가
- [ ] `admin/config.yml`의 저장소 이름 교체, Decap OAuth 프록시 연결 (관리자 로그인 쓸 때만)
- [ ] 구글 서치콘솔 등록 + 사이트맵 제출
- [ ] 네이버 서치어드바이저 등록 + 사이트맵 제출
- [ ] 네이버 플레이스 / 구글 비즈니스 프로필에 홈페이지 주소 연결
- [ ] 피클에게 저장소 주소와 이 README의 “피클 작업 지침” 전달
