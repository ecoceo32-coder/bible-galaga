# 말씀 아케이드 (성경 암송 15단계 · 갤러그 · 테트리스 · 캔디팡)

- 라이브: https://ecoceo32-coder.github.io/bible-galaga/
- 단일 HTML(`index.html`) 정적 사이트. 외부 라이브러리·CDN 의존 없음.
- 15단계 × 120초, 단계당 30원(450원) + 완주 50원 = 500원(일일 하드캡).
- 원본 빌드 소스: `work/arcade/` (build.py·layer.js·layer.css) → `work/galaga-web/index.html`.

## 배포 방법
`index.html` 을 `main` 과 `gh-pages` 브랜치에 함께 커밋·푸시하면 GitHub Pages가 자동 반영됩니다(1~2분). Pages 소스는 `gh-pages` 브랜치다.
