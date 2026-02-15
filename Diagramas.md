# ────୨ৎ────Diagramas────୨ৎ────
## Historias de Usuario ☄️

### ᯓ★HU001: Registro

**COMO** estudiante sin acceso al sistema

**QUIERO** registrarme con usuario, contraseña y verificación con código de un solo uso (OTP) con expiración

**PARA** crear mi cuenta y acceder de forma segura.

**Criterios de aceptación:**
- [ ] Permite ingresar usuario, contraseña y confirmar contraseña
- [ ] Valida que el usuario no exista
- [ ] Envía un OTP (correo/SMS/app autenticadora) con expiración
- [ ] Bloquea el OTP cuando expira y permite reenviar
- [ ] Permite reintentar verificación sin perder el formulario
- [ ] Crea la cuenta exitosamente tras validar el OTP
- [ ] Permite iniciar sesión inmediatamente


### ᯓ★HU002: Login

**COMO** usuario registrado

**QUIERO** iniciar sesión con usuario y contraseña

**PARA** acceder a las funcionalidades y contenido.

**Criterios de aceptación:**
- [ ] Permite ingresar usuario y contraseña
- [ ] Valida las credenciales correctamente
- [ ] Muestra mensaje de error si son incorrectas
- [ ] Redirige a la pantalla principal si son correctas
- [ ] Incluye opción "Olvidé mi contraseña"
- [ ] Mantiene la sesión activa


### ᯓ★HU003: Cerrar sesión

**COMO** usuario registrado

**QUIERO** cerrar sesión

**PARA** proteger mi cuenta.

**Criterios de aceptación:**
- [ ] Permite cerrar sesión desde ajustes/perfil
- [ ] Solicita confirmación antes de cerrar sesión
- [ ] Borra tokens de sesión del dispositivo al cerrar sesión
- [ ] Redirige a pantalla de login al finalizar
- [ ] No permite acceder a pantallas privadas sin volver a autenticarse


### ᯓ★HU004: Permisos

**COMO** usuario nuevo

**QUIERO** que la app me solicite permisos que necesite de mi dispositivo

**PARA** usar correctamente la misma.

**Criterios de aceptación:**
- [ ] Solicita permisos solo cuando son necesarios
- [ ] Explica el propósito de cada permiso (cámara, sensores, ubicación, etc)
- [ ] Permite aceptar o rechazar permisos
- [ ] Los permisos pueden cambiarse después en configuración
- [ ] La app funciona aunque se rechacen algunos permisos


### ᯓ★HU005: Tutorial/Instrucciones de uso

**COMO** usuario

**QUIERO** que la app me dé instrucciones de funciones no intuitivas

**PARA** darle el mejor uso posible a la app.

**Criterios de aceptación:**
- [ ] Muestra un tutorial inicial la primera vez que se abre la app
- [ ] Permite saltar el tutorial y acceder luego desde “Ayuda”
- [ ] Incluye guía para calibración de brújula y uso de la vista 360
- [ ] Incluye explicación de privacidad (ubicación en publicaciones)
- [ ] Incluye tips de observación (brillo, adaptación a la oscuridad)
- [ ] El tutorial es corto, visual y dividido por pasos


### ᯓ★HU006: Control de ubicación en publicaciones

**COMO** usuario de la app

**QUIERO** poder activar o desactivar el uso de mi ubicación en publicaciones

**PARA** controlar mi privacidad.

**Criterios de aceptación:**
- [ ] Incluye una opción para activar/desactivar ubicación en publicaciones
- [ ] La configuración se guarda entre sesiones
- [ ] Las publicaciones respetan la configuración elegida
- [ ] El usuario puede cambiar la configuración en cualquier momento
- [ ] Indica visualmente si una publicación incluye ubicación


### ᯓ★HU007: Detección de constelaciones visibles

**COMO** usuario

**QUIERO** que la app detecte mi ubicación y la hora actual

**PARA** calcular qué constelaciones son visibles desde donde estoy.

**Criterios de aceptación:**
- [ ] Detecta ubicación GPS automáticamente
- [ ] Obtiene hora y fecha actual del dispositivo
- [ ] Calcula constelaciones visibles según ubicación y hora
- [ ] Muestra lista de constelaciones visibles
- [ ] Permite ubicación manual si no hay GPS
- [ ] Funciona sin internet usando catálogos precargados
- [ ] Si falta el catálogo offline, solicita descargarlo cuando haya internet (una vez)


### ᯓ★HU008: Sensores

**COMO** usuario

**QUIERO** que la app use brújula, giroscopio, acelerómetro y magnetómetro

**PARA** saber hacia dónde estoy apuntando el teléfono.

