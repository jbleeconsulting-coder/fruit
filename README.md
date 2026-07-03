# 방콕가나안카페 과일 주문 앱 배포 안내

이 폴더의 `index.html` 파일을 GitHub에 올린 뒤 Vercel에서 배포하면 됩니다.

## Vercel 설정

- Framework Preset: Other
- Build Command: 비워둠
- Output Directory: 비워둠
- Install Command: 비워둠

## 관리자 로그인

- ID: 관리1 / PW: 5738
- ID: 관리2 / PW: 8579

## 주의

현재 버전은 브라우저 저장공간(localStorage)을 사용합니다.
Vercel에 올리면 고객이 링크로 접속할 수는 있지만, 주문 데이터가 판매자에게 자동으로 모이는 서버형 구조는 아닙니다.
실제 운영용으로 안정적으로 쓰려면 Firebase 또는 Supabase 같은 공용 데이터베이스 연결이 필요합니다.
