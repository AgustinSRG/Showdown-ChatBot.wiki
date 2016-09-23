Esta guía es una lista con todos los **comandos estáticos** presentes en *Showdown Chatbot*. Un comando estático es aquél que está presente por defecto en el bot y no puede ser eliminado sin modificar el código del bot o deshabilitar alguno de los módulos. Estos comandos permiten a los usuarios de Pokemon Showdown interactuar con el bot y a los administradores configurarlo sin acceder al panel de control (sin embargo muchas configuraciones solo se pueden hacer a través del panel de control).

Para cada comando, esta guía muestra su uso (o diferentes formas de uso), su descripción, el permiso que un usuario de Pokemon Showdown necesita para usarlos (\* significa que cualquier usuario puede usarlo pero el bot responderá por privado. Se necesita cierto permiso para que el bot responda por el chat) y el tipo de comando (**A** es un comando de acción, **C** es un comando de configuración, **I** es un comando de información y **D** es un comando de desarrollo / programación)


Nota: Los argumentos con `<>` implica que son obligatorios. Los argumentos con `[]` son opcionales.

Módulo Base
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`version` | Ofrece información sobre la versión del bot | info\* | **I**
`time` | Permite conocer le zona horaria del bot | info\* | **I**
`uptime` | Indica el tiempo de activiad (el tiempo desde el último reinicio del bot) | info\* | **I**
`seen <usuario>` | Comprueba el último momento en el que le bot vio a un determinado usuario | - | **I**
`alts <usuario>` | Obtiene la lista de alts conocidas por el ot para un determinado usuario. Estas alts se obtienen con los cambios de nombre. la lista completa de alts solo la puede ver el staff global de Pokemon Showdown| - | **I**
`dyncmdlist` | Obtiene el link a la lista de comandos dinámicos. | info\* | **I**
`joinrooms <sala>, [...]` | Comando para que el bot se una a salas | joinroom | **A**
`leaverooms <sala>, [...]` | Comando para que el bot abandone salas | joinroom | **A**
`custom <texto>` | Responde cualquier cosa, sin restricciones | send | **A**
`send <sala>, <mensaje>` | Envía cualquier cosa | send | **A**
`sendpm <usuario>, <mensaje>` | Envía un mensaje privado | send | **A**
`say <texto>` | Responde cualquier cosa, pero no se admiten comandos | say | **A**
`exec <comando>` | Comando comodín para ejecutar otros comandos | - | **A**
`execdyn <comando>` | Comando comodín para ejecutar comandos dinámicos | - | **A**
`wall <comando>` | Ejecuta un comando haciendo que el bot responda con /announce a menos que el comando falle | wall\* | **A**
`setalias <alias>, <comando>` | Crea un alias para un comando | commands | **C**
`rmalias <alias>` | Elimina un alias de un comando | commands | **C**
`temp <texto>` | Cambia la variable temporal| commands | **C**
`setcmd <comando>` | Crea un comando dinámico de texto haciendo uso de la variable temporal | commands | **C**
`setindexcmd <comando>` | Crea un comando dinámico indizado | commands | **C**
`setsubcmd <comando indizado>, <subcomando>` | Crea un subcomando haciendo uso de la variable temporal | commands | **C**
`rmcmd <comando>` | Elimina un comando dinámico | commands | **C**
`rmsubcmd <comando indizado>, <subcomando>` | Elimina un subcomando | commands | **C**
`setcontrolroom <sala>, <target room>` | Establece una sala de control | commands | **C**
`rmcontrolroom <sala>` | Elimina la configuración de una sala de control | commands | **C**
`grant <permiso>, <rango>` | Configura el rango necesario para un permiso por defecto | grant | **C**
`set <permiso>, <rango>` | Lo mismo que `grant` pero específico para una sala | set | **C**
`lang <idioma>` | Cambie el idioma que usa el bot para una sala | set | **C**
`eval <javascript>` | Ejecuta un script. Solo disponible e el modo debug | *(Solo desarolladores)* | **D**
`hotpatch` | Recarga los archivos de comandos | *(Solo desarolladores)*  | **D**
`parserignore <usuario>` | Bloquea a un usuario para que no pueda usar comandos del bot | *(Solo desarolladores)* | **D**
`parserunignore <usuario>` | Desbloquea a un usuario para que pueda usar comandos | *(Solo desarolladores)* | **D**
`null` | Comando comodín que no hace nada | - | **D**

