# Práctica 2


## 1. Escenario

Vas a desplegar en apache2 una página para una empresa en la que:

- Todo el tráfico debe ir cifrado.
- La página principal debe ser accesible por cualquier empleado identificado.
- Existe un área reservada con documentación sensible que solo puede consultar el personal administrador.

## 2. Requisitos

### 2.1 Sitio virtual HTTPS

1. Crea un VirtualHost con el nombre de dominio **`portal.local`**.
2. El sitio debe responder por el puerto **443** y utilizar un **certificado autofirmado** generado por ti.
3. El certificado debe cumplir lo siguiente:
   - Clave RSA de al menos 2048 bits.
   - Validez de 365 días.
   - Campo *Common Name* (CN) igual al nombre de dominio del sitio.
   - Datos de organización a tu elección (país, organización, etc.).
4. Guarda el certificado y la clave en ubicaciones coherentes del sistema y protege adecuadamente los permisos de la clave privada.
5. Habilita los módulos necesarios y el sitio, y comprueba que la configuración es sintácticamente correcta antes de recargar el servicio.
6. Activa el site (`a2ensite`)

### 2.2 Usuarios

Crea dos usuarios de autenticación básica utilizando la herramienta `htpasswd`:

| Usuario | Rol | Contraseña |
| --- | --- | --- |
| `regular` | Usuario común | A tu elección |
| `admin` | Administrador | A tu elección |

- El fichero de contraseñas **no** debe estar dentro del directorio público del sitio web.

### 2.3 Landing page (página principal)

- Debe existir un `index.html` con un mensaje de bienvenida personalizado.
- El acceso exigirá **autenticación**.
- Podrán entrar **tanto `regular` como `admin`**.
- La página incluirá un **enlace** a un documento situado en el área privada (ver apartado siguiente).

### 2.4 Área privada

- Crea dentro del sitio una carpeta privada (por ejemplo, con el nombre `privado`) que contenga al menos un archivo (HTML, PDF o TXT) con contenido de tu elección.
- Al acceder a ese recurso, el navegador **volverá a pedir credenciales**.
- **Solo el usuario `admin`** podrá acceder. El usuario `regular`, aun estando correctamente identificado, debe recibir un error de acceso denegado.

### 2.5 Verificación del certificado

Desde la línea de comandos, utiliza `openssl s_client` para conectarte al servidor y comprobar el certificado. Debes ser capaz de identificar y documentar:

- El sujeto (*subject*) y el emisor (*issuer*) del certificado, y explicar por qué coinciden.
- Las fechas de inicio y caducidad.
- El protocolo TLS negociado y la suite de cifrado utilizada.
- El código de resultado de la verificación (*Verify return code*) y qué significa en este caso.
