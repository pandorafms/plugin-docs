# Módulos legacy para Windows

*Artículo actualizado por última vez: 2026-12-03.*

## Qué hace

La colección Módulos legacy para Windows agrupa 16 definiciones de módulo de la antigua Library de Pandora FMS que usan el formato `module_begin…module_end`. Incluye la comprobación del grupo de MS Cluster y las comprobaciones de servicio, proceso, carpeta de datos y planificador TSM de Lotus Domino.

Es una **colección de definiciones de módulo**, no un plugin. No instala un agente ni un binario: cada bloque se importa en la configuración del agente de Pandora FMS para Windows o se crea como módulo en la consola.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Agente de Pandora FMS para Windows en el host monitorizado | `Necesario` | Las definiciones las ejecuta el agente |
| Servicios y procesos de MS Cluster y Lotus Domino | `Necesario` para los módulos correspondientes | Los módulos comprueban esos servicios y procesos |
| `tasklist`, `wmic` o los módulos de servicio/proceso del agente | `Necesario` | Las definiciones usan los campos de módulo del agente |
| Versiones de Windows Server | `No validado` | Las definiciones se migraron de la Library de 2017 |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un agente de Pandora FMS para Windows** en el host monitorizado.
2. **Los servicios y procesos** a los que hacen referencia los módulos: MS Cluster, Lotus Domino, PGPserv, slapd, nhttp, nrouter, nsmtp, nldap, namgr, npop3, diiop, nserver y TSM_Scheduler.
3. **Permiso para leer los servicios y la carpeta de datos** que usan los módulos.

## Configurar

Copia los bloques de `windows.txt` en el fichero de configuración del agente Windows, o crea los módulos en la consola con los mismos campos.

Grupos de módulos recomendados:

| Grupo | Módulos |
| --- | --- |
| `Legacy Windows MS Cluster` | `Group Online` |
| `Legacy Windows Lotus Domino` | `LotusDominoServer`, `nhttp.exe`, `nrouter.exe`, `nsmtp.exe`, `nldap.exe`, `namgr.exe`, `npop3.exe`, `diiop`, `TSM_Scheduler` |
| `Legacy Windows Lotus Processes` | `Proc PGPserv`, `nserver.exe` |
| `Legacy Windows Lotus Security` | `Service PGPserv`, `slapd-ssg0x116`, `slapd-duct` |
| `Legacy Windows Lotus Storage` | `FileDirSize` |

Los módulos se migran tal cual. Revisa los comandos, los nombres de servicio y las rutas antes de activarlos.

## Verificar

Ejecuta cada módulo a mano desde el agente o créalo deshabilitado primero, actívalo después y comprueba el primer valor. Los módulos de servicio y proceso devuelven `1` cuando el servicio o el proceso está en ejecución y `0` cuando no lo está.

## Entender los resultados

- **MS Cluster:** `Group Online`, `generic_data`, cuenta los grupos del clúster que no están online.
- **Servicio de Lotus Domino:** `LotusDominoServer`, `generic_proc`, comprueba el servicio de Domino.
- **Servicios de Lotus Domino:** `nhttp.exe`, `nrouter.exe`, `nsmtp.exe`, `nldap.exe`, `namgr.exe`, `npop3.exe`, `diiop` y `TSM_Scheduler`, todos `generic_proc`.
- **Procesos de Lotus:** `Proc PGPserv` y `nserver.exe`, ambos `generic_proc`.
- **Servicios de seguridad:** `Service PGPserv`, `slapd-ssg0x116` y `slapd-duct`, todos `generic_proc`.
- **Almacenamiento:** `FileDirSize`, `generic_data`, tamaño de `i:LotusDominoData2`.

El valor exacto depende del estado del servicio o proceso y de la salida del comando.

## Uso y resolución de problemas

- **Un módulo de servicio siempre está crítico** — el nombre del servicio es distinto en el host o el servicio está detenido.
- **Los módulos de proceso siempre están críticos** — el nombre del proceso incluye `.exe` o el proceso se ejecuta con otra cuenta.
- **`FileDirSize` no devuelve nada** — la ruta `i:LotusDominoData2` no existe. Cámbiala en el comando del módulo.
- **`Group Online` no devuelve datos** — la línea `module_exec` contiene un placeholder (`<cluster group>`) y hay que completarla con el comando del clúster.
- **Faltan los checks TCP remotos** — la Library describe los checks de los puertos 45103 y 25 como módulos de red remotos, sin bloque `module_begin`, así que no están en esta colección.

## Referencia

### Módulos

| Módulo | Tipo | Comprobación |
| --- | --- | --- |
| `Group Online` | `generic_data` | Estado del grupo de MS Cluster |
| `LotusDominoServer` | `generic_proc` | Servicio de Lotus Domino |
| `FileDirSize` | `generic_data` | Tamaño de la carpeta de datos de Lotus Domino |
| `Proc PGPserv` | `generic_proc` | Proceso PGPserv |
| `Service PGPserv` | `generic_proc` | Servicio PGPserv |
| `slapd-ssg0x116` | `generic_proc` | Servicio slapd-ssg0x116 |
| `slapd-duct` | `generic_proc` | Servicio slapd-duct |
| `nhttp.exe` | `generic_proc` | Servicio HTTP |
| `nrouter.exe` | `generic_proc` | Servicio Router |
| `nsmtp.exe` | `generic_proc` | Servicio SMTP |
| `nldap.exe` | `generic_proc` | Servicio LDAP |
| `namgr.exe` | `generic_proc` | Servicio AgentManager |
| `npop3.exe` | `generic_proc` | Servicio POP3 |
| `diiop` | `generic_proc` | Servicio DIIOP |
| `nserver.exe` | `generic_proc` | Proceso servidor |
| `TSM_Scheduler` | `generic_proc` | Servicio del planificador TSM |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.legacy_modules_windows` |
| Nombre en el Marketplace | Módulos legacy para Windows |
| Paquete | `windows.txt` |
| Tipo | Colección de definiciones de módulo |
| Licencia | Descarga gratuita |
