Esta guía es una lista con todos los **comandos estáticos** presentes en *Showdown Chatbot*. Un comando estático es aquél que está presente por defecto en el bot y no puede ser eliminado sin modificar el código del bot o deshabilitar alguno de los módulos. Estos comandos permiten a los usuarios de Pokemon Showdown interactuar con el bot y a los administradores configurarlo sin acceder al panel de control (sin embargo muchas configuraciones solo se pueden hacer a través del panel de control).

Para cada comando, esta guía muestra su uso (o diferentes formas de uso), su descripción, el permiso que un usuario de Pokemon Showdown necesita para usarlos (\* significa que cualquier usuario puede usarlo pero el bot responderá por privado. Se necesita cierto permiso para que el bot responda por el chat) y el tipo de comando (**A** es un comando de acción, **C** es un comando de configuración, **I** es un comando de información y **D** es un comando de desarrollo / programación)


Nota: Los argumentos con `<>` implica que son obligatorios. Los argumentos con `[]` son opcionales.

Módulo Base
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`version` | Ofrece información sobre la versión del bot | info\* | **I**
`time` | Permite conocer le zona horaria del bot | info\* | **I**
`uptime` | Indica el tiempo de actividad (el tiempo desde el último reinicio del bot) | info\* | **I**
`contime` | Indica el tiempo de conexión (el tiempo desde que el bot se conectó al servidor) | info\* | **I**
`seen <usuario>` | Comprueba el último momento en el que le bot vio a un determinado usuario | - | **I**
`alts <usuario>` | Obtiene la lista de alts conocidas por el bot para un determinado usuario. Estas alts se obtienen con los cambios de nombre. la lista completa de alts solo la puede ver el staff global de Pokemon Showdown| alts | **I**
`cleanalts <usuario / all>` | Limpia el registro de alts | cleanalts | **A**
`dyncmdlist` | Obtiene el link a la lista de comandos dinámicos. | info\* | **I**
`joinrooms <sala>, [...]` | Comando para que el bot se una a salas | joinroom | **A**
`leaverooms <sala>, [...]` | Comando para que el bot abandone salas | joinroom | **A**
`reconnect` | Fuerza al bot a reconectarse al servidor | reconnect | **A**
`custom <texto>` | Responde cualquier cosa, sin restricciones | send | **A**
`send <sala>, <mensaje>` | Envía cualquier cosa | send | **A**
`sendpm <usuario>, <mensaje>` | Envía un mensaje privado | send | **A**
`say <texto>` | Responde cualquier cosa, pero no se admiten comandos | say | **A**
`exec <comando>` | Comando comodín para ejecutar otros comandos | - | **A**
`execdyn <comando>` | Comando comodín para ejecutar comandos dinámicos | - | **A**
`wall <comando>` | Ejecuta un comando haciendo que el bot responda con /announce a menos que el comando falle | wall\* | **A**
`nohtml <comando>` | Ejecuta un comando, indicando al bot que debe responder con texto en lugar de HTML si es posible. | - | **A**
`setalias <alias>, <comando>` | Crea un alias para un comando | commands | **C**
`rmalias <alias>` | Elimina un alias de un comando | commands | **C**
`temp <texto>` | Cambia la variable temporal| commands | **C**
`setcmd <comando>, <mensaje>` | Crea un comando dinámico de texto | commands | **C**
`setindexcmd <comando>` | Crea un comando dinámico indizado | commands | **C**
`setsubcmd <comando indizado>, <subcomando>, <mensaje>` | Crea un subcomando en un comando indizado existente | commands | **C**
`rmcmd <comando>` | Elimina un comando dinámico | commands | **C**
`rmsubcmd <comando indizado>, <subcomando>` | Elimina un subcomando | commands | **C**
`setavatar <avatar>` | Cambia el avatar del bot (hace que el bot use `/avatar <avatar>`). | botconfig  | **C**
`setstatusmessage <mensaje>` | Cambia el mensaje de estado del bot (hace que el bot use `/status <message>`). | botconfig  | **C**
`clearstatusmessage` | Elimina el mensaje de estado del bot. | botconfig  | **C**
`grant <permiso>, <rango>` | Configura el rango necesario para un permiso por defecto | grant | **C**
`set <permiso>, <rango>` | Lo mismo que `grant` pero específico para una sala | set | **C**
`lang <idioma>` | Cambie el idioma que usa el bot para una sala | set | **C**
`eval <javascript>` | Ejecuta un script. Solo disponible e el modo debug | (Solo desarolladores) | **D**
`hotpatch` | Recarga los archivos de comandos | (Solo desarolladores)  | **D**
`parserignore <usuario>` | Bloquea a un usuario para que no pueda usar comandos del bot | (Solo desarolladores) | **D**
`parserunignore <usuario>` | Desbloquea a un usuario para que pueda usar comandos | (Solo desarolladores) | **D**
`setcontrolroom <sala>, <target room>` | Establece una sala de control | (Solo desarolladores) | **C**
`rmcontrolroom <sala>` | Elimina la configuración de una sala de control | (Solo desarolladores) | **C**
`null` | Comando comodín que no hace nada | - | **D**

