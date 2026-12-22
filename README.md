<p align="center">
  <img src="assets/banner.svg" alt="SkullBoard · Destaca lo mejor de tu chat" width="100%">
</p>

<p align="center">
  <a href="https://discord.com/oauth2/authorize?client_id=1367463352774955059&permissions=277293943808&scope=bot+applications.commands"><b>Añadir a Discord</b></a>
  &nbsp;·&nbsp;
  <a href="https://skullboard.vercel.app/es">Web</a>
  &nbsp;·&nbsp;
  <a href="https://skullboard.vercel.app/dashboard?demo=1">Probar la demo</a>
  &nbsp;·&nbsp;
  <a href="docs/caso-tecnico.md">Caso técnico</a>
  &nbsp;·&nbsp;
  <a href="README.en.md">English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fskullboard.vercel.app%2Fapi%2Fstatus&query=%24.bot.guilds&label=servidores&color=f2b62a&labelColor=17181b&style=flat-square&cacheSeconds=3600" alt="Servidores donde SkullBoard está instalado ahora mismo (dato en vivo)">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fskullboard.vercel.app%2Fapi%2Fstatus&query=%24.bot.members&label=miembros&color=f2b62a&labelColor=17181b&style=flat-square&cacheSeconds=3600" alt="Suma de miembros de esos servidores (dato en vivo)">
  <img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fskullboard.vercel.app%2Fapi%2Fstats&query=%24.commands&label=comandos&color=f2b62a&labelColor=17181b&style=flat-square&cacheSeconds=3600" alt="Comandos disponibles (dato en vivo)">
  <img src="https://img.shields.io/github/v/release/ParedesYTecho/Skullboard?label=versi%C3%B3n&color=f2b62a&labelColor=17181b&style=flat-square" alt="Última versión publicada">
  <br>
  <sub>Datos en vivo del bot. Los miembros suman todos los servidores, incluidos bots y personas que están en varios.</sub>
</p>

SkullBoard es un bot de Discord para comunidades que ya usan la reacción 💀 como aplauso. Cuando un mensaje reúne suficientes calaveras, el bot lo copia en un canal aparte, donde se van juntando los mejores mensajes del servidor. También lleva la cuenta: quién acumula más calaveras, qué mensajes han sido los más votados del mes y del año, y cuál es el récord.

<img src="assets/screens/destacado-es.png" alt="Ejemplo: un mensaje de Maite en #memes con 6 calaveras y la copia que SkullBoard publica en #skullboard, con autor, texto, recuento y enlace al original" width="100%">

Cada calavera nueva actualiza esa misma copia, y el marcador pasa de 💀 a ☠️ al duplicar el mínimo. Si el autor edita o borra el mensaje, la copia cambia con él, salvo que el servidor prefiera conservarla tal cual.

El proyecto empezó en mayo de 2025. Este repositorio explica qué hace el bot y cómo está construido; el código fuente es privado.

## Empezar

