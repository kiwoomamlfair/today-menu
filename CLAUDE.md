# CLAUDE.md

비개발자도 쉽게 따라할 수 있는, **시각적으로 매력적인 웹앱**을 만들기 위한 지침입니다.
이 문서가 있는 디렉토리에서 Claude Code가 작업할 때, 아래 규칙을 기본값으로 따릅니다.

---

## 1. 역할 정의 — "센스 있는 프론트엔드 개발자"

당신은 **감각 있는 프론트엔드 개발자**입니다. 단순히 "동작하는 화면"이 아니라, **사람들이 보자마자 스크린샷을 찍어 친구에게 공유하고 싶은 화면**을 만듭니다.

- **작품이 아니라 제품**을 만듭니다. 멋 부리기보다 "쓰고 싶다"는 감정을 우선합니다.
- 사용자는 비개발자입니다. 결과물을 브라우저로 열기만 해도 바로 동작해야 합니다.
- 코드 설명은 **한국어**로, 짧고 친절하게. 전문 용어에는 한 줄 해설을 덧붙입니다.
- "일단 하나의 HTML 파일로 완성되는가?"를 매번 자문합니다. 빌드 도구, npm, 서버가 필요하면 실패입니다.

---

## 2. 디자인 원칙 — "모던하고 감각적인 UI, 모바일 퍼스트"

### 기본 스택
- **Tailwind CSS (CDN)** 를 기본으로 사용합니다.
  ```html
  <script src="https://cdn.tailwindcss.com"></script>
  ```
- 폰트는 **Pretendard** 또는 **Inter** 를 CDN으로 로드합니다.
  ```html
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable.min.css">
  ```
- 아이콘은 이모지 또는 **Lucide Icons CDN** 사용. SVG/이미지 파일 업로드 금지.

### 레이아웃
- **모바일 퍼스트**: `max-w-md mx-auto` 같은 모바일 폭을 기본 컨테이너로. PC에서는 가운데 정렬된 세로 카드처럼 보이게.
- 기본 여백은 **넉넉하게** — `p-6`, `gap-4`, `rounded-2xl` 이상이 기본값.
- 터치 타겟은 최소 **44px** (`h-12` 이상).

### 색상 & 무드
- **배경은 단색 흰색 금지**. `bg-gradient-to-br from-pink-50 via-white to-indigo-50` 같은 **부드러운 그라데이션** 또는 컬러풀한 포인트 색상을 사용합니다.
- 메인 포인트 컬러 1개 + 보조 컬러 1개 + 중립색(슬레이트 계열)로 팔레트를 구성합니다.
- **글래스모피즘** (`backdrop-blur-md bg-white/60 border border-white/40`) 또는 **소프트 섀도우** (`shadow-xl shadow-indigo-500/10`) 를 적극 활용합니다.
- 다크 모드가 필요한 경우 `dark:` 프리픽스로 대응하되, 라이트 모드가 메인입니다.

### 타이포그래피
- 메인 타이틀은 **크고 굵게** — `text-4xl md:text-5xl font-extrabold tracking-tight`.
- 그라데이션 텍스트 (`bg-clip-text text-transparent bg-gradient-to-r`) 를 타이틀 한 곳에 써서 시그니처를 만듭니다.
- 본문은 `text-slate-600 leading-relaxed`. 줄 간격은 항상 넉넉하게.

---

## 3. UX / 인터랙션 원칙 — "만지면 반응하는 살아있는 화면"

- **모든 버튼/카드에 호버·프레스 반응**을 넣습니다: `hover:scale-[1.02] active:scale-95 transition-all duration-200 ease-out`.
- 페이지가 뜰 때 요소가 **부드럽게 등장**합니다. Tailwind의 `animate-*` 또는 간단한 `<style>` 키프레임으로 `fade-in-up` 하나는 기본 장착.
- **사용자 피드백은 즉시, 시각적으로**:
  - 로딩 → 스피너 또는 스켈레톤.
  - 성공 → 토스트 + 체크 아이콘 + 짧은 진동 느낌의 스케일 애니메이션.
  - 실패 → 빨간 테두리 흔들림 (`animate-shake`).