Módulo de Pokemon
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`hazards <pokemon>` | Obtiene los movimientos de hazards que un pokemon puede aprender| pokemon\* | **I**
`translate <pokemon / objeto / habilidad / movimiento / naturaleza>, [idioma origen], [idioma destino]` | Traduce términos relacionados con Pokemon | translate\* | **I**
`usagelink` | Obtiene el enlace a la pagina de estadísticas de Smogon | usage\* | **I**
`usagetop <tier>, [top/high/mid/low]` | Obtiene el top de Pokemon más usados en ladder (via Smogon) | usage\* | **I**
`usage <pokemon>, [tier], [top/high/mid/low]` | Obtiene el uso medio de un pokemon en ladder (via Smogon) | usage\* | **I**
`usagedata <pokemon>, [tier], [top/high/mid/low]` | Muestra los datos de uso de un Pokemon (via Smogon) | usagedata\* | **I**

Módulo de perfiles de usuario
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`userprofile [usuario]` | Muestra el perfil de un usuario | profile\* | **I**
`regdate [usuario]` | Obtiene la fecha de registro de una cuenta | regdate\* | **I**
`regtime [usuario]` | Obtiene la edad de una cuenta (desde que fue registrada) | regdate\* | **I**
`autoconfirmedhelp [usuario]` | Obtiene ayuda sobre el estado auto-confirmado de una cuenta | - | **I**
`usernamecolor [usuario]` | Obtiene el color de un nombre de usuario en Pokemon Showdown | usernamecolor\* | **I**
`setuserprofileimage [usuario], <URL de imagen>, <Ancho>, <Alto>` | Establece una imagen personalizada para mostrarse en el perfil. Por ejemplo, una firma o un GIF animado. | profilesettings / profileadmin | **C**
`deleteuserprofileimage [usuario]` | Elimina la imagen personalizada del perfil | profilesettings / profileadmin | **C**
`setprofilebackground [usuario], <image or color>` | Establece el color o imagen de fondo del perfil | profilesettings / profileadmin | **C**
`clearprofilebackground [usuario]` | Elimina el color o imagen de fondo del perfil | profilesettings / profileadmin | **C**
`setprofiletextcolor [usuario], <color>` | Establece el color del texto del perfil | profilesettings / profileadmin | **C**
`clearprofiletextcolor [usuario]` | Elimina el color de texto del perfil | profilesettings / profileadmin | **C**
`addbadge <Nombre de la Medalla>, <URL de imagen>, [Descripción de la medalla]` | Añade una nueva medalla | badgeadmin | **C**
`updatebadge <Nombre de la Medalla>, <Nuevo nombre de la Medalla> <URL de imagen>, [Descripción de la medalla]` | Modifica una medalla existente | badgeadmin | **C**
`rmbadge <Nombre de la Medalla>` | Elimina una medalla existente | badgeadmin | **C**
`givebadge <Usuario>, <Medalla>` | Entrega una medalla a un usuario | badgegive | **A**
`takebadge <Usuario>, <Medalla>` | Retira una medalla de un usuario | badgegive | **A**
`listbadges [usuario]` | Obtiene la lista de medallas. Especifique un usuario para obtener las medallas de un usuario. | profile\* | **I**
`listbadgesraw` | Obtiene la lista completa de medallas existentes, en formato de texto. | profile\* | **I**