Módulo de Pokemon
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`gen <pokemon / objeto / habilidad / movimiento>` | Obtiene la generación a la que pertenece un pokemon, objeto, habilidad  o movimiento | pokemon\* | **I**
`randommoves <pokemon>, [singles / doubles]` | Obtiene el set de movimientos para random battle de un pokemon | pokemon\* | **I**
`priority <pokemon>` | Obtiene los movimientos de prioridad que un pokemon puede aprender | pokemon\* | **I**
`boosting <pokemon>` | Obtiene los movimientos de aumento de características que un pokemon puede aprender | pokemon\* | **I**
`recovery <pokemon>` | Obtiene los movimientos de recuperación que un pokemon puede aprender | pokemon\* | **I**
`hazards <pokemon>` | Obtiene los movimientos de hazards que un pokemon puede aprender| pokemon\* | **I**
`translate <pokemon / objeto / habilidad / movimiento / naturaleza>, [idioma origen], [idioma destino]` | Traduce términos relacionados con Pokemon | translate\* | **I**
`usage` | Obtiene el enlace a la pagina de estadísticas de Smogon | usage\* | **I**
`usage <pokemon>, [tier]` | Obtiene el uso medio de un pokemon en ladder (via Smogon) | usage\* | **I**
`usagedata <pokemon>, moves, [tier]` | Obtiene los movimientos más usados para un pokemon (via Smogon) | usagedata\* | **I**
`usagedata <pokemon>, items, [tier]` | Obtiene los objetos más usados para un pokemon (via Smogon) | usagedata\* | **I**
`usagedata <pokemon>, abilities, [tier]` | Obtiene las habilidades más usadas para un pokemon (via Smogon) | usagedata\* | **I**
`usagedata <pokemon>, spreads, [tier]` | Obtiene los sets de EVs + Naturaleza más usados para un pokemon (via Smogon) | usagedata\* | **I**
`usagedata <pokemon>, teammates, [tier]` | Obtiene los compañeros de equipo más frecuentes para un pokemon (via Smogon) | usagedata\* | **I**

Módulo de Variedad
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`regdate [usuario]` | Obtiene la fecha de registro de una cuenta | - | **I**
`regtime [usuario]` | Obtiene la edad de una cuenta (desde que fue registrada) | - | **I**
`autoconfirmedhelp [usuario]` | Obtiene ayuda sobre el estado auto-confirmado de una cuenta | - | **I**
`pick <opción 1>, <opción 2>, [...]` | Elije al azar entre 2 o más opciones | random\* | **A**
`poke` | Obtiene un pokemon aleatorio | randpoke\* | **A**
`hashpoke <texto>` | Obtiene un pokemon predeterminado para un texto | random\* | **A**
`randomanswer` | Responde con una frase aleatoria (Es el clásico comando helix / 8ball) | randomanswer\* | **A**

Módulo de Citas y Chistes
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`quote` | Obtiene una cita aleatoria | quote\* | **A**
`joke` | Obtiene un chiste aleatorio | quote\* | **A**
`addquote <texto>` | Incluye una nueva cita | editquote | **C**
`rmquote <texto>` | Elimina una cita | editquote | **C**
`addjoke <texto>` | Incluye un nuevo chiste | editquote | **C**
`rmjoke <texto>` | Elimina un chiste | editquote | **C**

