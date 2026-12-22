# Historial de cambios

Resumen de las versiones de SkullBoard. El historial completo, con más detalle, está en la [web](https://skullboard.vercel.app/es/cambios).

## v1.14 · 20 de diciembre de 2026

La guía de comandos tiene una página propia. El panel distingue una revisión parcial de una terminada y permite consultar de nuevo el resultado sin repetir la operación. La importación se detiene si no puede leer todo el historial. El inicio de sesión del panel queda ligado al navegador que lo empezó.

## 9 de diciembre de 2026: privacidad del panel

El acceso persistente es opcional. Para mostrar texto e imagen en el destacado aleatorio, el panel comprueba que puedes leer el historial del canal de origen o del tablón. La política de privacidad explica qué borra `/reset`, qué se envía con un reporte con captura y cuánto duran las copias de seguridad.

## v1.13 · 2 de diciembre de 2026

`/vote` abre la página de votación de SkullBoard en Top.gg y todos los comandos de barra tienen versión con prefijo, como `sk!setup` o `sk!vote`. El perfil de un miembro se abre desde el menú de Discord (clic derecho › Aplicaciones). Los destacados indican a quién responde el mensaje y muestran hasta 10 imágenes; las marcadas como spoiler no se publican. En el panel, la pestaña Ranking muestra un destacado de esta misma fecha en meses anteriores y el podio de calaveras del mes; Estadísticas compara la última semana y el último mes con el periodo anterior; `Ctrl`+`K` salta a cualquier servidor, pestaña o ajuste. Cada miembro elige si recibe un aviso por cada destacado suyo, solo cuando bate el récord del servidor o ninguno. Las respuestas del bot (`/top`, `/stats`, `/help`, `/setup` y el resto) se ven como tarjetas con el mismo diseño que `/perfil`: el podio de `/top` cita un fragmento de cada mensaje y `/help` muestra el prefijo del servidor. `/topmonth` y `/topyear` vuelven a funcionar cuando hay destacados en el periodo.

## v1.12 · 8 de noviembre de 2026

Logros por calaveras: cada servidor define sus escalones, con roles opcionales, vista previa antes de aplicarlos y un top mensual. `/perfil` y `/logros` muestran el progreso de cada miembro y el panel tiene una pestaña de Logros. La web está en español e inglés y el bot usa el idioma de cada servidor. Los canales ignorados dejan de contar en los rankings, el explorador de destacados busca canal y autor al escribir, y el selector de tema es nuevo.

## v1.11 · 4 de noviembre de 2026

Estadísticas de cada servidor en el panel: gráfica de evolución, perfil de cada usuario y un explorador de destacados con filtros que se comparten por enlace. `/setup` ofrece ahora una configuración completa en seis pasos y unos ajustes rápidos, con plantillas, comprobación de permisos del canal e importación de los destacados anteriores. Los rankings muestran el nombre real de cada autor y, si el bot no puede ver un canal, explica qué permiso le falta.

## v1.10 · 31 de octubre de 2026

Configuración guiada con `/setup` (menús y botones), y cada servidor decide si la copia sigue las ediciones del mensaje original y si se borra con él. Menos destacados duplicados o huérfanos, reintentos ante fallos pasajeros de Discord, rankings con «Cargar más» hasta 100 resultados y un panel que distingue entre «sin destacados», «ocultos» y «datos no disponibles». El bot y la API pasan a Frankfurt: la respuesta mediana de `/api/status` bajó de 189 ms a 75 ms en las mediciones del 31 de octubre. Copias de seguridad diarias cifradas con restauración de prueba.

## v1.9.2 · 12 de septiembre de 2026

Interfaz web y dashboard rediseñados para móvil y escritorio. El dashboard incorpora búsqueda de servidores y filtros por autor, canal, fecha o ID, borradores de ajustes por servidor y direcciones que recuerdan el servidor y la pestaña abiertos.

## v1.9.1 · 3 de septiembre de 2026

Estado del sistema en vivo (`/api/status`) con modal de salud de cada componente. Pie de página nuevo. El leaderboard muestra el avatar y el nombre del autor, con enlaces para saltar al mensaje, y el panel solo lista servidores donde el bot está o donde eres administrador.

## v1.9 · 1 de septiembre de 2026

Dashboard con inicio de sesión de Discord (OAuth2): ajustes del servidor y leaderboard desde el navegador. `AutoShardedBot`, alertas de fallos por webhook, aviso al propietario cuando faltan permisos en el canal de destacados y soporte PWA.

## v1.8 · 1 de septiembre de 2026

Cachés con expiración y tamaño acotado, `orjson`, `uvloop` y un endpoint de salud con el consumo de memoria.

## v1.7.1 · 18 de agosto de 2026

Navegación unificada, modo claro de alto contraste, buscador de comandos con botón de copiado y direcciones sin `.html`. Reintento con espera creciente en el arranque del bot cuando Discord responde 429.

## v1.7 · 17 de agosto de 2026

Rankings y estadísticas calculados en la base de datos mediante RPC. Reintentos con *backoff* y *jitter* ante cortes de red, lock por clave a prueba de cancelaciones, debouncer de reacciones y validación anti-CSRF en OAuth2. Mejoras de accesibilidad con teclado.

## v1.6 · 14 de julio de 2026

Web oficial en Vercel con métricas en vivo, formulario de contacto y comando `sk!stats`. Los autores que dejaron el servidor vuelven a mostrar su nombre en los rankings.

## v1.5 · 5 de julio de 2026

Purgas masivas bajo control (semáforo de borrado y lotes de cien), limitador global para `/resync` y mensajes claros cuando un comando de servidor se usa por mensaje directo.

## v1.4 · 24 de junio de 2026

Comando `/resync` para recontar calaveras y eliminar duplicados. `/reset` solo para el propietario del servidor. Términos de servicio y política de privacidad.

## v1.3 · 8 de mayo de 2026

Rankings con `/leaderboard`, `/server_stats`, `/top_month` y `/top_year`. Auto-pin con `/setup_pin`, avisos personales con `/notify` y herramientas de importación histórica para el propietario del bot.

## v1.2 · 30 de diciembre de 2025

Cliente asíncrono de Supabase, comando `/stats` y registro estructurado con niveles de severidad.

## v1.1 · 19 de junio de 2025

Datos en PostgreSQL en la nube en lugar de archivos JSON, eventos de reacción en bruto, OAuth2 y Linked Roles de Discord, y prefijo configurable por servidor.

## v1.0 · 1 de mayo de 2025

Primera versión: starboard de calaveras con umbral configurable, imágenes y GIFs en el mensaje destacado, comandos básicos de configuración y control de duplicados.

<details>
<summary>Numeración de versiones</summary>

El 25 de octubre de 2026 las versiones se renumeraron para coincidir con las de la web. El contenido y las fechas no cambian. Equivalencias con la numeración anterior:

| Ahora | Antes | | Ahora | Antes |
|---|---|---|---|---|
| v1.9.2 | v2.6.0 | | v1.5 | v2.3.0 |
| v1.9.1 | v2.5.1 | | v1.4 | v2.2.0 |
| v1.9 | v2.5.0 | | v1.3 | v2.1.0 |
| v1.8 | v2.4.2 | | v1.2 | v2.0.0 |
| v1.7.1 | v2.4.1 | | v1.1 | v1.5.0 |
| v1.7 | v2.4.0 | | v1.0 | v1.0.0 |
| v1.6 | v2.3.1 | | | |

</details>
