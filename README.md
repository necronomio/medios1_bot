Vamos a explicar cómo funciona un pequeño sistema automático que hemos implementado. Su objetivo es monitorear ciertos correos electrónicos y enviarnos alertas automáticas cuando recibimos información importante.

Imaginen que es un "vigilante automático" que revisa el correo por nosotros y nos avisa al instante por teléfono si encuentra algo relevante.

¿Qué hace este código en pocas palabras?
Revisa el correo: Busca correos nuevos (no leídos) que vengan de remitentes específicos y que tengan archivos adjuntos.

Analiza el contenido: Si el correo es de una fuente de inteligencia general, lo escanea para ver si menciona alguna de las localidades que nos interesan (Morón, Merlo, Ituzaingó, Hurlingham).

Envía alertas: Si el correo cumple con las reglas, automáticamente nos envía un mensaje con los detalles a Telegram y a WhatsApp.

Paso a Paso: ¿Cómo lo hace?
1. La Configuración (Los Datos Clave)
Al inicio del código, están los datos de "quién es quién":

BOT_TOKEN y CHAT_ID: Son las credenciales para que el sistema pueda enviar mensajes a nuestro grupo de Telegram.

NUMERO_WA y APIKEY_WA: Son las credenciales para enviar mensajes por WhatsApp.

EMISORES: La lista de direcciones de correo que nos interesan. Por ejemplo, div.mediososint@gmail.com o segdelint@gmail.com.

LOCALIDADES: Las zonas que nos interesan (Morón, Merlo, etc.).

2. La Función Principal: ejecutarProtocoloInteligencia()
Esta es la "cabeza" del sistema. Cada vez que se ejecuta (podemos programarla para que se ejecute cada 5 o 10 minutos), hace lo siguiente:

Paso 1 - Buscar: Va a Gmail y busca correos que cumplan tres condiciones:

Que no estén leídos (is:unread).
Que sean de cualquiera de los remitentes que configuramos.
Que tengan un archivo adjunto (has:attachment).
Paso 2 - Revisar uno por uno: Por cada correo que encuentra, revisa el último mensaje del hilo y su archivo adjunto.

Paso 3 - Decidir si Alerta o No: Aquí es donde el código "piensa". Tiene dos lógicas diferentes:

Lógica A (Fuente General - OSINT): Si el correo viene de div.mediososint@gmail.com, no todo es alerta. Primero, extrae el texto del archivo adjunto (PDF, imagen, Word) y lo lee. Si en ese texto aparece alguna de las localidades que nos interesan, recién ahí genera la alerta. Si no aparece ninguna localidad, la ignora.

Lógica B (Fuentes Directas): Si el correo viene de las direcciones "directas" (como segdelint@gmail.com), la alerta se genera automáticamente, sin necesidad de revisar el contenido. Estas fuentes se consideran de alta prioridad.

Paso 4 - Preparar el Mensaje: Si se decide enviar la alerta, el código arma un mensaje claro que incluye:

Etiqueta: Por ejemplo, "🔍 REPORTE OSINT" o "⚠️ ALTA PRIORIDAD".

Localidad: (Solo para OSINT) Qué localidades se encontraron en el archivo.

Archivo: El nombre del archivo adjunto.

Origen: Quién envió el correo.

Fecha: Cuándo se recibió.

Paso 5 - Enviar las Alertas: Llama a dos funciones para enviar el mensaje:

enviarTelegram(): Manda el texto a nuestro grupo de Telegram.

enviarWhatsApp(): Manda el mismo texto a nuestro número de WhatsApp.

Paso 6 - Marcar como Leído: Finalmente, marca el correo como leído. Esto es importante para que la próxima vez que se ejecute el sistema, no vuelva a procesar el mismo correo.

3. Las Funciones de Soporte (Las "Ayudantes")
extraerTextoDeAdjunto(): Es la función que "lee" los archivos adjuntos. Si el adjunto es una imagen escaneada o un PDF, lo pasa por un sistema de reconocimiento de texto (OCR) para poder buscar las palabras de las localidades.

enviarTelegram() y enviarWhatsApp(): Son las que se encargan de la comunicación. Utilizan servicios externos (Telegram y CallMeBot) para entregar el mensaje a nuestros teléfonos.

Resumen para el Equipo
¿Qué necesitamos saber?	¿Qué hace el sistema?
Configuración	Solo necesitamos actualizar los números de teléfono o correos si cambian. El resto ya está listo.
Disparador	Se ejecuta automáticamente cada pocos minutos. No requiere intervención manual.
Filtro Principal	Solo reacciona a correos de remitentes específicos que tengan adjuntos.
Lógica de Alerta	OSINT: Alerta solo si el adjunto menciona Morón, Merlo, Ituzaingó o Hurlingham.
Direcciones Directas: Alerta siempre.
Entrega	Recibiremos la alerta en Telegram y WhatsApp con el detalle del archivo, el origen y la localidad (si aplica).
