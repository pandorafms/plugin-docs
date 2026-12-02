# Integración con ilert

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

La integración con ilert reenvía las alertas de Pandora FMS a una fuente de alertas de ilert. Cada ejecución envía un evento a la API de eventos de ilert con la clave de integración de la fuente, el tipo de evento, una clave de incidente y los detalles de la alerta.

El script es un comando de shell, no un plugin de monitorización: no lee agentes ni módulos por sí mismo. Pandora FMS lo invoca desde una acción de alerta, y la acción proporciona el tipo de evento, la clave de incidente y el contexto de la alerta.

## Preparar el servicio externo

1. En ilert, crea una **fuente de alertas** del tipo que acepta una integración genérica por API.
2. Copia la **clave de integración** de la fuente de alertas. Es el valor que va en la ruta de la llamada a la API.
3. Decide los valores de tipo de evento que espera la fuente para abrir y cerrar un incidente. Se envían en el campo `eventType`.
4. Asegúrate de que el servidor de Pandora FMS puede alcanzar la API de ilert por HTTPS.

## Configurar Pandora FMS

Crea un comando de alerta en **Alertas → Comandos** que ejecute el script con diez argumentos posicionales:

```text
/usr/share/pandora_server/util/plugin/pandorafms_ilert.sh _field1_ _field2_ _field3_ _field4_ _field5_ _field6_ _field7_ _field8_ _field9_ _field10_
```

| Posición | Campo | Significado | Ejemplo |
| --- | --- | --- | --- |
| 1 | `_field1_` | Clave de integración de ilert | `<INTEGRATION_KEY>` |
| 2 | `_field2_` | Tipo de evento que espera la fuente de alertas | `trigger` o `resolve` |
| 3 | `_field3_` | Clave de incidente para correlacionar el trigger y el resolve | `_alert_id_` |
| 4 | `_field4_` | Título del evento | `Alerta de Pandora FMS` |
| 5 | `_field5_` | Descripción del evento | `Agente _agent_, módulo _module_, valor _value_` |
| 6 | `_field6_` | Marca de tiempo de creación | `_timestamp_` |
| 7 | `_field7_` | Prioridad | `high` |
| 8 | `_field8_` | Nombre del agente | `_agent_` |
| 9 | `_field9_` | Nombre del módulo | `_module_` |
| 10 | `_field10_` | Dato del módulo | `_value_` |

Los nombres exactos de las macros de Pandora FMS disponibles en un comando de alerta dependen de la acción y de la versión de la consola. Usa las macros que ofrezca el editor del comando; la tabla muestra el valor previsto para cada posición.

Después crea una acción de alerta que use el comando y asígnala a los módulos o plantillas que deban notificar a ilert.

## Verificar

Ejecuta el script con una clave de integración de prueba y un evento manual:

```bash
/usr/share/pandora_server/util/plugin/pandorafms_ilert.sh <INTEGRATION_KEY> trigger test-incident-1 "Prueba de Pandora FMS" "Prueba manual desde Pandora FMS" "2026-12-02 12:00:00" high test-agent test-module 0
```

Una llamada correcta imprime `Alert has been submitted!` y la fuente de alertas de ilert muestra el evento. Un error HTTP imprime `HTTP POST ERROR: <código>`.

## Entender la integración

- **La clave de incidente correlaciona los eventos.** Envía el mismo valor en el trigger y en el resolve para que ilert cierre el incidente que abrió el trigger. El identificador de la alerta de Pandora FMS es la opción natural.
- **El script siempre termina con estado `0`.** Imprime el código HTTP pero no devuelve un estado de fallo, así que Pandora FMS no puede detectar un evento rechazado a partir del resultado del comando. Comprueba la fuente de alertas de ilert cuando no lleguen notificaciones.
- **La carga incluye el contexto de la alerta.** ilert recibe el nombre del agente, el nombre del módulo y el valor del módulo en el objeto `details`, además del título y la descripción.
- **No se usa cabecera de autenticación.** La clave de integración de la URL es la única credencial. Trata la definición del comando como sensible y restringe quién puede leerla.

## Resolución de problemas

- **`HTTP POST ERROR: 401` o `403`** — la clave de integración es incorrecta o la fuente de alertas ya no acepta eventos.
- **`HTTP POST ERROR: 404`** — la ruta de la URL o la clave de integración no existe. Confirma la clave en ilert.
- **`HTTP POST ERROR: 400`** — uno de los campos no coincide con el tipo o el valor esperado, normalmente el tipo de evento o la marca de tiempo.
- **El evento llega pero el incidente no se cierra** — el resolve usa una clave de incidente distinta. Envía la misma clave que en el trigger.
- **No hay salida ni evento** — el script no pudo alcanzar `api.ilert.com`. Revisa DNS, proxy y salida HTTPS desde el servidor de Pandora FMS.
- **Pandora FMS marca la alerta como enviada aunque ilert la rechace** — es lo esperado con el script actual; no propaga el error HTTP como estado de salida.

## Referencia

### Ejecución por línea de comandos

```bash
pandorafms_ilert.sh <clave_integracion> <tipo_evento> <clave_incidente> <titulo> <descripcion> <fecha_creacion> <prioridad> <nombre_agente> <nombre_modulo> <dato_modulo>
```

Los diez argumentos son posicionales. El script no lee fichero de configuración y no tiene opciones.

### Petición a la API

| Elemento | Valor |
| --- | --- |
| Endpoint | `https://api.ilert.com/api/v1/events/pandorafms/<clave_integracion>` |
| Método | `POST` |
| Tipo de contenido | `application/json` |
| Autenticación | Clave de integración en la ruta de la URL |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.ilert` |
| Nombre en el Marketplace | ilert |
| Paquete | `pandorafms_ilert.sh.zip` |
| Tipo | Integración, comando de alerta |
| Ejecutable | `pandorafms_ilert.sh` |
| Licencia | Descarga gratuita |
