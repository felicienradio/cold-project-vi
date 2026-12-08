<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=190&color=0:ff5fa2,50:ffc371,100:5f6dff&text=Julia's%20Launcher&fontColor=ffffff&fontSize=56&fontAlignY=36&desc=GTA%20VI%20en%20tu%20PC%20%E2%80%94%20una%20ventana%2C%20un%20bot%C3%B3n&descAlignY=58&animation=fadeIn" alt="Julia's Launcher" width="100%"/>

<p>
  <a href="README.md"><img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7%20English-222?style=for-the-badge" alt="English"/></a>
  <a href="README.fr.md"><img src="https://img.shields.io/badge/%F0%9F%87%AB%F0%9F%87%B7%20Fran%C3%A7ais-222?style=for-the-badge" alt="Français"/></a>
  <a href="README.es.md"><img src="https://img.shields.io/badge/%F0%9F%87%AA%F0%9F%87%B8%20Espa%C3%B1ol-ff5fa2?style=for-the-badge" alt="Español"/></a>
  <a href="README.de.md"><img src="https://img.shields.io/badge/%F0%9F%87%A9%F0%9F%87%AA%20Deutsch-222?style=for-the-badge" alt="Deutsch"/></a>
</p>

<p>
  <a href="https://github.com/felicienradio/cold-project-vi/releases/latest"><img src="https://img.shields.io/github/v/release/felicienradio/cold-project-vi?style=for-the-badge&label=descargar&color=ff5fa2" alt="Descargar"/></a>
  <a href="https://vi.felicien.xyz"><img src="https://img.shields.io/badge/comunidad-vi.felicien.xyz-ffc371?style=for-the-badge" alt="Comunidad"/></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=flat-square&logo=windows" alt="Windows"/>
  <img src="https://img.shields.io/badge/Linux-Proton%20%7C%20Steam%20Deck-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"/>
  <img src="https://img.shields.io/badge/GPU-NVIDIA%20%7C%20AMD%20%7C%20Intel-76B900?style=flat-square" alt="GPU"/>
  <img src="https://img.shields.io/badge/actualizaciones-firmadas%20y%20autom%C3%A1ticas-845ec2?style=flat-square" alt="Actualizaciones firmadas"/>
</p>

</div>

**Julia's Launcher** instala y ejecuta GTA VI en PC a partir de **tu propia copia del juego, obtenida legalmente**.
Elige el mejor motor y los ajustes adecuados para tu PC, inicia el juego de forma limpia, se actualiza solo y reúne a
los jugadores: capturas y partidas guardadas compartidas, un chat en directo y Discord.

> [!IMPORTANT]
> **Aquí no hay archivos del juego.** Necesitas tu propia copia del juego. Este proyecto no está afiliado ni
> respaldado por Rockstar Games ni Take-Two Interactive. Este repositorio solo contiene las versiones publicadas; el
> launcher se desarrolla en un repositorio privado.

## Índice

