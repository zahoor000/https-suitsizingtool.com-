<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Zahoor Ahmed | Blessingslane and Suit Sizing Tool</title>
  <meta name="description" content="Zahoor Ahmed's websites: Blessingslane for blessings and prayers, and Suit Sizing Tool for suit size calculators.">
  <style>
    :root { --bg:#f3f6f5; --card:#fff; --text:#17302d; --link:#0b6b5d; --btn:#fff; color-scheme: light; }
    @media (prefers-color-scheme: dark) {
      :root { --bg:#101a19; --card:#192725; --text:#e8f1ef; --link:#6fd3c1; --btn:#0c1a18; color-scheme: dark; }
    }
    * { box-sizing: border-box; margin: 0; }
    body { font-family: Verdana, sans-serif; background: var(--bg); color: var(--text); line-height: 1.6; padding: 2rem 1rem; }
    main { max-width: 46rem; margin: auto; }
    h1 { font-size: clamp(1.8rem, 6vw, 2.8rem); }
    .sites { display: grid; gap: 1rem; margin-top: 2rem; grid-template-columns: repeat(auto-fit, minmax(min(100%, 18rem), 1fr)); }
    section { background: var(--card); padding: 1.5rem; border-radius: 10px; border-top: 4px solid var(--link); }
    h2 { font-size: 1.25rem; }
    p { margin: .5rem 0 1rem; }
    a { display: inline-block; background: var(--link); color: var(--btn); padding: .7rem 1.1rem; border-radius: 6px; text-decoration: none; }
    a:focus-visible { outline: 3px solid var(--text); outline-offset: 3px; }
  </style>
</head>
<body>
  <main>
    <h1>Zahoor Ahmed</h1>
    <p>I run these two websites.</p>
    <div class="sites">
      <section>
        <h2>Blessingslane</h2>
        <p>Blessings, prayers and wishes for daily life, family moments and holidays.</p>
        <a href="https://blessingslane.com/">Visit Blessingslane</a>
      </section>
      <section>
        <h2>Suit Sizing Tool</h2>
        <p>Free suit size calculators and simple fitting guides.</p>
        <a href="https://suitsizingtool.com/">Visit Suit Sizing Tool</a>
      </section>
    </div>
  </main>
</body>
</html>
