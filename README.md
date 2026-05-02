<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Edwin - Desarrollador de Software | Universidad del Valle | Santander de Quilichao</title>
    <meta name="description" content="Estudiante de Tecnología en Desarrollo de Software en Universidad del Valle. Apasionado por crear soluciones tecnológicas innovadoras. Buscando oportunidades laborales como desarrollador junior.">
    <meta name="keywords" content="desarrollador de software, programador, JavaScript, React, Node.js, Universidad del Valle, Santander de Quilichao, Cauca, Colombia, junior developer">
    <meta name="author" content="Edwin">
    <meta property="og:title" content="Edwin - Desarrollador de Software">
    <meta property="og:description" content="Estudiante de Desarrollo de Software buscando oportunidades laborales">
    <meta property="og:type" content="website">
    <meta property="og:image" content="https://via.placeholder.com/1200x630.png?text=Edwin+Developer+Profile">
    <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        body {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
        }
        .profile-card {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.1);
        }
        .skill-tag {
            background: linear-gradient(45deg, #667eea, #764ba2);
            color: white;
            transition: transform 0.2s;
        }
        .skill-tag:hover {
            transform: translateY(-2px);
        }
        .social-icon {
            transition: all 0.3s ease;
        }
        .social-icon:hover {
            transform: translateY(-3px);
            color: #667eea;
        }
        .typing-effect {
            border-right: 3px solid #667eea;
            animation: blink 1s infinite;
        }
        @keyframes blink {
            0%, 50% { border-color: #667eea; }
            51%, 100% { border-color: transparent; }
        }
        .availability-badge {
            background: linear-gradient(45deg, #10b981, #059669);
            animation: pulse 2s infinite;
        }
        @keyframes pulse {
            0%, 100% { opacity: 1; }
            50% { opacity: 0.8; }
        }
        .timeline-item {
            position: relative;
            padding-left: 40px;
        }
        .timeline-item::before {
            content: '';
            position: absolute;
            left: 0;
            top: 8px;
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: #667eea;
        }
        .timeline-item::after {
            content: '';
            position: absolute;
            left: 5px;
            top: 20px;
            width: 2px;
            height: calc(100% + 10px);
            background: #e5e7eb;
        }
        .timeline-item:last-child::after {
            display: none;
        }
    </style>
</head>
<body class="font-sans antialiased">
    <div class="container mx-auto px-4 py-8">
        <div class="max-w-4xl mx-auto">
            <!-- Profile Card -->
            <div class="profile-card rounded-2xl p-8 mb-8">
                <div class="flex flex-col md:flex-row items-center md:items-start gap-8">
                    <!-- Avatar Section -->
                    <div class="flex-shrink-0">
                        <div class="w-48 h-48 rounded-full bg-gradient-to-r from-purple-400 to-pink-400 p-1">
                            <div class="w-full h-full rounded-full bg-white flex items-center justify-center">
                                <i class="fas fa-user text-6xl text-purple-600"></i>
                            </div>
                        </div>
                    </div>
                    
                    <!-- Info Section -->
                    <div class="flex-1 text-center md:text-left">
                        <h1 class="text-4xl font-bold text-gray-800 mb-2">Edwin</h1>
                        <div class="typing-effect inline-block text-xl text-purple-600 mb-4">
                            Desarrollador de Software
                        </div>
                        
                        <div class="space-y-3 text-gray-600">
                            <div class="flex items-center justify-center md:justify-start gap-2">
                                <i class="fas fa-graduation-cap text-purple-500"></i>
                                <span><strong>Universidad del Valle</strong> - Tecnología en Desarrollo de Software</span>
                            </div>
                            <div class="flex items-center justify-center md:justify-start gap-2">
                                <i class="fas fa-map-marker-alt text-purple-500"></i>
                                <span>Santander de Quilichao, Cauca, Colombia</span>
                            </div>
                            <div class="flex items-center justify-center md:justify-start gap-2">
                                <i class="fas fa-birthday-cake text-purple-500"></i>
                                <span>19 años</span>
                            </div>
                            <div class="flex items-center justify-center md:justify-start gap-2">
                                <i class="fas fa-clock text-purple-500"></i>
                                <span>A punto de graduarme 🎓</span>
                            </div>
                            <div class="flex items-center justify-center md:justify-start gap-2 mt-2">
                                <span class="availability-badge text-white px-3 py-1 rounded-full text-sm font-medium">
                                    <i class="fas fa-briefcase mr-1"></i>Disponible para trabajar
                                </span>
                            </div>
                        </div>
                        
                        <!-- Social Links -->
                        <div class="flex gap-4 justify-center md:justify-start mt-6">
                            <a href="https://github.com/edwin" class="social-icon text-2xl text-gray-600 hover:text-purple-600">
                                <i class="fab fa-github"></i>
                            </a>
                            <a href="https://linkedin.com/in/edwin" class="social-icon text-2xl text-gray-600 hover:text-blue-600">
                                <i class="fab fa-linkedin"></i>
                            </a>
                            <a href="mailto:edwin@example.com" class="social-icon text-2xl text-gray-600 hover:text-red-600">
                                <i class="fas fa-envelope"></i>
                            </a>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- About Section -->
            <div class="profile-card rounded-2xl p-8 mb-8">
                <h2 class="text-2xl font-bold text-gray-800 mb-4">
                    <i class="fas fa-user-circle text-purple-500 mr-2"></i>Sobre Mí
                </h2>
                <p class="text-gray-600 leading-relaxed">
                    Soy un joven desarrollador de software apasionado por la tecnología y la innovación. 
                    Actualmente estoy finalizando mis estudios en Tecnología en Desarrollo de Software en la 
                    Universidad del Valle, donde he adquirido sólidos conocimientos en programación, diseño de 
                    sistemas y desarrollo de aplicaciones web. Mi objetivo es aplicar mis habilidades para crear 
                    soluciones tecnológicas que impacten positivamente la sociedad.
                </p>
            </div>
            
            <!-- Skills Section -->
            <div class="profile-card rounded-2xl p-8 mb-8">
                <h2 class="text-2xl font-bold text-gray-800 mb-4">
                    <i class="fas fa-code text-purple-500 mr-2"></i>Habilidades
                </h2>
                <div class="flex flex-wrap gap-3">
                    <span class="skill-tag px-4 py-2 rounded-full text-sm font-medium">JavaScript</span>
                    <span class="skill-tag px-4 py-2 rounded-full text-sm font-medium">HTML5</span>
                    <span class="skill-tag px-4 py-2 rounded-full text-sm font-medium">CSS3</span>
                    <span class="skill-tag px-4 py-2 rounded-full text-sm font-medium">React</span>
                    <span class="skill-tag px-4 py-2 rounded-full text-sm font-medium">Node.js</span>
                    <span class="skill-tag px-4 py-2 rounded-full text-sm font-medium">Python</span>
                    <span class="skill-tag px-4 py-2 rounded-full text-sm font-medium">Git</span>
                    <span class="skill-tag px-4 py-2 rounded-full text-sm font-medium">MySQL</span>
                    <span class="skill-tag px-4 py-2 rounded-full text-sm font-medium">MongoDB</span>
                    <span class="skill-tag px-4 py-2 rounded-full text-sm font-medium">Tailwind CSS</span>
                </div>
            </div>
            
            <!-- Projects Section -->
            <div class="profile-card rounded-2xl p-8 mb-8">
                <h2 class="text-2xl font-bold text-gray-800 mb-4">
                    <i class="fas fa-project-diagram text-purple-500 mr-2"></i>Proyectos Académicos
                </h2>
                <div class="grid md:grid-cols-2 gap-6">
                    <div class="border-l-4 border-purple-500 pl-4">
                        <h3 class="font-semibold text-gray-800 mb-2">Sistema de Gestión Académica</h3>
                        <p class="text-gray-600 text-sm mb-2">
                            Aplicación web para la gestión de estudiantes y cursos con Node.js y MongoDB. Proyecto final de curso.
                        </p>
                        <div class="flex gap-2">
                            <span class="text-xs bg-purple-100 text-purple-600 px-2 py-1 rounded">Node.js</span>
                            <span class="text-xs bg-blue-100 text-blue-600 px-2 py-1 rounded">MongoDB</span>
                            <span class="text-xs bg-green-100 text-green-600 px-2 py-1 rounded">Express</span>
                        </div>
                    </div>
                    
                    <div class="border-l-4 border-purple-500 pl-4">
                        <h3 class="font-semibold text-gray-800 mb-2">E-commerce Platform</h3>
                        <p class="text-gray-600 text-sm mb-2">
                            Tienda online con carrito de compras y pasarela de pago integrada. Proyecto integrador de semestre.
                        </p>
                        <div class="flex gap-2">
                            <span class="text-xs bg-purple-100 text-purple-600 px-2 py-1 rounded">React</span>
                            <span class="text-xs bg-blue-100 text-blue-600 px-2 py-1 rounded">Stripe API</span>
                            <span class="text-xs bg-green-100 text-green-600 px-2 py-1 rounded">Firebase</span>
                        </div>
                    </div>
                    
                    <div class="border-l-4 border-purple-500 pl-4">
                        <h3 class="font-semibold text-gray-800 mb-2">App de Tareas Móvil</h3>
                        <p class="text-gray-600 text-sm mb-2">
                            Aplicación móvil para gestión de tareas con notificaciones push y sincronización en la nube.
                        </p>
                        <div class="flex gap-2">
                            <span class="text-xs bg-purple-100 text-purple-600 px-2 py-1 rounded">React Native</span>
                            <span class="text-xs bg-blue-100 text-blue-600 px-2 py-1 rounded">Firebase</span>
                            <span class="text-xs bg-green-100 text-green-600 px-2 py-1 rounded">Redux</span>
                        </div>
                    </div>
                    
                    <div class="border-l-4 border-purple-500 pl-4">
                        <h3 class="font-semibold text-gray-800 mb-2">API RESTful</h3>
                        <p class="text-gray-600 text-sm mb-2">
                            Desarrollo de API RESTful para gestión de usuarios con autenticación JWT y validaciones.
                        </p>
                        <div class="flex gap-2">
                            <span class="text-xs bg-purple-100 text-purple-600 px-2 py-1 rounded">Python</span>
                            <span class="text-xs bg-blue-100 text-blue-600 px-2 py-1 rounded">Django</span>
                            <span class="text-xs bg-green-100 text-green-600 px-2 py-1 rounded">PostgreSQL</span>
                        </div>
                    </div>
                </div>
            </div>
            
            <!-- Education Timeline -->
            <div class="profile-card rounded-2xl p-8 mb-8">
                <h2 class="text-2xl font-bold text-gray-800 mb-4">
                    <i class="fas fa-graduation-cap text-purple-500 mr-2"></i>Formación Académica
                </h2>
                <div class="space-y-6">
                    <div class="timeline-item">
                        <h3 class="font-semibold text-gray-800">Tecnología en Desarrollo de Software</h3>
                        <p class="text-purple-600 font-medium">Universidad del Valle</p>
                        <p class="text-gray-600 text-sm">2021 - 2025 (Por finalizar)</p>
                        <ul class="text-gray-600 text-sm mt-2 space-y-1">
                            <li>• Desarrollo de aplicaciones web y móviles</li>
                            <li>• Bases de datos y sistemas de información</li>
                            <li>• Algoritmos y estructuras de datos</li>
                        </ul>
                    </div>
                </div>
            </div>
            
            <!-- Certifications Section -->
            <div class="profile-card rounded-2xl p-8 mb-8">
                <h2 class="text-2xl font-bold text-gray-800 mb-4">
                    <i class="fas fa-certificate text-purple-500 mr-2"></i>Certificaciones y Cursos
                </h2>
                <div class="grid md:grid-cols-2 gap-4">
                    <div class="border border-purple-200 rounded-lg p-4">
                        <h3 class="font-semibold text-gray-800 mb-1">JavaScript Moderno</h3>
                        <p class="text-purple-600 text-sm mb-2">Platzi</p>
                        <p class="text-gray-600 text-xs">ES6+, Async/Await, Promises</p>
                    </div>
                    <div class="border border-purple-200 rounded-lg p-4">
                        <h3 class="font-semibold text-gray-800 mb-1">React.js</h3>
                        <p class="text-purple-600 text-sm mb-2">Udemy</p>
                        <p class="text-gray-600 text-xs">Hooks, Context API, Redux</p>
                    </div>
                    <div class="border border-purple-200 rounded-lg p-4">
                        <h3 class="font-semibold text-gray-800 mb-1">Git y GitHub</h3>
                        <p class="text-purple-600 text-sm mb-2">Coursera</p>
                        <p class="text-gray-600 text-xs">Control de versiones, Colaboración</p>
                    </div>
                    <div class="border border-purple-200 rounded-lg p-4">
                        <h3 class="font-semibold text-gray-800 mb-1">Bases de Datos SQL</h3>
                        <p class="text-purple-600 text-sm mb-2">LinkedIn Learning</p>
                        <p class="text-gray-600 text-xs">MySQL, PostgreSQL, Diseño</p>
                    </div>
                </div>
            </div>
            
            <!-- Soft Skills Section -->
            <div class="profile-card rounded-2xl p-8 mb-8">
                <h2 class="text-2xl font-bold text-gray-800 mb-4">
                    <i class="fas fa-users text-purple-500 mr-2"></i>Competencias Blandas
                </h2>
                <div class="grid md:grid-cols-3 gap-4">
                    <div class="text-center p-4 bg-purple-50 rounded-lg">
                        <i class="fas fa-lightbulb text-3xl text-purple-500 mb-2"></i>
                        <h3 class="font-semibold text-gray-800">Creatividad</h3>
                        <p class="text-gray-600 text-sm mt-1">Soluciones innovadoras</p>
                    </div>
                    <div class="text-center p-4 bg-purple-50 rounded-lg">
                        <i class="fas fa-comments text-3xl text-purple-500 mb-2"></i>
                        <h3 class="font-semibold text-gray-800">Comunicación</h3>
                        <p class="text-gray-600 text-sm mt-1">Trabajo en equipo</p>
                    </div>
                    <div class="text-center p-4 bg-purple-50 rounded-lg">
                        <i class="fas fa-book text-3xl text-purple-500 mb-2"></i>
                        <h3 class="font-semibold text-gray-800">Aprendizaje</h3>
                        <p class="text-gray-600 text-sm mt-1">Autodidacta</p>
                    </div>
                    <div class="text-center p-4 bg-purple-50 rounded-lg">
                        <i class="fas fa-clock text-3xl text-purple-500 mb-2"></i>
                        <h3 class="font-semibold text-gray-800">Puntualidad</h3>
                        <p class="text-gray-600 text-sm mt-1">Cumplimiento de plazos</p>
                    </div>
                    <div class="text-center p-4 bg-purple-50 rounded-lg">
                        <i class="fas fa-puzzle-piece text-3xl text-purple-500 mb-2"></i>
                        <h3 class="font-semibold text-gray-800">Resolución</h3>
                        <p class="text-gray-600 text-sm mt-1">Análisis de problemas</p>
                    </div>
                    <div class="text-center p-4 bg-purple-50 rounded-lg">
                        <i class="fas fa-heart text-3xl text-purple-500 mb-2"></i>
                        <h3 class="font-semibold text-gray-800">Pasión</h3>
                        <p class="text-gray-600 text-sm mt-1">Compromiso con el trabajo</p>
                    </div>
                </div>
            </div>
            
            <!-- Availability Section -->
            <div class="profile-card rounded-2xl p-8 mb-8">
                <h2 class="text-2xl font-bold text-gray-800 mb-4">
                    <i class="fas fa-briefcase text-purple-500 mr-2"></i>Disponibilidad Laboral
                </h2>
                <div class="grid md:grid-cols-2 gap-6">
                    <div>
                        <h3 class="font-semibold text-gray-800 mb-3">Tipo de Contrato</h3>
                        <div class="space-y-2">
                            <label class="flex items-center gap-2">
                                <input type="checkbox" checked class="text-purple-600">
                                <span class="text-gray-700">Tiempo Completo</span>
                            </label>
                            <label class="flex items-center gap-2">
                                <input type="checkbox" checked class="text-purple-600">
                                <span class="text-gray-700">Medio Tiempo</span>
                            </label>
                            <label class="flex items-center gap-2">
                                <input type="checkbox" checked class="text-purple-600">
                                <span class="text-gray-700">Prácticas Profesionales</span>
                            </label>
                            <label class="flex items-center gap-2">
                                <input type="checkbox" class="text-purple-600">
                                <span class="text-gray-700">Remoto</span>
                            </label>
                        </div>
                    </div>
                    <div>
                        <h3 class="font-semibold text-gray-800 mb-3">Modalidad de Trabajo</h3>
                        <div class="space-y-2">
                            <label class="flex items-center gap-2">
                                <input type="checkbox" checked class="text-purple-600">
                                <span class="text-gray-700">Presencial</span>
                            </label>
                            <label class="flex items-center gap-2">
                                <input type="checkbox" checked class="text-purple-600">
                                <span class="text-gray-700">Híbrido</span>
                            </label>
                            <label class="flex items-center gap-2">
                                <input type="checkbox" checked class="text-purple-600">
                                <span class="text-gray-700">Remoto</span>
                            </label>
                        </div>
                    </div>
                </div>
                <div class="mt-6 p-4 bg-green-50 border border-green-200 rounded-lg">
                    <p class="text-green-800 font-medium">
                        <i class="fas fa-check-circle mr-2"></i>
                        Disponible para iniciar inmediatamente después de la graduación
                    </p>
                </div>
            </div>
            
            <!-- Contact Section -->
            <div class="profile-card rounded-2xl p-8">
                <h2 class="text-2xl font-bold text-gray-800 mb-4">
                    <i class="fas fa-envelope text-purple-500 mr-2"></i>Contacto y CV
                </h2>
                <div class="text-center">
                    <p class="text-gray-600 mb-6">
                        ¡Estoy buscando mi primera oportunidad laboral! Como recién graduado, tengo mucha energía y ganas de aprender y crecer profesionalmente.
                    </p>
                    
                    <div class="flex flex-col sm:flex-row gap-4 justify-center mb-6">
                        <button class="bg-gradient-to-r from-purple-500 to-pink-500 text-white px-6 py-3 rounded-full font-medium hover:shadow-lg transition-all duration-300 transform hover:scale-105">
                            <i class="fas fa-paper-plane mr-2"></i>Enviar Mensaje
                        </button>
                        <button class="bg-gradient-to-r from-blue-500 to-cyan-500 text-white px-6 py-3 rounded-full font-medium hover:shadow-lg transition-all duration-300 transform hover:scale-105">
                            <i class="fas fa-download mr-2"></i>Descargar CV
                        </button>
                    </div>
                    
                    <div class="text-sm text-gray-500">
                        <p class="mb-2">
                            <i class="fas fa-envelope mr-2"></i>edwin@example.com
                        </p>
                        <p class="mb-2">
                            <i class="fas fa-phone mr-2"></i>+57 3XX XXX XXXX
                        </p>
                        <p>
                            <i class="fas fa-map-marker-alt mr-2"></i>Santander de Quilichao, Cauca, Colombia
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </div>
    
    <script>
        // Efecto de escritura
        const typingText = document.querySelector('.typing-effect');
        const text = typingText.textContent;
        typingText.textContent = '';
        let index = 0;
        
        function typeWriter() {
            if (index < text.length) {
                typingText.textContent += text.charAt(index);
                index++;
                setTimeout(typeWriter, 100);
            }
        }
        
        // Iniciar efecto cuando la página cargue
        window.addEventListener('load', typeWriter);
        
        // Animación de scroll suave
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                document.querySelector(this.getAttribute('href')).scrollIntoView({
                    behavior: 'smooth'
                });
            });
        });
    </script>
</body>
</html>
# EdwinCastro-
