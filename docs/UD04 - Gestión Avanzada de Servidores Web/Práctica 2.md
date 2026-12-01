# Práctica Apache2: sitio HTTPS con certificado autofirmado y control de acceso

**Asignatura:** Servicios de red / Administración de sistemas operativos **Duración estimada:** 2 horas **Entorno:** Máquina virtual o contenedor con Linux (Debian/Ubuntu) y Apache2 instalado

## 1. Objetivos

Al finalizar la práctica el alumno será capaz de:

- Configurar un sitio virtual en Apache2 que funcione exclusivamente bajo HTTPS.
- Generar y utilizar un certificado autofirmado.
- Gestionar usuarios con autenticación básica mediante ficheros de contraseñas.
- Aplicar distintos niveles de acceso a diferentes recursos del mismo sitio.
- Verificar el certificado servido por el servidor desde la línea de comandos.

## 2. Escenario

La empresa **MiEmpresa** necesita un pequeño portal interno que cumpla estos requisitos:

- Todo el tráfico debe ir cifrado.
- La página principal debe ser accesible por cualquier empleado identificado.
- Existe un área reservada con documentación sensible que solo puede consultar el personal administrador.

Tu tarea es montar este portal en Apache2.

## 3. Requisitos

### 3.1 Sitio virtual HTTPS

1. Crea un sitio virtual propio (no modifiques el sitio por defecto) con el nombre de dominio **`portal.local`**.
2. El sitio debe responder por el puerto **443** y utilizar un **certificado autofirmado** generado por ti.
3. El certificado debe cumplir lo siguiente:
   - Clave RSA de al menos 2048 bits.
   - Validez de 365 días.
   - Campo *Common Name* (CN) igual al nombre de dominio del sitio.
   - Datos de organización a tu elección (país, organización, etc.).
4. Guarda el certificado y la clave en ubicaciones coherentes del sistema y protege adecuadamente los permisos de la clave privada.
5. Habilita los módulos necesarios y el sitio, y comprueba que la configuración es sintácticamente correcta antes de recargar el servicio.
6. Haz que el nombre `portal.local` se resuelva en tu máquina.

### 3.2 Usuarios

Crea dos usuarios de autenticación básica utilizando la herramienta `htpasswd`:

| Usuario | Rol | Contraseña |
| --- | --- | --- |
| `regular` | Usuario común | A tu elección |
| `admin` | Administrador | A tu elección |

- El fichero de contraseñas **no** debe estar dentro del directorio público del sitio web.
- Debe tener permisos que impidan su lectura por usuarios no autorizados, pero que permitan a Apache leerlo.

### 3.3 Landing page (página principal)

- Debe existir un `index.html` con un mensaje de bienvenida personalizado.
- El acceso exigirá **autenticación**.
- Podrán entrar **tanto `regular` como `admin`**.
- La página incluirá un **enlace** a un documento situado en el área privada (ver apartado siguiente).

### 3.4 Área privada

- Crea dentro del sitio una carpeta privada (por ejemplo, con el nombre `privado`) que contenga al menos un archivo (HTML, PDF o TXT) con contenido de tu elección.
- Al acceder a ese recurso, el navegador **volverá a pedir credenciales**.
- **Solo el usuario `admin`** podrá acceder. El usuario `regular`, aun estando correctamente identificado, debe recibir un error de acceso denegado.

### 3.5 Verificación del certificado

Desde la línea de comandos, utiliza `openssl s_client` para conectarte al servidor y comprobar el certificado. Debes ser capaz de identificar y documentar:

- El sujeto (*subject*) y el emisor (*issuer*) del certificado, y explicar por qué coinciden.
- Las fechas de inicio y caducidad.
- El protocolo TLS negociado y la suite de cifrado utilizada.
- El código de resultado de la verificación (*Verify return code*) y qué significa en este caso.

## 4. Pruebas que debes realizar

Documenta con capturas de pantalla o con la salida de los comandos las siguientes comprobaciones:

| N.º | Prueba | Resultado esperado |
| --- | --- | --- |
| 1 | Acceder a `https://portal.local` sin credenciales | Se solicita autenticación |
| 2 | Acceder a la landing con el usuario `regular` | Acceso permitido |
| 3 | Acceder a la landing con el usuario `admin` | Acceso permitido |
| 4 | Acceder al archivo privado con `regular` | Acceso denegado (error 403) |
| 5 | Acceder al archivo privado con `admin` | Acceso permitido |
| 6 | Acceder con credenciales erróneas | Acceso rechazado (error 401) |
| 7 | Conexión con `openssl s_client` | Se muestra el certificado y la información de la sesión TLS |

## 5. Ampliaciones opcionales

- Redirigir automáticamente todo el tráfico del puerto 80 al 443.
- Crear un registro de accesos (*log*) independiente para este sitio.
- Deshabilitar protocolos TLS obsoletos y comprobar el efecto con `openssl s_client`.
- Mostrar en el navegador el detalle del certificado y explicar por qué aparece la advertencia de seguridad.

## 6. Entregables

Entrega un único documento (PDF) que contenga:

1. Los ficheros de configuración relevantes del sitio virtual.
2. Una breve explicación de cada paso realizado y de las decisiones tomadas.
3. La tabla de pruebas del apartado 4 completada con evidencias.
4. La salida de `openssl s_client` junto con el análisis solicitado en el apartado 3.5.
5. Respuestas a las preguntas de reflexión.

## 7. Preguntas de reflexión

1. ¿Qué diferencia hay entre un certificado autofirmado y uno emitido por una autoridad de certificación reconocida?
2. ¿Por qué la autenticación básica debe usarse siempre junto con HTTPS?
3. ¿Qué diferencia hay entre los códigos de error 401 y 403?
4. ¿Qué ocurriría si la clave privada del servidor quedara expuesta?
5. ¿Por qué es recomendable guardar el fichero de contraseñas fuera del directorio público?

## 8. Criterios de evaluación

| Apartado | Puntuación |
| --- | --- |
| Sitio virtual HTTPS y certificado correctos | 2 puntos |
| Creación de usuarios y gestión del fichero de contraseñas | 1,5 puntos |
| Autenticación en la landing page | 1,5 puntos |
| Área privada restringida al administrador | 2 puntos |
| Verificación con `openssl s_client` y su análisis | 1,5 puntos |
| Documentación y respuestas a las preguntas | 1,5 puntos |
| **Total** | **10 puntos** |

*Las ampliaciones opcionales pueden sumar hasta 1 punto extra.*
