# Lunara.github.io
Site para a venda de perfumes
<!DOCTYPE html>
<html lang="pt-br">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Lunara - Perfume Lyra</title>

  <!-- Google Fonts -->
  <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@700&family=Libertinus+Sans&family=Lora&family=Raleway&display=swap" rel="stylesheet">

  <style>
    /* Reset básico */
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body {
      font-family: 'Raleway', sans-serif;
      background-color: #fffafc;
      color: #333;
      line-height: 1.6;
    }

    /* ===== Banner ===== */
    header.banner {
      background: url('https://i.pinimg.com/736x/1f/5a/44/1f5a44423b4a0f8bb302bac5d014b85e.jpg') center/cover no-repeat;
      height: 650px;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      position: relative;
    }

    .banner-overlay {
      background-color: rgba(0, 0, 0, 0.5);
      padding: 40px;
      color: #fff;
      text-align: center;
      font-size: 2rem;
      border-radius: 10px;
    }

    /* ===== Logo ===== */
    .logo-container {
      text-align: center;
      margin: 40px 0 20px;
    }

    .logo-container img {
      max-width: 180px;
      height: auto;
    }

    /* ===== Introdução ===== */
    .intro {
      padding: 20px;
      text-align: center;
    }

    .brand-name {
      font-family: 'Playfair Display', serif;
      font-size: 48px;
      letter-spacing: 4px;
      margin-bottom: 20px;
    }

    .intro hr {
      width: 80px;
      margin: 0 auto 30px;
      border: none;
      border-top: 2px solid #AC11FA;
    }

    .company-info p {
      max-width: 800px;
      margin: 0 auto 40px;
      font-size: 1.2rem;
    }

    /* ===== Galeria ===== */
    .launch-images,
    .product-images {
      display: flex;
      justify-content: center;
      gap: 20px;
      flex-wrap: wrap;
    }

    .launch-images img,
    .product-images img {
      width: 300px;
      border-radius: 10px;
      object-fit: cover;
    }

    /* ===== Produto ===== */
    .product-section {
      padding: 60px 20px;
      background-color: #f8f4f9;
      text-align: center;
    }

    .product-title {
      font-family: 'Playfair Display', serif;
      font-weight: 700;
      font-size: 1.8rem;
      margin-bottom: 15px;
      color: #333;
    }

    .buy-button {
      background-color: #AC11FA;
      color: #fff;
      font-family: 'Lora', serif;
      padding: 12px 30px;
      border: none;
      border-radius: 8px;
      font-size: 1rem;
      cursor: pointer;
      margin: 20px auto;
      display: inline-block;
      transition: background-color 0.3s ease;
    }

    .buy-button:hover {
      background-color: #9513d1;
    }

    .product-details {
      max-width: 600px;
      margin: 0 auto;
      text-align: left;
    }

    .price {
      font-family: 'Libertinus Sans', sans-serif;
      font-size: 1.5rem;
      margin-bottom: 20px;
    }

    .original-price {
      text-decoration: line-through;
      color: #888;
      margin-right: 10px;
    }

    .discounted-price {
      color: #c2185b;
      font-weight: bold;
    }

    .description {
      font-size: 1.1rem;
      color: #555;
      margin-bottom: 20px;
    }

    .divider {
      margin: 30px auto;
      width: 60%;
      border: 0;
      border-top: 1px solid #ccc;
    }

    /* ===== Responsividade ===== */
    @media (max-width: 768px) {
      .brand-name {
        font-size: 36px;
      }

      .launch-images img {
        width: 90%;
      }
    }
  </style>
</head>
<body>

  <!-- Banner -->
  <header class="banner" onclick="scrollToLyra()">
    <div class="banner-overlay">
      🌙 Descubra o brilho de Lyra
    </div>
  </header>

  <!-- Logo -->
  <div class="logo-container">
    <img src="https://i.pinimg.com/736x/ad/77/04/ad770414d34fb4d546b88f0ad657a709.jpg" alt="Logo da marca Lunara, perfumes artesanais" />
  </div>

  <!-- Introdução -->
  <section class="intro">
    <h1 class="brand-name">LUNARA</h1>
    <hr />
    <div class="company-info">
      <p>
        A Lunara é uma marca que busca capturar a essência da elegância e sofisticação. O nome vem da fusão de "Luna" (luz, em latim) com "ara" (altar, brilho ou proteção), transmitindo beleza mística, poder feminino e autenticidade.
      </p>
      <p>
        Nosso novo lançamento, Lyra, representa o brilho das estrelas em forma de fragrância.
      </p>
    </div>

    <h2 class="brand-name">NOVO LANÇAMENTO</h2>
          <img src="https://i.pinimg.com/736x/7c/db/3d/7cdb3d3c150a32dbccb3d865c91891cc.jpg" width="700" height="450" alt="Caixa do perfume Lyra">
     </section>

  <!-- Produto Lyra -->
  <main id="lyra" class="product-section">
    <h3 class="product-title">Lunara Lyra - 200ml</h3>
    <p class="description">Novo Lançamento!</p>

    <div class="launch-images">
      <img src="https://i.pinimg.com/736x/ca/5c/cf/ca5ccf9bc952c4237ba92216d71de5cc.jpg" alt="Caixa do perfume Lyra">
      <img src="https://i.pinimg.com/736x/05/4b/23/054b2314d60efda3bc5336553f5e9ae5.jpg" alt="Perfume Lyra de frente">
      <img src="https://i.pinimg.com/736x/d0/65/2b/d0652b7f38ae8414b15cd7222892c76f.jpg" alt="Perfume Lyra de lado">
    </div>

    <!-- Botão Comprar -->
    <button class="buy-button">Comprar</button>

    <div class="product-details">
      <p class="price">
        <span class="original-price">R$ 299,90</span>
        <span class="discounted-price">R$ 199,90</span>
      </p>
      <p class="price">
        <span class="original-price">4X R$ 74,99</span>
        <span class="discounted-price">R$ 49,99 sem juros</span>
      </p>

      <p class="description">
        Lyra é uma fragrância floral com notas suaves de Baunilha, Pralinê, Fava Tonka e toques de frescor. Inspirada na constelação Lyra, evoca sentimentos de serenidade, mistério e autodescoberta.
      </p>
      <p class="description">
        Ideal para quem ama o espaço e a beleza do céu noturno. Uma assinatura que exala elegância.
      </p>
      <hr class="divider" />
      <p class="description">
        Lyra é o sussurro do vento cósmico em uma noite de verão. Um perfume que desliza sobre a pele como a luz da lua.
      </p>
      <hr class="divider" />
      <p class="description">
        Contém óleos essenciais (20-40%), garantindo intensidade e fixação por até 12 horas.
      </p>
      <hr class="divider" />
      <p class="description">
        Frasco de 200ml — intensidade e longa duração em cada aplicação.
      </p>
      <hr class="divider" />
      <p class="description">
        Criado e assinado por: Ana Lívia, Rafaella, Layla, Ana Luísa, Anita, Ayron e Gustavo (Equipe Lyra)
      </p>
    </div>
  </main>

  <!-- JavaScript -->
  <script>
    function scrollToLyra() {
      const section = document.getElementById("lyra");
      if (section) {
        section.scrollIntoView({ behavior: "smooth" });
      }
    }
  </script>
</body>
</html>
