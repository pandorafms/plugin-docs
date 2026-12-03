# Plugin de monitorización de GlusterFS

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de GlusterFS lee el estado de los volúmenes GlusterFS de un nodo y crea un agente de Pandora FMS por volumen. Cada ejecución lanza el comando local `gluster`, analiza el estado de los bricks, sus detalles y sus contadores de memoria, y publica el resultado como módulos de un agente llamado `<prefijo>_Glusterfs_volume_<volumen>`.

El plugin es un **generador de agentes del lado del servidor**: se ejecuta en un nodo GlusterFS (o en un host que pueda ejecutar `gluster` contra el clúster) y entrega el agente generado mediante Tentacle o una carpeta de datos local. No instala nada en los nodos Gluster más allá de la CLI `gluster`, que ya forma parte de GlusterFS.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| GlusterFS con la CLI `gluster` disponible en el host del plugin | `Necesario` | El plugin ejecuta `gluster volume list` y `gluster volume status` |
| Acceso al demonio de gestión de Gluster desde el host del plugin | `Necesario` | La CLI debe poder consultar el clúster |
| Perl y la librería `PandoraFMS::PluginTools` | `Necesario` | El plugin importa `PandoraFMS::PluginTools` |
| Cliente Tentacle, cuando `mode=tentacle` | `Necesario` para entrega por Tentacle | El plugin entrega el documento del agente con `tentacle_client` |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un nodo GlusterFS o un host con la CLI `gluster` configurada** y acceso al clúster.
2. **La librería Perl `PandoraFMS::PluginTools`**, instalada con el servidor de Pandora FMS.
3. **Un destino para el agente generado**: Tentacle o una carpeta de datos local.
4. **Los nombres de los volúmenes** que se quieren monitorizar, o `all=1` para recorrer todos los que devuelve `gluster volume list`.

### Instalar el plugin

Copia `pandora_glusterfs.pl` y `pandora_glusterfs.conf` al host que ejecutará el plugin. La librería Perl forma parte de la instalación del servidor de Pandora FMS; si el plugin se ejecuta en otro host, instala la librería o ejecuta el plugin en el servidor de Pandora FMS con acceso a la CLI de Gluster.

## Configurar

El plugin recibe el fichero de configuración como único argumento:

```bash
./pandora_glusterfs.pl pandora_glusterfs.conf
```

El fichero es un fichero de texto con pares `clave=valor`. La configuración de ejemplo es:

```ini
mode=tentacle
tentacle_ip=<SERVIDOR_PANDORA>
tentacle_port=41121
prefix=prueba
all=1
volume=gv0
```

| Clave | Obligatoria | Valor por defecto | Descripción |
| --- | --- | --- | --- |
| `mode` | Sí | — | `tentacle` entrega el agente con Tentacle; cualquier otro valor lo copia en `local_folder`. |
| `tentacle_ip` | Con `mode=tentacle` | — | Dirección del servidor de Pandora FMS. |
| `tentacle_port` | No | `41121` | Puerto de Tentacle. |
| `tentacle_client` | No | `tentacle_client` | Ejecutable del cliente Tentacle. |
| `tentacle_opts` | No | Vacío | Opciones adicionales para el cliente Tentacle. |
| `local_folder` | Con `mode=local` | — | Carpeta donde se copia el documento del agente, normalmente `/var/spool/pandora/data_in`. |
| `prefix` | Sí | — | Prefijo del nombre del agente generado. |
| `all` | No | `0` | `1` recorre todos los volúmenes que devuelve `gluster volume list`; `0` monitoriza solo `volume`. |
| `volume` | Cuando `all=0` | — | Volumen que se monitoriza. |
| `module_group` | No | Vacío | Grupo de módulos asignado a los módulos generados. |

El nombre del agente es `<prefijo>_Glusterfs_volume_<volumen>`. Con `all=1`, el plugin crea un agente por volumen.

## Verificar

Ejecuta el plugin a mano con el fichero de configuración:

