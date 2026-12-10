<p align="center"><img src="docs/ruxer-512.png" width="140" alt="Logo de Ruxer TV"></p>

<h1 align="center">Ruxer TV</h1>

<p align="center">TV en vivo, películas, series y radio para Windows, en una sola app nativa y liviana</p>

<p align="center"><a href="README.md">English</a> · <b>Español</b></p>

<p align="center"><a href="https://github.com/DiegoFernandoLojanTenesaca/ruxer-tv-releases/releases/latest"><b>Descarga la última versión para Windows</b></a></p>

<table align="center">
  <tr>
    <td align="center"><b>13.000+</b><br><sub>canales en vivo</sub></td>
    <td align="center"><b>67.000+</b><br><sub>emisoras de radio</sub></td>
    <td align="center"><b>580+</b><br><sub>películas y series</sub></td>
    <td align="center"><b>~60 MB</b><br><sub>de memoria en reposo</sub></td>
  </tr>
</table>

## Lo que trae

- **Un Inicio que te sigue:** carrusel de destacadas y filas como Porque viste, Recién agregadas, Mejor valoradas, tres géneros al día y Películas cortas para esta noche
- **Explorar:** cada género y cada colección en una tarjeta, con filtros y cuatro órdenes
- **Fichas completas:** fondos en HD, logo del título, nota de IMDb, géneros, dirección y reparto
- **TV en vivo:** canales de todo el mundo sin repetidos, vista previa y pausa con retroceso de hasta 30 minutos
- **Radio:** emisoras por país con 13 géneros, alarma y temporizador para dormir
- **Tus propias fuentes:** listas M3U y cuentas Xtream
- **Reproductor:** dentro de la ventana con aceleración por hardware, opciones de audio y subtítulos, mini reproductor y ventana flotante
- **Perfiles:** cada uno con sus favoritos, listas, historial, tema e idioma; perfil Niños con PIN
- **A tu gusto:** ocho temas, seis diseños de Inicio y 145 fondos
- **Teclado, ratón o mando**, en español o inglés
- **Liviana:** escrita en Rust, sin navegador por dentro, unos 60 MB de memoria en reposo

<table>
  <tr>
    <td width="50%"><img src="docs/radio.jpg" alt="Radio en filas por país, con cada emisora como un disco"></td>
    <td width="50%"><img src="docs/ajustes.jpg" alt="Ajustes en Apariencia con los temas y los diseños de Inicio"></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/fondos.jpg" alt="Fondos con el que está en pantalla y las tarjetas de estilo"></td>
    <td width="50%"><img src="docs/rendimiento.jpg" alt="Rendimiento con 62 MB de memoria y menos de 1 % de procesador"></td>
  </tr>
</table>

## Instalar

1. Baja `ruxer-tv-<versión>-setup.exe` de la [última versión](https://github.com/DiegoFernandoLojanTenesaca/ruxer-tv-releases/releases/latest)
2. Ábrelo. Se instala para tu usuario en `%LOCALAPPDATA%\Programs\Ruxer TV`, sin pedir permisos de administrador, con su acceso en el menú Inicio
3. El instalador no está firmado, así que Windows SmartScreen avisa la primera vez: **Más información > Ejecutar de todas formas**

## Actualizaciones

- Unos segundos después de abrir, la app busca en este repositorio si hay una versión nueva y pregunta antes de instalarla, con sus novedades
- **Actualizar ahora** la baja, comprueba su SHA-256, la instala encima y vuelve a abrir la app
- Ajustes > Acerca de > Buscar actualizaciones lo revisa cuando quieras
- Los perfiles, favoritos y ajustes se conservan: viven en `%APPDATA%\Ruxer TV`, fuera de la carpeta del programa

## Requisitos

- Windows 11 x64
- Conexión a internet para cargar el catálogo (después la app abre con lo que guardó)

## Privacidad

Sin cuenta, sin telemetría, sin servidores locales ni puertos abiertos. La búsqueda de actualizaciones solo le pregunta a GitHub cuál es la última versión.

<p align="center"><a href="https://slint.dev"><img src="made-with-slint.svg" height="48" alt="Hecho con Slint"></a></p>
