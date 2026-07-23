# KGC Smart MRO

AI 기반 스마트 설비 정비 관리 시스템 (모바일 웹앱)

## 구성

- `index.html` — 앱 전체 (단일 파일, 빌드 불필요)
- React 18 + Supabase 인증/DB + Google Gemini

## 배포

GitHub Pages로 배포합니다. 저장소 Settings → Pages →
Source를 `Deploy from a branch`, 브랜치 `main`, 폴더 `/ (root)`로 지정하면
`https://<아이디>.github.io/<저장소명>/` 으로 접속됩니다.

## 휴대폰에서 앱처럼 쓰기

접속 후 브라우저 메뉴에서 **홈 화면에 추가**를 선택하면
주소창 없이 전체화면으로 실행됩니다.

- iPhone (Safari): 공유 버튼 → 홈 화면에 추가
- Android (Chrome): ⋮ → 홈 화면에 추가

## 보안 (반드시 확인)

이 앱은 브라우저에서 직접 Supabase에 접속하므로 `index.html` 안의
publishable 키가 공개됩니다. **이 키는 공개돼도 되는 종류지만,
RLS(행 수준 보안) 정책이 켜져 있어야만 안전합니다.**

`supabase_rls.sql`을 Supabase → SQL Editor에서 실행하세요.
실행 전에는 로그인만 하면 누구나 전체 데이터를 볼 수 있습니다.

절대 `sb_secret_`로 시작하는 키를 넣지 마세요.

## Gemini API 키

앱 안에서 사용자가 직접 입력하며 브라우저에만 저장됩니다.
저장소에는 포함되지 않습니다.
