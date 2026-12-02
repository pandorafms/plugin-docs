# Plugin de monitorización de SingleStore

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de SingleStore se conecta a una base de datos SingleStore, lee el estado de la base de datos seleccionada y el estado global del servidor, y publica los valores como módulos de Pandora FMS. Cada ejecución crea dos agentes:

- **`<alias>.<base_de_datos>`** (nombre del agente: MD5 del alias salvo que se use `-A`) con los módulos de conexión y estado de la base de datos.
- **`<alias>.Global_server`** con los contadores globales del servidor.

El plugin es un **generador de agentes autónomo**. Puede imprimir el XML de los módulos para un agente de Pandora FMS, escribir los documentos de agente en una carpeta de datos local o entregarlos por Tentacle.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Base de datos SingleStore accesible por el protocolo SQL | `Necesario` | El plugin se conecta con `singlestoredb` |
| Usuario con permiso para leer el estado de la base de datos y el estado global | `Necesario` | El plugin ejecuta `SHOW DATABASE STATUS` y `SHOW GLOBAL STATUS` |
| Python 3 y el paquete `singlestoredb` | `Necesario` si se ejecuta desde el código fuente | El script importa `singlestoredb` |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un servidor SingleStore** accesible desde el host del plugin en el puerto SQL.
2. **Un usuario y una contraseña** con acceso a la base de datos de destino y al estado global.
3. **El nombre de la base de datos**, o `--list_databases 1` para listar las disponibles primero.
4. **Un destino para el resultado**: salida estándar (plugin de agente), una carpeta de datos local o un servidor Tentacle.

### Instalar el plugin

Copia `pandora_singlestore` (o `pandora_singlestore.py` si se ejecuta desde el código fuente) al host que lo ejecutará. El binario empaquetado incluye Python y el cliente `singlestoredb`.

## Configurar

Ejecuta el plugin con los datos de conexión y la base de datos:

```bash
./pandora_singlestore --host <HOST> --user <USUARIO> --password <CONTRASEÑA> --port <PUERTO> --database <BASE_DE_DATOS>
```

| Opción | Obligatoria | Valor por defecto | Descripción |
| --- | --- | --- | --- |
| `--host` | Sí | — | Host de SingleStore. |
| `--user` | Sí | — | Usuario de la base de datos. |
| `--password` | Sí | — | Contraseña de la base de datos. |
| `--port` | Sí | — | Puerto SQL. |
| `--database` | Sí | — | Base de datos que se lee. |
| `--list_databases` | No | `0` | `1` muestra las bases de datos disponibles y termina. |
| `-a`, `--agent_alias` | No | `Singlestore` | Alias del agente. |
| `-A`, `--use_alias_as_name` | No | Desactivado | Usa el alias como nombre del agente en lugar de su hash MD5. |
| `-m`, `--module_prefix` | No | `Singlestore.` | Prefijo de todos los nombres de módulo. |
| `-g`, `--group` | No | `singlestore` | Grupo del agente. |
| `--data_dir` | No | `/var/spool/pandora/data_in/` | Carpeta para los documentos de agente. |
| `--tentacle_address` | No | — | Dirección del servidor Tentacle. |
| `--tentacle_port` | No | `41121` | Puerto de Tentacle. |
| `--as_agent_plugin` | No | `0` | `1` imprime el XML de los módulos en lugar de escribir o enviar agentes. |

Lista las bases de datos antes de elegir una:

```bash
./pandora_singlestore --host <HOST> --user <USUARIO> --password '<CONTRASEÑA>' --port <PUERTO> --database <BASE_DE_DATOS> --list_databases 1
```

### Modos de entrega

- **Documentos de agente en carpeta local (por defecto):** el plugin escribe los dos ficheros `.data` de agente en `--data_dir` e imprime `1`.
- **Tentacle:** cuando se indica `--tentacle_address`, el plugin envía los dos documentos de agente con `tentacle_client`.
- **Plugin de agente:** con `--as_agent_plugin 1`, el plugin imprime el XML de los módulos en la salida estándar.

## Verificar

Imprime los módulos sin escribir ficheros:

```bash
./pandora_singlestore --host <HOST> --user <USUARIO> --password '<CONTRASEÑA>' --port <PUERTO> --database <BASE_DE_DATOS> --as_agent_plugin 1
```

