<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>KAFFE • Café de Especialidad</title>
    <style>
        :root {
            --crema: #f5e6d3;
            --marron-oscuro: #3e2723;
            --marron-medio: #5d4037;
            --dorado: #c8a97e;
            --blanco: #fffaf5;
            --negro-suave: #1a1a1a;
            --gris: #8d8d8d;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Poppins', 'Segoe UI', system-ui, sans-serif;
            background-color: var(--blanco);
            color: var(--marron-oscuro);
            overflow-x: hidden;
            line-height: 1.6;
        }

        /* NAVBAR */
        .navbar {
            position: fixed;
            top: 0;
            width: 100%;
            z-index: 1000;
            background: rgba(255, 250, 245, 0.85);
            backdrop-filter: blur(20px);
            -webkit-backdrop-filter: blur(20px);
            border-bottom: 1px solid rgba(200, 169, 126, 0.2);
            transition: all 0.3s ease;
        }

        .navbar.scrolled {
            background: rgba(255, 250, 245, 0.95);
            box-shadow: 0 4px 30px rgba(0, 0, 0, 0.08);
        }

        .nav-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 1.2rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 2rem;
            font-weight: 700;
            color: var(--marron-oscuro);
            text-decoration: none;
            letter-spacing: 2px;
            transition: color 0.3s;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .logo span {
            color: var(--dorado);
        }

        .nav-links {
            display: flex;
            gap: 2.5rem;
            align-items: center;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--marron-medio);
            font-weight: 500;
            font-size: 0.95rem;
            letter-spacing: 1px;
            text-transform: uppercase;
            position: relative;
            transition: color 0.3s;
        }

        .nav-links a::after {
            content: '';
            position: absolute;
            bottom: -6px;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--dorado);
            transition: width 0.3s ease;
        }

        .nav-links a:hover {
            color: var(--marron-oscuro);
        }

        .nav-links a:hover::after {
            width: 100%;
        }

        .cart-icon {
            position: relative;
            cursor: pointer;
            font-size: 1.4rem;
            transition: transform 0.3s;
        }

        .cart-icon:hover {
            transform: scale(1.1);
        }

        .cart-count {
            position: absolute;
            top: -10px;
            right: -14px;
            background: var(--dorado);
            color: var(--blanco);
            border-radius: 50%;
            width: 22px;
            height: 22px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.7rem;
            font-weight: 700;
            transition: all 0.3s;
        }

        .mobile-menu-btn {
            display: none;
            background: none;
            border: none;
            font-size: 1.8rem;
            cursor: pointer;
            color: var(--marron-oscuro);
        }

        /* HERO */
        .hero {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            background: linear-gradient(135deg, #3e2723 0%, #5d4037 40%, #2c1a12 100%);
            color: var(--crema);
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle at 30% 50%, rgba(200, 169, 126, 0.08) 0%, transparent 50%),
                radial-gradient(circle at 70% 30%, rgba(245, 230, 211, 0.05) 0%, transparent 50%);
            animation: heroBg 20s ease-in-out infinite alternate;
        }

        @keyframes heroBg {
            0% {
                transform: translate(0, 0) rotate(0deg);
            }
            100% {
                transform: translate(-5%, -3%) rotate(2deg);
            }
        }

        .hero-content {
            position: relative;
            z-index: 1;
            max-width: 800px;
            padding: 2rem;
        }

        .hero-badge {
            display: inline-block;
            background: rgba(200, 169, 126, 0.15);
            border: 1px solid rgba(200, 169, 126, 0.3);
            color: var(--dorado);
            padding: 0.6rem 1.8rem;
            border-radius: 50px;
            font-size: 0.85rem;
            letter-spacing: 3px;
            text-transform: uppercase;
            margin-bottom: 2rem;
            backdrop-filter: blur(10px);
        }

        .hero h1 {
            font-size: 5rem;
            font-weight: 700;
            line-height: 1.1;
            margin-bottom: 1.5rem;
            letter-spacing: -1px;
        }

        .hero h1 span {
            color: var(--dorado);
            display: block;
            font-size: 3.5rem;
            font-weight: 300;
            font-style: italic;
        }

        .hero p {
            font-size: 1.2rem;
            opacity: 0.85;
            margin-bottom: 2.5rem;
            max-width: 500px;
            margin-left: auto;
            margin-right: auto;
            font-weight: 300;
        }

        .btn {
            display: inline-block;
            padding: 1rem 2.5rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: 600;
            letter-spacing: 1px;
            text-transform: uppercase;
            font-size: 0.9rem;
            transition: all 0.4s cubic-bezier(0.23, 1, 0.32, 1);
            cursor: pointer;
            border: none;
            position: relative;
            overflow: hidden;
        }

        .btn-primary {
            background: var(--dorado);
            color: var(--marron-oscuro);
            box-shadow: 0 10px 30px rgba(200, 169, 126, 0.3);
        }

        .btn-primary:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(200, 169, 126, 0.4);
            background: #d4b68a;
        }

        .btn-outline {
            background: transparent;
            color: var(--crema);
            border: 2px solid rgba(245, 230, 211, 0.4);
            margin-left: 1rem;
        }

        .btn-outline:hover {
            background: rgba(245, 230, 211, 0.1);
            border-color: var(--crema);
            transform: translateY(-3px);
        }
                /* PRODUCTS */
        .section {
            padding: 7rem 2rem;
        }

        .section-title {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-title h2 {
            font-size: 3rem;
            color: var(--marron-oscuro);
            margin-bottom: 0.5rem;
            letter-spacing: -1px;
        }

        .section-title .line {
            width: 60px;
            height: 3px;
            background: var(--dorado);
            margin: 1rem auto;
            border-radius: 5px;
        }

        .section-title p {
            color: var(--gris);
            font-weight: 300;
        }

        .products-grid {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2.5rem;
        }

        .product-card {
            background: #fff;
            border-radius: 24px;
            overflow: hidden;
            box-shadow: 0 10px 40px rgba(0, 0, 0, 0.06);
            transition: all 0.4s cubic-bezier(0.23, 1, 0.32, 1);
            cursor: pointer;
            position: relative;
        }

        .product-card:hover {
            transform: translateY(-12px);
            box-shadow: 0 25px 60px rgba(0, 0, 0, 0.12);
        }

        .product-image {
            height: 280px;
            position: relative;
            overflow: hidden;
        }

        .product-image .coffee-img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }

        .product-card:hover .coffee-img {
            transform: scale(1.1);
        }

        .product-tag {
            position: absolute;
            top: 1rem;
            right: 1rem;
            background: var(--dorado);
            color: #fff;
            padding: 0.4rem 1rem;
            border-radius: 50px;
            font-size: 0.75rem;
            font-weight: 600;
            letter-spacing: 1px;
            z-index: 2;
        }
                .product-info {
            padding: 1.8rem;
        }

        .product-info h3 {
            font-size: 1.4rem;
            margin-bottom: 0.3rem;
            color: var(--marron-oscuro);
        }

        .product-origin {
            color: var(--dorado);
            font-size: 0.85rem;
            font-weight: 500;
            letter-spacing: 1px;
            margin-bottom: 0.8rem;
        }

        .product-desc {
            color: var(--gris);
            font-size: 0.9rem;
            margin-bottom: 1.2rem;
            line-height: 1.5;
        }

        .product-bottom {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .price {
            font-size: 1.6rem;
            font-weight: 700;
            color: var(--marron-oscuro);
        }

        .add-to-cart {
            width: 45px;
            height: 45px;
            border-radius: 50%;
            background: var(--marron-oscuro);
            color: #fff;
            border: none;
            font-size: 1.3rem;
            cursor: pointer;
            transition: all 0.3s;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .add-to-cart:hover {
            background: var(--dorado);
            transform: rotate(90deg);
        }

        /* ABOUT */
        .about {
            background: var(--marron-oscuro);
            color: var(--crema);
            text-align: center;
        }

        .about .section-title h2 {
            color: var(--crema);
        }

        .about-content {
            max-width: 700px;
            margin: 0 auto;
            font-size: 1.1rem;
            font-weight: 300;
            opacity: 0.9;
            line-height: 1.8;
        }

        .stats {
            display: flex;
            justify-content: center;
            gap: 4rem;
            margin-top: 3rem;
            flex-wrap: wrap;
        }

        .stat-item {
            text-align: center;
        }

        .stat-number {
            font-size: 3rem;
            font-weight: 700;
            color: var(--dorado);
        }

        .stat-label {
            font-size: 0.85rem;
            text-transform: uppercase;
            letter-spacing: 2px;
            opacity: 0.7;
        }

        /* CART MODAL */
        .cart-modal {
            position: fixed;
            top: 0;
            right: -100%;
            width: 100%;
            max-width: 420px;
            height: 100vh;
            background: #fff;
            z-index: 2000;
            box-shadow: -10px 0 40px rgba(0, 0, 0, 0.15);
            transition: right 0.5s cubic-bezier(0.23, 1, 0.32, 1);
            display: flex;
            flex-direction: column;
            padding: 2rem;
        }

        .cart-modal.active {
            right: 0;
        }

        .cart-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
            z-index: 1999;
            opacity: 0;
            pointer-events: none;
            transition: opacity 0.4s;
        }

        .cart-overlay.active {
            opacity: 1;
            pointer-events: all;
        }

        .cart-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 2rem;
        }

        .cart-header h3 {
            font-size: 1.5rem;
            color: var(--marron-oscuro);
        }

        .close-cart {
            background: none;
            border: none;
            font-size: 2rem;
            cursor: pointer;
            color: var(--marron-oscuro);
            transition: transform 0.3s;
        }

        .close-cart:hover {
            transform: rotate(90deg);
        }

        .cart-items {
            flex: 1;
            overflow-y: auto;
        }

        .cart-item {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 1rem 0;
            border-bottom: 1px solid #eee;
        }

        .cart-item-info h4 {
            font-size: 0.95rem;
            color: var(--marron-oscuro);
        }

        .cart-item-info p {
            font-size: 0.8rem;
            color: var(--gris);
        }

        .remove-item {
            background: none;
            border: none;
            color: #c0392b;
            cursor: pointer;
            font-size: 1.2rem;
            transition: transform 0.3s;
        }

        .remove-item:hover {
            transform: scale(1.2);
        }

        .cart-total {
            font-size: 1.3rem;
            font-weight: 700;
            padding: 1.5rem 0;
            text-align: right;
            color: var(--marron-oscuro);
        }

        .checkout-btn {
            width: 100%;
            padding: 1rem;
            background: var(--marron-oscuro);
            color: #fff;
            border: none;
            border-radius: 50px;
            font-size: 1rem;
            font-weight: 600;
            letter-spacing: 1px;
            cursor: pointer;
            transition: all 0.3s;
            text-transform: uppercase;
        }

        .checkout-btn:hover {
            background: var(--dorado);
        }

        .empty-cart {
            text-align: center;
            color: var(--gris);
            margin-top: 5rem;
            font-size: 1.1rem;
        }

        /* FOOTER */
        .footer {
            background: var(--negro-suave);
            color: var(--crema);
            text-align: center;
            padding: 3rem 2rem;
            font-weight: 300;
            letter-spacing: 1px;
        }

        .footer .logo {
            color: var(--crema);
            justify-content: center;
            margin-bottom: 1rem;
            font-size: 1.5rem;
        }

        .toast {
            position: fixed;
            bottom: 2rem;
            right: 2rem;
            background: var(--marron-oscuro);
            color: #fff;
            padding: 1rem 2rem;
            border-radius: 50px;
            font-weight: 500;
            z-index: 3000;
            opacity: 0;
            transform: translateY(20px);
            transition: all 0.4s cubic-bezier(0.23, 1, 0.32, 1);
            pointer-events: none;
        }

        .toast.show {
            opacity: 1;
            transform: translateY(0);
        }

        @media (max-width: 768px) {
            .nav-links {
                position: fixed;
                top: 0;
                right: -100%;
                width: 70%;
                height: 100vh;
                background: #fff;
                flex-direction: column;
                justify-content: center;
                gap: 2rem;
                transition: right 0.4s cubic-bezier(0.23, 1, 0.32, 1);
                box-shadow: -10px 0 30px rgba(0, 0, 0, 0.1);
                z-index: 1500;
            }
            .nav-links.active {
                right: 0;
            }
            .mobile-menu-btn {
                display: block;
                z-index: 1600;
            }
            .hero h1 {
                font-size: 3rem;
            }
            .hero h1 span {
                font-size: 2.2rem;
            }
            .btn-outline {
                margin-left: 0;
                margin-top: 1rem;
            }
        }
    </style>