Módulo de Variedad
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`pick <opción 1>, <opción 2>, [...]` | Elije al azar entre 2 o más opciones | random\* | **A**
`poke` | Obtiene un pokemon aleatorio | randpoke\* | **A**
`randommove` | Elije un movimiento al azar | random\* | **A**
`randomitem` | Elije un objeto al azar | random\* | **A**
`randomability` | Elije una habilidad al azar | random\* | **A**
`randomnature` | Elije una naturaleza al azar | random\* | **A**
`randomdata` | Muestra un !dt aleatorio (Pokemon, movimientos, objetos o habilidades) | random\* | **A**
`hashpoke <texto>` | Obtiene un pokemon predeterminado para un texto | random\* | **A**
`randomanswer` | Responde con una frase aleatoria (Es el clásico comando helix / 8ball) | randomanswer\* | **A**
`randomformat [filtro], [...]` | Obtiene un formato de batalla aleatorio. Se puede filtrar para que el comando tenga ciertas palabras en el nombre. Ejemplo: .randformat doubles | random\* | **A**
`randomrandomformat [filtro], [...]` | Obtiene un formato de batalla aleatorio con la condición de que sea con equipos aleatorios. Se puede filtrar para que el comando tenga ciertas palabras en el nombre. Ejemplo: .randomrandomformat doubles | random\* | **A**
`wiki <tema>, [idioma]` | Obtiene información sobre un tema de Wikipedia. | wikipedia\* | **A**

Módulo de Citas y Chistes
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`quote` | Obtiene una cita aleatoria | quote\* | **A**
`searchquote <texto>` | Obtiene una cita aleatoria previamente filtrada | quote\* | **A**
`listquotes` | Obtiene el link a la lista de citas. Nota: Solo funciona si se ha establecido la url del panel de control en las opciones de administración | quote\* | **A**
`joke` | Obtiene un chiste aleatorio | joke\* | **A**
`searchjoke <texto>` | Obtiene un chiste aleatorio previamente filtrado | joke\* | **A**
`listjokes` | Obtiene el link a la lista de chistes. Nota: Solo funciona si se ha establecido la url del panel de control en las opciones de administración | joke\* | **A**
`addquote <texto>` | Incluye una nueva cita | editquote | **C**
`rmquote <texto>` | Elimina una cita | editquote | **C**
`addjoke <texto>` | Incluye un nuevo chiste | editjoke | **C**
`rmjoke <texto>` | Elimina un chiste | editjoke | **C**

Módulo de Juegos
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`anagrams <rondas>, [segundos para responder]` | Inicia un juego de anagrams | games | **A**
`hangman [fallos max]` | Inicia un juego de hangman | games | **A**
`texthangman` | Inicia un juego de hangman (modo texto) | games | **A**
`pokeanagrams <rondas>, [segundos para responder]` | Inicia un juego de poke-anagrams | games | **A**
`pokehangman [fallos max]` | Inicia un juego de poke-hangman | games | **A**
`textpokehangman` | Inicia un juego de poke-hangman (modo texto) | games | **A**
`trivia <rondas>, [segundos para responder]` | Inicia un juego de trivia | games | **A**
`kunc <rondas>, [segundos para responder]` | Inicia un juego de kunc | games | **A**
`ambush <jugadores max>` | Inicia un juego de ambush | games | **A**
`blackjack <jugadores max>` | Inicia un juego de blackjack | games | **A**
`passbomb <jugadores max>` | Inicia un juego de pass-the-bomb | games | **A**
`uno [jugadores max], [inicio automático - minutos], [dq automático - minutos]` | Inicia un juego de UNO | games | **A**
`summon [rondas], [máx respuestas por ronda], [tiempo de ronda en segundos]` | Inicia un juego de Summon (Adivinar el Pokemon) | games | **A**
`players` | Obtiene la lista de jugadores inscritos en un juego activo | games\* | **I**
`end` | Finaliza un juego en marcha | games | **A**


Módulo de Lista Negra
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`viewblacklist` | Visualiza la lista negra de la sala donde se usa. | viewblacklist | **I**
`viewblacklisthastebin` | Visualiza la lista negra de la sala donde se usa via Hastebin. | viewblacklist | **I**
`blacklist <usuario>, [...]` | Añade nuevos usuarios a la lista negra | blacklist | **C**
`unblacklist <usuario>, [...]` | Elimina usuarios de la lista negra | blacklist | **C**

