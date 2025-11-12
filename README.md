<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>El Mundo de los Tigres Dientes de Sable</title>
    <style>
        /* Reset y estilos base */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Arial', sans-serif;
        }
        
        body {
            background-color: #f5f5f5;
            color: #333;
            overflow-x: hidden;
        }
        
        /* Animaciones */
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        @keyframes slideInFromLeft {
            from { transform: translateX(-100%); }
            to { transform: translateX(0); }
        }
        
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.05); }
            100% { transform: scale(1); }
        }
        
        @keyframes roar {
            0% { transform: rotate(0deg); }
            25% { transform: rotate(5deg); }
            50% { transform: rotate(0deg); }
            75% { transform: rotate(-5deg); }
            100% { transform: rotate(0deg); }
        }
        
        /* Header y navegación */
        header {
            background: linear-gradient(135deg, #8B4513 0%, #A0522D 100%);
            color: white;
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            z-index: 1000;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
            animation: fadeIn 1.5s ease-out;
        }
        
        .nav-container {
            display: flex;
            justify-content: space-between;
            align-items: center;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 2rem;
        }
        
        .logo {
            font-size: 1.8rem;
            font-weight: bold;
            display: flex;
            align-items: center;
        }
        
        .logo img {
            height: 50px;
            margin-right: 10px;
            animation: roar 2s infinite;
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 2rem;
            position: relative;
        }
        
        nav ul li a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            transition: all 0.3s ease;
            padding: 0.5rem 0;
        }
        
        nav ul li a:hover {
            color: #FFD700;
        }
        
        nav ul li a::after {
            content: '';
            position: absolute;
            width: 0;
            height: 2px;
            background: #FFD700;
            bottom: 0;
            left: 0;
            transition: width 0.3s ease;
        }
        
        nav ul li a:hover::after {
            width: 100%;
        }
        
        /* Hero Section */
        .hero {
            height: 100vh;
            background: url('https://images.openai.com/static-rsc-1/Hnn3_5cfLgjYf6CVjNLT3hxgGKEoTtcOwLtZRecznWHlfFKbJZvf6z6JfxEGG2HQgDnV7inbehxq1Ef17g_d-jqxmMxg00rsE0hEYktvgb6q-w5bmeXFgDnsyglcs_WQLeYlRgOy3dIT7jGp4fRUog') no-repeat center center/cover;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            color: white;
            position: relative;
            padding-top: 80px;
        }
        
        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.5);
        }
        
        .hero-content {
            position: relative;
            z-index: 1;
            max-width: 800px;
            padding: 0 2rem;
            animation: fadeIn 2s ease-out;
        }
        
        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.5);
        }
        
        .hero p {
            font-size: 1.2rem;
            margin-bottom: 2rem;
            text-shadow: 1px 1px 2px rgba(0, 0, 0, 0.5);
        }
        
        .btn {
            display: inline-block;
            background: #FFD700;
            color: #8B4513;
            padding: 0.8rem 2rem;
            border-radius: 50px;
            text-decoration: none;
            font-weight: bold;
            transition: all 0.3s ease;
            border: none;
            cursor: pointer;
            font-size: 1rem;
            box-shadow: 0 4px 8px rgba(0, 0, 0, 0.2);
        }
        
        .btn:hover {
            background: #8B4513;
            color: #FFD700;
            transform: translateY(-3px);
            box-shadow: 0 6px 12px rgba(0, 0, 0, 0.3);
        }
        
        /* Secciones */
        section {
            padding: 5rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .section-title {
            text-align: center;
            font-size: 2.5rem;
            margin-bottom: 3rem;
            color: #8B4513;
            position: relative;
        }
        
        .section-title::after {
            content: '';
            position: absolute;
            width: 100px;
            height: 4px;
            background: #FFD700;
            bottom: -10px;
            left: 50%;
            transform: translateX(-50%);
            border-radius: 2px;
        }
        
        /* Sobre los tigres */
        .about-container {
            display: flex;
            flex-wrap: wrap;
            gap: 2rem;
            align-items: center;
            justify-content: center;
        }
        
        .about-text {
            flex: 1;
            min-width: 300px;
            animation: slideInFromLeft 1s ease-out;
        }
        
        .about-image {
            flex: 1;
            min-width: 300px;
            text-align: center;
        }
        
        .about-image img {
            max-width: 100%;
            border-radius: 10px;
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.2);
            transition: transform 0.5s ease;
        }
        
        .about-image img:hover {
            transform: scale(1.05);
        }
        
        /* Características */
        .features {
            background: #8B4513;
            color: white;
        }
        
        .features .section-title {
            color: #FFD700;
        }
        
        .features-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }
        
        .feature-card {
            background: rgba(255, 255, 255, 0.1);
            padding: 2rem;
            border-radius: 10px;
            text-align: center;
            transition: all 0.3s ease;
            backdrop-filter: blur(5px);
        }
        
        .feature-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0, 0, 0, 0.3);
        }
        
        .feature-icon {
            font-size: 3rem;
            margin-bottom: 1rem;
            color: #FFD700;
        }
        
        .feature-card h3 {
            margin-bottom: 1rem;
            font-size: 1.5rem;
        }
        
        /* Galería */
        .gallery {
            text-align: center;
        }
        
        .gallery-container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(250px, 1fr));
            gap: 1.5rem;
            margin-top: 2rem;
        }
        
        .gallery-item {
            position: relative;
            overflow: hidden;
            border-radius: 10px;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
            height: 250px;
            transition: all 0.5s ease;
        }
        
        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.5s ease;
        }
        
        .gallery-item:hover {
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
        }
        
        .gallery-item:hover img {
            transform: scale(1.1);
        }
        
        .gallery-caption {
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            background: rgba(139, 69, 19, 0.8);
            color: white;
            padding: 1rem;
            transform: translateY(100%);
            transition: transform 0.3s ease;
        }
        
        .gallery-item:hover .gallery-caption {
            transform: translateY(0);
        }
        
        /* Footer */
        footer {
            background: #333;
            color: white;
            text-align: center;
            padding: 2rem;
        }
        
        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
        }
        
        .social-links {
            margin: 1rem 0;
        }
        
        .social-links a {
            color: white;
            margin: 0 10px;
            font-size: 1.5rem;
            transition: color 0.3s ease;
        }
        
        .social-links a:hover {
            color: #FFD700;
        }
        
        /* Efectos especiales */
        .sabertooth-skull {
            position: fixed;
            bottom: 20px;
            right: 20px;
            width: 80px;
            cursor: pointer;
            transition: all 0.3s ease;
            animation: pulse 2s infinite;
            z-index: 100;
        }
        
        .sabertooth-skull:hover {
            transform: scale(1.2) rotate(15deg);
            animation: none;
        }
        
        /* Responsive */
        @media (max-width: 768px) {
            .nav-container {
                flex-direction: column;
                padding: 1rem;
            }
            
            nav ul {
                margin-top: 1rem;
            }
            
            nav ul li {
                margin-left: 1rem;
                margin-right: 1rem;
            }
            
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .section-title {
                font-size: 2rem;
            }
        }
    </style>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
