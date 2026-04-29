# Nextai Studio

> AI 에이전트를 활용한 현대적인 애플리케이션 개발 에이전시 소개 페이지

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/license-MIT-green?style=flat)

---

## 프로젝트 소개

**Nextai Studio**는 AI 에이전트 기반 앱 개발 에이전시의 소개용 싱글 페이지 웹사이트입니다. 바이브코딩 입문자를 대상으로, AI 에이전트를 활용해 현대적인 애플리케이션을 빠르고 효율적으로 빌드할 수 있다는 핵심 가치를 전달합니다.

- **브랜드명**: Nextai Studio
- **핵심 제안 가치**: AI 에이전트를 이용한 현대적인 애플리케이션 빌드
- **타깃**: 바이브코딩 입문자, 비개발자 창업자, 스타트업

---

## 페이지 구성

| 섹션 | 설명 |
|------|------|
| **Hero** | 핵심 메시지, CTA 버튼, 배경 오브 애니메이션 |
| **AI Agents** | 6개 전문 에이전트 카드 그리드 소개 |
| **How It Works** | 4단계 개발 프로세스 + 터미널 시뮬레이션 |
| **Capabilities** | 8가지 핵심 기능 (다크 테마 섹션) |
| **Process** | 5단계 프로젝트 타임라인 |
| **Tech Stack** | 활용 기술 칩 목록 |
| **Testimonials** | 클라이언트 후기 카드 |
| **CTA / Footer** | 문의 유도 및 하단 링크 |

---

## AI 에이전트 구성

Nextai Studio가 활용하는 6가지 전문화된 AI 에이전트입니다.

| 에이전트 | 역할 |
|----------|------|
| 🎨 UI/UX 디자인 에이전트 | 인터페이스 자동 설계 및 컴포넌트 생성 |
| ⚙️ 백엔드 개발 에이전트 | API 설계, DB 스키마, 서버 로직 구성 |
| 🖥️ 프론트엔드 에이전트 | React/Next.js 기반 반응형 UI 구현 |
| 🧪 QA 테스트 에이전트 | 자동 테스트 생성 및 버그 사전 탐지 |
| 🚀 DevOps 배포 에이전트 | 클라우드 인프라, Docker, CI/CD 자동화 |
| 📊 데이터 분석 에이전트 | 실시간 분석, 대시보드, 리포트 생성 |

---

## 기술 스택 (활용)

```
Claude API · OpenAI GPT-4o · LangChain
Next.js · React · TypeScript · Node.js · Python · FastAPI
PostgreSQL · Supabase · Vercel · AWS · Docker
Cursor IDE · GitHub Actions
```

---

## 디자인 시스템

Claude 메인 테마를 기반으로 한 웜 톤 컬러 팔레트를 사용합니다.

| 변수 | 색상 | 용도 |
|------|------|------|
| `--claude-orange` | `#DA7756` | 포인트 컬러, CTA, 강조 |
| `--warm-white` | `#FAF8F5` | 기본 배경 |
| `--cream` | `#F5F0E8` | 섹션 배경 |
| `--dark` | `#1A1714` | 텍스트, 다크 섹션 배경 |
| `--mid` | `#6B6460` | 서브 텍스트 |

**폰트 페어링**
- 헤드라인: `Instrument Serif` (Google Fonts)
- 본문: `DM Sans` (Google Fonts)

---

## 주요 기능 및 인터랙션

- 스크롤 기반 요소 등장 애니메이션 (Intersection Observer API)
- 히어로 섹션 배경 오브 플로팅 애니메이션
- 터미널 시뮬레이션 타이핑 효과
- 호버 마이크로 인터랙션 (카드, 버튼, 스텝)
- 스크롤 시 네비게이션 그림자 효과
- 반응형 레이아웃 (모바일 / 태블릿 / 데스크탑)

---

## 파일 구조

```
nextai-studio/
└── index.html        # 전체 페이지 (HTML + CSS + JS 통합 싱글 파일)
```

외부 의존성 없이 CDN으로 Google Fonts만 사용합니다.

---

## 실행 방법

별도의 빌드 과정 없이 브라우저에서 바로 열 수 있습니다.

```bash
# 저장소 클론
git clone https://github.com/your-username/nextai-studio.git

# 폴더 이동 후 파일 열기
cd nextai-studio
open index.html
```

또는 [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) (VS Code 확장)를 사용하면 로컬 개발 서버로 확인할 수 있습니다.

---

## 커스터마이징

`index.html` 내 CSS 변수를 수정해 브랜드 컬러를 쉽게 변경할 수 있습니다.

```css
:root {
  --claude-orange: #DA7756;   /* 포인트 컬러 변경 */
  --warm-white: #FAF8F5;      /* 배경 색상 변경 */
  --dark: #1A1714;            /* 텍스트 색상 변경 */
}
```

---

## 라이선스

MIT License © 2025 Nextai Studio
