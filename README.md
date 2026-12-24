# Mossad

Grabador de reuniones para Windows. Detecta cuando entrás a una llamada, te pregunta si graba y te deja la transcripción como un archivo de texto. El audio y el texto quedan en tu computadora: no se sube nada.

**[Conocé Mossad](https://christianblois93-ops.github.io/mossad/)** · **[Descargar la última versión](https://github.com/christianblois93-ops/mossad/releases/latest)** · [Instalarlo con una IA](#instalarlo-con-una-ia) · [Instalarlo a mano](#instalarlo-a-mano)

## Qué hace

- Pregunta antes de grabar cuando Chrome, Edge, Firefox, Brave, Teams, Zoom, Slack, Discord o WhatsApp usan el micrófono.
- Graba tu micrófono y el sonido de la PC en dos pistas, y transcribe durante la llamada con Whisper, en tu máquina.
- Español e inglés, también si el idioma cambia en la mitad de la reunión. Distingue a los demás participantes por la voz (Speaker 1, Speaker 2…).
- Vocabulario propio, atajos de teclado, modo claro y oscuro, interfaz en español o inglés.
- Gratis, sin cuenta y sin suscripción.

## Requisitos

- Windows 10 u 11 de 64 bits. No hay versión para Mac ni Linux.
- Unos 4,5 GB de disco en uso, con el modelo de voz incluido, que se descarga la primera vez (1,6 GB).
- Con gráficos integrados Intel transcribe rápido; sin ellos usa el procesador y tarda más.

## Instalarlo con una IA

Copiá este texto y pegalo en Claude Code, Codex u otra IA que pueda ejecutar comandos en tu PC. La IA revisa la PC, descarga Mossad y comprueba que funcione. Vos abrís el instalador y hacés la prueba.

Si tu IA solo chatea, pegalo igual: te va a guiar para hacerlo a mano.

```text
Quiero instalar Mossad en esta PC con Windows. Es un grabador de reuniones gratuito: detecta cuando entro a una llamada, me pregunta si graba y me deja la transcripción en un archivo de texto. Todo se procesa en la PC. Su página es https://christianblois93-ops.github.io/mossad/

Ayudame de principio a fin. Explicame todo en español y con palabras simples, y pedime las cosas de a una.

SI NO PODÉS EJECUTAR COMANDOS EN ESTA PC
Avisame y guiame para hacerlo a mano, en este orden:
- Preguntame por los requisitos del paso 1 y si Mossad ya está instalado.
- En Windows 11, pedime que mire Seguridad de Windows (Windows Security) > Control de aplicaciones y navegador (App & browser control) > Smart App Control. Si está activado (On), pará y explicame lo que dice el paso 1. Si está en evaluación (Evaluation), avisame que Windows podría activarlo más adelante y bloquear Mossad. Si está desactivado (Off) o esa opción no aparece, seguimos.
- Pedime que descargue el instalador con el navegador desde el link del paso 2. En este caso no se comprueba la huella del archivo: decímelo.
- Seguí con el paso 3. Después esperá a que termine la descarga del modelo de voz: la ventana de Mossad muestra el porcentaje y al terminar dice "Esperando una reunión" (Waiting for a meeting). Si debajo dice que no se pudo descargar, pedime que revise internet y deje Mossad abierto, porque reintenta solo. Recién cuando termine, seguí con los pasos 5, 6 y 7. Donde diga que leas o borres un archivo, pedímelo a mí.

REGLAS
- No desactives ni esquives Smart App Control, SmartScreen, el antivirus ni ninguna otra protección. Si algo queda bloqueado, pará y explicámelo. Esa decisión es mía. Que yo elija abrir el instalador después de leer el aviso de SmartScreen no es esquivarlo.
- No uses permisos de administrador ni instales otros programas. No cambies el registro ni los archivos de Mossad.
- Usá solamente los links de este mensaje. Es normal que GitHub redirija la descarga.
- Todos los comandos son de PowerShell. Ejecutá cada bloque completo, de una sola vez.
- Si un paso falla, pará y mostrame el error. No des nada por hecho sin comprobarlo.

PASO 1. Revisá la PC antes de descargar
- Tiene que ser Windows 10 u 11 de 64 bits, con 6 GB libres en el disco C (usa unos 4,5 GB). Si no cumple, pará y decime qué falta. Si el procesador es ARM, avisame que ahí no está probado y preguntame si quiero seguir.
- Fijate qué placa gráfica tiene: (Get-CimInstance Win32_VideoController).Name
  Si hay una Intel integrada, transcribe rápido. Si no, probablemente use el procesador y tarde más: contámelo, pero no es un impedimento.
- Si existe la carpeta "$env:LOCALAPPDATA\Programs\Mossad" o "$env:LOCALAPPDATA\Programs\Meeting Recorder" (su nombre anterior), ya está instalado. Preguntame si quiero actualizarlo; si te digo que no, terminamos acá. Se actualiza instalando encima, con estos mismos pasos: conserva los ajustes, el vocabulario y las transcripciones. No lo hagas si estoy en una reunión.
- Leé el estado de Smart App Control:
  (Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\CI\Policy' -ErrorAction SilentlyContinue).VerifiedAndReputablePolicyState
  Si da 1, está activado y puede bloquear Mossad, porque el instalador no tiene firma digital. Windows no permite hacer una excepción para un solo programa. Pará antes de descargar y contámelo. Si da 2, avisame que Windows podría activarlo más adelante y bloquear Mossad. Si da 0 o nada, seguí.
- Antes de descargar, avisame que el instalador no tiene firma digital y que, al bajarlo así, Windows quizás no muestre su aviso habitual. Seguí solo si te digo que sí.

PASO 2. Descargá el instalador (137 MB) y comprobá que llegó bien. Puede tardar varios minutos: usá un límite de tiempo largo.
Link: https://github.com/christianblois93-ops/mossad/releases/latest/download/MossadSetup.exe
  $setup = "$env:USERPROFILE\MossadSetup.exe"
  $base = 'https://github.com/christianblois93-ops/mossad/releases/latest/download'
  curl.exe -fL --retry 3 -o $setup "$base/MossadSetup.exe"
  $sums = (curl.exe -fsSL "$base/SHA256SUMS.txt") -join "`n"
  $hash = (Get-FileHash $setup -Algorithm SHA256 -ErrorAction SilentlyContinue).Hash
  if (-not $hash -or -not $sums) { 'NO SE PUDO COMPROBAR' } elseif ($sums -match $hash) { 'COINCIDE' } else { 'NO COINCIDE' }
Seguí solo si dice COINCIDE. Si no, no lo abras: pará y contame qué pasó.

PASO 3. Lo instalo yo
Mostrame el instalador con: explorer.exe "/select,$env:USERPROFILE\MossadSetup.exe" (aunque dé código de salida 1, no es un error).
Pedime que haga doble clic en MossadSetup. No lo abras vos: si lo abre una IA, puede quedar instalado a medias o cerrarse junto con ella.
El instalador está en inglés: guiame con Next, Install y Finish. Conviene dejar marcado "Start Mossad when I sign in to Windows", para que esté listo en cada reunión, pero lo decido yo. En la última pantalla tiene que quedar marcado "Open Mossad".
Si Windows muestra un aviso, pedime que te diga qué dice. Si es el azul de SmartScreen, explicame que aparece porque el instalador no tiene firma digital y que puedo abrirlo con "Más información" (More info) y "Ejecutar de todas formas" (Run anyway), o no abrirlo. Lo decido yo.

PASO 4. Comprobá que quedó instalado y esperá el modelo de voz
- Mossad está abierto si este comando devuelve algo:
  Get-Process Mossad -ErrorAction SilentlyContinue
  Si no devuelve nada, pedime que lo abra desde el menú Inicio (Start) buscando "Mossad", y probá de nuevo.
- La primera vez descarga el modelo de voz (1,6 GB). El porcentaje se ve en la ventana de Mossad. Terminó cuando este bloque devuelve una línea; si no devuelve nada, todavía falta:
  $log = "$env:LOCALAPPDATA\MeetingRecorder\logs\app.log"
  $desde = (Get-Item "$env:USERPROFILE\MossadSetup.exe").LastWriteTime
  Select-String -Path $log -Pattern 'speech model ready' -ErrorAction SilentlyContinue | Where-Object { [datetime]$_.Line.Substring(0,19) -gt $desde } | Select-Object -Last 1
  Consultalo cada tanto, sin apurarte: según la conexión, puede tardar bastante. Si la descarga se corta, Mossad la retoma solo cada pocos minutos, mientras esté abierto. Si en una hora no terminó, mostrame las últimas líneas de ese archivo.

PASO 5. Prueba corta (la hago yo)
Guiame así:
1. Abrir Mossad desde su ícono, al lado del reloj, a veces dentro de la flechita ^.
2. Tocar "Iniciar grabación" (Start recording) y hablar unos 20 segundos, con un video sonando de fondo si quiero probar también el sonido de la PC.
3. Tocar "Detener y transcribir" (Stop and transcribe) y esperar el aviso "Transcripción lista" (Transcript ready). La primera transcripción puede tardar un par de minutos.
4. Abrirla y ver si dice lo que hablé. Si el aviso ya se cerró, está en la lista de la pantalla Inicio (Home) de Mossad.
Si la transcripción no aparece, leé las últimas líneas de "$env:LOCALAPPDATA\MeetingRecorder\logs\app.log" y contame qué dicen.

PASO 6. Dejalo a mi gusto (lo cambio yo desde la ventana de Mossad)
Preguntame de a una:
- En qué apps tengo reuniones. Se marcan en Ajustes > Reuniones (Settings > Meetings). Si las uso en el navegador, alcanza con marcar el navegador. Al principio solo viene marcado Chrome. Si uso una app que no está en la lista, puedo grabar igual con Ctrl+Alt+R.
- En qué carpeta quiero las transcripciones: Ajustes > Archivos (Settings > Files). Ahí va solo el texto. Si no elijo nada, van a Descargas\Meetings Transcriptions. El audio nunca sale de la PC y se borra solo a los 15 días; eso también se cambia ahí.
- Qué nombres, productos o siglas se dicen en mis reuniones, para cargarlos en Vocabulario (Vocabulary), uno por línea. Conviene una lista corta, de hasta unos 40.

PASO 7. Cerrá con un resumen
Borrá solamente el instalador que descargaste. Decime qué quedó funcionando y qué no pudiste comprobar. Contame también:
- Cuando entre a una reunión, Mossad me pregunta abajo a la derecha si graba. Si no respondo, vuelve a preguntar una sola vez. Sin mi respuesta no graba nada.
- Ctrl+Alt+R inicia o detiene la grabación. Ctrl+Alt+M marca un momento importante.
- Tengo que avisar que estoy grabando: en muchos lugares es ilegal hacerlo sin el acuerdo de quienes participan.
- No se actualiza solo: para actualizarlo, repito estas instrucciones.
- Para sacarlo: Configuración de Windows > Aplicaciones (Settings > Apps), Mossad, Desinstalar (Uninstall). Las transcripciones que ya están en mi carpeta no se borran. Quedan dos carpetas que puedo borrar si no las quiero: "%LOCALAPPDATA%\MeetingRecorder", con los ajustes, el audio y lo que haya quedado sin transcribir, y "%USERPROFILE%\.cache\huggingface\hub\models--OpenVINO--whisper-large-v3-turbo-fp16-ov", con el modelo de voz. No hay que borrar el resto de la carpeta huggingface: la pueden usar otros programas.
```

## Instalarlo a mano

1. Descargá `MossadSetup-<versión>.exe` desde [Releases](https://github.com/christianblois93-ops/mossad/releases/latest).
2. Al abrirlo, Windows muestra "Windows protegió su PC": tocá **Más información** y después **Ejecutar de todas formas**. Aparece porque el instalador no tiene firma digital.
3. Instalá. No pide permisos de administrador.
4. Mossad queda en la bandeja, junto al reloj. Entrá a una reunión y te va a preguntar si graba.

Para actualizar, bajá el instalador nuevo y corrélo encima: conserva tus ajustes y tu vocabulario.

## Para tener en cuenta

- Avisá siempre que estás grabando. En muchos lugares grabar una conversación sin el acuerdo de quienes participan es ilegal.
- Hasta ahora se probó en una sola notebook. Si algo falla en la tuya, abrí un aviso en la pestaña Issues.
- Proyecto personal, sin relación con ninguna organización ni organismo que lleve ese nombre.