Una ejecución correcta imprime los módulos de estado de la base de datos y los módulos del servidor global. Si falla la conexión, el plugin termina con el error de la base de datos.

## Entender los resultados

### Agente de la base de datos

El primer agente contiene:

- **`database_conexion`** — `generic_proc`, `1` cuando la base de datos está conectada.
- **`<state>`** — `generic_proc`, `1` cuando el estado de la base de datos es `online`.
- **`commit_count`, `provision_file`, `oldest_living_snapshot`, `newest_snapshot`** — `generic_data` cuando esos campos aparecen en el estado de la base de datos.

### Agente del servidor global

El segundo agente contiene los contadores de estado global que reconoce el plugin, entre ellos:

| Grupo | Contadores |
| --- | --- |
| Conexiones | `Aborted_clients`, `Aborted_connects`, `Connections`, `Max_used_connections`, `Threads_cached`, `Threads_connected`, `Threads_created`, `Threads_running` |
| Consultas | `Queries`, `Questions`, `Query_compilation_failures`, `Query_compilations`, `Inflight_async_compilations` |
| Memoria | `Malloc_active_memory`, `Total_server_memory`, `Free_io_pool_memory`, `Total_io_pool_memory`, `Alloc_thread_stacks`, `Alloc_variable_cached_buffers` |
| Red | `Bytes_received`, `Bytes_sent` |
| Clúster y licencia | `License_capacity`, `Maximum_cluster_capacity`, `Used_cluster_capacity`, `Used_instance_license_units`, `Seconds_until_expiration` |
| SSL | `Ssl_accepts`, `Ssl_accept_renegotiates`, `Ssl_client_connects`, `Ssl_connect_renegotiates`, `Ssl_finished_accepts`, `Ssl_finished_connects` |
| Uptime y recolección de basura | `Uptime`, `Average_garbage_collection_duration` |

Los nombres de módulo son `<prefijo_modulo><contador>`, con el prefijo por defecto `Singlestore.`. El plugin no añade unidades ni umbrales; configúralos en Pandora FMS.

## Uso y resolución de problemas

- **Conexión rechazada o error de autenticación** — revisa el host, el puerto, el usuario, la contraseña y el nombre de la base de datos.
- **`No module named singlestoredb`** — instala el cliente Python de SingleStore o usa el binario empaquetado.
- **El agente global tiene menos módulos de los esperados** — la versión del servidor no devuelve todos los contadores. El plugin solo crea un módulo cuando el contador aparece en `SHOW GLOBAL STATUS`.
- **El agente de la base de datos solo tiene `database_conexion`** — el estado de la base de datos no devolvió los campos esperados o el usuario no puede leerlo.
- **No se crean los agentes** — revisa el permiso de `--data_dir` y la dirección y el puerto de Tentacle.
- **Dos bases de datos se sobrescriben** — el primer agente usa el MD5 del alias como nombre salvo que se use `-A`. Ejecuta una instancia del plugin por base de datos o usa un alias distinto para cada una.

## Referencia

### Opciones de línea de comandos

| Opción | Descripción |
| --- | --- |
| `--host` | Host de SingleStore. |
| `--user` | Usuario de la base de datos. |
| `--password` | Contraseña de la base de datos. |
| `--port` | Puerto SQL. |
| `--database` | Base de datos que se lee. |
| `--list_databases` | Listar bases de datos (`1`). |
| `-a`, `--agent_alias` | Alias del agente. |
| `-A`, `--use_alias_as_name` | Usar el alias como nombre del agente. |
| `-m`, `--module_prefix` | Prefijo de los módulos. |
| `-g`, `--group` | Grupo del agente. |
| `--data_dir` | Carpeta de datos. |
| `--tentacle_address` | Dirección de Tentacle. |
| `--tentacle_port` | Puerto de Tentacle. |
| `--as_agent_plugin` | Imprimir XML de módulos (`1`). |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.singlestore` |
| Nombre en el Marketplace | Monitorización de SingleStore |
| Paquete | `pandora_singlestore.zip` |
| Tipo | Plugin autónomo, generador de agentes |
| Ejecutable | `pandora_singlestore` |
| Licencia | Descarga gratuita |