Módulo de Juegos
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`anagrams <rondas>, [segundos para responder]` | Inicia un juego de anagrams | games | **A**
`hangman [fallos max]` | Inicia un juego de hangman | games | **A**
`pokeanagrams <rondas>, [segundos para responder]` | Inicia un juego de poke-anagrams | games | **A**
`pokehangman [fallos max]` | Inicia un juego de poke-hangman | games | **A**
`trivia <rondas>, [segundos para responder]` | Inicia un juego de trivia | games | **A**
`kunc <rondas>, [segundos para responder]` | Inicia un juego de kunc | games | **A**
`ambush <jugadores max>` | Inicia un juego de ambush | games | **A**
`blackjack <jugadores max>` | Inicia un juego de blackjack | games | **A**
`passbomb <jugadores max>` | Inicia un juego de pass-the-bomb | games | **A**
`end` | Finaliza un juego en marcha | games | **A**


Módulo de Lista Negra
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`viewblacklist` | Visualiza la lista negra de la sala donde se usa. | blacklist | **I**
`viewblacklisthastebin` | Visualiza la lista negra de la sala donde se usa via Hastebin. | blacklist | **I**
`blacklist <usuario>, [...]` | Añade nuevos usuarios a la lista negra | blacklist | **C**
`unblacklist <usuario>, [...]` | Elimina usuarios de la lista negra | blacklist | **C**

Módulo de Moderación Automática
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`viewbannedwords` | Obtiene la lista de frases prohibidas de la sala donde se usa | banword | **I**
`viewbannedwordshastebin` | Obtiene la lista de frases prohibidas de la sala donde se usa via Hastebin | banword | **I**
`viewzerotolerance` | Obtiene la lista de tolerancia cero de la sala donde se usa  | zerotolerance | **I**
`viewzerotolerancehastebin` | Obtiene la lista de tolerancia cero de la sala donde se usa via Hastebin | zerotolerance | **I**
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
`tour` | Creates a tournament with default parametters | tour | **A**
`tour <format>` | Creates a tournament with default parametters and custom format | tour | **A**
`tour <format>, time = <seconds to start>` | Creates a tournament with custom signups time | tour | **A**
`tour <format>, time = infinite, users = <max users>` | Creates a tournament with users capacity | tour | **A**
`tour start` | Starts the tournament (if it does not do it automatically) | tour | **A**

Módulo de las Clasificaciones de Torneos
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`toursrank [user], [room]` | Gets the ranking of an user in the leaderboards system | toursrank\* | **I**
`top [room]` | Gets the Top5 of a room in the leaderboards system | toursrank\* | **I**
`tourleaderboards [room]` | Gets the laederboards Top100 of a room. Note: Requires to set the server url in the administration options in the control pannel. | toursrank\* | **I**
`official` | Sets a tournament official | tourofficial | **C**
`unofficial` | Sets a tournament unofficial | tourofficial | **C**

Módulo de Combates Automáticos
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`chall <user>, <format>, [team]` | Challenges an user | chall | **A**
`cancelchallenge` | Cancels current challenge request | chall | **A**
`searchbattle <format>` | Search a battle in ladder and returns the link | searchbattle | **A**
`evalbattle <javascript>` | Executes arbitrry javascript in a battle context. Note: Only available on debug mode | *(Only excepted users)* | **D**

Módulo de Comandos HTML
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`htmlcmdlist` | Gets html-box commands list. Note: Requires to set the server url in the administration options in the control pannel. | info\* | **I**
`htmlcmd <command>` | Executes a html-box command if exists | htmlboxcmd\* | **A**

Módulo de GitHub
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`gitban <user>` | Adds an user to the github blacklist | gitban | **C**
`gitunban <user>` | Removes an user from the github blacklist | gitban | **C**

Módulo de Timers
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`starttimer <minutes>, <seconds>` | Starts a timeout | timer | **A**
`stoptimer` | Stops the timeout | timer | **A**

Módulo de Join Phrases
------------

| Uso | Descripción | Permiso | |
| ----- | ----------  | --- | --- |
`joinphrase get, <user>` | Gets the join-phrase of an user | joinphrases | **I**
`listjoinphrases` | Gets the list of join-phrase for the current room | joinphrases | **I**
`listjoinphraseshastebin` | Gets the list of join-phrase for the current room via hastebin | joinphrases | **I**
`joinphrase set, <user>, <phrase>` | Sets a join-phrase | joinphrases | **C**
`joinphrase delete, <user>` | Removes a join-phrase | joinphrases | **C**
