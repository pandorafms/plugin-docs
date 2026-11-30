# Patroni Discovery

*Última actualización del artículo: 2026-11-26.*

## Qué monitoriza

El plugin de Discovery de Patroni lee la API REST de uno o varios clústeres de alta disponibilidad de PostgreSQL gestionados por Patroni y convierte la topología del clúster, el estado de los miembros, la replicación y el historial de timelines en agentes y módulos de Pandora FMS. Es una integración de solo lectura: llama a `GET /cluster`, `GET /patroni` y `GET /history` y nunca invoca switchover, failover, restart ni ningún otro endpoint de escritura.

Patroni expone la misma vista del clúster desde cualquier miembro, por lo que la tarea solo necesita un endpoint REST alcanzable por clúster. El plugin lee `/cluster` para descubrir todos los miembros, sigue el `api_url` de cada miembro para leer su estado local en `/patroni` y lee `/history` para los cambios de timeline. El resultado es un agente de Pandora FMS por clúster de Patroni, con módulos de clúster y un conjunto de módulos por miembro.

El plugin también escribe marcadores estables en `extra_data` que la extensión de consola **Patroni Dashboard** utiliza para localizar los agentes y módulos y presentar el clúster, los miembros, la replicación, la salud y el historial de failover en una única vista.

## Preparación

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Versión del plugin `1.0` (`pandorafms.patroni`) | Objetivo documentado | La versión que describe esta página, identificada en la definición del paquete. |
| API REST de Patroni `1.6.1` o posterior | `Requerido` | Se utilizan `/cluster` y `/history` para descubrir la topología y los cambios de timeline; ambos endpoints se introdujeron en Patroni 1.6.1. |
| Patroni `4.1.0` o posterior | `Recomendado` | Añade `receive_lag` y `replay_lag` a `/cluster`. Las versiones anteriores siguen funcionando: el plugin omite esos módulos cuando los campos no están presentes. |
| Un endpoint de la API REST de Patroni alcanzable | `Requerido` | El plugin consulta la API REST por HTTP o HTTPS. Prerrequisito, no una declaración de compatibilidad. |
| `GET /cluster`, `GET /patroni` y `GET /history` disponibles | `Requerido` | Son los endpoints de lectura que utiliza el plugin. Son endpoints estándar de Patroni. |
| Una versión concreta de Patroni | `Sin validar contra un clúster real` | El paquete se validó contra una API mock de Patroni 4.1.2 que sigue el formato documentado. Valide contra el clúster del cliente antes de producción. |
| Una versión concreta de Pandora FMS | `Sin validar` | Ningún registro de pruebas publicado demuestra compatibilidad con una versión de consola o de servidor. |
| Un sistema operativo concreto del servidor de Discovery | `Sin validar` | El paquete `.disco` incluye su propio runtime de Python. |

### Requisitos

1. **Un servidor de Pandora FMS con Discovery habilitado** para ejecutar la tarea, y una consola para definirla.
2. **Conectividad con la API REST de Patroni** entre el servidor de Discovery (o el satélite) y al menos un miembro de Patroni por clúster, normalmente en el puerto `8008`. Después el plugin sigue los `api_url` de los miembros que devuelve `/cluster`.
3. **Una cuenta de Patroni con acceso de lectura** si la API REST usa autenticación HTTP Basic, o una entrada del credential box con esa cuenta.
4. **Un grupo de agentes de destino y un intervalo de monitorización** para los agentes generados, tomados de la tarea de Discovery.
5. **La extensión de consola Patroni Dashboard** si se desea la vista de monitorización complementaria. Es opcional para la recogida de datos.

El plugin se distribuye como una aplicación de Discovery de Pandora FMS (paquete `.disco`) con sus dependencias de Python empaquetadas, por lo que no es necesario instalar librerías de Python adicionales en el servidor de Discovery.

### Preparar el acceso a Patroni

El plugin solo lee la API REST de Patroni. La cuenta no necesita permisos de gestión de Patroni.

