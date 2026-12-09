# Plugin de monitorización de Hadoop

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de Hadoop lee los endpoints JMX del NameNode y de los DataNodes de un clúster Hadoop y crea un agente de Pandora FMS para el NameNode y un agente hijo por cada DataNode. Las métricas son los MBeans y atributos seleccionados en el fichero de configuración: JVM, RPC, sistema de ficheros, bloques, capacidad y estado de los nodos.

El plugin es un **generador de agentes del lado del servidor**. Se ejecuta en un host que pueda alcanzar los endpoints JMX de Hadoop y entrega los agentes por Tentacle o en una carpeta de datos local. No se instala nada en los nodos Hadoop.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| NameNode y DataNodes de Hadoop con el endpoint JMX habilitado | `Necesario` | El plugin solicita `http://<host>:<puerto>/jmx` |
| Hadoop 2 con puerto de NameNode `50070` | `Objetivo documentado` | La configuración de ejemplo usa `port;50070` |
| Hadoop 3 con puerto de NameNode `9870` | `Requiere revisión` | Cambia `port` en la configuración; el ejemplo apunta a Hadoop 2 |
| Kerberos o HTTPS en el endpoint JMX | `No soportado` | El plugin no tiene opciones de autenticación ni TLS |
| Perl `LWP::UserAgent`, `JSON` y `PandoraFMS::PluginTools` | `Necesario` | El plugin importa esos módulos |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un clúster Hadoop** con los endpoints JMX del NameNode y de los DataNodes accesibles desde el host del plugin.
2. **El puerto JMX del NameNode**: `50070` en Hadoop 2 y `9870` en Hadoop 3 por defecto.
3. **Los módulos Perl** indicados arriba en el host del plugin.
4. **Un destino para los agentes**: Tentacle o una carpeta de datos local.
5. **Acceso de red** desde el host del plugin a cada puerto JMX de los DataNodes.

### Instalar el plugin

Copia `hadoop_monitor.pl`, `hadoop_monitor.conf` y `hadoop_description` al host del plugin. Instala las dependencias Perl y asegúrate de que la librería `PandoraFMS::PluginTools` está disponible. La clave `desc_file` debe apuntar al fichero `hadoop_description`.

## Configurar

El plugin recibe el fichero de configuración como único argumento:

```bash
./hadoop_monitor.pl hadoop_monitor.conf
```

El fichero tiene tres partes:

```ini
[configuration]
host;192.168.10.220
port;50070
logfile;/tmp/hadoop_monitor.log
temp;/tmp/
mode;tentacle
tentacle_ip;127.0.0.1
tentacle_port;41121
desc_file;/usr/share/pandora_server/util/plugin/hadoop_description

[namenode_metrics]
name;Hadoop:service=NameNode,name=JvmMetrics
metrics;MemNonHeapUsedM MemHeapUsedM ThreadsRunnable GcCount

[datanodes_metrics]
name;Hadoop:service=DataNode,name=JvmMetrics
metrics;MemNonHeapUsedM MemHeapUsedM ThreadsRunnable
```

| Clave | Obligatoria | Descripción |
| --- | --- | --- |
| `host` | Sí | Dirección del NameNode. |
| `port` | Sí | Puerto JMX del NameNode. |
| `logfile` | Sí | Fichero de log del plugin. |
| `temp` | No | Carpeta temporal para los documentos de agente. |
| `mode` | Sí | `tentacle` o un modo de entrega local. |
| `tentacle_ip` | Con Tentacle | Dirección del servidor de Pandora FMS. |
| `tentacle_port` | No | Puerto de Tentacle, por defecto `41121`. |
| `desc_file` | Sí | Fichero de descripciones de métricas. |
| `[namenode_metrics]` | Sí | Pares `name;` y `metrics;` para el NameNode. |
| `[datanodes_metrics]` | Sí | Pares `name;` y `metrics;` para los DataNodes. |

Cada línea `name;` es un nombre de MBean JMX y cada línea `metrics;` es la lista de atributos que se leen de él. El plugin usa las mismas listas de métricas para todos los DataNodes.

## Verificar

Ejecuta el plugin a mano:

```bash
./hadoop_monitor.pl hadoop_monitor.conf
```

Comprueba que el agente del NameNode y los agentes hijos de los DataNodes aparecen en Pandora FMS. Para confirmar el endpoint JMX antes de ejecutar el plugin:

```bash
curl -s http://<NAMENODE>:50070/jmx | head
curl -s http://<DATANODE>:50075/jmx | head
```

El puerto JMX de los DataNodes es `50075` en Hadoop 2 y `9864` en Hadoop 3 por defecto.

## Entender los resultados

- **Agente del NameNode:** el nombre del agente es el host del NameNode. Contiene las métricas seleccionadas en `[namenode_metrics]`.
- **Agentes de DataNode:** un agente hijo por cada DataNode vivo, con el agente del NameNode como padre. El nombre es el que el NameNode informa para el DataNode.
- **Nombres de módulo:** el nombre del atributo tal como aparece en la respuesta JMX. La descripción sale de `hadoop_description` cuando el nombre está listado allí.
- **Tipos de módulo:** el plugin usa `generic_data` para campos numéricos y `generic_data_string` para texto.
- **Sin umbrales ni unidades:** configúralos en Pandora FMS.

La configuración de ejemplo cubre los grupos habituales del NameNode: JVM, RetryCache, NameNodeActivity, OperatingSystem, NameNodeInfo, RpcActivityForPort9000, FSNamesystemState y UgiMetrics. La de DataNode cubre JVM, OperatingSystem, DataNodeActivity y DataNodeInfo.

## Uso y resolución de problemas

- **No se crea el agente del NameNode** — revisa `host`, `port`, la URL JMX y el `logfile`. El plugin escribe el error de conexión allí.
- **Falta un agente de DataNode** — el endpoint JMX del DataNode no es accesible o el NameNode no lo informa como vivo. Revisa el puerto y el cortafuegos del DataNode.
- **Faltan módulos** — el nombre del MBean o del atributo no existe en la versión de Hadoop. Compara los nombres con la salida de `/jmx`.
- **`Can't locate JSON.pm` o `LWP/UserAgent.pm`** — instala los módulos Perl en el host del plugin.
- **Falla la entrega por Tentacle** — revisa `tentacle_ip`, `tentacle_port` y la ruta de `tentacle_client`.
- **Hadoop 3 no devuelve datos** — cambia `port` a `9870` y revisa los nombres de MBean, que pueden diferir de Hadoop 2.
- **Kerberos está habilitado** — el plugin no puede autenticarse. Usa un endpoint JMX sin autenticación o adapta el plugin.

## Referencia

### Claves de configuración

| Clave | Descripción |
| --- | --- |
| `host` | Dirección del NameNode. |
| `port` | Puerto JMX del NameNode. |
| `logfile` | Fichero de log. |
| `temp` | Carpeta temporal. |
| `mode` | Modo de entrega. |
| `tentacle_ip` | Dirección de Tentacle. |
| `tentacle_port` | Puerto de Tentacle. |
| `desc_file` | Fichero de descripciones de métricas. |

### Puertos por defecto

| Servicio | Hadoop 2 | Hadoop 3 |
| --- | --- | --- |
| JMX del NameNode | `50070` | `9870` |
| JMX del DataNode | `50075` | `9864` |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.hadoop` |
| Nombre en el Marketplace | Monitorización de Hadoop |
| Paquete | `Hadoop.zip` |
| Tipo | Plugin del lado del servidor, generador de agentes |
| Ejecutable | `hadoop_monitor` |
| Licencia | Descarga gratuita |
