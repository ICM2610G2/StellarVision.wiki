# ────୨ৎ────Diagramas────୨ৎ────

## Historias de Usuario ☄️

### ᯓ★HU001: Autenticación y Cuenta

**COMO** estudiante sin acceso al sistema 

**QUIERO** registrarme con usuario, contraseña y preguntas de seguridad 

**PARA** que cree mi cuenta y pueda ingresar.

**Criterios de aceptación:**
- [ ] Permite ingresar usuario, contraseña y confirmar contraseña
- [ ] Valida que el usuario no exista
- [ ] Solicita seleccionar y responder 2 preguntas de seguridad
- [ ] Crea la cuenta exitosamente
- [ ] Permite iniciar sesión inmediatamente

### ᯓ★HU002: Autenticación y Cuenta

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

### ᯓ★HU003: Permisos y Configuración Inicial

**COMO** usuario nuevo 

**QUIERO** que la app me solicite permisos que necesite de mi dispositivo 

**PARA** usar correctamente la misma.

**Criterios de aceptación:**
- [ ] Solicita permisos solo cuando son necesarios
- [ ] Explica el propósito de cada permiso
- [ ] Permite aceptar o rechazar permisos
- [ ] La app funciona aunque se rechacen algunos permisos
- [ ] Los permisos pueden cambiarse después en configuración

### ᯓ★HU004: Permisos y Configuración Inicial

**COMO** usuario 

**QUIERO** poder activar o desactivar el uso de mi ubicación en publicaciones 

**PARA** controlar mi privacidad.

**Criterios de aceptación:**
- [ ] Incluye toggle para activar/desactivar ubicación en publicaciones
- [ ] La configuración se guarda entre sesiones
- [ ] Las publicaciones respetan la configuración elegida
- [ ] El usuario puede cambiar la configuración en cualquier momento
- [ ] Indica visualmente si una publicación incluye ubicación

### ᯓ★HU005: Detección de cuerpos celestes por ubicación + sensores

**COMO** usuario 

**QUIERO** que la app detecte mi ubicación y la hora actual 

**PARA** calcular que cuerpos celestes son visibles desde donde estoy.