# Nexus

**Todos tus juegos y apps de gaming en un solo lugar.** Nexus encuentra solo lo que tienes instalado en Steam, Epic Games, Xbox, Riot, Battle.net y otros launchers, y lo abre con un clic, sin tener que entrar a cada launcher.

> Versión en pruebas. Si algo falla, avísale a quien te pasó el programa.

[**Descargar la última versión**](../../releases/latest)

---

## Qué hace

### Una sola biblioteca
- Detecta tus juegos instalados en **Steam, Epic Games, Xbox (PC Game Pass), Riot Client, Battle.net, EA app, Ubisoft Connect, Rockstar Games, HoYoPlay, Amazon Games y Minecraft** (launcher oficial, Modrinth, Prism y CurseForge).
- Si un juego está en dos launchers (por ejemplo VALORANT en Epic y Riot), aparece **una sola vez**.
- Cada tarjeta muestra la portada, el launcher, el tiempo jugado y si está instalado. Al pasar el ratón ves dónde está instalado.
- Vista en **cuadrícula** o en **lista**, y filtros **Instalados / No instalados / Todos**.
- **Favoritos** y **Jugados recientemente** en la barra lateral, y búsqueda rápida con `Ctrl + K`.

### Jugar con un clic
- **Jugar** abre el juego a través de su launcher original, para que la sesión, los logros y las actualizaciones funcionen como siempre.
- Nexus marca el juego que tienes abierto (**● Jugando**), cuenta las horas jugadas y tiene un botón **Cerrar juego**.

### Launchers
- La barra lateral muestra solo los launchers que tienes, cada uno con su número de juegos.
- El **engranaje junto a LAUNCHERS** abre la lista completa, con estas opciones para cada uno:
  - Elegir si se muestra en la barra lateral.
  - **Abrir** el launcher.
  - **Cambiar** o **Buscar** su ubicación, si lo tienes en otra carpeta o disco.
  - **Instalar** los que no tienes: abre su página oficial de descarga.
- La primera vez que abres Nexus te enseña esta lista para que instales los launchers que te falten.
- En **Xbox**, el botón **Jugar en la nube** abre Xbox Cloud Gaming en tu navegador, con tu sesión: ahí ves tus juegos en la nube y tu Game Pass.

### Aplicaciones
Una sección aparte para tus herramientas de gaming:

| Tipo | Aplicaciones |
|---|---|
| Comunicación | Discord, TeamSpeak |
| Streaming y grabación | OBS Studio, Streamlabs, Medal, NVIDIA App |
| Rendimiento | MSI Afterburner, RivaTuner, HWiNFO, CapFrameX |
| Mods | Vortex, CurseForge, Modrinth, Thunderstore |
| Periféricos | Logitech G HUB, Razer Synapse, Corsair iCUE, SteelSeries GG |

- Se detectan solas, con su icono oficial. Las que no tienes muestran **Instalar**, que abre su web oficial.
- Si la marcas como favorita (estrella), aparece como **acceso rápido** arriba, junto a la búsqueda.
- El lápiz cambia su ruta, la X la quita, y **Añadir juego** (con el launcher «Aplicación») añade una tuya.

### Perfil y cuentas, sin contraseñas
- Haz clic en tu nombre (abajo a la izquierda) para cambiar tu nombre y tu foto, o usar los de Steam.
- **Cuentas:** Nexus detecta sola la sesión de cada launcher instalado (Steam, Epic, Riot, Minecraft, Battle.net…). No te pide contraseñas ni las guarda.
- **Steam, opcional:** conéctalo con su inicio de sesión oficial para ver también los juegos que tienes **sin instalar**. El botón **Descargar** abre Steam o Epic ya en la instalación.

### Portadas automáticas
- Se descargan solas desde Steam y Microsoft Store, **sin configurar nada**.
- Para poner una portada tuya, haz clic derecho sobre el juego.
- Opcional: con una clave gratuita de SteamGridDB (en Ajustes) se encuentran todavía más.

### Se actualiza solo
Nexus busca versiones nuevas al abrirse y cada pocas horas. Cuando hay una, aparece un aviso con **Actualizar ahora**. Se instala encima de la versión anterior y conservas tu biblioteca, tus favoritos y tus sesiones.

