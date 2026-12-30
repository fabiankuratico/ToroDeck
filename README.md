<div align="center">

# 🐂 ToroDeck: launcher para Android TV y Google TV

**Tu tele, con 20 mundos distintos. Y tu celular, el control.**

Una pantalla de inicio sin anuncios, sin cuentas y sin versión de pago, con control remoto desde el celular.

### [⬇️ Descargar ToroDeck](../../releases/latest/download/torodeck.apk)

Pesa 1,4 MB · Android 8 o más nuevo · [Todas las versiones](../../releases)

</div>

*ToroDeck is an **ad-free launcher for Android TV and Google TV**: a custom home screen with 20 completely different
designs, and your phone's browser as the TV remote. No root, no accounts, nothing locked behind a payment. It speaks 10
languages, English included. [Read it in English](#in-english).*

![Los diseños de ToroDeck](docs/disenos.jpg)

## Qué hace

- **20 diseños de verdad diferentes**, no el mismo con otro color:
  - **Minimalistas**: Escritorio, Cristal, Cero y Nórdico.
  - **Con personalidad**: Parrilla, Cine, Mosaico, Televisor, Arcade, Neón 80, Hacker, Infierno, Glaciar, Periódico,
    Tablero, Cómic, PC 95, Metro, Aeropuerto y Consola.
- **Un fondo propio en cada diseño**: una moto en la Parrilla, código en Hacker, un volcán en Infierno, una pista de
  noche en Aeropuerto. No hace falta que pongas una foto, pero puedes.
- **23 efectos que salen al navegar**, alrededor de la app que eliges: humo de llanta, llamas, trocitos de hielo,
  burbujas, tinta, un tren de metro, confeti y más. Los que pueden llenar la pantalla también se dejan fijos. O ninguno.
- **Sonidos por diseño**, al moverte y al abrir una app. Se apagan desde el celular.
- **Destacados de tus apps**: al pasar por Netflix o Prime Video, la tele muestra lo que recomiendan, con su portada.
  Cada diseño lo enseña a su manera. Funciona con las apps que lo publican en Android TV; muchas no lo hacen.
- **Los logos de siempre**: cada app conserva su icono y su imagen originales.
- **14 letras**, cuatro de ellas dibujadas para ToroDeck: Carreras, Neón, Píxel y Digital.
- **Todo se combina**: diseño, efecto, letra, color y fondo (el del diseño o tu foto). Cada diseño recuerda sus cambios
  y se queda puesto hasta que elijas otro, aunque se vaya la luz.
- **El celular es el control**: flechas, panel táctil, volumen, abrir apps y personalizar, desde el navegador. No hay que
  instalar nada en el celular.
- **Encender, apagar y cambiar de entrada** (HDMI, AV o TV en vivo) desde el celular.
- **Ver la tele en el celular**: su pantalla, sin sonido, desde el mismo panel. La tele pide permiso cada vez. Las apps
  con protección, como Netflix, salen en negro.
- **Ver el celular en la tele**: un botón la prepara. El iPhone entra por «Duplicar pantalla» con un receptor AirPlay
  gratuito de otro autor, [AirPlay Server](https://github.com/jqssun/android-airplay-server), que se instala aparte. Android usa «Enviar pantalla» si la tele tiene Google Cast.
- **Abre al instante y se reconecta solo**: el celular recuerda el control y busca la tele hasta que contesta.
- **Como una app en el celular**, sin tienda: en iPhone, Compartir > Agregar a inicio. Queda con su logo y su nombre.
- **10 idiomas**: español, inglés, portugués, francés, alemán, italiano, ruso, turco, japonés y chino. Empieza en el de la
  tele y se cambia desde el celular, en **Diseño**, o en la tele, en **Celular**.
- **Modos de un toque**: diseño, app, volumen y apagado juntos en un botón, como «Noche de cine».
- **Apagado automático** desde el celular, de 15 minutos a 2 horas.
- **Diseños para compartir** con un código corto, como `TORO1-neon-FF2D95-grid-auto-scene`.
- **Copia de seguridad** en el celular, para recuperar todo o pasarlo a otra tele.

![El panel en el celular](docs/celular.jpg)

## Instalar

**Desde la tele, sin computador**

1. Descarga [`torodeck.apk`](../../releases/latest/download/torodeck.apk), pásalo a una memoria USB y ábrelo en la tele con un
   explorador de archivos. La tele te pedirá permiso para instalar apps de esa fuente.
2. Pulsa **Inicio** en el control y elige ToroDeck (en Android 8 y 9 hace falta un computador, como se explica abajo). Si tu tele no lo pregunta, búscalo en Ajustes > Apps > Apps
   predeterminadas, o usa el comando de abajo.

**Desde un computador**, con la depuración activada en las opciones de desarrollador de la tele:

```sh
adb connect IP_DE_LA_TELE:5555
adb install torodeck.apk
adb shell cmd package set-home-activity com.torodeck.tv/.HomeActivity
```

**Si tu tele tiene Android 8 o 9**, el inicio de Google tiene prioridad aunque el comando responda `Success`. Desactívalo
cuando ToroDeck ya esté instalado; no se borra y puedes devolverlo cuando quieras:

```sh
adb shell pm disable-user --user 0 com.google.android.tvlauncher   # desactivar
adb shell pm enable com.google.android.tvlauncher                  # devolver, antes de quitar ToroDeck
```

Luego abre **Celular** en la pantalla de inicio y escanea el código QR.

Para usar el celular como control en cualquier app, activa «Control desde el celular (ToroDeck)» en Ajustes >
Accesibilidad. Si tu tele no muestra esa opción:

```sh
adb shell settings get secure enabled_accessibility_services   # si ya hay alguno, consérvalo separado por ":"
adb shell settings put secure enabled_accessibility_services com.torodeck.tv/com.torodeck.tv.RemoteService
adb shell settings put secure accessibility_enabled 1
```

Para volver al launcher de antes, elígelo con el mismo `set-home-activity` o desinstala ToroDeck.
Cuando termines, apaga la depuración.

### Encender la tele desde el celular

Para **encender** la tele, tiene que seguir atenta mientras duerme. En el panel, elige **Control > Siempre listo** (gasta
un poco más de luz en reposo; viene en «Ahorrar luz»). Algunas teles además cortan la red de las apps a los pocos
segundos. Si la tuya sigue sin encender, puedes permitirlo:

```sh
adb shell settings put global low_power_standby_enabled 0        # Android 13 o más; para volver: ... enabled 1
adb shell cmd deviceidle whitelist +com.torodeck.tv                 # para volver: ... whitelist -com.torodeck.tv
```

### Qué cambia según el Android de tu tele

| | Android 8 | 9 a 12 | 13 o más |
|---|---|---|---|
| Diseños, efectos, fotos, modos y copia de seguridad | Sí | Sí | Sí |
| Abrir apps, Inicio, Atrás, volumen y play desde el celular | Sí | Sí | Sí |
| Suspender y apagado automático | No | Sí | Sí |
| Flechas y OK desde el celular | En el inicio de ToroDeck | En el inicio de ToroDeck | En cualquier app |

Android no deja que una app pulse números, canales, menú ni botones de colores: para eso, usa el control de la tele.

## Privacidad y seguridad

- Tal como viene, ToroDeck no se conecta a internet: el permiso de red es para el panel, que se sirve dentro de tu casa.
- Si activas los destacados, la tele descarga las portadas desde los servidores de cada app. ToroDeck no envía nada
  sobre ti ni tiene servidor propio.
- La pantalla de la tele solo se comparte si lo aceptas en ella, solo con celulares conectados y dentro de tu casa. Se
  corta sola si nadie mira durante unos 15 segundos.
- Un celular entra con un código de un solo uso que sale en la tele. A los cinco intentos fallidos se bloquea un minuto.
- El servicio de accesibilidad solo pulsa botones y abre lo que pides. Está declarado **sin** acceso al contenido de la pantalla.
- El panel usa HTTP sin cifrar, como casi todo aparato doméstico. Úsalo en una red en la que confíes: cualquier celular
  emparejado puede manejar la tele. En **Celular** puedes desconectarlos a todos.

## Pensado para teles modestas

Las teles suelen tener poca memoria y un chip lento, así que:

- Cada fondo es una sola imagen, y solo se carga la del diseño puesto.
- El fuego se calcula en una cuadrícula de 160 × 64 y la GPU lo estira. Los demás efectos son unas pocas líneas o figuras.
- Los efectos duran un instante y paran del todo al abrir una app, van a 30 cuadros por segundo como mucho y bajan solos si la tele no da abasto.

## Estado

ToroDeck es joven: hasta ahora se ha probado en una sola tele, una Challenger con Android 14. En
Android TV 8 y 9 se ha probado en el emulador de Google; en 10, 11, 12 y 13, todavía no. Si algo falla en la tuya, abre
un *issue* con el modelo y la versión de Android.

Encender, apagar y abrir HDMI desde el celular funciona en esa Challenger, y el acceso con logo, en un iPhone. En otras
marcas de tele, todavía no se ha probado.

Las traducciones todavía no las ha revisado una persona nativa de cada idioma: si una frase suena rara, dilo.

## Preguntas frecuentes

**¿Necesita root?** No. **¿Tiene anuncios?** No. **¿Puedo volver al launcher de antes?** Sí, sigue instalado.

**¿Sirve en Fire TV, Samsung (Tizen) o LG (webOS)?** No. Es para Android TV y Google TV, con Android 8 o más nuevo.

**¿Puedo ver mi iPhone en la tele?** Sí, con «Duplicar pantalla». La tele necesita un receptor AirPlay aparte: en el
panel, **Control > Instalar el receptor** abre la página de uno gratuito en su tienda. Los videos con protección no se ven.

## In English

**ToroDeck** is a lightweight, ad-free **Android TV launcher** (it also runs on **Google TV**), only 1.4 MB.

- **20 home screen designs** that are really different. Minimal: desktop, glass, pure black and Nordic. With character:
  racing grid, cinema, tiles, retro TV, arcade, synthwave, terminal, fire, ice, newspaper, dashboard, comic, 90s PC, metro
  map, airport board and console. Each has its own background picture, focus effect and sounds. Mix them with 23 effects,
  14 fonts, any colour and your own photo.
- **Phone remote control** from the browser, on iPhone or Android, with nothing to install: arrows, touchpad, volume, HDMI
  inputs, power, sleep timer and one-tap modes.
- **App highlights**: move over Netflix or Prime Video and see what they recommend. Only for apps that publish it.
- **Watch the TV's screen on your phone**, without sound. Protected video comes out black.
- **Mirror your iPhone to the TV** through a free AirPlay receiver by another author, installed separately.
- **No root, no ads, no accounts.** Original app icons and banners stay as they are.

Download [`torodeck.apk`](../../releases/latest/download/torodeck.apk), open it on the TV from a USB stick, press **Home** and
choose ToroDeck. Free to use, not open source: see the [licence](LICENSE).

## Licencia

ToroDeck es gratis para usar en tus teles. **No es de código abierto**: no se permite modificarlo, venderlo ni publicarlo
con otro nombre. Para recomendarlo, comparte el enlace de esta página. Los detalles están en la [licencia](LICENSE).

La foto de la moto del diseño Parrilla es de Filip Fischer, en [Unsplash](https://unsplash.com). Los demás fondos y todos los
sonidos se crearon para ToroDeck.

Los nombres e iconos de las apps que aparecen en las capturas pertenecen a sus dueños; ToroDeck no está relacionado con
ellos.
