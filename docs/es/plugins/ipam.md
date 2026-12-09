# Plugin IPAM DHCP

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin IPAM DHCP lee los ámbitos, rangos de exclusión, reservas y concesiones de un servidor DHCP de Windows y publica el uso, las direcciones disponibles, libres, asignadas y reservadas de cada ámbito. Puede imprimir los módulos para un agente de Pandora FMS o publicar un documento de Discovery para el inventario IPAM.

El plugin es un **plugin de agente con modo Discovery opcional**. En modo plugin de agente, el agente lo ejecuta e ingiere el XML de los módulos; en modo plugin de servidor, construye un documento de descubrimiento con los datos de la red DHCP.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Servidor DHCP de Windows con el módulo PowerShell DHCP | `Necesario` | El plugin ejecuta los cmdlets `Get-DhcpServerv4*` |
| Host que pueda ejecutar los comandos PowerShell | `Necesario` | Los comandos se ejecutan en local o mediante el `exe` configurado |
| Perl con `PandoraFMS::PluginTools`, `Net::Ping` y `Thread::Queue` | `Necesario` si se ejecuta desde el código fuente | El script importa esos módulos |
| Versiones actuales de Windows Server | `No validado` | No existe un registro de validación por versión |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un servidor DHCP de Windows** con el módulo PowerShell DHCP.
2. **Un host que pueda ejecutar los comandos PowerShell**, en local o mediante `exe`.
3. **Los módulos Perl** indicados arriba, o el ejecutable de Windows empaquetado.
4. **Permiso de lectura** de los ámbitos, reservas y concesiones DHCP.
5. **El agente de Pandora FMS** para el modo plugin de agente, o el servidor de Pandora FMS para el modo Discovery.

### Instalar el plugin

Copia `ipam_agent_tool.pl` o `ipam_agent_tool.exe` al host que lo ejecutará. La versión de código fuente necesita los módulos Perl y `PandoraFMS::PluginTools`; el ejecutable incluye el runtime.

## Configurar

El plugin lee un fichero de configuración mediante `PandoraFMS::PluginTools`. Las claves principales son:

| Clave | Descripción |
| --- | --- |
| `exe` | Prefijo de comando para ejecutar PowerShell, por ejemplo `powershell` o un envoltorio de ejecución remota. |
| `module_header` | Prefijo de los nombres de módulo. |
| `agent_name` | Nombre del agente para el modo plugin de servidor. |
| `agent_alias` | Alias del agente. |
| `ping_enabled` | `1` hace ping a las direcciones para comprobar si están en uso. |
| `ping_timeout` | Tiempo de espera del ping en segundos. |
| `ping_block` | Número de direcciones por bloque de ping. |
| `as_server_plugin` | `1` publica un documento de Discovery en lugar de XML de módulos. |
| Claves de entrega | `mode`, `tentacle_ip`, `tentacle_port`, `local_folder`, `temp`. |

Ejemplo:

```ini
exe=powershell
module_header=DHCP_
agent_name=dhcp01
ping_enabled=0
ping_timeout=1
ping_block=50
as_server_plugin=0
```

Los nombres de módulo son `<module_header>[<red>] dhcp usage`, `... dhcp available ips`, `... dhcp free ips`, `... dhcp assigned ips` y `... dhcp reserved ips`.

## Verificar

Ejecuta el plugin a mano y revisa la salida:

```bash
./ipam_agent_tool.pl ipam.conf
```

En modo plugin de agente imprime el XML de los módulos; en modo plugin de servidor imprime el documento de descubrimiento. Si los comandos PowerShell fallan, el plugin informa del error y no devuelve datos para el ámbito afectado.

## Entender los resultados

- **Uso:** porcentaje de direcciones en uso en el ámbito.
- **Disponibles:** direcciones de los rangos válidos, incluidas las reservadas.
- **Libres:** direcciones disponibles que no están reservadas.
- **Asignadas:** concesiones más reservas.
- **Reservadas:** número de reservas.
- **Modo Discovery:** un objeto JSON con las redes DHCP, rangos, rangos de exclusión, reservas y concesiones.

El plugin calcula las direcciones disponibles a partir del rango del ámbito y de los rangos de exclusión; no cuenta direcciones fuera del rango.

## Uso y resolución de problemas

- **No aparecen ámbitos** — el módulo PowerShell DHCP no está disponible o el usuario no puede leer los ámbitos.
- **`exe` está vacío en Linux** — configura `exe` con un comando que ejecute PowerShell en remoto, o ejecuta el plugin en Windows.
- **El ping es lento** — reduce `ping_block` o desactiva `ping_enabled`.
- **El documento de descubrimiento está vacío** — `as_server_plugin` no está activo o fallaron las consultas DHCP.
- **Los nombres de módulo no son los esperados** — revisa `module_header`.
- **El agente no ejecuta el plugin** — revisa la línea `module_plugin` y los permisos del script.

## Referencia

### Claves de configuración

| Clave | Descripción |
| --- | --- |
| `exe` | Prefijo de ejecución de PowerShell. |
| `module_header` | Prefijo de los módulos. |
| `agent_name`, `agent_alias` | Identidad del agente para el modo servidor. |
| `ping_enabled`, `ping_timeout`, `ping_block` | Opciones de ping. |
| `as_server_plugin` | Modo Discovery. |
| `mode`, `tentacle_ip`, `tentacle_port`, `local_folder`, `temp` | Opciones de entrega. |

### Comandos PowerShell

| Comando | Datos |
| --- | --- |
| `Get-DhcpServerv4Scope` | Ámbitos |
| `Get-DhcpServerv4ExclusionRange` | Rangos de exclusión |
| `Get-DhcpServerv4ScopeStatistics` | Porcentaje de uso |
| `Get-DhcpServerv4Reservation` | Reservas |
| `Get-DhcpServerv4Lease` | Concesiones activas |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.ipam` |
| Nombre en el Marketplace | IPAM DHCP |
| Paquete | `ipam_agent_tool.zip` |
| Tipo | Plugin de agente, Discovery opcional |
| Ejecutable | `ipam_agent_tool` |
| Licencia | Descarga gratuita |
