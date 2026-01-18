# <!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Butterfly & Brush</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0">

  <style>
    :root {
      --gold: #d4af37;
      --green: #5FBF75;
      --bg: #050505;
      --text: #f5f5f5;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: system-ui, sans-serif;
    }

    body {
      background: radial-gradient(circle at top, #222 0%, #000 55%);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
    }

    header {
      padding: 1rem 6vw;
      display: flex;
      justify-content: space-between;
      align-items: center;
      border-bottom: 1px solid rgba(212,175,55,.3);
      position: relative;
    }

    nav {
      display: flex;
      gap: 1rem;
    }

    nav a {
      color: var(--text);
      text-decoration: none;
    }

    nav a:hover {
      color: var(--gold);
    }

    .menu-btn {
      display: none;
      font-size: 1.8rem;
      cursor: pointer;
      color: var(--gold);
    }

    .mobile-nav {
      display: none;
      flex-direction: column;
      background: #000;
      border-top: 1px solid rgba(212,175,55,.3);
      padding: 1rem 6vw;
      position: absolute;
      top: 100%;
      right: 0;
      left: 0;
      z-index: 10;
    }

    .mobile-nav a {
      padding: 0.6rem 0;
      color: var(--text);
      text-decoration: none;
      border-bottom: 1px solid rgba(255,255,255,0.1);
    }

    main {
      flex: 1;
      padding: 3rem 6vw;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 2rem;
      align-items: center;
    }

    footer {
      padding: 1rem 6vw;
      border-top: 1px solid rgba(212,175,55,.3);
      font-size: .8rem;
      color: #aaa;
      display: flex;
      justify-content: space-between;
    }

    @media (max-width: 800px) {
      nav {
        display: none;
      }
      .menu-btn {
        display: block;
      }
      main {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>

<body>

<header>
  <strong style="color:var(--gold)">Butterfly & Brush</strong>

  <nav>
    <a href="index.html">Home</a>
    <a href="https://www.viewbug.com/photo/102305296">Viewbug</a>
    <a href="#contact">Contact</a>
    <a href="https://www.pinterest.com/pin/911627149584838851/">Pinterest</a>
    <a href="gallery.html">Gallery</a>
    <a href="shop.html">Shop</a>
    <a href="landing.html">Landing</a>
    <a href="landing.html">Landing</<a class="link" href="links.html">🔗 Link Hub</a>

<form action="https://www.paypal.com/cgi-bin/webscr" method="post" target="_blank">
  <input type="hidden" name="cmd" value="_xclick">
  <input type="hidden" name="business" value="YOUR_PAYPAL_EMAIL">
  <input type="hidden" name="item_name" value="Butterfly & Brush Support">
  <input type="hidden" name="amount" value="5.00">
  <input type="hidden" name="currency_code" value="USD">

  <button type="submit" class="link" style="background:var(--gold); color:#000;">
    💛 Support Me (PayPal)
  </button>
</form>
  </nav>

  <div class="menu-btn" onclick="toggleMenu()">☰</div>

  <div class="mobile-nav" id="mobileNav">
    <a href="index.html">Home</a>
    <a href="#contact">Contact</a>
    <a href="links.html">Links</a>
    <a href="gallery.html">Gallery</a>
    <a href="shop.html">Shop</a>
    <a href="landing.html">Landing</a>
  </div>
</header>

<main>
  <section>
    <h1>Where creativity takes flight 🦋</h1>
    <p style="margin-top:1rem;color:#ccc;">
      Handmade arts & crafts inspired by transformation, imagination, and beauty.
    </p>
  </section>

  <svg width="260" height="260" viewBox="0 0 260 260">
    <path d="M130 130 C 40 40, 40 180, 110 150 C 60 200, 80 240, 130 200 Z"
          fill="#8FE6A2" stroke="#5FBF75" stroke-width="4"/>
    <path d="M130 130 C 220 40, 220 180, 150 150 C 200 200, 180 240, 130 200 Z"
          fill="#8FE6A2" stroke="#5FBF75" stroke-width="4"/>
    <rect x="122" y="100" width="16" height="70" rx="8" fill="#5FBF75"/>
  </svg>
</main>

<footer>
  <span>© <span id="year"></span> Butterfly & Brush</span>
  <span><a href="links.html" style="color:var(--gold)">My Links</a></span>
</footer>

<script>
  document.getElementById("year").textContent = new Date().getFullYear();
  function toggleMenu() {
    const menu = document.getElementById("mobileNav");
    menu.style.display = menu.style.display === "flex" ? "none" : "flex";
  }
</script>

</body>
</html>
<a class="link" href="https://www.tiktok.com/@pamm3340">🎵 TikTok</a> <a class="link" href="https://eye6768b98.github.io/mam/">🌐 Website</a> <a class="link" href="gallery.html">🖼️ Gallery</a> <a class="link" href="https://cosimo.art/artist/moonney/110">🛍️ Shop</a>
website-ee
