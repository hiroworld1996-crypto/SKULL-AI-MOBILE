SKULL AI MOBILE — EDICIÓN INDEPENDIENTE
=======================================

Esta es una aplicación web progresiva (PWA) estática. Está diseñada para instalarse desde Chrome en Android y funcionar sin mantener una computadora encendida.

QUÉ INCLUYE
- Chat con modelos Gemini mediante la API oficial de Google.
- Selector de modelos: Gemini 2.5 Flash, Flash-Lite y Pro (la disponibilidad depende de tu cuenta y de la API).
- Modos General, Programador, Profesor, Revisor, Breve y Creativo.
- Historial local de conversaciones.
- Memoria local editable.
- Adjuntar archivos de texto, código, PDF e imágenes compatibles.
- Dictado por voz si el navegador admite Web Speech API.
- Exportación de conversaciones y memoria.
- Interfaz móvil negro/rojo y PWA instalable.
- Caché de interfaz para abrir la app sin conexión; la IA necesita Internet.

REQUISITO PARA USAR LA IA
1. Obtén tu propia clave en https://aistudio.google.com/app/apikey.
2. Publica esta carpeta en un alojamiento HTTPS estático, por ejemplo GitHub Pages.
3. Abre la URL en Chrome desde tu Android.
4. En SKULL AI entra en Ajustes, pega la clave y pulsa Guardar clave.
5. Pulsa Probar conexión. Luego vuelve a Conversación.
6. Para instalar, usa el botón de instalación si aparece o Chrome > menú ⋮ > Añadir a pantalla de inicio.

IMPORTANTE SOBRE CLAVES Y PRIVACIDAD
- La clave API se guarda en localStorage del navegador de ese dispositivo. No está protegida como un secreto de servidor; cualquier persona con acceso al navegador/dispositivo y conocimientos técnicos podría extraerla. No uses esta arquitectura para distribuir públicamente la app con una clave compartida.
- Las solicitudes se envían directamente desde el navegador a Google Gemini. Revisa las condiciones, límites y posibles costos de tu cuenta/API.
- Los chats y notas se guardan en el almacenamiento local del navegador. No se sincronizan entre dispositivos. Exporta una copia periódicamente.
- No subas información sensible o confidencial.

PUBLICAR EN GITHUB PAGES
1. Descomprime el ZIP.
2. Sube el contenido de esta carpeta a la raíz de un repositorio GitHub (index.html debe quedar en la raíz).
3. En Settings > Pages, selecciona Deploy from a branch, la rama principal y / (root).
4. Espera a que GitHub Pages publique la URL HTTPS.
5. Abre esa URL en Chrome Android e instala la app.

LIMITACIONES HONESTAS
- La app es independiente de PC, pero requiere Internet para responder con Gemini.
- La API de Gemini no es Ollama y no importa automáticamente modelos locales ni el historial de escritorio.
- Los comandos que ejecutaban Java/Python en el PC no se ejecutan en el teléfono desde esta web. SKULL AI puede escribir, explicar y revisar código, pero no ejecutar proyectos locales.
- La función «consulta web» es una instrucción al modelo; esta entrega no integra un motor de búsqueda independiente ni garantiza resultados web en vivo.
- Los PDF e imágenes se adjuntan a la solicitud de Gemini; formatos no admitidos deben convertirse a texto.
- La disponibilidad de modelos y funciones depende de la API de Google y puede cambiar.

SOLUCIÓN DE PROBLEMAS
- API key inválida: genera otra en AI Studio y vuelve a guardarla.
- Modelo no disponible: prueba Gemini 2.5 Flash.
- No instala: confirma que la web se abre por HTTPS y actualiza Chrome.
- No responde sin Internet: normal; el caché conserva la interfaz, no el servicio de IA.
