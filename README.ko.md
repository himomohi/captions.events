# 실시간 이벤트 자막 (ElevenLabs)

온디바이스 번역 기능을 갖춘 실시간 자막 플랫폼입니다. ElevenLabs Scribe 및 Supabase로 구축되었습니다.

![LiveCaptions Header](https://raw.githubusercontent.com/elevenlabs/captions.events/refs/heads/main/public/supa_scribe_og.jpg)

## 특징

- 실시간 음성-텍스트 변환 (100-200ms 지연)
- 무제한 시청자에게 실시간 자막 방송
- [Chrome 내장 AI](https://developer.chrome.com/docs/ai/translator-api)를 사용한 온디바이스 번역 (Chrome 138 이상)
- 자동 언어 감지
- GitHub OAuth 인증
- 자막 기록 및 이벤트 관리

## 사전 요구 사항

- Node.js 18 이상
- pnpm
- Supabase 계정
- ElevenLabs API 키
- GitHub 계정 (OAuth용)

## 빠른 설정

1. **저장소 복제 및 설치**

```bash
git clone https://github.com/yourusername/v0_realtime_scribe.git
cd v0_realtime_scribe
pnpm install
```

2. **Supabase 설정**

- [supabase.com](https://supabase.com)에서 프로젝트 생성
- `supabase/migrations/`의 마이그레이션을 순서대로 실행
- 또는 CLI 사용: `supabase start` (로컬 개발용)

3. **GitHub OAuth 구성**

- [github.com/settings/developers](https://github.com/settings/developers)에서 OAuth 앱 생성
- 콜백 URL: `http://localhost:3000/auth/callback`
- Supabase 대시보드 → 인증 → 공급자에 자격 증명 추가

4. **환경 변수**

`.env.local` 파일 생성:

```env
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
NEXT_PUBLIC_SITE_URL=http://localhost:3000
ELEVENLABS_API_KEY=your_api_key
```

5. **실행**

```bash
pnpm dev
```

[http://localhost:3000](http://localhost:3000) 방문

## 사용법

**방송 진행자:**

1. 로그인하고 이벤트 생성
2. `/broadcast/[uid]`로 이동하여 "녹화 시작" 클릭
3. 마이크 접근 권한을 부여하고 말하기

**시청자:**

1. `/view/[uid]` 방문
2. 온디바이스 번역을 위한 언어 선택 (Chrome 138 이상)

## 배포

Vercel에 배포:

1. [vercel.com](https://vercel.com)에서 저장소 가져오기
2. 환경 변수 추가
3. 프로덕션용 GitHub OAuth 콜백 URL 업데이트

## 문서

- [SCRIBE_SETUP.md](./SCRIBE_SETUP.md) - ElevenLabs 구성
- [GITHUB_AUTH_SETUP.md](./GITHUB_AUTH_SETUP.md) - OAuth 설정
- [TRANSLATION_FEATURE.md](./TRANSLATION_FEATURE.md) - 번역 세부 정보

## 문제 해결

- **토큰 실패**: `.env.local`의 `ELEVENLABS_API_KEY` 확인
- **마이크 없음**: 권한을 부여하고 HTTPS 사용
- **자막 없음**: Supabase 연결 및 RLS 정책 확인
- **번역 사용 불가**: Chrome 138 이상 사용

---

ElevenLabs Scribe, Supabase Realtime, Next.js로 구축되었습니다.