- Confirme que la API REST responde desde el servidor de Discovery, por ejemplo `curl -u <USUARIO>:<CONTRASEÑA> http://<HOST_PATRONI>:8008/cluster`.
- Patroni suele enlazar la API REST en `restapi.listen`, a menudo `127.0.0.1:8008` o una dirección privada, y anuncia otra dirección en `restapi.connect_address`. La dirección devuelta en el `api_url` de cada miembro debe ser alcanzable desde el servidor de Discovery, o debe desactivarse **Use api_url from /cluster** para que el plugin construya la URL del miembro con el host del miembro y el puerto del seed.
- Prefiera HTTPS con una autoridad de certificación de confianza. El plugin valida certificados y nombres de host por defecto y acepta un fichero PEM de CA opcional.
- Si la API REST está protegida con autenticación HTTP Basic, cree una cuenta dedicada de solo lectura y guárdela en el credential box de Pandora o en los campos de la tarea. La autenticación con certificado de cliente (mTLS) no está soportada en la versión 1.0 del plugin.

### Instalar el plugin

Cargue el paquete `.disco` desde **Management → Discovery → Extension manager** (la vista *Manage disco packages*). Una vez cargado, **Patroni** aparece en la categoría **Applications** del asistente de Discovery.

La extensión complementaria **Patroni Dashboard** es un paquete de extensión de consola. Una vez instalada añade la entrada **Patroni** al menú **Monitoring**. Requiere que existan los agentes generados por este plugin.

## Configurar la tarea de Discovery

