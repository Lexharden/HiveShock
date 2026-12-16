# HiveShock

**Lo que pasa en tu live llega al juego.** Regalos de TikTok, bits, puntos y chat de Twitch se convierten en efectos dentro de la partida.

HiveShock es **gratuito**. Este repositorio tiene las **descargas oficiales**, los **perfiles de juego** y el **SDK** para hacer compatible cualquier juego. No contiene el código fuente de la app.

## Descargar

Ve a **[Releases](https://github.com/Lexharden/HiveShock/releases/latest)** y baja el archivo de tu sistema:

| Archivo | Para |
| --- | --- |
| `HiveShock-<versión>-win-x64-full.zip` | Windows (instalación nueva) |
| `HiveShock-<versión>-osx-arm64.dmg` | macOS (Apple Silicon) |
| `HiveShock-<versión>-linux-x64-full.zip` | Linux |
| `HiveShock-<versión>-android.apk` | Android (compañero en el teléfono) |
| `HiveShock-<versión>-<sistema>-update.zip` | Actualizar sin tocar tus perfiles |

Si ya tienes HiveShock, la app avisa sola cuando hay una versión nueva.

Comprueba la integridad de cada archivo con `SHA256SUMS.txt`, que acompaña a cada versión.

## Perfiles de juego

La carpeta [`profiles/`](profiles) tiene los perfiles de cada juego compatible: sus nombres y puertos (`profile.json`), sus efectos (`effects.json`) y los regalos de ejemplo (`gifts.json`), tal como los trae la última versión de HiveShock. Se actualiza sola con cada versión.

## Haz tu juego compatible: el SDK

¿Quieres que tu port, tu mod o tu propio juego reaccione al directo? El **[SDK](sdk)** lo explica para todos los niveles, desde quien no sabe programar (con ayuda de una IA) hasta ports de decomps y recomps:

- **[Por dónde empiezo](sdk/README.md)**: guías por nivel, del glosario básico a los recomps.
- **[Protocolo](sdk/PROTOCOL.md)** y **[perfiles](sdk/PROFILES.md)**, con sus esquemas JSON.
- **Receptores listos para copiar** en C++, C# (BepInEx, MelonLoader, Unity) y Lua.
- **`hiveshock.py`**: probar sin directo, revisar perfiles y hacer de puente para los mods que no pueden abrir conexiones.
- **[`llms.txt`](sdk/llms.txt)**: todo el SDK resumido para un asistente de IA.

El SDK es [MIT](sdk/LICENSE): úsalo libremente en tus mods y ports. Dudas y juegos nuevos: [Discord](https://discord.gg/QTdQffuZF3).

## Más información

Web, guías y juegos compatibles: **https://hive.yafel.dev/hiveshock/**

Si HiveShock te sirve, puedes apoyarlo en **https://hive.yafel.dev/apoyar/** (Ko-fi, PayPal o SPEI).

---

© 2026 Yafel. HiveShock es gratis, también en directos con los que ganas dinero, si muestras el crédito «HiveShock by Yafel». No está permitido venderla, modificarla ni volver a publicar sus archivos. Condiciones completas: [licencia](https://hive.yafel.dev/legal/) · [cómo mostrar el crédito](https://hive.yafel.dev/guia/credito/). El contenido de la carpeta [`sdk/`](sdk) tiene su propia licencia ([MIT](sdk/LICENSE)).
