# Plugin de monitorización de Tuxedo

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de Tuxedo lee un dominio Oracle Tuxedo a través de `tmadmin` y publica los totales del dominio, las interfaces, las colas, los servicios, los servidores y los clientes como módulos de Pandora FMS. Es un **plugin de agente**: el agente de Pandora FMS del host de Tuxedo lo ejecuta, lee el XML de los módulos y actualiza los módulos de ese agente.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Oracle Tuxedo con `tmadmin` disponible en el host del agente | `Necesario` | El plugin ejecuta comandos `tmadmin` |
| Entorno de Tuxedo configurado para el usuario del agente | `Necesario` | `TUXDIR`, `APPDIR` y `TUXCONFIG` deben resolver el dominio |
| Perl en el host del agente | `Necesario` | El plugin es un script Perl |
| Tuxedo 11gR1 | `Objetivo documentado` | La configuración de ejemplo usa rutas de Tuxedo 11gR1 |
| Tuxedo 22.1 y posteriores | `No validado` | No existe un registro de validación por versión |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Oracle Tuxedo** en el host que ejecuta el agente de Pandora FMS.
2. **Las variables de entorno de Tuxedo** configuradas para el usuario del agente.
3. **`tmadmin` en `PATH`**.
4. **Perl** en el host del agente.
5. **El script del plugin y el fichero de configuración** en el directorio de plugins del agente.

### Instalar el plugin

Copia `Pandora_Plugin_Tuxedo.pl` y `zbea-tuxedo.conf` al directorio de plugins del agente de Pandora FMS, por ejemplo `/usr/share/pandora_agent/plugins/`, y da permiso de ejecución al script.

## Configurar

El plugin recibe el fichero de configuración como único argumento:

```bash
Pandora_Plugin_Tuxedo.pl zbea-tuxedo.conf
```

El fichero de configuración contiene una línea `tuxedo_stats` por comprobación:

```text
tuxedo_stats <instancia>;<comprobacion>;<argumento>
```

| Comprobación | Qué lee | Argumento |
| --- | --- | --- |
| `bbstats` | Totales del dominio: servidores, servicios, colas e interfaces | Ninguno |
| `check_interface` | Estado y contadores de las interfaces | Nombre de interfaz o `*` |
| `check_queue` | Carga, peticiones y longitud media de las colas | Nombre de cola o `*` |
| `check_service` | Estado y peticiones de los servicios | Nombre de servicio o `*` |
| `check_server` | Estado, uptime, peticiones y carga de los servidores | Nombre de servidor o `*` |
| `check_client` | Estado y peticiones de los clientes | Nombre de cliente o `*` |

Ejemplo:

```text
tuxedo_stats tmadmin;bbstats;
tuxedo_stats tmadmin;check_interface;*
tuxedo_stats tmadmin;check_queue;*
tuxedo_stats tmadmin;check_service;*
tuxedo_stats tmadmin;check_server;*
```

El primer campo es el nombre de la instancia de Tuxedo que se usa en los nombres de módulo. El segundo es la comprobación. El tercero es el nombre del objeto o `*` para todos.

## Verificar

Ejecuta el plugin a mano desde el host de Tuxedo:

```bash
./Pandora_Plugin_Tuxedo.pl zbea-tuxedo.conf
```

Una ejecución correcta imprime el XML de los módulos en la salida estándar. Si `tmadmin` no está en el entorno de Tuxedo, el comando no devuelve datos o devuelve un error.

## Entender los resultados

El plugin crea módulos llamados `Tux_<Metrica>_<instancia>` y, en las comprobaciones por objeto, `Tux_<Metrica>_<instancia>_<objeto>`:

- `Tux_TotalServerCount_<instancia>`, `Tux_TotalServiceCount_<instancia>`, `Tux_TotalQueueCount_<instancia>`, `Tux_TotalInterfaceCount_<instancia>`.
- `Tux_InterfaceStatus_*`, `Tux_InterfaceRequestsDone_*`, `Tux_InterfaceRequestsQueued_*`, `Tux_InterfaceActiveObjects_*`.
- `Tux_WkQueued_*`, `Tux_RequestsQueued_*`, `Tux_AvgQueueLength_*`.
- `Tux_ServiceStatus_*`, `Tux_ServiceRequestsDone_*`.
- `Tux_ServerStatus_*`, `Tux_ServerUptime_*`, `Tux_ServerRequestsDone_*`, `Tux_ServerLoadDone_*`.
- `Tux_ClientStatus_*`, `Tux_ClientUptime_*`, `Tux_ClientRequestsMade_*`, `Tux_ClientRequestsOutstanding_*`.

El conjunto exacto depende de las comprobaciones del fichero de configuración y de la versión de Tuxedo. El plugin no añade umbrales; configúralos en Pandora FMS.

## Uso y resolución de problemas

- **No aparecen módulos** — `tmadmin` no está en `PATH`, el entorno de Tuxedo no está configurado para el usuario del agente o el dominio no está en ejecución.
- **Una comprobación no devuelve nada** — el nombre de la comprobación o del objeto es incorrecto, o el objeto no existe.
- **Los nombres de módulo cambian tras un renombrado** — el nombre del objeto forma parte del nombre del módulo.
- **El agente no ejecuta el plugin** — revisa la línea `module_plugin` de la configuración del agente y los permisos del script.
- **Tuxedo 22 devuelve una salida distinta** — compara la salida de `tmadmin` y ajusta el análisis del script.

## Referencia

### Líneas de configuración

| Campo | Descripción |
| --- | --- |
| `tuxedo_stats` | Palabra clave fija. |
| `<instancia>` | Nombre de la instancia de Tuxedo usado en los módulos. |
| `<comprobacion>` | `bbstats`, `check_interface`, `check_queue`, `check_service`, `check_server` o `check_client`. |
| `<argumento>` | Nombre del objeto o `*`. |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.tuxedo` |
| Nombre en el Marketplace | Monitorización de Tuxedo |
| Paquete | `Pandora_Plugin_Tuxedo_windows.zip` |
| Tipo | Plugin de agente, XML de módulo |
| Ejecutable | `Pandora_Plugin_Tuxedo.pl` |
| Licencia | Descarga gratuita |
