# 6ix9ine.Cosmeti
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>6ix9ine Cosmetics - A sua pele, sob controle</title>
    <style>
        /* Reset e estilos gerais */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        :root {
            --primary: #9C27B0;
            --secondary: #673AB7;
            --accent: #E91E63;
            --light: #f8fafc;
            --dark: #1e293b;
            --text: #334155;
        }

        body {
            background-color: var(--light);
            color: var(--text);
            line-height: 1.6;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Header */
        header {
            background-color: white;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .header-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
        }

        .logo {
            font-size: 24px;
            font-weight: 700;
            color: var(--primary);
            text-decoration: none;
            display: flex;
            align-items: center;
        }

        .logo span {
            color: var(--secondary);
        }

        nav ul {
            display: flex;
            list-style: none;
        }

        nav ul li {
            margin-left: 25px;
        }

        nav ul li a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 500;
            transition: color 0.3s;
        }

        nav ul li a:hover {
            color: var(--primary);
        }

        .header-icons {
            display: flex;
            gap: 15px;
        }

        .icon {
            font-size: 20px;
            color: var(--dark);
            cursor: pointer;
            transition: color 0.3s;
        }

        .icon:hover {
            color: var(--primary);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            padding: 80px 0;
            text-align: center;
        }

        .hero h1 {
            font-size: 48px;
            margin-bottom: 20px;
        }

        .hero p {
            font-size: 20px;
            max-width: 700px;
            margin: 0 auto 30px;
        }

        .btn {
            display: inline-block;
            background-color: var(--accent);
            color: white;
            padding: 12px 30px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 600;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        /* Produtos */
        .section-title {
            text-align: center;
            margin: 60px 0 40px;
            font-size: 32px;
            color: var(--dark);
        }

        .products {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 30px;
            margin-bottom: 60px;
        }

        .product {
            background-color: white;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s;
        }

        .product:hover {
            transform: translateY(-5px);
        }

        .product-img {
            height: 200px;
            background-color: #f3e5f5;
            display: flex;
            align-items: center;
            justify-content: center;
            overflow: hidden;
        }

        .product-img img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .product-info {
            padding: 20px;
        }

        .product-info h3 {
            margin-bottom: 10px;
            color: var(--dark);
        }

        .product-description {
            margin-bottom: 15px;
            font-size: 14px;
            color: var(--text);
        }

        .product-price {
            font-size: 20px;
            font-weight: 700;
            color: var(--primary);
            margin-bottom: 15px;
        }

        .product-price span {
            font-size: 14px;
            color: var(--text);
        }

        .product-rating {
            color: var(--accent);
            margin-bottom: 15px;
        }

        /* Benefícios */
        .benefits {
            background-color: white;
            padding: 60px 0;
            margin-bottom: 60px;
        }

        .benefits-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
        }

        .benefit {
            text-align: center;
            padding: 30px 20px;
        }

        .benefit-icon {
            font-size: 40px;
            margin-bottom: 20px;
            color: var(--primary);
        }

        .benefit h3 {
            margin-bottom: 15px;
            color: var(--dark);
        }

        /* Sobre */
        .about {
            background-color: #f3e5f5;
            padding: 60px 0;
            margin-bottom: 60px;
        }

        .about-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 40px;
            align-items: center;
        }

        .about-text h2 {
            margin-bottom: 20px;
            color: var(--dark);
        }

        .about-text p {
            margin-bottom: 15px;
        }

        .about-image {
            background-color: #e1bee7;
            height: 300px;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--primary);
            font-size: 60px;
        }

        /* Contacto */
        .contact {
            padding: 60px 0;
            text-align: center;
        }

        .contact-info {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .contact-item {
            padding: 30px 20px;
            background-color: white;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
        }

        .contact-icon {
            font-size: 40px;
            margin-bottom: 20px;
            color: var(--primary);
        }

        .contact-item h3 {
            margin-bottom: 10px;
            color: var(--dark);
        }

        /* Newsletter */
        .newsletter {
            background: linear-gradient(135deg, var(--secondary), var(--primary));
            color: white;
            padding: 60px 0;
            text-align: center;
        }

        .newsletter h2 {
            margin-bottom: 20px;
        }

        .newsletter p {
            max-width: 600px;
            margin: 0 auto 30px;
        }

        .newsletter-form {
            display: flex;
            max-width: 500px;
            margin: 0 auto;
        }

        .newsletter-form input {
            flex: 1;
            padding: 12px 15px;
            border: none;
            border-radius: 30px 0 0 30px;
            outline: none;
        }

        .newsletter-form button {
            background-color: var(--accent);
            color: white;
            border: none;
            padding: 0 25px;
            border-radius: 0 30px 30px 0;
            font-weight: 600;
            cursor: pointer;
            transition: background-color 0.3s;
        }

        .newsletter-form button:hover {
            background-color: #ad1457;
        }

        /* Footer */
        footer {
            background-color: var(--dark);
            color: white;
            padding: 60px 0 30px;
        }

        .footer-content {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 40px;
            margin-bottom: 40px;
        }

        .footer-column h3 {
            margin-bottom: 20px;
            font-size: 18px;
        }

        .footer-column ul {
            list-style: none;
        }

        .footer-column ul li {
            margin-bottom: 10px;
        }

        .footer-column ul li a {
            color: #cbd5e1;
            text-decoration: none;
            transition: color 0.3s;
        }

        .footer-column ul li a:hover {
            color: white;
        }

        .social-icons {
            display: flex;
            gap: 15px;
            margin-top: 15px;
        }

        .social-icon {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            width: 40px;
            height: 40px;
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            color: white;
            text-decoration: none;
            transition: background-color 0.3s;
        }

        .social-icon:hover {
            background-color: var(--primary);
        }

        .copyright {
            text-align: center;
            padding-top: 30px;
            border-top: 1px solid rgba(255, 255, 255, 0.1);
            color: #94a3b8;
            font-size: 14px;
        }

        /* Responsividade */
        @media (max-width: 768px) {
            .header-container {
                flex-direction: column;
                gap: 15px;
            }

            nav ul {
                flex-wrap: wrap;
                justify-content: center;
            }

            nav ul li {
                margin: 5px 10px;
            }

            .hero h1 {
                font-size: 36px;
            }

            .about-content {
                grid-template-columns: 1fr;
            }

            .newsletter-form {
                flex-direction: column;
                gap: 10px;
            }

            .newsletter-form input,
            .newsletter-form button {
                border-radius: 30px;
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="container header-container">
            <a href="#" class="logo">6ix9ine <span>cosmetics</span></a>
            <nav>
                <ul>
                    <li><a href="#">Início</a></li>
                    <li><a href="#produtos">Produtos</a></li>
                    <li><a href="#beneficios">Benefícios</a></li>
                    <li><a href="#sobre">Sobre</a></li>
                    <li><a href="#contacto">Contacto</a></li>
                </ul>
            </nav>
            <div class="header-icons">
                <div class="icon">🔍</div>
                <div class="icon">👤</div>
                <div class="icon">🛒</div>
            </div>
        </div>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <h1>A sua pele, sob controle</h1>
            <p>Produtos de skincare especializados para acne e controle de oleosidade. Resultados visíveis em poucas semanas.</p>
            <a href="#produtos" class="btn">Ver Produtos</a>
        </div>
    </section>

    <!-- Produtos -->
    <section class="container" id="produtos">
        <h2 class="section-title">Nossos Produtos</h2>
        <div class="products">
            <div class="product">
                <div class="product-img">
                    <img src="1000507520.jpg" alt="Turmeric Antioxygem Face Cream">
                </div>
                <div class="product-info">
                    <h3>Turmeric Antioxygem Acne Cream</h3>
                    <div class="product-description">Creme facial com açafrão e antioxidantes para tratamento de acne e prevenção de manchas.</div>
                    <div class="product-price">850 <span>MT</span></div>
                    <div class="product-rating">★★★★★</div>
                    <a href="#" class="btn">Comprar Agora</a>
                </div>
            </div>
            <div class="product">
                <div class="product-img">
                    <img src="1000507575.jpg" alt="Tea Tree Essential Oil">
                </div>
                <div class="product-info">
                    <h3>Tea Tree Acne Oil Control Face Serum</h3>
                    <div class="product-description">Sérum facial com tea tree para controle de oleosidade e redução de acne.</div>
                    <div class="product-price">720 <span>MT</span></div>
                    <div class="product-rating">★★★★☆</div>
                    <a href="#" class="btn">Comprar Agora</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Benefícios -->
    <section class="benefits" id="beneficios">
        <div class="container">
            <h2 class="section-title">Benefícios dos Nossos Produtos</h2>
            <div class="benefits-grid">
                <div class="benefit">
                    <div class="benefit-icon">✨</div>
                    <h3>Redução de Acne</h3>
                    <p>Combate eficazmente a acne e previne novas erupções</p>
                </div>
                <div class="benefit">
                    <div class="benefit-icon">⚖️</div>
                    <h3>Controle de Oleosidade</h3>
                    <p>Regula a produção de sebo sem ressecar a pele</p>
                </div>
                <div class="benefit">
                    <div class="benefit-icon">🌱</div>
                    <h3>Ingredientes Naturais</h3>
                    <p>Fórmulas com ingredientes naturais e seguros</p>
                </div>
                <div class="benefit">
                    <div class="benefit-icon">⏱️</div>
                    <h3>Resultados Rápidos</h3>
                    <p>Melhorias visíveis nas primeiras semanas de uso</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Sobre -->
    <section class="about" id="sobre">
        <div class="container">
            <div class="about-content">
                <div class="about-text">
                    <h2>Sobre a 6ix9ine Cosmetics</h2>
                    <p>Somos especialistas em cuidados para pele acneica e oleosa. Nossa missão é ajudar você a ter o controle sobre sua pele.</p>
                    <p>Desenvolvemos produtos específicos para quem sofre com acne e excesso de oleosidade, utilizando ingredientes comprovadamente eficazes.</p>
                    <p>Acreditamos que todos merecem ter uma pele saudável e confiante.</p>
                    <a href="#contacto" class="btn">Fale Connosco</a>
                </div>
                <div class="about-image">
                    🧴
                </div>
            </div>
        </div>
    </section>

    <!-- Contacto -->
    <section class="contact" id="contacto">
        <div class="container">
            <h2 class="section-title">Entre em Contacto</h2>
            <div class="contact-info">
                <div class="contact-item">
                    <div class="contact-icon">📞</div>
                    <h3>Telefone</h3>
                    <p>834975180</p>
                </div>
                <div class="contact-item">
                    <div class="contact-icon">✉️</div>
                    <h3>E-mail</h3>
                    <p>6ix9ine.cosmetics@gmail.com</p>
                </div>
                <div class="contact-item">
                    <div class="contact-icon">📍</div>
                    <h3>Localização</h3>
                    <p>Maputo, Moçambique</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Newsletter -->
    <section class="newsletter">
        <div class="container">
            <h2>Receba Dicas de Skincare</h2>
            <p>Inscreva-se para receber cuidados personalizados, ofertas exclusivas e novidades sobre nossos produtos.</p>
            <form class="newsletter-form">
                <input type="email" placeholder="Seu melhor e-mail" required>
                <button type="submit">Inscrever</button>
            </form>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="footer-column">
                    <h3>6ix9ine cosmetics</h3>
                    <p>A sua pele, sob controle. Produtos especializados para acne e oleosidade.</p>
                    <div class="social-icons">
                        <a href="#" class="social-icon">📘</a>
                        <a href="#" class="social-icon">📷</a>
                        <a href="#" class="social-icon">🐦</a>
                        <a href="#" class="social-icon">📽️</a>
                    </div>
                </div>
                <div class="footer-column">
                    <h3>Links Rápidos</h3>
                    <ul>
                        <li><a href="#">Início</a></li>
                        <li><a href="#produtos">Produtos</a></li>
                        <li><a href="#beneficios">Benefícios</a></li>
                        <li><a href="#sobre">Sobre Nós</a></li>
                        <li><a href="#contacto">Contacto</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Produtos</h3>
                    <ul>
                        <li><a href="#">Turmeric Antioxygem Acne Cream</a></li>
                        <li><a href="#">Tea Tree Acne Oil Control Face Serum</a></li>
                        <li><a href="#">Kit Completo</a></li>
                    </ul>
                </div>
                <div class="footer-column">
                    <h3>Contacto</h3>
                    <ul>
                        <li>📞 834975180</li>
                        <li>✉️ 6ix9ine.cosmetics@gmail.com</li>
                        <li>📍 Maputo, Moçambique</li>
                    </ul>
                </div>
            </div>
            <div class="copyright">
                <p>&copy; 2023 6ix9ine cosmetics. Todos os direitos reservados.</p>
            </div>
        </div>
    </footer>
</body>
</html>
