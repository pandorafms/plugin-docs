# Integración con Pushover

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

La integración con Pushover envía las alertas de Pandora FMS a Pushover, que las entrega como notificaciones push a los dispositivos móviles y clientes de escritorio de los usuarios configurados. Cada ejecución envía una notificación a través de la API de mensajes de Pushover y termina.

El script envía un título, un mensaje, una prioridad y, opcionalmente, una URL complementaria, el nombre de un dispositivo, un sonido de notificación y una imagen adjunta. No lee datos de Pandora FMS por sí mismo: es un comando de alerta, así que los valores que envía proceden de la acción de alerta que lo invoca.

## Preparar el servicio externo

1. Crea una cuenta en Pushover o inicia sesión en <https://pushover.net>.
2. Registra una aplicación en el panel de Pushover. La aplicación proporciona el **token de API** (`--token`).
3. Copia la **clave de usuario** o **clave de grupo** del destinatario (`--user`). Está visible en el panel de Pushover.
4. Si la notificación debe ir a un único dispositivo, anota el nombre del dispositivo que aparece en el panel (`--device`).
5. Si el mensaje incluye una imagen, colócala en el servidor de Pandora FMS y anota su ruta, nombre de fichero y formato.

## Configurar Pandora FMS

Crea un comando de alerta en **Alertas → Comandos** que ejecute el script con los parámetros necesarios. El comando recibe los valores de la alerta a través de sus campos; la consola sustituye `_fieldN_` en el momento de la ejecución.

Comando de ejemplo:

```text
/usr/share/pandora_server/util/plugin/pandora_pushover --token <APP_TOKEN> --user <USER_KEY> --message "_field1_" --title "_field2_" --priority 1
```

| Campo | Significado | Ejemplo |
| --- | --- | --- |
| `_field1_` | Cuerpo de la notificación. Usa las macros de alerta que necesites, como el agente, el módulo y el valor actual | `Agente _agent_ módulo _module_ en CRITICAL` |
| `_field2_` | Título de la notificación | `Alerta de Pandora FMS` |

El resto de opciones se pueden fijar en el comando o exponer como campos adicionales:

| Opción | Obligatoria | Valor por defecto | Descripción |
| --- | --- | --- | --- |
| `--token` | Sí | — | Token de API de la aplicación de Pushover. |
| `--user` | Sí | — | Clave de usuario o de grupo de Pushover. |
| `--message` | Sí | — | Cuerpo de la notificación. |
| `--title` | No | Nombre de la aplicación | Título de la notificación. |
| `--priority` | No | `0` | Prioridad de `-2` a `2`. La prioridad `2` exige `--retry` y `--expire`. |
| `--retry` | Con prioridad `2` | — | Segundos entre reintentos, mínimo `30`. |
| `--expire` | Con prioridad `2` | — | Segundos durante los que se reintenta, máximo `10800`. |
| `--html` | No | `0` | `1` activa HTML en el mensaje. |
| `--timestamp` | No | Hora actual | Marca de tiempo Unix que se muestra en lugar de la hora de recepción. |
| `--url` | No | — | URL complementaria que se muestra con el mensaje. |
| `--url_title` | No | — | Título de la URL complementaria. |
| `--device` | No | Todos los dispositivos | Envía solo al dispositivo indicado. |
| `--sound` | No | `pushover` | Nombre del sonido de Pushover. |
| `--attachment` | No | — | Imagen adjunta con el formato `<ruta>|<nombre>|<formato>`, por ejemplo `/var/lib/pandora/alert.png|alert.png|png`. |

Después crea una acción de alerta que use el comando y asígnala a los módulos o plantillas que deban notificar a Pushover. La acción proporciona los campos declarados por el comando.

## Verificar

Ejecuta el comando a mano con un token y una clave de usuario de prueba:

```bash
/usr/share/pandora_server/util/plugin/pandora_pushover --token <APP_TOKEN> --user <USER_KEY> --message "Prueba desde Pandora FMS" --title "Prueba de Pandora FMS"
```

Una ejecución correcta imprime `Your notification has been received and queued. Well done.` y termina con estado `0`. La notificación aparece en la aplicación o el dispositivo de Pushover.

Una ejecución manual con un token inválido imprime el error de Pushover y termina con un estado distinto de cero, porque el script llama a `raise_for_status()` después de la petición.

## Entender la integración

- **Una notificación por ejecución.** El script no guarda estado y no agrupa ni deduplica mensajes.
- **La acción de alerta decide el contenido.** El script solo formatea y envía los valores que recibe; no añade por sí mismo el agente, el módulo ni la severidad.
- **La prioridad `2` es una notificación de emergencia.** Se repite hasta que el usuario la confirma o se alcanza `--expire`, así que úsala solo para alertas que requieran atención inmediata.
- **Los adjuntos se leen en el servidor de Pandora FMS.** La ruta de `--attachment` se resuelve en el host que ejecuta el comando de alerta, no en el dispositivo que recibe la notificación.

## Resolución de problemas

- **`Your input was invalid`** — el token, la clave de usuario u otro parámetro obligatorio es incorrecto, o la aplicación ha agotado su cuota mensual. El script no reintenta porque la petición no puede funcionar hasta que cambie la entrada.
- **`You were unable to connect to our API`** — Pushover no está disponible temporalmente o el servidor no tiene salida HTTPS. Reintenta pasados unos segundos.
- **`With priority 2 you need to use the parameter retry and the parameter expire`** — añade ambas opciones; la prioridad `2` se rechaza sin ellas.
- **La notificación llega sin el título o la URL esperados** — comprueba que `--title` y `--url` están en el comando y que la acción de alerta rellena los campos.
- **El adjunto no se envía** — revisa las tres partes de `--attachment`, que el fichero existe en el servidor de Pandora FMS y que el formato coincide con la imagen (`png`, `jpeg`, etc.).

## Referencia

### Ejecución por línea de comandos

```bash
pandora_pushover --token <APP_TOKEN> --user <USER_KEY> --message <MENSAJE> [opciones]
```

El script es un ejecutable de Python 3. Si se ejecuta desde el código fuente necesita la librería `requests`; el binario empaquetado la incluye.

### Comportamiento de entrega

| Situación | Resultado |
| --- | --- |
| HTTP `200` | Imprime el mensaje de éxito y termina con `0`. |
| HTTP `4xx` | Imprime el mensaje de entrada inválida y termina con un código distinto de cero. |
| Error de red o HTTP `5xx` | Imprime el mensaje de problema temporal y termina con un código distinto de cero. |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.pushover` |
| Nombre en el Marketplace | Pushover |
| Paquete | `pandora_pushover.pspz2` |
| Tipo | Integración, comando de alerta |
| Ejecutable | `pandora_pushover` |
| Licencia | Descarga gratuita |
