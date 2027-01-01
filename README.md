<p align="center"><img src="docs/imagenes/portada.jpg" alt="Creature Journey: tu viaje Pokémon, juego a juego" width="100%"></p>

<h1 align="center">Creature Journey</h1>

<p align="center">Consulta a fondo Pokémon Negra, Blanca, Negra 2 y Blanca 2, y sigue tu partida mientras juegas.<br>Gratis para Windows, en español e inglés.</p>

<p align="center"><a href="https://github.com/MarcoTecDev/creature-journey/releases/latest"><b>Descargar la última versión</b></a> · <a href="https://marcotecdev.github.io/creature-journey/">Página web y tráiler</a> · <a href="#english">English</a></p>

> [!IMPORTANT]
> **No es un emulador y no incluye juegos ni ROM.** Tampoco los descarga ni dice dónde conseguirlos. Acompaña a los juegos que ya tienes.

![Resumen de una partida](docs/imagenes/captura-partida.jpg)

## Qué hace

**Con cualquier juego, sin partida**
- **Mapa** de Teselia, con las imágenes reales de rutas y ciudades al acercarte.
- **Pokédex, objetos, personajes y entrenadores**, enlazados entre sí y sin mezclar ediciones.
- **Builds** de Smogon y **calculadora de daño** contra el equipo de cada rival.

**Con tu partida de melonDS**
- **Tu progreso:** equipo, cajas, bolsa, medallas y lo que te falta en cada sitio.
- **En directo:** dónde estás, el siguiente paso de la historia y tus combates, con entrada propia para los rivales importantes.
- **Shiny hunt, Nuzlocke y amigos**, si los quieres usar.

| Mapa | Medallero |
|---|---|
| ![Mapa de Teselia](docs/imagenes/captura-guia.jpg) | ![Medallero](docs/imagenes/captura-medallas.jpg) |
| **Personajes** | **Juegos** |
| ![Personajes](docs/imagenes/captura-personajes.jpg) | ![Juegos disponibles y próximos](docs/imagenes/captura-juegos.jpg) |

## Descargar

