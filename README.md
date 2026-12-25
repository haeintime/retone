# RE:TONE — 브랜드 포트폴리오 (v1)

`re:tone` 의 첫 브랜드 포트폴리오 원페이지 사이트입니다.

- 라이브: https://haeintime.github.io/retone/
- 문의(카카오톡 오픈채팅): https://open.kakao.com/o/sXkPnZ2i

## 구성

- `index.html` — 단일 페이지 (스타일·스크립트 인라인, 외부 폰트: Cormorant Garamond · Pretendard)
- `assets/` — 포트폴리오 샘플 이미지·영상(부분 확대 크롭 및 익명화 처리본), OG 이미지(`og-retone.jpg`), 파비콘

## 로컬 미리보기

```bash
cd retone-site
python3 -m http.server 8000
# http://127.0.0.1:8000/
```

## 배포

GitHub Pages 가 `gh-pages` 브랜치 루트를 서빙합니다. `gh-pages` 는 `main` 과 같은 커밋을 유지합니다.

```bash
git push origin main
git branch -f gh-pages main && git push origin gh-pages
```
