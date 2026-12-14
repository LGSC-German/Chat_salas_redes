# Chat_salas_redes

## Objetivo
 
Diseñar un protocolo propio de capa de aplicación, implementado con sockets y aplicando seguridad.
 
## Descripción
 
Sistema de mensajería interno en modo línea de comandos para una empresa. Debe permitir:
 
- Varios usuarios conectados al mismo tiempo (servidor concurrente, **mínimo 4 usuarios concurrentes**).
- Registro e inicio de sesión con contraseña guardada con **hash y salt**.
- Los mensajes de una sala solo llegan a quienes están en ella.
- Que un intruso en la red no pueda leer ni alterar los mensajes ni suplantar a nadie.
 
## Restricciones
 
### Arquitectura
- Chat **TCP** multiusuario con salas (justificar TCP frente a UDP).
- Interfaz de línea de comandos.
- Servidor concurrente: hilos o `select`/`poll`.
- Mínimo 4 clientes simultáneos.
 
### Funcionalidad
- Manejo correcto de mensajes según el estado de la comunicación.
- Envío de mensajes solo a quienes estén en la misma sala.
- Desconexión abrupta de un cliente sin afectar a los demás.
 
### Seguridad
 
**Nivel A (obligatorio)**
- Registro y login con hash y salt (el salt es una cadena aleatoria y única por usuario, que se agrega a la contraseña antes del hash para que contraseñas iguales den hashes distintos).
- Límite de intentos fallidos.
- Validación de longitud de mensajes y nombres de usuario.
- Documentar: por qué hash es buena opción, cuántos intentos fallidos se permiten, cuánto tiempo queda bloqueado el usuario y cuántos caracteres son válidos por mensaje.
 
**Nivel B**
- Cifrar el canal con TLS y certificado propio, generado con `openssl`.
 
## Protocolo
 
Debe documentar formato de mensaje, lista de comandos y códigos de error (ingreso, comunicación, registro y salida).
 
**Cliente → Servidor (ejemplos)**
 
| Comando | Qué hace |
|---|---|
| `REGISTER nombreUsuario Clave` | Crea una cuenta |
| `QUIT` | Cierra la sesión |
 
**Servidor → Cliente(s) (ejemplos)**
 
| Comando | Qué hace |
|---|---|
| `ERROR 100` | Manda mensaje de error |
| `QUIT` | Cierra la sesión |
 
**Códigos de error (ejemplo)**
 
| Código | Significado |
|---|---|
| 100 | Comando desconocido |
 
**Estados de la sesión (sugeridos):** conectado, autenticado, dentro de una sala.
 
## Análisis con Wireshark
 
- 2 capturas sin cifrar (usuario y mensajes en texto plano).
- 2 capturas con TLS (contenido ilegible).
- Responder: ¿qué IP, puertos y flags TCP se observan?, ¿qué ve un atacante en la misma red?, ¿qué sigue visible aun con cifrado (IP, puertos, tamaños)?
 
## Pendiente de definir
 
- [ ] Lenguaje y librerías
- [ ] Algoritmo de hash y salt
- [ ] Intentos fallidos máximos y tiempo de bloqueo
- [ ] Longitud máxima de mensajes y nombres; caracteres válidos
- [ ] Formato de mensaje
- [ ] Comandos de sala (crear, unirse, salir, listar)
- [ ] Almacenamiento de usuarios
- [ ] Generación del certificado con `openssl`
