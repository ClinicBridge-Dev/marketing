# 2026-12-10 Claude 작업 기록

## 코드 최신화
- 원격 master 15커밋 fast-forward 반영 (최신: 55c2f53, PR #10).
- 반영 전 로컬 미커밋 작업(OpenAI Conversions API 서버 전송, middleware, 문서 등)은 로컬 브랜치 `backup/local-wip-2026-12-10`에 커밋해 보관 (원격 미푸시).
- package.json 변경(vitest, pretendard 추가)으로 `npm install` 재실행, dev 서버 재시작. `/`, `/inquiry`, `/about` 200 확인.

## 블리비(VelyB) 로고 삭제
- `src/data/partners.ts`: `PARTNER_LOGOS`에서 블리비 항목 제거 → 메인 LogoWall(마키)에서 사라짐.
- `src/components/sections/SocialProof.tsx`: `clientLogos`에서 블리비 항목 제거 (현재 어느 페이지에서도 import되지 않는 컴포넌트지만 함께 정리).
- `src/` 내 남은 참조 없음 확인, 메인 페이지 HTML에 "블리비" 0건 확인.
- 이미지 파일(`public/images/logo_블리비.jpeg`, `블리비_logo.jpg`, `블리비_logo_transparent.png`, `블리비_logo_trim.png`)은 참조가 없지만 삭제하지 않고 남겨둠.