Cree la tarea desde **Management → Discovery → Applications → Patroni**. El primer paso genérico define la tarea; el paquete añade **Patroni connection**, **Agents and delivery** y **Modules and filters**. Todos los campos están documentados en [Parámetros de la tarea](#parametros-de-la-tarea).

**Paso 1 — Task definition.** Nombre, grupo de agentes, servidor de Discovery, intervalo y timeout. El ID del grupo y el intervalo se pasan al plugin y se aplican a todos los agentes generados.

**Paso 2 — Patroni connection.** Los endpoints que se leen y cómo se alcanza la API:

- **Patroni endpoints** es la lista de endpoints REST, uno por línea o separados por comas. Cada entrada es una URL como `http://10.0.0.11:8008`, o un objeto JSON con `url`, `user`, `password` y `alias`. Se elimina un sufijo pegado `/patroni`, `/cluster`, `/history` o `/metrics`. El puerto por defecto es `8008`.
- **Credentials** selecciona una entrada opcional del credential box de Pandora. Su usuario y contraseña se usan para todos los objetivos sin credenciales propias.
- **Default user** y **Default password** se aplican a los objetivos que no llevan sus propias credenciales en línea, y a los objetivos con URL simple.
- **Request timeout (seconds)** y **HTTP retries** ajustan cómo se llama a la API.
- **Verify TLS certificates** valida los certificados y nombres de host HTTPS, y **CA file** apunta a un conjunto PEM opcional en el servidor de Pandora.
- **Use api_url from /cluster** utiliza el `api_url` del miembro que devuelve Patroni. Desactívelo cuando el servidor de Discovery alcanza los miembros por otra dirección; el plugin construye entonces la URL de cada miembro con su `host` y el puerto del seed.

![Paso de conexión de la tarea de Discovery de Patroni: endpoints, credenciales y opciones TLS.](../assets/images/discovery/patroni/connection-step.png)

**Paso 3 — Agents and delivery.** Nombres de agentes y entrega:

- **Agent alias prefix** se antepone al alias visible del agente. No afecta a la identidad del agente.
- **Cluster alias** sobrescribe el nombre visible del clúster cuando la tarea monitoriza un único clúster. Déjelo vacío para usar el `scope` de Patroni.
- **Module prefix** se antepone a todos los nombres de módulo generados.
- **Module group** asigna un grupo de módulos de Pandora FMS opcional.
- **Agent autodisable mode** crea los agentes generados en el modo `2` de Pandora FMS, que deshabilita un agente cuando todos sus módulos pasan a desconocidos.
- **Transfer mode** es `native` para la salida JSON de Discovery o `tentacle` para la entrega XML a un servidor Tentacle. **Tentacle IP** y **Tentacle port** solo se usan en modo `tentacle`.

![Paso de agentes y entrega de la tarea de Discovery de Patroni.](../assets/images/discovery/patroni/agents-step.png)

**Paso 4 — Modules and filters.** Qué grupos de métricas se recogen y qué módulos se conservan:

- **Cluster modules** añade el estado del clúster, el líder, los recuentos de miembros, las réplicas, el lag máximo y el estado de mantenimiento.
- **Member modules** añade el rol, el estado, la disponibilidad y el timeline de cada miembro.
- **Replication modules** añade los módulos de lag, receive lag y replay lag de las réplicas.
- **Patroni and DCS health** añade la edad del DCS, el clúster desbloqueado, el modo failsafe, el reinicio pendiente y el estado de PostgreSQL.
- **Failover history** añade los cambios de timeline, la edad del último cambio, el nuevo líder y el motivo.
- **Inventory modules** añade las versiones de Patroni y PostgreSQL, el uptime, las etiquetas y los reinicios programados.
- **Lag warning threshold (bytes)** y **Lag critical threshold (bytes)** fijan los umbrales `min_warning` y `min_critical` de los módulos de lag. `0` desactiva el umbral.
- **Show post-transform rules** muestra el campo **Post transforms**. El conmutador es solo visual: las reglas ya guardadas en la tarea se aplican en cada ejecución. Limpie las reglas o déjelas comentadas para desactivarlas.
- **Post transforms** acepta bloques `transform_begin` / `transform_end` del sistema de post-transforms de Discovery introducido en el ticket 22040. Una regla coincide con el nombre de un módulo y/o su `extra_data` y fija campos de la lista blanca como umbrales, etiquetas, grupo de módulos, plantilla de alerta o ajustes de FlipFlop. Los bloques inválidos se omiten y se informan en la información de ejecución, nunca son fatales.
- **Module allow list** y **Module deny list** filtran los nombres finales de los módulos, una expresión regular por línea. La lista de denegación tiene prioridad sobre la de permisión.

![Paso de módulos y filtros de la tarea de Discovery de Patroni.](../assets/images/discovery/patroni/modules-step.png)

## Verificar la primera ejecución

Fuerce la tarea desde **Management → Discovery → Task list** y compruebe el resultado en este orden.

1. **El resumen de la tarea** informa de `Errors`, `Clusters discovered`, `Modules created` y `Members discovered`. Una ejecución correcta muestra `Errors = 0`, un clúster y los miembros devueltos por `/cluster`. El ejemplo siguiente muestra un clúster, tres miembros y 79 módulos.

2. **El agente.** Aparece un agente por clúster, con el alias `Patroni - <scope>` (o el prefijo y el alias de clúster configurados). La descripción del agente incluye el endpoint seed. Un seed inalcanzable produce un error en la información de ejecución; cuando al menos un seed del clúster es alcanzable, el agente se crea a partir del seed que responde.

3. **Los módulos.** El agente lleva los módulos `Cluster ...` y los módulos `Member <name> ...` habilitados en el paso 4. Los módulos de un miembro cuya API no es alcanzable informan de `0` en `Member <name> API` y `Member <name> status`, y el error de `/patroni` se registra en la información de ejecución.

![Resumen de ejecución de una tarea de Discovery de Patroni.](../assets/images/discovery/patroni/task-summary.png)

El detalle del agente lista los módulos generados con su valor actual, estado, umbrales y descripción.

![Agente de Discovery de Patroni con sus módulos de clúster generados.](../assets/images/discovery/patroni/agent-view.png)

La lista de módulos muestra los módulos de clúster y de miembro, incluidos los umbrales de lag y el estado de reinicio pendiente.

![Lista de módulos del agente de Discovery de Patroni.](../assets/images/discovery/patroni/agent-modules.png)

## Interpretar los resultados

### Agentes e identidad

El plugin crea un agente por clúster de Patroni. La identidad del clúster es el `scope` de Patroni, salvo que **Cluster alias** lo sobrescriba en una tarea de un solo clúster. El nombre del agente es el MD5 de `patroni:<clúster>`, por lo que es estable entre ejecuciones para el mismo clúster. El alias es `Patroni - <clúster>` con el **Agent alias prefix** antepuesto.

Cada agente informa de `Other` como sistema operativo, pertenece al grupo y al intervalo de la tarea y usa el host del líder como dirección cuando está disponible. Se marca con el valor `extra_data` de nivel de agente `patroni:agent:<clúster>`. Con **Agent autodisable mode** habilitado el agente se crea en el modo `2` de Pandora FMS.

Cuando se indican varios endpoints del mismo `scope`, el plugin fusiona las listas de miembros y usa un solo agente. Scopes distintos producen agentes distintos. Si dos scopes distintos usaran el mismo nombre visible, el plugin añade un hash corto a la identidad.

### Módulos por agente

Todos los módulos se crean en el agente del clúster. Los nombres usan el prefijo `Cluster ...` o `Member <name> ...`; el **Module prefix** se antepone al nombre final. Cada módulo lleva un marcador `extra_data` `patroni:<categoría>:<miembro>:<métrica>` (o `patroni:<categoría>:<métrica>`) que utiliza la extensión complementaria.

| Conmutador | Módulos que añade |
| --- | --- |
| **Cluster modules** | API del clúster, estado, líder, recuento de líderes, miembros, réplicas, réplicas en streaming, lag máximo, modo activo/mantenimiento, switchover programado y timeline |
| **Member modules** | Accesibilidad de la API, estado, rol, indicador de líder, indicador de standby síncrono, estado, streaming y timeline por miembro |
| **Replication modules** | Lag, receive lag y replay lag por réplica con los umbrales configurados |
| **Patroni and DCS health** | Edad del DCS, clúster desbloqueado, modo failsafe, reinicio pendiente y estado de PostgreSQL por clúster y por miembro |
| **Failover history** | Cambios de timeline, edad del último cambio, líder del último cambio y motivo |
| **Inventory modules** | Versiones de Patroni y PostgreSQL, uptime, etiquetas y reinicio programado |

La lista exhaustiva y el campo de la API que hay detrás de cada módulo están en [Módulos generados](#modulos-generados).

### Patroni Dashboard

**Patroni Dashboard** es una extensión de consola complementaria que lee los agentes marcados con `patroni:agent:` y sus módulos habilitados, y los presenta en una única vista. Aparece en el menú **Monitoring** y requiere el permiso estándar de lectura de agentes.

El panel filtra por **Agents**, **Metric categories**, **Members**, **Status** y **Evolution period**, e incluye:

- Tarjetas de resumen de clústeres, miembros, módulos, módulos críticos y módulos en warning.
- Un gráfico circular de estados, un gráfico de barras de miembros por rol, un gráfico de lag de replicación actual, un gráfico de hallazgos de salud, un gráfico de módulos por categoría y un gráfico de miembros por estado.
- Un gráfico de líneas de evolución del lag de replicación durante el periodo seleccionado.
- Un panel por clúster con el líder, el número de miembros, el lag máximo, el timeline, la edad del último cambio de timeline y una tabla de miembros.
- Una tabla de módulos por categoría (clúster, miembro, replicación, salud y failover) con el valor actual, el estado, la descripción y un enlace al gráfico del módulo.

El filtro lateral agrupa todos los controles en un mismo lugar: selección de agentes, categorías de métricas, miembro, nombre de módulo, estado del módulo y periodo de evolución. Los conmutadores **All** seleccionan o limpian un grupo completo.

![Panel de filtros de Patroni Dashboard.](../assets/images/discovery/patroni/dashboard-filters.png)

![Vista general de Patroni Dashboard con tarjetas de resumen y gráficas.](../assets/images/discovery/patroni/dashboard-overview.png)

La tabla de miembros muestra el rol, el estado, el timeline, el lag, el reinicio pendiente y el estado de cada miembro.

![Tabla de miembros de Patroni Dashboard.](../assets/images/discovery/patroni/dashboard-members.png)

Las tablas de módulos muestran los valores generados por el plugin, incluidos los umbrales de lag y el resto de información de salud de Patroni.

![Tablas de módulos de Patroni Dashboard.](../assets/images/discovery/patroni/dashboard-modules.png)

Cuando no se encuentra ningún agente de Patroni, el panel muestra el mensaje *No Patroni agents found* con la instrucción de crear y ejecutar la tarea de Discovery.

## Operación

### Ejecución manual

El plugin compilado puede ejecutarse fuera de Discovery con un fichero de configuración y un fichero de objetivos:

```bash
pandora_patroni --conf <RUTA_CONFIG> --targets-file <RUTA_OBJETIVOS>
```

Los filtros de módulos opcionales usan `--module-allow-list-file` y `--module-deny-list-file`. El plugin imprime la salida JSON de Discovery en la salida estándar. `--version` imprime la versión del plugin.

El fichero de objetivos acepta una URL por línea o separadas por comas, objetos JSON y líneas que empiezan por `#`. El fichero de configuración tiene una sección `[CONF]`; consulte [Fichero de configuración](#fichero-de-configuracion).

### Modos de transferencia

`native` devuelve el JSON `monitoring_data` que consume la tarea de Discovery. `tentacle` construye el XML del agente y lo envía al servidor Tentacle configurado en la tarea. El mismo conjunto de módulos se produce en ambos modos.

## Resolución de problemas

| Síntoma | Comprobación |
| --- | --- |
| `HTTP 401` en `/cluster` | Las credenciales Basic faltan o son incorrectas. Revise la entrada del credential box, **Default user** y **Default password**, y las credenciales en línea del objetivo. |
| `HTTP 403` | La cuenta está autenticada pero la API REST de Patroni deniega el acceso. Revise `restapi.authentication` y la configuración de ACL/allowlist de Patroni. |
| Error de conexión o timeout en el seed | Confirme que la API REST de Patroni escucha en el puerto configurado y que es alcanzable desde el servidor de Discovery. Revise el firewall y los valores `restapi.listen` y `restapi.connect_address`. |
| `/cluster` funciona pero un miembro informa `Member <name> API = 0` | El `api_url` del miembro no es alcanzable desde el servidor de Discovery. Active **Use api_url from /cluster** solo cuando las direcciones anunciadas sean alcanzables; en caso contrario, desactívelo para que el plugin reconstruya la URL con el host del miembro y el puerto del seed. |
| Errores de certificado TLS | Indique en **CA file** el conjunto PEM que firma el certificado de Patroni, o desactive **Verify TLS certificates** solo en un entorno de pruebas de confianza. La autenticación con certificado de cliente no está soportada en la versión 1.0. |
| `No Patroni cluster could be monitored` | Ningún seed devolvió una respuesta `/cluster` válida. Revise la lista de endpoints, las credenciales, el acceso de red y si la versión de Patroni proporciona `/cluster` (1.6.1 o posterior). |
| `Cluster status = 0` y `Cluster leader count = 0` | Patroni no reporta ningún líder. Revise el DCS, los logs de Patroni y `patronictl list`. El plugin solo informa de la condición; no realiza ninguna acción de recuperación. |
| `Cluster leader count > 1` | El clúster reporta más de un líder, un split-brain o una vista obsoleta del DCS. Revise Patroni y el DCS de inmediato. |
| `Cluster unlocked = 0` | Al menos un miembro reporta `cluster_unlocked`. Es un problema de DCS o de leader lock, no un error del plugin. Revise el DCS y los logs de Patroni. |
| `Cluster failsafe active = 0` | Al menos un miembro reporta `failsafe_mode_is_active`. El DCS no está disponible y Patroni está usando el modo failsafe. Revise el DCS. |
| `Member <name> lag = -1` o faltan los módulos receive/replay | La versión de Patroni o la respuesta del miembro no proporciona ese campo. El plugin escribe `-1` para un lag numérico desconocido y omite `receive_lag`/`replay_lag` cuando no están en `/cluster`. |
| Los módulos de lag están críticos en `0` | Los umbrales de lag se configuran como `min_warning`/`min_critical`. Ajuste **Lag critical threshold** por encima del lag esperado, o ponga ambos umbrales a `0` para desactivarlos. |
| Faltan módulos esperados | Revise los conmutadores de **Modules and filters** y las listas de permisión/denegación. La lista de denegación se aplica después de la de permisión. |
| El panel muestra *No Patroni agents found* | Ejecute la tarea de Discovery y confirme que el agente está marcado con `patroni:agent:` y tiene módulos habilitados marcados con `patroni:`. Confirme que la cuenta de consola puede leer el grupo del agente. |

## Referencia

### Parámetros de la tarea

La consola presenta los campos de la tarea en tres pasos después de la definición genérica. La columna de macro es el identificador que se usa en la configuración generada de la tarea.

#### Patroni connection

| Campo | Macro | Tipo | Por defecto | Notas |
| --- | --- | --- | --- | --- |
| Patroni endpoints | `_targets_` | textarea | — | Endpoints REST, uno por línea o separados por comas, u objetos JSON. Obligatorio |
| Credentials | `_credentials_` | credentials.custom | — | Entrada opcional del credential box de Pandora, usada para los objetivos sin credenciales propias |
| Default user | `_user_` | string | — | Usuario de autenticación Basic para objetivos sin credenciales propias |
| Default password | `_password_` | password | — | Contraseña de autenticación Basic para objetivos sin credenciales propias |
| Request timeout (seconds) | `_timeout_` | number | `10` | Timeout de cada petición HTTP. Debe ser positivo |
| HTTP retries | `_retries_` | number | `2` | Reintentos para errores HTTP transitorios, entre `0` y `5` |
| Verify TLS certificates | `_verifytls_` | checkbox | activado | Valida certificados y nombres de host HTTPS |
| CA file | `_cafile_` | string | — | Conjunto PEM de CA opcional en el servidor de Pandora |
| Use api_url from /cluster | `_useapiurl_` | checkbox | activado | Usa el `api_url` de cada miembro; desactívelo para construir la URL con el host del miembro y el puerto del seed |

#### Agents and delivery

| Campo | Macro | Tipo | Por defecto | Notas |
| --- | --- | --- | --- | --- |
| Agent alias prefix | `_agentprefix_` | string | — | Prefijo del alias visible; la identidad del agente no cambia |
| Cluster alias | `_clusteralias_` | string | — | Nombre visible de un único clúster. Vacío usa el scope de Patroni |
| Module prefix | `_moduleprefix_` | string | — | Prefijo de todos los nombres de módulo generados |
| Module group | `_modulegroup_` | module_groups | — | Grupo de módulos de Pandora FMS opcional |
| Agent autodisable mode | `_agentautodisable_` | checkbox | desactivado | Crea los agentes en el modo `2` de Pandora FMS |
| Transfer mode | `_transfermode_` | select | `native` | `native` o `tentacle` |
| Tentacle IP | `_tentacleip_` | string | `127.0.0.1` | Servidor Tentacle usado solo en modo `tentacle` |
| Tentacle port | `_tentacleport_` | number | `41121` | Puerto Tentacle usado solo en modo `tentacle` |

#### Modules and filters

| Campo | Macro | Tipo | Por defecto | Notas |
| --- | --- | --- | --- | --- |
| Cluster modules | `_monitorcluster_` | checkbox | activado | Estado del clúster, líder, miembros, réplicas, lag y mantenimiento |
| Member modules | `_monitormembers_` | checkbox | activado | Rol, estado, disponibilidad y timeline por miembro |
| Replication modules | `_monitorreplication_` | checkbox | activado | Lag, receive lag y replay lag de las réplicas |
| Patroni and DCS health | `_monitorhealth_` | checkbox | activado | Edad del DCS, clúster desbloqueado, failsafe, reinicio pendiente y estado de PostgreSQL |
| Failover history | `_monitorhistory_` | checkbox | activado | Cambios de timeline, edad del último cambio, nuevo líder y motivo |
| Inventory modules | `_monitorinventory_` | checkbox | activado | Versiones, uptime, etiquetas y reinicio programado |
| Lag warning threshold (bytes) | `_lagwarning_` | number | `0` | `min_warning` de los módulos de lag; `0` lo desactiva |
| Lag critical threshold (bytes) | `_lagcritical_` | number | `0` | `min_critical` de los módulos de lag; `0` lo desactiva |
| Show post-transform rules | `_posttransformsenabled_` | checkbox | desactivado | Muestra el campo de post-transforms; las reglas ya guardadas se aplican igualmente |
| Post transforms | `_posttransforms_` | textarea | — | Bloques `transform_begin` / `transform_end` aplicados antes de la salida |
| Module allow list | `_moduleallowlist_` | textarea | — | Una expresión regular por línea. Coincide con los nombres finales |
| Module deny list | `_moduledenylist_` | textarea | — | Una expresión regular por línea. La denegación tiene prioridad sobre la permisión |

### Fichero de configuración

La tarea de Discovery construye un fichero temporal `--conf` a partir de sus campos. Una ejecución manual lo proporciona directamente. El fichero tiene una sección `[CONF]`; un fichero sin cabecera de sección se lee como si la tuviera.

| Clave | Por defecto | Descripción |
| --- | --- | --- |
| `targets` | Vacío | Lista de objetivos en línea usada cuando no se proporciona `--targets-file`. Mismo formato que el fichero de objetivos |
| `credentials` | Vacío | JSON del credential box codificado en base64 con `user` y `password`. Tiene prioridad cuando contiene un usuario |
| `user` | Vacío | Usuario Basic por defecto |
| `pass` | Vacío | Contraseña Basic por defecto |
| `timeout` | `10` | Timeout de cada petición HTTP, en segundos |
| `retries` | `2` | Reintentos para errores HTTP transitorios, entre `0` y `5` |
| `verify_tls` | `1` | Valida certificados y nombres de host HTTPS |
| `ca_file` | Vacío | Conjunto PEM de CA usado para objetivos HTTPS |
| `use_api_url` | `1` | Usa el `api_url` de cada miembro; `0` lo construye con el host del miembro y el puerto del seed |
| `task_id` | — | Identificador de tarea proporcionado por Discovery |
| `group_id` | `0` | ID del grupo donde se crean los agentes. Debe ser positivo |
| `interval` | `300` | Intervalo de monitorización en segundos, heredado por los agentes |
| `agents_group` | Vacío | Nombre del grupo usado solo en modo `tentacle` |
| `agent_prefix` | Vacío | Prefijo del alias visible del agente |
| `cluster_alias` | Vacío | Nombre visible de un único clúster |
| `module_prefix` | Vacío | Prefijo de todos los nombres de módulo |
| `module_group` | Vacío | Grupo de módulos de Pandora FMS |
| `agent_autodisable` | `0` | Crea los agentes en el modo `2` de Pandora FMS cuando está activado |
| `transfer_mode` | `native` | `native` o `tentacle` |
| `tentacle_ip` | `127.0.0.1` | Servidor Tentacle usado solo en modo `tentacle` |
| `tentacle_port` | `41121` | Puerto Tentacle usado solo en modo `tentacle` |
| `monitor_cluster` | `1` | Activa los módulos de clúster |
| `monitor_members` | `1` | Activa los módulos de miembro |
| `monitor_replication` | `1` | Activa los módulos de replicación |
| `monitor_health` | `1` | Activa los módulos de salud de Patroni y DCS |
| `monitor_history` | `1` | Activa los módulos de historial de failover |
| `monitor_inventory` | `1` | Activa los módulos de inventario |
| `lag_warning` | `0` | Umbral de warning en bytes; `0` lo desactiva |
| `lag_critical` | `0` | Umbral crítico en bytes; `0` lo desactiva |
| `allow_list` | Vacío | Expresiones regulares de permisión en línea, una por línea |
| `deny_list` | Vacío | Expresiones regulares de denegación en línea, una por línea |

### Línea de comandos

| Opción | Obligatoria | Descripción |
| --- | --- | --- |
| `--conf <ruta>` | Sí en una ejecución manual | Fichero de configuración con la sección `[CONF]` |
| `--targets-file <ruta>` | Sí en una ejecución manual | Fichero de objetivos. Alternativa a la clave `targets` en línea |
| `--post-transforms-conf <ruta>` | No | Fichero con bloques de post-transform `transform_begin` / `transform_end` |
| `--module-allow-list-file <ruta>` | No | Fichero con una expresión regular de permisión por línea |
| `--module-deny-list-file <ruta>` | No | Fichero con una expresión regular de denegación por línea |
| `--as-server-plugin` | No | Imprime `1` en caso de éxito o `0` en caso de fallo y no imprime el JSON de Discovery |
| `--version` | No | Imprime la versión del plugin |

### Fichero de objetivos

El fichero de objetivos se lee con `--targets-file`. Acepta un endpoint por línea o entradas separadas por comas. Una línea que empieza por `#` se ignora. También se aceptan objetos JSON:

```json
[
  {"url": "http://10.0.0.11:8008", "alias": "batman"},
  {"url": "https://10.0.0.12:8008", "user": "monitor", "password": "secret"}
]
```

El puerto por defecto es `8008`. Se elimina un sufijo pegado `/patroni`, `/cluster`, `/history` o `/metrics`. Las credenciales embebidas en la URL se rechazan.

### Módulos generados

El conjunto exacto de módulos depende de los conmutadores de la tarea y de lo que reporte Patroni. La tabla siguiente agrupa los módulos por la categoría del marcador `patroni:` que usa la extensión complementaria.

| Categoría | Patrón de nombre | Qué reporta |
| --- | --- | --- |
| `cluster` | `Cluster API`, `Cluster status`, `Cluster leader`, `Cluster leader count`, `Cluster members`, `Cluster replicas`, `Cluster streaming replicas`, `Cluster max lag`, `Cluster active`, `Cluster scheduled switchover`, `Cluster timeline`, `Cluster DCS age`, `Cluster unlocked`, `Cluster failsafe active`, `Cluster Patroni version`, `Cluster PostgreSQL version` | Estado del clúster, líder y topología, lag actual y máximo, mantenimiento, switchover programado y salud del DCS |
| `member` | `Member <name> API`, `Member <name> status`, `Member <name> role`, `Member <name> is leader`, `Member <name> sync standby`, `Member <name> state`, `Member <name> streaming`, `Member <name> timeline`, `Member <name> uptime`, `Member <name> Patroni version`, `Member <name> PostgreSQL version`, `Member <name> scheduled restart`, `Member <name> tags` | Disponibilidad, rol, estado, timeline e inventario por miembro |
| `replication` | `Member <name> lag`, `Member <name> receive lag`, `Member <name> replay lag` | Lag de replicación en bytes, con los umbrales de warning y crítico configurados |
| `health` | `Member <name> pending restart`, `Member <name> postgres running`, `Member <name> DCS age`, `Member <name> cluster unlocked`, `Member <name> failsafe active` | Salud de PostgreSQL, reinicio pendiente, edad del contacto con el DCS, leader lock y modo failsafe por miembro |
| `failover` | `Cluster timeline changes`, `Cluster last timeline change age`, `Cluster last timeline change leader`, `Cluster last timeline change reason` | Cambios de timeline reportados por `/history` |

Los módulos `Cluster max lag` y de replicación usan `generic_data` con unidad `B`; los módulos de edad usan `s`. Los módulos `Cluster active`, `Cluster status`, disponibilidad/estado de miembro, `pending restart`, `postgres running`, `unlocked` y `failsafe` son módulos de proceso booleanos. El plugin escribe `-1` para un lag numérico desconocido y omite `receive_lag`/`replay_lag` cuando Patroni no los proporciona.