[Descargar](#descargar) · [Primer inicio](#primer-inicio) · [Jugar](#jugar) · [Inicio](#inicio) ·
[Comunidad](#comunidad) · [Discord](#discord) · [Ajustes](#ajustes) · [Motores](#motores) ·
[Teclas en el juego](#teclas-en-el-juego) · [Mando](#mando) · [Partidas guardadas](#partidas-guardadas) ·
[Informes](#informes-y-ayuda) · [Actualizaciones](#actualizaciones-y-seguridad) · [Linux](#linux-y-steam-deck) ·
[Privacidad](#privacidad) · [Problemas](#problemas-comunes) · [Licencia](#licencia)

## Descargar

1. Abre la **[última versión](https://github.com/felicienradio/cold-project-vi/releases/latest)**.
2. Descarga **`VI-Setup-<versión>.exe`** (instalador de Windows) o solo `Julias-Launcher.exe`.
   Linux y Steam Deck: `VIctory-Linux-<versión>.AppImage` (o el `.zip` / `.tar.gz`).
3. Ejecútalo.

**Lo que necesitas:** Windows 10 u 11 (64 bits), una tarjeta gráfica DirectX 12 (NVIDIA, AMD o Intel; mejor con 6 GB
de memoria de vídeo o más, 4 GB funcionan en el modo más ligero), 16 GB de RAM (8 GB en el modo más ligero) y la
carpeta de tu juego.

## Primer inicio

El launcher te guía una vez por la **Instalación**:

- **Carpeta del juego**: indica tu copia del juego. Comprueba que estén los archivos necesarios y nombra los que
  faltan.
- **Motor**: descarga el motor adecuado para tu tarjeta y lo verifica (archivos firmados, SHA-256).
- **Tu PC**: una prueba de 3 segundos de tu procesador y tu tarjeta elige un preajuste adecuado. Puedes cambiarlo
  todo después.
- **Shaders**: la primera partida prepara los shaders del juego; ese primer inicio es más lento, los siguientes son
  rápidos.

## Jugar

1. Pulsa **JUGAR** en Inicio.
2. El launcher usa el **motor adecuado para tu tarjeta** (larp-amd en Radeon, el motor edupode en NVIDIA e Intel),
   salvo que hayas elegido uno.
3. Aplica tus ajustes (preajuste, resolución, límite de FPS, generación de fotogramas) e inicia el juego **sin
   ruido**: sin ventana de consola, sin nada que escribir.
4. El juego se abre en una ventana llamada **GTA VI**, y tu Discord muestra **Jugando a GTA VI · En partida**.
5. Después de la partida, el launcher guarda su registro: si algo salió mal, un clic lo envía (ver
   [Informes](#informes-y-ayuda)).

## Inicio

- Un gran botón **JUGAR** con el estado de tu instalación («Listo» o el siguiente paso).
- Una **presentación de imágenes de GTA VI** con zoom lento y fundidos, elegidas por el equipo del portal.
- **Cuántos jugadores hay conectados** ahora y cuántos están jugando, y las noticias del portal.
- Los **tráileres oficiales**, las novedades de esta versión y un resumen de tu PC.

## Comunidad

La página **Comunidad** (el icono de personas en la barra) y la web **[vi.felicien.xyz](https://vi.felicien.xyz)**:

- **Capturas**: comparte tus capturas de GTA VI (elige una imagen y ponle un título), explora las de todos por fecha o
  por «me gusta», ábrelas en grande, dales «me gusta», guárdalas.
- **Partidas guardadas**: comparte tu partida con un título y una nota; **importa la de otro en un clic**. El juego
  debe estar cerrado, y tus propias partidas se copian antes, así que «Restaurar una copia» siempre las recupera.
- **Chat**: un chat en directo con los demás jugadores; los mensajes nuevos llegan en menos de un segundo.
- **Cuenta**: inicia sesión con **Discord** para compartir, dar «me gusta» y escribir. Leer no necesita cuenta.
  Puedes cerrar sesión cuando quieras.
- **Moderación**: cada captura y partida tiene un botón **Denunciar**. Una publicación denunciada por tres jugadores
  se oculta hasta que un moderador la revise. Puedes borrar tus propias publicaciones.

## Discord

- **Rich Presence**: con el launcher abierto, Discord muestra «En el launcher»; jugando, **Jugando a GTA VI · En
  partida**, el motor y cuánto tiempo llevas, con un botón a la comunidad.
- La ventana del juego se llama **GTA VI** (ya no «Americas»): la barra de tareas, Alt+Tab y Discord muestran el
  nombre correcto.
- El botón **Discord** abajo en la barra abre nuestro servidor.

## Ajustes

Todos los ajustes están en **Ajustes**, en pestañas. No hay que editar ningún archivo.

| Pestaña | Contenido |
|---|---|
| **Gráficos** | La imagen de larp-amd: preajuste rápido, perfil de consola (Series X más nítido / Series S más rápido), AMD FSR y su calidad, generación de fotogramas, límite de FPS, texturas, anticongelación, ratón y teclado. |
| **Juego y preajustes** | Los modos, cada uno en dos versiones (1: más FPS, 2: más fluido): **Fastest, Ultra Low, Modest PC, Beefy PC mode, Sharp, Classic cgbj, Custom**; la resolución (1080p a 4K, 8K experimental); 60 FPS; ajustes avanzados (peatones y tráfico, opciones del motor, cada una explicada). |
| **Rendimiento** | Generación de fotogramas (Automática, NVIDIA Smooth Motion, DLSS Frame Generation, AMD FSR 3, generación VIctory, AMD Fluid Motion Frames, Lossless Scaling), límite de FPS, detalle del juego más ligero. |
| **Motor y hardware** | El motor, tu tarjeta y la comprobación del controlador, tu ID de hardware, los FPS medios de los jugadores por tarjeta, el editor de partidas. |
| **Shaders** | Preparar shaders, la caché de shaders (lo antiguo se limpia solo). |
| **Instalación** | Carpeta del juego, descarga del motor, comprobaciones. |

La barra también tiene **Mando**, **Actualizaciones** y **Ayuda**, y abajo **Discord**, **Informar**, **Idioma**
(English, Português, Français, Español, Deutsch, Italiano, Русский) y **Tema** (Leonida, Plum, Midnight, Vice,
Graphite, Daylight, Console).

## Motores

| Motor | Para | Notas |
|---|---|---|
| **Motor edupode** | NVIDIA e Intel (por defecto) | Nuestro motor, basado en VIctory. DLSS, generación de fotogramas, el menú F1, los trucos F8 y los mods. |
| **larp-amd** (de iceboerg00) | Radeon RX 6000 / 7000 / 9000 (por defecto) | FSR y generación de fotogramas; menú gráfico F10, FPS F9. Se descarga de su versión oficial (verificada). |
| **Motor de Belobug** | Alternativa | Disponible para quien lo elija. |

El launcher elige el mejor para tu tarjeta. Si eliges uno en Ajustes, respeta tu elección.

## Teclas en el juego

| Tecla | Motor edupode | larp-amd |
|---|---|---|
| **F1** | Menú de ajustes (se aplican en el siguiente JUGAR) | |
| **F2** | Lista de controles | |
| **F3** | Panel de estadísticas (FPS, gráficas, CPU, memoria) | |
| **F4** | Liberar el ratón (para menús) | |
| **F5 / F6** | Ayuda con los controles / FAQ | |
| **F7** | Ocultar o mostrar la lista de teclas | |
| **F8** | Menú de trucos (Xbox Game Trainer de edupode) | |
| **F9 / F10** | | FPS / menú gráfico |
| **Teclado num. 1-9** (o Alt + 1-9) | Marcar un problema y tomar una imagen para tu informe | |

Para conducir con el teclado: activa **Bloq Mayús**.

## Mando

Los mandos de Xbox y PlayStation (PS4 / PS5) funcionan directamente, con los iconos de botones correctos. Ratón y
teclado también, en QWERTY y AZERTY. La página **Mando** muestra todos los controles.

## Partidas guardadas

- **Biblioteca de partidas**: tus partidas con una copia antes de cada cambio, y «Restaurar una copia».
- **Editor de partidas** (Motor y hardware > Editar partidas, Xbox Game Trainer de edupode): dinero, personajes,
  armas, coches, progreso, y cada valor de una partida explicado, en seis idiomas.
- **Compartir mi partida** / **importar una partida compartida** desde [Comunidad](#comunidad).

## Informes y ayuda

- **Informar** (abajo en la barra): envía al equipo los registros de tus últimas partidas, tus marcas (teclado num.
  1-9) y hasta 3 imágenes.
- **Ayuda**: respuestas a los problemas comunes y un enlace a nuestro Discord.

## Actualizaciones y seguridad

- El launcher **se actualiza solo** en los 5 minutos siguientes a una nueva versión, con el juego cerrado. Las
  actualizaciones cambian todos los archivos a la vez y vuelven atrás si algo falla.
- Cada actualización está **firmada**: el launcher rechaza cualquier archivo cuya firma o SHA-256 no coincida
  (`SHA256SUMS.txt` en cada versión). Los programas se compilan en GitHub Actions.
  Más en [docs/SAFETY.md](docs/SAFETY.md).

## Linux y Steam Deck

El paquete de Linux (AppImage, zip o tar.gz) incluye Julia's Launcher para Linux, que encuentra **Proton** (el de
Steam, GE, CachyOS) o **Wine**, mantiene su propio prefijo e inicia el mismo motor con el modo que elijas.

## Privacidad

El launcher habla con nuestro propio servidor, **vi.felicien.xyz**:

- una vez por minuto, que está abierto y si hay una partida en curso (para contar los jugadores conectados), con un
  identificador de instalación aleatorio;
- los informes, solo cuando pulsas Informar;
- tu hardware y tus FPS, solo si compartir el hardware está activado (para las medias de los jugadores).

**No se guarda ningún nombre ni dirección IP.** El inicio de sesión con Discord solo sirve para mostrar tu nombre y
avatar en lo que compartes, y se quita cerrando sesión.

## Problemas comunes

- **Windows Defender dice que es una amenaza (Wacatac)**: una falsa alarma con programas nuevos sin firmar.
  Seguridad de Windows > Historial de protección > Permitir en el dispositivo.
- **«Falta un archivo del juego»**: el launcher lo nombra; la carpeta de tu juego está incompleta.
- **El primer inicio es lento**: se están preparando los shaders; los siguientes son rápidos.
- **W no hace avanzar el coche**: activa Bloq Mayús. **F5** en el juego ayuda con los controles.
- Cualquier otra cosa: **Informar** en la barra, y cuéntanoslo en Discord.

## Licencia

Julia's Launcher y el motor se publican bajo **GPL-3.0-or-later** ([LICENSE](LICENSE)); el código del launcher está
en cada versión (`launcher-source.zip`). Avisos legales: [LEGAL.md](LEGAL.md). Gracias a edupode, a los autores de
VIctory y a todos aquellos en cuyo trabajo se basa el motor.
