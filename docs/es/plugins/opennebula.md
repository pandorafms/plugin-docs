# Plugin de monitorización de OpenNebula

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de OpenNebula lee los clústeres, hosts, datastores y máquinas virtuales de una nube OpenNebula a través de la CLI de OpenNebula. Crea un agente de Pandora FMS por objeto y publica el estado y la capacidad de cada uno.

El plugin es un **generador de agentes del lado del servidor**. Se ejecuta en un host con la CLI de OpenNebula configurada y entrega los agentes por Tentacle o en una carpeta de datos local. Puede ejecutar la CLI en local o mediante un `pre_cmd`, como una conexión SSH al front-end de OpenNebula.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| OpenNebula con `onecluster`, `onehost`, `onedatastore` y `onevm` disponibles | `Necesario` | El plugin ejecuta esos comandos |
| Usuario que pueda listar los objetos de la nube | `Necesario` | La CLI debe devolver la salida XML |
| Perl `XML::Simple` y `PandoraFMS::PluginTools` | `Necesario` | El plugin importa esos módulos |
| OpenNebula 4/5 (salida CLI de 2017) | `Objetivo documentado` | El plugin se escribió para la salida XML de 2017 |
| OpenNebula 6/7 | `No validado` | No existe un registro de validación por versión |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **La CLI de OpenNebula** en el host del plugin, o un `pre_cmd` que alcance el front-end.
2. **Un usuario con permiso** para listar clústeres, hosts, datastores y VM.
3. **Perl, `XML::Simple` y `PandoraFMS::PluginTools`**.
4. **Un destino para los agentes**: Tentacle o una carpeta de datos local.
5. **Claves SSH** cuando se usa `pre_cmd`.

### Instalar el plugin

Copia `pandora_opennebula.pl` y `pandora_opennebula.conf` al host del plugin. Instala las dependencias Perl y comprueba que los comandos `one*` funcionan para el usuario del plugin.

## Configurar

El plugin recibe el fichero de configuración como único argumento:

```bash
./pandora_opennebula.pl pandora_opennebula.conf
```

Las claves principales son:

| Clave | Descripción |
| --- | --- |
| `mode` | `tentacle` o entrega local. |
| `tentacle_ip`, `tentacle_port` | Destino de Tentacle. |
| `tentacle_client`, `tentacle_opts` | Cliente y opciones de Tentacle. |
| `local_folder` | Carpeta para la entrega local. |
| `temp` | Carpeta temporal. |
| `pre_cmd` | Comando que se ejecuta antes de cada llamada a `one*`, por ejemplo `ssh root@frontend`. |
| `agent_interval` | Intervalo del agente. |
| `agent_group` | Grupo del agente. |
| `MODULE_GROUP`, `MODULE_INTERVAL`, `MODULE_TAGS` | Valores por defecto de los módulos. |
| `cluster_agent_header`, `host_agent_header`, `storage_agent_header`, `vm_agent_header` | Prefijos de los nombres de agente. |
| `cluster_monitoring`, `host_monitoring`, `storage_monitoring`, `vm_monitoring` | Activan o desactivan cada tipo de objeto. |
| `RENAME <origen> TO <destino>` | Renombra un objeto antes de publicarlo. |
| `REJECT <objeto>` | Excluye un objeto. |

Ejemplo:

```ini
mode=tentacle
tentacle_ip=<SERVIDOR_PANDORA>
tentacle_port=41121
agent_interval=300
agent_group=OpenNebula
cluster_agent_header=ON_Cluster_
storage_agent_header=ON_DS_
cluster_monitoring=1
host_monitoring=1
storage_monitoring=1
vm_monitoring=1
```

## Verificar

Ejecuta el plugin a mano y revisa los agentes generados:

```bash
./pandora_opennebula.pl pandora_opennebula.conf
```

Para confirmar la salida de la CLI antes de ejecutar el plugin:

```bash
onecluster list -x
onehost list -x
onedatastore list -x
onevm list -k -x
```

## Entender los resultados

- **Agentes de clúster:** `ON_Cluster_<cluster>`, con memoria y CPU reservadas.
- **Agentes de host:** el nombre del host, con estado, zombis, error, memoria disponible, CPU disponible, disco disponible y VM en ejecución.
- **Agentes de datastore:** `ON_DS_<datastore>`, con el porcentaje de disco libre.
- **Agentes de VM:** el nombre de la VM, con estado, red TX y RX, memoria asignada, CPU asignada y tiempo en ejecución. El agente del host es el padre.

El conjunto exacto de módulos depende del tipo de objeto y de los campos que devuelve la CLI de OpenNebula. El plugin no añade umbrales; configúralos en Pandora FMS.

## Uso y resolución de problemas

- **No aparecen agentes** — los comandos `one*` fallan, el usuario no puede listar los objetos o el `pre_cmd` no alcanza el front-end.
- **Solo aparecen algunos tipos de objeto** — la clave `*_monitoring` correspondiente está desactivada.
- **Falta un datastore o un host** — el objeto se ha rechazado o la salida XML no lo contiene.
- **Los nombres de agente no son los esperados** — revisa las claves `*_agent_header` y las reglas `RENAME`.
- **Falla la entrega por Tentacle** — revisa `tentacle_ip`, `tentacle_port` y la ruta de `tentacle_client`.
- **La salida de OpenNebula 6/7 es distinta** — compara los campos XML y ajusta el análisis.

## Referencia

### Claves de configuración

| Clave | Descripción |
| --- | --- |
| `mode` | Modo de entrega. |
| `tentacle_ip`, `tentacle_port` | Destino de Tentacle. |
| `tentacle_client`, `tentacle_opts` | Cliente y opciones de Tentacle. |
| `local_folder` | Carpeta de entrega local. |
| `temp` | Carpeta temporal. |
| `pre_cmd` | Comando antes de cada llamada a la CLI. |
| `agent_interval` | Intervalo del agente. |
| `agent_group` | Grupo del agente. |
| `MODULE_GROUP`, `MODULE_INTERVAL`, `MODULE_TAGS` | Valores por defecto de los módulos. |
| `cluster_agent_header`, `host_agent_header`, `storage_agent_header`, `vm_agent_header` | Prefijos de los agentes. |
| `cluster_monitoring`, `host_monitoring`, `storage_monitoring`, `vm_monitoring` | Interruptores por tipo de objeto. |
| `RENAME`, `REJECT` | Filtros de objetos. |

### Comandos ejecutados

| Comando | Objetos |
| --- | --- |
| `onecluster list -x` | Clústeres |
| `onehost list -x` | Hosts |
| `onedatastore list -x` | Datastores |
| `onevm list -k -x` | Máquinas virtuales |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.opennebula` |
| Nombre en el Marketplace | Monitorización de OpenNebula |
| Paquete | `pandora_opennebula_linux.zip` |
| Tipo | Plugin del lado del servidor, generador de agentes |
| Ejecutable | `pandora_opennebula` |
| Licencia | Descarga gratuita |
