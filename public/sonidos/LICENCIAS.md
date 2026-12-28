# Procedencia y licencia de los sonidos

Los sonidos, salvo los gritos (al final) y la música de `leyenda-n.ogg`, `leyenda-ene.ogg`, `leyenda-ene-2.ogg`, `leyenda-ene-4.ogg`, `leyenda-torneo.ogg`, `leyenda-torneo-bel.ogg`, `leyenda-torneo-matis.ogg`, `leyenda-torneo-acromo.ogg` y las de las otras regiones (`leyenda-torneo-kanto.ogg` y las ocho que la siguen en la tabla) y `leyenda-liga.ogg` y las cuatro que empiezan igual, parten de grabaciones con licencia **CC0 1.0** (dominio público, <https://creativecommons.org/publicdomain/zero/1.0/>), que se pueden usar, modificar y redistribuir sin obligación de citar, o se han sintetizado para Creature Journey, sin material de terceros.

La licencia se comprobó el 25 de diciembre de 2026 en la página de cada sonido y, en el paquete de Kenney, también en el `license.txt` que trae.

## Efectos

Los toques salen de **50 RPG sound effects**, de Kenney (Kenney Vleugels, <https://kenney.nl>): <https://opengameart.org/content/50-rpg-sound-effects>, archivo `RPGsounds_Kenney.zip`. Los acordes son síntesis propia: senos cálidos con ataque suave.

| Archivo | Origen | Autor | Licencia | Cambios |
| --- | --- | --- | --- | --- |
| `seleccionar.ogg` | `OGG/bookPlace1.ogg` | Kenney | CC0 1.0 | Recorte, filtro y sala |
| `pantalla.ogg` | `OGG/cloth2.ogg` | Kenney | CC0 1.0 | Recorte, filtro y sala |
| `marcar.ogg` | `OGG/bookPlace2.ogg` y una nota sintetizada | Kenney y Creature Journey | CC0 1.0 | Recorte, filtro, sala y mezcla |
| `abrir.ogg` | `OGG/dropLeather.ogg` | Kenney | CC0 1.0 | Recorte, filtro y sala |
| `estuche.ogg` | `OGG/handleSmallLeather.ogg` | Kenney | CC0 1.0 | Recorte, filtro y sala |
| `estucheCierra.ogg` | `OGG/bookClose.ogg` | Kenney | CC0 1.0 | Recorte, filtro y sala |
| `completar.ogg` | Síntesis propia | Creature Journey | Propia | Ninguno |
| `captura.ogg` | Síntesis propia | Creature Journey | Propia | Ninguno |
| `aviso.ogg` | Síntesis propia | Creature Journey | Propia | Ninguno |
| `logro.ogg` | Síntesis propia | Creature Journey | Propia | Ninguno |
| `partida.ogg` | Síntesis propia | Creature Journey | Propia | Ninguno |
| `guia.ogg` | Síntesis propia | Creature Journey | Propia | Ninguno |
| `bolsillo.ogg` | Síntesis propia (dos notas de onda triangular de 4 bits) | Creature Journey | Propia | Ninguno |

## Ambientes de la portada

`puerto.ogg` es un bucle de 56 segundos mezclado con cinco grabaciones de Freesound, a partir de la versión de escucha en alta calidad que ofrece cada página. Cambios: recorte, filtros, reverberación, nivel, limpieza del ruido de fondo de la cuerda y fundido del final con el principio. `bosque.ogg` (Sinnoh) y `atardecer.ogg` (Johto) son bucles de 48 segundos hechos del mismo modo, sin cuerda que limpiar.

| Archivo | Origen | Autor | Licencia | Página |
| --- | --- | --- | --- | --- |
| `puerto.ogg` | «Ocean Pier - Sloshing Water, Salt Spray» (olas contra el muelle) | RealSquink | CC0 1.0 | <https://freesound.org/people/RealSquink/sounds/826442/> |
| `puerto.ogg` | «seagulls Le Conquet harbour pier» (gaviotas en el puerto) | bruno.auzet | CC0 1.0 | <https://freesound.org/people/bruno.auzet/sounds/829207/> |
| `puerto.ogg` | «Herring Gull passing over roof» (gaviota cercana) | genghisattenborough | CC0 1.0 | <https://freesound.org/people/genghisattenborough/sounds/744592/> |
| `puerto.ogg` | «Mooring Rope.wav» (cuerda de amarre) | Rmutt | CC0 1.0 | <https://freesound.org/people/Rmutt/sounds/145721/> |
| `puerto.ogg` | «Ship Horn - Fog Horn - Cruise Ship Grand Princess» (bocina de barco, dos veces) | coalcon | CC0 1.0 | <https://freesound.org/people/coalcon/sounds/636075/> |
| `bosque.ogg` | «forest with woodpecker» (pájaros y pájaro carpintero) | bruno.auzet | CC0 1.0 | <https://freesound.org/people/bruno.auzet/sounds/632005/> |
| `bosque.ogg` | «gusts on coniferous tree 2» (viento en un pino) | bruno.auzet | CC0 1.0 | <https://freesound.org/people/bruno.auzet/sounds/829004/> |
| `bosque.ogg` | «Small Waves Lapping on Lake Ontario Close Perspective» (orilla del lago) | robotjay | CC0 1.0 | <https://freesound.org/people/robotjay/sounds/518467/> |
| `atardecer.ogg` | «Birds, wind through bamboo and a little waterstream - Japan - Binaural» (viento en bambú) | tomasloos | CC0 1.0 | <https://freesound.org/people/tomasloos/sounds/843520/> |
| `atardecer.ogg` | «gusts on coniferous tree 2» (viento de fondo) | bruno.auzet | CC0 1.0 | <https://freesound.org/people/bruno.auzet/sounds/829004/> |
| `atardecer.ogg` | «Montbell (Bonshō) von Japan» (campana de templo, dos veces) | Vurca | CC0 1.0 | <https://freesound.org/people/Vurca/sounds/397352/> |
| `atardecer.ogg` | «Furin japanese wind chime.wav» (campanilla de viento) | ayustat2001 | CC0 1.0 | <https://freesound.org/people/ayustat2001/sounds/501168/> |

El volumen de cada archivo, un filtro suave (salvo en el ambiente) y los fundidos se aplican al reproducirlos, en `src/lib/sound.ts`.

## Apariciones

Los sonidos de los encuentros importantes son `leyenda.ogg` (la base común, sincronizada con la imagen), `leyenda-n.ogg` (la música de los Pokémon que fueron de N), una capa por tipo que empieza en el momento de la revelación y los efectos de algunas escenas (`rafaga`, `fusion`, `luna`, `estatua`, `volcan`, `templo`, `brillo`, `grieta`, `espada`, `brote`, `ola`, `aleteo`, `sello`, `ramas`, `campana`, `maquina`, `orbe`, `coloso`, `hojas` y `calor`). Los `lugar-*.ogg` son el ambiente del sitio al que se llega. Las grabaciones de Freesound parten de la versión de escucha en alta calidad que ofrece cada página. Todas esas grabaciones pasan por la misma sala, la misma inclinación de agudos y la misma igualación de sonoridad. **`leyenda-n.ogg` no es CC0**: es un fragmento de la música del propio juego y pertenece a Nintendo, Creatures y GAME FREAK, igual que los gritos. La licencia se comprobó el 26 de diciembre de 2026 en la página de cada sonido de Freesound; la del paquete de Kenney es la ya indicada en «Efectos».

| Archivo | Origen | Autor | Licencia | Página | Cambios |
| --- | --- | --- | --- | --- | --- |
| `leyenda.ogg` | «Earthquake Rumble, Low and Mid Frequency» | CHallSmith | CC0 1.0 | <https://freesound.org/people/CHallSmith/sounds/870682/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda.ogg` | «R27-28-Big Cold Winter Wind.wav» | craigsmith | CC0 1.0 | <https://freesound.org/people/craigsmith/sounds/481148/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda.ogg` | «whistling wind» | ondrosik | CC0 1.0 | <https://freesound.org/people/ondrosik/sounds/864395/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda.ogg` | «Luggage Drop 3.wav» | stephenbist | CC0 1.0 | <https://freesound.org/people/stephenbist/sounds/434783/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda.ogg` | «Deep Whoosh #6» | Kinoton | CC0 1.0 | <https://freesound.org/people/Kinoton/sounds/558826/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda.ogg` | «18'' Sabian china swell short reversed.wav» | trivialAccapella | CC0 1.0 | <https://freesound.org/people/trivialAccapella/sounds/425463/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda.ogg` | «Low Ice shimmer FX.wav» | B3_Sound | CC0 1.0 | <https://freesound.org/people/B3_Sound/sounds/274542/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda.ogg` | «Ghost Breath.wav» | Argon098 | CC0 1.0 | <https://freesound.org/people/Argon098/sounds/338344/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda.ogg` | «Bass drum (bdrum_roll_short_2.wav)» | sgossner | CC0 1.0 | <https://freesound.org/people/sgossner/sounds/375286/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda.ogg` | «thunder sharp dry crack 2» | cognito perceptu | CC0 1.0 | <https://freesound.org/people/cognito%20perceptu/sounds/721072/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda.ogg` | Síntesis propia (golpe grave y acorde) | Creature Journey | Propia | — | Mezcla |
| `leyenda-n.ogg` | «An Unwavering Heart» (揺れぬ想い), `SEQ_BGM_E_EMOTION` de Pokémon Blanco 2 | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Final de la canción, 9,5 s, tocado con las notas y los instrumentos del juego (`scripts/fetch/tema-n.py`): un 4 % más rápido, con sala suave, entrada creciente y salida suave |
| `leyenda-fuego.ogg` | «Fireball, Woosh, Pass, fast» | julianmateo_ | CC0 1.0 | <https://freesound.org/people/julianmateo_/sounds/522705/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-fuego.ogg` | «Short-Fireball-Woosh.flac» | wjl | CC0 1.0 | <https://freesound.org/people/wjl/sounds/267887/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-fuego.ogg` | «Fireplace_Outside_Fire_3» | SMKoski02 | CC0 1.0 | <https://freesound.org/people/SMKoski02/sounds/868895/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-electrico.ogg` | «Closeup Thunder Strike 01» | loganzsound | CC0 1.0 | <https://freesound.org/people/loganzsound/sounds/840628/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-electrico.ogg` | «S16-18 Tesla coil sparking and humming.wav» | craigsmith | CC0 1.0 | <https://freesound.org/people/craigsmith/sounds/675760/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-hielo.ogg` | «Ice cracking» | timbreknight | CC0 1.0 | <https://freesound.org/people/timbreknight/sounds/342546/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-hielo.ogg` | «Ice, break, crack, squeak, close-up, small, sheet» | Oldome | CC0 1.0 | <https://freesound.org/people/Oldome/sounds/855116/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-hielo.ogg` | «Low Ice shimmer FX.wav» | B3_Sound | CC0 1.0 | <https://freesound.org/people/B3_Sound/sounds/274542/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-hielo.ogg` | «whistling wind» | ondrosik | CC0 1.0 | <https://freesound.org/people/ondrosik/sounds/864395/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-hielo.ogg` | «R27-28-Big Cold Winter Wind.wav» | craigsmith | CC0 1.0 | <https://freesound.org/people/craigsmith/sounds/481148/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-planta.ogg` | «Plant Growing» | IENBA | CC0 1.0 | <https://freesound.org/people/IENBA/sounds/648958/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-planta.ogg` | «Rustling leaves» | Kinoton | CC0 1.0 | <https://freesound.org/people/Kinoton/sounds/347557/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-planta.ogg` | «rope leathery creaking.wav» | vestibule-door | CC0 1.0 | <https://freesound.org/people/vestibule-door/sounds/664929/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-planta.ogg` | «Luggage Drop 3.wav» | stephenbist | CC0 1.0 | <https://freesound.org/people/stephenbist/sounds/434783/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-tierra.ogg` | «Cracking Earthquake (cracking soil, cracking stone)» | uagadugu | CC0 1.0 | <https://freesound.org/people/uagadugu/sounds/222521/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-tierra.ogg` | «Luggage Drop 3.wav» | stephenbist | CC0 1.0 | <https://freesound.org/people/stephenbist/sounds/434783/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-tierra.ogg` | «Rockslide_1.wav» | NinjaSharkStudios | CC0 1.0 | <https://freesound.org/people/NinjaSharkStudios/sounds/608957/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-roca.ogg` | «Stones Falling» | iwanPlays | CC0 1.0 | <https://freesound.org/people/iwanPlays/sounds/567251/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-roca.ogg` | «stone_rock_mono_falling.wav» | EricsSoundschmiede | CC0 1.0 | <https://freesound.org/people/EricsSoundschmiede/sounds/668606/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-roca.ogg` | «Rockslide_1.wav» | NinjaSharkStudios | CC0 1.0 | <https://freesound.org/people/NinjaSharkStudios/sounds/608957/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-roca.ogg` | «Luggage Drop 1.wav» | stephenbist | CC0 1.0 | <https://freesound.org/people/stephenbist/sounds/434781/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-acero.ogg` | «sword drawn.wav» | C-V | CC0 1.0 | <https://freesound.org/people/C-V/sounds/592023/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-acero.ogg` | «E flat Tibetan singing bowl struck» | mttvn | CC0 1.0 | <https://freesound.org/people/mttvn/sounds/535950/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-acero.ogg` | «Tibetan singing bowl 1.wav» | itinerantmonk108 | CC0 1.0 | <https://freesound.org/people/itinerantmonk108/sounds/553049/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-volador.ogg` | «strong wind and little blossom branches» | 37735i6 | CC0 1.0 | <https://freesound.org/people/37735i6/sounds/731722/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-volador.ogg` | «Deep Whoosh #6» | Kinoton | CC0 1.0 | <https://freesound.org/people/Kinoton/sounds/558826/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-volador.ogg` | «R27-28-Big Cold Winter Wind.wav» | craigsmith | CC0 1.0 | <https://freesound.org/people/craigsmith/sounds/481148/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-psiquico.ogg` | «E flat Tibetan singing bowl struck» | mttvn | CC0 1.0 | <https://freesound.org/people/mttvn/sounds/535950/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-psiquico.ogg` | «Tibetan singing bowl 1.wav» | itinerantmonk108 | CC0 1.0 | <https://freesound.org/people/itinerantmonk108/sounds/553049/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-psiquico.ogg` | «Cb harmonics tremolo» | NikoletB | CC0 1.0 | <https://freesound.org/people/NikoletB/sounds/846668/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-psiquico.ogg` | «20'' ping ride swell reversed.wav» | trivialAccapella | CC0 1.0 | <https://freesound.org/people/trivialAccapella/sounds/425457/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-psiquico.ogg` | Síntesis propia (acorde suave) | Creature Journey | Propia | — | Mezcla |
| `leyenda-fantasma.ogg` | «Ghost Breath.wav» | Argon098 | CC0 1.0 | <https://freesound.org/people/Argon098/sounds/338344/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-fantasma.ogg` | «Spirit-Breath1.aif» | timgormly | CC0 1.0 | <https://freesound.org/people/timgormly/sounds/152721/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-fantasma.ogg` | «Ghostbreath1.wav» | slugzilla | CC0 1.0 | <https://freesound.org/people/slugzilla/sounds/121584/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-fantasma.ogg` | «Spooky Wind» | oneOddEgg | CC0 1.0 | <https://freesound.org/people/oneOddEgg/sounds/395374/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-siniestro.ogg` | «End Or Beginning_Processed Gong» | cabled_mess | CC0 1.0 | <https://freesound.org/people/cabled_mess/sounds/372008/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-siniestro.ogg` | «18'' Sabian china swell short reversed.wav» | trivialAccapella | CC0 1.0 | <https://freesound.org/people/trivialAccapella/sounds/425463/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-siniestro.ogg` | «Earthquake Rumble, Low and Mid Frequency» | CHallSmith | CC0 1.0 | <https://freesound.org/people/CHallSmith/sounds/870682/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-siniestro.ogg` | Síntesis propia (acorde suave) | Creature Journey | Propia | — | Mezcla |
| `leyenda-dragon.ogg` | «Dragon growl.wav» | Antimsounds | CC0 1.0 | <https://freesound.org/people/Antimsounds/sounds/556048/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-dragon.ogg` | «Beast 9» | NearTheAtmoshphere | CC0 1.0 | <https://freesound.org/people/NearTheAtmoshphere/sounds/676482/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-dragon.ogg` | «Earthquake Rumble, Low and Mid Frequency» | CHallSmith | CC0 1.0 | <https://freesound.org/people/CHallSmith/sounds/870682/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-dragon.ogg` | «50 RPG sound effects», `OGG/knifeSlice.ogg` | Kenney | CC0 1.0 | <https://opengameart.org/content/50-rpg-sound-effects> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-dragon.ogg` | «Deep Whoosh #6» | Kinoton | CC0 1.0 | <https://freesound.org/people/Kinoton/sounds/558826/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-dragon.ogg` | «Luggage Drop 1.wav» | stephenbist | CC0 1.0 | <https://freesound.org/people/stephenbist/sounds/434781/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-agua.ogg` | «surge_breakers_starke_Brandung1.wav» | TommyNF | CC0 1.0 | <https://freesound.org/people/TommyNF/sounds/380646/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-agua.ogg` | «Bubbles.wav» | joeboarder14 | CC0 1.0 | <https://freesound.org/people/joeboarder14/sounds/412619/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-agua.ogg` | «Deep Whoosh #6» | Kinoton | CC0 1.0 | <https://freesound.org/people/Kinoton/sounds/558826/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-lucha.ogg` | «BodyHit1.wav» | Shakedown_M | CC0 1.0 | <https://freesound.org/people/Shakedown_M/sounds/685204/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-lucha.ogg` | «Luggage Drop 3.wav» | stephenbist | CC0 1.0 | <https://freesound.org/people/stephenbist/sounds/434783/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-lucha.ogg` | «Bass drum (bdrum_roll_short_2.wav)» | sgossner | CC0 1.0 | <https://freesound.org/people/sgossner/sounds/375286/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-lucha.ogg` | «Deep Whoosh #6» | Kinoton | CC0 1.0 | <https://freesound.org/people/Kinoton/sounds/558826/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-bicho.ogg` | «In the bee box1 - swarm of bees_stereo» | Nordliecht | CC0 1.0 | <https://freesound.org/people/Nordliecht/sounds/817925/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-bicho.ogg` | «Large bird wing flutter.wav» | anebulafont | CC0 1.0 | <https://freesound.org/people/anebulafont/sounds/651753/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-bicho.ogg` | «Insect wings» | onehugeeye | CC0 1.0 | <https://freesound.org/people/onehugeeye/sounds/511326/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-bicho.ogg` | «Butterfly Wings Fluttering 1.wav» | FunWithSound | CC0 1.0 | <https://freesound.org/people/FunWithSound/sounds/402781/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-normal.ogg` | «Whoosh (Clothing Drag)» | JonasTisell | CC0 1.0 | <https://freesound.org/people/JonasTisell/sounds/496188/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-normal.ogg` | «50 RPG sound effects», `OGG/cloth4.ogg` | Kenney | CC0 1.0 | <https://opengameart.org/content/50-rpg-sound-effects> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-normal.ogg` | «Deep Whoosh #6» | Kinoton | CC0 1.0 | <https://freesound.org/people/Kinoton/sounds/558826/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-normal.ogg` | «50 RPG sound effects», `OGG/cloth2.ogg` | Kenney | CC0 1.0 | <https://opengameart.org/content/50-rpg-sound-effects> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-normal.ogg` | «Looping Gentle Wind Ambience on an Open Desert Plain.wav» | dhallcomposer | CC0 1.0 | <https://freesound.org/people/dhallcomposer/sounds/697217/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-veneno.ogg` | «Bubbles.wav» | joeboarder14 | CC0 1.0 | <https://freesound.org/people/joeboarder14/sounds/412619/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-veneno.ogg` | «Bubbling2.wav» | romulofs | CC0 1.0 | <https://freesound.org/people/romulofs/sounds/127539/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-veneno.ogg` | «boilingtomatosauce.wav» | leftovertunacasserole | CC0 1.0 | <https://freesound.org/people/leftovertunacasserole/sounds/610255/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-rafaga.ogg` | «Swoosh 06» | LimitlessDrones | CC0 1.0 | <https://freesound.org/people/LimitlessDrones/sounds/733938/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-rafaga.ogg` | «Deep Whoosh #6» | Kinoton | CC0 1.0 | <https://freesound.org/people/Kinoton/sounds/558826/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-rafaga.ogg` | «R27-28-Big Cold Winter Wind.wav» | craigsmith | CC0 1.0 | <https://freesound.org/people/craigsmith/sounds/481148/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-rafaga.ogg` | «Hard Swing 1» | magnuswaker | CC0 1.0 | <https://freesound.org/people/magnuswaker/sounds/523230/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-fusion.ogg` | «Dark Energy Build Up» | Qvantor | CC0 1.0 | <https://freesound.org/people/Qvantor/sounds/886827/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-fusion.ogg` | «18'' Sabian china swell short reversed.wav» | trivialAccapella | CC0 1.0 | <https://freesound.org/people/trivialAccapella/sounds/425463/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-fusion.ogg` | «Ghost Breath.wav» | Argon098 | CC0 1.0 | <https://freesound.org/people/Argon098/sounds/338344/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-fusion.ogg` | «Deep Whoosh #6» | Kinoton | CC0 1.0 | <https://freesound.org/people/Kinoton/sounds/558826/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-fusion.ogg` | «Luggage Drop 3.wav» | stephenbist | CC0 1.0 | <https://freesound.org/people/stephenbist/sounds/434783/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-fusion.ogg` | «E flat Tibetan singing bowl struck» | mttvn | CC0 1.0 | <https://freesound.org/people/mttvn/sounds/535950/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-fusion.ogg` | «Low Ice shimmer FX.wav» | B3_Sound | CC0 1.0 | <https://freesound.org/people/B3_Sound/sounds/274542/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-fusion.ogg` | Síntesis propia (golpe grave) | Creature Journey | Propia | — | Mezcla |
| `leyenda-luna.ogg` | «Glass Harp - Singing Vibration» | Vrymaa | CC0 1.0 | <https://freesound.org/people/Vrymaa/sounds/797583/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-luna.ogg` | «Magic Shimmer Swell» | Qvantor | CC0 1.0 | <https://freesound.org/people/Qvantor/sounds/880769/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-luna.ogg` | «E flat Tibetan singing bowl struck» | mttvn | CC0 1.0 | <https://freesound.org/people/mttvn/sounds/535950/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-luna.ogg` | «Looping Gentle Wind Ambience on an Open Desert Plain.wav» | dhallcomposer | CC0 1.0 | <https://freesound.org/people/dhallcomposer/sounds/697217/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-luna.ogg` | Síntesis propia (acorde suave) | Creature Journey | Propia | — | Mezcla |
| `leyenda-estatua.ogg` | «Earthquake Rumble, Low and Mid Frequency» | CHallSmith | CC0 1.0 | <https://freesound.org/people/CHallSmith/sounds/870682/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-estatua.ogg` | «Heavy stone door opens 2» | PostProdDog | CC0 1.0 | <https://freesound.org/people/PostProdDog/sounds/578491/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-estatua.ogg` | «Rockslide_1.wav» | NinjaSharkStudios | CC0 1.0 | <https://freesound.org/people/NinjaSharkStudios/sounds/608957/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-estatua.ogg` | «Concrete SMASH 2» | magnuswaker | CC0 1.0 | <https://freesound.org/people/magnuswaker/sounds/522099/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-estatua.ogg` | «Concrete Breaks Several Denoised» | loganzsound | CC0 1.0 | <https://freesound.org/people/loganzsound/sounds/843339/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-estatua.ogg` | «Stones Falling» | iwanPlays | CC0 1.0 | <https://freesound.org/people/iwanPlays/sounds/567251/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-estatua.ogg` | «Luggage Drop 3.wav» | stephenbist | CC0 1.0 | <https://freesound.org/people/stephenbist/sounds/434783/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-volcan.ogg` | «Earthquake Rumble, Low and Mid Frequency» | CHallSmith | CC0 1.0 | <https://freesound.org/people/CHallSmith/sounds/870682/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-volcan.ogg` | «661147__felixblume__volcano-mount-yasur-tanna-island-short» | pwigger0029 | CC0 1.0 | <https://freesound.org/people/pwigger0029/sounds/710561/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-volcan.ogg` | «thunder sharp dry crack 2» | cognito perceptu | CC0 1.0 | <https://freesound.org/people/cognito%20perceptu/sounds/721072/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-volcan.ogg` | «Luggage Drop 3.wav» | stephenbist | CC0 1.0 | <https://freesound.org/people/stephenbist/sounds/434783/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-volcan.ogg` | «Fireplace_Outside_Fire_3» | SMKoski02 | CC0 1.0 | <https://freesound.org/people/SMKoski02/sounds/868895/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-volcan.ogg` | «LavaSound» | Rickplayer | CC0 1.0 | <https://freesound.org/people/Rickplayer/sounds/531699/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-volcan.ogg` | «Rockslide_1.wav» | NinjaSharkStudios | CC0 1.0 | <https://freesound.org/people/NinjaSharkStudios/sounds/608957/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-volcan.ogg` | Síntesis propia (golpe grave) | Creature Journey | Propia | — | Mezcla |
| `leyenda-templo.ogg` | «Heavy stone door opens 2» | PostProdDog | CC0 1.0 | <https://freesound.org/people/PostProdDog/sounds/578491/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-templo.ogg` | «Luggage Drop 3.wav» | stephenbist | CC0 1.0 | <https://freesound.org/people/stephenbist/sounds/434783/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-templo.ogg` | «Concrete Breaks Several Denoised» | loganzsound | CC0 1.0 | <https://freesound.org/people/loganzsound/sounds/843339/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-templo.ogg` | «sandfall5.wav» | Wagna | CC0 1.0 | <https://freesound.org/people/Wagna/sounds/326304/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-templo.ogg` | «pouring sand and salt 2.mp3» | mariethompson | CC0 1.0 | <https://freesound.org/people/mariethompson/sounds/516920/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-templo.ogg` | «Earthquake Rumble, Low and Mid Frequency» | CHallSmith | CC0 1.0 | <https://freesound.org/people/CHallSmith/sounds/870682/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-templo.ogg` | Síntesis propia (golpe grave) | Creature Journey | Propia | — | Mezcla |
| `lugar-bosque.ogg` | «forest with woodpecker» | bruno.auzet | CC0 1.0 | <https://freesound.org/people/bruno.auzet/sounds/632005/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-bosque.ogg` | «silent windy pine forest.wav» | bruno.auzet | CC0 1.0 | <https://freesound.org/people/bruno.auzet/sounds/670307/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-cueva.ogg` | «Earthquake Rumble, Low and Mid Frequency» | CHallSmith | CC0 1.0 | <https://freesound.org/people/CHallSmith/sounds/870682/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-cueva.ogg` | «wind4.wav» | HYPERBLOODHELL | CC0 1.0 | <https://freesound.org/people/HYPERBLOODHELL/sounds/693461/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-cueva.ogg` | «Droplets in a cave» | iampagan | CC0 1.0 | <https://freesound.org/people/iampagan/sounds/177031/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-cueva.ogg` | «drops in a cave.mp3» | METKIR | CC0 1.0 | <https://freesound.org/people/METKIR/sounds/663021/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-hielo.ogg` | «whistling wind» | ondrosik | CC0 1.0 | <https://freesound.org/people/ondrosik/sounds/864395/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-hielo.ogg` | «R27-28-Big Cold Winter Wind.wav» | craigsmith | CC0 1.0 | <https://freesound.org/people/craigsmith/sounds/481148/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-hielo.ogg` | «Mountain cabin wind» | HenKonen | CC0 1.0 | <https://freesound.org/people/HenKonen/sounds/797666/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-hielo.ogg` | «Low Ice shimmer FX.wav» | B3_Sound | CC0 1.0 | <https://freesound.org/people/B3_Sound/sounds/274542/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-hielo.ogg` | «Ice cracking» | timbreknight | CC0 1.0 | <https://freesound.org/people/timbreknight/sounds/342546/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-mar.ogg` | «surge_breakers_starke_Brandung1.wav» | TommyNF | CC0 1.0 | <https://freesound.org/people/TommyNF/sounds/380646/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-mar.ogg` | «Looping Gentle Wind Ambience on an Open Desert Plain.wav» | dhallcomposer | CC0 1.0 | <https://freesound.org/people/dhallcomposer/sounds/697217/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-desierto.ogg` | «Looping Gentle Wind Ambience on an Open Desert Plain.wav» | dhallcomposer | CC0 1.0 | <https://freesound.org/people/dhallcomposer/sounds/697217/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-desierto.ogg` | «R27-28-Big Cold Winter Wind.wav» | craigsmith | CC0 1.0 | <https://freesound.org/people/craigsmith/sounds/481148/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-desierto.ogg` | «sandfall5.wav» | Wagna | CC0 1.0 | <https://freesound.org/people/Wagna/sounds/326304/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-tormenta.ogg` | «R30-25a-Steady Heavy Rain.wav» | craigsmith | CC0 1.0 | <https://freesound.org/people/craigsmith/sounds/486272/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-tormenta.ogg` | «Steady rain with thunder.mp3» | m_marek | CC0 1.0 | <https://freesound.org/people/m_marek/sounds/515093/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-tormenta.ogg` | «Howling winter storm ambient sounds» | DBlover | CC0 1.0 | <https://freesound.org/people/DBlover/sounds/505999/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-tormenta.ogg` | «thunder sharp dry crack 2» | cognito perceptu | CC0 1.0 | <https://freesound.org/people/cognito%20perceptu/sounds/721072/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-ruinas.ogg` | «Earthquake Rumble, Low and Mid Frequency» | CHallSmith | CC0 1.0 | <https://freesound.org/people/CHallSmith/sounds/870682/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-ruinas.ogg` | «wind4.wav» | HYPERBLOODHELL | CC0 1.0 | <https://freesound.org/people/HYPERBLOODHELL/sounds/693461/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-ruinas.ogg` | «Heavy stone door opens 2» | PostProdDog | CC0 1.0 | <https://freesound.org/people/PostProdDog/sounds/578491/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-ruinas.ogg` | «E flat Tibetan singing bowl struck» | mttvn | CC0 1.0 | <https://freesound.org/people/mttvn/sounds/535950/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-ruinas.ogg` | Síntesis propia (acorde suave) | Creature Journey | Propia | — | Mezcla |
| `lugar-viento.ogg` | «R27-28-Big Cold Winter Wind.wav» | craigsmith | CC0 1.0 | <https://freesound.org/people/craigsmith/sounds/481148/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-viento.ogg` | «strong wind and little blossom branches» | 37735i6 | CC0 1.0 | <https://freesound.org/people/37735i6/sounds/731722/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-viento.ogg` | «whistling wind» | ondrosik | CC0 1.0 | <https://freesound.org/people/ondrosik/sounds/864395/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-viento.ogg` | «Howling winter storm ambient sounds» | DBlover | CC0 1.0 | <https://freesound.org/people/DBlover/sounds/505999/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-grieta.ogg` | «Ice cracking» | timbreknight | CC0 1.0 | <https://freesound.org/people/timbreknight/sounds/342546/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-grieta.ogg` | «Ice, break, crack, squeak, close-up, small, sheet» | Oldome | CC0 1.0 | <https://freesound.org/people/Oldome/sounds/855116/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-grieta.ogg` | «Freeze» | lori.mortimer | CC0 1.0 | <https://freesound.org/people/lori.mortimer/sounds/723875/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-grieta.ogg` | «Car windshield crack» | Sanderboah | CC0 1.0 | <https://freesound.org/people/Sanderboah/sounds/806423/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-grieta.ogg` | «Low Ice shimmer FX.wav» | B3_Sound | CC0 1.0 | <https://freesound.org/people/B3_Sound/sounds/274542/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-grieta.ogg` | «Luggage Drop 3.wav» | stephenbist | CC0 1.0 | <https://freesound.org/people/stephenbist/sounds/434783/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-espada.ogg` | «Sword Unsheathe» | SecureSubset | CC0 1.0 | <https://freesound.org/people/SecureSubset/sounds/788532/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-espada.ogg` | «sword drawn.wav» | C-V | CC0 1.0 | <https://freesound.org/people/C-V/sounds/592023/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-espada.ogg` | «Sword draw unsheathe» | SamsterBirdies | CC0 1.0 | <https://freesound.org/people/SamsterBirdies/sounds/581594/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-espada.ogg` | «E flat Tibetan singing bowl struck» | mttvn | CC0 1.0 | <https://freesound.org/people/mttvn/sounds/535950/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-brote.ogg` | «Cracking Earthquake (cracking soil, cracking stone)» | uagadugu | CC0 1.0 | <https://freesound.org/people/uagadugu/sounds/222521/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-brote.ogg` | «Luggage Drop 3.wav» | stephenbist | CC0 1.0 | <https://freesound.org/people/stephenbist/sounds/434783/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-brote.ogg` | «Plant Growing» | IENBA | CC0 1.0 | <https://freesound.org/people/IENBA/sounds/648958/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-brote.ogg` | «rope leathery creaking.wav» | vestibule-door | CC0 1.0 | <https://freesound.org/people/vestibule-door/sounds/664929/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-brote.ogg` | «Rustling leaves» | Kinoton | CC0 1.0 | <https://freesound.org/people/Kinoton/sounds/347557/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-ola.ogg` | «surge_breakers_starke_Brandung1.wav» | TommyNF | CC0 1.0 | <https://freesound.org/people/TommyNF/sounds/380646/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-ola.ogg` | «Bubbles.wav» | joeboarder14 | CC0 1.0 | <https://freesound.org/people/joeboarder14/sounds/412619/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-ola.ogg` | «Big Water Splash» | qubodup | CC0 1.0 | <https://freesound.org/people/qubodup/sounds/442773/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-ola.ogg` | «Water Splosh» | benj500 | CC0 1.0 | <https://freesound.org/people/benj500/sounds/545823/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-ola.ogg` | «Deep Whoosh #6» | Kinoton | CC0 1.0 | <https://freesound.org/people/Kinoton/sounds/558826/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-aleteo.ogg` | «wings» | amberbeata | CC0 1.0 | <https://freesound.org/people/amberbeata/sounds/837042/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-aleteo.ogg` | «Large bird wing flutter.wav» | anebulafont | CC0 1.0 | <https://freesound.org/people/anebulafont/sounds/651753/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-aleteo.ogg` | «Deep Whoosh #6» | Kinoton | CC0 1.0 | <https://freesound.org/people/Kinoton/sounds/558826/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-sello.ogg` | Síntesis propia (notas de piedra y zumbido) | Creature Journey | Propia | — | Mezcla |
| `leyenda-campana.ogg` | «Montbell (Bonshō) von Japan» | Vurca | CC0 1.0 | <https://freesound.org/people/Vurca/sounds/397352/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-campana.ogg` | «E flat Tibetan singing bowl struck» | mttvn | CC0 1.0 | <https://freesound.org/people/mttvn/sounds/535950/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-ramas.ogg` | «Bush Rubbing Movement» | EminYILDIRIM | CC0 1.0 | <https://freesound.org/people/EminYILDIRIM/sounds/594774/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-ramas.ogg` | «SFXbushes-Ext_Rustling through bushes_Kaylin_OwSfx» | KaylinSchafer | CC0 1.0 | <https://freesound.org/people/KaylinSchafer/sounds/707979/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-ramas.ogg` | «Rustling leaves» | Kinoton | CC0 1.0 | <https://freesound.org/people/Kinoton/sounds/347557/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-ramas.ogg` | «few small branches snapping, close up, high frequency,H6.wav» | Bini_trns | CC0 1.0 | <https://freesound.org/people/Bini_trns/sounds/354103/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-ramas.ogg` | «Branch Crack» | lukabea | CC0 1.0 | <https://freesound.org/people/lukabea/sounds/660471/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-ramas.ogg` | «rope leathery creaking.wav» | vestibule-door | CC0 1.0 | <https://freesound.org/people/vestibule-door/sounds/664929/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-plasma.ogg` | Síntesis propia (`scripts/fetch/sonido-plasma.py`: tormenta, carga y disparo) | Creature Journey | Propia | — | Mezcla |
| `leyenda-plasma-2.ogg` | Síntesis propia (`scripts/fetch/sonido-plasma.py`: tajo y presentación) | Creature Journey | Propia | — | Mezcla |
| `leyenda-acromo.ogg` | Síntesis propia (`scripts/fetch/sonido-acromo.py`: latido, análisis, maquinaria y subida) | Creature Journey | Propia | — | Mezcla |
| `leyenda-acromo-2.ogg` | Síntesis propia (`scripts/fetch/sonido-acromo.py`: destello, golpe y encaje de Klinklang) | Creature Journey | Propia | — | Mezcla |
| `leyenda-ene.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_SW_D_N_ROOM` (la habitación de N) y `SEQ_BGM_E_NEW_G_CIS` (Ghechis) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Dos compases y un compás y medio, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-n.py`): enlazados y con sala suave |
| `leyenda-ene-2.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_E_N_SWAN` (los encuentros con N) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Cinco compases, igual, con el tempo ajustado a la escena (`scripts/fetch/sonido-n.py`) |
| `leyenda-ene-4.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_SWAN_N` (el combate contra N) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Sus primeros cinco segundos, igual (`scripts/fetch/sonido-n.py`) |
| `leyenda-ene-3.ogg` | Síntesis propia (`scripts/fetch/sonido-n.py`: golpes, aire y brillos de la entrada) | Creature Journey | Propia | — | Mezcla |
| `leyenda-ene-5.ogg` | Síntesis propia (`scripts/fetch/sonido-n.py`: golpes, aire y brillos de la entrada) | Creature Journey | Propia | — | Mezcla |
| `leyenda-torneo.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_GYMLEADER` (los líderes de gimnasio) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-torneo-bel.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_RIVAL` (Cheren y Bel, los rivales) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-torneo-matis.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_HUE` (Matís) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-torneo-acromo.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_ACHROMA` (Acromo) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-torneo-kanto.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_RG_LEADER` (los líderes de Kanto) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-torneo-johto.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_GS_LEADER` (los líderes de Johto) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-torneo-hoenn.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_RS_LEADER` (los líderes de Hoenn) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-torneo-sinnoh.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_DP_LEADER` (los líderes de Sinnoh) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-torneo-azul.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_RG_CHAMP` (Azul) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-torneo-lance.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_GS_CHAMP` (Lance y Rojo) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-torneo-maximo.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_RS_CHAMP` (Máximo y Plubio) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-torneo-cintia.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_E_SHIRONA` (Cintia, su tema de piano) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-torneo-mirto.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_CHAMP` (Mirto) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-liga.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_SHITENNO` (el Alto Mando) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-liga-mirto.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_CHAMP` (Mirto, el Campeón) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-liga-iris.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_IRIS` (Iris, la Campeona) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-liga-gimnasio.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_GYMLEADER` (los líderes de gimnasio) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-liga-ghechis.ogg` | Música de Pokémon Blanco 2: `SEQ_BGM_VS_NEW_G_CIS` (Ghechis) | Nintendo, Creatures y GAME FREAK | © Nintendo, Creatures y GAME FREAK. No es CC0 | — | Unos compases, tocados con las notas y los instrumentos del juego (`scripts/fetch/sonido-torneo.py`) |
| `leyenda-torneo-2.ogg` | Síntesis propia (`scripts/fetch/sonido-torneo.py`: el público, los pasos, los golpes y la verja) | Creature Journey | Propia | — | Mezcla |
| `leyenda-matis.ogg` | Síntesis propia (`scripts/fetch/sonido-matis.py`: recuerdo, carrera y rabia) | Creature Journey | Propia | — | Mezcla |
| `leyenda-matis-2.ogg` | Síntesis propia (`scripts/fetch/sonido-matis.py`: brillo y presentación) | Creature Journey | Propia | — | Mezcla |
| `leyenda-maquina.ogg` | Síntesis propia (zumbido y notas) | Creature Journey | Propia | — | Mezcla |
| `leyenda-orbe.ogg` | «Dark Energy Build Up» | Qvantor | CC0 1.0 | <https://freesound.org/people/Qvantor/sounds/886827/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-orbe.ogg` | «18'' Sabian china swell short reversed.wav» | trivialAccapella | CC0 1.0 | <https://freesound.org/people/trivialAccapella/sounds/425463/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-orbe.ogg` | «Ghost Breath.wav» | Argon098 | CC0 1.0 | <https://freesound.org/people/Argon098/sounds/338344/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-orbe.ogg` | «Deep Whoosh #6» | Kinoton | CC0 1.0 | <https://freesound.org/people/Kinoton/sounds/558826/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-orbe.ogg` | «Dragon growl.wav» | Antimsounds | CC0 1.0 | <https://freesound.org/people/Antimsounds/sounds/556048/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-orbe.ogg` | «E flat Tibetan singing bowl struck» | mttvn | CC0 1.0 | <https://freesound.org/people/mttvn/sounds/535950/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-orbe.ogg` | «Low Ice shimmer FX.wav» | B3_Sound | CC0 1.0 | <https://freesound.org/people/B3_Sound/sounds/274542/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-orbe.ogg` | Síntesis propia (golpe grave, acorde y campanitas) | Creature Journey | Propia | — | Mezcla |
| `leyenda-coloso.ogg` | «Luggage Drop 3.wav» | stephenbist | CC0 1.0 | <https://freesound.org/people/stephenbist/sounds/434783/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-coloso.ogg` | «Concrete Breaks Several Denoised» | loganzsound | CC0 1.0 | <https://freesound.org/people/loganzsound/sounds/843339/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-coloso.ogg` | «Earthquake Rumble, Low and Mid Frequency» | CHallSmith | CC0 1.0 | <https://freesound.org/people/CHallSmith/sounds/870682/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-coloso.ogg` | «Heavy stone door opens 2» | PostProdDog | CC0 1.0 | <https://freesound.org/people/PostProdDog/sounds/578491/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-coloso.ogg` | Síntesis propia (golpes graves, notas de piedra y acorde) | Creature Journey | Propia | — | Mezcla |
| `lugar-fondo.ogg` | «surge_breakers_starke_Brandung1.wav» | TommyNF | CC0 1.0 | <https://freesound.org/people/TommyNF/sounds/380646/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-fondo.ogg` | «Earthquake Rumble, Low and Mid Frequency» | CHallSmith | CC0 1.0 | <https://freesound.org/people/CHallSmith/sounds/870682/> | Recorte, filtro, tono, sala y mezcla |
| `lugar-fondo.ogg` | Síntesis propia (burbujas y acorde grave) | Creature Journey | Propia | — | Mezcla |
| `leyenda-hojas.ogg` | «Bush Rubbing Movement» | EminYILDIRIM | CC0 1.0 | <https://freesound.org/people/EminYILDIRIM/sounds/594774/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-hojas.ogg` | «SFXbushes-Ext_Rustling through bushes_Kaylin_OwSfx» | KaylinSchafer | CC0 1.0 | <https://freesound.org/people/KaylinSchafer/sounds/707979/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-hojas.ogg` | «Rustling leaves» | Kinoton | CC0 1.0 | <https://freesound.org/people/Kinoton/sounds/347557/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-hojas.ogg` | «rope leathery creaking.wav» | vestibule-door | CC0 1.0 | <https://freesound.org/people/vestibule-door/sounds/664929/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-hojas.ogg` | Síntesis propia (campanita y acorde) | Creature Journey | Propia | — | Mezcla |
| `leyenda-calor.ogg` | «Fireplace_Outside_Fire_3» | SMKoski02 | CC0 1.0 | <https://freesound.org/people/SMKoski02/sounds/868895/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-calor.ogg` | «Fireball, Woosh, Pass, fast» | julianmateo_ | CC0 1.0 | <https://freesound.org/people/julianmateo_/sounds/522705/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-calor.ogg` | «Short-Fireball-Woosh.flac» | wjl | CC0 1.0 | <https://freesound.org/people/wjl/sounds/267887/> | Recorte, filtro, tono, sala y mezcla |
| `leyenda-calor.ogg` | «Deep Whoosh #6» | Kinoton | CC0 1.0 | <https://freesound.org/people/Kinoton/sounds/558826/> | Recorte, filtro, tono, sala y mezcla |

## Gritos

Los gritos de `gritos/` son los de los propios juegos, tal como los reúne **PokeAPI/cries** (carpeta `legacy`): <https://github.com/PokeAPI/cries>. **No son CC0**: pertenecen a Nintendo, Creatures y GAME FREAK, igual que los dibujos de los Pokémon. La app solo les baja el volumen y los suaviza al tocarlos.
