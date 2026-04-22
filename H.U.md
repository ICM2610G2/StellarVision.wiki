## Historias de Usuario ☄️

### HU001: Registro

**COMO** estudiante sin acceso al sistema

**QUIERO** registrarme con usuario, contraseña y verificación

**PARA** crear mi cuenta y acceder de forma segura.

**Criterios de aceptación:**
- Permite ingresar usuario, contraseña y confirmar contraseña
- Valida que el usuario no exista
- Envía un OTP (correo/SMS/app autenticadora) con expiración
- Bloquea el OTP cuando expira y permite reenviar
- Permite reintentar verificación sin perder el formulario
- Crea la cuenta exitosamente tras validar el OTP
- Permite iniciar sesión inmediatamente


### HU002: Login

**COMO** usuario registrado

**QUIERO** iniciar sesión con usuario y contraseña

**PARA** acceder a las funcionalidades y contenido.

**Criterios de aceptación:**
- Permite ingresar usuario y contraseña
- Valida las credenciales correctamente
- Muestra mensaje de error si son incorrectas
- Redirige a la pantalla principal si son correctas
- Incluye opción "Olvidé mi contraseña"
- Mantiene la sesión activa


### HU003: Cerrar sesión

**COMO** usuario registrado

**QUIERO** cerrar sesión

**PARA** proteger mi cuenta.

**Criterios de aceptación:**
- Permite cerrar sesión desde ajustes/perfil
- Solicita confirmación antes de cerrar sesión
- Borra tokens de sesión del dispositivo al cerrar sesión
- Redirige a pantalla de login al finalizar
- No permite acceder a pantallas privadas sin volver a autenticarse


### HU004: Permisos

**COMO** usuario nuevo

**QUIERO** que la app me solicite permisos que necesite de mi dispositivo

**PARA** usar correctamente la misma.

**Criterios de aceptación:**
- Solicita permisos solo cuando son necesarios
- Explica el propósito de cada permiso (cámara, sensores, ubicación, etc)
- Permite aceptar o rechazar permisos
- Los permisos pueden cambiarse después en configuración
- La app funciona aunque se rechacen algunos permisos


### HU005: Control de ubicación en publicaciones

**COMO** usuario de la app

**QUIERO** poder activar o desactivar el uso de mi ubicación en publicaciones

**PARA** controlar mi privacidad.

**Criterios de aceptación:**
- Incluye una opción para activar/desactivar ubicación en publicaciones
- La configuración se guarda entre sesiones
- Las publicaciones respetan la configuración elegida
- El usuario puede cambiar la configuración en cualquier momento
- Indica visualmente si una publicación incluye ubicación


### HU006: Detección de constelaciones visibles

**COMO** usuario

**QUIERO** que la app detecte mi ubicación y la hora actual

**PARA** calcular qué constelaciones son visibles desde donde estoy.

**Criterios de aceptación:**
- Detecta ubicación GPS automáticamente
- Obtiene hora y fecha actual del dispositivo
- Calcula constelaciones visibles según ubicación y hora
- Muestra lista de constelaciones visibles
- Permite ubicación manual si no hay GPS


### HU007: Orientación del dispositivo

**COMO** usuario

**QUIERO** que la app detecte la orientación de mi dispositivo

**PARA** saber hacia dónde estoy apuntando el teléfono durante la observación.

**Criterios de aceptación:**

- La app obtiene información de orientación del dispositivo
- La app muestra al usuario la dirección hacia la que apunta el teléfono
- La información se actualiza durante el uso

### HU008: Movimiento del dispositivo

**COMO** usuario

**QUIERO** que la app detecte los movimientos e inclinación del teléfono

**PARA** entender cómo estoy posicionando el dispositivo al observar.

**Criterios de aceptación:**

- La app registra cambios de inclinación y movimiento
- La app actualiza esta información en tiempo real
- La app presenta esta información de forma comprensible para el usuario

### HU009: Condiciones de iluminación

**COMO** usuario

**QUIERO** que la app evalúe la iluminación del entorno

**PARA** conocer si las condiciones son adecuadas para la observación.

**Criterios de aceptación:**

- La app obtiene datos de luz ambiental
- La app informa al usuario el estado general de iluminación
- La app muestra un indicador de condiciones de observación

### HU010: Gestión de sensores

**COMO** usuario

**QUIERO** que la app gestione correctamente los sensores del dispositivo

**PARA** asegurar un funcionamiento confiable durante la observación.

**Criterios de aceptación:**

