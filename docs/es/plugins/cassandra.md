# Plugin de monitorización de Cassandra

*Artículo actualizado por última vez: 2026-12-03.*

## Qué hace

El plugin de monitorización de Cassandra comprueba un nodo local de Cassandra y devuelve el estado del proceso, el uso de recursos, los errores del log, las conexiones de red, el estado de Thrift, el estado del clúster por gossip, la caché de claves, los contadores de comandos y respuestas y las tareas pendientes de los pools de hilos como módulos de Pandora FMS.

El plugin es un **plugin de agente**: el agente de Pandora FMS del host de Cassandra ejecuta el script, lee el XML de los módulos y actualiza los módulos de ese agente. No crea un agente separado y no se conecta a Cassandra por red.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Cassandra 2.x con `nodetool` y el servicio Thrift | `Objetivo documentado` | El plugin llama a `nodetool statusthrift`, `nodetool gossipinfo`, `nodetool info` y `nodetool netstat` |
| `nodetool`, `ps`, `top`, `netstat` y `grep` en el host del agente | `Necesario` | El script ejecuta esos comandos |
| Log de Cassandra en `/var/log/cassandra/system.log` | `Necesario` | Los módulos de error y aviso leen ese fichero |
| Cassandra 4 y posteriores | `No soportado` | Thrift y algunas salidas de `nodetool` que usa el plugin ya no existen |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Cassandra instalado** en el host que ejecuta el agente de Pandora FMS.
2. **`nodetool` en `PATH`** y permiso para consultar el nodo local.
3. **`ps`, `top`, `netstat` y `grep`** en el host del agente.
4. **El log del sistema de Cassandra** en `/var/log/cassandra/system.log`.
5. **El agente de Pandora FMS** en el host de Cassandra.

### Instalar el plugin

Copia `cassandra.sh` al directorio de plugins del agente de Pandora FMS y dale permiso de ejecución:

```bash
chmod +x /usr/share/pandora_agent/plugins/cassandra.sh
```

## Configurar

El plugin no recibe argumentos y no usa fichero de configuración. Añádelo a la configuración del agente con una línea `module_plugin`:

```text
module_plugin cassandra.sh
```

El script se ejecuta una vez por intervalo del agente e imprime el XML de los módulos. Las rutas y la dirección del nodo (`localhost:7199`) están fijas en el script.

## Verificar

Ejecuta el plugin a mano en el host de Cassandra:

```bash
./cassandra.sh
```

Una ejecución correcta imprime los bloques de módulos. Si `nodetool` no puede alcanzar el nodo, los módulos afectados devuelven valores vacíos o de error.

## Entender los resultados

El plugin crea 30 módulos en estos grupos:

- **Proceso y recursos:** `Cassandra_Process`, `Cassandra_CPU_Usage`, `Cassandra_Memory_Use`.
- **Logs:** `Cassandra_Error_Log_Messages`, `Cassandra_Warning_Log_Messages`.
- **Red y Thrift:** `Cassandra_Network_Connections`, `Cassandra_Thrift_Server_Status`.
- **Clúster:** `Cassandra_Cluster_Status`.
- **Caché y comandos:** `Cassandra_Key_Cache_Size`, `Cassandra_Active_Commands`, `Cassandra_Pending_Commands`, `Cassandra_Completed_Commands`, `Cassandra_Active_Responses`, `Cassandra_Pending_Responses`, `Cassandra_Completed_Responses`.
- **Pools de hilos:** tareas pendientes de `ReadStage`, `RequestResponseStage`, `MutationStage`, `ReadRepairStage`, `ReplicateOnWriteStage`, `GossipStage`, `AntiEntropyStage`, `MigrationStage`, `MemoryMeter`, `MemtablePostFlusher`, `FlushWriter`, `MiscStage`, `PendingRangeCalculator`, `HintedHandoff`, `InternalResponseStage` y `commitlog_archiver`.
- **Configuración:** `Cassandra_Nodetool_Configuration`.

El plugin no añade umbrales; configúralos en Pandora FMS.

## Uso y resolución de problemas

- **No aparecen módulos** — `nodetool` no está en `PATH`, el nodo no está en ejecución o el agente no puede leer el log de Cassandra.
- **El módulo de Thrift está vacío** — Cassandra 4 eliminó Thrift. El módulo no aplica a esa versión.
- **Los módulos de pools están vacíos** — el nombre del pool no existe en la versión instalada de Cassandra. El plugin usa los nombres de Cassandra 2.x.
- **Los módulos de log están a cero** — la ruta del log es distinta o el agente no puede leer `/var/log/cassandra/system.log`.
- **Los módulos de `netstat` están vacíos** — `netstat` no está instalado o la salida tiene otro formato.
- **El agente no ejecuta el plugin** — revisa la línea `module_plugin` y los permisos del script.

## Referencia

### Ejecución por línea de comandos

```bash
cassandra.sh
```

Sin argumentos y sin fichero de configuración.

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.cassandra` |
| Nombre en el Marketplace | Monitorización de Cassandra |
| Paquete | `Cassandra_Plugin.tar.gz` |
| Tipo | Plugin de agente, XML de módulo |
| Ejecutable | `cassandra.sh` |
| Licencia | Descarga gratuita |
