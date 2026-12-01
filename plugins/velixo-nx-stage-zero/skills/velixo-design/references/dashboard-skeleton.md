# Dashboard skeleton

A minimal, self-contained HTML page that already follows the Velixo design system. Copy it, replace
the `<!-- … -->` markers, keep the variable names. No external CSS, no web fonts, the logo as a PNG.
Read it before writing the first line of a dashboard or HTML page, and keep its look even when the
host artifact type brings its own design defaults, unless the user chose their own design system.
Use the host's mechanics, not its styling: where the host mounts the page inside its own document,
move the variables and every rule from `:root`, `body` and bare tags onto a wrapper class (`.vx`);
where it requires its own page structure (a first line, marks on each figure, figures drawn by
script), build that structure with this look.

The header is one stacked column on the `--ink` band: logo, then the bold white title, then the
scope line. Keep it stacked; never put the logo beside the title.

The logo is the **PNG** (`https://secure.velixo.com/logos/logo-full-gradient-white.png`), never the
SVG, whose symbol is embedded PNG images that asset stores strip. Where the page can take uploads,
upload the PNG as the page's asset and set the `<img>` `src` to the stored asset, even where the URL
would load; check the stored size is close to the PNG's, and if it is much smaller upload it again,
then, if it is still wrong, leave the image out and show the wordmark. Otherwise keep the URL below.
If the image still fails to load, the script at the end shows the "Velixo" wordmark in its place.

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title><!-- Report title --></title>
<style>
  :root{
    --brand:#345ad9; --brand-dark:#2e429b; --ink:#243261; --text:#242424; --muted:#6e747d;
    --bg:#fbfcfe; --card:#ffffff; --panel:#f3f6fc; --line:#e5e8ee;
    --good:#1f9d57; --alert:#f74245; --warn:#e08a2b;
  }
  /* Dark surfaces: derived from the palette, same variable names. Brand lifts for contrast. */
  @media (prefers-color-scheme: dark){
    :root:not([data-theme="light"]){
      --brand:#5b7cf0; --brand-dark:#3d58c4; --ink:#243261; --text:#e8ebf2; --muted:#9aa3b5;
      --bg:#121725; --card:#1a2033; --panel:#222a40; --line:#2e3752;
      --good:#3fbf78; --alert:#ff6b6e; --warn:#f0a44a;
    }
  }
  :root[data-theme="dark"]{
    --brand:#5b7cf0; --brand-dark:#3d58c4; --ink:#243261; --text:#e8ebf2; --muted:#9aa3b5;
    --bg:#121725; --card:#1a2033; --panel:#222a40; --line:#2e3752;
    --good:#3fbf78; --alert:#ff6b6e; --warn:#f0a44a;
  }
  *{box-sizing:border-box}
  body{margin:0;background:var(--bg);color:var(--text);
       font:15px/1.5 -apple-system,"Segoe UI",Roboto,Helvetica,Arial,sans-serif;
       /* print and PDF drop background colours by default: keep the header band (its white text
          vanishes without it), the variance tints and the table's header row */
       -webkit-print-color-adjust:exact;print-color-adjust:exact}
  header{background:var(--ink);color:#fff;padding:20px 32px;display:flex;flex-direction:column;
         align-items:flex-start;gap:6px}
  header img{height:36px;width:auto;display:block;margin-bottom:6px}
  header .wordmark{font-size:24px;font-weight:700;color:#fff;margin-bottom:6px;line-height:1}
  /* the fallback swaps these with the hidden attribute, which display:block would override */
  header img[hidden],header .wordmark[hidden]{display:none}
  header .title{font-size:20px;font-weight:700;color:#fff;margin:0;line-height:1.3}
  header .scope{font-size:13px;color:#fff;opacity:.85}
  main{max-width:1100px;margin:0 auto;padding:32px}
  /* after main: a later rule of the same weight wins */
  @media (max-width:600px){header,main{padding:16px}}
  .cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:16px}
  .card{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:18px 20px}
  .card .label{color:var(--muted);font-size:13px}
  .card .value{font-size:28px;font-weight:600;margin:4px 0}
  .card .delta{font-size:13px}
  .good{color:var(--good)} .warn{color:var(--warn)} .alert{color:var(--alert)}
  /* variance cells: colour by meaning (favourable / unfavourable), figure stays in --text */
  td.fav{background:color-mix(in srgb,var(--good) 12%,transparent)}
  td.unfav{background:color-mix(in srgb,var(--alert) 12%,transparent)}
  /* a table wider than the screen scrolls inside its own box, never the whole page */
  .table-wrap{overflow-x:auto;margin-top:28px}
  table{width:100%;border-collapse:collapse;background:var(--card);border:1px solid var(--line);
        border-radius:10px;overflow:hidden}
  td.num{white-space:nowrap}
  th{background:var(--panel);text-align:left;font-weight:600;padding:10px 14px;font-size:13px}
  td{padding:10px 14px;border-top:1px solid var(--line)}
  td.num,th.num{text-align:right;font-variant-numeric:tabular-nums}
  footer{color:var(--muted);font-size:12px;padding:24px 32px;border-top:1px solid var(--line)}
</style>
</head>
<body>
<header>
  <!-- The PNG: the uploaded asset where the page takes uploads, else this URL. Never the SVG.
       If the image fails to load, the script at the end shows the wordmark in its place. -->
  <img class="logo" src="https://secure.velixo.com/logos/logo-full-gradient-white.png" alt="Velixo">
  <span class="wordmark" hidden>Velixo</span>
  <h1 class="title"><!-- Subject Report type: Period, e.g. 8630 Repairs drill-down: 1 Jun 2023 to 30 Jun 2023 --></h1>
  <div class="scope"><!-- Company · Branch or connection · Ledger (if any) · Currency · Basis (e.g. posted G/L entries) · Period · Run date · Preliminary? --></div>
</header>
<main>
  <section class="cards">
    <div class="card">
      <div class="label"><!-- Revenue --></div>
      <div class="value"><!-- $4.2M --></div>
      <div class="delta good"><!-- +3.1% vs budget · On track --></div>
    </div>
    <!-- more cards -->
  </section>
  <div class="table-wrap">
  <table>
    <thead><tr><th>Line</th><th class="num">Actual</th><th class="num">Budget</th><th class="num">Var</th><th class="num">Var %</th><th>Status</th></tr></thead>
    <tbody>
      <tr><td><!-- Revenue --></td><td class="num"></td><td class="num"></td><td class="num"></td><td class="num"></td><td class="good">On track</td></tr>
    </tbody>
  </table>
  </div>
</main>
<footer>Prepared with Velixo · <!-- data source and connection scope --> · run <!-- timestamp --> · Draft for review</footer>
<script>
  // Logo or wordmark, never a broken image. A script, not onerror=, which some hosts strip.
  document.querySelectorAll('header img.logo').forEach((img) => {
    const fail = () => {
      img.hidden = true;
      img.parentElement.querySelectorAll('.wordmark').forEach((w) => { w.hidden = false; });
    };
    if (img.complete && img.naturalWidth === 0) fail();
    else img.addEventListener('error', fail);
  });
</script>
</body>
</html>
```

Favourable variances positive, unfavourable negative, stated once in the scope line; a `Var` cell
carries `fav` or `unfav` by meaning, so an expense overrun is `unfav` whatever its sign. Units in the
header, not repeated in every cell. The page renders in light and dark without changes; the dark
values are derived from the palette, not a second brand.
