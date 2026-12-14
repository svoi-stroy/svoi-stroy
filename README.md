<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="СВОЙ — асфальтирование, благоустройство и строительство. Надёжный подход к каждому объекту.">
  <title>СВОЙ — строительная компания</title>
  <style>
    :root {
      --bg: #101214;
      --panel: #191d20;
      --gold: #d6ad61;
      --white: #f5f4f0;
      --muted: #a7aaad;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      background: var(--bg);
      color: var(--white);
      font-family: Arial, Helvetica, sans-serif;
      line-height: 1.6;
    }
    a { color: inherit; text-decoration: none; }
    .container { width: min(1160px, 90%); margin: auto; }

    header {
      position: sticky;
      top: 0;
      z-index: 10;
      background: rgba(16,18,20,.96);
      border-bottom: 1px solid #303438;
      backdrop-filter: blur(12px);
    }
    .nav {
      min-height: 82px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 25px;
    }
    .logo {
      font-size: 30px;
      font-weight: 900;
      letter-spacing: 3px;
      color: var(--gold);
    }
    .logo small {
      display: block;
      color: var(--muted);
      font-size: 9px;
      letter-spacing: 3px;
      font-weight: 500;
      margin-top: -7px;
    }
    .menu { display: flex; gap: 27px; color: #ddd; font-size: 14px; }
    .menu a:hover { color: var(--gold); }
    .nav-phone { color: var(--gold); font-weight: bold; font-size: 14px; }

    .hero {
      min-height: 650px;
      display: flex;
      align-items: center;
      background:
        linear-gradient(90deg, rgba(9,11,12,.94), rgba(9,11,12,.65) 52%, rgba(9,11,12,.18)),
        url("https://images.unsplash.com/photo-1784454936344-e310462059b8?auto=format&fit=crop&w=2000&q=85")
        center/cover no-repeat;
    }
    .hero-content { max-width: 720px; padding: 100px 0; }
    .eyebrow {
      color: var(--gold);
      text-transform: uppercase;
      letter-spacing: 4px;
      font-size: 12px;
      font-weight: bold;
      margin-bottom: 22px;
    }
    h1 {
      font-size: clamp(44px, 7vw, 78px);
      line-height: 1.05;
      letter-spacing: -2px;
      margin-bottom: 25px;
    }
    h1 span { color: var(--gold); }
    .hero p { color: #d2d2d0; font-size: 19px; max-width: 560px; }
    .buttons { display: flex; flex-wrap: wrap; gap: 14px; margin-top: 35px; }
    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 15px 25px;
      border: 1px solid var(--gold);
      font-weight: bold;
      transition: .2s;
    }
    .btn.primary { background: var(--gold); color: #171717; }
    .btn:hover { transform: translateY(-2px); background: #e5c27e; color: #111; }

    section { padding: 90px 0; }
    .section-label {
      color: var(--gold);
      text-transform: uppercase;
      letter-spacing: 3px;
      font-size: 12px;
      margin-bottom: 12px;
    }
    h2 { font-size: clamp(32px, 5vw, 48px); line-height: 1.15; margin-bottom: 18px; }
    .section-intro { color: var(--muted); max-width: 650px; margin-bottom: 42px; }

    .services {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 22px;
    }
    .service {
      background: var(--panel);
      border: 1px solid #2b3034;
      overflow: hidden;
      transition: .25s;
    }
    .service:hover { transform: translateY(-6px); border-color: var(--gold); }
    .service img {
      width: 100%;
      height: 245px;
      object-fit: cover;
      display: block;
    }
    .service-body { padding: 25px; }
    .service h3 { font-size: 23px; margin-bottom: 12px; }
    .service p { color: var(--muted); font-size: 15px; }

    .about {
      background: #171a1d;
      border-top: 1px solid #292e32;
      border-bottom: 1px solid #292e32;
    }
    .about-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 60px;
      align-items: center;
    }
    .about-image {
      width: 100%;
      height: 420px;
      object-fit: cover;
    }
    .about-text p { color: var(--muted); margin-top: 16px; }
    .gold-line { width: 65px; height: 3px; background: var(--gold); margin: 25px 0; }

    .principles {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
      margin-top: 35px;
    }
    .principle {
      border-left: 2px solid var(--gold);
      padding: 12px 18px;
      background: var(--panel);
    }
    .principle strong { display: block; font-size: 18px; margin-bottom: 5px; }
    .principle span { color: var(--muted); font-size: 14px; }

    .contact-section { background: #171a1d; }
    .contact-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 50px;
    }
    .contact-info { display: grid; gap: 22px; }
    .contact-item { border-bottom: 1px solid #34393d; padding-bottom: 17px; }
    .contact-item span {
      display: block;
      color: var(--muted);
      font-size: 13px;
      margin-bottom: 5px;
    }
    .contact-item a { font-size: 20px; font-weight: bold; }
    .contact-item a:hover { color: var(--gold); }
    .contact-note { color: var(--muted); margin-top: 25px; }

    footer {
      padding: 28px 0;
      border-top: 1px solid #303438;
      color: var(--muted);
      font-size: 13px;
    }
    .footer-row {
      display: flex;
      justify-content: space-between;
      gap: 20px;
      flex-wrap: wrap;
    }
    .footer-logo { color: var(--gold); font-weight: 900; letter-spacing: 2px; }

    @media (max-width: 800px) {
      .menu { display: none; }
      .nav { min-height: 70px; }
      .nav-phone { font-size: 12px; }
      .hero { min-height: 570px; }
      .services, .about-grid, .contact-grid { grid-template-columns: 1fr; }
      .principles { grid-template-columns: 1fr; }
      section { padding: 65px 0; }
      .about-grid { gap: 30px; }
      .about-image { height: 280px; }
    }
  </style>
</head>
<body>

<header>
  <div class="container nav">
    <a class="logo" href="#home">СВОЙ<small>СТРОИТЕЛЬНАЯ КОМПАНИЯ</small></a>
    <nav class="menu">
      <a href="#services">Услуги</a>
      <a href="#about">О компании</a>
      <a href="#contacts">Контакты</a>
    </nav>
    <a class="nav-phone" href="tel:+79001000456">+7 900 100-04-56</a>
  </div>
</header>

<main>
  <section class="hero" id="home">
    <div class="container">
      <div class="hero-content">
        <div class="eyebrow">Асфальтирование · Благоустройство · Строительство</div>
        <h1>СВОЙ —<br><span>нас считают.</span></h1>
        <p>Создаём дороги, благоустраиваем территории и выполняем строительные работы. Ответственный подход к каждому объекту.</p>
        <div class="buttons">
          <a class="btn primary" href="#contacts">Связаться с нами</a>
          <a class="btn" href="#services">Наши направления</a>
        </div>
      </div>
    </div>
  </section>

  <section id="services">
    <div class="container">
      <div class="section-label">Наши направления</div>
      <h2>Что мы делаем</h2>
      <p class="section-intro">Комплексный подход к строительным и дорожным задачам — от подготовки территории до выполнения основных работ.</p>

      <div class="services">
        <article class="service">
          <img
            src="https://images.unsplash.com/photo-1784454936344-e310462059b8?auto=format&fit=crop&w=1000&q=85"
            alt="Асфальтоукладчик и дорожные катки укладывают асфальт">
          <div class="service-body">
            <h3>Асфальтирование</h3>
            <p>Устройство и ремонт асфальтового покрытия, дорожные и подготовительные работы, благоустройство проездов и площадок.</p>
          </div>
        </article>

        <article class="service">
          <img
            src="https://images.unsplash.com/photo-1755322923288-dfe1b442f543?auto=format&fit=crop&w=1000&q=85"
            alt="Благоустроенная дорожка в зелёном парке">
          <div class="service-body">
            <h3>Благоустройство</h3>
            <p>Устройство пешеходных дорожек и площадок, работы с покрытиями, подготовка оснований и оформление территорий.</p>
          </div>
        </article>

        <article class="service">
          <img
            src="https://images.unsplash.com/photo-1751054619908-65d27a503ce8?auto=format&fit=crop&w=1000&q=85"
            alt="Экскаватор загружает самосвал на строительной площадке">
          <div class="service-body">
            <h3>Строительство</h3>
            <p>Земляные и общестроительные работы, подготовка строительных площадок, работа с техникой и материалами.</p>
          </div>
        </article>
      </div>
    </div>
  </section>

  <section class="about" id="about">
    <div class="container about-grid">
      <div>
        <img class="about-image"
          src="https://images.unsplash.com/photo-1751054619908-65d27a503ce8?auto=format&fit=crop&w=1200&q=85"
          alt="Строительная техника на рабочем объекте">
      </div>
      <div class="about-text">
        <div class="section-label">О компании</div>
        <h2>СВОЙ — надёжный подход к делу</h2>
        <div class="gold-line"></div>
        <p>Мы работаем в сфере асфальтирования, благоустройства и строительства.</p>
        <p>Для нас важны организация работ, внимание к деталям и ответственный подход на каждом этапе.</p>
        <p>Наша задача — выполнять работу качественно и выстраивать долгосрочное сотрудничество с заказчиками.</p>
      </div>
    </div>
  </section>

  <section>
    <div class="container">
      <div class="section-label">Наш подход</div>
      <h2>Основа нашей работы</h2>
      <div class="principles">
        <div class="principle">
          <strong>Ответственность</strong>
          <span>Внимание к задачам и договорённостям.</span>
        </div>
        <div class="principle">
          <strong>Организация</strong>
          <span>Продуманный подход к рабочему процессу.</span>
        </div>
        <div class="principle">
          <strong>Результат</strong>
          <span>Ориентация на качество выполненных работ.</span>
        </div>
      </div>
    </div>
  </section>

  <section class="contact-section" id="contacts">
    <div class="container contact-grid">
      <div>
        <div class="section-label">Связаться с нами</div>
        <h2>Обсудим ваш объект</h2>
        <p class="section-intro">Позвоните нам или напишите — обсудим задачу и возможное сотрудничество.</p>
        <div class="buttons">
          <a class="btn primary" href="https://wa.me/79001000456">Написать в WhatsApp</a>
          <a class="btn" href="https://t.me/share/url?url=https%3A%2F%2Fsvoi-stroy.ru&text=Здравствуйте%2C%20хочу%20обсудить%20проект">Telegram</a>
        </div>
      </div>

      <div class="contact-info">
        <div class="contact-item">
          <span>Телефон 1</span>
          <a href="tel:+79001000456">+7-900-1000-456</a>
        </div>
        <div class="contact-item">
          <span>Телефон 2</span>
          <a href="tel:+79960444456">+7-996-044-44-56</a>
        </div>
        <div class="contact-item">
          <span>Электронная почта</span>
          <a href="mailto:svoi-stroy@mail.ru">svoi-stroy@mail.ru</a>
        </div>
        <p class="contact-note">Будем рады обсудить сотрудничество и ваши строительные задачи.</p>
      </div>
    </div>
  </section>
</main>

<footer>
  <div class="container footer-row">
    <div class="footer-logo">СВОЙ</div>
    <div>Асфальтирование · Благоустройство · Строительство</div>
    <div>© 2026 СВОЙ. Все права защищены.</div>
  </div>
</footer>

</body>
</html>
