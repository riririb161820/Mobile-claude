# CLAUDE.md

이 파일은 Claude Code가 매 세션 시작 시 자동으로 읽는 프로젝트 가이드입니다.
**바이브 코딩 원칙**: 빠르게 만들고, 보고, 고친다. 완벽보다 동작을 우선한다.

---

## 프로젝트 개요

**Mobile-claude** — Claude AI를 탑재한 모바일 앱.
> 기술 스택이 확정되면 이 줄을 구체적으로 업데이트하세요.

**핵심 사용자**: [누가 쓰는 앱인지 한 줄로]
**핵심 가치**: [이 앱이 해결하는 문제 한 줄로]

---

## 기술 스택

| 영역 | 선택 |
|---|---|
| 프레임워크 | React Native / Expo (미확정 시 여기 적기) |
| 언어 | TypeScript |
| AI | Anthropic SDK (`@anthropic-ai/sdk`) |
| 내비게이션 | Expo Router |
| 스타일링 | NativeWind 또는 StyleSheet |

> 확정되면 위 표를 업데이트하고 아래 명령어도 추가하세요.

---

## 개발 명령어

```bash
npm install        # 의존성 설치
npx expo start     # 개발 서버 시작
npm test           # 테스트 실행
npx tsc --noEmit   # 타입 체크
```

---

## 디자인 & UI 규칙

- **톤**: [밝고 친근한 / 전문적인 / 미니멀한] — 확정 후 수정
- **컬러 팔레트**: `constants/Colors.ts` 에서만 색상 정의, 인라인 색상코드 금지
- **폰트**: 시스템 폰트 우선, 커스텀 폰트는 `assets/fonts/` 에 추가
- **반응형**: 모든 화면은 iPhone SE(375px) ~ iPad(768px) 범위 지원
- 새 컴포넌트 만들 때는 `components/` 안에 기존 컴포넌트 패턴 참고

---

## 코드 스타일

- TypeScript strict 모드 사용
- `import/export` 문법 (CommonJS `require` 금지)
- 함수형 컴포넌트 + hooks 사용, 클래스 컴포넌트 금지
- 파일명: 컴포넌트는 `PascalCase.tsx`, 유틸은 `camelCase.ts`

---

## Claude AI 연동 규칙

- API 키는 반드시 환경변수로 (`ANTHROPIC_API_KEY`), 코드에 하드코딩 절대 금지
- 채팅 UI에는 **스트리밍** 방식 사용 (`stream: true`)
- 긴 시스템 프롬프트에는 **프롬프트 캐싱** 적용 (`cache_control`)
- 기본 모델: `claude-sonnet-4-6` (빠른 작업은 `claude-haiku-4-5-20251001`)
- API 호출은 반드시 `lib/claude.ts` 한 곳에서만

---

## 워크플로 (바이브 코딩 방식)

1. **기획** — 원하는 화면/기능을 말로 설명 (그림, 레퍼런스 이미지 첨부 가능)
2. **계획** — `/plan` 모드로 Claude가 변경 파일 목록 먼저 확인
3. **구현** — Claude가 코딩, 완료 후 변경 사항 목록 보고
4. **확인** — 실제로 앱 실행해서 눈으로 확인 (`npx expo start`)
5. **반복** — 마음에 안 들면 즉시 수정 요청, Esc로 중단 가능

---

## AI 어시스턴트 행동 규칙

- 변경 전 항상 영향받는 파일 목록 먼저 알려줄 것
- 요청 범위 밖 리팩터링/최적화 금지 — 시킨 것만
- 주석은 **왜(why)** 가 불명확할 때만, **무엇(what)** 설명 주석 금지
- `main` 브랜치 직접 푸시 금지, 항상 기능 브랜치 사용
- 막히거나 불명확하면 코딩 전에 질문할 것

---

## 브랜치 & 커밋 규칙

```
브랜치: feat/기능명, fix/버그명, chore/작업명
커밋:  feat: 로그인 화면 추가
       fix: 메시지 전송 버튼 오류 수정
```

---

## 환경변수 (.env.local — 절대 커밋 금지)

```
ANTHROPIC_API_KEY=sk-ant-...
EXPO_PUBLIC_API_BASE_URL=https://...
```

`.env.example` 파일로 키 이름만 공유할 것.

---

## 이 파일 업데이트 시점

- 기술 스택 확정/변경 시
- 새 환경변수 추가 시
- 팀 컨벤션 변경 시
- Claude가 자꾸 같은 실수를 반복할 때 → 해당 규칙 추가

> **팁**: 80줄 이하로 유지. 너무 길면 Claude가 중요한 규칙을 놓칩니다.
