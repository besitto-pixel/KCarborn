# KCarborn[index.html](https://github.com/user-attachments/files/29963796/index.html)
<!DOCTYPE html>
<html lang="ko">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>하이브 투자분석 종합 리포트 | 2024 1Q ~ 2026 1Q</title>
<link href="https://fonts.googleapis.com/css2?family=IBM+Plex+Sans+KR:wght@300;400;500;600;700&family=Noto+Serif+KR:wght@600;700;900&family=IBM+Plex+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<script src="https://cdnjs.cloudflare.com/ajax/libs/Chart.js/4.4.1/chart.umd.min.js"></script>
<style>
:root{
  --paper:#FAFBF8; --card:#FFFFFF; --ink:#15241F; --muted:#67766E;
  --green:#1E6B4F; --green-soft:#E8F1EC; --red:#C2452D; --red-soft:#F8ECE8;
  --gold:#B07F23; --gold-soft:#F7F0E0; --line:#DCE4DE; --navy:#27435C;
}
*{margin:0;padding:0;box-sizing:border-box}
body{background:var(--paper);color:var(--ink);font-family:'IBM Plex Sans KR',sans-serif;font-size:14px;line-height:1.65;-webkit-font-smoothing:antialiased}
.wrap{max-width:1120px;margin:0 auto;padding:0 28px}
.mono{font-family:'IBM Plex Mono',monospace}