</head>
<body>
    <!-- NAVBAR -->
    <nav class="navbar" id="navbar">
        <div class="nav-container">
            <a href="#" class="logo">KAFFE<span>.</span></a>
            <ul class="nav-links" id="navLinks">
                <li><a href="#home">Inicio</a></li>
                <li><a href="#products">Productos</a></li>
                <li><a href="#about">Nosotros</a></li>
                <li>
                    <div class="cart-icon" id="cartIcon">
                        🛒
                        <span class="cart-count" id="cartCount">0</span>
                    </div>
                </li>
            </ul>
            <button class="mobile-menu-btn" id="mobileMenuBtn">☰</button>
        </div>
    </nav>

    <!-- CART OVERLAY -->
    <div class="cart-overlay" id="cartOverlay"></div>

    <!-- CART MODAL -->
    <div class="cart-modal" id="cartModal">
        <div class="cart-header">
            <h3>Tu Carrito</h3>
            <button class="close-cart" id="closeCart">✕</button>
        </div>
        <div class="cart-items" id="cartItems">
            <p class="empty-cart">Tu carrito está vacío 🛒</p>
        </div>
        <div class="cart-total" id="cartTotal">Total: $0</div>
        <button class="checkout-btn" id="checkoutBtn">Finalizar Compra</button>
    </div>

    <!-- TOAST -->
    <div class="toast" id="toast">¡Añadido al carrito!</div>
        <!-- HERO -->
    <section class="hero" id="home">
        <div class="hero-content">
            <div class="hero-badge">★ Café de Especialidad ★</div>
            <h1>El arte del <span>café perfecto</span></h1>
            <p>Granos seleccionados de las mejores regiones del mundo, tostados con pasión para despertar tus sentidos.</p>
            <a href="#products" class="btn btn-primary">Explorar Colección</a>
            <a href="#about" class="btn btn-outline">Conócenos</a>
        </div>
    </section>

    <!-- PRODUCTS -->
    <section class="section" id="products">
        <div class="section-title">
            <h2>Nuestra Selección</h2>
            <div class="line"></div>
            <p>Descubre los clásicos de la cafetería porteña</p>
        </div>
        <div class="products-grid" id="productsGrid">
            <!-- Generado por JS -->
        </div>
    </section>

    <!-- ABOUT -->
    <section class="section about" id="about">
        <div class="section-title">
            <h2>Nuestra Historia</h2>
            <div class="line"></div>
        </div>
        <div class="about-content">
            <p>Desde 1987, en KAFFE nos dedicamos a buscar los granos más excepcionales del planeta. Trabajamos directamente con pequeños productores en Colombia, Etiopía y Costa Rica, asegurando comercio justo y la más alta calidad en cada taza.</p>
        </div>
        <div class="stats">
            <div class="stat-item">
                <div class="stat-number">35+</div>
                <div class="stat-label">Años de experiencia</div>
            </div>
            <div class="stat-item">
                <div class="stat-number">12</div>
                <div class="stat-label">Países</div>
            </div>
            <div class="stat-item">
                <div class="stat-number">50k+</div>
                <div class="stat-label">Clientes felices</div>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer class="footer">
        <a href="#" class="logo">KAFFE<span>.</span></a>
        <p>© 2026 KAFFE Coffee Co. • Buenos Aires, Argentina • Hecho con ❤️ y mucho café</p>
    </footer>
        <script>
        // ===== PRODUCTOS - Cafetería Porteña con imágenes reales =====
        const products = [
            { 
                id: 1, 
                name: 'Café Solo', 
                origin: 'Clásico Argentino', 
                desc: 'Expresso puro e intenso. La base de todo buen café. Notas ahumadas y cuerpo firme.', 
                price: 3500, 
                image: 'https://images.unsplash.com/photo-1572442388796-11668a67e53d?w=400&h=300&fit=crop',
                tag: 'Clásico' 
            },
            { 
                id: 2, 
                name: 'Café Cortado', 
                origin: 'Tradición Porteña', 
                desc: 'Expresso con un toque de leche vaporizada. Equilibrio perfecto entre intensidad y suavidad.', 
                price: 3500, 
                image: 'https://images.unsplash.com/photo-1461023058943-07fcbe16d735?w=400&h=300&fit=crop',
                tag: 'Favorito' 
            },
            { 
                id: 3, 
                name: 'Café con Leche', 
                origin: 'Desayuno Argentino', 
                desc: 'Mitad café, mitad leche cremosa. El infaltable de las mañanas con medialunas.', 
                price: 5000, 
                image: 'https://images.unsplash.com/photo-1570968915860-54d5c301fa9f?w=400&h=300&fit=crop',
                tag: 'Popular' 
            },
            { 
                id: 4, 
                name: 'Lágrima', 
                origin: 'Suave Porteño', 
                desc: 'Leche vaporizada con un toque sutil de café. Ideal para quienes prefieren sabores delicados.', 
                price: 4000, 
                image: 'https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?w=400&h=300&fit=crop',
                tag: 'Suave' 
            },
            { 
                id: 5, 
                name: 'Café Irlandés', 
                origin: 'Especialidad', 
                desc: 'Café caliente con whisky irlandés, azúcar moreno y crema batida. Un clásico reconfortante.', 
                price: 7000, 
                image: 'https://images.pexels.com/photos/312418/pexels-photo-312418.jpeg?auto=compress&w=400&h=300&fit=crop',
                tag: 'Premium' 
            },
        ];

        // ===== ESTADO DEL CARRITO =====
        let cart = JSON.parse(localStorage.getItem('kaffeCart')) || [];

        function saveCart() { localStorage.setItem('kaffeCart', JSON.stringify(cart)); }
        function updateCartCount() {
            const count = cart.reduce((sum, item) => sum + item.quantity, 0);
            document.getElementById('cartCount').textContent = count;
        }
        function updateCartTotal() {
            const total = cart.reduce((sum, item) => sum + item.price * item.quantity, 0);
            document.getElementById('cartTotal').textContent = `Total: $${total.toLocaleString('es-AR')}`;
        }

        // ===== RENDERIZAR PRODUCTOS =====
        function renderProducts() {
            const grid = document.getElementById('productsGrid');
            grid.innerHTML = products.map(p => `
            <div class="product-card">
              <div class="product-image">
                <img src="${p.image}" alt="${p.name}" class="coffee-img">
                <span class="product-tag">${p.tag}</span>
              </div>
              <div class="product-info">
                <h3>${p.name}</h3>
                <p class="product-origin">${p.origin}</p>
                <p class="product-desc">${p.desc}</p>
                <div class="product-bottom">
                  <span class="price">$${p.price.toLocaleString('es-AR')}</span>
                  <button class="add-to-cart" data-id="${p.id}">+</button>
                </div>
              </div>
            </div>
          `).join('');

            // Event listeners para botones +
            document.querySelectorAll('.add-to-cart').forEach(btn => {
                btn.addEventListener('click', (e) => {
                    e.stopPropagation();
                    const id = parseInt(btn.dataset.id);
                    addToCart(id);
                });
            });
        }

        // ===== AÑADIR AL CARRITO =====
        function addToCart(productId) {
            const product = products.find(p => p.id === productId);
            const existing = cart.find(item => item.id === productId);
            if (existing) {
                existing.quantity++;
            } else {
                cart.push({ ...product, quantity: 1 });
            }
            saveCart();
            updateCartCount();
            renderCartItems();
            showToast(`¡${product.name} añadido! ☕`);
        }

        // ===== ELIMINAR DEL CARRITO =====
        function removeFromCart(productId) {
            cart = cart.filter(item => item.id !== productId);
            saveCart();
            updateCartCount();
            renderCartItems();
        }

        // ===== RENDERIZAR CARRITO =====
        function renderCartItems() {
            const container = document.getElementById('cartItems');
            if (cart.length === 0) {
                container.innerHTML = '<p class="empty-cart">Tu carrito está vacío 🛒</p>';
            } else {
                container.innerHTML = cart.map(item => `
              <div class="cart-item">
                <div class="cart-item-info">
                  <h4>${item.name} x${item.quantity}</h4>
                  <p>$${item.price.toLocaleString('es-AR')} c/u</p>
                </div>
                <button class="remove-item" data-id="${item.id}">🗑️</button>
              </div>
            `).join('');

                document.querySelectorAll('.remove-item').forEach(btn => {
                    btn.addEventListener('click', () => {
                        removeFromCart(parseInt(btn.dataset.id));
                    });
                });
            }
            updateCartTotal();
        }

        // ===== TOAST =====
        function showToast(message) {
            const toast = document.getElementById('toast');
            toast.textContent = message;
            toast.classList.add('show');
            clearTimeout(toast._timeout);
            toast._timeout = setTimeout(() => toast.classList.remove('show'), 2500);
        }

        // ===== CARRITO MODAL =====
        const cartModal = document.getElementById('cartModal');
        const cartOverlay = document.getElementById('cartOverlay');
        const cartIcon = document.getElementById('cartIcon');
        const closeCart = document.getElementById('closeCart');
        const checkoutBtn = document.getElementById('checkoutBtn');

        function openCart() {
            cartModal.classList.add('active');
            cartOverlay.classList.add('active');
            renderCartItems();
        }

        function closeCartModal() {
            cartModal.classList.remove('active');
            cartOverlay.classList.remove('active');
        }

        cartIcon.addEventListener('click', openCart);
        closeCart.addEventListener('click', closeCartModal);
        cartOverlay.addEventListener('click', closeCartModal);

        checkoutBtn.addEventListener('click', () => {
            if (cart.length === 0) {
                showToast('¡Tu carrito está vacío!');
                return;
            }
            const total = cart.reduce((s, i) => s + i.price * i.quantity, 0);
            alert(`🧾 ¡Gracias por tu compra!\n\nTotal: $${total.toLocaleString('es-AR')}\n\nTu café está en camino. ☕\n\n¡Disfrutalo!`);
            cart = [];
            saveCart();
            updateCartCount();
            renderCartItems();
            closeCartModal();
            showToast('¡Compra realizada con éxito! 🎉');
        });

        // ===== MOBILE MENU =====
        const mobileMenuBtn = document.getElementById('mobileMenuBtn');
        const navLinks = document.getElementById('navLinks');
        mobileMenuBtn.addEventListener('click', () => {
            navLinks.classList.toggle('active');
        });
        navLinks.querySelectorAll('a').forEach(link => {
            link.addEventListener('click', () => {
                navLinks.classList.remove('active');
            });
        });

        // ===== NAVBAR SCROLL =====
        window.addEventListener('scroll', () => {
            const navbar = document.getElementById('navbar');
            if (window.scrollY > 50) {
                navbar.classList.add('scrolled');
            } else {
                navbar.classList.remove('scrolled');
            }
        });

        // ===== INICIALIZAR =====
        renderProducts();
        updateCartCount();
        renderCartItems();
    </script>
</body>
</html>
