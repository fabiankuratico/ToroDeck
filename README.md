<div align="center">

# 🐂 BullOS

**Tu tele, con 12 mundos distintos. Y tu celular, el control.**

Un launcher para Android TV y Google TV sin anuncios, sin cuentas y sin versión de pago.

### [⬇️ Descargar BullOS](../../releases/latest/download/bullos.apk)

Pesa menos de 200 KB · Android 8 o más nuevo · [Todas las versiones](../../releases)

</div>

*A home screen for Android TV with 12 completely different designs, controlled from your phone's browser. No ads, no
accounts, no cloud, nothing locked behind a payment. It speaks 10 languages, English included.*

![Los diseños de BullOS](docs/disenos.jpg)

## Qué hace

- **12 diseños de verdad diferentes**, no el mismo con otro color: Parrilla, Cine, Mosaico, Televisor, Arcade, Neón 80,
  Hacker, Infierno, Glaciar, Periódico, Tablero y Cómic.
- **11 efectos animados**: chispas, fuego, hielo, nieve, lluvia, hiperespacio, Matrix, rejilla ochentera, marcianitos,
  película vieja y tele de tubo. O ninguno.
- **13 letras**, cuatro de ellas dibujadas para BullOS: Carreras, Neón, Píxel y Digital.
- **Todo se combina**: diseño, efecto, letra, color y fondo (el del diseño o tu foto). Cada diseño recuerda sus cambios
  y se queda puesto hasta que elijas otro, aunque se vaya la luz.
- **El celular es el control**: flechas, panel táctil, volumen, abrir apps y personalizar, desde el navegador. No hay que
  instalar nada en el celular.
- **Encender, apagar y cambiar de entrada** (HDMI, AV o TV en vivo) desde el celular.
- **Como una app en el celular**, sin tienda: en iPhone, Compartir > Agregar a inicio. Queda con su logo y su nombre.
- **10 idiomas**: español, inglés, portugués, francés, alemán, italiano, ruso, turco, japonés y chino. Empieza en el de la
  tele y se cambia desde el celular, en **Diseño**, o en la tele, en **Celular**.
- **Modos de un toque**: diseño, app, volumen y apagado juntos en un botón, como «Noche de cine».
- **Apagado automático** desde el celular, de 15 minutos a 2 horas.
- **Diseños para compartir** con un código corto, como `BULL1-neon-FF2D95-grid-auto-scene`.
- **Copia de seguridad** en el celular, para recuperar todo o pasarlo a otra tele.

![El panel en el celular](docs/celular.jpg)

## Instalar

**Desde la tele, sin computador**

1. Descarga [`bullos.apk`](../../releases/latest/download/bullos.apk), pásalo a una memoria USB y ábrelo en la tele con un
   explorador de archivos. La tele te pedirá permiso para instalar apps de esa fuente.
2. Pulsa **Inicio** en el control y elige BullOS (en Android 8 y 9 hace falta un computador, como se explica abajo). Si tu tele no lo pregunta, búscalo en Ajustes > Apps > Apps
   predeterminadas, o usa el comando de abajo.

**Desde un computador**, con la depuración activada en las opciones de desarrollador de la tele:

```sh
adb connect IP_DE_LA_TELE:5555
adb install bullos.apk
adb shell cmd package set-home-activity com.bullos.tv/.HomeActivity
```

**Si tu tele tiene Android 8 o 9**, el inicio de Google tiene prioridad aunque el comando responda `Success`. Desactívalo
cuando BullOS ya esté instalado; no se borra y puedes devolverlo cuando quieras:

```sh
adb shell pm disable-user --user 0 com.google.android.tvlauncher   # desactivar
adb shell pm enable com.google.android.tvlauncher                  # devolver, antes de quitar BullOS
```

Luego abre **Celular** en la pantalla de inicio y escanea el código QR.

Para usar el celular como control en cualquier app, activa «Control desde el celular (BullOS)» en Ajustes >
Accesibilidad. Si tu tele no muestra esa opción:

```sh
adb shell settings get secure enabled_accessibility_services   # si ya hay alguno, consérvalo separado por ":"
adb shell settings put secure enabled_accessibility_services com.bullos.tv/com.bullos.tv.RemoteService
adb shell settings put secure accessibility_enabled 1
```

Para volver al launcher de antes, elígelo con el mismo `set-home-activity` o desinstala BullOS.
Cuando termines, apaga la depuración.

### Encender la tele desde el celular

Para **encender** la tele, su wifi tiene que seguir atento mientras duerme. Algunas cortan la red de las apps a los pocos
segundos para gastar menos. Si la tuya no enciende, puedes permitirlo (gasta un poco más de luz en reposo):

```sh
adb shell settings put global low_power_standby_enabled 0        # Android 13 o más; para volver: ... enabled 1
adb shell cmd deviceidle whitelist +com.bullos.tv                 # para volver: ... whitelist -com.bullos.tv
```

### Qué cambia según el Android de tu tele

| | Android 8 | 9 a 12 | 13 o más |
|---|---|---|---|
| Diseños, efectos, fotos, modos y copia de seguridad | Sí | Sí | Sí |
| Abrir apps, Inicio, Atrás, volumen y play desde el celular | Sí | Sí | Sí |
| Suspender y apagado automático | No | Sí | Sí |
| Flechas y OK desde el celular | En el inicio de BullOS | En el inicio de BullOS | En cualquier app |

Android no deja que una app pulse números, canales, menú ni botones de colores: para eso, usa el control de la tele.

## Privacidad y seguridad

- BullOS no se conecta a internet. El permiso de red es solo para el panel, que se sirve dentro de tu casa.
- Un celular entra con un código de un solo uso que sale en la tele. A los cinco intentos fallidos se bloquea un minuto.
- El servicio de accesibilidad solo pulsa botones. Está declarado **sin** acceso al contenido de la pantalla.
- El panel usa HTTP sin cifrar, como casi todo aparato doméstico. Úsalo en una red en la que confíes: cualquier celular
  emparejado puede manejar la tele. En **Celular** puedes desconectarlos a todos.

## Pensado para teles modestas

Las teles suelen tener poca memoria y un chip lento, así que:

- Cada fondo se dibuja una vez y queda como una sola imagen.
- El fuego se calcula en una cuadrícula de 160 × 64 y la GPU lo estira. Los demás efectos son unas pocas líneas o figuras.
- Los efectos paran del todo al abrir una app, van a 30 cuadros por segundo como mucho y bajan solos si la tele no da abasto.

## Estado

BullOS es joven: hasta ahora se ha probado en una sola tele, una Challenger con Android 14. En
Android TV 8 y 9 se ha probado en el emulador de Google; en 10, 11, 12 y 13, todavía no. Si algo falla en la tuya, abre
un *issue* con el modelo y la versión de Android.

Encender, apagar y abrir HDMI desde el celular funciona en esa Challenger, y el acceso con logo, en un iPhone. En otras
marcas de tele, todavía no se ha probado.

Las traducciones todavía no las ha revisado una persona nativa de cada idioma: si una frase suena rara, dilo.

## Licencia

BullOS es gratis para usar en tus teles. **No es de código abierto**: no se permite modificarlo, venderlo ni publicarlo
con otro nombre. Para recomendarlo, comparte el enlace de esta página. Los detalles están en la [licencia](LICENSE).

Los nombres e iconos de las apps que aparecen en las capturas pertenecen a sus dueños; BullOS no está relacionado con
ellos.