---

## Requisitos

- Windows 10 u 11 de 64 bits.
- Conexión a internet para portadas, la biblioteca de Steam y actualizaciones.
- Tus launchers instalados de la forma normal.
- No necesita permisos de administrador. Si falta WebView2 (casi siempre ya viene con Windows), el instalador lo descarga.

## Instalación

1. Abre **[Releases](../../releases/latest)** y, en **Assets**, descarga `Nexus_x.x.x_x64-setup.exe`.
2. Ábrelo y sigue el instalador.
3. Si Windows muestra **«Windows protegió tu PC»**, pulsa **Más información** y luego **Ejecutar de todas formas**. Sale porque el programa no tiene una firma de código de pago; no significa que sea peligroso.
4. Abre Nexus: busca tus juegos solo. Para volver a buscar, pulsa **Escanear**.

## Primeros pasos

| Quiero… | Cómo |
|---|---|
| Añadir un juego que no aparece | **Escanear**; si sigue sin salir, **+ Añadir juego** y elige su `.exe` |
| Ver mis juegos sin instalar de Steam | Tu nombre › Steam › **Ver no instalados** |
| Ocultar un launcher de la barra lateral | Engranaje junto a LAUNCHERS › desmarca su casilla |
| Instalar un launcher que no tengo | Engranaje junto a LAUNCHERS › **Instalar** |
| Un launcher está en otro disco | Engranaje junto a LAUNCHERS › **Buscar** y elige su `.exe` |
| Tener mis apps a mano | Márcalas como favoritas en la sección Aplicaciones |
| Cambiar una portada | Clic derecho sobre el juego |
| Cambiar el tema | **Apariencia**, abajo a la izquierda: Sistema, Oscuro o Claro |
| Ajustes (portadas, launchers, versión) | Engranaje junto a tu nombre |

## Privacidad

- Todo se guarda en tu equipo, en `%APPDATA%\Nexus`. Nexus no tiene servidores propios y no envía tus datos a nadie.
- Lee los archivos de tus launchers y el registro de Windows solo para encontrar tus juegos y ver si tienes la sesión iniciada. **Nunca lee contraseñas ni tokens.**
- Se conecta a internet solo para descargar portadas, leer tu biblioteca de Steam (si la conectas) y buscar actualizaciones.

## Limitaciones conocidas

- Xbox, EA, Ubisoft, Rockstar, HoYoPlay y Amazon aparecen como **«Instalado»**: Nexus no puede ver si tienes la sesión iniciada, pero tus juegos se abren igual.
- Nexus no puede comprobar por sí mismo si tienes Game Pass; lo ves con **Jugar en la nube**.
- Las aplicaciones se detectan por su acceso en el menú Inicio. Si una no aparece, añádela con **+ Añadir juego** y el launcher «Aplicación».
- Algunos juegos con anti-trampas no se pueden cerrar desde Nexus. En ese caso, ciérralos desde el propio juego.
- No abras Nexus como administrador: los juegos pueden abrirse mal.

## Problemas frecuentes

| Problema | Qué hacer |
|---|---|
| «Windows protegió tu PC» | Más información › Ejecutar de todas formas |
| Falta un juego | Pulsa **Escanear**; si sigue sin aparecer, usa **Añadir juego** |
| Falta un launcher | Engranaje junto a LAUNCHERS › **Buscar** (si está en otro disco) o **Instalar** |
| Un juego no abre | Abre su launcher y comprueba que tienes la sesión iniciada |
| No salen los juegos de Steam sin instalar | Tu nombre › Steam › **Ver no instalados** |
| Un juego sin portada | Clic derecho › elige una imagen, o añade la clave de SteamGridDB en Ajustes |
| «Ruta no disponible» | El juego se movió o se desinstaló: pulsa **Escanear** |

## Desinstalar

Configuración de Windows › **Aplicaciones** › **Nexus** › **Desinstalar**. Tus datos se quedan en `%APPDATA%\Nexus`; borra esa carpeta si quieres empezar de cero.
