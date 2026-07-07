# verdevivo
Proyecto escolar 
<!DOCTYPE html>
<html lang="es-MX" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Verde Vivo - Pequeñas Acciones, Grandes Cambios</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- FontAwesome para los iconos -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        brand: {
                            light: '#e8f5e9',
                            DEFAULT: '#2e7d32', 
                            dark: '#1b5e20',
                            accent: '#4caf50',
                            vivid: '#00a86b'
                        }
                    }
                }
            }
        }
    </script>
    <style>
        .leaf-hero-animation {
            animation: float 6s ease-in-out infinite;
        }
        @keyframes float {
            0%, 100% { transform: translateY(0px) rotate(0deg); }
            50% { transform: translateY(-10px) rotate(3deg); }
        }
    </style>
</head>
<body class="bg-stone-50 text-stone-800 font-sans antialiased flex flex-col min-h-screen">

    <!-- MENÚ DE NAVEGACIÓN -->
    <header class="sticky top-0 z-50 bg-white/95 backdrop-blur-md shadow-sm border-b-4 border-brand">
        <div class="max-w-6xl mx-auto px-4 py-3 flex items-center justify-between">
            <a href="#inicio" class="flex items-center space-x-2 text-brand font-bold text-2xl tracking-wide">
                <i class="fa-solid fa-seedling text-brand-vivid text-3xl"></i>
                <span>Verde Vivo</span>
            </a>
            
            <nav class="hidden md:flex items-center space-x-1">
                <a href="#inicio" class="px-4 py-2 rounded-full text-stone-600 hover:text-brand hover:bg-brand-light font-medium transition">Inicio</a>
                <a href="#sobre-nosotros" class="px-4 py-2 rounded-full text-stone-600 hover:text-brand hover:bg-brand-light font-medium transition">Sobre nosotros</a>
                <a href="#proyecto" class="px-4 py-2 rounded-full text-stone-600 hover:text-brand hover:bg-brand-light font-medium transition">Proyecto</a>
                <a href="#contacto" class="px-4 py-2 rounded-full text-stone-600 hover:text-brand hover:bg-brand-light font-medium transition">Contacto</a>
            </nav>

            <button id="mobile-menu-btn" class="md:hidden p-2 text-brand focus:outline-none">
                <i class="fa-solid fa-bars text-2xl"></i>
            </button>
        </div>

        <div id="mobile-menu" class="hidden md:hidden bg-white border-t border-stone-100 py-3 px-4 space-y-2">
            <a href="#inicio" class="mobile-link block py-2 px-3 rounded-lg text-stone-600 hover:bg-brand-light hover:text-brand font-medium">Inicio</a>
            <a href="#sobre-nosotros" class="mobile-link block py-2 px-3 rounded-lg text-stone-600 hover:bg-brand-light hover:text-brand font-medium">Sobre nosotros</a>
            <a href="#proyecto" class="mobile-link block py-2 px-3 rounded-lg text-stone-600 hover:bg-brand-light hover:text-brand font-medium">Proyecto</a>
            <a href="#contacto" class="mobile-link block py-2 px-3 rounded-lg text-stone-600 hover:bg-brand-light hover:text-brand font-medium">Contacto</a>
        </div>
    </header>

    <main class="flex-grow">
        <!-- SECCIÓN 1: INICIO -->
        <section id="inicio" class="relative py-16 md:py-24 overflow-hidden">
            <div class="max-w-6xl mx-auto px-4 grid md:grid-cols-2 gap-12 items-center">
                
                <div class="space-y-6 text-center md:text-left">
                    <span class="inline-block bg-brand-light text-brand px-4 py-1.5 rounded-full text-xs font-bold uppercase tracking-wider">Iniciativa Social y Ambiental</span>
                    <h1 class="text-4xl md:text-5xl lg:text-6xl font-black text-brand-dark leading-tight uppercase">
                        Pequeñas acciones,<br class="hidden md:inline"><span class="text-brand-vivid">Grandes cambios</span>
                    </h1>
                    <p class="text-lg md:text-xl text-stone-600 font-light leading-relaxed">
                        Trabajamos por un mundo más justo y sustentabilidad por todas las personas en el planeta.
                    </p>
                    <div class="pt-4">
                        <a href="#proyecto" class="inline-flex items-center justify-center px-8 py-3.5 bg-brand hover:bg-brand-dark text-white font-bold rounded-xl shadow-lg hover:shadow-xl transition-all transform hover:-translate-y-0.5">
                            Conoce nuestros proyectos
                            <i class="fa-solid fa-arrow-right ml-2"></i>
                        </a>
                    </div>
                </div>

                <div class="flex justify-center items-center relative">
                    <div class="absolute w-72 h-72 md:w-96 md:h-96 bg-brand-light/50 rounded-full filter blur-3xl -z-10"></div>
                    <div class="relative w-72 h-72 md:w-96 md:h-96 flex items-center justify-center">
                        <div class="absolute inset-0 flex items-center justify-center text-brand/15 leaf-hero-animation">
                            <i class="fa-solid fa-earth-americas text-[200px] md:text-[280px]"></i>
                        </div>
                        <div class="absolute bottom-6 right-6 md:bottom-12 md:right-12 bg-white p-4 rounded-2xl shadow-xl border border-brand-light animate-bounce" style="animation-duration: 3s;">
                            <i class="fa-solid fa-seedling text-brand-vivid text-5xl md:text-6xl"></i>
                        </div>
                    </div>
                </div>

            </div>
        </section>

        <!-- SECCIÓN SOBRE NOSOTROS -->
        <section id="sobre-nosotros" class="py-16 bg-white border-t border-stone-100">
            <div class="max-w-4xl mx-auto px-4 text-center space-y-12">
                <div class="space-y-4">
                    <h2 class="text-3xl md:text-4xl font-extrabold text-brand-dark">¿Quiénes Somos?</h2>
                    <div class="w-16 h-1 bg-brand-vivid mx-auto rounded-full"></div>
                    <p class="text-xl text-stone-600 leading-relaxed max-w-2xl mx-auto pt-2">
                        Somos una organización social y ambiental que impulsa proyectos comunitarios y mejora la calidad de vida.
                    </p>
                </div>

                <div>
                    <h3 class="text-lg font-bold text-stone-400 uppercase tracking-widest mb-8">Nuestros Ejes</h3>
                    <div class="grid md:grid-cols-3 gap-8">
                        
                        <div class="bg-stone-50 p-8 rounded-2xl shadow-sm">
                            <div class="w-16 h-16 bg-emerald-100 text-brand-vivid rounded-full flex items-center justify-center mx-auto mb-4">
                                <i class="fa-solid fa-tree text-2xl"></i>
                            </div>
                            <h4 class="text-xl font-bold text-stone-800">Medio Ambiente</h4>
                            <p class="text-stone-500 text-sm mt-2">Cuidado y restauración de los ecosistemas locales.</p>
                        </div>

                        <div class="bg-stone-50 p-8 rounded-2xl shadow-sm">
                            <div class="w-16 h-16 bg-blue-100 text-blue-600 rounded-full flex items-center justify-center mx-auto mb-4">
                                <i class="fa-solid fa-users text-2xl"></i>
                            </div>
                            <h4 class="text-xl font-bold text-stone-800">Comunidad</h4>
                            <p class="text-stone-500 text-sm mt-2">Unión y participación activa de los vecinos.</p>
                        </div>

                        <div class="bg-stone-50 p-8 rounded-2xl shadow-sm">
                            <div class="w-16 h-16 bg-red-100 text-red-500 rounded-full flex items-center justify-center mx-auto mb-4">
                                <i class="fa-solid fa-heart text-2xl"></i>
                            </div>
                            <h4 class="text-xl font-bold text-stone-800">Bienestar</h4>
                            <p class="text-stone-500 text-sm mt-2">Salud, armonía y calidad de vida para todos.</p>
                        </div>

                    </div>
                </div>

                <!-- Suscríbete a nuestro boletín informativo -->
                <div class="bg-brand-dark text-white p-8 md:p-10 rounded-3xl shadow-xl max-w-3xl mx-auto space-y-6">
                    <div class="space-y-2">
                        <h3 class="text-2xl font-bold">Suscríbete a nuestro boletín informativo</h3>
                        <p class="text-brand-light text-sm font-light">Recibe noticias de nuestros proyectos y voluntariados.</p>
                    </div>
                    <form id="newsletter-form" class="flex flex-col sm:flex-row gap-3 max-w-md mx-auto">
                        <input type="email" placeholder="Escribe tu correo aquí" required class="flex-grow px-5 py-3 rounded-xl text-stone-800 focus:outline-none text-sm">
                        <button type="submit" class="bg-brand-vivid hover:bg-brand-accent px-6 py-3 rounded-xl font-bold text-sm transition">
                            Registrarse
                        </button>
                    </form>
                </div>

            </div>
        </section>

        <!-- SECCIÓN 2: NUESTROS PROYECTOS -->
        <section id="proyecto" class="py-16 bg-stone-50">
            <div class="max-w-5xl mx-auto px-4 space-y-12">
                
                <div class="text-center space-y-4">
                    <h2 class="text-3xl md:text-4xl font-extrabold text-brand-dark">Nuestro Proyecto</h2>
                    <div class="w-16 h-1 bg-brand-vivid mx-auto rounded-full"></div>
                    <p class="text-lg text-stone-600 max-w-xl mx-auto pt-2 flex items-center justify-center gap-2">
                        <i class="fa-solid fa-seedling text-brand-vivid"></i>
                        Conoce la iniciativa que tenemos desarrollando juntos.
                    </p>
                </div>

                <div class="space-y-6">

                    <div class="bg-white rounded-2xl overflow-hidden shadow-sm flex flex-col md:flex-row">
                        <div class="bg-emerald-50 md:w-64 p-8 flex flex-col items-center justify-center text-brand shrink-0">
                            <i class="fa-solid fa-mountain-sun text-6xl text-brand-vivid mb-3"></i>
                        </div>
                        <div class="p-8 space-y-3">
                            <h3 class="text-2xl font-bold text-brand-dark">Reforestación Futuro</h3>
                            <p class="text-stone-600 leading-relaxed">
                                Plantamos árboles nativos para reconocer los bosques y mejorar la calidad del aire de nuestro entorno.
                            </p>
                        </div>
                    </div>

                    <div class="bg-white rounded-2xl overflow-hidden shadow-sm flex flex-col md:flex-row">
                        <div class="bg-amber-50 md:w-64 p-8 flex flex-col items-center justify-center text-amber-600 shrink-0">
                            <i class="fa-solid fa-arrows-spin text-6xl mb-3"></i>
                        </div>
                        <div class="p-8 space-y-3">
                            <h3 class="text-2xl font-bold text-brand-dark">Cero Residuos</h3>
                            <p class="text-stone-600 leading-relaxed">
                                Promover la reducción, reutilización y reciclaje de residuos en comunidades y escuelas locales.
                            </p>
                        </div>
                    </div>

                    <div class="bg-white rounded-2xl overflow-hidden shadow-sm flex flex-col md:flex-row">
                        <div class="bg-rose-50 md:w-64 p-8 flex flex-col items-center justify-center text-rose-500 shrink-0">
                            <i class="fa-solid fa-hands-holding-child text-6xl mb-3"></i>
                        </div>
                        <div class="p-8 space-y-3">
                            <h3 class="text-2xl font-bold text-brand-dark">Comunidades Conscientes</h3>
                            <p class="text-stone-600 leading-relaxed">
                                Talleres y actividades de carácter educativo y bienestar social para todas las sociedades que deseen sumarse.
                            </p>
                        </div>
                    </div>

                </div>

            </div>
        </section>

        <!-- SECCIÓN 3: CONTACTO -->
        <section id="contacto" class="py-16 bg-white">
            <div class="max-w-5xl mx-auto px-4 space-y-12">
                
                <div class="text-center space-y-4">
                    <h2 class="text-3xl md:text-4xl font-extrabold text-brand-dark">Contacto</h2>
                    <div class="w-16 h-1 bg-brand-vivid mx-auto rounded-full"></div>
                    <p class="text-lg text-stone-600 max-w-xl mx-auto pt-2">
                        Nos encantaría saber de ti. Escríbenos si deseas colaborar o visitarnos.
                    </p>
                </div>

                <div class="grid md:grid-cols-12 gap-8 items-stretch">
                    
                    <div class="md:col-span-7 bg-stone-50 p-6 md:p-8 rounded-3xl border border-stone-100">
                        <h3 class="text-xl font-bold text-brand-dark mb-4 flex items-center gap-2">
                            <i class="fa-solid fa-paper-plane text-brand-vivid"></i>
                            Envio mensaje
                        </h3>
                        <form id="contact-form" class="space-y-4">
                            <input type="text" id="name" required placeholder="Nombre" class="w-full px-4 py-3 rounded-xl border bg-white text-stone-800">
                            <input type="email" id="email" required placeholder="Correo electrónico" class="w-full px-4 py-3 rounded-xl border bg-white text-stone-800">
                            <input type="text" id="subject" required placeholder="Asunto" class="w-full px-4 py-3 rounded-xl border bg-white text-stone-800">
                            <textarea id="message" required rows="4" placeholder="Mensaje" class="w-full px-4 py-3 rounded-xl border bg-white text-stone-800 resize-none"></textarea>
                            <button type="submit" class="w-full bg-brand hover:bg-brand-dark text-white font-bold py-3.5 rounded-xl transition">
                                Enviar Mensaje
                            </button>
                        </form>
                    </div>

                    <div class="md:col-span-5 bg-stone-50 p-6 md:p-8 rounded-3xl border border-stone-100 flex flex-col justify-between space-y-6">
                        <div class="space-y-5">
                            <h3 class="text-xl font-bold text-brand-dark">Información</h3>
                            
                            <div class="space-y-4 text-sm text-stone-600">
                                <p><i class="fa-solid fa-map-marker-alt text-brand-vivid mr-2"></i> Av. verde 123, ciudad verde</p>
                                <p><i class="fa-solid fa-envelope text-brand-vivid mr-2"></i> hola@verdevivo.com</p>
                                <p><i class="fa-solid fa-phone text-brand-vivid mr-2"></i> +00 123 456 789</p>
                                <p><i class="fa-solid fa-clock text-brand-vivid mr-2"></i> Lunes a viernes<br>4:00 am – 5:00 pm</p>
                            </div>
                        </div>

                        <div class="relative h-40 rounded-2xl bg-stone-200 flex items-center justify-center">
                            <div class="text-center">
                                <i class="fa-solid fa-location-dot text-red-500 text-3xl animate-bounce"></i>
                                <p class="text-xs font-bold text-stone-700 mt-1">Mapa de Ubicación</p>
                            </div>
                        </div>
                    </div>

                </div>

            </div>
        </section>
    </main>

    <footer class="bg-brand-dark text-white py-8 text-center space-y-4">
        <p class="text-sm">Conocenos en</p>
        <div class="flex justify-center gap-6">
            <a href="#" class="text-2xl hover:text-brand-vivid"><i class="fa-brands fa-instagram"></i></a>
            <a href="#" class="text-2xl hover:text-brand-vivid"><i class="fa-brands fa-facebook-f"></i></a>
        </div>
        <p class="text-xs opacity-50 pt-4">&copy; 2026 Verde Vivo. Hecho en México.</p>
    </footer>

    <script>
        // Manejo del menú en celular
        const menuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        menuBtn.addEventListener('click', () => mobileMenu.classList.toggle('hidden'));

        document.querySelectorAll('.mobile-link').forEach(link => {
            link.addEventListener('click', () => mobileMenu.classList.add('hidden'));
        });

        // Eventos de envío sin alertas molestas
        document.getElementById('newsletter-form').addEventListener('submit', (e) => {
            e.preventDefault();
            alert('¡Te has registrado con éxito!');
            e.target.reset();
        });

        document.getElementById('contact-form').addEventListener('submit', (e) => {
            e.preventDefault();
            alert('¡Tu mensaje ha sido enviado!');
            e.target.reset();
        });
    </script>
</body>
</html>
