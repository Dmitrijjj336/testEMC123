<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Одностраничный сайт — Ваш проект</title>
  <meta name="description" content="Красивый адаптивный одностраничный сайт.">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&display=swap" rel="stylesheet">
  <style>
    :root{
      --bg:#0f1724; /* темный фон */
      --card:#0b1220;
      --accent:#7c3aed; /* фиолетовый */
      --muted:#94a3b8;
      --glass: rgba(255,255,255,0.04);
      --radius:14px;
      color-scheme: dark;
    }
    *{box-sizing:border-box}
    html,body{height:100%;margin:0;font-family:Inter,system-ui,-apple-system,"Segoe UI",Roboto,"Helvetica Neue",Arial;color:#e6eef8;background:linear-gradient(180deg,var(--bg) 0%, #071026 100%);}
    a{color:inherit}
    .container{max-width:1100px;margin:0 auto;padding:36px}

    header{display:flex;align-items:center;justify-content:space-between;padding:12px 0}
    .brand{display:flex;gap:12px;align-items:center}
    .logo{width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,var(--accent),#3b82f6);display:flex;align-items:center;justify-content:center;font-weight:800;color:white;box-shadow:0 6px 20px rgba(124,58,237,0.18)}
    nav{display:flex;gap:18px;align-items:center}
    nav a{padding:8px 12px;border-radius:10px;font-weight:600;font-size:14px;color:var(--muted);text-decoration:none}
    nav a.cta{background:linear-gradient(90deg,var(--accent),#2563eb);color:white;box-shadow:0 8px 24px rgba(37,99,235,0.12)}

    /* Hero */
    .hero{display:grid;grid-template-columns:1fr 420px;gap:32px;align-items:center;padding:48px 0}
    .hero h1{font-size:40px;line-height:1.05;margin:0 0 12px}
    .hero p{color:var(--muted);margin:0 0 20px}
    .buttons{display:flex;gap:12px}
    .btn{padding:12px 20px;border-radius:10px;font-weight:700;border:0;cursor:pointer}
    .btn.primary{background:linear-gradient(90deg,var(--accent),#2563eb);color:white}
    .btn.ghost{background:transparent;border:1px solid rgba(255,255,255,0.06);color:var(--muted)}

    .card{background:linear-gradient(180deg,var(--card),rgba(255,255,255,0.02));padding:18px;border-radius:var(--radius);box-shadow:0 10px 30px rgba(2,6,23,0.6);border:1px solid rgba(255,255,255,0.03)}

    /* Features */
    .features{display:grid;grid-template-columns:repeat(3,1fr);gap:18px;margin-top:34px}
    .feature h3{margin:8px 0 6px}
    .feature p{margin:0;color:var(--muted);font-size:14px}

    /* Gallery */
    .gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin-top:26px}
    .gallery img{width:100%;height:140px;object-fit:cover;border-radius:10px}

    /* Contact */
    .contact{display:grid;grid-template-columns:1fr 340px;gap:24px;margin-top:40px;align-items:start}
    form{display:grid;gap:12px}
    input,textarea{background:var(--glass);border:1px solid rgba(255,255,255,0.04);padding:12px;border-radius:10px;color:white;min-height:44px}
    textarea{min-height:120px;resize:vertical}
    .small{font-size:13px;color:var(--muted)}

    footer{margin-top:48px;padding:24px 0;border-top:1px solid rgba(255,255,255,0.03);color:var(--muted);display:flex;justify-content:space-between;align-items:center}

    /* Responsive */
    @media (max-width:980px){.hero{grid-template-columns:1fr;}.contact{grid-template-columns:1fr}.features{grid-template-columns:repeat(2,1fr)}.gallery{grid-template-columns:repeat(2,1fr)} }
    @media (max-width:560px){.features{grid-template-columns:1fr}.gallery{grid-template-columns:1fr}header{flex-direction:column;align-items:flex-start;gap:12px}}
  </style>
</head>
<body>
  <div class="container">
    <header>
      <div class="brand">
        <div class="logo">PX</div>
        <div>
          <div style="font-weight:800">PX Studio</div>
          <div style="font-size:13px;color:var(--muted);margin-top:2px">Креативные решения для веба</div>
        </div>
      </div>
      <nav>
        <a href="#features">Услуги</a>
        <a href="#gallery">Портфолио</a>
        <a href="#contact" class="cta">Связаться</a>
      </nav>
    </header>

    <section class="hero">
      <div>
        <h1>Яркий одностраничный сайт для вашего проекта</h1>
        <p>Современный, адаптивный и готовый к использованию шаблон одностраничника. Отлично подойдёт для стартапа, продукта или портфолио.</p>
        <div class="buttons">
          <button class="btn primary" onclick="scrollToSection('contact')">Начать проект</button>
          <button class="btn ghost" onclick="scrollToSection('features')">Узнать больше</button>
        </div>

        <div class="card" style="margin-top:20px;">
          <div style="display:flex;justify-content:space-between;align-items:center">
            <div>
              <div style="font-size:13px;color:var(--muted)">Готовый пакет</div>
              <div style="font-weight:800;font-size:18px">От 199€</div>
            </div>
            <div style="font-size:12px;color:var(--muted)">Доставка: 2–3 недели</div>
          </div>
        </div>
      </div>

      <aside class="card">
        <h3 style="margin-top:0">Быстрый превью</h3>
        <p class="small">Ниже — пример того, как будет выглядеть небольшая галерея и карточки услуг.</p>
        <div class="gallery" style="margin-top:12px">
          <img src="https://images.unsplash.com/photo-1522071820081-009f0129c71c?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="img1">
          <img src="https://images.unsplash.com/photo-1504384308090-c894fdcc538d?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="img2">
          <img src="https://images.unsplash.com/photo-1498050108023-c5249f4df085?q=80&w=800&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="img3">
        </div>
      </aside>
    </section>

    <section id="features">
      <div class="features">
        <div class="feature card">
          <div style="display:flex;align-items:center;gap:12px">
            <div style="width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,var(--accent),#3b82f6);display:flex;align-items:center;justify-content:center;font-weight:700;color:white">UI</div>
            <div>
              <h3>Дизайн интерфейса</h3>
              <p>Чистые макеты, адаптивная типографика и удобная навигация — всё что нужно для конверсии.</p>
            </div>
          </div>
        </div>

        <div class="feature card">
          <div style="display:flex;align-items:center;gap:12px">
            <div style="width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,#06b6d4,#3b82f6);display:flex;align-items:center;justify-content:center;font-weight:700;color:white">WS</div>
            <div>
              <h3>Разработка</h3>
              <p>Оптимизированный код, быстрая загрузка и SEO‑готовность — сайт будет работать как часы.</p>
            </div>
          </div>
        </div>

        <div class="feature card">
          <div style="display:flex;align-items:center;gap:12px">
            <div style="width:48px;height:48px;border-radius:10px;background:linear-gradient(135deg,#f97316,#f43f5e);display:flex;align-items:center;justify-content:center;font-weight:700;color:white">SV</div>
            <div>
              <h3>Поддержка</h3>
              <p>Техническая поддержка и хостинг — опционально, по запросу.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section id="gallery" style="margin-top:26px">
      <h2>Портфолио</h2>
      <div class="gallery">
        <img src="https://images.unsplash.com/photo-1515378791036-0648a3ef77b2?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="p1">
        <img src="https://images.unsplash.com/photo-1522202176988-66273c2fd55f?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="p2">
        <img src="https://images.unsplash.com/photo-1506765515384-028b60a970df?q=80&w=1200&auto=format&fit=crop&ixlib=rb-4.0.3&s=placeholder" alt="p3">
      </div>
    </section>

    <section id="contact">
      <div class="contact">
        <div>
          <h2>Свяжитесь с нами</h2>
          <p class="small">Оставьте заявку — мы ответим в течение 1 рабочего дня.</p>
          <form onsubmit="handleSubmit(event)">
            <input type="text" id="name" placeholder="Имя" required>
            <input type="email" id="email" placeholder="Email" required>
            <input type="text" id="subject" placeholder="Тема">
            <textarea id="message" placeholder="Сообщение" required></textarea>
            <div style="display:flex;gap:12px">
              <button class="btn primary" type="submit">Отправить</button>
              <button class="btn ghost" type="button" onclick="fillExample()">Заполнить пример</button>
            </div>
          </form>
        </div>

        <aside class="card">
          <h3>Контакты</h3>
          <p class="small">Email: hello@pxstudio.example</p>
          <p class="small">Телефон: +371 2 123 4567</p>
          <div style="margin-top:12px">
            <strong>Адрес</strong>
            <div class="small">Riga, Latvia</div>
          </div>
        </aside>
      </div>
    </section>

    <footer>
      <div>© <span id="year"></span> PX Studio</div>
      <div style="display:flex;gap:12px">
        <a href="#">Политика конфиденциальности</a>
        <a href="#">Условия</a>
      </div>
    </footer>
  </div>

  <script>
    document.getElementById('year').textContent = new Date().getFullYear();
    function scrollToSection(id){
      const el = document.getElementById(id);
      if(el) el.scrollIntoView({behavior:'smooth',block:'start'});
    }
    function handleSubmit(e){
      e.preventDefault();
      const name = document.getElementById('name').value;
      const email = document.getElementById('email').value;
      alert('Спасибо, ' + name + '!\nМы получили ваше сообщение и свяжемся по ' + email + '.');
      e.target.reset();
    }
    function fillExample(){
      document.getElementById('name').value='Иван Петров';
      document.getElementById('email').value='ivan@example.com';
      document.getElementById('subject').value='Заказ сайта';
      document.getElementById('message').value='Здравствуйте! Хочу заказать одностраничный сайт.';
    }
  </script>
</body>
</html>