```bash
./pandora_glusterfs.pl pandora_glusterfs.conf
```

Una ejecución correcta imprime el XML generado o lo entrega en silencio, según el modo. Comprueba en la consola de Pandora FMS los agentes con el prefijo configurado, por ejemplo `prueba_Glusterfs_volume_gv0`.

Para confirmar que la CLI puede leer el clúster antes de ejecutar el plugin:

```bash
gluster volume list
gluster volume status <VOLUMEN> clients
gluster volume status <VOLUMEN> detail
gluster volume status <VOLUMEN> mem
```

## Entender los resultados

El plugin crea un agente por volumen y tres grupos de módulos por brick:

- **Clientes:** `<n>.Number clients`, el número de clientes conectados al brick.
- **Detalles del brick:** `<n>.Pid`, `<n>.Inode_size`, `<n>.Disk`, `<n>.Disk total`, `<n>.Inode_count` y `<n>.Free_Inodes`.
- **Memoria del brick:** `<n>.Arena`, `<n>.Ordblks`, `<n>.Smblks`, `<n>.Hblkhd`, `<n>.Hblks`, `<n>.Usmblks`, `<n>.Fsmblks`, `<n>.Uordblks`, `<n>.Fordblks` y `<n>.Keepcost`.

`<n>` es el número del brick en el orden en que lo devuelve `gluster volume status`. Los nombres de módulo son estables para un orden de bricks dado; si se añade o elimina un brick, la numeración puede cambiar.

El plugin no crea un módulo global de salud del volumen. Publica los contadores brutos de los bricks, así que crea los umbrales y los módulos de disponibilidad que encajen con tu despliegue de GlusterFS.

## Uso y resolución de problemas

- **`gluster: command not found`** — instala las herramientas de cliente de GlusterFS en el host del plugin o ejecútalo en un nodo Gluster.
- **`ERROR: [transfer_mode] set to [tentacle], but no [tentacle_ip] provided`** — rellena `tentacle_ip` o cambia a `mode=local` con `local_folder`.
- **No aparecen agentes en Pandora FMS** — revisa la dirección y el puerto de Tentacle, la ruta de `tentacle_client` y el permiso de escritura en `local_folder`.
- **Falta un volumen** — con `all=1`, el plugin solo monitoriza los volúmenes que devuelve `gluster volume list`. Comprueba que el volumen está iniciado y es visible desde el host del plugin.
- **Los nombres de módulo cambian al añadir un brick** — el número de brick es posicional. Revisa el mapeo de módulos después de un cambio de topología.

## Referencia

### Claves del fichero de configuración

| Clave | Descripción |
| --- | --- |
| `mode` | Modo de entrega: `tentacle` o local. |
| `tentacle_ip` | Dirección del servidor Tentacle. |
| `tentacle_port` | Puerto de Tentacle. |
| `tentacle_client` | Ejecutable del cliente Tentacle. |
| `tentacle_opts` | Opciones adicionales de Tentacle. |
| `local_folder` | Carpeta para la entrega local. |
| `prefix` | Prefijo del nombre del agente. |
| `all` | Monitorizar todos los volúmenes (`1`) o solo `volume` (`0`). |
| `volume` | Nombre del volumen cuando `all` no es `1`. |
| `module_group` | Grupo de módulos de los módulos generados. |

### Comandos ejecutados

| Comando | Propósito |
| --- | --- |
| `gluster volume list` | Lista los volúmenes. |
| `gluster volume status <volumen> clients` | Lee los clientes conectados por brick. |
| `gluster volume status <volumen> detail` | Lee el PID, los inodos y los detalles de disco por brick. |
| `gluster volume status <volumen> mem` | Lee los contadores de memoria por brick. |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.glusterfs` |
| Nombre en el Marketplace | Monitorización de GlusterFS |
| Paquete | `pandora_glusterfs.zip` |
| Tipo | Plugin de servidor, generador de agentes |
| Ejecutable | `pandora_glusterfs.pl` |
| Licencia | Descarga gratuita |
