# Mario Golf (Nintendo 64) — Traducción al castellano

[![Invítame a un café en Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/johanderohan)

Ficha del proyecto, capturas y más traducciones al castellano en **[Parches en Castellano](https://parchesencastellano.com/traducciones/nintendo-64/mario-golf-64)**.

Traducción al **castellano de España** de *Mario Golf* (Nintendo 64, Nintendo / Camelot, 1999), desde el inglés de la edición estadounidense.
Se distribuye como **parche XDELTA**; necesitas tu propia copia del juego.

## Estado

Versión **[v1.2 — Palos, rótulos y personajes opcionales](https://github.com/johanderohan/mario-golf-64-traduccion-es/releases/tag/v1.2)**, disponible **en revisión**.

- Banco de **500 entradas** de mensajes, menús, reglas, nombres y torneos: 476 modificadas y 24 conservadas (nombres, tecnicismos, «No», símbolos o datos técnicos).
- Créditos: 138 entradas revisadas, **31 cargos y rótulos traducidos**, con personas y empresas conservadas.
- **92 cadenas o formatos ASCII** adaptados, incluidos Minigolf, estadísticas, guardar, puestos y marcadores.
- **153 recursos gráficos** traducidos, contando sus variantes y fases: menús activos/inactivos, controles, opciones, monedas, resultados y HUD.
- Tildes, eñes y signos de apertura añadidos a las fuentes del juego. Se mantienen las unidades y reglas originales.

### Comprobaciones y límites

En la v1.1 se han visto en emulador, desde arranque en frío, la tarjeta de personaje con «Recto», el rótulo «Hoyo N» al presentar cada hoyo y la ficha de la bola tras un golpe («CALLE», «FALTAN»). Las cabeceras de la pantalla de clasificación y el nombre «Bebé Mario» en ella solo están comprobados en los archivos, no en pantalla.

Se han recorrido desde partida nueva el menú principal, las siete selecciones de modo de un jugador, Opciones, Récords, ayudas, selección de Minigolf e inicio de Torneo. Se han revisado los controles dibujados, párrafos de ayuda largos, el contador del siguiente campo y letras acentuadas. El guardado y la carga se comprobaron en un proceso nuevo con memoria aislada: al reanudar el hoyo vuelve a su inicio, igual que el original.

La construcción parte del original intacto, conserva los límites de memoria conocidos y relee el binario final para auditar bancos, formatos, fuentes, recursos, punteros y checksum. El parche se reaplica sobre el original y produce exactamente la candidata.

**Quedan pendientes** una partida completa, pruebas completas de los modos de 2 a 4 jugadores, créditos en su recorrido normal, Transfer Pak con Game Boy y consola/flashcart u otros emuladores. La fuente alternativa y los avisos de conexión de Game Boy tienen revisión estática; no se ha ensayado la comunicación. La traducción y la QA están asistidas por IA, **sin revisión humana independiente**.

Se conservan voces y logotipo, nombres propios y tecnicismos habituales del golf, como *drive*, *dormie*, *putt*, *green*, *draw* y *fade*. Algunas estadísticas y nombres usan formas cortas para caber en sus campos, como «G. reg.», «Salv. bún.» y «Castillo Peach». No se ha convertido la distancia a metros ni alterado la física.

## Cómo aplicar el parche

1. Descarga **Mario.Golf.N64.ES.v1.2.xdelta** de [Releases](https://github.com/johanderohan/mario-golf-64-traduccion-es/releases/tag/v1.2).
2. Usa la ROM **USA, revisión 0, en formato .z64 (big-endian)**. Comprueba antes:

   | Original | Valor |
   |---|---|
   | Archivo | `Mario Golf (USA).z64` |
   | Tamaño | 33.554.432 bytes (32 MiB) |
   | MD5 | `903e6929666531d72d05d1e4c522e305` |
   | SHA-256 | `871134c893d5d671ef90c88dfbe98fb20fa20853b3370936a1d09aee6de1beae` |

   Si tu copia es .n64 o .v64, conviértela a .z64 y comprueba de nuevo la huella.
3. Aplica con [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher/releases) o con xdelta3:

   ```bash
   xdelta3 -d -s "Mario Golf (USA).z64" Mario.Golf.N64.ES.v1.2.xdelta "Mario Golf (ES).z64"
   ```

4. Comprueba el resultado: **33.554.432 bytes**, MD5 **`e0d29fb2463fe54e37ada6e7020b13c7`**.
5. Carga el resultado. Si el emulador pide el tipo de guardado, selecciona **SRAM de 32 KiB (256 Kbit)**. La cabecera incluye esa indicación para los emuladores que la reconocen.

Cada versión se aplica sobre la **ROM USA original**, nunca sobre otra traducción ni sobre el parche anterior.

SHA-256 del parche: `e1cd2f27bc4c7dba5ec88dac6bc8febe1fcbc2e2de1c94ea510e4d8440286b08`.

## Cambios de v1.2

- Maderas M1, M3 y M4 y hierros H2 a H9 en el indicador de palo y en los carretes.
- Trece rótulos grandes traducidos. Se mantienen los pies («ft»).
- Desbloqueo opcional de Joe, Sherry, Azalea y Kid sin Transfer Pak.

Aplica el XDELTA a la ROM USA original, revisión 0 en formato .z64. El resultado normal tiene MD5 `e0d29fb2463fe54e37ada6e7020b13c7`.

### Personajes de Game Boy Color

El XDELTA conserva el desbloqueo original. Para activar los cuatro personajes, descarga también Mario.Golf.GBC.html y el [IPS de gallaux](https://github.com/gallaux/NintendoRomHacks/blob/c52b92bdbe4a2f521267865dcc44dde128336bf0/N64/Mario%20Golf%20%28USA%29%20-%20GBC%20characters%20unlocked.ips) con «Download raw file». Abre el HTML en tu navegador y selecciona la ROM ya traducida (1.1 o 1.2) y el IPS. Guarda la nueva copia por separado y haz una copia de seguridad de tu partida. No apliques el IPS directamente porque sustituye la suma de comprobación de la traducción.

La herramienta procesa los archivos localmente. El IPS pertenece a gallaux y no se incluye aquí. Probado con ParaLLEl N64, sin probar en consola ni con Transfer Pak real.

- SHA-256 del XDELTA `e1cd2f27bc4c7dba5ec88dac6bc8febe1fcbc2e2de1c94ea510e4d8440286b08`
- SHA-256 del HTML `1ff01451c37484bb39c7f9dbbe97e0f274ec14d260c46036dc8bb73dde9d0227`

## Cambios de v1.1

Correcciones a raíz de los comentarios de Don Yevon:

- La ficha de la bola ya no sale en inglés: CALLE, ANTEGREEN, GREEN, ROUGH ALTO, SEMI-ROUGH, BÚNKER, FUERA y OBSTÁC. DE AGUA; la distancia restante dice «FALTAN».
- «Hole N» pasa a «Hoyo N» al presentar el hoyo.
- Tipos de golpe: «Recto» con el degradado del original, y Draw y Fade recuperan su gráfico original (la «F» salía cortada).
- «Bebé Mario» en el nombre de la clasificación y de las listas de rivales; «FALLA Y PIERDE» y «DRIVE MÁS LARGO»; cabeceras de la clasificación ajustadas para que no se recorten.
- Sin cambiar todavía: nomenclatura de palos (M1/H2), rótulos grandes en inglés (NICE SHOT!…) y la unidad «ft.».

## Cambios de v1.0

Primera publicación: menús, ayudas, reglas, estadísticas, controles y marcador de Mario Golf de Nintendo 64 en castellano.
Incluye fuentes con caracteres españoles, revisión de campos de texto, guardado comprobado y 118 recursos gráficos adaptados.

## Créditos y referencias

Proyecto de **johanderohan**, con traducción, herramientas y revisión asistidas por IA. Se han usado las letras y paletas del propio juego.
Referencias técnicas: [mariogolf64](https://github.com/monde-lointain/mariogolf64), [MG64Lib](https://github.com/az64/mg64lib) y los proyectos hermanos de Mario Tennis y Evangelion. QA con parallel-n64 / angrylion. Léxico de golf contrastado con la [RFEG](https://rfegolf.es/aprende-mejora/vocabulario-golf).

## Aviso

Traducción hecha por afición, sin relación con Nintendo ni Camelot. No se distribuyen ROM, BIOS ni el juego: únicamente el parche para modificar una copia propia. Los derechos del juego pertenecen a sus respectivos titulares.
