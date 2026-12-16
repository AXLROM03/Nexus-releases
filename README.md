# Nexus

Tu biblioteca de juegos en un solo lugar: Steam, Epic Games, Minecraft y más, sin tener que abrir cada launcher.

> Versión en pruebas. Si algo falla, avísale a quien te pasó el programa.

## Qué hace

- Detecta tus juegos instalados de **Steam**, **Epic Games**, **Minecraft** (launcher oficial, Modrinth, CurseForge, Prism) y otras aplicaciones que agregues.
- Los abre con un clic, a través de su launcher original.
- Muestra cuáles estás jugando ahora mismo (**● Jugando**), cuenta el tiempo jugado y tiene un botón **Cerrar juego**.
- Guarda favoritos, categorías, portadas y un perfil con tu nombre y foto.
- Con tu cuenta de Steam conectada, también lista los juegos que tienes **sin instalar**, y el botón **Descargar** abre Steam o Epic ya en la instalación.
- Se actualiza solo.

## Requisitos

- Windows 10 u 11 de 64 bits.
- Conexión a internet (portadas, tu biblioteca de Steam y actualizaciones).
- Tus launchers instalados de la forma normal (Steam, Epic Games, etc.).
- No necesita permisos de administrador. Si falta WebView2 (casi siempre ya viene con Windows), el instalador lo descarga.

## Instalación

1. Entra en la sección **Releases** de este repositorio y abre la versión más reciente.
2. En **Assets**, descarga el archivo `Nexus_x.x.x_x64-setup.exe`.
3. Ábrelo y sigue el instalador.
4. Si Windows muestra **"Windows protegió tu PC"**, pulsa **Más información** y luego **Ejecutar de todas formas**. Aparece porque el programa no tiene firma de código de pago; no significa que sea peligroso.
5. Abre Nexus. La primera vez busca tus juegos solo. Para volver a buscar, pulsa **Escanear**.

## Primeros pasos

- **Perfil y cuentas:** haz clic en tu nombre (abajo a la izquierda). Ahí cambias tu nombre y foto, y conectas tus cuentas.
- **Conectar Steam:** se abre el inicio de sesión oficial de Steam dentro de una ventana de Nexus. Tu contraseña no pasa por Nexus.
- **Juegos sin instalar:** arriba de la lista están los filtros **Instalados**, **No instalados** y **Todos**.
- **Portadas:** se descargan solas. Si alguna no aparece, haz clic derecho sobre el juego y elige una imagen. Opcional: en **Ajustes** puedes pegar una clave gratuita de SteamGridDB (steamgriddb.com, Preferencias, API) para completar las que falten.
- **Un juego que no aparece:** pulsa **Añadir juego** y elige su archivo `.exe`.

## Privacidad

- Todo se guarda en tu equipo, en `%APPDATA%\Nexus`. Nexus no tiene servidores propios ni envía tus datos a nadie.
- Las sesiones de tus cuentas quedan guardadas en el navegador interno de Nexus, en tu equipo.
- Se conecta a internet solo para descargar portadas, leer tu biblioteca de Steam y buscar actualizaciones.

## Limitaciones conocidas

- **Epic Games, Xbox y Discord** solo guardan la sesión por ahora. Los juegos de Epic se leen de lo que está instalado en tu equipo.
- Algunos juegos con anti-trampas no se pueden cerrar desde Nexus. En ese caso, ciérralos desde el propio juego.
- No abras Nexus como administrador: Steam y Epic pueden abrir los juegos mal.

## Actualizaciones

Nexus busca versiones nuevas al abrirse y cada pocas horas. Cuando hay una, aparece un aviso arriba con el botón **Actualizar ahora**.

## Desinstalar

Configuración de Windows, **Aplicaciones**, **Nexus**, **Desinstalar**. Tus datos se quedan en `%APPDATA%\Nexus`; borra esa carpeta si quieres empezar de cero.

## Problemas frecuentes

| Problema | Qué hacer |
|---|---|
| "Windows protegió tu PC" | Más información, luego Ejecutar de todas formas |
| Falta un juego | Pulsa Escanear; si sigue sin aparecer, usa Añadir juego |
| No salen los juegos de Steam sin instalar | Conecta Steam desde tu perfil |
| Steam se desconectó | Vuelve a conectarla desde tu perfil |
| Un juego no abre | Revisa que su launcher esté instalado y con la sesión iniciada |
