<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Zaytoun Lab — Zaytoun's City</title>
  <style>
    :root {
      --bg: #f5f7f2;
      --card: #ffffff;
      --text: #1c2419;
      --muted: #586552;
      --olive: #4f6d2f;
      --olive-dark: #384f20;
      --border: #dfe6d8;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", Tahoma, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.7;
    }

    .container {
      max-width: 820px;
      margin: 48px auto;
      padding: 0 20px;
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 32px;
      box-shadow: 0 10px 30px rgba(28, 36, 25, 0.06);
    }

    .badge {
      display: inline-block;
      background: #eaf1e2;
      color: var(--olive-dark);
      padding: 4px 12px;
      border-radius: 999px;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 12px;
    }

    h1 {
      margin: 0 0 10px;
      font-size: 2rem;
    }

    p {
      margin: 0 0 18px;
      color: var(--muted);
    }

    .links {
      display: flex;
      flex-wrap: wrap;
      gap: 12px;
      margin-top: 24px;
    }

    .btn {
      text-decoration: none;
      padding: 12px 18px;
      border-radius: 12px;
      font-weight: 600;
      border: 1px solid var(--olive);
      transition: 0.2s ease;
    }

    .btn-primary {
      background: var(--olive);
      color: #fff;
    }

    .btn-primary:hover {
      background: var(--olive-dark);
    }

    .btn-secondary {
      background: transparent;
      color: var(--olive-dark);
    }

    .btn-secondary:hover {
      background: #eef4e8;
    }

    .meta {
      margin-top: 28px;
      padding-top: 18px;
      border-top: 1px solid var(--border);
      font-size: 0.9rem;
      color: var(--muted);
    }

    code {
      background: #f1f4ee;
      padding: 2px 6px;
      border-radius: 6px;
      direction: ltr;
      display: inline-block;
    }
  </style>
</head>
<body>
  <main class="container">
    <section class="card">
      <span class="badge">GitHub Pages Ready</span>
      <h1>Zaytoun Lab — Zaytoun's City</h1>
      <p>
        صفحة البداية الخاصة بمشروع <strong>Zaytoun's city</strong> ضمن مستودع
        <code>My-website-project-</code> على حساب <code>farahdasseh2006-cmyk</code>.
      </p>

      <div class="links">
        <a class="btn btn-primary" href="https://farahdasseh2006-cmyk.github.io/zaytoun-lab/" target="_blank" rel="noopener">
          رابط zaytoun-lab المباشر
        </a>
        <a class="btn btn-secondary" href="https://github.com/farahdasseh2006-cmyk/My-website-project-" target="_blank" rel="noopener">
          فتح المستودع على GitHub
        </a>
      </div>

      <div class="meta">
        <div>المسار المقترح للملف: <code>index.html</code> في جذر المستودع أو داخل مجلد النشر.</div>
      </div>
    </section>
  </main>
</body>
</html>