Módulo de Moderación Automática
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`viewbannedwords` | Obtiene la lista de frases prohibidas de la sala donde se usa | viewbanwords | **I**
`viewbannedwordshastebin` | Obtiene la lista de frases prohibidas de la sala donde se usa via Hastebin | viewbanwords | **I**
`viewzerotolerance` | Obtiene la lista de tolerancia cero de la sala donde se usa  | viewzerotol | **I**
`viewzerotolerancehastebin` | Obtiene la lista de tolerancia cero de la sala donde se usa via Hastebin | viewzerotol | **I**
`checkzerotolerance <sala>, <usuario>` | Comprueba si un usuario está presente en la lista de tolerancia cero | checkzerotol | **I**
`banword <frase>, [banned / inap / insult], [castigo], [std / strict], [std / ignorenicks]` |Introduce una frase en la lista de frases prohibidas | banword | **C**
`unbanword <frase>` | Elimina una frase de la lista de frases prohibidas | banword | **C**
`addzerotolerance <usuario>, [min / low / normal / high / max]` | Añade un usuario a la lista de tolerancia cero | zerotolerance | **C**
`rmzerotolerance <usuario>` | Elimina un usuario de la lista de tolerancia cero | zerotolerance | **C**
`setmoderation <tipo de moderación>, <on / off>` | Configura los filtros de moderación | moderation | **C**
`modexception <rango>` | Configura el rango de excepción a la moderación automática | moderation | **C**

Módulo del Comando para Torneos
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`tour <formato / tier>, [elimination/rr]` | Crea un torneo con la configuración por defecto | tour | **A**
`tour <formato>, [type=elim/rr/double-elim/double-rr], [auto-start=Tiempo de inicio (mins)], [dq=Autodq (mins)], [users=Usuarios máximos], [rounds=Rondas], [name=Nombre], [rules=Reglas (separadas por comas)]` | Crea un torneo configuración personalizada | tour | **A**
`tour poll (conjunto de formatos), [type=elim/rr/double-elim/double-rr], [auto-start=Tiempo de inicio (mins)], [dq=Autodq (mins)], [users=Usuarios máximos], [rounds=Rondas], [poll-options=Número de opciones de la encuesta], [poll-time=Tiempo de la encuesta (mins)]` | Crea una encuesta para que los usuarios elijan un formato. Una vez finalizada la encuesta, crea un torneo en el formato con más votos. | tour | **A**
`tour start` | Inicia un torneo (Si no lo hace por defecto) | tour | **A**
`tour end` | Finaliza un torneo antes de que comience | tour | **A**
`tourlog [sala]` | Lista los últimos 20 torneos finalizados en la sala | tourlog | **I**
`tourpollset list` | Lista los conjuntos de formatos para encuestas de torneos | tourpollset | **I**
`tourpollset add <Nombre>, <Formato>, <Formato>, [...]` | Añade un conjunto de formatos para encuestas de torneos | tourpollset | **C**
`tourpollset delete <Nombre>` | Elimina un conjunto de formatos para encuestas de torneos | tourpollset | **C**
`tourcustomformat list` | Lista los formatos personalizados de torneos | tourcustomformat | **I**
`tourcustomformat add <Nombre>, <Formato>, <Regla>, [...]` | Añade un formato personalizado para torneos | tourcustomformat | **C**
`tourcustomformat delete <Nombre>` | Elimina un formato personalizado para torneos | tourcustomformat | **C**
`tourformatalias list` | Lista los alias de formatos para torneos | tourformatalias | **I**
`tourformatalias add <Nombre>, <Formato>` | Añade un alias de formato para torneos | tourformatalias | **C**
`tourformatalias delete <Nombre>` | Elimina un alias de formato para torneos | tourformatalias | **C**

Módulo de las Clasificaciones de Torneos
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`toursrankh [usuario], [sala]` | Obtiene el ranking de torneos de un usuario en una sala | toursrank\* | **I**
`toph5 [sala]` | Obtiene el top 5 en clasificaciones de torneos para una sala | toursrank\* | **I**
`toph [sala]` | Obtiene el top en clasificaciones de torneos para una sala | toursrank\* | **I**
`tourleaderboardsh [sala]` | Obtiene el top 100 en clasificaciones de torneos para una sala. | toursrank\* | **I**
`official` | Hace que un torneo sea oficial y por tanto contará para las clasificaciones (en caso de que esté configurado para que solo cuenten torneos oficiales) | tourofficial | **C**
`unofficial` | Hace que un torneo deje de ser oficial | tourofficial | **C**
`toursrankconfigh [sala]` | Obtiene la configuración de puntos en una sala | toursrank\* | **I**
`settoursrankconfig <sala>, [win: N], [final: N], [semi_final: N], [battle_win: N], [use_ratio: yes/no], [only_official: yes/no]` | Establece la configuración de puntos en una sala | tourldbconfig | **C**
`resettourleaderboards <sala>` | Reinicia la tabla de puntuaciones de una sala. | tourldbconfig | **C**

