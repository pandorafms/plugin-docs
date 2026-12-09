# Módulos legacy para Linux

*Artículo actualizado por última vez: 2026-12-03.*

## Qué hace

La colección Módulos legacy para Linux agrupa 24 definiciones de módulo de la antigua Library de Pandora FMS que usan el formato `module_begin…module_end`. Incluye la comprobación de sesiones de OpenVPN y las 23 comprobaciones de DRBD.

Es una **colección de definiciones de módulo**, no un plugin. No instala un agente ni un binario: cada bloque se importa en la configuración del agente de Pandora FMS para Linux o se crea como módulo en la consola.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Agente de Pandora FMS para Linux en el host monitorizado | `Necesario` | Las definiciones las ejecuta el agente |
| Log de OpenVPN en `/var/log/openvpn.log` | `Necesario` para el módulo de OpenVPN | El módulo lee ese fichero |
| DRBD 8 con `drbd-overview`, `drbdadm` y `/proc/drbd` | `Necesario` para los módulos de DRBD | Las definiciones usan esos comandos y ficheros |
| Pacemaker/Corosync con `crm` | `Necesario` para los módulos de estado del clúster | Las definiciones ejecutan `crm status` |
| DRBD 9 y posteriores | `No validado` | Las definiciones usan comandos de DRBD 8 |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un agente de Pandora FMS para Linux** en el host monitorizado.
2. **`cat`, `grep`, `gawk`, `drbd-overview`, `drbdadm` y `crm`** en el host, según los módulos que se usen.
3. **Acceso a `/var/log/openvpn.log` y `/proc/drbd`** y a las herramientas de DRBD/Heartbeat.
4. **Permiso de lectura del log y del estado de DRBD** para el usuario del agente.

## Configurar

Copia los bloques de `linux.txt` en el fichero de configuración del agente Linux, o crea los módulos en la consola con los mismos campos.

Grupos de módulos recomendados:

| Grupo | Módulos |
| --- | --- |
| `Legacy Linux OpenVPN` | `OpenVPN_Sessions` |
| `Legacy Linux DRBD` | Uso del sistema de ficheros, estado, rol, estado del sistema de ficheros, red, disco, activity log, bitmap, pending, local count, unacknowledged, epoch, application pending, write order y out-of-sync |
| `Legacy Linux DRBD Cluster` | Estado de MySQL, Apache, servidor de Pandora, sistema de ficheros e IP mediante `crm status` |
| `Legacy Linux DRBD Heartbeat` | Número de procesos Heartbeat |

Los módulos se migran tal cual. Revisa los comandos y las rutas antes de activarlos.

## Verificar

Ejecuta los módulos a mano desde el agente o créalos deshabilitados primero, actívalos después y comprueba el primer valor. El módulo de OpenVPN cuenta líneas históricas del log; los módulos de DRBD devuelven los valores de `drbd-overview`, `drbdadm` y `/proc/drbd`.

## Entender los resultados

- **OpenVPN:** `OpenVPN_Sessions`, `generic_data_inc`, cuenta las líneas `Peer Connection Initiated` del log.
- **DRBD, sistema de ficheros:** porcentaje de uso, estado, rol y estado del sistema de ficheros.
- **DRBD, red y disco:** envío/recepción, escritura/lectura, activity log, bitmap, pending, local count, unacknowledged, epoch, application pending, write order y out-of-sync.
- **DRBD, clúster:** estado de MySQL, Apache, servidor de Pandora, sistema de ficheros e IP mediante `crm status`.
- **Heartbeat:** número de procesos Heartbeat en ejecución.

El valor exacto depende de la versión de DRBD y del estado del clúster.

## Uso y resolución de problemas

- **El módulo de OpenVPN devuelve un número alto** — cuenta líneas históricas del log, no sesiones activas.
- **Los módulos de DRBD están vacíos** — DRBD 9 no proporciona la misma salida de `drbd-overview` ni el mismo formato de `/proc/drbd`.
- **`crm: command not found`** — el host no tiene Pacemaker/Corosync o la shell `crm`.
- **El módulo de sistema de ficheros falla** — el comando `drbd-overview` no está instalado.
- **El agente no ejecuta el módulo** — revisa la línea `module_plugin` o el comando del módulo en la consola.

## Referencia

### Módulos

| Módulo | Tipo | Comprobación |
| --- | --- | --- |
| `OpenVPN_Sessions` | `generic_data_inc` | Líneas históricas del log de OpenVPN |
| `% Use filesystem` | `generic_data` | Uso del sistema de ficheros |
| `Status drbd` | `generic_data_string` | Estado de conexión de DRBD |
| `Role drbd` | `generic_data_string` | Rol de DRBD |
| `Filesystem Status` | `generic_data_string` | Estado del disco de DRBD |
| `Network_Send__DRBD` | `generic_data` | KB enviados al par |
| `Network_Received__DRBD` | `generic_data` | KB recibidos del par |
| `Disk_write__DRBD` | `generic_data` | KB escritos en local |
| `Disk_read__DRBD` | `generic_data` | KB leídos en local |
| `Activity_log__DRBD` | `generic_data` | Número del activity log |
| `Bit_map__DRBD` | `generic_data` | Área del bitmap |
| `Pending__DRBD` | `generic_data` | Peticiones pendientes |
| `Local_count__DRBD` | `generic_data` | Peticiones locales |
| `Unacknowledged__DRBD` | `generic_data` | Peticiones sin confirmar |
| `Epoch__DRBD` | `generic_data` | Elementos de epoch |
| `Aplication_pending__DRBD` | `generic_data` | Peticiones pendientes de aplicación |
| `Write_Order__DRBD` | `generic_data_string` | Método de write order |
| `Out_of_sync__DRBD` | `generic_data` | Almacenamiento fuera de sincronía |
| `Mysql_drbd_status` | `generic_data_string` | Estado de MySQL mediante `crm` |
| `Apache_drbd_status` | `generic_data_string` | Estado de Apache mediante `crm` |
| `Pandora_server_drbd_status` | `generic_data_string` | Estado del servidor de Pandora mediante `crm` |
| `fs_mysql_status` | `generic_data_string` | Estado del sistema de ficheros de MySQL mediante `crm` |
| `Heartbeat Processes` | `generic_data` | Procesos Heartbeat en ejecución |
| `IP_mysql_status` | `generic_data_string` | Estado de la IP de MySQL mediante `crm` |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.legacy_modules_linux` |
| Nombre en el Marketplace | Módulos legacy para Linux |
| Paquete | `linux.txt` |
| Tipo | Colección de definiciones de módulo |
| Licencia | Descarga gratuita |
