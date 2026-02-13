# ────୨ৎ────Diagramas────୨ৎ────

## Historias de Usuario ☄️

### ᯓ★HU001: Registro

**COMO** estudiante sin acceso al sistema 

**QUIERO** registrarme con usuario, contraseña y preguntas de seguridad 

**PARA** que cree mi cuenta y pueda ingresar.

**Criterios de aceptación:**
- [ ] Permite ingresar usuario, contraseña y confirmar contraseña
- [ ] Valida que el usuario no exista
- [ ] Solicita seleccionar y responder 2 preguntas de seguridad
- [ ] Crea la cuenta exitosamente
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

### ᯓ★HU003: Permisos

**COMO** usuario nuevo 

**QUIERO** que la app me solicite permisos que necesite de mi dispositivo 

**PARA** usar correctamente la misma.

**Criterios de aceptación:**
- [ ] Solicita permisos solo cuando son necesarios
- [ ] Explica el propósito de cada permiso
- [ ] Permite aceptar o rechazar permisos
- [ ] La app funciona aunque se rechacen algunos permisos
- [ ] Los permisos pueden cambiarse después en configuración

### ᯓ★HU004: Control de Ubicación en Publicaciones

**COMO** usuario de la app

**QUIERO** poder activar o desactivar el uso de mi ubicación en publicaciones 

**PARA** controlar mi privacidad.

**Criterios de aceptación:**
- [ ] Incluye toggle para activar/desactivar ubicación en publicaciones
- [ ] La configuración se guarda entre sesiones
- [ ] Las publicaciones respetan la configuración elegida
- [ ] El usuario puede cambiar la configuración en cualquier momento
- [ ] Indica visualmente si una publicación incluye ubicación

### ᯓ★HU005: Detección de constelaciones visibles

**COMO** usuario 

**QUIERO** que la app detecte mi ubicación y la hora actual 

**PARA** calcular que constelaciones son visibles desde donde estoy.

**Criterios de aceptación:**
- [ ] Detecta ubicación GPS automáticamente
- [ ] Obtiene hora y fecha actual del dispositivo
- [ ] Calcula cuerpos celestes visibles según ubicación y hora
- [ ] Muestra lista de cuerpos celestes visibles
- [ ] Permite ubicación manual si no hay GPS
- [ ] Funciona sin internet

### ᯓ★HU006: Sensores

**COMO** usuario

**QUIERO** que la app use brújula, giroscopio, acelerómetro y magnetómetro

 **PARA** saber hacia donde estoy apuntando el teléfono.

**Criterios de aceptación:**
- [ ] Accede a brújula, giroscopio, acelerómetro y magnetómetro
- [ ] Detecta orientación cardinal del dispositivo
- [ ] Detecta inclinación y rotación en tiempo real
- [ ] Muestra visualmente hacia dónde apunta el teléfono
- [ ] Calibra sensores automáticamente si es necesario

### ᯓ★HU007: Guía hacia constelación

**COMO** usuario

**QUIERO** ver en pantalla una guía de dirección y elevación 

**PARA** orientar el celular hacia la constelación deseada.

**Criterios de aceptación:**
- [ ] Muestra indicador de dirección hacia la constelación
- [ ] Muestra indicador de elevación sobre el horizonte
- [ ] Actualiza en tiempo real según movimiento del dispositivo
- [ ] Indica cuando el dispositivo apunta correctamente
- [ ] Usa guías visuales intuitivas (flechas, etc.)
- [ ] Proporciona feedback al alcanzar el objetivo

### ᯓ★HU008: Interfaz 360 estable

**COMO** usuario 

**QUIERO** que la interfaz 360 se mantenga estable mientras muevo el teléfono 

**PARA** que la experiencia sea fluida y no se vea inestable la app.

**Criterios de aceptación:**
- [ ] La interfaz 360° responde suavemente al movimiento
- [ ] No presenta saltos bruscos o inestabilidad visual
- [ ] Compensa movimientos involuntarios (temblor)
- [ ] Sin lag entre movimiento y actualización visual

### ᯓ★HU009: Confirmación de alineación con constelación

**COMO** usuario 

**QUIERO** que la app me avise cuando estoy alineado con la constelación (señal visual o vibración) 

**PARA** confirmar que estoy mirando al lugar correcto.

**Criterios de aceptación:**
- [ ] Muestra señal visual cuando hay alineación correcta
- [ ] Emite vibración al alcanzar alineación
- [ ] La vibración puede desactivarse en configuración
- [ ] Detecta alineación con margen de error
- [ ] Mantiene confirmación mientras está alineado
- [ ] Funciona con diferentes constelaciones

### ᯓ★HU010: Publicar foto de constelación

**COMO** usuario 

**QUIERO** publicar una foto de una constelación con descripción 

**PARA** compartir mi hallazgo con otros.

**Criterios de aceptación:**
- [ ] Permite tomar foto o seleccionar de galería
- [ ] Incluye campo de descripción
- [ ] Permite etiquetar tipo de constelación
- [ ] Guarda automáticamente fecha, hora y ubicación
- [ ] Muestra vista previa antes de publicar
- [ ] La publicación aparece en el feed de la red social

### ᯓ★HU011: Privacidad de Ubicación en Publicaciones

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

### ᯓ★HU012: Feed de Publicaciones de la Comunidad

**COMO** usuario 

**QUIERO** ver una sección con publicaciones recientes de otros usuarios 

**PARA** descubrir constelaciones y lugares de observación.

**Criterios de aceptación:**
- [ ] Muestra feed con publicaciones recientes de otros usuarios
- [ ] Ordenadas por fecha (más recientes primero)
- [ ] Muestra foto, descripción, usuario, fecha y ubicación
- [ ] Permite scroll infinito para cargar más
- [ ] Actualiza automáticamente y permite refresh manual

### ᯓ★HU013: Comentarios en Publicaciones

**COMO** usuario 

**QUIERO** comentar publicaciones

**PARA** hacer preguntas o aportar información sobre la publicación.

**Criterios de aceptación:**
- [ ] Permite escribir y publicar comentarios
- [ ] Muestra nombre de usuario y fecha/hora del comentario
- [ ] Comentarios ordenados cronológicamente
- [ ] Permite editar y eliminar comentarios propios
- [ ] El autor de la publicación puede moderar comentarios
- [ ] Muestra contador de comentarios
- [ ] Notifica al autor cuando recibe comentarios

### ᯓ★HU014: Reporte de Contenido Inapropiado

**COMO** usuario 

**QUIERO** reportar una publicación o usuario

**PARA** ayudar a mantener la comunidad libre de contenido inapropiado.

**Criterios de aceptación:**
- [ ] Permite reportar publicaciones y usuarios
- [ ] Muestra lista de motivos de reporte
- [ ] Permite agregar comentario explicativo
- [ ] El reporte es anónimo
- [ ] Muestra confirmación de reporte enviado
- [ ] Notifica a administradores
- [ ] No permite reportar múltiples veces lo mismo