# crm-dashboard

사르르목장 CRM 데이터 대시보드 (정적 · 로그인 전용).

- 단일 `index.html`: Supabase 인증(Google 로그인) 게이트. **로그인 전엔 데이터가 표시되지 않습니다.**
- 데이터는 **집계 지표 스냅샷(개인정보 없음)** 만 읽으며, **등록된 관리자 계정만** 열람 가능(RLS).
- 원천 데이터·파이프라인은 별도 비공개 저장소에서 관리됩니다. 이 저장소는 표시(프론트)만 담습니다.
- 통일 규약: 도메인별 공개 대시보드 = `github.io/<domain>-dashboard/` + Supabase PII-free 집계 스냅샷.

GitHub Pages: https://jaehwan-lee-benja.github.io/crm-dashboard/