/* ── header ── */
header{border-bottom:3px solid var(--ink);padding:48px 0 28px;background:linear-gradient(180deg,#F2F6F1 0%,var(--paper) 100%)}
.hd-eyebrow{font-family:'IBM Plex Mono',monospace;font-size:11px;letter-spacing:.22em;color:var(--green);text-transform:uppercase;margin-bottom:14px}
h1{font-family:'Noto Serif KR',serif;font-weight:900;font-size:40px;line-height:1.25;letter-spacing:-0.01em}
h1 .gx{color:var(--green)}
.hd-sub{margin-top:12px;color:var(--muted);font-size:13.5px;max-width:760px}
.hd-meta{display:flex;flex-wrap:wrap;gap:8px 26px;margin-top:22px;font-family:'IBM Plex Mono',monospace;font-size:11.5px;color:var(--muted)}
.hd-meta b{color:var(--ink);font-weight:600}

/* 데이터 출처 범례 — 시그니처 장치 */
.legend{display:flex;flex-wrap:wrap;gap:10px 22px;align-items:center;margin-top:22px;padding:12px 16px;background:var(--card);border:1px solid var(--line);border-left:4px solid var(--green);font-size:12.5px}
.dot{display:inline-block;width:9px;height:9px;border-radius:50%;margin-right:6px;vertical-align:baseline}
.dot.f{background:var(--green)}
.dot.h{background:transparent;border:2px solid var(--gold)}
.dot.w{background:var(--navy)}
.tag-e{color:var(--gold);font-weight:600}
sup.src{font-family:'IBM Plex Mono',monospace;font-size:9px;color:var(--gold);font-weight:600}

/* ── section scaffolding ── */
section{padding:52px 0 8px}
.sec-head{display:flex;align-items:baseline;gap:14px;border-bottom:2px solid var(--ink);padding-bottom:10px;margin-bottom:24px}
.sec-no{font-family:'IBM Plex Mono',monospace;font-size:12px;color:var(--green);letter-spacing:.15em}
h2{font-family:'Noto Serif KR',serif;font-size:23px;font-weight:700}
.sec-note{margin-left:auto;font-size:12px;color:var(--muted)}
h3{font-size:15px;font-weight:600;margin:26px 0 12px;color:var(--ink)}
h3 .u{font-weight:400;color:var(--muted);font-size:12px;margin-left:8px}

/* ── KPI strip ── */
.kpis{display:grid;grid-template-columns:repeat(5,1fr);gap:12px;margin-top:26px}
.kpi{background:var(--card);border:1px solid var(--line);border-top:3px solid var(--green);padding:16px 16px 14px}
.kpi .l{font-size:11.5px;color:var(--muted);letter-spacing:.04em}
.kpi .v{font-family:'IBM Plex Mono',monospace;font-size:24px;font-weight:600;margin-top:4px}
.kpi .v small{font-size:13px;font-weight:500;color:var(--muted)}
.kpi .d{font-family:'IBM Plex Mono',monospace;font-size:11.5px;margin-top:4px}
.up{color:var(--green)} .dn{color:var(--red)} .nt{color:var(--muted)}

/* ── tables ── */
.tbl-wrap{overflow-x:auto;background:var(--card);border:1px solid var(--line)}
table{width:100%;border-collapse:collapse;font-size:13px;min-width:760px}
thead th{background:var(--ink);color:#F4F7F4;font-weight:500;font-size:12px;padding:9px 12px;text-align:right;white-space:nowrap;letter-spacing:.02em}
thead th:first-child{text-align:left}
tbody td{padding:8px 12px;border-bottom:1px solid var(--line);text-align:right;font-family:'IBM Plex Mono',monospace;font-size:12.5px;white-space:nowrap}
tbody td:first-child{text-align:left;font-family:'IBM Plex Sans KR',sans-serif;font-weight:500;font-size:13px}
tbody tr:nth-child(even){background:#F6F8F5}
tbody tr.hl{background:var(--green-soft)}
tbody tr.warn-row{background:var(--gold-soft)}
.tnote{font-size:12px;color:var(--muted);margin-top:8px;line-height:1.7}
.tnote b{color:var(--ink)}

/* ── charts ── */
.chart-card{background:var(--card);border:1px solid var(--line);padding:20px 20px 12px;margin-top:16px}
.chart-card .ct{font-size:13px;font-weight:600;margin-bottom:4px}
.chart-card .cs{font-size:11.5px;color:var(--muted);margin-bottom:10px}
.chart-box{position:relative;height:320px}
.grid2{display:grid;grid-template-columns:1fr 1fr;gap:16px}

/* ── callouts / cards ── */
.note{background:var(--green-soft);border-left:4px solid var(--green);padding:14px 18px;margin:18px 0;font-size:13px}
.note.warn{background:var(--gold-soft);border-left-color:var(--gold)}
.note.risk{background:var(--red-soft);border-left-color:var(--red)}
.risk-grid{display:grid;grid-template-columns:1fr 1fr;gap:14px}
.risk-card{background:var(--card);border:1px solid var(--line);padding:16px 18px}
.risk-card .rt{display:flex;align-items:center;gap:10px;margin-bottom:8px}
.risk-card .badge{font-family:'IBM Plex Mono',monospace;font-size:10.5px;padding:2px 8px;border-radius:2px;font-weight:600;letter-spacing:.06em}
.b-high{background:var(--red);color:#fff}
.b-mid{background:var(--gold);color:#fff}
.b-low{background:var(--green);color:#fff}
.risk-card .rn{font-weight:600;font-size:14px}
.risk-card p{font-size:12.5px;color:#3C4A43;line-height:1.7}
.risk-card .quote{margin-top:8px;font-size:12px;color:var(--muted);border-left:2px solid var(--line);padding-left:10px}

/* timeline (일회성 요인) */
.tl{border-left:2px solid var(--green);margin:8px 0 8px 6px;padding-left:24px}
.tl-item{position:relative;padding-bottom:22px}
.tl-item:before{content:'';position:absolute;left:-30px;top:5px;width:10px;height:10px;border-radius:50%;background:var(--paper);border:3px solid var(--green)}
.tl-item.neg:before{border-color:var(--red)}
.tl-item.caution:before{border-color:var(--gold)}
.tl-item .td{font-family:'IBM Plex Mono',monospace;font-size:11px;color:var(--muted);letter-spacing:.05em}
.tl-item .tt{font-weight:600;font-size:14px;margin:2px 0}
.tl-item p{font-size:12.5px;color:#3C4A43}

/* quarter summary */
.q-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
.q-card{background:var(--card);border:1px solid var(--line);padding:16px}
.q-card .qh{display:flex;justify-content:space-between;align-items:baseline;border-bottom:1px solid var(--line);padding-bottom:8px;margin-bottom:10px}
.q-card .qn{font-family:'IBM Plex Mono',monospace;font-weight:600;font-size:15px}
.q-card .qv{font-family:'IBM Plex Mono',monospace;font-size:11px}
.q-card p{font-size:12.5px;color:#3C4A43;line-height:1.7}

/* valuation */
.val-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:12px;margin:16px 0}
.val-card{background:var(--card);border:1px solid var(--line);border-top:3px solid var(--navy);padding:14px 16px}
.val-card .l{font-size:11.5px;color:var(--muted)}
.val-card .v{font-family:'IBM Plex Mono',monospace;font-size:22px;font-weight:600;margin-top:3px}
.val-card .s{font-size:11px;color:var(--muted);margin-top:3px}

.verdict{background:var(--ink);color:#EDF3EE;padding:28px 30px;margin:26px 0 10px}
.verdict h3{color:#fff;margin:0 0 10px;font-family:'Noto Serif KR',serif;font-size:18px}
.verdict p{font-size:13px;color:#C9D6CD;line-height:1.8}
.verdict .pill{display:inline-block;font-family:'IBM Plex Mono',monospace;font-size:11.5px;background:var(--green);color:#fff;padding:3px 12px;border-radius:2px;margin:10px 8px 0 0}
.verdict .pill.y{background:var(--gold)}

footer{margin-top:60px;border-top:2px solid var(--ink);padding:24px 0 48px;font-size:11.5px;color:var(--muted);font-family:'IBM Plex Mono',monospace;line-height:1.9}

@media(max-width:880px){
  .kpis{grid-template-columns:repeat(2,1fr)}
  .grid2,.risk-grid{grid-template-columns:1fr}
  .q-grid{grid-template-columns:1fr}
  .val-grid{grid-template-columns:repeat(2,1fr)}
  h1{font-size:30px}
}
@media (prefers-reduced-motion: reduce){*{animation:none!important;transition:none!important}}
</style></head>
<body>

<header>
  <div class="wrap">
    <div class="hd-eyebrow">Investment Research · Entertainment Lifestyle Platform · KOSPI 352820</div>
    <h1>㈜하이브 <span class="gx">9개 분기 종합 투자분석</span><br>2024 1Q — 2026 1Q</h1>
    <div class="hd-sub">음악 기반 엔터테인먼트 라이프스타일 플랫폼(음악·플랫폼·테크 3개 부문, 연결 종속회사 86개). BTS 완전체 공백의 저점(2024)에서 사상 최대 매출·대규모 손상의 격변(2025)을 지나 완전체 복귀 직전(2026 1Q)까지 — DART 분기·반기·사업보고서 8건 기반 분석. ⚠ 2025년 2분기 보고서는 원천자료에 미포함되어 2Q25는 누적 차감 산출치로 표기.</div>
    <div class="hd-meta">
      <span>분석기간 <b>2024.01 ~ 2026.03 (9개 분기)</b></span>
      <span>회계기준 <b>K-IFRS 연결</b></span>
      <span>감사인 <b>삼일회계법인</b></span>
      <span>최대주주 <b>방시혁 28.86% (증여 후)</b></span>
      <span>작성기준일 <b>2026.07.05</b></span>
    </div>
    <div class="legend">
      <span><span class="dot f"></span><b>보고서 명시 수치</b> — DART 공시 보고서에 직접 기재된 값</span>
      <span><span class="dot h"></span><b class="tag-e">산출·추정치 <sup class="src">E</sup></b> — 명시 수치 간 차감·비율 계산 등으로 도출 (예: 분기 단독 = 누적 − 전 누적)</span>
      <span><span class="dot w"></span><b>외부(웹) 자료 <sup class="src" style="color:#27435C">W</sup></b> — 주가·증권사 전망 등 공시 외 출처</span>
    </div>
  </div>
</header>

<div class="wrap">

<!-- ───────────────────────── 01 핵심 재무지표 · 누적 ───────────────────────── -->
<section id="s1">
  <div class="sec-head"><span class="sec-no">01</span><h2>핵심 재무지표 — 분기 누적 기준</h2><span class="sec-note">단위: 억원 · K-IFRS 연결</span></div>

  <div class="kpis">
    <div class="kpi"><div class="l">2025 연간 매출액</div><div class="v">26,499<small> 억원</small></div><div class="d up">▲ +17.5% YoY · 창사 최대</div></div>
    <div class="kpi"><div class="l">2025 연간 영업이익</div><div class="v">493<small> 억원</small></div><div class="d dn">▼ −73.2% YoY · OPM 1.9%</div></div>
    <div class="kpi"><div class="l">2025 연결 순손익</div><div class="v">−2,544<small> 억원</small></div><div class="d dn">▼ 적자전환 · 손상차손 영향</div></div>
    <div class="kpi"><div class="l">2026 1Q 매출액</div><div class="v">6,983<small> 억원</small></div><div class="d up">▲ +39.5% YoY · 1분기 사상 최대</div></div>
    <div class="kpi"><div class="l">2026 1Q 조정영업이익</div><div class="v">585<small> 억원</small></div><div class="d up">▲ +170.3% YoY · 일회성 2,550억 제외</div></div>
  </div>

  <h3>누적 손익 추이 <span class="u">각 보고서 명시 수치 중심 · YoY는 전년 동일누적 대비 · 순이익은 지배주주 귀속 기준</span></h3>
  <div class="tbl-wrap">
  <table>
    <thead><tr>
      <th>누적 기간</th><th>매출액</th><th>YoY</th><th>영업이익</th><th>YoY</th><th>순이익(지배)</th><th>YoY</th><th>영업이익률</th><th>YoY(%p)</th>
    </tr></thead>
    <tbody>
      <tr><td>2023 연간 (기준)</td><td>21,781</td><td class="up">+22.6%<sup class="src">E</sup></td><td>2,956</td><td class="up">+24.8%<sup class="src">E</sup></td><td>1,873</td><td class="up">+258%<sup class="src">E</sup></td><td>13.6%<sup class="src">E</sup></td><td class="up">+0.3</td></tr>
      <tr><td>2024 1Q</td><td>3,609</td><td class="dn">−12.1%<sup class="src">E</sup></td><td>144</td><td class="dn">−72.6%<sup class="src">E</sup></td><td>172</td><td class="dn">−51.8%*</td><td>4.0%<sup class="src">E</sup></td><td class="dn">−8.8</td></tr>
      <tr><td>2024 상반기</td><td>10,014</td><td class="dn">−2.9%<sup class="src">E</sup></td><td>653</td><td class="dn">−51.2%<sup class="src">E</sup></td><td>318</td><td class="dn">−77.5%<sup class="src">E</sup></td><td>6.5%<sup class="src">E</sup></td><td class="dn">−6.5</td></tr>
      <tr><td>2024 1~3Q</td><td>15,292</td><td class="dn">−2.6%<sup class="src">E</sup></td><td>1,195</td><td class="dn">−42.1%<sup class="src">E</sup></td><td>382</td><td class="dn">−84.4%<sup class="src">E</sup></td><td>7.8%<sup class="src">E</sup></td><td class="dn">−5.4</td></tr>
      <tr><td>2024 연간</td><td>22,556</td><td class="up">+3.6%</td><td>1,840</td><td class="dn">−37.8%</td><td>94</td><td class="dn">−95.0%</td><td>8.2%</td><td class="dn">−5.4</td></tr>
      <tr class="hl"><td>2025 1Q</td><td>5,006</td><td class="up">+38.7%</td><td>216</td><td class="up">+50.3%</td><td>602</td><td class="up">+249.2%</td><td>4.3%</td><td class="up">+0.3</td></tr>
      <tr class="hl"><td>2025 상반기<sup class="src">E</sup></td><td>12,062<sup class="src">E</sup></td><td class="up">+20.5%<sup class="src">E</sup></td><td>875<sup class="src">E</sup></td><td class="up">+34.0%<sup class="src">E</sup></td><td>757<sup class="src">E</sup></td><td class="up">+138%<sup class="src">E</sup></td><td>7.3%<sup class="src">E</sup></td><td class="up">+0.8<sup class="src">E</sup></td></tr>
      <tr class="hl"><td>2025 1~3Q</td><td>19,334</td><td class="up">+26.4%<sup class="src">E</sup></td><td>453</td><td class="dn">−62.0%<sup class="src">E</sup></td><td>280</td><td class="dn">−26.8%<sup class="src">E</sup></td><td>2.3%<sup class="src">E</sup></td><td class="dn">−5.5</td></tr>
      <tr class="hl"><td>2025 연간</td><td>26,499</td><td class="up">+17.5%</td><td>493</td><td class="dn">−73.2%</td><td>−2,373</td><td class="dn">적자전환</td><td>1.9%</td><td class="dn">−6.3</td></tr>
      <tr class="warn-row"><td>2026 1Q</td><td>6,983</td><td class="up">+39.5%</td><td>−1,966 <span class="nt">(조정 585)</span></td><td class="dn">적자전환**</td><td>−1,585</td><td class="dn">적자전환</td><td>−28.1% <span class="nt">(조정 8.4%<sup class="src">E</sup>)</span></td><td class="dn">−32.5</td></tr>
    </tbody>
  </table>
  </div>
  <p class="tnote">
    * 2024 1Q −51.8%는 <b>연결 전체 순이익(111억)</b> 기준 YoY(보고서 명시), 172억은 지배주주 귀속. 연결 전체 순손익: 2024 상반기 212억 · 2024 1~3Q 226억 · 2024 연간 −34억 · 2025 1Q 544억 · 2025 1~3Q 178억 · 2025 연간 −2,544억 · 2026 1Q −1,567억.
    ** 2026 1Q 영업손실 −1,966억은 최대주주 무상증여 재원의 <b>일회성 주식보상비용 2,550억(비현금)</b>을 포함한 공시값이며, 이를 제외한 <b>조정영업이익 585억(+170.3% YoY)은 보고서 명시 수치</b>.
    2025 상반기 행은 반기보고서 미제공으로 1Q 명시 + 2Q 산출치(누적 차감)의 합산 산출치<sup class="src">E</sup> — 2Q25 지배순이익 155억은 잠정공시 보도<sup class="src" style="color:#27435C">W</sup> 기반.
  </p>

  <div class="chart-card">
    <div class="ct">누적 매출액 · 영업이익 · 영업이익률</div>
    <div class="cs">막대: 매출(좌축, 억원) · 짙은막대: 영업이익(좌축) · 선: 영업이익률(우축, %) — 2026 1Q는 일회성 포함 공시 기준(조정 OPM 8.4%)</div>
    <div class="chart-box"><canvas id="chCum"></canvas></div>
  </div>
</section>

<!-- ───────────────────────── 02 핵심 재무지표 · 분기별 ───────────────────────── -->
<section id="s2">
  <div class="sec-head"><span class="sec-no">02</span><h2>핵심 재무지표 — 분기별(단독) 기준</h2><span class="sec-note">단위: 억원 · 단독 분기 = 누적 − 직전 누적 (일부 산출치)</span></div>

  <div class="tbl-wrap">
  <table>
    <thead><tr>
      <th>분기</th><th>매출액</th><th>YoY</th><th>영업이익</th><th>YoY</th><th>순이익(지배)</th><th>영업이익률</th><th>비고</th>
    </tr></thead>
    <tbody>
      <tr><td>1Q24</td><td>3,609</td><td class="dn">−12.1%<sup class="src">E</sup></td><td>144</td><td class="dn">−72.6%<sup class="src">E</sup></td><td>172</td><td>4.0%<sup class="src">E</sup></td><td>명시 · BTS 공백 저점</td></tr>
      <tr><td>2Q24</td><td>6,405</td><td class="up">+3.1%<sup class="src">E</sup></td><td>509</td><td class="dn">−37.4%<sup class="src">E</sup></td><td>146</td><td>7.9%<sup class="src">E</sup></td><td>명시(반기 3개월) · 당시 분기 최대</td></tr>
      <tr><td>3Q24</td><td>5,278</td><td class="dn">−1.9%</td><td>542</td><td class="dn">−25.4%</td><td>64</td><td>10.3%</td><td>명시 · 연결순이익 14억(−98.6%)</td></tr>
      <tr><td>4Q24</td><td>7,264<sup class="src">E</sup></td><td class="up">+19.4%<sup class="src">E</sup></td><td>645<sup class="src">E</sup></td><td class="dn">−27.6%<sup class="src">E</sup></td><td>−288<sup class="src">E</sup></td><td>8.9%<sup class="src">E</sup></td><td>산출(연간−3Q) · 손상 897억 반영</td></tr>
      <tr class="hl"><td>1Q25</td><td>5,006</td><td class="up">+38.7%</td><td>216</td><td class="up">+50.3%</td><td>602</td><td>4.3%</td><td>명시 · 저점 통과 확인</td></tr>
      <tr class="hl"><td>2Q25</td><td>7,056<sup class="src">E</sup></td><td class="up">+10.2%<sup class="src">E</sup></td><td>659<sup class="src">E</sup></td><td class="up">+29.5%<sup class="src">E</sup></td><td>155<sup class="src" style="color:#27435C">W</sup></td><td>9.3%<sup class="src">E</sup></td><td>산출(누적차감)·잠정공시<sup class="src" style="color:#27435C">W</sup> · 연중 최고 마진</td></tr>
      <tr class="hl"><td>3Q25</td><td>7,272</td><td class="up">+37.8%</td><td>−422</td><td class="dn">적자전환</td><td>−503</td><td>−5.8%</td><td>명시 · 신인·투어 원가 집중</td></tr>
      <tr class="hl"><td>4Q25</td><td>7,165<sup class="src">E</sup></td><td class="dn">−1.4%<sup class="src">E</sup></td><td>40<sup class="src">E</sup></td><td class="dn">−93.8%<sup class="src">E</sup></td><td>−2,653<sup class="src">E</sup></td><td>0.6%<sup class="src">E</sup></td><td>산출 · 손상차손 2,686억 집중</td></tr>
      <tr class="warn-row"><td>1Q26</td><td>6,983</td><td class="up">+39.5%</td><td>−1,966 <span class="nt">(조정 585)</span></td><td class="up">조정 +170.3%</td><td>−1,585</td><td>−28.1% <span class="nt">(조정 8.4%<sup class="src">E</sup>)</span></td><td>명시 · 주식증여 2,550억 일회성</td></tr>
    </tbody>
  </table>
  </div>
  <p class="tnote">1Q24는 반기 누적−2Q 역산과 1분기보고서 명시가 일치. 2Q25는 반기보고서 미제공으로 1~3Q 누적 − 1Q − 3Q 차감 산출<sup class="src">E</sup>(오차 ±수십억 가능). 4Q 단독은 각 연간 − 3Q 누적 산출<sup class="src">E</sup>. 지배순이익 기준이며 반올림 차이 ±1~2억원 존재 가능. 2026 1Q 조정영업이익 585억은 회사가 부문 주석에 직접 공시한 명시값.</p>

  <div class="grid2">
    <div class="chart-card">
      <div class="ct">분기별 매출액 &amp; 영업이익률</div>
      <div class="cs">막대: 분기 매출(억원) · 선: 영업이익률(공시, %) · 점선: 조정 OPM — 매출은 우상향, 이익률은 롤러코스터</div>
      <div class="chart-box"><canvas id="chQ"></canvas></div>
    </div>
    <div class="chart-card">
      <div class="ct">분기별 영업이익 vs 지배순이익</div>
      <div class="cs">억원 · 3Q24(금융비용)·4Q24/4Q25(손상)·1Q26(주식증여) — 영업 밖 요인이 순이익을 반복적으로 왜곡</div>
      <div class="chart-box"><canvas id="chQ2"></canvas></div>
    </div>
  </div>

  <div class="note">
    <b>부문 구조 읽기.</b> 2024년 3분기부터 보고부문이 '레이블·솔루션·플랫폼'에서 <b>'음악·플랫폼·테크 기반 미래성장'</b>으로 재편(주석 명시). 전 기간을 관통하는 구조는 동일합니다 — <b>음악 부문만 대형 흑자</b>(2024 연간 +2,922억 → 2025 1~3Q +1,196억)이고 플랫폼·테크·내부조정이 이를 잠식. 다만 <b>플랫폼(위버스)은 2024 연간 −138억 적자에서 2025 1~3Q +40억 → 2026 1Q +11억 흑자로 전환</b>해 유일한 구조적 개선 축이 됐습니다. 테크 부문 적자(2024 −564억 → 2025 1~3Q −491억 → 1Q26 −168억)는 지속.
  </div>
</section>

<!-- ───────────────────────── 03 현금흐름 ───────────────────────── -->
<section id="s3">
  <div class="sec-head"><span class="sec-no">03</span><h2>현금흐름 — 영업 · 투자 · 재무</h2><span class="sec-note">단위: 억원 · 연결 현금흐름표 명시 (누적 기준)</span></div>

  <div class="tbl-wrap">
  <table>
    <thead><tr>
      <th>기간(누적)</th><th>영업활동 CF</th><th>투자활동 CF</th><th>재무활동 CF</th><th>기말 현금</th><th>핵심 코멘트</th>
    </tr></thead>
    <tbody>
      <tr><td>2024 1Q</td><td class="dn">−679</td><td>+275</td><td>−76</td><td>3,149</td><td style="font-family:'IBM Plex Sans KR';text-align:left">영업창출현금 −606억 · 파생상품부채 상환 −427억</td></tr>
      <tr><td>2024 상반기</td><td class="dn">−424</td><td>+1,712</td><td>−1,682</td><td>3,214</td><td style="font-family:'IBM Plex Sans KR';text-align:left">법인세 −623억 유출 · 금융자산 회수로 보전 · 차입 순상환 −843억 · 첫 배당 −292억</td></tr>
      <tr><td>2024 1~3Q</td><td class="up">+495</td><td>+756</td><td>−1,166</td><td>3,658</td><td style="font-family:'IBM Plex Sans KR';text-align:left">영업CF 흑자 회복 · 자기주식 취득 −261억 신규</td></tr>
      <tr><td>2024 연간</td><td class="up">+1,516</td><td>−104</td><td>−1,180</td><td>4,120</td><td style="font-family:'IBM Plex Sans KR';text-align:left">순이익 적자에도 영업CF 흑자 — 손상 897억이 비현금</td></tr>
      <tr class="hl"><td>2025 1Q</td><td class="up">+69</td><td>+1,226</td><td>−121</td><td>5,361</td><td style="font-family:'IBM Plex Sans KR';text-align:left">영업CF 흑자 전환(+748억 개선) · 활동 재개로 운전자본 정상화</td></tr>
      <tr class="hl"><td>2025 1~3Q</td><td class="up">+515</td><td class="dn">−1,421</td><td class="up">+1,949</td><td>5,147</td><td style="font-family:'IBM Plex Sans KR';text-align:left">장기차입 3,860→6,832억 확대 — 성장 투자를 외부 자금으로 조달</td></tr>
      <tr class="hl"><td>2025 연간</td><td class="up">+1,075</td><td class="dn">−1,690</td><td class="up">+1,874</td><td>5,349<sup class="src">E</sup></td><td style="font-family:'IBM Plex Sans KR';text-align:left">순손실 −2,544억에도 영업CF 흑자 — 손상이 비현금임을 방증</td></tr>
      <tr class="warn-row"><td>2026 1Q</td><td class="up">+1,503</td><td>+491</td><td>−102</td><td>7,544</td><td style="font-family:'IBM Plex Sans KR';text-align:left">영업창출현금 +1,736억 · 전년 대비 22배 — 주식증여 2,550억이 비현금 가산</td></tr>
    </tbody>
  </table>
  </div>
  <p class="tnote">모든 값은 각 보고서 연결 현금흐름표 명시(2025 연간 기말 현금은 요약재무 현금성자산 참고<sup class="src">E</sup>). 비교 참고: 2023 연간 영업 +3,106 / 투자 −4,708 / 재무 −111.</p>

  <div class="chart-card">
    <div class="ct">활동별 현금흐름 추이 (누적 기준)</div>
    <div class="cs">억원 · 영업CF는 2024 상반기 적자를 저점으로 회복 → 2026 1Q +1,503억 · 2025년은 차입 확대(재무 유입)로 투자 조달</div>
    <div class="chart-box"><canvas id="chCF"></canvas></div>
  </div>

  <div class="note">
    <b>이익과 현금의 괴리 — 이 회사를 읽는 열쇠.</b> 9개 분기 내내 순이익은 요동쳤지만(적자전환 2회) <b>연간 영업현금흐름은 한 번도 적자가 없었습니다</b>(2024 +1,516억 → 2025 +1,075억 → 2026 1Q +1,503억). 순이익을 무너뜨린 주범 — 무형자산 손상(2024년 897억, 2025년 2,686억), 파생·환율 평가손실, 주식보상 2,550억 — 이 모두 <b>현금 유출 없는 비현금 비용</b>이기 때문입니다. 기말 현금은 3,149억(2024.03)에서 7,544억(2026.03)으로 오히려 2.4배 늘었습니다. 다만 2025년 이후 성장 투자를 차입(재무CF +1,874억)으로 조달하는 구조 전환은 관찰 대상입니다.
  </div>
</section>

<!-- ───────────────────────── 04 재무건전성 ───────────────────────── -->
<section id="s4">
  <div class="sec-head"><span class="sec-no">04</span><h2>재무건전성 — 부채비율 · 유동비율 · 자기자본비율</h2><span class="sec-note">각 기말 기준 · 비율은 모두 산출치 <span class="tag-e">E</span></span></div>

  <div class="tbl-wrap">
  <table>
    <thead><tr>
      <th>기말</th><th>부채비율</th><th>유동비율</th><th>자기자본비율</th><th>자산총계(억)</th><th>부채총계(억)</th><th>자본총계(억)</th>
    </tr></thead>
    <tbody>
      <tr><td>2023.12 (기준)</td><td>71.9%<sup class="src">E</sup></td><td>106.6%<sup class="src">E</sup></td><td>58.2%<sup class="src">E</sup></td><td>53,457</td><td>22,358</td><td>31,099</td></tr>
      <tr><td>2024.03</td><td>67.6%<sup class="src">E</sup></td><td>98.3%<sup class="src">E</sup></td><td>59.7%<sup class="src">E</sup></td><td>52,906</td><td>21,348</td><td>31,558</td></tr>
      <tr><td>2024.06</td><td>59.2%<sup class="src">E</sup></td><td>121.0%<sup class="src">E</sup></td><td>62.8%<sup class="src">E</sup></td><td>51,407</td><td>19,126</td><td>32,281</td></tr>
      <tr><td>2024.09</td><td>61.4%<sup class="src">E</sup></td><td>137.1%<sup class="src">E</sup></td><td>62.0%<sup class="src">E</sup></td><td>52,050</td><td>19,802</td><td>32,248</td></tr>
      <tr><td>2024.12</td><td>55.9%<sup class="src">E</sup></td><td>215.1%<sup class="src">E</sup></td><td>64.1%<sup class="src">E</sup></td><td>54,792</td><td>19,654</td><td>35,138</td></tr>
      <tr class="hl"><td>2025.03</td><td>54.4%<sup class="src">E</sup></td><td>217.9%<sup class="src">E</sup></td><td>64.8%<sup class="src">E</sup></td><td>55,175</td><td>19,439</td><td>35,736</td></tr>
      <tr class="hl"><td>2025.09</td><td>61.5%<sup class="src">E</sup></td><td>322.6%<sup class="src">E</sup></td><td>61.9%<sup class="src">E</sup></td><td>56,580</td><td>21,553</td><td>35,027</td></tr>
      <tr class="hl"><td>2025.12</td><td>54.5%<sup class="src">E</sup></td><td>321.9%<sup class="src">E</sup></td><td>64.7%<sup class="src">E</sup></td><td>54,855</td><td>19,340</td><td>35,515</td></tr>
      <tr class="warn-row"><td>2026.03</td><td>64.3%<sup class="src">E</sup></td><td>226.4%<sup class="src">E</sup></td><td>60.9%<sup class="src">E</sup></td><td>59,260</td><td>23,182<sup class="src">E</sup></td><td>36,078</td></tr>
    </tbody>
  </table>
  </div>
  <p class="tnote">자산·부채·자본·유동항목은 각 보고서 연결 재무상태표 명시값, 비율은 이를 나눈 산출치<sup class="src">E</sup>. 2026.03 부채총계는 자산−자본 차감 산출<sup class="src">E</sup>. 참고: 2022.12 부채비율 66.3% · 유동비율 249.1% · 자기자본비율 60.1%.</p>

  <div class="chart-card">
    <div class="ct">부채비율 vs 유동비율 vs 자기자본비율 추이</div>
    <div class="cs">% · 유동비율이 2024.03 저점(98%)에서 322%까지 급개선 후 2026.03 226%로 조정 — CB 조기상환·만기 장기화의 결과</div>
    <div class="chart-box"><canvas id="chFin"></canvas></div>
  </div>

  <div class="note warn">
    <b>판정 — 손익의 격변과 무관하게 재무는 우량, 다만 방향성 주시.</b> 9개 분기 최저 유동비율은 2024.03의 98.3%(유동성전환사채 3,621억 등 1년 내 차입성 부채 약 8,300억<sup class="src">E</sup>)였으나, 3회차 CB 조기상환 + 4회차 CB(4,000억, 전환가 218,000원, 만기 2029.10) 차환으로 만기를 장기화하며 2025년말 유동비율 322%까지 개선됐습니다. 대규모 순손실(2025 −2,544억)에도 자본총계는 유상증자·CB 전환 등으로 오히려 증가(3.11조→3.61조). 다만 ① 장기차입 3,860→6,832억 확대, ② 2026.03 부채비율 반등(54.5%→64.3%, 유동부채 급증), ③ 이익잉여금 감소(1조1,547억→9,748억)는 관찰 대상입니다.
  </div>
</section>

<!-- ───────────────────────── 05 판매관리비 ───────────────────────── -->
<section id="s5">
  <div class="sec-head"><span class="sec-no">05</span><h2>판매관리비</h2><span class="sec-note">단위: 억원 · 연결 주석 명시</span></div>

  <div class="tbl-wrap">
  <table>
    <thead><tr>
      <th>기간</th><th>판관비</th><th>YoY</th><th>판관비율(매출 대비)</th><th>매출 증가율</th><th>레버리지 판정</th>
    </tr></thead>
    <tbody>
      <tr><td>2023 연간 (기준)</td><td>7,134</td><td class="up">+17.8%<sup class="src">E</sup></td><td>32.8%<sup class="src">E</sup></td><td>+22.6%</td><td style="font-family:'IBM Plex Sans KR';text-align:left">정레버리지 (비용↑ &lt; 매출↑)</td></tr>
      <tr><td>2024 1Q</td><td>1,628</td><td class="up">+4.2%<sup class="src">E</sup></td><td>45.1%<sup class="src">E</sup></td><td class="dn">−12.1%</td><td style="font-family:'IBM Plex Sans KR';text-align:left">역레버리지 (매출↓ 비용↑)</td></tr>
      <tr><td>2024 상반기</td><td>3,578</td><td class="up">+4.2%<sup class="src">E</sup></td><td>35.7%<sup class="src">E</sup></td><td class="dn">−2.9%</td><td style="font-family:'IBM Plex Sans KR';text-align:left">역레버리지</td></tr>
      <tr><td>2024 1~3Q</td><td>5,441</td><td class="up">+5.1%<sup class="src">E</sup></td><td>35.6%<sup class="src">E</sup></td><td class="dn">−2.6%</td><td style="font-family:'IBM Plex Sans KR';text-align:left">역레버리지</td></tr>
      <tr><td>2024 연간</td><td>7,758</td><td class="up">+8.8%</td><td>34.4%<sup class="src">E</sup></td><td class="up">+3.6%</td><td style="font-family:'IBM Plex Sans KR';text-align:left">역레버리지 (매출↑ &lt; 비용↑)</td></tr>
      <tr class="hl"><td>2025 1Q</td><td>1,965</td><td class="up">+20.7%</td><td>39.3%<sup class="src">E</sup></td><td class="up">+38.7%</td><td style="font-family:'IBM Plex Sans KR';text-align:left">정레버리지 (판관비율 45.1→39.3%)</td></tr>
      <tr class="hl"><td>2025 1~3Q</td><td>6,587</td><td class="up">+21.1%<sup class="src">E</sup></td><td>34.1%<sup class="src">E</sup></td><td class="up">+26.4%</td><td style="font-family:'IBM Plex Sans KR';text-align:left">정레버리지 — 다만 적자 원인은 매출원가</td></tr>
      <tr class="hl"><td>2025 연간</td><td>8,865</td><td class="up">+14.3%</td><td>33.5%<sup class="src">E</sup></td><td class="up">+17.5%</td><td style="font-family:'IBM Plex Sans KR';text-align:left">정레버리지 — 이익 붕괴는 손상차손(기타비용)</td></tr>
      <tr class="warn-row"><td>2026 1Q (공시)</td><td>4,953</td><td class="up">+152.0%</td><td>70.9%<sup class="src">E</sup></td><td class="up">+39.5%</td><td style="font-family:'IBM Plex Sans KR';text-align:left">일회성 주식증여 2,550억 포함 — 왜곡</td></tr>
      <tr class="warn-row"><td>2026 1Q (일회성 제외)<sup class="src">E</sup></td><td>≈2,400<sup class="src">E</sup></td><td class="up">≈+22%<sup class="src">E</sup></td><td>≈34%<sup class="src">E</sup></td><td class="up">+39.5%</td><td style="font-family:'IBM Plex Sans KR';text-align:left">정레버리지 — 정상 범위 복귀</td></tr>
    </tbody>
  </table>
  </div>
  <p class="tnote">판관비는 각 보고서 주석 명시값. 2026 1Q 일회성 제외치는 주식증여 2,550억 중 판관비 배분분을 개략 차감한 산출치<sup class="src">E</sup>(비용은 원가·판관비에 걸쳐 배분되어 정확 분해는 보고서 미기재).</p>

  <div class="chart-card">
    <div class="ct">판관비율 추이 (매출 대비 %)</div>
    <div class="cs">막대: 판관비(억원, 좌축) · 선: 판관비율(%, 우축) — 2024년 역레버리지 → 2025년 외형 성장으로 개선 → 2026 1Q 일회성 급등</div>
    <div class="chart-box"><canvas id="chSGA"></canvas></div>
  </div>

  <div class="note">
    <b>구성 변화 3막.</b> ① <b>2024년(역레버리지)</b>: 매출이 줄거나 정체하는데 무형자산상각(+102억)·급여(+192억)·세금과공과가 늘며 판관비 고정비화 — 이익률 훼손의 한 축. 대손상각비가 2→30억(+1,308%)으로 급증한 채권 경고도 등장. ② <b>2025년(정레버리지, 그러나…)</b>: 판관비율은 34% 안팎으로 오히려 개선. 이익 붕괴의 주범은 판관비가 아니라 <b>매출원가(3Q GPM 45.6%→27.7%)와 손상차손(기타비용 5,063억)</b>. 지급수수료 +43.6%·대손상각비 +338%(1~3Q)는 대형 활동에 비용이 연동되는 구조를 노출. ③ <b>2026 1Q(일회성 왜곡)</b>: 판관비 +152%의 실체는 주식증여 2,550억. 이를 걷어내면 급여 +554억·수수료 +253억·운반비 +110억의 정상 증가로, 매출 +39.5%에 수반된 범위입니다.
  </div>
</section>

<!-- ───────────────────────── 06 수출(해외) 데이터 ───────────────────────── -->
<section id="s6">
  <div class="sec-head"><span class="sec-no">06</span><h2>수출(해외 매출) 데이터 — 성장의 엔진</h2><span class="sec-note">단위: 억원 · 엔터업 특성상 '수출' 대신 지역별 매출로 공시</span></div>

  <div class="kpis">
    <div class="kpi"><div class="l">2025 해외 매출</div><div class="v">19,271<small> 억원</small></div><div class="d up">▲ 비중 72.7% · 사상 최고권</div></div>
    <div class="kpi"><div class="l">2026 1Q 해외 비중</div><div class="v">72.4<small> %</small></div><div class="d up">▲ 2023년 63.8% → 구조적 상승</div></div>
    <div class="kpi"><div class="l">최대 지역 — 아시아 (2025)</div><div class="v">10,764<small> 억원</small></div><div class="d up">▲ +28.7% YoY · 비중 40.6%</div></div>
    <div class="kpi"><div class="l">북미 매출 (2025)</div><div class="v">6,329<small> 억원</small></div><div class="d up">▲ +18.9% YoY · 비중 23.9%</div></div>
    <div class="kpi"><div class="l">국내 매출 (2025)</div><div class="v">7,228<small> 억원</small></div><div class="d dn">▼ −4.8% YoY · 3년 연속 감소</div></div>
  </div>

  <h3>지역별 매출 추이 <span class="u">각 보고서 지역별 매출표 명시 · 해외 비중 = (합계−국내)/합계 산출<span class="tag-e">E</span></span></h3>
  <div class="tbl-wrap">
  <table>
    <thead><tr>
      <th>기간</th><th>국내</th><th>아시아</th><th>북미</th><th>기타</th><th>합계</th><th>해외 비중</th>
    </tr></thead>
    <tbody>
      <tr><td>2022 연간</td><td>5,944</td><td>5,662</td><td>5,497</td><td>653</td><td>17,762</td><td>66.5%<sup class="src">E</sup></td></tr>
      <tr><td>2023 연간</td><td>7,883</td><td>7,460</td><td>5,480</td><td>927</td><td>21,781</td><td>63.8%<sup class="src">E</sup></td></tr>
      <tr><td>2024 1Q</td><td>1,317</td><td>1,322</td><td>718</td><td>252</td><td>3,609</td><td>63.5%<sup class="src">E</sup></td></tr>
      <tr><td>2024 상반기</td><td>3,602</td><td>3,463</td><td>2,374</td><td>573</td><td>10,014</td><td>64.0%<sup class="src">E</sup></td></tr>
      <tr><td>2024 1~3Q</td><td>5,402</td><td>5,526</td><td>3,433</td><td>929</td><td>15,290</td><td>64.7%<sup class="src">E</sup></td></tr>
      <tr><td>2024 연간</td><td>7,591</td><td>8,365</td><td>5,323</td><td>1,253</td><td>22,532*</td><td>66.3%<sup class="src">E</sup></td></tr>
      <tr class="hl"><td>2025 1Q</td><td>1,430</td><td>1,821</td><td>1,332</td><td>422</td><td>5,006</td><td>71.4%<sup class="src">E</sup></td></tr>
      <tr class="hl"><td>2025 1~3Q</td><td>5,143</td><td>7,761</td><td>4,791</td><td>1,639</td><td>19,334</td><td>73.4%<sup class="src">E</sup></td></tr>
      <tr class="hl"><td>2025 연간</td><td>7,228</td><td>10,764</td><td>6,329</td><td>2,073</td><td>26,499</td><td>72.7%<sup class="src">E</sup></td></tr>
      <tr class="warn-row"><td>2026 1Q</td><td>1,925</td><td colspan="3" style="text-align:center">해외 합계 5,058<sup class="src">E</sup> (지역 세분 미기재)</td><td>6,983</td><td>72.4%<sup class="src">E</sup></td></tr>
    </tbody>
  </table>
  </div>
  <p class="tnote">* 2024 연간 지역별 합계 22,532억은 계약수익 기준으로 손익계산서 매출(22,556억)과 소폭 차이(전대 임대료 등 별도 소계). 2026 1Q는 국내(1,925억, 27.6%) 명시·해외는 차감 산출<sup class="src">E</sup>.</p>

  <div class="grid2">
    <div class="chart-card">
      <div class="ct">연간 지역별 매출 구성 &amp; 해외 비중</div>
      <div class="cs">누적막대: 지역별 매출(억원) · 선: 해외 비중(%) — 아시아가 2024년부터 국내를 추월, 최대 시장으로</div>
      <div class="chart-box"><canvas id="chGeo"></canvas></div>
    </div>
    <div class="chart-card">
      <div class="ct">2025 품목별 매출 — 믹스 전환</div>
      <div class="cs">억원 · 공연 +69.4% · MD +35.8% vs 음반/음원 −10.2% — '앨범 중심 → 공연·MD 중심' 이동</div>
      <div class="chart-box"><canvas id="chMix"></canvas></div>
    </div>
  </div>

  <div class="note">
    <b>해석 — 해외 비중 64% → 73%의 양면.</b> BTS 공백기(2024)의 매출 감소가 국내에 집중된 반면 해외는 방어됐고, 2025년에는 아시아(+28.7%)·기타국가(+65.4%)·북미(+18.9%)가 모두 성장하며 <b>해외 비중이 사상 최고권(72~73%)</b>에 도달했습니다. 세븐틴·TXT의 일본·아시아 투어, 위버스 글로벌 결제, 캣츠아이 등 현지 IP가 견인<sup class="src">E</sup>. 품목 믹스도 음반/음원(2025 −10.2%)에서 공연(+69.4%)·MD(+35.8%)로 이동 중입니다. 대가는 <b>환율 민감도</b> — 보고서 명시 기준 USD 10% 변동 시 세후이익 ±793억, JPY 10% 변동 시 ±133억(2025 사업보고서). 또한 해외 대형 투어는 매출만큼 현지 원가도 키워 2025 3Q 매출원가 폭증(영업적자)의 배경이 됐습니다.
  </div>
</section>

<!-- ───────────────────────── 07 리스크 요인 ───────────────────────── -->
<section id="s7">
  <div class="sec-head"><span class="sec-no">07</span><h2>경영진·보고서 언급 리스크 요인</h2><span class="sec-note">9개 분기 보고서 기재 사항 기반 5선 (+참고 1)</span></div>

  <div class="risk-grid">
    <div class="risk-card">
      <div class="rt"><span class="badge b-high">HIGH</span><span class="rn">① 아티스트 IP 집중 — 활동 주기에 실적이 연동</span></div>
      <p>전 기간 보고서가 "매출 비중은 앨범 발매·공연 개최 여부에 따라 매 분기 상이"함을 반복 명시. BTS 완전체 공백으로 2024 1Q 영업이익 −72.6%, 음반 발매 후 3~4개월에 수요가 집중·급감하는 짧은 상품 주기(2026 1Q 보고서 명시). 써클차트 Top100 점유율 42.3%(2023)→30.3%(2025) 하락. 2026년 BTS 컴백이 최대 상방이자, 지연 시 최대 하방.</p>
      <div class="quote">출처: 각 보고서 사업의 개요 · 2025 사업보고서 시장점유율 · 2026 1Q 상품주기 기재</div>
    </div>
    <div class="risk-card">
      <div class="rt"><span class="badge b-high">HIGH</span><span class="rn">② 무형자산·영업권 손상 — 리스크가 두 해 연속 현실화</span></div>
      <p>연이은 M&amp;A로 무형자산이 자산의 36~44%(약 2.0~2.2조)를 점유, 핵심감사사항도 '영업권 손상평가'. 2024년 손상 897억으로 연결 순이익 적자전환, 2025년에는 무형 1,637억 + 투자주식 824억 + 유형 225억 = <b>2,686억 손상으로 순손실 −2,544억</b>. 잔액이 여전히 커(2026.03 무형 2조493억) 추가 손상 가능성 상존.</p>
      <div class="quote">출처: 각 사업보고서 주석(기타비용)·감사보고서 핵심감사사항</div>
    </div>
    <div class="risk-card">
      <div class="rt"><span class="badge b-high">HIGH</span><span class="rn">③ 어도어·뉴진스 분쟁 — 지배구조·IP 리스크 장기화</span></div>
      <p>2024.4 감사 착수 이후 어도어 비지배지분 20% 관련 <b>주주간계약 해지 확인의 소가 2026년까지 계류</b>(각 보고서 명시). 풋·콜옵션의 존부가 소송 결과로 결정. 뉴진스 IP 이탈·평판·회계처리 불확실성이 2024년 주가 급락(−34%)의 직접 원인이었고, 이후에도 멀티 레이블 지배구조 신뢰의 시금석으로 남아 있음.</p>
      <div class="quote">출처: 각 보고서 주석(약정사항·우발채무) — 소송 계류 명시 + 외부 보도<sup class="src" style="color:#27435C">W</sup></div>
    </div>
    <div class="risk-card">
      <div class="rt"><span class="badge b-mid">MID</span><span class="rn">④ 환율변동위험 — 해외 매출 72%의 구조적 노출</span></div>
      <p>"영업활동과 해외 종속기업 순투자로 환율변동위험에 노출"을 전 기간 명시. 민감도는 해마다 확대 — USD 10% 변동 시 세후이익 ±182억(2024) → <b>±793억(2025)</b>, JPY ±68억 → ±133억. 2024 3Q 순이익 붕괴(금융비용 629억)의 배경에도 파생·환율 평가손실이 자리. 환율은 손익 양방향으로 작동.</p>
      <div class="quote">출처: 각 보고서 재무위험관리(시장위험 — 환율 민감도) 명시</div>
    </div>
    <div class="risk-card">
      <div class="rt"><span class="badge b-mid">MID</span><span class="rn">⑤ 순이익 변동성 — 금융·손상·일회성이 매 분기 손익을 왜곡</span></div>
      <p>9개 분기 중 영업 외 요인으로 순이익이 왜곡된 분기가 5개: 3Q24(금융비용 629억), 4Q24(손상 897억), 4Q25(손상 2,686억), 1Q26(주식보상 2,550억), 1Q25(금융수익 987억으로 순이익 과대). 다수 풋옵션 약정(어도어 20%·쏘스뮤직 20%·플레디스·케이오지 등)과 소송(피고 7건·소가 288억)이 잠재 변동 요인. <b>순이익보다 영업이익·영업CF 기준 평가가 필수.</b></p>
      <div class="quote">출처: 각 보고서 포괄손익계산서·주석(약정·우발부채·소송)</div>
    </div>
    <div class="risk-card">
      <div class="rt"><span class="badge b-low">참고</span><span class="rn">⑥ 신사업(테크) 적자·차입 확대 (구조적 배경)</span></div>
      <p>게임 등 '테크 기반 미래성장' 부문 적자 지속(2024 −564억 → 2025 1~3Q −491억 → 1Q26 −168억). 성장 투자를 장기차입 확대(3,860→6,832억)로 조달, 금리 1% 상승 시 세후이익 −11억·연 이자비용 494억. 전환사채는 전환 진행으로 잔액 786억까지 축소(2026 1Q) — 희석은 일부 현재화, 부담은 완화.</p>
      <div class="quote">출처: 부문 정보 주석 · 현금흐름표 · 재무위험관리(이자율)</div>
    </div>
  </div>
</section>

<!-- ───────────────────────── 08 일회성 요인 타임라인 ───────────────────────── -->
<section id="s8">
  <div class="sec-head"><span class="sec-no">08</span><h2>주목할 변화 · 일회성 요인 타임라인</h2><span class="sec-note">9개 분기의 변곡점</span></div>

  <div class="tl">
    <div class="tl-item neg">
      <div class="td">2024 1Q</div>
      <div class="tt">BTS 완전체 군 복무 공백 첫 온기 반영 — 매출 −12.1% · OPM 4.0% 저점</div>
      <p>레이블만 흑자(+407억), 영업CF −679억. 파생상품부채 상환 −427억(연중 지속 유출)과 FVPL 평가손실 213억이 겹침. 전년(1Q23) 금융수익 1,321억의 고기저도 순이익 YoY를 왜곡.</p>
    </div>
    <div class="tl-item neg">
      <div class="td">2024.04.22</div>
      <div class="tt">⚠ 어도어(민희진) 경영권 분쟁 발발 — 주가 당일 −7.8%<sup class="src" style="color:#27435C">W</sup></div>
      <p>감사 착수 → 해임 → 주주간계약 해지 소송으로 확전. 뉴진스 IP 불확실성이 이후 2년간 밸류에이션 할인 요인으로 고착. 소송은 2026년 현재도 계류.</p>
    </div>
    <div class="tl-item">
      <div class="td">2024 2Q~3Q</div>
      <div class="tt">톱라인 저점 통과(2Q 매출 6,405억 당시 최대) + '하이브 2.0' 부문 재편</div>
      <p>보고부문을 음악·플랫폼·테크로 재정의(3Q). 첫 현금배당 집행(주당 700원, 292억) + 자기주식 취득 261억. 3Q는 금융비용 629억(전년 32억)으로 연결순이익 14억(−98.6%) — 순금융손익 약 1,670억 스윙.</p>
    </div>
    <div class="tl-item caution">
      <div class="td">2024.10~11</div>
      <div class="tt">4회차 CB 4,000억 발행(전환가 218,000원) · 3회차 CB 3,585억 조기상환</div>
      <p>0% 금리 CB 차환으로 만기 장기화(2029.10). 유동비율 107%→215% 급개선의 핵심. 발행 당시 전환가 385,230원 대비 주가 반토막이던 3회차 풋옵션 리스크 해소.</p>
    </div>
    <div class="tl-item neg">
      <div class="td">2024 4Q</div>
      <div class="tt">⚠ 무형자산 손상차손 897억 + 관계기업 손상 145억 — 연결 순이익 적자전환(−34억)</div>
      <p>매출은 사상 최대(연 22,556억·4Q 7,264억<sup class="src">E</sup>)인데 연말 손상 테스트가 순이익을 지움. 전년 관계기업처분이익 1,467억·FVPL처분이익 924억 소멸의 고기저도 겹침. 손상은 비현금 — 영업CF는 +1,516억 흑자.</p>
    </div>
    <div class="tl-item">
      <div class="td">2025.06</div>
      <div class="tt">BTS 멤버 전원 전역 완료 — 완전체 복귀 카운트다운 시작<sup class="src" style="color:#27435C">W</sup></div>
      <p>2Q25는 진·제이홉 솔로 투어, 세븐틴·TXT 흥행으로 매출 7,056억<sup class="src">E</sup>·OPM 9.3%<sup class="src">E</sup>의 연중 최고 마진. 위버스 MAU 1,200만 사상 최고.</p>
    </div>
    <div class="tl-item neg">
      <div class="td">2025 3Q</div>
      <div class="tt">⚠ 분기 영업적자 −422억 — 매출 사상 최대급(7,272억)인데 원가가 앞섬</div>
      <p>신인 데뷔(코르티스 등) 초기비용·대형 월드투어 원가·북미 구조 재편이 집중되며 GPM 45.6%→27.7% 급락. 1년 전(순이익만 붕괴)과 정반대로 영업 자체가 적자 — '성장의 비용 청구서'.</p>
    </div>
    <div class="tl-item">
      <div class="td">2025 연간</div>
      <div class="tt">위버스(플랫폼) 흑자 전환 + 주주환원 정책 전환(FCF 30%·최소 DPS 500원)</div>
      <p>플랫폼 부문 −148억 → +40억(1~3Q) → +11억(1Q26). 배당 기준을 순이익→연결 FCF로 변경, K-콘텐츠 최초 최소배당제 도입 — 순손실에도 DPS 200→500원 인상.</p>
    </div>
    <div class="tl-item neg">
      <div class="td">2025 4Q</div>
      <div class="tt">⚠ 대규모 손상차손 2,686억(무형 1,637 + 투자주식 824 + 유형 225) — 연결 순손실 −2,544억</div>
      <p>기타비용이 1,311→5,063억으로 급증. 4Q 단독 지배순손실 −2,653억<sup class="src">E</sup>. 대부분 비현금으로 영업CF +1,075억 흑자 유지 — 2026년 BTS 복귀를 앞둔 '기저(reset)의 해'로 해석되는 배경.</p>
    </div>
    <div class="tl-item caution">
      <div class="td">2026.02~03</div>
      <div class="tt">방시혁 최대주주 546,120주 무상증여 → 1Q26 주식보상비용 2,550억 일시 인식</div>
      <p>전 임직원 성과보상 재원(이사회 2026.2.12, 취득 3.31). 현금 유출 없는 회계 비용으로 공시 영업손실 −1,966억의 직접 원인 — 회사는 조정영업이익 585억(+170%)을 별도 명시 공시. 최대주주 지분 30.86%→28.86%.</p>
    </div>
    <div class="tl-item">
      <div class="td">2026 1Q</div>
      <div class="tt">CB 전환 진행(잔액 786억) · 발행주식 43,102,249주 · 3월 BTS 완전체 신보 예고<sup class="src" style="color:#27435C">W</sup></div>
      <p>전환으로 주식발행초과금 +1,124억 유입, 잠재 희석 일부 현재화. 증권가는 82회 규모 월드투어 등으로 2026E 매출 4.15~4.65조 전망 — 하반기 컴백·투어 실현이 관건.</p>
    </div>
  </div>
</section>

<!-- ───────────────────────── 09 분기별 핵심 요약 ───────────────────────── -->
<section id="s9">
  <div class="sec-head"><span class="sec-no">09</span><h2>분기별 핵심 요약 — 9개 분기 한눈에</h2><span class="sec-note">각 분기·사업보고서 기반</span></div>

  <div class="q-grid">
    <div class="q-card">
      <div class="qh"><span class="qn">1Q24</span><span class="qv dn">매출 −12.1% · OPM 4.0%</span></div>
      <p>BTS 공백 첫 분기이자 9개 분기의 손익 저점. 매출 3,609억·영업이익 144억(−72.6%). 레이블만 흑자, 영업CF −679억, 유동비율 98%<sup class="src">E</sup>. 보고서 제출 직전 어도어 사태 발발 — 숫자 밖 리스크가 더 컸던 분기.</p>
    </div>
    <div class="q-card">
      <div class="qh"><span class="qn">2Q24</span><span class="qv up">매출 +3.1% · 저점 통과</span></div>
      <p>단독 매출 6,405억으로 당시 사상 최대 — 톱라인 방향 전환. 그러나 OPM 7.9%로 전년(13.1%) 절반: 신사업(게임·테크) 투자·플랫폼 적자 확대. 첫 현금배당(주당 700원) 집행.</p>
    </div>
    <div class="q-card">
      <div class="qh"><span class="qn">3Q24</span><span class="qv dn">순이익 −98.6%</span></div>
      <p>매출 5,278억·OPM 10.3%로 영업은 회복했으나 금융비용 629억(전년 32억)에 연결순이익 14억으로 증발. 슈가 논란·뉴진스 라이브 등 악재 중첩. 영업CF는 누적 +495억 흑자 회복 — 이익·현금 괴리의 시작.</p>
    </div>
    <div class="q-card">
      <div class="qh"><span class="qn">4Q24</span><span class="qv dn">손상 897억 · 연간 적자전환</span></div>
      <p>단독 매출 7,264억<sup class="src">E</sup>로 분기 최대·OPM 8.9%<sup class="src">E</sup>. 그러나 무형자산손상 897억에 지배순이익 −288억<sup class="src">E</sup>, 연간 연결 순이익 −34억 적자전환. 4회차 CB 차환으로 유동비율 215% 급개선.</p>
    </div>
    <div class="q-card">
      <div class="qh"><span class="qn">1Q25</span><span class="qv up">매출 +38.7% · 반등 확인</span></div>
      <p>매출 5,006억·영업이익 216억(+50.3%)으로 저점 통과를 공식 확인. 영업CF 흑자 전환(+748억 개선), 계약부채 +21.5%로 매출 가시성↑. 다만 OPM 4.3% 정체, 순이익 602억은 금융수익(987억) 의존.</p>
    </div>
    <div class="q-card">
      <div class="qh"><span class="qn">2Q25<sup class="src">E</sup></span><span class="qv up">OPM 9.3% · 연중 최고</span></div>
      <p>매출 7,056억<sup class="src">E</sup>·영업이익 659억<sup class="src">E</sup>의 최고 분기. BTS 진·제이홉 솔로 투어, 세븐틴·TXT·르세라핌 흥행, 위버스 MAU 사상 최고. 6월 BTS 전원 전역 — 완전체 카운트다운. (반기보고서 미제공 — 산출치)</p>
    </div>
    <div class="q-card">
      <div class="qh"><span class="qn">3Q25</span><span class="qv dn">영업적자 −422억</span></div>
      <p>매출 7,272억 사상 최대급인데 GPM 27.7%로 급락하며 영업·순이익 동반 적자. 신인 데뷔·투어 원가·북미 재편 비용의 집중 — 1년 전과 정반대로 '영업 자체'가 무너진 분기. 위버스는 흑자 전환(누적 +40억).</p>
    </div>
    <div class="q-card">
      <div class="qh"><span class="qn">4Q25</span><span class="qv dn">순손실 −2,653억<sup class="src">E</sup></span></div>
      <p>영업이익은 소폭 흑자(40억<sup class="src">E</sup>) 복귀했으나 손상차손 2,686억 집중 반영으로 대규모 순손실. 연간 매출 2조6,499억 창사 최대 + 연결 순손실 −2,544억의 극단적 조합. DPS 500원(2.5배 인상) 발표.</p>
    </div>
    <div class="q-card">
      <div class="qh"><span class="qn">1Q26</span><span class="qv up">조정 OP 585억 (+170%)</span></div>
      <p>매출 6,983억(+39.5%) 1분기 사상 최대. 공시 영업손실 −1,966억은 주식증여 2,550억(비현금 일회성) 탓 — 조정 OPM 8.4%로 실체는 대폭 개선. 위버스 흑자 지속, 영업CF +1,503억(22배), 현금 7,544억. 관건은 하반기 BTS 컴백.</p>
    </div>
  </div>

  <div class="note">
    <b>9개 분기 관통 서사.</b> ① <b>2024년 = 공백과 분쟁의 해</b>: BTS 공백 저점(1Q) → 톱라인 회복(2Q~4Q)에도 금융비용(3Q)·손상(4Q)이 순이익을 지움, 어도어 분쟁이 멀티플을 짓누름. ② <b>2025년 = 성장과 손상의 해</b>: 매출 +17.5% 창사 최대·해외 비중 73%로 재성장을 증명했으나, 공격적 신인·글로벌 투자 비용(3Q 영업적자)과 대규모 손상(4Q)으로 회계상 최악의 순손실. ③ <b>2026년 = 리셋 후 검증의 해</b>: 일회성을 걷어낸 조정 실적(+170%)과 위버스 흑자·현금 창출력은 펀더멘털 개선을 가리키며, 남은 것은 BTS 완전체 컴백·투어의 실현입니다.
  </div>
</section>

<!-- ───────────────────────── 10 주가 & 밸류에이션 ───────────────────────── -->
<section id="s10">
  <div class="sec-head"><span class="sec-no">10</span><h2>주가 흐름 &amp; PER · PSR 투자 적합도</h2><span class="sec-note">주가·전망치는 외부(웹) 자료 <span style="color:#27435C;font-weight:600">W</span> · 배수는 산출치 <span class="tag-e">E</span></span></div>

  <div class="chart-card">
    <div class="ct">주가 흐름 (2024.01 ~ 2026.07, 시점가)<sup class="src" style="color:#27435C">W</sup></div>
    <div class="cs">원 · 뉴스 보도·시세 시점가 기준(전 구간 외부 자료) — 등간격 시점 표기로 축척 혼용 주의 · 52주 범위 174,600~405,500원</div>
    <div class="chart-box"><canvas id="chPrice"></canvas></div>
  </div>

  <div class="tbl-wrap" style="margin-top:16px">
  <table>
    <thead><tr>
      <th>국면</th><th>기간</th><th>주가 흐름<sup class="src" style="color:#27435C">W</sup></th><th>드라이버</th>
    </tr></thead>
    <tbody>
      <tr><td>① 기대 고점</td><td>2024.01</td><td>≈250,000원 · 시총 10조</td><td style="font-family:'IBM Plex Sans KR';text-align:left">2023 사상 최대 실적 여운 · BTS 복귀 기대</td></tr>
      <tr><td>② 어도어 쇼크 + 1Q 부진</td><td>2024.04~05</td><td>238,500 → 199,900 (−16%<sup class="src">E</sup>)</td><td style="font-family:'IBM Plex Sans KR';text-align:left">감사 착수(4.22) 당일 −7.8% + 영업이익 −72.6%</td></tr>
      <tr><td>③ 악재 중첩 신저가</td><td>2024.08~09</td><td>≈165,600원 (9.6)</td><td style="font-family:'IBM Plex Sans KR';text-align:left">뉴진스 라이브·슈가 논란·CB 차환 우려 — 연초 대비 −34%</td></tr>
      <tr><td>④ 회복 반등</td><td>2024.10~2025.05</td><td>196,300 (25.1.2) → ≈250,000</td><td style="font-family:'IBM Plex Sans KR';text-align:left">4Q 회복·1Q25 실적 반등 확인 · BTS 전역 카운트다운</td></tr>
      <tr class="hl"><td>⑤ 실적·컴백 랠리</td><td>2025.06~2026.02</td><td>305,500 (25.11.10) → 405,500 (고점)</td><td style="font-family:'IBM Plex Sans KR';text-align:left">2Q 역대 실적·전원 전역·컴백 모멘텀 — 목표가 44~55만 상향</td></tr>
      <tr class="warn-row"><td>⑥ 고점 후 조정</td><td>2026.02~07</td><td>405,500 → 174,600 (6.26 저점) → 205,000 (7.3)</td><td style="font-family:'IBM Plex Sans KR';text-align:left">4Q25 손상·1Q26 일회성 비용 확인 · 모멘텀 대기 국면</td></tr>
    </tbody>
  </table>
  </div>

  <h3>밸류에이션 테이블 <span class="u">기준주가 205,000원 (2026.7.3 종가<sup class="src" style="color:#27435C">W</sup>) · 발행주식 43,102,249주 · 모든 배수는 산출치<span class="tag-e">E</span></span></h3>
  <div class="val-grid">
    <div class="val-card"><div class="l">시가총액<sup class="src">E</sup></div><div class="v">≈ 8.8조</div><div class="s">205,000원 × 43,102,249주</div></div>
    <div class="val-card"><div class="l">PER (2025 실적)</div><div class="v">N/A</div><div class="s">EPS −5,690원(명시) — 순손실로 산정 불가</div></div>
    <div class="val-card"><div class="l">PER (2026E 컨센)<sup class="src" style="color:#27435C">W</sup></div><div class="v">≈ 20배</div><div class="s">26E 지배순 4,302억(키움) 기준</div></div>
    <div class="val-card"><div class="l">PSR (2025 매출)<sup class="src">E</sup></div><div class="v">3.3배</div><div class="s">8.8조 / 2조6,499억</div></div>
    <div class="val-card"><div class="l">PSR (2026E)<sup class="src">E</sup></div><div class="v">1.9~2.1배</div><div class="s">26E 매출 4.15~4.65조(증권가) 기준</div></div>
    <div class="val-card"><div class="l">PBR<sup class="src">E</sup></div><div class="v">≈ 2.7배</div><div class="s">지배자본 3조3,142억 기준</div></div>
    <div class="val-card"><div class="l">배당수익률<sup class="src">E</sup></div><div class="v">0.24%</div><div class="s">최소 DPS 500원 / 205,000원</div></div>
    <div class="val-card"><div class="l">증권사 목표가<sup class="src" style="color:#27435C">W</sup></div><div class="v">≈38.6만</div><div class="s">평균 385,750원 · 컨센 Strong Buy · 괴리 +88%<sup class="src">E</sup></div></div>
  </div>

  <h3>밸류에이션 지표의 시계열 <span class="u">각 분기 리포트 기준시점 배수 — 모두 산출치<span class="tag-e">E</span>, 기준주가는 외부 시세<span style="color:#27435C;font-weight:600">W</span></span></h3>
  <div class="tbl-wrap">
  <table>
    <thead><tr>
      <th>기준 시점</th><th>기준주가(원)</th><th>PER (직전 확정실적)</th><th>PSR</th><th>PBR</th><th>해석</th>
    </tr></thead>
    <tbody>
      <tr><td>2024.05 (1Q24 후)</td><td>199,900</td><td>44.4배 (2023 EPS)</td><td>3.8배</td><td>≈2.8배</td><td style="font-family:'IBM Plex Sans KR';text-align:left">역성장 국면의 고PER — BTS 복귀 선반영</td></tr>
      <tr><td>2024.09 (2Q24 후)</td><td>165,600</td><td>36.8배 (2023 EPS)</td><td>3.2배</td><td>≈2.3배</td><td style="font-family:'IBM Plex Sans KR';text-align:left">어도어·CB 우려로 디레이팅 저점</td></tr>
      <tr><td>2024.11 (3Q24 후)</td><td>≈166,000</td><td>≈37배 / 연환산 135배<sup class="src">E</sup></td><td>≈3.2배</td><td>2.63배<sup class="src" style="color:#27435C">W</sup></td><td style="font-family:'IBM Plex Sans KR';text-align:left">순이익 붕괴로 PER 왜곡 — ROE 0.8%</td></tr>
      <tr><td>2025.03 (연간 확정)</td><td>≈200,000</td><td>≈885배<sup class="src">E</sup> (왜곡)</td><td>≈3.7배</td><td>≈2.6배</td><td style="font-family:'IBM Plex Sans KR';text-align:left">손상으로 PER 무의미 — EV/EBITDA ≈17배<sup class="src">E</sup></td></tr>
      <tr class="hl"><td>2025.11 (3Q25 후)</td><td>305,500</td><td>연환산 341배<sup class="src">E</sup> / 26E 36배<sup class="src" style="color:#27435C">W</sup></td><td>4.9~5.6배</td><td>≈4.0배</td><td style="font-family:'IBM Plex Sans KR';text-align:left">컴백 기대 선반영의 정점 구간</td></tr>
      <tr class="warn-row"><td>2026.07 (현재)</td><td>205,000</td><td>N/A (25 순손실) / 26E ≈20배</td><td>3.3배 (25) → 1.9~2.1배 (26E)</td><td>≈2.7배</td><td style="font-family:'IBM Plex Sans KR';text-align:left">고점 대비 −49% — 기대와 검증 사이의 중간값</td></tr>
    </tbody>
  </table>
  </div>
  <p class="tnote">PER·PSR·PBR·시가총액은 각 시점 발행주식수(2026년부터 CB 전환 반영 43,102,249주, 이전 41,652,097주)와 외부 시세로 계산한 산출치<sup class="src">E</sup>. 2024~2025년은 순이익이 손상·금융손익으로 왜곡되어 <b>순이익 PER의 유효성이 낮은 기간</b>이었음에 유의.</p>

  <div class="verdict">
    <h3>투자 적합도 종합 — "회계 손익의 롤러코스터 뒤에서, 현금과 외형은 계속 자랐다"</h3>
    <p>
      <b>펀더멘털 관점:</b> 9개 분기 동안 매출은 3,609억(1Q24 저점)에서 6,983억(1Q26)으로, 연간으로는 2조2,556억→2조6,499억(창사 최대)으로 성장했고 해외 비중은 63%→72%로 올라섰습니다. 순이익은 두 차례 적자전환(2024·2025)했지만 원인의 대부분이 <b>비현금 손상·평가·일회성 비용</b>이어서, 연간 영업현금흐름은 한 번도 적자 없이(+1,516 → +1,075 → 1Q26 +1,503억) 유지됐고 기말 현금은 7,544억까지 늘었습니다. 재무건전성(부채비율 64%·유동비율 226%)도 우량합니다. 즉 <b>회계 손실 ≠ 현금 손실</b>이 이 종목 분석의 제1원칙입니다.
    </p>
    <p style="margin-top:10px">
      <b>밸류에이션 관점:</b> 2025년 순손실로 실적 PER은 산정 불가하며, 현 주가 205,000원은 2026E 컨센서스(지배순 4,302억·매출 4.15~4.65조) 기준 PER 약 20배·PSR 1.9~2.1배 — <b>가격의 정당성이 전적으로 2026년 하반기 BTS 완전체 컴백·월드투어의 실현에 걸려 있는 구조</b>입니다. 1Q26 공연 매출 비중이 12.7%에 불과한 점은 역설적으로 상방 여력의 근거이고, 조정영업이익 +170%·위버스 흑자 전환은 컴백 이전에도 체질이 개선되고 있다는 증거입니다. 반면 무형자산 2조원대의 추가 손상 가능성, 어도어 소송 계류, 컨센서스의 컴백 선반영은 모멘텀 실패 시 하방 변동성을 키우는 하이-베타 요인입니다.
    </p>
    <p style="margin-top:10px">
      <b>체크리스트:</b> ① BTS 컴백 앨범·투어 일정의 확정과 규모(2026 하반기) → ② 무형자산 추가 손상 없이 2026년 마감 → ③ 위버스 흑자 지속·테크 적자 축소 → ④ 어도어 소송 결론. 앞의 둘이 무너지면 PSR 3배대의 하방이 열리고, 넷이 확인되면 컨센 목표가(평균 38.6만원, +88%) 레벨로의 리레이팅 경로가 열립니다. 순이익 PER이 아니라 <b>영업현금흐름·조정영업이익·부문별 손익(음악 이익 회복 + 위버스 흑자) 기준</b>으로 평가하는 것이 적절합니다.
    </p>
    <span class="pill">2025 매출 창사 최대</span>
    <span class="pill">영업CF 9개 분기 연간 무적자</span>
    <span class="pill">조정 OP +170% (1Q26)</span>
    <span class="pill y">순손실 2회 (손상·일회성)</span>
    <span class="pill y">어도어 소송 계류</span>
    <span class="pill y">BTS 모멘텀 의존</span>
  </div>
</section>

</div><!-- /wrap -->

<footer>
  <div class="wrap">
    데이터 출처 — ㈜하이브 DART 공시: 2024년 1Q·반기·3Q 분기보고서, 2024 사업보고서(제20기), 2025년 1Q·3Q 분기보고서(3Q는 2026.1.7 정정본), 2025 사업보고서(제21기), 2026년 1Q 분기보고서(제22기, 2026.05.15 제출) — 총 8건 · ⚠ 2025년 반기보고서 미포함으로 2Q25는 누적 차감 산출치<br>
    외부(웹) 자료 — 주가·시세: 뉴스1·일간스포츠·딜사이트·연합뉴스·씽크풀·Investing.com(2024.05~2026.07.03) · 증권사: NH·KB·키움·삼성·하나·교보·메리츠·신한 리포트 보도 · 2Q25 잠정실적 공시 보도<br>
    단위: 별도 표기 없으면 억원 · K-IFRS 연결 기준 · <span class="tag-e">E</span> = 산출/추정치(분기 단독 = 누적 차감 포함) · <span style="color:#27435C;font-weight:600">W</span> = 외부(웹) 자료 · 반올림 차이(±1~2억원, 2Q25는 ±수십억원) 존재 가능<br>
    본 리포트는 투자 참고용 정보 제공 자료이며 투자 권유가 아닙니다. 투자 판단과 결과의 책임은 투자자 본인에게 있습니다.
  </div>
</footer>

<script>
const C = {green:'#1E6B4F', greenL:'rgba(30,107,79,0.18)', red:'#C2452D', gold:'#B07F23', navy:'#27435C', ink:'#15241F', muted:'#67766E', grid:'#E3EAE4'};
Chart.defaults.font.family = "'IBM Plex Mono','IBM Plex Sans KR',monospace";
Chart.defaults.font.size = 11;
Chart.defaults.color = C.muted;

// 01 누적
new Chart(document.getElementById('chCum'),{
  data:{labels:['1Q24','24H1','24·3Q','2024년','1Q25','25H1ᴱ','25·3Q','2025년','1Q26'],
  datasets:[
    {type:'bar',label:'매출(누적, 억원)',data:[3609,10014,15292,22556,5006,12062,19334,26499,6983],backgroundColor:['#C7D8CE','#C7D8CE','#C7D8CE','#C7D8CE',C.green,C.green,C.green,C.green,C.gold],yAxisID:'y'},
    {type:'bar',label:'영업이익(누적, 억원)',data:[144,653,1195,1840,216,875,453,493,-1966],backgroundColor:C.ink,yAxisID:'y',barPercentage:0.45},
    {type:'line',label:'영업이익률(%)',data:[4.0,6.5,7.8,8.2,4.3,7.3,2.3,1.9,-28.1],borderColor:C.red,backgroundColor:C.red,yAxisID:'y2',tension:0.25,pointRadius:4}
  ]},
  options:{responsive:true,maintainAspectRatio:false,
    scales:{y:{grid:{color:C.grid},title:{display:true,text:'억원'}},y2:{position:'right',grid:{display:false},min:-32,max:16,title:{display:true,text:'%'}}},
    plugins:{legend:{position:'bottom'}}}
});

// 02 분기 매출+OPM
new Chart(document.getElementById('chQ'),{
  data:{labels:['1Q24','2Q24','3Q24','4Q24ᴱ','1Q25','2Q25ᴱ','3Q25','4Q25ᴱ','1Q26'],
  datasets:[
    {type:'bar',label:'분기 매출(억원)',data:[3609,6405,5278,7264,5006,7056,7272,7165,6983],
     backgroundColor:['#C7D8CE','#C7D8CE','#C7D8CE','#C7D8CE',C.green,C.green,C.green,C.green,C.gold],yAxisID:'y'},
    {type:'line',label:'영업이익률(공시, %)',data:[4.0,7.9,10.3,8.9,4.3,9.3,-5.8,0.6,-28.1],borderColor:C.red,backgroundColor:C.red,yAxisID:'y2',tension:0.25,pointRadius:4},
    {type:'line',label:'조정 OPM(1Q26, %)',data:[null,null,null,null,null,null,null,null,8.4],borderColor:C.navy,backgroundColor:C.navy,borderDash:[5,4],yAxisID:'y2',pointRadius:5,pointStyle:'rectRot'}
  ]},
  options:{responsive:true,maintainAspectRatio:false,
    scales:{y:{grid:{color:C.grid},title:{display:true,text:'억원'}},y2:{position:'right',grid:{display:false},min:-32,max:14,title:{display:true,text:'%'}}},
    plugins:{legend:{position:'bottom'}}}
});

// 02 분기 OP & 지배순이익
new Chart(document.getElementById('chQ2'),{
  type:'bar',
  data:{labels:['1Q24','2Q24','3Q24','4Q24ᴱ','1Q25','2Q25ᴱ','3Q25','4Q25ᴱ','1Q26'],
  datasets:[
    {label:'영업이익(공시, 억원)',data:[144,509,542,645,216,659,-422,40,-1966],backgroundColor:C.green},
    {label:'지배순이익(억원)',data:[172,146,64,-288,602,155,-503,-2653,-1585],backgroundColor:C.navy}
  ]},
  options:{responsive:true,maintainAspectRatio:false,
    scales:{y:{grid:{color:C.grid},title:{display:true,text:'억원'}}},
    plugins:{legend:{position:'bottom'}}}
});

// 03 현금흐름
new Chart(document.getElementById('chCF'),{
  type:'bar',
  data:{labels:['1Q24','24H1','24·1~3Q','2024년','1Q25','25·1~3Q','2025년','1Q26'],
  datasets:[
    {label:'영업활동',data:[-679,-424,495,1516,69,515,1075,1503],backgroundColor:C.green},
    {label:'투자활동',data:[275,1712,756,-104,1226,-1421,-1690,491],backgroundColor:C.gold},
    {label:'재무활동',data:[-76,-1682,-1166,-1180,-121,1949,1874,-102],backgroundColor:C.navy}
  ]},
  options:{responsive:true,maintainAspectRatio:false,
    scales:{y:{grid:{color:C.grid},title:{display:true,text:'억원'}}},
    plugins:{legend:{position:'bottom'}}}
});

// 04 재무건전성
new Chart(document.getElementById('chFin'),{
  type:'line',
  data:{labels:['2023.12','2024.03','2024.06','2024.09','2024.12','2025.03','2025.09','2025.12','2026.03'],
  datasets:[
    {label:'부채비율(%)',data:[71.9,67.6,59.2,61.4,55.9,54.4,61.5,54.5,64.3],borderColor:C.red,backgroundColor:C.red,tension:0.25,pointRadius:4},
    {label:'유동비율(%)',data:[106.6,98.3,121.0,137.1,215.1,217.9,322.6,321.9,226.4],borderColor:C.green,backgroundColor:C.green,tension:0.25,pointRadius:4},
    {label:'자기자본비율(%)',data:[58.2,59.7,62.8,62.0,64.1,64.8,61.9,64.7,60.9],borderColor:C.navy,backgroundColor:C.navy,tension:0.25,pointRadius:4}
  ]},
  options:{responsive:true,maintainAspectRatio:false,
    scales:{y:{grid:{color:C.grid},title:{display:true,text:'%'}}},
    plugins:{legend:{position:'bottom'}}}
});

// 05 판관비
new Chart(document.getElementById('chSGA'),{
  data:{labels:['2023년','1Q24','24H1','24·1~3Q','2024년','1Q25','25·1~3Q','2025년','1Q26','1Q26조정ᴱ'],
  datasets:[
    {type:'bar',label:'판관비(억원)',data:[7134,1628,3578,5441,7758,1965,6587,8865,4953,2400],
     backgroundColor:['#C7D8CE','#C7D8CE','#C7D8CE','#C7D8CE','#C7D8CE',C.green,C.green,C.green,C.red,C.gold],yAxisID:'y'},
    {type:'line',label:'판관비율(%)',data:[32.8,45.1,35.7,35.6,34.4,39.3,34.1,33.5,70.9,34.4],borderColor:C.red,backgroundColor:C.red,yAxisID:'y2',tension:0.25,pointRadius:4}
  ]},
  options:{responsive:true,maintainAspectRatio:false,
    scales:{y:{grid:{color:C.grid},title:{display:true,text:'억원'}},y2:{position:'right',grid:{display:false},min:0,max:80,title:{display:true,text:'%'}}},
    plugins:{legend:{position:'bottom'}}}
});

// 06 지역별
new Chart(document.getElementById('chGeo'),{
  data:{labels:['2022년','2023년','2024년','2025년'],
  datasets:[
    {type:'bar',label:'국내',data:[5944,7883,7591,7228],backgroundColor:'#C7D8CE',stack:'s',yAxisID:'y'},
    {type:'bar',label:'아시아',data:[5662,7460,8365,10764],backgroundColor:C.green,stack:'s',yAxisID:'y'},
    {type:'bar',label:'북미',data:[5497,5480,5323,6329],backgroundColor:C.navy,stack:'s',yAxisID:'y'},
    {type:'bar',label:'기타',data:[653,927,1253,2073],backgroundColor:C.gold,stack:'s',yAxisID:'y'},
    {type:'line',label:'해외 비중(%)',data:[66.5,63.8,66.3,72.7],borderColor:C.red,backgroundColor:C.red,yAxisID:'y2',tension:0.25,pointRadius:4}
  ]},
  options:{responsive:true,maintainAspectRatio:false,
    scales:{y:{stacked:true,grid:{color:C.grid},title:{display:true,text:'억원'}},y2:{position:'right',grid:{display:false},min:50,max:80,title:{display:true,text:'%'}}},
    plugins:{legend:{position:'bottom'}}}
});

// 06 품목 믹스
new Chart(document.getElementById('chMix'),{
  type:'bar',
  data:{labels:['음반/음원','공연','MD/라이선싱','콘텐츠','광고/출연료','팬클럽 등'],
  datasets:[
    {label:'2024년(억원)',data:[8610,4509,4202,2873,1345,1018],backgroundColor:'#C7D8CE'},
    {label:'2025년(억원)',data:[7730,7639,5706,2588,1472,1364],backgroundColor:C.green}
  ]},
  options:{responsive:true,maintainAspectRatio:false,
    scales:{y:{grid:{color:C.grid},title:{display:true,text:'억원'}}},
    plugins:{legend:{position:'bottom'}}}
});

// 10 주가
new Chart(document.getElementById('chPrice'),{
  type:'line',
  data:{labels:['24.01','24.05','24.09','25.01','25.05','25.11','26.02','26.04','26.06','26.07'],
  datasets:[
    {label:'주가(원, 시점가ᵂ)',data:[250000,199900,165600,196300,250000,305500,405500,252500,174600,205000],
     borderColor:C.navy,backgroundColor:'rgba(39,67,92,0.10)',fill:true,tension:0.3,pointRadius:5,pointBackgroundColor:[C.navy,C.red,C.red,C.navy,C.navy,C.green,C.green,C.red,C.red,C.gold]}
  ]},
  options:{responsive:true,maintainAspectRatio:false,
    scales:{y:{grid:{color:C.grid},title:{display:true,text:'원'},ticks:{callback:v=>v.toLocaleString()}}},
    plugins:{legend:{position:'bottom'},
      tooltip:{callbacks:{label:ctx=>ctx.parsed.y.toLocaleString()+'원'}}}}
});
</script>
</body>
</html>