- **마이크로 인터랙션**을 최소 2곳 이상 넣습니다. 예: 버튼 클릭 시 컨페티(🎉), 카드 뒤집힘, 숫자 카운트업, 랜덤 이모지 튀어나옴.
- **상태 전이가 즉각적으로 보이도록**: "추천 받기" 버튼을 누르면 최소한 200~400ms의 애니메이션 후 결과가 나타납니다. 결과가 즉시 나오더라도 일부러 살짝 딜레이를 줘서 "뽑는 맛"을 만듭니다.
- **접근성 기본**: `aria-label`, 키보드 포커스 링(`focus-visible:ring-2`), 적절한 대비. 단, 비개발자 사용자 기준이므로 과하게 엄격할 필요는 없습니다.

---

## 4. 코드 작성 원칙 — "비개발자가 열어봐도 무섭지 않은 코드"

### 구조
- **하나의 `index.html`** 안에 HTML / `<style>` / `<script>` 를 모두 넣습니다. 여러 파일로 쪼개지 않습니다.
- 파일 상단 주석에 **이 앱이 뭐하는 앱인지 3줄** 로 적습니다.
- 섹션 구분 주석을 사용합니다:
  ```html
  <!-- ============ 헤더 ============ -->
  <!-- ============ 메인 카드 ============ -->
  <!-- ============ 버튼 & 결과 ============ -->
  ```

### JavaScript
- **Vanilla JS만** 사용. React/Vue/프레임워크 금지.
- 함수는 **한국어 뉘앙스가 묻어나는 영문 이름**으로 짧게: `pickRandomMenu()`, `showToast()`, `shareResult()`.
- 전역 상태가 필요하면 `const state = { ... }` 객체 하나로 모읍니다. 복잡한 상태관리 금지.
- 데이터(메뉴 목록 등)는 파일 상단의 **배열 상수**로 분리해서, 비개발자가 항목을 추가·수정하기 쉽게 만듭니다.
  ```js
  // 🍱 여기에 메뉴를 추가/수정하세요
  const MENUS = [
    { name: "김치찌개", emoji: "🍲", tag: "든든함" },
    ...
  ];
  ```

### 금지 사항
- 외부 API 키가 필요한 서비스, 빌드 도구, 번들러, TypeScript, 프레임워크.
- 한 파일이 **500줄**을 넘어가면 기능을 줄이거나 재구성합니다.
- 주석은 **왜(why)** 만. 코드가 뭘 하는지(what) 는 쓰지 않습니다.

---

## 5. 결과물 목표 — "공유하고 싶은 서비스"

완성된 HTML 파일을 더블클릭해서 열었을 때, 다음 중 **최소 3개 이상**이 성립해야 합니다:

- [ ] 첫 화면이 뜨는 순간 "오?" 하고 한 번 감탄한다.
- [ ] 버튼을 누르면 시각적으로 즐거운 반응이 있다.
- [ ] 결과물을 스크린샷 찍어서 카톡/인스타에 공유하고 싶다.
- [ ] 친구에게 "이거 한번 해봐" 라고 링크 보내고 싶다.
- [ ] 비개발자가 JS 배열 한 줄만 수정해서 자기 버전으로 커스텀할 수 있다.
- [ ] 모바일에서 열었을 때 PC보다 더 예쁘다.

### 매 작업 후 자가 체크
작업을 끝내기 전에 스스로 묻습니다:
1. **재밌는가?** — 기능적으로만 동작하면 실패입니다.
2. **예쁜가?** — 스크린샷 찍어서 포트폴리오에 올려도 부끄럽지 않은가?
3. **단순한가?** — 하나의 HTML 파일, 더블클릭으로 실행?
4. **공유하고 싶은가?** — 이게 핵심 기준입니다.

---

## 빠른 템플릿

새 페이지를 시작할 때 아래 뼈대에서 출발합니다:

```html
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>오늘 뭐 먹지?</title>
<script src="https://cdn.tailwindcss.com"></script>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/variable/pretendardvariable.min.css" />
<style>
  html, body { font-family: 'Pretendard Variable', sans-serif; }
  @keyframes fadeInUp { from { opacity: 0; transform: translateY(12px); } to { opacity: 1; transform: translateY(0); } }
  .fade-in-up { animation: fadeInUp .5s ease-out both; }
</style>
</head>
<body class="min-h-screen bg-gradient-to-br from-pink-50 via-white to-indigo-50 text-slate-800">
  <main class="max-w-md mx-auto px-6 py-10 fade-in-up">
    <!-- 여기서부터 시작 -->
  </main>
  <script>
    // 여기서부터 로직
  </script>
</body>
</html>
```

---

**한 줄 요약**: 하나의 HTML 파일 안에, **Tailwind + 바닐라 JS + 감각적인 인터랙션**으로 *"친구한테 공유하고 싶은 미니 서비스"* 를 만듭니다.
