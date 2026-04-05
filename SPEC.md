# good-prompt-generator - 재현 명세서

## 제품 개요

학습과학 기반 지능형 프롬프트 생성기. 단일 HTML 파일로 구성된 프레임워크 없는 순수 웹앱. 교육 이론(학습과학)에 기반하여 효과적인 AI 프롬프트를 생성하는 도구.

## 기술 스택

| 구분 | 기술 |
|------|------|
| 구조 | 단일 HTML 파일 |
| 스타일 | 인라인 CSS (Noto Sans KR 폰트) |
| 스크립트 | Vanilla JavaScript |
| 폰트 | Google Fonts (Noto Sans KR) |
| 프레임워크 | 없음 |

## 디렉터리 구조

```
good-prompt-generator/
└── index.html              # 전체 앱 (HTML + CSS + JS 통합)
```

## 아키텍처 상세

### 단일 파일 구조

- `index.html` 하나에 모든 HTML, CSS, JavaScript가 포함
- 외부 의존성 없음 (Google Fonts CDN만 사용)
- 빌드 단계 없이 브라우저에서 직접 실행

### UI 구성

- 그라데이션 배경 (667eea → 764ba2 → f093fb)
- 애니메이션 헤더 (gradientShift)
- 학습과학 이론 뱃지 표시
- 반응형 레이아웃 (max-width: 1800px)
- Glassmorphism 스타일 카드

## 환경 변수

없음.

## 실행 방법

```bash
# 브라우저에서 직접 열기
open good-prompt-generator/index.html

# 또는 간단한 HTTP 서버로 서빙
npx serve good-prompt-generator/
```

## 재현 시 주의사항

- 단일 HTML 파일이므로 빌드 시스템 불필요
- Google Fonts CDN 연결이 필요 (오프라인 시 폰트 깨짐)
- 한국어 UI
