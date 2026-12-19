---
title: "포트폴리오"
description: "직접 만든 시스템과 연구, 그리고 남은 한계를 담은 13장짜리 덱."
showDate: false
showAuthor: false
showReadingTime: false
showTableOfContents: false
---

직접 만든 시스템과 연구를 13장으로 정리했습니다. 무엇을 확인했는지와 무엇이 아직 안 되는지를 함께 적었습니다. 자세한 내용은 [프로젝트](/ko/work/) 페이지에 있습니다.

<div class="deck-actions">
<a class="primary" href="/portfolio/kangmin-kim-portfolio-ko.pdf">PDF 내려받기 (13장)</a>
</div>

## 덱 전문

<style>
/* 덱만 본문 읽기 폭(max-w-prose)을 벗어나 넓게 쓴다 — 16:9 슬라이드는 좁으면 못 읽는다.
   목차를 끈 페이지라 오른쪽 열이 비어 있어 그쪽으로 확장한다. */
/* 목차를 끄면 본문 열이 컨테이너 전체로 늘어나 문단이 지나치게 길어진다.
   글은 읽기 폭으로 되돌리고, 덱만 넓게 쓴다. */
article p, article ul, article ol, article table,
article blockquote, article h2, article h3{max-width:68ch}
.deck, .deck *{max-width:none}
.deck{margin:1.5rem 0;width:100%}
@media (min-width:1024px){.deck{width:min(1024px,calc(100vw - 20rem))}}
.deck figure{margin:0 0 1.6rem}
.deck img{width:100%;height:auto;display:block;border:1px solid rgba(128,128,128,.28);border-radius:6px}
.deck a{display:block;line-height:0}
.deck figcaption{font-size:.82rem;opacity:.62;margin-top:.4rem;font-variant-numeric:tabular-nums}
.deck-actions{display:flex;flex-wrap:wrap;gap:.6rem;align-items:center;margin:1.2rem 0 .4rem}
.deck-actions a.primary{display:inline-block;padding:.55rem 1.1rem;border-radius:6px;
  background:#0f766e;color:#fff!important;font-weight:600;text-decoration:none}
.deck-actions a.primary:hover{background:#115e59}
.deck-actions a.secondary{font-size:.88rem;opacity:.75}
</style>

<div class="deck">
<figure><a href="/portfolio/slides/s01.webp" target="_blank" rel="noopener"><img src="/portfolio/slides/s01.webp" alt="표지" loading="lazy" decoding="async" width="1600" height="900"></a><figcaption>1 / 13 · 표지</figcaption></figure>
<figure><a href="/portfolio/slides/s02.webp" target="_blank" rel="noopener"><img src="/portfolio/slides/s02.webp" alt="프로필" loading="lazy" decoding="async" width="1600" height="900"></a><figcaption>2 / 13 · 프로필</figcaption></figure>
<figure><a href="/portfolio/slides/s03.webp" target="_blank" rel="noopener"><img src="/portfolio/slides/s03.webp" alt="한눈에 보기: 확인한 것과 남은 한계" loading="lazy" decoding="async" width="1600" height="900"></a><figcaption>3 / 13 · 한눈에 보기: 확인한 것과 남은 한계</figcaption></figure>
<figure><a href="/portfolio/slides/s04.webp" target="_blank" rel="noopener"><img src="/portfolio/slides/s04.webp" alt="자작 XDR: 구조" loading="lazy" decoding="async" width="1600" height="900"></a><figcaption>4 / 13 · 자작 XDR: 구조</figcaption></figure>
<figure><a href="/portfolio/slides/s05.webp" target="_blank" rel="noopener"><img src="/portfolio/slides/s05.webp" alt="자작 XDR: 자동 대응을 켜지 않은 이유" loading="lazy" decoding="async" width="1600" height="900"></a><figcaption>5 / 13 · 자작 XDR: 자동 대응을 켜지 않은 이유</figcaption></figure>
<figure><a href="/portfolio/slides/s06.webp" target="_blank" rel="noopener"><img src="/portfolio/slides/s06.webp" alt="EDR 센서: 커널 없이 관측하는 방법과 대가" loading="lazy" decoding="async" width="1600" height="900"></a><figcaption>6 / 13 · EDR 센서: 커널 없이 관측하는 방법과 대가</figcaption></figure>
<figure><a href="/portfolio/slides/s07.webp" target="_blank" rel="noopener"><img src="/portfolio/slides/s07.webp" alt="EDR 센서: Sysmon 기준 채점" loading="lazy" decoding="async" width="1600" height="900"></a><figcaption>7 / 13 · EDR 센서: Sysmon 기준 채점</figcaption></figure>
<figure><a href="/portfolio/slides/s08.webp" target="_blank" rel="noopener"><img src="/portfolio/slides/s08.webp" alt="LLM 정렬 재현: 거부율 측정" loading="lazy" decoding="async" width="1600" height="900"></a><figcaption>8 / 13 · LLM 정렬 재현: 거부율 측정</figcaption></figure>
<figure><a href="/portfolio/slides/s09.webp" target="_blank" rel="noopener"><img src="/portfolio/slides/s09.webp" alt="LLM 정렬 재현: 모델이 치른 대가" loading="lazy" decoding="async" width="1600" height="900"></a><figcaption>9 / 13 · LLM 정렬 재현: 모델이 치른 대가</figcaption></figure>
<figure><a href="/portfolio/slides/s10.webp" target="_blank" rel="noopener"><img src="/portfolio/slides/s10.webp" alt="앱 포렌식: Threads" loading="lazy" decoding="async" width="1600" height="900"></a><figcaption>10 / 13 · 앱 포렌식: Threads</figcaption></figure>
<figure><a href="/portfolio/slides/s11.webp" target="_blank" rel="noopener"><img src="/portfolio/slides/s11.webp" alt="서버 운영: 자기 로그로 찬 DB" loading="lazy" decoding="async" width="1600" height="900"></a><figcaption>11 / 13 · 서버 운영: 자기 로그로 찬 DB</figcaption></figure>
<figure><a href="/portfolio/slides/s12.webp" target="_blank" rel="noopener"><img src="/portfolio/slides/s12.webp" alt="진행 중인 연구: 로그를 거친 프롬프트 인젝션" loading="lazy" decoding="async" width="1600" height="900"></a><figcaption>12 / 13 · 진행 중인 연구: 로그를 거친 프롬프트 인젝션</figcaption></figure>
<figure><a href="/portfolio/slides/s13.webp" target="_blank" rel="noopener"><img src="/portfolio/slides/s13.webp" alt="링크와 연락처" loading="lazy" decoding="async" width="1600" height="900"></a><figcaption>13 / 13 · 링크와 연락처</figcaption></figure>
</div>