</head>
<body>
    <header>
        <div class="nav-container">
            <div class="logo">
                <img src="https://img.icons8.com/color/96/000000/tiger.png" alt="Tigre Dientes de Sable">
                <span>Smilodon</span>
            </div>
            <nav>
                <ul>
                    <li><a href="#inicio">Inicio</a></li>
                    <li><a href="#sobre">Sobre ellos</a></li>
                    <li><a href="#caracteristicas">Características</a></li>
                    <li><a href="#galeria">Galería</a></li>
                    <li><a href="#contacto">Contacto</a></li>
                </ul>
            </nav>
        </div>
    </header>
    
    <section id="inicio" class="hero">
        <div class="hero-content">
            <h1>Los Majestuosos Tigres Dientes de Sable</h1>
            <p>Descubre el fascinante mundo del Smilodon, el felino prehistórico más icónico que jamás haya existido.</p>
            <a href="#sobre" class="btn">Explorar</a>
        </div>
    </section>
    
    <section id="sobre">
        <h2 class="section-title">Sobre los Tigres Dientes de Sable</h2>
        <div class="about-container">
            <div class="about-text">
                <p>El Smilodon, comúnmente conocido como tigre dientes de sable, fue un género de félidos de dientes de sable que vivió en América durante el Pleistoceno (hace entre 2,5 millones y 10.000 años).</p>
                <p>Contrario a lo que su nombre sugiere, no estaban estrechamente relacionados con los tigres modernos. Sus icónicos caninos superiores podían alcanzar los 28 cm de longitud y eran herramientas perfectas para infligir heridas fatales a sus presas.</p>
                <p>Eran animales robustos, con patas fuertes pero relativamente cortas, lo que sugiere que eran más adecuados para la emboscada que para la persecución de presas a larga distancia.</p>
            </div>
            <div class="about-image">
                <img src="https://images.openai.com/static-rsc-1/yTnB_tEsYY3jOOE5h7PHretF3SRnEHIbLLHVk_ECfa6fDusmk04KT53_FnohhEOZCA88Ors9vld8e7VxASMHmDO6JpPPaJVilmW0CEbJrc6-2pNRTmZ2ehK7vIjkMtkMmVk2-eJP5WO4pM34ZEAAQg" alt="Reconstrucción de tigre dientes de sable">
            </div>
        </div>
    </section>
    
    <section id="caracteristicas" class="features">
        <h2 class="section-title">Características Principales</h2>
        <div class="features-container">
            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-teeth-open"></i>
                </div>
                <h3>Dientes Impresionantes</h3>
                <p>Sus caninos superiores podían medir hasta 28 cm de largo, perfectamente adaptados para perforar la piel de grandes mamíferos.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-paw"></i>
                </div>
                <h3>Cuerpo Robusto</h3>
                <p>Eran más musculosos y pesados que los felinos modernos, con patas fuertes pero cortas, ideales para la caza por emboscada.</p>
            </div>
            <div class="feature-card">
                <div class="feature-icon">
                    <i class="fas fa-users"></i>
                </div>
                <h3>Comportamiento Social</h3>
                <p>Evidencia fósil sugiere que podrían haber cazado en manadas, similar a los leones modernos.</p>
            </div>
        </div>
    </section>
    
    <section id="galeria" class="gallery">
        <h2 class="section-title">Galería del Smilodon</h2>
        <div class="gallery-container">
            <div class="gallery-item">
                <img src="https://images.openai.com/static-rsc-1/Hnn3_5cfLgjYf6CVjNLT3hxgGKEoTtcOwLtZRecznWHlfFKbJZvf6z6JfxEGG2HQgDnV7inbehxq1Ef17g_d-jqxmMxg00rsE0hEYktvgb6q-w5bmeXFgDnsyglcs_WQLeYlRgOy3dIT7jGp4fRUog" alt="Tigre dientes de sable">
                <div class="gallery-caption">Reconstrucción artística</div>
            </div>
            <div class="gallery-item">
                <img src="https://images.openai.com/static-rsc-1/yTnB_tEsYY3jOOE5h7PHretF3SRnEHIbLLHVk_ECfa6fDusmk04KT53_FnohhEOZCA88Ors9vld8e7VxASMHmDO6JpPPaJVilmW0CEbJrc6-2pNRTmZ2ehK7vIjkMtkMmVk2-eJP5WO4pM34ZEAAQg" alt="Fósiles">
                <div class="gallery-caption">Fósiles de Smilodon</div>
            </div>
            <div class="gallery-item">
                <img src="https://images.openai.com/static-rsc-1/1ZIM3Sz9QKW1KCscZNXCQgw2I_etHDlPn4ym71fIXt6B6QwfR7ZuZ5-7kuB45KqvUyRKviZXypvHz8kUZsf-Qm1AgLTsdt6YwvTToaI2xGoziCtcOowYlaEeH_rtu7kPzwoE168pCYwO7-v1ed7Udw" alt="Comparación de tamaño">
                <div class="gallery-caption">Tigre dientes de sable en su hábitat</div>
            </div>
            <div class="gallery-item">
                <img src="https://images.openai.com/static-rsc-1/riaKx65ybMbKfiLs-ZHrtcyCC4RI71Hz9SONvBS50U2Wx7_L5ZS9UrdHGaE1l2cvzbswfmiCWEmNB1LZRQm9_9nrzMCxKl2L5w2deZV1IVfG2jyX0_M60WY9yMR9lbt1PyiUquFxGffEbFupR7DIaw" alt="Hábitat">
                <div class="gallery-caption">Reconstrucción de hábitat</div>
            </div>
        </div>
    </section>
    
    <footer id="contacto">
        <div class="footer-content">
            <h3>El Mundo del Smilodon</h3>
            <p>Explorando la fascinante historia de los tigres dientes de sable</p>
            <div class="social-links">
                <a href="#"><i class="fab fa-facebook"></i></a>
                <a href="#"><i class="fab fa-twitter"></i></a>
                <a href="#"><i class="fab fa-instagram"></i></a>
                <a href="#"><i class="fab fa-youtube"></i></a>
            </div>
            <p>&copy; 2023 Todos los derechos reservados</p>
        </div>
    </footer>
    
    <img src="https://img.icons8.com/plasticine/100/000000/animal-skull.png" alt="Crâneo de Smilodon" class="sabertooth-skull" title="¡Haz click para rugir!" onclick="document.querySelector('.logo img').style.animation = 'roar 0.5s'; setTimeout(() => { document.querySelector('.logo img').style.animation = 'roar 2s infinite'; }, 500);">
    
    <script>
        // Efecto de desplazamiento suave para los enlaces del menú
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
        
        // Efecto de aparición al hacer scroll
        const observerOptions = {
            threshold: 0.1
        };
        
        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.style.opacity = 1;
                    entry.target.style.transform = 'translateY(0)';
                }
            });
        }, observerOptions);
        
        document.querySelectorAll('.about-text, .about-image, .feature-card, .gallery-item').forEach(el => {
            el.style.opacity = 0;
            el.style.transform = 'translateY(20px)';
            el.style.transition = 'opacity 0.5s ease, transform 0.5s ease';
            observer.observe(el);
        });
    </script>
</body>
</html>
