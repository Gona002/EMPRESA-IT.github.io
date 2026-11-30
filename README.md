# EMPRESA-IT.github.io

<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Empresa IT | Soluciones Tecnológicas</title>

<style>
:root {
    --bg: #070b18;
    --panel: #151d38;
    --text: #f4f7ff;
    --muted: #b5bfd7;
    --blue: #6575ff;
    --cyan: #32e6d0;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

html {
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.6;
}

.container {
    width: min(1160px, 92%);
    margin: auto;
}

/* NAVEGACIÓN */

header {
    background: rgba(8, 17, 31, .95);
    border-bottom: 1px solid #263653;
    position: sticky;
    top: 0;
    z-index: 100;
}

nav {
    min-height: 75px;
    display: flex;
    align-items: center;
    justify-content: space-between;
}

.logo {
    font-size: 22px;
    font-weight: bold;
    color: var(--cyan);
}

.logo span {
    display: block;
    color: white;
    font-size: 10px;
    letter-spacing: 3px;
}

nav ul {
    display: flex;
    list-style: none;
    gap: 25px;
}

nav a {
    color: white;
    text-decoration: none;
}

nav a:hover {
    color: var(--cyan);
}

/* PORTADA */

.hero {
    padding: 120px 0;
    background:
    radial-gradient(circle at 80% 20%, #263c82 0%, transparent 35%),
    linear-gradient(135deg, #090e20, #101a35);
}

.hero h1 {
    font-size: clamp(40px, 6vw, 72px);
    line-height: 1.1;
    max-width: 800px;
    margin: 20px 0;
}

.hero h1 span {
    color: var(--cyan);
}

.hero p {
    max-width: 650px;
    color: var(--muted);
    font-size: 18px;
    margin-bottom: 30px;
}

.etiqueta {
    color: var(--cyan);
    text-transform: uppercase;
    letter-spacing: 3px;
    font-size: 13px;
    font-weight: bold;
}

.btn {
    display: inline-block;
    padding: 13px 22px;
    background: linear-gradient(110deg, var(--cyan), var(--blue));
    color: #07111e;
    text-decoration: none;
    border-radius: 9px;
    font-weight: bold;
    transition: .3s;
}

.btn:hover {
    transform: translateY(-4px);
    box-shadow: 0 8px 25px #6575ff55;
}

/* SERVICIOS */

section {
    padding: 85px 0;
}

.titulo {
    font-size: 40px;
    margin: 12px 0;
}

.descripcion {
    color: var(--muted);
    max-width: 700px;
    margin-bottom: 40px;
}

.servicios {
    background: #0d1427;
}

.grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 20px;
}

.card {
    background: linear-gradient(145deg, #1b274c, #0d162e);
    border: 1px solid #303e62;
    border-radius: 16px;
    padding: 27px;
    min-height: 225px;
    transition: .3s;
}

.card:hover {
    transform: translateY(-7px);
    border-color: var(--cyan);
    box-shadow: 0 15px 35px #0005;
}

.icono {
    font-size: 32px;
    margin-bottom: 15px;
    color: var(--cyan);
}

.card h3 {
    font-size: 19px;
    margin-bottom: 10px;
}

.card p {
    color: var(--muted);
    font-size: 14px;
}

/* NOSOTROS */

.nosotros {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 50px;
    align-items: center;
}

.panel {
    background: var(--panel);
    border: 1px solid #303e62;
    padding: 35px;
    border-radius: 18px;
}

.panel h3 {
    margin-bottom: 15px;
}

.panel p {
    color: var(--muted);
    margin-bottom: 20px;
}

.panel ul {
    list-style: none;
}

.panel li {
    margin-bottom: 12px;
    color: #dce6f5;
}

.panel li::before {
    content: "✓ ";
    color: var(--cyan);
    font-weight: bold;
}

/* METODOLOGÍA */

.metodologia {
    background: #0d1427;
}

.pasos {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
}

.paso {
    border-top: 2px solid var(--cyan);
    padding-top: 20px;
}

.paso h3 {
    margin: 10px 0;
}

.paso p {
    color: var(--muted);
}

/* CONTACTO */

.contacto {
    background:
    radial-gradient(circle at 80% 50%, #263c82, transparent 45%),
    #10152a;
}

.contacto h2 {
    font-size: 38px;
    margin: 15px 0;
}

.contacto p {
    color: var(--muted);
    margin-bottom: 25px;
}

/* PIE DE PÁGINA */

footer {
    padding: 30px 0;
    text-align: center;
    color: var(--muted);
    border-top: 1px solid #263653;
}

/* RESPONSIVE */

@media(max-width: 850px) {
    .grid {
        grid-template-columns: repeat(2, 1fr);
    }

    .nosotros {
        grid-template-columns: 1fr;
    }

    nav ul {
        gap: 12px;
        font-size: 13px;
    }
}

@media(max-width: 600px) {
    .grid,
    .pasos {
        grid-template-columns: 1fr;
    }

    nav {
        flex-direction: column;
        padding: 15px 0;
        gap: 12px;
    }

    nav ul {
        flex-wrap: wrap;
        justify-content: center;
    }

    .hero {
        padding: 75px 0;
    }

    .titulo {
        font-size: 32px;
    }
}
</style>
</head>

<body>

<!-- NAVEGACIÓN -->

<header>
<div class="container">
<nav>
    <div class="logo">
        EMPRESA IT
        <span>TECNOLOGÍA QUE CONECTA</span>
    </div>

    <ul>
        <li><a href="#inicio">Inicio</a></li>
        <li><a href="#servicios">Servicios</a></li>
        <li><a href="#nosotros">Nosotros</a></li>
        <li><a href="#contacto">Contacto</a></li>
    </ul>
</nav>
</div>
</header>

<!-- PORTADA -->

<main>

<section class="hero" id="inicio">
<div class="container">

    <div class="etiqueta">
        Servicios tecnológicos integrales
    </div>

    <h1>
        Hacemos que la tecnología
        <span>trabaje para vos.</span>
    </h1>

    <p>
        Somos una empresa de servicios IT que acompaña
        a negocios, profesionales y empresas.
        Resolvemos problemas, conectamos espacios
        y desarrollamos soluciones tecnológicas.
    </p>

    <a href="#servicios" class="btn">
        Conocer nuestros servicios →
    </a>

</div>
</section>

<!-- SERVICIOS -->

<section class="servicios" id="servicios">
<div class="container">

    <div class="etiqueta">Qué hacemos</div>

    <h2 class="titulo">
        Nuestros servicios
    </h2>

    <p class="descripcion">
        Ofrecemos soluciones informáticas integrales
        para cubrir las necesidades tecnológicas
        de empresas, comercios y particulares.
    </p>

    <div class="grid">

        <article class="card">
            <div class="icono">⌘</div>
            <h3>Mantenimiento de PC</h3>
            <p>
                Limpieza interna y externa de equipos,
                control de temperaturas y mantenimiento
                preventivo de componentes informáticos.
            </p>
        </article>

        <article class="card">
            <div class="icono">⚙</div>
            <h3>Reparación y diagnóstico</h3>
            <p>
                Detección y solución de fallas de hardware
                y software, reemplazo de componentes
                y recuperación de equipos.
            </p>
        </article>

        <article class="card">
            <div class="icono">▤</div>
            <h3>Instalación de sistemas</h3>
            <p>
                Instalación y configuración de Windows,
                Linux, programas, controladores
                y herramientas informáticas.
            </p>
        </article>

        <article class="card">
            <div class="icono">⌁</div>
            <h3>Redes y conectividad</h3>
            <p>
                Instalación y configuración de redes,
                routers, switches, Wi-Fi y puntos
                de acceso para empresas y hogares.
            </p>
        </article>

        <article class="card">
            <div class="icono">⎓</div>
            <h3>Cableado estructurado</h3>
            <p>
                Tendido y organización de cables de red,
                armado de racks, patch panels
                y puntos de conexión.
            </p>
        </article>

        <article class="card">
            <div class="icono">▣</div>
            <h3>Servidores e infraestructura</h3>
            <p>
                Implementación y administración de
                servidores, almacenamiento, virtualización
                y servicios de red.
            </p>
        </article>

        <article class="card">
            <div class="icono">⌨</div>
            <h3>Desarrollo de software</h3>
            <p>
                Diseño y programación de sistemas
                y aplicaciones a medida para automatizar
                tareas y procesos de trabajo.
            </p>
        </article>

        <article class="card">
            <div class="icono">◎</div>
            <h3>Diseño y desarrollo web</h3>
            <p>
                Creación de páginas web institucionales,
                sitios comerciales y aplicaciones
                adaptables a todos los dispositivos.
            </p>
        </article>

        <article class="card">
            <div class="icono">▧</div>
            <h3>Soporte técnico</h3>
            <p>
                Asistencia presencial y remota para
                solucionar inconvenientes informáticos
                y brindar soporte a usuarios.
            </p>
        </article>

        <article class="card">
            <div class="icono">⛨</div>
            <h3>Seguridad informática</h3>
            <p>
                Protección de equipos y redes,
                configuración de antivirus, permisos
                y medidas de seguridad digital.
            </p>
        </article>

        <article class="card">
            <div class="icono">☁</div>
            <h3>Copias de seguridad y nube</h3>
            <p>
                Configuración de respaldos,
                almacenamiento en la nube
                y recuperación de información.
            </p>
        </article>

        <article class="card">
            <div class="icono">◉</div>
            <h3>Instalación de cámaras</h3>
            <p>
                Instalación y configuración de cámaras
                de seguridad CCTV e IP, grabadores
                y visualización desde celulares
                y computadoras.
            </p>
        </article>

    </div>
</div>
</section>

<!-- NOSOTROS -->

<section id="nosotros">
<div class="container nosotros">

    <div>
        <div class="etiqueta">
            Quiénes somos
        </div>

        <h2 class="titulo">
            Un equipo chico,
            soluciones grandes.
        </h2>

        <p class="descripcion">
            Nos involucramos en cada trabajo,
            escuchamos las necesidades de nuestros
            clientes y buscamos soluciones claras,
            prácticas y adaptadas a cada proyecto.
        </p>

        <a href="#contacto" class="btn">
            Consultar por un servicio →
        </a>
    </div>

    <div class="panel">
        <h3>¿Por qué elegirnos?</h3>

        <p>
            Buscamos construir relaciones de confianza
            mediante un servicio profesional y cercano.
        </p>

        <ul>
            <li>Atención personalizada.</li>
            <li>Soluciones a medida.</li>
            <li>Asesoramiento tecnológico.</li>
            <li>Seguimiento de trabajos.</li>
            <li>Compromiso con cada proyecto.</li>
        </ul>
    </div>

</div>
</section>

<!-- METODOLOGÍA -->

<section class="metodologia">
<div class="container">

    <div class="etiqueta">
        Cómo trabajamos
    </div>

    <h2 class="titulo">
        Un proceso simple y claro.
    </h2>

    <p class="descripcion">
        Trabajamos en tres etapas para garantizar
        que cada proyecto tenga una solución adecuada.
    </p>

    <div class="pasos">

        <div class="paso">
            <strong>01 / ANÁLISIS</strong>
            <h3>Escuchamos tu necesidad</h3>
            <p>
                Analizamos el problema, los equipos
                y los objetivos del cliente.
            </p>
        </div>

        <div class="paso">
            <strong>02 / PLANIFICACIÓN</strong>
            <h3>Proponemos una solución</h3>
            <p>
                Definimos el trabajo, los recursos
                necesarios y los pasos a realizar.
            </p>
        </div>

        <div class="paso">
            <strong>03 / IMPLEMENTACIÓN</strong>
            <h3>Realizamos y verificamos</h3>
            <p>
                Ejecutamos el trabajo y comprobamos
                que todo funcione correctamente.
            </p>
        </div>

    </div>
</div>
</section>

<!-- CONTACTO -->

<section class="contacto" id="contacto">
<div class="container">

    <div class="etiqueta">Contacto</div>

    <h2>
        ¿Tenés un proyecto o necesitás soporte?
    </h2>

    <p>
        Contanos qué necesitás y trabajemos
        juntos para encontrar una solución.
    </p>

    <a href="mailto:contacto@tuempresa.com"
       class="btn">
        Enviar una consulta →
    </a>

</div>
</section>

</main>

<!-- PIE DE PÁGINA -->

<footer>
<div class="container">
    <p>
        © <span id="year"></span> Empresa IT.
        Todos los derechos reservados.
    </p>
    <p>Servicios tecnológicos integrales.</p>
</div>
</footer>

<script>
document.getElementById("year").textContent =
    new Date().getFullYear();
</script>

</body>
</html>
