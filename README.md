# Pokémon Odyssey — Traducción al castellano

**English speakers:** [read this README in English](#english).

Traducción no oficial al castellano (España) de **Pokémon Odyssey**, el hack de Pokémon Rojo Fuego creado por
**PacoScarso** (Yggdrasil Project) e inspirado en la saga *Etrian Odyssey*. Acompaña a **Nyx** en su primer día en
el **Gremio** y baja Estrato a Estrato por el **Laberinto** del Yggdrasil.

La traducción está hecha sobre la **versión 4.1.1** del hack.

> Este repositorio solo contiene el parche de la traducción.
> **No incluye ninguna ROM.** Necesitas tu propia copia de Pokémon FireRed (USA).

---

## Cómo jugar

1. Consigue una ROM de **Pokémon - FireRed Version (USA)**, revisión 1.0.
   - CRC32: `DD88761C`
   - La revisión 1.1 no sirve: si al encender sale «Presents» bajo el logo de GAME FREAK, es la 1.1. Los
     parcheadores enseñan el CRC32 de tu ROM antes de parchear.
2. Aplica el parche [`Odyssey_ES.bps`](https://github.com/SeCaVa/PokemonOdyssey-TraduccionCastellano/releases/latest)
   con el [parcheador web](https://secava.github.io/secava-parcheador/), con
   [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) o con Floating IPS (Flips).
3. El resultado es una ROM de 32 MB con **CRC32 `3CA634E6`**. Juega con cualquier emulador de GBA (mGBA
   recomendado).

Versión actual: **v0.33**. SHA-256 del parche: `651f7ef1b03acc6b10e688991ef739d025361d87e4ef2b623845cda241cc6ffe`.

El parche se aplica **directamente a FireRed USA**: no hace falta parchear antes el hack en inglés, porque ya
lo incluye.

Los BPS de las publicaciones anteriores también se han actualizado a v0.16. Las notas de cada versión anterior se conservan como histórico.

### Novedades de la v0.33
- Al pulsar A para hablar con algunos personajes de varios mapas, el juego podía quedarse colgado. Ya no ocurre: esos personajes no hacen nada al hablarles, que es lo que debían hacer.
- «¡{PLAYER} está jugando a la NES!»: las siglas, como en el Rojo Fuego oficial.

### Novedades de la v0.32
- Las frases de las salas de conexión (Sala Unión, chat, intercambio, Combate Doble y múltiple, Salto Pokémon, Machacabayas, Dodrio A por Bayas, Tarjetas y Noticias Misteriosas) salían cambiadas de sitio: cada rótulo mostraba la frase de otro. Ya cada uno dice lo suyo.
- Los textos del color de la Tarjeta de Entrenador estaban corridos: ahora dicen «¡Es normal!», «¡Es de color Bronce!», Cobre, Plata y Oro en su sitio.
- Cinco escenas tenían una orden de sonido y de espera de movimiento mal apuntada (faltaba el sonido y la espera señalaba a un personaje que no existe). Corregido.
- Mayúsculas de los rótulos de las salas unificadas («Combate múltiple», «Dodrio A por Bayas»).

### Novedades de la v0.31
- Corregidas dos naturalezas que estaban cambiadas en el resumen del Pokémon: **Audaz** (sube Ataque, baja Velocidad) y **Osada** (sube Defensa, baja Ataque). Aviso de un jugador de la v0.29.
- Seis textos de misiones y del Laberinto tenían una línea que no se veía en el cuadro de dos líneas; reescritos para que se lean enteros.
- Las marcas del PC y las pantallas de intercambio muestran «SALIR» y «Nv.» en lugar de «CANCEL» y «Lv.» (textos oficiales de Rojo Fuego).
- Restos en inglés traducidos: «Cuarto Estrato», «Puntos de Vigor», «Zona de recolección», «Secundarias», «Otros», «Inútil.» y otros.
- La categoría de Ursaluna en la Pokédex ya es «Turba», y el objeto clave se «ASIGNA» como en el juego oficial.
- Rótulo «ENVIAR» del chat de la Sala Unión con la N limpia.

### Novedades de la v0.30
- Signos de apertura en su sitio: «¡¿Qué ha sido eso?!» y «¡¿CHICOS?!» en lugar de «¿¡…?!».
- La chica de las Bayas vuelve a decir sus dos frases («¿Eres aventurera, verdad?» y «¿Podrías recoger algunas Bayas para mí?»).
- El teclado de palabras (Easy Chat) ordena ahora las palabras de la A a la Z en castellano, por letra inicial y dentro de cada grupo.
- «región de Orre», «región de Hoenn»… escritas igual en todos los diálogos; «Poké Balls» en plural en los tutoriales.
- Rótulos unificados («Parte verde», «Parte roja», «Parte azul», «Ahora mismo», «Unirse al grupo», «Menú de Misiones») y «¿Quieres desembarcar?» sin el signo cortado.
- El profesor Oak ya no sale como «PROF. PROF. OAK» en su combate.
- Mejor reparto de líneas en más de quinientos textos: sin nombres partidos en dos cajas ni palabras sueltas al final.

### Novedades de la v0.29
- Los mensajes de combate de habilidades y objetos propios del hack, que salían en inglés, ahora están en castellano («¡Empuje Abisal de Minun se ha activado!», Autoestima, Toxisfera, Llamasfera, Chaleco Asalto y otros).
- Varios diálogos se entienden mejor: Cassian («que quiero volver a mirar r/Talrega») y el chico del Sexto Estrato.
- Cuatro textos que seguían en inglés por un puntero mal enlazado ya salen traducidos.
- La clase de entrenador «Criadora» concuerda con sus entrenadoras; «Super Ball» se escribe igual en todos los textos; Brody habla en masculino.
- La ficha del Huevo del viajante y un diálogo de Kozuki se reparten mejor en la caja.
- Mejor reparto de líneas en más de seiscientos textos: sin cortes tras artículos ni palabras sueltas al final.

### Novedades de la v0.28
- Tumba Rocas: la descripción de la ficha ahora dice claramente lo que hace («Tira rocas al rival y le baja la Velocidad.»).
- La naturaleza Fuerte se llama igual que en los juegos oficiales de la época.
- «Gafas Elegid» y «Mineral Evol» se escriben igual en los diálogos que en el menú.
- «Hum…» en lugar de una interjección sin traducir en dos diálogos, con mejor reparto de las líneas.
- Las descripciones de varias MT se reparten mejor en la ficha y caben enteras.

### Novedades de la v0.27
- Mejor reparto de líneas en varias cajas de diálogo: ya no queda una caja con solo el final de una frase.
- Algunas frases reescritas para que suenen más naturales.

### Novedades de la v0.26
- Segunda revisión de calidad: frases más naturales y menos calcadas del inglés («Es imposible que…», «Ojalá…», «Recuerda tu sitio»).
- «Entrenador» y «Bayas» se escriben siempre con mayúscula, y «curri» igual en todos los diálogos.
- Mejor reparto de líneas en varios cuadros de diálogo.

### Novedades de la v0.25
- Segunda lectura de calidad de todo el texto contra el inglés: cerca de 175 frases más naturales y menos calcadas del inglés (Nyx, Manu, Olympia, Gutrune, Kitt, el borracho y otros).
- Los avisos y mensajes repetidos dicen lo mismo en todos los sitios («¡Has usado…!», «Ya puedes ir allí hablando…», los pilares, los árboles).
- Nombres oficiales Israel y Tristana en las etiquetas que aún mostraban otro nombre, erratas corregidas, «evoluciona a» en las listas de evoluciones y «súper F.O.E.». «Campamento Base», «Paquete de Oak» y otros nombres se escriben igual en todo el juego.
- Las frases dirigidas a Nyx ya no usan formas masculinas («amigo» pasa a «colega», «grumete» y similares neutros).
- Cientos de diálogos reparten mejor sus líneas: se acabaron los cortes tras «de», «la», «que»… y las palabras sueltas al final de un cuadro.

### Novedades de la v0.24
- La MT31 (Demolición) vuelve a mostrar su descripción en la mochila.
- «¡UN UN UN UN UN UN!!!» lleva el signo de apertura y los de cierre del mismo color.
- Corregidos dos datos del juego que una versión anterior había alterado sin querer (una muestra de sonido y un dato interno de un gráfico).

### Novedades de la v0.23
- Frases mejoradas en varios diálogos para que suenen más naturales: la estela sellada («¿Por eso nos sellaron?»), Gutrune, el pirata, el ladrón y Cassian.
- Cassian habla ahora como el resto del juego: «da cringe», «pasar vergüenza ajena».
- El título del ladrón vuelve a ser «Cómo robar dinero para dummies».
- La Bolsa Tesoro se escribe igual en el menú y en los mensajes.

### Novedades de la v0.22
- Quién habla a quién de tú y de vosotros, revisado escena a escena con la versión italiana del autor: unos 55 diálogos de Karin, Kitt, Frey, Cassian, Yggdrasil, Rockey, Visil, Olympia, Nyx y otros ya se dirigen a una persona o al grupo como toca.
- Olympia en modo robot tutea a Nyx, como en el resto del juego.
- El Bosque Fibernia se llama igual en todos los textos.
- Los mensajes al huir de un combate o perderlo caben en su ventana.
- «Has dejado» y «Has sacado» del PC muestran la cantidad y el objeto en el orden correcto.
- La palabra «Opción» del menú ya no sale en inglés.
- El mapa de la tarjeta vuelve a ser el del hack.
- Corregido un sprite que tenía cuatro bytes cambiados por error.
- Las frases que se repiten por el juego dicen siempre lo mismo («No tienes suficiente dinero», «¡Pues allá vamos!», «Ah, vale...» y otras), y «¿Vale?» en lugar de «¿OK?».

### Novedades de la v0.21
- Nombres oficiales en castellano para los personajes de otras regiones: Israel, Maya y León (antes Barry, Dawn y Lucas) y Tristana (antes Zinnia).
- Lugares con su nombre oficial: Ciudad Puntaneva y Ciudad Luminalia.
- El Hondón Granate se llama igual en todos los textos, e Isla Arce también.
- Rótulos de lugar con las mayúsculas correctas: Almacén Rocket, Guarida Rocket, Cámaras Sete y Game Freak.
- Olympia habla de «vosotros», como el resto del juego.
- Los señores del mar de las misiones de Napier y sus tesoros tienen nombre en castellano (Bigotevolt, Escamabismo, Corazagator, Toxicolmillo, Cadenaleficio, Dragovoraz, Damoscura…), también en la Mochila.
- Revisión de los diálogos frase a frase contra el inglés: unos 150 textos corregidos (signos ¡¿?! mal colocados, erratas, concordancias, quién habla a quién de tú o de usted, el género de Silva, Gutrune y Nyx, Brady y Brody, frases que decían otra cosa).
- Las frases que se repiten por todo el juego dicen siempre lo mismo (mochila llena, tablas de madera, «¿Aún quieres seguir?», «se deshizo en polvo», «¡Has obtenido…!»).
- Nombres oficiales: Manto Níveo, Real Plata, Real Oro, Polvoestelar y las Partes (Roja, Verde…), y los de la época del juego: Foco Respl., Compensación, Banda Focus y Guía Máximas.
- Descripciones sin palabras partidas con guion al final de línea (Recurrente, Velocidad Extrema y otros dos movimientos, Cuchara Torcida y el diario del héroe).

### Novedades de la v0.2
- Pantalla de Misiones: las descripciones que se cortaban por la derecha («exploraciones nava…» en las cuatro islas,
  las investigaciones de Saya, la tarta, Lapras, Yanma y Beldum) caben ahora en su caja.
- Textos que seguían en inglés: el objetivo «Entra en el Tercer Estrato», el recuento de Exploraciones navales,
  el cartel del Lago de Lava y varios suspiros de Ethan, Frey y Cassian.
- Descripción del Tubo MT acortada para que no se salga de la Mochila.

### Novedades de la v0.19
- Dos textos que seguían en inglés: el aviso sobre la ubicación del Capitán y la carta de Gutrune a Saya
  sobre las Variantes de Etria.

### Novedades de la v0.18
- Mensajes al sacar y retirar Pokémon en combate como en Rojo Fuego («¡Vamos, X!», «¡Tú puedes, X!»,
  «¡Bien hecho, X! ¡Ven aquí!»).
- Ya no sale «subió muchosubió» en los cambios de características.
- Tubo MT-MO: al elegir una MT sale «seleccionado.» en castellano.
- Menú del chat de la Sala Unión: «Combate».

### Novedades de la v0.17
- Textos que seguían en inglés: la Dama del Gremio de los Intercambios Sorpresa y la descripción de un
  movimiento.
- Las frases que nombran un movimiento usan su nombre del menú de combate («MO02 es Vuelo»,
  «Pantalla Luz», «Reserva»).
- «Hija del caos» cuando se lo dicen a Nyx.

### Novedades de la v0.16
- Iconos de objetos corregidos: vuelven a usar los gráficos originales del autor.
- Se mantienen los textos y la banda sonora personalizada de v0.15.

### Novedades de la v0.15
- Banda sonora personalizada del autor restaurada, incluida la percusión del primer Centro Pokémon.
- Diálogos y llamadas que seguían en inglés corregidos; cortes de texto y nombres de zona revisados.
- ESTRATO en la tarjeta, EV-IV y su editor, cabecera de Guardar y mayúsculas POKÉDEX/POKÉMON ajustados.

### Novedades de la v0.14
- El menú para viajar entre Estratos y el del marinero ya caben en pantalla («2.º Estrato»,
  «Bal. Acuático»); los carteles de zona vuelven a «Segundo Estrato», «Tercer Estrato»…
- Descripciones de movimientos de la ficha ajustadas a su ventana (163 se salían por la derecha).
- Pantalla Ev-Iv en castellano (estadísticas, amistad, Huevo, «Pág.» y «Salir»).
- «Mover Pokémon» en el menú del PC.
- 26 textos que seguían en inglés: misiones, el ajuste al límite de nivel, la Zona Safari, el
  aparato que muestra los EV y otros diálogos.

### Novedades de la v0.13
- El menú para viajar entre Estratos ya cabe en pantalla: los Estratos van con el ordinal abreviado
  («2.º Estrato», «3.er Estrato»…).

### Novedades de la v0.12
- Un diálogo de Ethan que seguía en inglés.

### Novedades de la v0.11
- Nombres de lugar que seguían en inglés (Tercer Estrato, Matorral Auburn, Gruta costera, Ruta costera…), también
  en el cartel al entrar en cada zona.
- Niñas y ancianas que salían como «Niño» o «Anciano» (según el sprite de cada personaje).
- «Saldo» en vez de «Equilibrio», «PC Pokémon» en vez de «PSS», sin «!!» al subir o bajar características.
- Menús, estadísticas y naturalezas con mayúsculas normales («Mochila», «Velocidad», «Datos»), como en el hack.
- Iconos de estado de la ficha en castellano (ENV, PAR, DOR…), icono «MO» y cabecera del Tubo MT-MO.
- Descripciones del bolsillo de bayas ajustadas a su ventana y onomatopeyas en castellano.
- Pokémon paradoja con su nombre oficial (Colagrito, Pelarena, Melenalete, Colmilargo, Electrofu., Flamariete,
  Bramaluna, Ondulagua) y «N.º» como en los juegos oficiales.
- Pantalla del Editor de EV en castellano.

---

## Qué está traducido

- **Todos los diálogos** del juego: historia principal, misiones secundarias, Estratos y final.
- **Menús y combate**: menú de pausa, menú de Continuar, Pokédex, ficha, mochila, mensajes de combate, misiones…
- **Nombres**: movimientos, habilidades, objetos, tipos, clases de entrenador, naturalezas y lugares.
- Donde existe un nombre o un texto oficial, se usa el de **Pokémon Rojo Fuego** o **Esmeralda en español**
  (también los textos del Rojo Fuego original que el hack conserva).
- Los términos de *Etrian Odyssey* se traducen (Gremio, Estrato, Laberinto) y los nombres propios del hack se
  mantienen (Etria, F.O.E., AETHER, Nyx, Ethan, Olympia…).
- Los textos que el autor dejó en italiano también están traducidos.
- Gráficos con texto: pantalla de título, menús, cajas de combate (PS), ficha, cabecera de misiones, Pokédex…

### Errores
Si encuentras algo en inglés, un texto que se sale del cuadro o una errata, rellena el
[formulario de fallos](https://github.com/SeCaVa/PokemonOdyssey-TraduccionCastellano/issues/new?template=fallo.yml).
Pide versión, emulador, zona y captura, y así puedo arreglarlo sin preguntarte nada más.

---

## Créditos

### Pokémon Odyssey (hack original)
**Pokémon Odyssey** es obra de **PacoScarso** y del equipo de **Yggdrasil Project**. Todo el mérito del juego
es suyo. Esta traducción solo cambia el idioma.

Créditos que aparecen en el propio juego:

| Papel | Personas |
|---|---|
| Desarrollo principal, mapas, scripts, sprites, historia, diálogos y música | **PacoScarso** |
| Sprites, ilustraciones y arte conceptual | Mediko |
| Sprites y arte general | Swonkfish, Kazioko, Shinyzura, Aloeva, Lodestar195 |
| Traducción al inglés | PacoScarso, Zeppho, Xariod |
| Menú de misiones secundarias, sistema F.O.E. y ASM principal | Avon |
| Moderadores de Discord | Dr. Jaska, Tyr, Lusio, PtitCaramel, Mediko, Riptidecord, Hachihiraga |
| Beta testers | Hapu, FlamingDragonGaming, LanturnJoe, Nah.png, Prof. A. Malgam., Streyar, Dekadent, Hallan, Seraphim, Ayato612, Yuni-1331, Zachsz, .fennec., Drextruction, Swonkfish, MissMidori, BurningMyDread, Meomite, Ponk, Ayrei, Vytron, Saiph, Flygon, Lusio, Dr.Jaska, Mediko, 80C, Hachihiraga, JakeTheSnake, Riptidecord, Dav.Chari, PtitCaramel, Nbrad, ForgedDwarvenStrong, Caliburn, AgetianMaywind, ArcTheFool, Enin, Xaranid, KeeperPlays, Zaisai, Jake Randall |

### Traducción al castellano
- Traducción, adaptación de gráficos y herramientas: **SeCaVa**.
- Nombres y textos oficiales de Pokémon Rojo Fuego y Pokémon Esmeralda en español: © Nintendo / Creatures Inc. /
  GAME FREAK inc.

☕ Si quieres apoyar mi trabajo como traductor, puedes hacerlo en [Ko-fi](https://ko-fi.com/secava),
[Patreon](https://www.patreon.com/secava) o [GitHub Sponsors](https://github.com/sponsors/SeCaVa). Es totalmente
voluntario: la traducción es y seguirá siendo gratis. Y si te gusta el juego, apoya también a PacoScarso y a su
equipo.

### Aviso
Proyecto de fans sin ánimo de lucro, no afiliado a Nintendo, The Pokémon Company, Creatures ni GAME FREAK.
Pokémon es una marca registrada de Nintendo, Creatures Inc. y GAME FREAK inc. No se distribuye ninguna ROM:
usa solo copias de juegos que poseas legalmente.

---

## English

Unofficial **Spanish (Spain) translation** of **Pokémon Odyssey**, the Pokémon FireRed hack made by
**PacoScarso** (Yggdrasil Project) and inspired by the *Etrian Odyssey* series.

The translation is based on **version 4.1.1** of the hack.

> This repository only contains the translation patch.
> **It does not include any ROM.** You need your own copy of Pokémon FireRed (USA).

### How to play

1. Get a ROM of **Pokémon - FireRed Version (USA)**, revision 1.0 (CRC32 `DD88761C`). Revision 1.1 won't work.
2. Apply the patch [`Odyssey_ES.bps`](https://github.com/SeCaVa/PokemonOdyssey-TraduccionCastellano/releases/latest)
   with the [web patcher](https://secava.github.io/secava-parcheador/),
   [Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/) or Floating IPS (Flips).
3. The result is a 32 MB ROM with **CRC32 `3CA634E6`**. Play it on any GBA emulator (mGBA recommended).

Current version: **v0.33**. Patch SHA-256: `651f7ef1b03acc6b10e688991ef739d025361d87e4ef2b623845cda241cc6ffe`.

The BPS assets on older releases have also been updated to v0.16; their original notes are retained as historical information.

The patch applies **directly to FireRed USA**: you don't need to patch the English hack first, it's already included.

### Bug reports

If you find something still in English, text overflowing its box or a typo, please fill in the
[bug report form](https://github.com/SeCaVa/PokemonOdyssey-TraduccionCastellano/issues/new?template=fallo.yml).

### Credits

**Pokémon Odyssey** (original hack) is the work of **PacoScarso** and the **Yggdrasil Project** team (full
in-game credits in the Spanish section above). All the credit for the game goes to them; this translation only
changes the language.

Spanish translation, graphics adaptation and tools: **SeCaVa**. Official names and texts from the Spanish
Pokémon FireRed and Emerald: © Nintendo / Creatures Inc. / GAME FREAK inc.

☕ If you'd like to support my work as a translator, you can do so on [Ko-fi](https://ko-fi.com/secava),
[Patreon](https://www.patreon.com/secava) or [GitHub Sponsors](https://github.com/sponsors/SeCaVa). It's completely
optional: the translation is and will always be free.

**Disclaimer:** non-profit fan project, not affiliated with Nintendo, The Pokémon Company, Creatures or
GAME FREAK. No ROM is distributed: only use copies of games you legally own.
