# 잭팟랩 로또 실수령액 계산기 & 번호 조합기

로또 당첨금 **세금·실수령액 계산기**와 **번호 5게임 생성기**를 한 장에 담은 무료 웹툴입니다.
도메인 구매 없이 **0원 호스팅**(GitHub Pages / Cloudflare Pages)에 그대로 올려 트래픽 테스트를 할 수 있게 만들었습니다.

- 서비스명: **잭팟랩 로또 실수령액 계산기 & 번호 조합기**
- 파일: `index.html` (단일 파일, **외부 CDN·폰트·라이브러리 의존 0**), `og-image.png`, `README.md`
- 동작: 인터넷 없이 파일을 더블클릭해도 100% 동작합니다. (모든 계산·생성은 브라우저 안에서만)

---

## 1. 파일 구성

| 파일 | 설명 |
| --- | --- |
| `index.html` | 서비스 본체. HTML + CSS + JS가 한 파일에 들어 있습니다. |
| `og-image.png` | 카카오톡·네이버·SNS 공유 시 뜨는 1200×630 미리보기 이미지 |
| `README.md` | 이 문서 (배포·수정 안내) |

### 구현된 기능

1. **실수령액(세금) 계산기**
   - 당첨금 직접 입력(콤마 자동) 또는 프리셋(1등 20억·15억·10억, 2등 5천만, 3등 150만, 3억 경계)
   - 2026년 현행 기준 적용: **200만원 이하 비과세 / 200만원 초과~3억원 이하 22% / 3억원 초과분 33%**
   - 실수령액·원천징수 세액·실효세율 + **구간별 상세 내역 표**(과세금액·소득세·지방소득세·세액 합계)
   - 200만원을 살짝 넘겨 오히려 손해인 구간(2,000,001~2,564,102원) 자동 경고
2. **로또 번호 생성기 (5게임)**
   - 1~45 번호판에서 **고정수(최대 5개)·제외수** 선택 → 5게임 동시 생성
   - 동행복권 공식 색상(1~10 노랑 / 11~20 파랑 / 21~30 빨강 / 31~40 회색 / 41~45 초록), 고정수는 금색 링으로 표시
   - 게임별 복사 + 전체 복사(고정수·제외수·날짜 포함), 클립보드 미지원 환경은 자동 폴백
3. **수익화·유입 자리**
   - AdSense 슬롯 2곳(상단·본문 중간) — 지금은 점선 placeholder
   - 잭팟랩 유튜브 / 네이버 카페 유입 배너
4. **SEO·공유**
   - title·description·keywords, canonical, OG·Twitter 카드, `WebApplication` + `FAQPage` 구조화 데이터(JSON-LD)
   - 모바일 반응형(360px~), 다크 네이비 + 골드 테마, 접근성(aria-live 결과 알림)

---

## 2. 로컬에서 확인하기

가장 간단한 방법은 `index.html`을 브라우저로 여는 것입니다(파일 더블클릭). 외부 의존이 없어 그대로 동작합니다.

로컬 서버로 확인하려면 이 폴더에서:

```bash
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 접속
```

---

## 3. GitHub Pages로 배포 (약 1분, 무료)

> **현재 배포 상태**: 이 저장소(`bbaco0623-netizen/lotto-calc`)는 GitHub Pages **main / (root)** 로 배포되어 있고, 주소는 <https://bbaco0623-netizen.github.io/lotto-calc/> 입니다. `main` 브랜치에 push하면 1분 안에 자동으로 다시 배포됩니다. 아래 1~5는 다른 저장소에 새로 올릴 때의 절차입니다.

1. GitHub에서 **New repository** → 이름 예: `lotto-calculator` → **Public** 선택 → Create.
   (무료 계정은 Public 저장소에서만 Pages를 쓸 수 있습니다.)