Los dos archivos están en la [última versión](https://github.com/MarcoTecDev/creature-journey/releases/latest):

| Archivo | Para qué |
|---|---|
| `CreatureJourney-Instalador` | La opción normal. Se instala y se actualiza con un botón |
| `CreatureJourney-Portable` | Se abre sin instalar y guarda sus datos al lado |

Los archivos no llevan firma digital, así que Windows puede mostrar «Windows protegió su PC» la primera vez.

## Empezar

1. Abre la aplicación y elige tu juego. Sin partida se abre la guía, que funciona sin conexión.
2. Para seguir tu partida necesitas [melonDS](https://melonds.kuribo64.net) y tu propio juego. La aplicación busca melonDS sola; si no lo encuentra, indícalo en **Ajustes**.
3. Juega con la aplicación abierta. El progreso se actualiza solo.

Tu partida **solo se lee**: la aplicación nunca escribe en ella ni en el emulador.

## Juegos

| Disponibles | Próximamente, sin fecha |
|---|---|
| Negra, Blanca, Negra 2 y Blanca 2 | Diamante, Perla y Platino |
| | HeartGold y SoulSilver |

## Preguntas frecuentes

<details><summary><b>¿Dónde se guardan mis datos?</b></summary>

La versión instalada usa `%APPDATA%\PokemonJourney`, fuera del programa: actualizar o desinstalar no los borra. La portable usa la carpeta `PokemonJourney-datos`, a su lado. Las dos no comparten datos; para pasar una partida de una a otra, expórtala y restáurala en **Ajustes**.

</details>

<details><summary><b>¿Cómo se actualiza?</b></summary>

Al abrirse, mira si hay una versión nueva publicada aquí. Si la hay, sale el botón «Actualizar»: descarga el instalador, comprueba su huella SHA-256 y lo instala en un minuto, más o menos. En la portable abre la página de descarga. La versión 0.1.0 no tiene ese botón: la primera vez, descarga el instalador a mano.

</details>

<details><summary><b>¿Qué se lee de la partida y qué marco yo?</b></summary>

El nombre, el tiempo, el equipo, las cajas, la bolsa, las medallas y la Pokédex salen de tu partida. Los objetos, lugares, entrenadores, intercambios y eventos los marcas tú. Si empiezas de cero en el mismo archivo, se abre como otra partida y la anterior se conserva.

</details>

<details><summary><b>¿Qué necesita el modo en directo?</b></summary>

Windows y melonDS abierto. Sin él, las capturas se detectan al guardar dentro del juego. Los combates en directo solo se han comprobado con Pokémon Blanca 2 en español. La lectura en directo no se ha comprobado con todas las ediciones disponibles. Los juegos modificados no son compatibles.

</details>

<details><summary><b>¿Qué se envía por internet?</b></summary>

La guía y tu partida funcionan sin conexión y sin cuenta. Solo se usa internet para:

- **Buscar versiones nuevas** y, si lo pides, descargar melonDS o poner al día los datos de los juegos.
- **Amigos.** Viene apagado. Al activarlo se envían tu nombre y tu dibujo, el juego, el lugar, el tiempo, las medallas, el número de capturas, tu equipo y lo último que has hecho. Solo lo ve quien aceptes. Nunca se envían tu archivo de guardado, tu correo, tus cajas ni tu bolsa, y puedes pausarlo o borrarlo todo.
- **Soporte.** El formulario envía lo que escribas y tu versión de la aplicación y de Windows.

</details>

<details><summary><b>¿De dónde salen los datos?</b></summary>

De las fuentes citadas [más abajo](#fuentes-y-aviso-legal), incluidos en la aplicación. Cada registro guarda su fuente, fecha de verificación y confianza. Lo que las fuentes no aclaran sale como «Pendiente de revisión».

</details>

¿Un fallo o una idea? Cuéntalo en **Soporte**, dentro de la aplicación.

## English

Creature Journey is a free, fan-made Windows companion for Pokémon Black, White, Black 2 and White 2. It includes a full offline guide and, with [melonDS](https://melonds.kuribo64.net), follows your own playthrough: team, boxes, bag, Badges, live battles and what you are missing in each place.

- **Download:** get the installer or the portable version from the [latest release](https://github.com/MarcoTecDev/creature-journey/releases/latest).
- **Switch to English:** open **Ajustes, Idioma / Language**.
- **It is not an emulator and includes no games or ROMs.** Your save file is only read, never changed.

## Licencia

**Todos los derechos reservados.** La aplicación es gratuita, pero no es de código abierto: su código es privado. Las condiciones completas están en [LICENSE](LICENSE).

- **Puedes** descargar la aplicación de **Releases**, usarla gratis para ti y compartir el enlace a esta página.
- **No puedes**, sin permiso por escrito, modificarla, copiar su código, volver a publicarla, venderla o presentarla como tuya.

Los datos, las imágenes, los sonidos y las bibliotecas de terceros conservan su propia licencia.

## Fuentes y aviso legal

Datos de [PokéAPI](https://pokeapi.co) (BSD-3-Clause) y [WikiDex](https://www.wikidex.net) (CC BY-SA 3.0), contrastados con [Serebii](https://www.serebii.net), [Pokémon Database](https://pokemondb.net) y [Bulbapedia](https://bulbapedia.bulbagarden.net), de las que solo se han tomado hechos, salvo los mapas de las rutas, que son capturas de los juegos recogidas en [Bulbagarden Archives](https://archives.bulbagarden.net). El Pikachu de Rojo parte de un sprite de la comunidad de [Pokémon Showdown](https://play.pokemonshowdown.com), con la gorra repintada como la suya. Los textos derivados de WikiDex se comparten con la misma licencia. Los iconos de caja de séptima generación vienen de [PokéSprite](https://github.com/msikma/pokesprite), los sprites animados de PokéAPI, los iconos y colores del perfil de [nso-icons](https://github.com/henry-debruin/nso-icons), de henry-debruin (iconos de Nintendo Switch Online, © Nintendo, Creatures y GAME FREAK), las bolsas de «Mi bolsa» de Pokémon Negro 2 y Blanco 2 (hoja aportada por quien usa la aplicación), los sprites de los personajes en el mapa de [The Spriters Resource](https://www.spriters-resource.com) (hoja de Barubary) y las imágenes de lugares, personajes y mapas de WikiDex, Serebii, [PokéWiki](https://www.pokewiki.de), [Poképédia](https://www.pokepedia.fr) y [Pokémon Central Wiki](https://wiki.pokemoncentral.it); el mapa ilustrado de Negra 2 y Blanca 2 lo ha aportado quien usa la aplicación. Las builds de cada Pokémon son las de [Smogon](https://www.smogon.com/dex/bw/pokemon/), tomadas de los datos públicos de [pkmn](https://github.com/pkmn/smogon) y sin sus textos. Los sonidos parten de grabaciones CC0 1.0 de [Kenney](https://kenney.nl) y de autores de [Freesound](https://freesound.org), o son síntesis propia, salvo la música de los Pokémon que fueron de N («An Unwavering Heart», de los propios juegos) y los gritos de los Pokémon en las apariciones, que son los de los juegos, reunidos por [PokeAPI/cries](https://github.com/PokeAPI/cries) (© Nintendo, Creatures y GAME FREAK). El puerto de la portada usa grabaciones de RealSquink (olas), bruno.auzet y genghisattenborough (gaviotas), Rmutt (cuerda) y coalcon (bocina del crucero Grand Princess); el bosque de Sinnoh, de bruno.auzet (pájaros y viento) y robotjay (orilla del lago); y el atardecer de Johto, de tomasloos (viento en bambú), bruno.auzet (viento), Vurca (campana de templo) y ayustat2001 (campanilla); el detalle está en [LICENCIAS.md](public/sonidos/LICENCIAS.md). Las ilustraciones de este documento (portada y cabeceras de los dos modos) se han generado con Gemini. El estuche y las medallas en 3D están modelados en Blender para esta aplicación a partir del diseño de los juegos. Las carátulas (`public/caratulas`) y las ilustraciones de la portada (`public/inicio`: Ciudad Porcelana, Lago Veraz y Ciudad Iris, esta de Midori Harada) son arte oficial, © Nintendo, Creatures y GAME FREAK, tomado de WikiDex y PidgiWiki, y las carátulas de HeartGold y SoulSilver de fotos de On-Digital y Todoconsolas, para uso personal: no se pueden redistribuir. Los iconos de «El tiempo» parten de [Meteocons](https://meteocons.com), de Bas Milius ([MIT](public/licencias/meteocons.txt)), adaptados. Letras Big Shoulders, Instrument Sans y Rubik, con licencia SIL OFL 1.1. Las piezas del combate en directo (presentaciones, entrenadores, fondos, interfaz y Poké Balls) vienen de WikiDex, de [Poképédia](https://www.pokepedia.fr) (emblema del Equipo Plasma), de PokeAPI/sprites y de los propios juegos.

Proyecto de aficionados sin relación con Nintendo, Creatures Inc., GAME FREAK inc. ni The Pokémon Company. Pokémon, sus nombres y sus sprites pertenecen a sus propietarios. No incluye ni descarga juegos.