Módulo de tablas de clasificaciones personalizadas
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`toursrankh [usuario], [sala]` | Obtiene el ranking de torneos de un usuario en una tabla de clasificaciones | toursrank\* | **I**
`toph5 [sala]` | Obtiene el top 5 en clasificaciones de torneos para una tabla de clasificaciones| toursrank\* | **I**
`toph [sala]` | Obtiene el top en clasificaciones de torneos para una tabla de clasificaciones| toursrank\* | **I**
`tourleaderboardsh [sala]` | Obtiene el top 100 en clasificaciones de torneos para una tabla de clasificaciones. | toursrank\* | **I**
`official [tabla]` | Hace que un torneo sea oficial y por tanto contará para las clasificaciones (en caso de que esté configurado para que solo cuenten torneos oficiales) | ldbcustomofficial | **C**
`unofficial [tabla]` | Hace que un torneo deje de ser oficial | ldbcustomofficial | **C**
`extrapoints <tabla>, <usuario:puntos>, [...]` | Añade o elimina puntos extra a usuarios en una tabla de clasificaciones | ldbcustomofficial | **C**
`tourldbcustom create, <Name>, <Room>` | Crea una tabla de clasificaciones personalizada para una sala. Si el nombre de la tabla es el mismo que el de la sala, se usará esta tabla en lugar de la tabla del módulo de clasificaciones de torneos | ldbcustomconfig | **C**
`tourldbcustom set-room, <tabla>, <Room>` | Cambia la sala de una tabla de clasificaciones. | ldbcustomconfig | **C**
`tourldbcustom rename, <tabla>, <New Name>` | Cambia el nombre de una tabla de clasificaciones. | ldbcustomconfig | **C**
`tourldbcustom config, <tabla>, win: W, final: F, semi_final: S` | Cambia la configuración de como se calculan los puntos en una tabla de clasificaciones. La fórmula es: `Points = win_count * W + finals_count * F + semi_finals_count * S + extra_points` | ldbcustomconfig | **C**
`tourldbcustom title, <tabla>, <Título>` | Establece un título para una tabla de clasificaciones. | ldbcustomconfig, ldbcustommanage (misma sala) | **C**
`tourldbcustom description, <tabla>, <Descripción>` | Establece una descripción para una tabla de clasificaciones. | ldbcustomconfig, ldbcustommanage (misma sala) | **C**
`tourldbcustom add-alias, <tabla>, <Alias>` | Añade un alias a una tabla de clasificaciones. | ldbcustomconfig | **C**
`tourldbcustom rm-alias, <tabla>, <Alias>` | Elimina un alias de una tabla de clasificaciones. | ldbcustomconfig | **C**
`tourldbcustom auto, <tabla>, <on/off>` | Habilita o deshabilita el modo automático para una tabla de clasificaciones. Si está activado, todos los torneos contarán por defecto para las puntuaciones. | ldbcustomconfig | **C**
`tourldbcustom info, <tabla>` | Obtiene la configuración de una tabla de clasificaciones. | ldbcustomconfig | **C**
`tourldbcustom list` | Muestra la lista de todas la tablas de clasificaciones existentes. | ldbcustomconfig | **C**
`tourldbcustom reset, <tabla>` | Reinicia una tabla de clasificaciones. | ldbcustomconfig, ldbcustommanage (misma sala) | **C**
`tourldbcustom remove, <tabla>` | Elimina una tabla de clasificaciones. | ldbcustomconfig | **C**

