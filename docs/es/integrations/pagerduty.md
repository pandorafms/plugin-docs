# Integración con PagerDuty

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

La integración con PagerDuty convierte las alertas de Pandora FMS en incidentes de PagerDuty. El script admite dos API de PagerDuty:

- **API v2 (recomendada):** crea un incidente a través de la API de incidentes de PagerDuty con una clave de API y un identificador de servicio.
- **API v1 (heredada):** envía un evento a la API de eventos v1 de PagerDuty, ya retirada, con una clave de integración de servicio.

El script es un comando de alerta, no un plugin de monitorización. Pandora FMS lo invoca desde una acción de alerta y proporciona los valores de la alerta como argumentos posicionales.

## Preparar el servicio externo

### API v2

1. En PagerDuty, crea o selecciona el **servicio** que recibirá los incidentes y copia su **identificador de servicio**.
2. Crea una **clave de API REST** con permiso para crear incidentes.
3. Elige la **dirección de correo** que PagerDuty mostrará como remitente del incidente (cabecera `From`).
4. Confirma que el servidor de Pandora FMS puede alcanzar `api.pagerduty.com` por HTTPS.

### API v1 (heredada)

1. En PagerDuty, crea una integración de tipo **Events API v1** en el servicio de destino.
2. Copia la **clave de integración de servicio**.
3. Confirma que el servidor de Pandora FMS puede alcanzar `events.pagerduty.com` por HTTPS.

PagerDuty retiró la API de eventos v1. Usa la ruta v2 para integraciones nuevas; la ruta v1 se documenta solo para instalaciones existentes que aún dependan de ella.

## Configurar Pandora FMS

Crea un comando de alerta en **Alertas → Comandos**. El primer argumento es siempre la versión de la API.

### Comando para la API v2

```text
/usr/share/pandora_server/util/plugin/PandoraFMS_pagerduty_v1_v2.pl 2 <API_KEY> <SERVICE_ID> <FROM_EMAIL> "_field1_" "_field2_"
```

| Posición | Valor | Significado |
| --- | --- | --- |
| 1 | `2` | Versión de la API. |
| 2 | `<API_KEY>` | Clave de API REST de PagerDuty. |
| 3 | `<SERVICE_ID>` | Identificador del servicio de PagerDuty. |
| 4 | `<FROM_EMAIL>` | Dirección de correo que se envía en la cabecera `From`. |
| 5 | `_field1_` | Título del incidente. |
| 6 | `_field2_` | Detalles del incidente, normalmente agente, módulo y valor. |

### Comando para la API v1 (heredada)

```text
/usr/share/pandora_server/util/plugin/PandoraFMS_pagerduty_v1_v2.pl 1 <SERVICE_KEY> _field1_ _field2_ _field3_ _field4_ _field5_ _field6_ _field7_ _field8_
```

| Posición | Valor | Significado |
| --- | --- | --- |
| 1 | `1` | Versión de la API. |
| 2 | `<SERVICE_KEY>` | Clave de integración de servicio de la API de eventos v1. |
| 3 | `_field1_` | Identificador de la alerta de Pandora FMS. |
| 4 | `_field2_` | Tipo de evento (`trigger` o `resolve`). |
| 5 | `_field3_` | Descripción del evento. |
| 6 | `_field4_` | Marca de tiempo del disparo. |
| 7 | `_field5_` | Severidad. |
| 8 | `_field6_` | Nombre del agente. |
| 9 | `_field7_` | Nombre del módulo. |
| 10 | `_field8_` | Dato del módulo. |

Después crea una acción de alerta que use el comando y asígnala a los módulos o plantillas que deban notificar a PagerDuty.

La ruta v1 guarda un fichero oculto por alerta en el directorio que contiene el script (`.pandora_pagerduty_id_<alert_id>`) para correlacionar el trigger y el resolve, y escribe diagnósticos en `/var/log/pandora/pager_duty.log`. El usuario de Pandora FMS debe poder escribir en ambas ubicaciones.

## Verificar

Ejecuta el comando v2 con valores de prueba:

```bash
/usr/share/pandora_server/util/plugin/PandoraFMS_pagerduty_v1_v2.pl 2 <API_KEY> <SERVICE_ID> <FROM_EMAIL> "Prueba de Pandora FMS" "Prueba manual desde Pandora FMS"
```

Una ejecución correcta imprime `PagerDuty ID of the incident: <incident_key>`. El incidente aparece en PagerDuty en el servicio configurado.

Para v1, ejecuta el comando con una clave de integración de prueba y revisa el `status` y el `incident_key` que imprime el script. Ten en cuenta que el endpoint v1 está retirado y puede responder con un error aunque la sintaxis del comando sea correcta.

## Entender la integración

- **v2 no guarda estado.** Cada ejecución crea un incidente; el script no almacena un identificador de correlación. Usa el título y los detalles del incidente de PagerDuty para identificar la alerta de Pandora FMS.
- **v1 correlaciona trigger y resolve.** El identificador de la alerta se usa como nombre de fichero, y el identificador de PagerDuty almacenado se envía como clave de incidente del siguiente evento con el mismo identificador de alerta.
- **El log de diagnóstico de v1 es obligatorio.** Si `/var/log/pandora/pager_duty.log` no existe o no se puede escribir, el script se detiene antes de enviar el evento.
- **La clave de API de v2 es una credencial.** Viaja en la línea de comandos y es visible en la lista de procesos mientras se ejecuta la alerta. Restringe el acceso a la definición del comando y usa una clave de API dedicada con el mínimo alcance.

## Resolución de problemas

- **Mensaje `Usage`** — se han pasado menos de cuatro argumentos. Revisa los argumentos posicionales y la versión de la API.
- **v1: `Could not open file '/var/log/pandora/pager_duty.log'`** — crea el fichero y da permiso de escritura al usuario de Pandora FMS.
- **v1: `HTTP POST error code`** — la clave de servicio es incorrecta o el endpoint de la API de eventos v1 ya no acepta eventos. Migra a v2.
- **v2: `ERROR` seguido de un volcado de la respuesta** — la clave de API, el identificador de servicio o el correo `From` son incorrectos, o la clave no tiene permiso para crear incidentes.
- **El incidente se crea pero el título o los detalles están vacíos** — la acción de alerta no está rellenando los campos del comando. Revisa el orden de los campos y las macros que usa la acción.
- **Errores de TLS o de conexión** — el script desactiva la verificación de certificados. Si la conexión sigue fallando, revisa DNS, proxy y salida HTTPS.

## Referencia

### Ejecución por línea de comandos

```bash
PandoraFMS_pagerduty_v1_v2.pl <version_api> <argumentos...>
```

| Versión de API | Argumentos |
| --- | --- |
| `2` | `<api_key> <service_id> <from_email> <title> <message>` |
| `1` | `<service_key> <alert_id> <event_type> <description> <fired_timestamp> <severity> <agent_name> <module_name> <module_data>` |

El script es un programa Perl. Necesita `LWP::UserAgent`, `JSON`, `IO::Socket::SSL` y `HTTP::Request`.

### Endpoints

| Versión de API | Endpoint |
| --- | --- |
| `1` | `https://events.pagerduty.com/generic/2010-04-15/create_event.json` |
| `2` | `https://api.pagerduty.com/incidents` |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.pagerduty` |
| Nombre en el Marketplace | PagerDuty |
| Paquete | `PandoraFMS_pagerduty_v1_v2.pl_.zip` |
| Tipo | Integración, comando de alerta |
| Ejecutable | `PandoraFMS_pagerduty_v1_v2.pl` |
| Licencia | Descarga gratuita |
