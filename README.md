# Tooltorial 원격 관리자 대시보드 (GitHub Pages)

AI Vision 스마트 공구 자판기(Tooltorial)의 실시간 현황을 PC·태블릿·모바일에서 조회하는 원격 대시보드입니다.

- 데이터 소스: Supabase (`get_dashboard_stats` RPC + `detection-images` Storage 버킷)
- 접근 방식: 공개 링크 조회 전용 (재고 보충은 로컬 기기 관리자에서만 수행)
- 설정 파일: `config.js`에 Supabase `SUPABASE_URL`과 공개 읽기 전용 `SUPABASE_PUBLISHABLE_KEY` 입력