Módulo de Combates Automáticos
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`addteam <nombre>, <formato>, <link del equipo>` | Añade un equipo a la base de datos del bot, a través de un enlace a [PokePast](https://pokepast.es/) o un enlace al equipo en Pokemon Showdown (https://teams.pokemonshowdown.com/) | teams | **C**
`deleteteam <nombre>` | Elimina un equipo de la base de datos del bot | teams | **C**
`getteam <nombre>` | Obtiene un equipo de la base de datos del bot | viewteams | **I**
`listteams <formato>` | Obtiene una lista de los equipos que el bot posee para un formato específico | viewteams | **I**
`listallteams` | Obtiene una lista completa de todos los equipos en la base de datos del bot | teams | **I**
`chall <usuario>, <formato>` | Envía un reto a un usuario | chall | **A**
`cancelchallenge` | Cancela el reto | chall | **A**
`searchbattle <formato>` | Busca una batalla en ladder y devuelve el link en caso de encontrarla | searchbattle | **A**
`startladdering <formato>, [...]` | Comienza a buscar batallas en la ladder | searchbattle | **A**
`stopladdering` | Para de buscar batallas en la ladder | searchbattle | **A**
`jointour` | Fuerza al bot a unirse a un torneo | jointour | **A**
`leavetour` | Fuerza al bot a abandonar un torneo | jointour | **A**
`listbattles` | Devuelve a lista de batallas en las que se encuentra el bot | battlecontrol | **I**
`forfeit [id-de-batalla]` | Obliga al bot a abandonar una batalla | battlecontrol | **A**
`pokebattle <Pokemon> vs <Pokemon>` | Simula una batalla 1vs1 entre 2 Pokemon. Para más información: https://github.com/AgustinSRG/Showdown-ChatBot/wiki/PokeBattle-Command | pokebattle | **A** 
`evalbattle <javascript>` | Ejecuta un script en un contexto de batalla. Nota: Solo disponible en el modo debug | (Solo desarrolladores) | **D**

Módulo de Comandos HTML
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`htmlcmdlist` | Obtiene la lista de comandos HTML. | info\* | **I**
`htmlcmd <commando>` | Ejecuta un comando html si este existe. Nota: Se pueden ejecutar como cualquier comando sin necesidad de usar este | htmlboxcmd\* | **A**

Módulo de GitHub
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`gitban <usuario>` | Añade un usuario a la lista negra del modulo de GitHub | gitban | **C**
`gitunban <usuario>` |Elimina un usuario de la lista negra del modulo de GitHub | gitban | **C**

Módulo de Timers
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`timer` | Muestra los cronómetros activos en la sala | timer\* | **I**
`timer [nombre]` | Muestra un cronómetro activo con el nombre especificado en la sala | timer\* | **I**
`timer <duración, ejemplo: 15m 30s>` | Inicia un cronómetro con la duración especificada | timer | **A**
`timer <duración, ejemplo: 15m 30s>, [nombre]` | Inicia un cronómetro con la duración especificada, y un nombre | timer | **A**
`timer <minutes>, <seconds>` | Inicia un cronómetro, especificando la duración en minutos y segundos | timer | **A**
`stoptimer [nombre]` | Elimina un cronómetro si este no ha terminado | timer | **A**
`stopalltimers` | Elimina todos los cronómetros activos de la sala | timer | **A**
`showtimers [sala]` | Muestra la lista de cronómetros activos de la sala. | timer | **I**
`repeat <duración (ej: 1h 30m)>, <mensaje>` | Comienza a repetir un mensaje | repeat | **A**
`repeatcommand <duración (ej: 1h 30m)>, <comando>` | Comienza a repetir un comando | repeatcmd | **A**
`clearrepeat <mensaje>` | Deja de repetir el mensaje | repeat | **A**
`clearrepeatroom <sala>, <mensaje>` | Deja de repetir el mensaje en la sala | clearrepeatroom | **A**
`showrepeats [sala]` | Muestra la lista de mensajes que se están repitiendo. | repeat | **I**
`clearallrepeats` | Deja de repetir todos los mensajes | repeat | **A**

Módulo de Frases de Entrada
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`joinphrase get, <usuario>` | Obtiene la frase de entrada de un usuario si este tiene una  | joinphrases | **I**
`listjoinphrases` | Obtiene la lista de frases de entrada de la sala donde se usa | joinphrases | **I**
`listjoinphraseshastebin` | Obtiene la lista de frases de entrada de la sala donde se usa via hastebin | joinphrases | **I**
`joinphrase set, <usuario>, <frase>` | Configura una frase de entrada | joinphrases | **C**
`joinphrase delete, <usuario>` | Elimina una frase de entrada | joinphrases | **C**

Módulo de Subasta de Jugadores
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`auctionstaus` | Permite ver el estado de la subasta | info\* | **I**
`auctionteams` | Obtiene la lista de equipos | info\* | **I**
`auctionplayers` | Obtiene la lista de jugadores | info\* | **I**
`auctionfreeplayers` | Obtiene la lista de jugadores sin equipo | info\* | **I**
`auctionteaminfo <equipo>` | Obtiene la información de un equipo (dinero, capitanes, jugadores) | info\* | **I**
`auctionreport` | Obtiene un informe con toda la información de la subasta | auction | **I**
`nominate` | Comando para nominar | - | **A**
`passturn` | Comando para pasar el turno | - | **A**
`bid` | Comando para pujar | - |  **A**
`endbid` | Detiene una puja (en caso de ser necesario) | auction | **A**
`makeauction` | Activa la subasta de jugadores en una sala | makeauction | **C**
`auction team add, <equipo>` | Añade un equipo | auction | **C**
`auction team remove, <equipo>` | Elimina un equipo | auction | **C**
`auction players add, <jugador>, [...]` | Añade jugadores | auction | **C**
`auction players remove, <jugador>, [...]` | Elimina jugadores | auction | **C**
`auction mincost, <dinero>` | Establece el coste al nominar | auction | **C**
`auction minplayers, <num. jugadores>` | Establece el número de jugadores para completar un equipo | auction | **C**
`auction timer, <segundos>` | Establece el tiempo de puja | auction | **C**
`auction turn, <equipo>` | Establece el turno de nominación | auction | **C**
`auction stop` | Detiene le subasta (e caso de ser necesario) | auction | **C**
`auction setmoney, <equipo>, <equipo>` | Establece el dinero de un equipo | auction | **C**
`auction assign player, <equipo>, <jugador>, <coste>` | Asigna manualmente un jugador a un equipo | auction | **C**
`auction free player, <jugador>` | Deshace una asignación, devolviendo el dinero | auction | **C**
`auction captain, <equipo>, <usuario>` | Establece el capitán de un equipo | auction | **C**
`auction sub-captain, <equipo>, <usuario>` | Establece el sub-capitán de un equipo | auction | **C**

Módulo de Groupchats
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`groupchatvoice <usuario>` | Establece un usuario como voice en un groupchat | groupchats | **A**
`groupchatdriver <usuario>` | Establece un usuario como driver en un groupchat | groupchats | **A**
`groupchatmod <usuario>` | Establece un usuario como moderador en un groupchat | groupchats | **A**
`groupchatdeauth <usuario>` | Establece un usuario como usuario regular por defecto en un groupchat | groupchats | **A**

Módulo de comandos aleatorios
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`randcmd <cmd>` | Ejecuta un comando con opciones aleatorias. | randcmd | **A**
`addrand <cmd>, <mensaje>` | Añade una opción a un comando aleatorio. Funciona con /addhtmlbox (para mostrar html) y !show (para imágenes y vídeos) | randadmin | **A**
`rmrand <cmd>, <mensaje>` | Elimina una opción de un comando aleatorio. | randadmin | **A**
`showrand <cmd>` | Muestra todas las opciones de un comando aleatorio. | randadmin | **I**
`rmallrand <cmd>` | Elimina todas las opciones de un comando aleatorio. | randadmin | **A**
`listrand` | Lista todos los comandos aleatorios disponibles. | randadmin | **I**
`setrandalias <alias>, <cmd>` | Crea un alias para un comando aleatorio. | randadmin | **A**
`rmrandalias <alias>` | Elimina un alias de un comando aleatorio. | randadmin | **A**

Módulo de comandos de atajo
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`shortcutcmd <cmd>` | Ejecuta un comando de atajo. | shortcut| **A**
`makeshortcut<cmd>, .comando arg [&& .comando2 arg2] [&& ...]` | Crea un comando de atajo. Se pueden separar varios comandos con el separador `&&`. | shortcutadmin | **A**
`showshortcut <cmd>` | Muestra la configuración de un comando de atajo. | shortcutadmin | **I**
`rmshortcut <cmd>` | Elimina un comando de atajo. | shortcutadmin | **A**
`listshortcut` | Lista todos los comandos de atajo disponibles. | shortcutadmin | **I**
`setshortcutalias <alias>, <cmd>` | Crea un alias para un comando de atajo. | shortcutadmin | **A**
`rmshortcutalias <alias>` | Elimina un alias de un comando de atajo. | shortcutadmin | **A**
