<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
    <meta name="color-scheme" content="light dark" />
    <link rel="icon" href="data:," />
    <title>Survey Charts</title>
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <link href="https://fonts.googleapis.com/css2?family=Newsreader:opsz,wght@6..72,500;6..72,600;6..72,700&family=Public+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
    <style>
      button, [role="button"], select, summary, input:not([type="checkbox"], [type="radio"]) { min-height: 2rem; }
      :root {
        --bg: #f4f4f1;
        --panel: #ffffff;
        --ink: #1a222c;
        --muted: #5b6774;
        --line: #dde1e5;
        --teal: #0e7a6d;
        --amber: #bc6c06;
        --blue: #3f6d9e;
        --gray: #8a8f98;
        --chip: #eceee9;
        color-scheme: light dark;
      }
      @media (prefers-color-scheme: dark) {
        :root {
          --bg: #10151b;
          --panel: #182029;
          --ink: #e9edf2;
          --muted: #9fb0c0;
          --line: #2a3542;
          --teal: #2fae9d;
          --amber: #e0952f;
          --blue: #6f9cc7;
          --gray: #9aa1ab;
          --chip: #202a36;
        }
      }
      * { box-sizing: border-box; }
      body {
        margin: 0;
        background: var(--bg);
        color: var(--ink);
        font-family: "Public Sans", -apple-system, "Segoe UI", Roboto, sans-serif;
        font-size: 16px;
        line-height: 1.55;
      }
      .wrap { max-width: 1060px; margin: 0 auto; padding: 28px 18px 56px; }
      h1, h2 { font-family: "Newsreader", Georgia, "Times New Roman", serif; line-height: 1.15; margin: 0; }
      h1 { font-size: clamp(30px, 5.4vw, 44px); font-weight: 700; letter-spacing: -0.01em; }
      h2 { font-size: clamp(22px, 3.6vw, 28px); font-weight: 600; }
      .lede { color: var(--muted); font-size: 17px; max-width: 46em; margin: 12px 0 0; }
      .lede strong { color: var(--ink); }
      nav.jumps { display: flex; flex-wrap: wrap; gap: 8px; margin: 20px 0 4px; }
      nav.jumps a {
        display: inline-flex; align-items: center; min-height: 36px;
        padding: 6px 14px; border: 1px solid var(--line); border-radius: 999px;
        background: var(--panel); color: var(--ink); text-decoration: none;
        font-size: 14px; font-weight: 600;
      }
      nav.jumps a:hover { border-color: var(--teal); color: var(--teal); }
      .stats {
        display: grid; grid-template-columns: repeat(4, 1fr); gap: 12px; margin: 22px 0 8px;
      }
      .stat { background: var(--panel); border: 1px solid var(--line); border-radius: 10px; padding: 14px 16px; }
      .stat .num { font-family: "Newsreader", Georgia, serif; font-size: 30px; font-weight: 700; line-height: 1.1; }
      .stat .lab { color: var(--muted); font-size: 13.5px; margin-top: 4px; }
      section.chart-card {
        background: var(--panel); border: 1px solid var(--line); border-radius: 12px;
        padding: 24px 24px 20px; margin-top: 22px;
      }
      .chart-head { display: flex; align-items: baseline; gap: 12px; flex-wrap: wrap; }
      .chart-no {
        font-size: 13px; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase;
        color: var(--teal); white-space: nowrap;
      }
      .finding { color: var(--muted); margin: 8px 0 0; max-width: 52em; }
      .finding strong { color: var(--ink); }
      .chart-grid { display: grid; grid-template-columns: minmax(0, 460px) 1fr; gap: 8px 32px; align-items: center; margin-top: 10px; }
      .chart-grid.wide { grid-template-columns: 1fr; }
      figure { margin: 0; }
      figure svg { width: 100%; height: auto; display: block; }
      .legend { list-style: none; margin: 0; padding: 0; }
      .legend li { display: flex; align-items: baseline; gap: 10px; padding: 9px 0; border-bottom: 1px solid var(--line); }
      .legend li:last-child { border-bottom: none; }
      .swatch { width: 14px; height: 14px; border-radius: 4px; flex: none; position: relative; top: 2px; }
      .legend .name { font-weight: 600; }
      .legend .val { margin-left: auto; text-align: right; color: var(--muted); white-space: nowrap; font-variant-numeric: tabular-nums; }
      .legend .val strong { color: var(--ink); }
      .note { color: var(--muted); font-size: 14px; margin: 10px 0 0; max-width: 56em; }
      svg text { font-family: "Public Sans", -apple-system, sans-serif; }
      svg .pct { font-weight: 700; fill: var(--ink); }
      svg .axis-lab { fill: var(--muted); font-size: 12.5px; }
      svg .axis-title { fill: var(--ink); font-size: 13.5px; font-weight: 600; }
      svg .grid { stroke: var(--line); stroke-width: 1; }
      svg .axis { stroke: var(--muted); stroke-width: 1.2; }
      svg path.slice, svg path.seg { transition: opacity 0.15s ease; }
      svg path.slice:hover, svg path.seg:hover { opacity: 0.82; }
      svg .center-big { font-family: "Newsreader", Georgia, serif; font-weight: 700; fill: var(--ink); }
      svg .center-small { fill: var(--muted); }
      table { width: 100%; border-collapse: collapse; font-size: 14.5px; font-variant-numeric: tabular-nums; }
      caption { text-align: left; font-family: "Newsreader", Georgia, serif; font-size: 22px; font-weight: 600; padding: 0 0 6px; }
      th, td { padding: 8px 10px; border-bottom: 1px solid var(--line); text-align: right; }
      th:first-child, td:first-child { text-align: left; }
      th:nth-child(2), td:nth-child(2) { text-align: left; }
      thead th { font-size: 12.5px; text-transform: uppercase; letter-spacing: 0.04em; color: var(--muted); border-bottom: 2px solid var(--line); }
      tbody tr:hover { background: var(--chip); }
      td.blank { color: var(--muted); }
      .table-card { background: var(--panel); border: 1px solid var(--line); border-radius: 12px; padding: 24px; margin-top: 22px; }
      footer { color: var(--muted); font-size: 14px; margin-top: 26px; }
      @media (max-width: 760px) {
        .stats { grid-template-columns: repeat(2, 1fr); }
        .chart-grid { grid-template-columns: 1fr; }
        section.chart-card, .table-card { padding: 18px 16px; }
      }
      @media (max-width: 640px) {
        table, tbody, tr, td { display: block; width: 100%; }
        thead { display: none; }
        caption { display: block; }
        tbody tr { border: 1px solid var(--line); border-radius: 10px; padding: 10px 14px; margin-bottom: 10px; }
        tbody tr:hover { background: transparent; }
        td { display: flex; justify-content: space-between; gap: 16px; border-bottom: 1px solid var(--line); padding: 6px 0; text-align: right; }
        td:last-child { border-bottom: none; }
        td::before { content: attr(data-label); color: var(--muted); font-size: 13px; font-weight: 600; text-align: left; }
        td.rowhead { font-weight: 600; }
      }
    </style>
  </head>
  <body>
    <main class="wrap">
      <h1>Parents, family &amp; faith — the survey in three charts</h1>
      <p class="lede">
        All <strong>25 responses</strong> to the survey on what shaped each respondent&rsquo;s Christian
        beliefs, charted three ways: what influenced them most, how family participation compared with
        parents talking about faith, and how the age they first identified as Christian relates to
        their parents. The full data is in the table at the bottom.
      </p>

      <nav class="jumps" aria-label="On this page">
        <a href="#chart1">1 · Biggest influence</a>
        <a href="#chart2">2 · Participation vs. discussion</a>
        <a href="#chart3">3 · Parents vs. age</a>
        <a href="#data">Full data table</a>
      </nav>

      <div class="stats" aria-label="Key numbers">
        <div class="stat"><div class="num">25</div><div class="lab">respondents, in the order their answers were pasted</div></div>
        <div class="stat"><div class="num" id="stat-influence">64%</div><div class="lab">named parents / guardians / family as their biggest influence</div></div>
        <div class="stat"><div class="num" id="stat-age">7.08</div><div class="lab">average age first identified as Christian (24 answers)</div></div>
        <div class="stat"><div class="num" id="stat-equal">60%</div><div class="lab">took part with family exactly as often as parents discussed faith</div></div>
      </div>

      <section class="chart-card" id="chart1">
        <div class="chart-head"><span class="chart-no">Chart 1</span><h2>Biggest influence on their beliefs</h2></div>
        <p class="finding">
          <strong>Parents, guardians and family dominate</strong> — 16 of 25 respondents (64%).
          Personal experience is a distant second with 6 (24%), then church / youth group with 2 (8%)
          and one respondent (4%) who is not Christian.
        </p>
        <div class="chart-grid">
          <figure id="pie-fig" role="img" aria-label="Pie chart: Parents/Guardians/Family 16 of 25 (64%), Personal experience 6 (24%), Church/Youth Group 2 (8%), I am not Christian 1 (4%)."></figure>
          <ul class="legend" id="pie-legend"></ul>
        </div>
      </section>

      <section class="chart-card" id="chart2">
        <div class="chart-head"><span class="chart-no">Chart 2</span><h2>Family participation vs. parents discussing faith</h2></div>
        <p class="finding">
          Each respondent rated both on the same 1&ndash;4 scale (Rarely &rarr; Very often). For most,
          the two matched exactly: <strong>15 of 25 (60%) participated as often as their parents
          discussed faith</strong>. Participation ran ahead for 7 (28%); discussion ran ahead for
          only 3 (12%).
        </p>
        <div class="chart-grid">
          <figure id="donut-fig" role="img" aria-label="Doughnut chart: participated and discussed equally often 15 of 25 (60%), participated more often 7 (28%), discussed more often 3 (12%)."></figure>
          <ul class="legend" id="donut-legend"></ul>
        </div>
      </section>

      <section class="chart-card" id="chart3">
        <div class="chart-head"><span class="chart-no">Chart 3</span><h2>Christian parents vs. age first identified</h2></div>
        <p class="finding">
          One dot per respondent. Most — <strong>18 of the 22 plotted</strong> — gave the same
          Christian-parents answer of 2, and their ages first identifying spread from 0 to 13.
          The one respondent with an answer of 0 sits highest, at age 16.
        </p>
        <div class="chart-grid wide">
          <figure id="scatter-fig" role="img" aria-label="Scatter chart of Christian parents answer (0 to 5) against age first identified as Christian (0 to 16), 22 respondents."></figure>
        </div>
        <p class="note">
          22 of the 25 respondents are plotted. Respondents 7, 15 and 19 are left out because one of
          the two answers was blank (respondent 15 gave no age; 7 and 19 gave no Christian-parents
          answer). Where answers coincide, dots are nudged slightly apart so every respondent shows.
        </p>
      </section>

      <section class="table-card" id="data">
        <table>
          <caption>All 25 responses, as pasted</caption>
          <thead>
            <tr>
              <th scope="col">#</th>
              <th scope="col">Biggest influence</th>
              <th scope="col">Christian parents</th>
              <th scope="col">Age first identified</th>
              <th scope="col">Family participation</th>
              <th scope="col">Church attendance / month</th>
              <th scope="col">Parental encouragement</th>
              <th scope="col">Parents discussed faith</th>
            </tr>
          </thead>
          <tbody id="data-body"></tbody>
        </table>
        <p class="note">
          Averages: Christian parents <strong id="avg-parents">2.04</strong> (23 answers) ·
          Age first identified <strong id="avg-age">7.08</strong> (24 answers) ·
          Family participation <strong id="avg-fam">3.28</strong> ·
          Church attendance <strong id="avg-church">10.27</strong> (25 answers) ·
          Parental encouragement <strong id="avg-enc">3.32</strong> ·
          Parents discussed faith <strong id="avg-disc">3.08</strong>.
          Church attendance is times per month (values run 0.25&ndash;100, so it is not a 1&ndash;4
          scale). Parental encouragement, like family participation and parents discussed faith,
          is on the 1&ndash;4 scale: Rarely (1), Sometimes (2), Often (3), Very often (4).
          Blank cells were blank in the
          original answers and are shown as &ldquo;&mdash;&rdquo;.
        </p>
      </section>

      <footer>
        Source: the 25 survey responses pasted with this page&rsquo;s request — the same responses
        behind the Christian-upbringing survey workbook (22 collected answers plus the 3 generated
        sample rows, Ids 23&ndash;25 in that workbook).
      </footer>
    </main>
    <noscript><p style="padding:0 18px">This page draws its charts and data table with JavaScript — enable it to see them.</p></noscript>

    <script>
      // Single source of truth: the 25 responses exactly as pasted.
      // parents = Christian-parents answer (0-5), age = age first identified,
      // fam / disc = family participation / parents discussed faith (1-4 scales),
      // s5 = church attendance per month, s6 = parental encouragement (1-4 scale).
      // null = the cell was blank in the pasted data.
      var ROWS = [
        { inf: "Parents/Guardians/Family", parents: 5,    age: 2,    fam: 4, s5: 4,    s6: 4, disc: 4 },
        { inf: "Personal experience",      parents: 2,    age: 0,    fam: 4, s5: 6,    s6: 4, disc: 4 },
        { inf: "Parents/Guardians/Family", parents: 2,    age: 6,    fam: 3, s5: 12,   s6: 3, disc: 3 },
        { inf: "Parents/Guardians/Family", parents: 2,    age: 3,    fam: 4, s5: 4,    s6: 3, disc: 3 },
        { inf: "Parents/Guardians/Family", parents: 2,    age: 13,   fam: 4, s5: 5,    s6: 4, disc: 4 },
        { inf: "Parents/Guardians/Family", parents: 2,    age: 10,   fam: 4, s5: 12,   s6: 4, disc: 4 },
        { inf: "Parents/Guardians/Family", parents: null, age: 6,    fam: 2, s5: 30,   s6: 4, disc: 1 },
        { inf: "Parents/Guardians/Family", parents: 2,    age: 8,    fam: 4, s5: 4,    s6: 3, disc: 3 },
        { inf: "Personal experience",      parents: 2,    age: 6,    fam: 4, s5: 4,    s6: 3, disc: 2 },
        { inf: "Parents/Guardians/Family", parents: 2,    age: 6,    fam: 3, s5: 8,    s6: 4, disc: 4 },
        { inf: "Personal experience",      parents: 0,    age: 16,   fam: 1, s5: 0.25, s6: 1, disc: 1 },
        { inf: "Parents/Guardians/Family", parents: 2,    age: 11,   fam: 4, s5: 5,    s6: 4, disc: 4 },
        { inf: "Church/Youth Group",       parents: 2,    age: 11,   fam: 3, s5: 4.5,  s6: 2, disc: 3 },
        { inf: "Personal experience",      parents: 4,    age: 5,    fam: 3, s5: 100,  s6: 3, disc: 2 },
        { inf: "I am not Christian",       parents: 1,    age: null, fam: 2, s5: 5,    s6: 2, disc: 2 },
        { inf: "Parents/Guardians/Family", parents: 2,    age: 4,    fam: 3, s5: 4,    s6: 3, disc: 2 },
        { inf: "Parents/Guardians/Family", parents: 2,    age: 4,    fam: 3, s5: 4,    s6: 3, disc: 2 },
        { inf: "Parents/Guardians/Family", parents: 2,    age: 8,    fam: 3, s5: 10,   s6: 4, disc: 4 },
        { inf: "Personal experience",      parents: null, age: 4,    fam: 4, s5: 8,    s6: 4, disc: 4 },
        { inf: "Parents/Guardians/Family", parents: 2,    age: 4,    fam: 4, s5: 6,    s6: 4, disc: 4 },
        { inf: "Parents/Guardians/Family", parents: 2,    age: 10,   fam: 4, s5: 4,    s6: 4, disc: 4 },
        { inf: "Parents/Guardians/Family", parents: 2,    age: 9,    fam: 3, s5: 1,    s6: 4, disc: 4 },
        { inf: "Parents/Guardians/Family", parents: 2,    age: 7,    fam: 4, s5: 4,    s6: 4, disc: 4 },
        { inf: "Personal experience",      parents: 2,    age: 5,    fam: 3, s5: 8,    s6: 3, disc: 3 },
        { inf: "Church/Youth Group",       parents: 1,    age: 12,   fam: 2, s5: 4,    s6: 2, disc: 2 }
      ];

      var NS = "http://www.w3.org/2000/svg";
      function el(tag, attrs, parent) {
        var n = document.createElementNS(NS, tag);
        for (var k in attrs) n.setAttribute(k, attrs[k]);
        if (parent) parent.appendChild(n);
        return n;
      }
      function txt(parent, x, y, str, attrs) {
        var t = el("text", attrs || {}, parent);
        t.setAttribute("x", x); t.setAttribute("y", y);
        t.textContent = str;
        return t;
      }
      function polar(cx, cy, r, deg) {
        var a = (deg - 90) * Math.PI / 180;
        return [cx + r * Math.cos(a), cy + r * Math.sin(a)];
      }
      function slicePath(cx, cy, rOuter, rInner, a0, a1) {
        var p0 = polar(cx, cy, rOuter, a0), p1 = polar(cx, cy, rOuter, a1);
        var large = (a1 - a0) > 180 ? 1 : 0;
        var d = "M " + p0[0].toFixed(2) + " " + p0[1].toFixed(2) +
                " A " + rOuter + " " + rOuter + " 0 " + large + " 1 " + p1[0].toFixed(2) + " " + p1[1].toFixed(2);
        if (rInner > 0) {
          var q1 = polar(cx, cy, rInner, a1), q0 = polar(cx, cy, rInner, a0);
          d += " L " + q1[0].toFixed(2) + " " + q1[1].toFixed(2) +
               " A " + rInner + " " + rInner + " 0 " + large + " 0 " + q0[0].toFixed(2) + " " + q0[1].toFixed(2) + " Z";
        } else {
          d += " L " + cx + " " + cy + " Z";
        }
        return d;
      }
      function pct(n, total) { return Math.round(n / total * 100) + "%"; }
      function buildLegend(id, data, total) {
        var ul = document.getElementById(id);
        data.forEach(function (d) {
          var li = document.createElement("li");
          var sw = document.createElement("span");
          sw.className = "swatch"; sw.style.background = d.color;
          var nm = document.createElement("span");
          nm.className = "name"; nm.textContent = d.name;
          var val = document.createElement("span");
          val.className = "val";
          var strong = document.createElement("strong");
          strong.textContent = d.count + " of " + total;
          val.appendChild(strong);
          val.appendChild(document.createTextNode("  ·  " + pct(d.count, total)));
          li.appendChild(sw); li.appendChild(nm); li.appendChild(val);
          ul.appendChild(li);
        });
      }

      // ---- Derived figures (everything below is computed from ROWS) ----
      var total = ROWS.length;
      var COLORS = {
        "Parents/Guardians/Family": "#0e7a6d",
        "Personal experience": "#bc6c06",
        "Church/Youth Group": "#3f6d9e",
        "I am not Christian": "#8a8f98"
      };
      var influenceOrder = ["Parents/Guardians/Family", "Personal experience", "Church/Youth Group", "I am not Christian"];
      var influence = influenceOrder.map(function (name) {
        var c = ROWS.filter(function (r) { return r.inf === name; }).length;
        return { name: name, count: c, color: COLORS[name] };
      });

      var paired = [
        { name: "Participated & discussed equally often", count: 0, color: "#0e7a6d" },
        { name: "Participated more often", count: 0, color: "#bc6c06" },
        { name: "Discussed more often", count: 0, color: "#3f6d9e" }
      ];
      ROWS.forEach(function (r) {
        if (r.fam === r.disc) paired[0].count++;
        else if (r.fam > r.disc) paired[1].count++;
        else paired[2].count++;
      });

      function avg(key) {
        var vals = ROWS.map(function (r) { return r[key]; }).filter(function (v) { return v !== null; });
        var sum = vals.reduce(function (a, b) { return a + b; }, 0);
        return { mean: (sum / vals.length).toFixed(2), n: vals.length };
      }

      // ---- Stat strip + averages line ----
      document.getElementById("stat-influence").textContent = pct(influence[0].count, total);
      document.getElementById("stat-age").textContent = avg("age").mean;
      document.getElementById("stat-equal").textContent = pct(paired[0].count, total);
      document.getElementById("avg-parents").textContent = avg("parents").mean;
      document.getElementById("avg-age").textContent = avg("age").mean;
      document.getElementById("avg-fam").textContent = avg("fam").mean;
      document.getElementById("avg-church").textContent = avg("s5").mean;
      document.getElementById("avg-enc").textContent = avg("s6").mean;
      document.getElementById("avg-disc").textContent = avg("disc").mean;

      // ---- Chart 1: pie ----
      (function () {
        var svg = el("svg", { viewBox: "0 0 340 300", role: "img" }, document.getElementById("pie-fig"));
        var cx = 170, cy = 150, r = 118, angle = 0;
        influence.forEach(function (d) {
          var sweep = d.count / total * 360;
          var path = el("path", { d: slicePath(cx, cy, r, 0, angle, angle + sweep), fill: d.color, "class": "slice", stroke: "var(--panel)", "stroke-width": 2 }, svg);
          var title = el("title", {}, path);
          title.textContent = d.name + " — " + d.count + " of " + total + " (" + pct(d.count, total) + ")";
          var mid = angle + sweep / 2;
          var lp = polar(cx, cy, r + 20, mid);
          txt(svg, lp[0], lp[1] + 5, pct(d.count, total), { "class": "pct", "font-size": 16, "text-anchor": "middle" });
          angle += sweep;
        });
        buildLegend("pie-legend", influence, total);
      })();

      // ---- Chart 2: doughnut ----
      (function () {
        var svg = el("svg", { viewBox: "0 0 340 300", role: "img" }, document.getElementById("donut-fig"));
        var cx = 170, cy = 150, rO = 118, rI = 72, angle = 0;
        paired.forEach(function (d) {
          var sweep = d.count / total * 360;
          var path = el("path", { d: slicePath(cx, cy, rO, rI, angle, angle + sweep), fill: d.color, "class": "seg", stroke: "var(--panel)", "stroke-width": 2 }, svg);
          var title = el("title", {}, path);
          title.textContent = d.name + " — " + d.count + " of " + total + " (" + pct(d.count, total) + ")";
          var mid = angle + sweep / 2;
          var lp = polar(cx, cy, (rO + rI) / 2, mid);
          txt(svg, lp[0], lp[1] + 5, pct(d.count, total), { "font-size": 15, "font-weight": 700, fill: "#ffffff", "text-anchor": "middle" });
          angle += sweep;
        });
        txt(svg, cx, cy - 4, paired[0].count + " of " + total, { "class": "center-big", "font-size": 27, "text-anchor": "middle" });
        txt(svg, cx, cy + 20, "about equal", { "class": "center-small", "font-size": 13.5, "text-anchor": "middle" });
        buildLegend("donut-legend", paired, total);
      })();

      // ---- Chart 3: scatter ----
      (function () {
        var W = 680, H = 470, L = 58, R = 22, T = 18, B = 56;
        var svg = el("svg", { viewBox: "0 0 " + W + " " + H, role: "img" }, document.getElementById("scatter-fig"));
        function X(v) { return L + v / 5 * (W - L - R); }
        function Y(v) { return (H - B) - v / 16 * (H - B - T); }
        var y;
        for (y = 0; y <= 16; y += 2) {
          el("line", { x1: L, x2: W - R, y1: Y(y), y2: Y(y), "class": "grid" }, svg);
          txt(svg, L - 10, Y(y) + 4, String(y), { "class": "axis-lab", "text-anchor": "end" });
        }
        var x;
        for (x = 0; x <= 5; x++) {
          txt(svg, X(x), H - B + 22, String(x), { "class": "axis-lab", "text-anchor": "middle" });
        }
        el("line", { x1: L, x2: W - R, y1: H - B, y2: H - B, "class": "axis" }, svg);
        el("line", { x1: L, x2: L, y1: T, y2: H - B, "class": "axis" }, svg);
        txt(svg, (L + W - R) / 2, H - 8, "Christian parents answer (0–5)", { "class": "axis-title", "text-anchor": "middle" });
        var yt = txt(svg, 16, (T + H - B) / 2, "Age first identified", { "class": "axis-title", "text-anchor": "middle" });
        yt.setAttribute("transform", "rotate(-90 16 " + ((T + H - B) / 2) + ")");
        // Group coincident points so each can be nudged apart deterministically.
        var groups = {};
        ROWS.forEach(function (r, i) {
          if (r.parents === null || r.age === null) return;
          var key = r.parents + "," + r.age;
          if (!groups[key]) groups[key] = [];
          groups[key].push(i);
        });
        var offsets = [[0, 0], [8, -6], [-8, -6], [8, 7], [-8, 7], [0, -11]];
        Object.keys(groups).forEach(function (key) {
          var parts = key.split(","), px = Number(parts[0]), ax = Number(parts[1]);
          groups[key].forEach(function (rowIdx, j) {
            var off = offsets[j % offsets.length];
            var c = el("circle", { cx: (X(px) + off[0]).toFixed(1), cy: (Y(ax) + off[1]).toFixed(1), r: 6.5, fill: "#0e7a6d", "fill-opacity": 0.78, stroke: "var(--panel)", "stroke-width": 1.4 }, svg);
            var title = el("title", {}, c);
            title.textContent = "Respondent " + (rowIdx + 1) + ": Christian parents " + px + ", first identified at " + ax;
          });
        });
      })();

      // ---- Full data table ----
      (function () {
        var body = document.getElementById("data-body");
        var cols = [
          { key: "parents", label: "Christian parents" },
          { key: "age", label: "Age first identified" },
          { key: "fam", label: "Family participation" },
          { key: "s5", label: "Church attendance / month" },
          { key: "s6", label: "Parental encouragement" },
          { key: "disc", label: "Parents discussed faith" }
        ];
        ROWS.forEach(function (r, i) {
          var tr = document.createElement("tr");
          var num = document.createElement("td");
          num.setAttribute("data-label", "Respondent");
          num.textContent = i + 1;
          tr.appendChild(num);
          var head = document.createElement("td");
          head.className = "rowhead";
          head.textContent = r.inf;
          head.setAttribute("data-label", "Biggest influence");
          tr.appendChild(head);
          cols.forEach(function (c) {
            var td = document.createElement("td");
            td.setAttribute("data-label", c.label);
            if (r[c.key] === null) { td.textContent = "—"; td.className = "blank"; }
            else td.textContent = r[c.key];
            tr.appendChild(td);
          });
          body.appendChild(tr);
        });
      })();
    </script>
  </body>
</html>
