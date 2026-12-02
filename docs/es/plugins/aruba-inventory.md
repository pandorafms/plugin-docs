# Asistente de inventario para Aruba

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El asistente de inventario para Aruba se conecta a un switch Aruba por SSH, entra opcionalmente en modo enable y ejecuta un comando de la CLI. Imprime la salida del comando después de eliminar el prompt y el control de paginación, de modo que el resultado se puede usar en un módulo de inventario de Pandora FMS o procesar con un analizador propio.

El asistente **no es un plugin de monitorización**: no crea agentes, no genera XML de módulos y no analiza la salida del switch. Es la capa de transporte que devuelve la salida bruta de la CLI.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Switches Aruba con acceso SSH y CLI interactiva | `Necesario` | El asistente abre una shell SSH y envía comandos de la CLI |
| Python 3 | `Necesario` | El script es Python 3 |
| Librería Python `paramiko` | `Necesario` | El script importa `paramiko` |
| Contraseña de enable | `Opcional` | Solo se necesita cuando el comando requiere modo enable |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Acceso SSH** desde el host que ejecuta el asistente al switch.
2. **Una cuenta de usuario** que pueda ejecutar el comando de inventario y, cuando sea necesario, entrar en modo enable.
3. **Python 3 y `paramiko`** en el host. En Debian y Ubuntu, `python3-paramiko` proporciona la librería.
4. **Un comando que devuelva texto en la CLI**, como `show version`, `show interfaces` o `show running-config`.

### Instalar el asistente

Copia `pandora_aruba` (o `pandora_aruba.py` si se ejecuta desde el código fuente) al host que lo va a ejecutar y dale permiso de ejecución. El binario empaquetado incluye el intérprete de Python y `paramiko`; la versión de código fuente necesita `paramiko` instalado.

## Configurar

El asistente recibe argumentos posicionales:

```bash
pandora_aruba <direccion> <usuario> <contraseña_ssh> <comando> [contraseña_enable] [espera]
```

| Argumento | Obligatorio | Descripción |
| --- | --- | --- |
| `direccion` | Sí | Dirección IP o nombre del switch. |
| `usuario` | Sí | Usuario de SSH. |
| `contraseña_ssh` | Sí | Contraseña de SSH. |
| `comando` | Sí | Comando de la CLI que se ejecuta, entre comillas si contiene espacios. |
| `contraseña_enable` | No | Contraseña de enable. Cuando se indica, el asistente envía `enable` antes del comando. |
| `espera` | No | Segundos de espera después de cada interacción. Por defecto `1`. Auméntalo en dispositivos lentos. |

Ejemplo:

```bash
pandora_aruba 192.0.2.20 admin '<CONTRASEÑA_SSH>' 'show version'
```

Con modo enable:

```bash
pandora_aruba 192.0.2.20 admin '<CONTRASEÑA_SSH>' 'show running-config' '<CONTRASEÑA_ENABLE>' 2
```

El asistente envía `no page` antes del comando para desactivar la paginación de la CLI, espera al prompt e imprime la salida sin la última línea (el prompt).

### Uso con el inventario de Pandora FMS

La salida es texto bruto de la CLI, así que el asistente encaja en un flujo de inventario de Pandora FMS que ejecute un comando y analice su salida:

1. Instala el asistente en el host que ejecuta la recogida de inventario (normalmente el servidor de Pandora FMS).
2. Crea un módulo de inventario o un script de inventario propio que llame al asistente con la dirección, las credenciales y el comando del switch.
3. Analiza el texto devuelto con el analizador de inventario o con un script propio y asigna los campos a los atributos de inventario que necesites.

El asistente no lee la configuración de Pandora FMS ni conoce los esquemas de inventario. El analizador es una pieza aparte.

## Verificar

Ejecuta un comando de solo lectura a mano:

```bash
pandora_aruba 192.0.2.20 admin '<CONTRASEÑA_SSH>' 'show version'
```

La salida es la respuesta de la CLI, por ejemplo el modelo del switch, la versión de firmware y el tiempo de actividad. Si el comando requiere modo enable, pasa la contraseña de enable como quinto argumento.

## Entender los resultados

- **El asistente devuelve texto, no módulos.** No hay XML, ni agente, ni nombre de módulo.
- **La salida se limpia mínimamente.** Elimina los caracteres `\r` y la última línea (el prompt). No elimina banners, mensajes del día ni ecos del comando; el analizador debe tolerarlos.
- **Un comando por ejecución.** Para recoger varios comandos, ejecuta el asistente una vez por comando o amplíalo.
- **No se verifica la clave de host SSH.** El script usa `AutoAddPolicy`, así que acepta cualquier clave de host. Úsalo solo en una red de gestión de confianza.

## Uso y resolución de problemas

- **`Connection error`** — el switch no es accesible, SSH está deshabilitado, el usuario o la contraseña son incorrectos o la cuenta está bloqueada.
- **`ModuleNotFoundError: No module named 'paramiko'`** — instala `python3-paramiko` o usa el binario empaquetado.
- **La salida está vacía o truncada** — aumenta el valor de `espera`, comprueba que el comando existe en el modo de CLI actual y confirma que el firmware acepta `no page`.
- **El asistente se queda colgado** — el script no tiene timeout. Ejecútalo con un envoltorio como `timeout 60` y revisa el límite de sesiones SSH del switch.
- **Falla el modo enable** — la contraseña de enable es incorrecta o el usuario no puede entrar en modo enable. Revisa la configuración AAA del switch.
- **La salida incluye el eco del comando o un banner** — el analizador debe saltarse esas líneas. El asistente no las elimina.

## Referencia

### Ejecución por línea de comandos

```bash
pandora_aruba <direccion> <usuario> <contraseña_ssh> <comando> [contraseña_enable] [espera]
```

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.aruba` |
| Nombre en el Marketplace | Inventario Aruba |
| Paquete | `pandora_aruba.zip` |
| Tipo | Asistente de inventario, SSH |
| Ejecutable | `pandora_aruba` |
| Licencia | Descarga gratuita |