2. 저장소 화면에서 **Add file → Upload files** 로 `index.html`, `og-image.png`, `README.md` 3개를 끌어다 놓고 **Commit**.
3. **Settings → Pages** → *Build and deployment* 의 Source를 **Deploy from a branch** 로.
4. Branch를 **main**, 폴더를 **/ (root)** 로 두고 **Save**.
5. 1~2분 뒤 `https://<깃허브아이디>.github.io/lotto-calculator/` 에서 열립니다.

> 주소가 `아이디.github.io` 루트가 아니라 `.../lotto-calculator/` 하위 경로여도 모든 기능이 그대로 동작합니다(상대경로·인라인 자원만 사용).

---

## 4. Cloudflare Pages로 배포 (약 1분, 무료·HTTPS·속도 유리)

1. <https://dash.cloudflare.com> 로그인 → **Workers & Pages → Create application → Pages → Upload assets**.
2. 프로젝트 이름 입력(예: `jackpotlab-lotto`) → **Create project**.
3. 이 폴더(`webtool-lotto-tax`)의 파일 3개를 그대로 끌어다 놓고 **Deploy site**.
4. `https://jackpotlab-lotto.pages.dev` 처럼 바로 주소가 나옵니다. 이후 파일을 고치면 같은 화면에서 다시 업로드하면 됩니다.
5. 나중에 산 도메인을 붙이려면 프로젝트 → **Custom domains → Set up a domain**.

> 무료 플랜으로 대역폭·요청 수 제한 없이 쓸 수 있어, 트래픽 테스트용으로는 Cloudflare Pages가 더 편합니다.

---

## 5. 배포 주소 (지금은 반영 완료)

`index.html` 안의 주소 5곳은 현재 배포 주소인 `https://bbaco0623-netizen.github.io/lotto-calc/` 로 이미 바뀌어 있습니다. 주소를 옮기거나 도메인을 붙일 때는 아래 5곳을 새 주소로 바꿔 주세요.

```html
<link rel="canonical" href="https://bbaco0623-netizen.github.io/lotto-calc/">          <!-- 1. 실제 주소 -->
<meta property="og:url" content="https://bbaco0623-netizen.github.io/lotto-calc/">      <!-- 2. 실제 주소 -->
<meta property="og:image" content="https://bbaco0623-netizen.github.io/lotto-calc/og-image.png"> <!-- 3. 실제 주소 + 이미지 경로 -->
<meta name="twitter:image" content="https://bbaco0623-netizen.github.io/lotto-calc/og-image.png">
<script type="application/ld+json"> … "url": …                                          <!-- 4. 구조화 데이터 url -->
```

