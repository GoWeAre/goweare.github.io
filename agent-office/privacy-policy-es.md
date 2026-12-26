# Política de privacidad de CozyBusy

**Fecha de entrada en vigor: 2026-12-26**

---

**Operador:** GoWeAre · **Contacto:** go.we.are.official@gmail.com

CozyBusy ("la aplicación") es una aplicación para Windows y Mac que se ejecuta únicamente en su computadora. El operador no recopila, transmite ni vende sus datos personales a través de la aplicación.

**Qué lee la aplicación.** Los registros de sesión locales de las herramientas de programación con IA que usted conecte, es decir, Claude Code, Codex, Antigravity, Gemini CLI, OpenCode y Cursor (nombres de proyecto, estado de las tareas, marcas de tiempo, actividad de solicitudes y herramientas, uso) para mostrarlos en pantalla y en notificaciones. Los registros originales nunca se modifican y la aplicación no llama a ningún modelo de IA. Los archivos de la carpeta de trabajo de una sesión solo se leen cuando usted solicita una vista previa.

**Información de las ventanas de trabajo.** La aplicación lee información de las ventanas para vincular, abrir y organizar sus ventanas de trabajo, y para omitir el aviso de finalización de un trabajo que ya está viendo. En Windows, comprueba los títulos y los nombres de programa de las ventanas abiertas para seleccionar las de IDE y terminal compatibles, y no conserva información de las demás. En Mac, lee los títulos de las ventanas de IDE y terminal compatibles solo si usted concede el permiso de Accesibilidad. Al organizar ventanas también usa su posición y tamaño. Un vínculo de ventana guarda solo los números de ventana y de proceso y la hora de inicio del programa, no el título. La aplicación no captura el contenido de las ventanas y nada de esto se envía al operador.

**Qué se guarda en su computadora.** Las rutas de las carpetas conectadas, la distribución de los pisos, la configuración de pantalla y notificaciones, los apodos y notas de las sesiones, los vínculos de ventanas y el progreso de la decoración de la oficina se guardan en `%LOCALAPPDATA%\AgentOffice` en Windows y en `~/Library/Application Support/AgentOffice` en Mac. En Mac, macOS guarda la configuración de pantalla y la caché en `~/Library/WebKit/com.goweare.agentoffice` y `~/Library/Caches/com.goweare.agentoffice`. Nada de esto se envía al operador.

**Envío de datos.** La aplicación no contiene herramientas de análisis, publicidad, servidor de cuentas ni carga de registros. La interfaz y el recopilador se comunican solo dentro de esta computadora (127.0.0.1). Windows, macOS, Microsoft Store, Steam, WebView2 y cada herramienta de programación con IA tratan los datos según sus propias políticas.

**Sincronización opcional de la partida guardada.** Si Steam Cloud está activado o usted selecciona una carpeta sincronizada, como OneDrive, el cliente de sincronización correspondiente (Steam, OneDrive, etc.) transfiere un archivo de guardado compartido. Contiene los nombres de la oficina y de la mascota, el idioma de la interfaz, la iluminación y el tema, el aspecto del personal, del usuario y de las mascotas, los muebles adquiridos, la decoración del vestíbulo, los diseños guardados, el progreso de la vida de oficina y los nombres de los álbumes. No incluye los registros de sesión originales, las rutas de proyectos, la decoración de los pisos de cada proyecto, los apodos y notas de las sesiones ni los vínculos de ventanas. La transferencia y la conservación se rigen por la política de cada proveedor; el operador no recibe su archivo de guardado. Desconectar la sincronización o eliminar los datos de su computadora no elimina las copias ya subidas a la nube.

**Eliminación.** Al desinstalar la aplicación de Microsoft Store se elimina el almacenamiento local del paquete, pero puede quedar una carpeta `%LOCALAPPDATA%\AgentOffice` creada por una versión ZIP anterior. En la versión de Steam o ZIP para Windows, cierre completamente la aplicación y elimine la carpeta `%LOCALAPPDATA%\AgentOffice` para borrar los datos que creó. En Mac, cierre completamente la aplicación desde la barra de menús y elimine las carpetas `~/Library/Application Support/AgentOffice`, `~/Library/WebKit/com.goweare.agentoffice` y `~/Library/Caches/com.goweare.agentoffice`. Si la carpeta de datos se conserva, al reinstalar con el mismo usuario se mantiene el progreso. Los registros de sesión originales no se eliminan y los administra cada herramienta de programación.

**Contacto.** Los comentarios que nos envíe por correo electrónico se usan solo para responderle y se eliminan si lo solicita. No envíe registros de sesión sin procesar, claves de API ni rutas completas.

**Cambios.** Si alguna función llegara a requerir el envío de datos fuera de su computadora, primero se actualizará esta política y la aplicación le pedirá su consentimiento.
