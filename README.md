<!--
  README DE MI PERFIL DE GITHUB (repositorio raulo9/raulo9)
  Este archivo es lo que se ve en la portada de mi perfil de GitHub.
  Los comentarios como este no se ven en GitHub, solo en el código.
  Casi todo son imágenes SVG que hice yo (están en la carpeta "assets")
  para que mi perfil tenga el mismo aspecto de terminal que mi portfolio.
-->

<!-- Todo va dentro de este div con align="center" para que quede centrado en la página -->
<div align="center">

<!-- Cabecera: ventana de terminal con mi nombre (assets/cabecera.svg). El width="100%" es el ancho máximo y el alt es el texto que se lee si la imagen no carga -->
<img src="assets/cabecera.svg" alt="Raúl Oliva García" width="100%"/>

<!-- <br> es un salto de línea: deja un poco de espacio entre imágenes -->
<br>

<!-- Franja con los comandos que se van escribiendo solos (animación del archivo escribiendo.svg) -->
<img src="assets/escribiendo.svg" alt="Comandos animados" width="100%"/>

<!-- Dos saltos de línea para separar más la cabecera del resto -->
<br><br>

<!-- Ventana "whoami / sobre_mi.txt": quién soy y a qué me dedico -->
<img src="assets/sobre_mi.svg" alt="whoami" width="100%"/>

<br>

<!-- Ventana "ls -l ~/tecnologias": las tecnologías que manejo, con el color de cada lenguaje -->
<img src="assets/tecnologias.svg" alt="Tecnologías" width="100%"/>

<br>

<!-- Tarjetas de mis proyectos. Cada imagen va dentro de un enlace <a>, así que al pulsar la tarjeta se abre el proyecto.
     Tarjeta 1: Catálogo de Videojuegos (GitHub Pages). Tarjeta 2: galería de mi web adaptable de GTA V. Tarjeta 3: web animada de GTA VI (GitHub Pages).
     Cada tarjeta mide un tercio del ancho (33,3%) y las tres van pegadas en la misma línea, así suman el mismo ancho que las ventanas de arriba.
     La separación entre tarjetas la llevo dentro de los propios SVG (un margen transparente), porque GitHub no deja poner márgenes con CSS.
     IMPORTANTE: los tres enlaces van en la misma línea, sin comentarios ni espacios entre medias. Si pongo un comentario entre dos tarjetas, GitHub las separa en párrafos distintos y se apilan en vertical. -->
<a href="https://raulo9.github.io/Cat-logo-de-Videojuegos/"><img src="assets/videojuegos.svg" alt="web-videojuegos" width="33.3%"/></a><a href="https://raulo9.github.io/GTA-V-/galeria.html"><img src="assets/p_adaptable.svg" alt="web-adaptable" width="33.3%"/></a><a href="https://raulo9.github.io/GTA-VI/"><img src="assets/p_gtavi.svg" alt="web-animada-gta-vi" width="33.3%"/></a>

<br>

<!-- Segunda fila de tarjetas: el proyecto con JavaScript (God of War, en el centro), un "Coming soon" a la izquierda y el proyecto de UFC a la derecha.
     Misma regla que la fila de arriba: las tres en la misma línea, sin comentarios entre medias. -->
<img src="assets/p_proximamente_1.svg" alt="coming-soon" width="33.3%"/><a href="https://raulo9.github.io/GOW/"><img src="assets/p_gow.svg" alt="web-god-of-war" width="33.3%"/></a><a href="https://raulo9.github.io/UFC-Cartelera/"><img src="assets/p_ufc.svg" alt="web-ufc-cartelera" width="33.3%"/></a>

<br>

<!-- Botones de contacto. Cada uno es una imagen dentro de un enlace, y también van pegados en una sola línea para que ocupen el mismo ancho que lo demás.
     LinkedIn: abre mi perfil (la í de "garcía" va escrita como %C3%AD porque las direcciones web no admiten tildes directamente).
     Email: "mailto:" abre el programa de correo con mi dirección ya escrita. Portfolio: abre mi web personal en GitHub Pages. -->
<a href="https://www.linkedin.com/in/raul-oliva-garc%C3%ADa"><img src="assets/c_linkedin.svg" alt="LinkedIn" width="33.3%"/></a><a href="mailto:rauloliva2001@gmail.com"><img src="assets/c_email.svg" alt="Email" width="33.3%"/></a><a href="https://raulo9.github.io"><img src="assets/c_web.svg" alt="Portfolio" width="33.3%"/></a>

<br>

<!-- Pie de la página: la última línea de la terminal (assets/pie.svg) -->
<img src="assets/pie.svg" alt="Fin" width="100%"/>

<!-- Aquí cierro el div que lo mantiene todo centrado -->
</div>
