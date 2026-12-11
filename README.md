# Hunter's Guild chat theme

CSS para el chat de Social Stream Ninja (uso personal y amigos).

Añade al enlace del chat (se actualiza solo: carga siempre lo último de esta rama):

    &css=https://raw.githack.com/Felix-Beitia/social_stream/chat-tema/hunters-guild.css

Sin los adornos de arriba y abajo de cada mensaje:

    &css=https://raw.githack.com/Felix-Beitia/social_stream/chat-tema/hunters-guild-no-crests.css

Desde el propio Social Stream Ninja (sin tocar el enlace): en la sección del Dock,
cuadro «Custom CSS», pega esta línea y usa el enlace que genera SSN:

    @import url("https://raw.githack.com/Felix-Beitia/social_stream/chat-tema/hunters-guild.css");

Letra más pequeña o más grande: debajo de esa línea, en el mismo cuadro, añade
`:root { --letra: 0.85; }` (1 = normal, 0.85 = más pequeña, 1.15 = más grande).

Funciona con cualquier configuración de SSN (twolines, bubble, compact incluidos).

Colores de nombre de la plataforma (verde miembro y azul moderador de YouTube, el color
de cada usuario en Twitch): añade también `&colorednames`. Sin eso, todos los nombres
van con el color del tema.

Después de subir un cambio, tarda unos minutos en llegar. En OBS: clic derecho en la
fuente del chat → Propiedades → «Actualizar caché de la página actual».