- La app accede a los sensores necesarios del dispositivo
- La app verifica su disponibilidad antes de utilizarlos
- La app realiza ajustes o calibraciones cuando sea necesario

### HU011: Guía hacia constelación

**COMO** usuario

**QUIERO** ver en pantalla una guía de dirección y elevación

**PARA** orientar el celular hacia la constelación deseada.

**Criterios de aceptación:**
- Muestra indicador de dirección hacia la constelación
- Muestra indicador de elevación sobre el horizonte
- Actualiza en tiempo real según movimiento del dispositivo
- Indica cuando el dispositivo apunta correctamente
- Usa guías visuales intuitivas
- Proporciona información al alcanzar el objetivo


### HU012: Vista 360 con superposición de constelaciones

**COMO** usuario

**QUIERO** abrir la vista de observación y ver una superposición con líneas y nombre de la constelación

**PARA** reconocerla visualmente en pantalla.

**Criterios de aceptación:**
- Permite abrir la vista 360 desde la pantalla principal
- Muestra la superposición (líneas/nombres) sobre la imagen 360 según orientación
- Permite activar/desactivar etiquetas por comodidad visual
- Mantiene coherencia entre la guía y lo mostrado en la superposición

### HU013: Confirmación de alineación con constelación

**COMO** usuario

**QUIERO** que la app me avise cuando estoy alineado con la constelación (señal visual o vibración)

**PARA** confirmar que estoy mirando al lugar correcto.

**Criterios de aceptación:**
- Muestra señal visual cuando hay alineación correcta
- Emite vibración al alcanzar alineación
- La vibración puede desactivarse en configuración
- Detecta alineación con margen de error configurable
- Mantiene confirmación mientras está alineado
- Funciona con diferentes constelaciones


### HU014: Publicar foto de constelación

**COMO** usuario

**QUIERO** publicar una foto de una constelación con descripción

**PARA** compartir mi hallazgo con otros.

**Criterios de aceptación:**
- Permite tomar foto o seleccionar de galería
- Incluye campo de descripción
- Permite etiquetar constelación
- Guarda automáticamente fecha y hora
- Adjunta ubicación solo según la elección del usuario (exacta/parcial/ninguna)
- Muestra vista previa antes de publicar
- La publicación aparece en el feed de la red social


### HU015: Privacidad de ubicación por publicación

**COMO** usuario

**QUIERO** que al publicar pueda elegir si mostrar ubicación exacta, parcial o ninguna

**PARA** proteger mi privacidad.

**Criterios de aceptación:**
- Permite elegir entre ubicación exacta, parcial o ninguna
- Ubicación exacta muestra coordenadas GPS precisas
- Ubicación parcial muestra solo ciudad/región
- La configuración aplica por publicación individual
- Recuerda última opción como predeterminada
- Puede modificarse en ajustes generales


### HU016: Feed de publicaciones de la comunidad

**COMO** usuario

**QUIERO** ver una sección con publicaciones recientes de otros usuarios

**PARA** descubrir constelaciones y lugares de observación.

**Criterios de aceptación:**
- Muestra feed con publicaciones recientes de otros usuarios
- Ordenadas por fecha
- Muestra foto, descripción, usuario, fecha y ubicación (si aplica)


### HU017: Comentarios en publicaciones

**COMO** usuario

**QUIERO** comentar publicaciones

**PARA** hacer preguntas o aportar información sobre la publicación.

**Criterios de aceptación:**
- Permite escribir y publicar comentarios
- Muestra nombre de usuario y fecha/hora del comentario
- Comentarios ordenados cronológicamente


### HU018: Filtrar publicaciones (por constelación / cerca de mí)

**COMO** usuario

**QUIERO** filtrar las publicaciones por constelación o por “cerca de mí”

**PARA** encontrar contenido de mi interés y zona.

**Criterios de aceptación:**
- Permite filtrar por constelación
- Permite filtrar por “cerca de mí” si tengo ubicación activada
- Permite combinar filtros (constelación + fecha, por ejemplo)
- Muestra filtros activos y permite limpiar con un toque
- Si no hay permisos de ubicación, explica por qué no está disponible “cerca de mí”


### HU019: Mapa de observación

**COMO** usuario

**QUIERO** visualizar un mapa con mi ubicación y lugares con buena vista

**PARA** explorar zonas de observación.

**Criterios de aceptación:**
- Muestra mapa
- Muestra ubicación actual
- Muestra marcadores de lugares con ubicación
- Permite abrir imagen panorámica desde marcador