1. [Añade el bot](https://discord.com/oauth2/authorize?client_id=1367463352774955059&permissions=277293943808&scope=bot+applications.commands) a tu servidor.
2. Escribe `/setup` y elige el canal de destacados y cuántas calaveras hacen falta.

El asistente funciona con menús y botones. Si prefieres los comandos, `/set_channel` y `/set_min` hacen lo mismo, y todo se puede cambiar después desde el [dashboard](https://skullboard.vercel.app/dashboard). Necesitas ser administrador del servidor.

> [!IMPORTANT]
> Un mensaje de un canal privado puede acabar en un tablero público si reúne suficientes calaveras. Para excluir ese canal, usa `/ignore` o añádelo a «Canales ignorados» en el panel. Las copias que ya existan se conservan.

## Qué incluye

<table>
  <tr>
    <td width="33%" valign="top"><img src="assets/icon-tablon.svg" width="44" alt=""><br><b>Destacados automáticos</b><br><sub>Copia los mensajes que llegan al mínimo, con hasta 10 imágenes. Puede fijar los más votados.</sub></td>
    <td width="33%" valign="top"><img src="assets/icon-ranking.svg" width="44" alt=""><br><b>Rankings</b><br><sub>Miembros y mensajes más votados de este mes, de este año o desde el principio.</sub></td>
    <td width="33%" valign="top"><img src="assets/icon-ajustes.svg" width="44" alt=""><br><b>Ajustes por servidor</b><br><sub>Canal, mínimo, prefijo, idioma, canales ignorados y qué pasa cuando se edita o se borra el original.</sub></td>
  </tr>
  <tr>
    <td width="33%" valign="top"><img src="assets/icon-avisos.svg" width="44" alt=""><br><b>Avisos y logros</b><br><sub>Mensaje privado cuando destacan algo tuyo; se desactiva con <code>/notify</code>. Cada servidor puede definir logros con roles y un top mensual.</sub></td>
    <td width="33%" valign="top"><img src="assets/icon-dashboard.svg" width="44" alt=""><br><b>Dashboard web</b><br><sub>Rankings, estadísticas y logros con tu cuenta de Discord. Los administradores cambian ahí los ajustes.</sub></td>
    <td width="33%" valign="top"><img src="assets/icon-comandos.svg" width="44" alt=""><br><b>26 comandos de barra</b><br><sub>Todos funcionan también con prefijo, como <code>sk!top</code>. Están en la <a href="https://skullboard.vercel.app/es/comandos">guía de comandos</a>.</sub></td>
  </tr>
</table>

La web y el bot están en español e inglés. El bot usa el idioma que elija cada servidor.

## Dashboard

La [demo](https://skullboard.vercel.app/dashboard?demo=1) se abre sin iniciar sesión y usa datos ficticios, los mismos que estas capturas.

<img src="assets/screens/panel-ranking-es.png" alt="Ranking de un servidor de demostración: destacado de un día como hoy, podio de diciembre y los tres miembros con más calaveras" width="100%">

<img src="assets/screens/panel-estadisticas-es.png" alt="Estadísticas del mismo servidor: calaveras y destacados del último mes, comparación con el anterior y gráfica de doce meses" width="100%">

## Preguntas frecuentes

<details>
<summary>¿Qué permisos pide el bot?</summary>

Ver canales, enviar mensajes (también en hilos), insertar enlaces, adjuntar archivos, leer el historial, usar comandos de aplicación y gestionar roles. Este último sirve para dar los roles de los logros; si no vas a usarlos, puedes quitárselo. No pide permisos de administrador.

Para fijar mensajes necesita además «Gestionar mensajes» en el canal de destacados. La invitación no lo incluye: dáselo solo si activas el fijado automático.
</details>

<details>
<summary>¿Guarda mis mensajes?</summary>

La base de datos guarda identificadores de servidor, canal, mensaje y autor, el recuento de calaveras y los ajustes. El texto y las imágenes de los destacados siguen en Discord. El panel puede pedírselos a Discord para enseñar una vista previa, solo si puedes leer el historial del canal de origen o del de destacados, y la conserva en memoria diez minutos como máximo. Los detalles están en la [política de privacidad](https://skullboard.vercel.app/es/privacy).
</details>

<details>
<summary>¿Cuánto cuesta?</summary>

Es gratis. Si quieres echar una mano, usa `/vote` en Discord o [vota en Top.gg](https://top.gg/bot/1367463352774955059/vote).
</details>

<details>
<summary>¿Dónde pido ayuda o aviso de un fallo?</summary>

En el formulario de contacto de la [web](https://skullboard.vercel.app/es#contacto). Si el bot no responde, mira antes la [página de estado](https://skullboard.vercel.app/es/estado).
</details>

## Cómo está hecho

<img src="assets/arquitectura.svg" alt="Arquitectura: Discord, un proceso Python en Render con el bot y la API Flask, Supabase y la web en Vercel" width="100%">

El bot y la API comparten un proceso de Python en Render, los datos están en PostgreSQL (Supabase) y la web se sirve desde Vercel. Lo que más trabajo ha dado:

- Ráfagas de reacciones. Si veinte personas reaccionan al mismo mensaje en dos segundos, el bot hace una sola comprobación. Cada mensaje tiene un temporizador que se reinicia con cada reacción y un lock que impide que dos comprobaciones se pisen.
- Límites de Discord. `/resync` revisa un tablero entero. Todos los que estén en marcha comparten un límite de 8 peticiones por segundo para no agotar el cupo del bot.
- Inicio de sesión. Los tokens de Discord se cifran en el servidor y nunca llegan al navegador, que solo recibe una cookie de sesión opaca.
- Pruebas. Un entorno local ejecuta el backend real con Discord y la base de datos simulados, y un navegador recorre el inicio de sesión, los ajustes y el cierre.

El [caso técnico](docs/caso-tecnico.md) cuenta cuatro de esos problemas y cómo se resolvieron.

## Recorrido

<img src="assets/historia.svg" alt="Línea de tiempo con los hitos del proyecto entre mayo de 2025 y diciembre de 2026" width="100%">

Lo último ha sido la `v1.14` (20 de diciembre de 2026), con una guía de comandos con buscador, el progreso de `/resync` a la vista y una importación que se detiene si no puede leer todo el historial. Todas las versiones están en el [historial de cambios](CHANGELOG.md).

## Enlaces

[Web](https://skullboard.vercel.app/es) · [Dashboard](https://skullboard.vercel.app/dashboard) · [Comandos](https://skullboard.vercel.app/es/comandos) · [Estado](https://skullboard.vercel.app/es/estado) · [Términos](https://skullboard.vercel.app/es/terms) · [Privacidad](https://skullboard.vercel.app/es/privacy) · [Contacto](https://skullboard.vercel.app/es#contacto)

<p align="center">
  <sub>Proyecto de GlobalFerociouS · © 2025-2026 SkullBoard. Todos los derechos reservados. No está afiliado a Discord Inc.</sub>
</p>