OG 이미지는 **절대 주소**여야 카카오톡·네이버 미리보기에 뜹니다. 배포 후에는
[카카오 디벨로퍼스 OG 캐시 삭제](https://developers.kakao.com/tool/clear/og)나 네이버 OG 재수집으로 한 번 갱신해 주세요.

---

## 6. 애드센스 붙이기

`index.html` 안에 광고 자리가 두 곳 있습니다. `<!-- 광고 슬롯 1 -->`, `<!-- 광고 슬롯 2 -->` 주석을 찾아 아래처럼 바꾸면 됩니다.

```html
<!-- 기존 -->
<aside class="ad-slot" aria-label="광고 영역">광고 영역 · AD</aside>

<!-- 교체 후 (예시) -->
<ins class="adsbygoogle" style="display:block"
     data-ad-client="ca-pub-0000000000000000"
     data-ad-slot="0000000000"
     data-ad-format="auto" data-full-width-responsive="true"></ins>
<script>(adsbygoogle = window.adsbygoogle || []).push({});</script>
```

그리고 `</head>` 바로 위에 애드센스 공통 스크립트를 한 번 넣습니다.

```html
<script async src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-0000000000000000" crossorigin="anonymous"></script>
```

> **주의**: 애드센스는 사이트 검토를 거칩니다. `github.io`·`pages.dev` 같은 공용 하위 도메인은 승인이 까다로울 수 있으니, 수익화가 목적이면 1년에 1~2만원대 `.com`/`.kr` 도메인을 사서 붙이는 편이 안전합니다. 승인 전에는 슬롯을 지우지 말고 그대로 두면 됩니다(점선 박스로만 보입니다).
> 광고를 넣어도 Core Web Vitals에 영향을 주지 않도록 스크립트는 `async`로 유지하세요.

---

## 7. 자주 고칠 만한 곳

| 바꾸고 싶은 것 | 위치 |
| --- | --- |
| 유튜브·카페 링크 | `href="https://www.youtube.com/channel/UCEm8pHzZnHUSIGylXt2WNNg"`, `href="https://cafe.naver.com/holicmuz"` (배너·푸터) |
| 프리셋 금액/문구 | `.presets` 안의 `<button data-value="...">` (값은 원 단위) |
| 색상 테마 | `:root` 의 `--brand`, `--gold`, `--navy` |
| 로또 공 색 | `:root` 의 `--ball-y`, `--ball-b`, `--ball-r`, `--ball-g`, `--ball-gr` |
| 세율 (법이 바뀌면) | 스크립트 상단 `FREE_LIMIT`, `CAP`, `INCOME_LOW`, `INCOME_HIGH`, `LOCAL_RATE` |
| 상단 3줄 소개 문구 | `<div class="chips">` |
| 공유 이미지 | `og-image.png` 교체(1200×630) + `og:image` 주소 |

세율을 바꿀 때는 `index.html` 안의 안내 표(“자주 찾는 금액 실수령액”)와 FAQ 문구도 함께 손봐 주세요. 숫자가 서로 어긋나면 신뢰도가 떨어집니다.

---

## 8. 계산 근거 (검증 완료)

| 당첨금 | 세금 | 실수령액 | 실효세율 |
| --- | --- | --- | --- |
| 20억원 | 6억 2,700만원 | 13억 7,300만원 | 31.35% |
| 15억원 | 4억 6,200만원 | 10억 3,800만원 | 30.80% |
| 10억원 | 2억 9,700만원 | 7억 300만원 | 29.70% |
| 5억원 | 1억 3,200만원 | 3억 6,800만원 | 26.40% |
| 3억원 | 6,600만원 | 2억 3,400만원 | 22.00% |
| 5천만원 | 1,100만원 | 3,900만원 | 22.00% |
| 200만원 | 0원 | 200만원 | 비과세 |
| 201만원 | 44만 2,200원 | 156만 7,800원 | 22.00% |

- 근거: 소득세법 제129조 제1항 제6호(3억원 초과분 30%, 그 밖의 기타소득 20%), 같은 법 제84조 제2호(과세최저한 200만원), 지방세법 제103조의13(소득세의 10%).
- 200만원은 **공제가 아니라 문턱**입니다. 1원이라도 넘으면 당첨금 전액이 과세 대상이 됩니다.
- 복권 당첨금은 **분리과세**라 다음 해 5월 종합소득세에 합산되지 않습니다.

### 검증 방법

Python + QuickJS로 `index.html`의 실제 스크립트를 DOM 셰임 위에서 실행해 35개 항목을 자동 검사했습니다(세금 계산과 경계값, 프리셋 버튼, 입력 콤마 처리, 고정수·제외수 반영, 게임 중복·정렬·범위, 복사 텍스트). esprima 파싱으로 문법 오류 0건, HTML 태그 짝·CSS 중괄호 균형도 확인했습니다.

---

## 9. 유의 사항

- 이 계산기는 **참고용**입니다. 실제 세액은 지급 절차와 세법 개정에 따라 달라질 수 있습니다.
- 본 사이트는 복권위원회·동행복권과 무관한 개인 사이트이며, 개인정보를 수집하지 않습니다.
- 입력값은 어디에도 저장·전송되지 않습니다(서버 없음, 쿠키 없음).
- 만 19세 미만은 복권을 구매할 수 없습니다.