**Criterios de aceptación:**
- [ ] Accede a brújula, giroscopio, acelerómetro y magnetómetro
- [ ] Detecta orientación cardinal del dispositivo
- [ ] Detecta inclinación y rotación en tiempo real
- [ ] Muestra visualmente hacia dónde apunta el teléfono
- [ ] Calibra sensores automáticamente si es necesario


### ᯓ★HU009: Guía para calibrar brújula

**COMO** usuario

**QUIERO** que la app me guíe para calibrar la brújula cuando detecte lecturas inestables

**PARA** mejorar la exactitud de la dirección mostrada.

**Criterios de aceptación:**
- [ ] Detecta lecturas inestables o interferencia magnética
- [ ] Muestra aviso y explica por qué ocurre
- [ ] Proporciona pasos claros de calibración
- [ ] Confirma cuando la calibración fue exitosa
- [ ] Permite omitir calibración y continuar con advertencia
- [ ] Reduce el error de orientación tras calibrar


### ᯓ★HU010: Seleccionar constelación desde lista y recibir dirección

**COMO** usuario

**QUIERO** seleccionar una constelación desde una lista y que la app me marque hacia dónde mirar

**PARA** encontrarla más rápido sin buscar a ciegas.

**Criterios de aceptación:**
- [ ] Muestra lista/buscador de constelaciones visibles
- [ ] Permite seleccionar una constelación objetivo
- [ ] Calcula rumbo y elevación hacia la constelación
- [ ] Muestra indicaciones claras para orientar el dispositivo
- [ ] Permite cambiar de objetivo sin salir de la vista


### ᯓ★HU011: Guía hacia constelación

**COMO** usuario

**QUIERO** ver en pantalla una guía de dirección y elevación

**PARA** orientar el celular hacia la constelación deseada.

**Criterios de aceptación:**
- [ ] Muestra indicador de dirección hacia la constelación
- [ ] Muestra indicador de elevación sobre el horizonte
- [ ] Actualiza en tiempo real según movimiento del dispositivo
- [ ] Indica cuando el dispositivo apunta correctamente
- [ ] Usa guías visuales intuitivas
- [ ] Proporciona información al alcanzar el objetivo


### ᯓ★HU012: Vista 360 con overlay de constelaciones

**COMO** usuario

**QUIERO** abrir la vista de observación y ver un overlay con líneas y nombre de la constelación

**PARA** reconocerla visualmente en pantalla.

**Criterios de aceptación:**
- [ ] Permite abrir la vista 360 desde la pantalla principal
- [ ] Muestra overlays (líneas/nombres) sobre la imagen 360 según orientación
- [ ] Permite activar/desactivar etiquetas por comodidad visual
- [ ] Mantiene coherencia entre la guía y lo mostrado en el overlay


### ᯓ★HU013: Interfaz 360 estable

**COMO** usuario

**QUIERO** que la interfaz 360 se mantenga estable mientras muevo el teléfono

**PARA** que la experiencia sea fluida y no se vea inestable la app.

**Criterios de aceptación:**
- [ ] La interfaz 360° responde suavemente al movimiento
- [ ] No presenta saltos bruscos o inestabilidad visual
- [ ] Compensa movimientos involuntarios con suavizado
- [ ] Sin interrupciones entre el movimiento y actualización visual


### ᯓ★HU014: Controles de zoom y brillo en vista de observación

**COMO** usuario

**QUIERO** poder hacer zoom y ajustar el brillo desde la vista de observación

**PARA** mejorar la visibilidad en condiciones de poca luz.

**Criterios de aceptación:**
- [ ] Permite zoom mediante el control en pantalla
- [ ] Permite ajustar brillo dentro de la vista
- [ ] No degrada la estabilidad del overlay


### ᯓ★HU015: Confirmación de alineación con constelación

**COMO** usuario

**QUIERO** que la app me avise cuando estoy alineado con la constelación (señal visual o vibración)

**PARA** confirmar que estoy mirando al lugar correcto.

**Criterios de aceptación:**
- [ ] Muestra señal visual cuando hay alineación correcta
- [ ] Emite vibración al alcanzar alineación
- [ ] La vibración puede desactivarse en configuración
- [ ] Detecta alineación con margen de error configurable
- [ ] Mantiene confirmación mientras está alineado
- [ ] Funciona con diferentes constelaciones


### ᯓ★HU016: Publicar foto de constelación

**COMO** usuario

**QUIERO** publicar una foto de una constelación con descripción

**PARA** compartir mi hallazgo con otros.

**Criterios de aceptación:**
- [ ] Permite tomar foto o seleccionar de galería
- [ ] Incluye campo de descripción
- [ ] Permite etiquetar constelación
- [ ] Guarda automáticamente fecha y hora
- [ ] Adjunta ubicación solo según la elección del usuario (exacta/parcial/ninguna)
- [ ] Muestra vista previa antes de publicar
- [ ] La publicación aparece en el feed de la red social


