# AWconv — PDF ↔ 이미지 · HWP 변환기

주소: https://conv.activewith.net

브라우저에서 바로 처리하는 단일 HTML 변환 도구입니다. 파일은 서버로 업로드되지 않습니다.

- PDF → JPG, 이미지 → PDF, PDF 합치기, 용량 줄이기(형식 유지)
- HWP 변환: HWP → HWPX, HWP·HWPX → PDF(페이지 이미지 방식)

## 외부 의존
- 라이브러리: cdnjs (jszip, jspdf, pdf-lib, pdf.js) — 인터넷 필요
- HWP 변환 엔진·대체 글꼴: https://hwp.activewith.net (activewith/webhwp, rhwp v0.8.7, MIT)
  - 엔진 위치는 index.html의 `HWP_BASE` 상수

## 배포 구성
- GitHub Pages: main 브랜치 / 루트
- `CNAME`: conv.activewith.net (DNS: `conv` CNAME → `activewith.github.io`)

## 버전
- v6: HWP 변환 탭 추가 (원본 파일명 AWconv_v6.html)
