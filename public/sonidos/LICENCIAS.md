# Procedencia y licencia de los sonidos

Los sonidos parten de grabaciones con licencia **CC0 1.0** (dominio público, <https://creativecommons.org/publicdomain/zero/1.0/>), que se pueden usar, modificar y redistribuir sin obligación de citar, o se han sintetizado para Creature Journey, sin material de terceros.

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
