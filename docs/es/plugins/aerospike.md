# Plugin de monitorización de Aerospike

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de Aerospike lee las estadísticas de un namespace de un nodo Aerospike y las publica como módulos de Pandora FMS. Cada ejecución se conecta al nodo con el cliente oficial de Aerospike para Python, solicita la información del namespace y convierte los contadores devueltos en módulos.

El plugin es un **generador de agentes autónomo**. Puede imprimir el XML de los módulos para un agente de Pandora FMS, escribir un documento de agente en una carpeta de datos local o entregar el agente por Tentacle.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Servidor Aerospike con el puerto de información accesible | `Necesario` | El plugin llama a `info_all('namespace/<namespace>')` en el nodo |
| Cliente Python de Aerospike (`aerospike`) | `Necesario` si se ejecuta desde el código fuente | El script importa `aerospike` |
| Acceso de red al puerto de servicio de Aerospike | `Necesario` | El puerto de servicio por defecto es `3000` |
| Autenticación o TLS | `No soportados` | El plugin abre un cliente sin credenciales |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un nodo Aerospike** accesible desde el host del plugin en el puerto de servicio (`3000` por defecto).
2. **El nombre del namespace** que se quiere monitorizar. El plugin lee un namespace por ejecución.
3. **El cliente Python de Aerospike** si se ejecuta desde el código fuente; el binario empaquetado lo incluye.
4. **Un destino para el resultado**: salida estándar (plugin de agente), una carpeta de datos local o un servidor Tentacle.

### Instalar el plugin

Copia `pandora_aerospike` (o `pandora_aerospike.py` si se ejecuta desde el código fuente) al host que lo ejecutará. El binario empaquetado incluye Python y el cliente de Aerospike.

## Configurar

Ejecuta el plugin con el nodo y el namespace:

```bash
./pandora_aerospike -s <HOST_AEROSPIKE> -n <NAMESPACE>
```

| Opción | Obligatoria | Valor por defecto | Descripción |
| --- | --- | --- | --- |
| `-s`, `--host` | Sí | — | Dirección del nodo Aerospike. |
| `-p`, `--port` | No | `3000` | Puerto de servicio de Aerospike. |
| `-n`, `--namespace` | Sí en la práctica | — | Namespace que se lee. |
| `-a`, `--agent_alias` | No | `Aerospike` | Alias del agente. |
| `-A`, `--use_alias_as_name` | No | Desactivado | Usa el alias como nombre del agente en lugar de su hash MD5. |
| `-m`, `--module_prefix` | No | `aerospike` | Prefijo de todos los nombres de módulo. |
| `-g`, `--group` | No | `aerospike` | Grupo del agente. |
| `--data_dir` | No | `/var/spool/pandora/data_in/` | Carpeta para el documento del agente. |
| `--tentacle_address` | No | — | Dirección del servidor Tentacle. |
| `--tentacle_port` | No | `41121` | Puerto de Tentacle. |
| `--as_agent_plugin` | No | `0` | `1` imprime el XML de los módulos en lugar de escribir o enviar un agente. |

El nombre del agente es el hash MD5 de `--agent_alias` salvo que se use `-A`. El alias se guarda como alias del agente.

### Modos de entrega

- **Documento de agente en carpeta local (por defecto):** el plugin escribe el fichero `.data` del agente en `--data_dir` e imprime `1`.
- **Tentacle:** cuando se indica `--tentacle_address`, el plugin envía el documento del agente con `tentacle_client`.
- **Plugin de agente:** con `--as_agent_plugin 1`, el plugin imprime el XML de los módulos en la salida estándar.

## Verificar

Imprime los módulos sin escribir fichero:

```bash
./pandora_aerospike -s <HOST_AEROSPIKE> -n <NAMESPACE> --as_agent_plugin 1
```

Una ejecución correcta imprime los bloques de módulos. Si falla la conexión, el plugin muestra `Error connecting to aerospike - <host>: <error>` y termina.

Comprueba la información del namespace directamente con las herramientas de Aerospike si el plugin no devuelve módulos:

```bash
asadm -h <HOST_AEROSPIKE> -e 'info namespace/<NAMESPACE>'
```

## Entender los resultados

El plugin publica los contadores del namespace que reconoce, con el nombre `<prefijo_modulo>.<campo>`. El conjunto exacto depende de la versión de Aerospike y de la configuración del namespace. Los grupos son:

| Grupo | Campos representativos |
| --- | --- |
| Identidad y memoria | `current_time`, `memory_used_bytes`, `memory_used_data_bytes`, `memory_used_index_bytes`, `memory_used_sindex_bytes`, `memory_free_pct`, `xmem_id`, `available_bin_names` |
| Disco | `device_total_bytes`, `device_used_bytes`, `device_free_pct`, `device_available_pct` |
| Caché y formato de registro | `cache_read_pct`, `record_proto_uncompressed_pct`, `record_proto_compression_ratio` |
| Migraciones | `migrate_tx_instances`, `migrate_rx_instances`, `migrate_tx_partitions_active`, `migrate_rx_partitions_active`, `migrate_tx_partitions_remaining`, `migrate_rx_partitions_remaining`, `migrate_signals_active`, `migrate_signals_remaining` |
| Apelaciones de consistencia | `appeals_tx_active`, `appeals_rx_active`, `appeals_tx_remaining`, `appeals_rx_remaining` |
| Transacciones de cliente | `client_tsvc_error` y el resto de contadores `client_*` devueltos por el namespace |

Los contadores de bytes de memoria y disco se envían con la unidad `bytes`. El plugin no añade umbrales; configúralos en Pandora FMS.

## Uso y resolución de problemas

- **`Error connecting to aerospike`** — el nodo no es accesible, el puerto es incorrecto o el namespace no existe.
- **El plugin no devuelve módulos** — el nombre del namespace es incorrecto o el nodo no devuelve la información `namespace/<nombre>` esperada. Compruébalo con `asadm`.
- **`No module named aerospike`** — instala el cliente Python de Aerospike o usa el binario empaquetado.
- **No se crea el agente** — revisa el permiso de `--data_dir` y la dirección y el puerto de Tentacle.
- **Errores de autenticación** — el plugin no tiene opciones de usuario ni contraseña. Usa un nodo que acepte acceso sin autenticación desde el host del plugin o adapta el script para llamar a `client.connect()` con credenciales.

## Referencia

### Opciones de línea de comandos

| Opción | Descripción |
| --- | --- |
| `-s`, `--host` | Nodo Aerospike. |
| `-p`, `--port` | Puerto de servicio, por defecto `3000`. |
| `-n`, `--namespace` | Namespace que se lee. |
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
| Identificador en el Marketplace | `pandorafms.aerospike` |
| Nombre en el Marketplace | Monitorización de Aerospike |
| Paquete | `pandora_aerospike.zip` |
| Tipo | Plugin autónomo, generador de agentes |
| Ejecutable | `pandora_aerospike` |
| Licencia | Descarga gratuita |