### ᯓ★HU017: Privacidad de ubicación por publicación

**COMO** usuario

**QUIERO** que al publicar pueda elegir si mostrar ubicación exacta, parcial o ninguna

**PARA** proteger mi privacidad.

**Criterios de aceptación:**
- [ ] Permite elegir entre ubicación exacta, parcial o ninguna
- [ ] Ubicación exacta muestra coordenadas GPS precisas
- [ ] Ubicación parcial muestra solo ciudad/región
- [ ] La configuración aplica por publicación individual
- [ ] Recuerda última opción como predeterminada
- [ ] Puede modificarse en ajustes generales


### ᯓ★HU018: Feed de publicaciones de la comunidad

**COMO** usuario

**QUIERO** ver una sección con publicaciones recientes de otros usuarios

**PARA** descubrir constelaciones y lugares de observación.

**Criterios de aceptación:**
- [ ] Muestra feed con publicaciones recientes de otros usuarios
- [ ] Ordenadas por fecha
- [ ] Muestra foto, descripción, usuario, fecha y ubicación (si aplica)


### ᯓ★HU019: Feed en tiempo real

**COMO** usuario

**QUIERO** ver el feed actualizarse en tiempo real cuando otros publiquen

**PARA** enterarme al momento de observaciones recientes.

**Criterios de aceptación:**
- [ ] Permite refrescar manualmente además de la actualización automática
- [ ] Mantiene orden coherente por fecha/hora


### ᯓ★HU020: Comentarios en publicaciones

**COMO** usuario

**QUIERO** comentar publicaciones

**PARA** hacer preguntas o aportar información sobre la publicación.

**Criterios de aceptación:**
- [ ] Permite escribir y publicar comentarios
- [ ] Muestra nombre de usuario y fecha/hora del comentario
- [ ] Comentarios ordenados cronológicamente


### ᯓ★HU021: Filtrar publicaciones (por constelación / cerca de mí)

**COMO** usuario

**QUIERO** filtrar las publicaciones por constelación o por “cerca de mí”

**PARA** encontrar contenido de mi interés y zona.

**Criterios de aceptación:**
- [ ] Permite filtrar por constelación
- [ ] Permite filtrar por “cerca de mí” si tengo ubicación activada
- [ ] Permite combinar filtros (constelación + fecha, por ejemplo)
- [ ] Muestra filtros activos y permite limpiar con un toque
- [ ] Si no hay permisos de ubicación, explica por qué no está disponible “cerca de mí”


### ᯓ★HU022: Reporte de contenido inapropiado

**COMO** usuario

**QUIERO** reportar una publicación o usuario

**PARA** ayudar a mantener la comunidad libre de contenido inapropiado.

**Criterios de aceptación:**
- [ ] Permite reportar publicaciones y usuarios
- [ ] Muestra lista de motivos de reporte
- [ ] Permite agregar comentario explicativo
- [ ] El reporte es anónimo para otros usuarios
- [ ] Muestra confirmación de reporte enviado
- [ ] Notifica a administradores
- [ ] No permite reportar múltiples veces el mismo contenido de forma consecutiva


### ᯓ★HU023: Bloquear usuario

**COMO** usuario

**QUIERO** bloquear a otro usuario

**PARA** no ver su contenido ni recibir interacciones no deseadas.

**Criterios de aceptación:**
- [ ] Permite bloquear desde perfil o desde una publicación
- [ ] Oculta publicaciones del usuario bloqueado en el feed
- [ ] Evita que el usuario bloqueado comente o reaccione a mi contenido
- [ ] Permite desbloquear desde configuración
- [ ] No notifica al usuario bloqueado


### ᯓ★HU024: Estado “Observando ahora”

**COMO** usuario

**QUIERO** activar un estado temporal de “observando ahora” con duración limitada

**PARA** que otros vean actividad en vivo sin exponer mi ubicación exacta.

**Criterios de aceptación:**
- [ ] Botón para activar/desactivar el estado “observando ahora”
- [ ] Explica qué información se comparte (y cuál no)
- [ ] Expira automáticamente si no se renueva
- [ ] Permite renovar antes de expirar con un toque
- [ ] Por defecto no comparte ubicación exacta 
- [ ] Puede desactivarse por completo desde privacidad


### ᯓ★HU025: Administrador-revisión de reportes y acciones

**COMO** administrador

**QUIERO** revisar reportes y aplicar acciones

**PARA** mantener normas y seguridad en la plataforma.

**Criterios de aceptación:**
- [ ] Muestra lista de reportes con estado
- [ ] Permite ver detalles del contenido/usuario reportado
- [ ] Permite acciones: advertir, ocultar publicación, suspender usuario, banear usuario
- [ ] Registra evidencia y motivo de la acción
- [ ] Notifica al usuario sancionado
