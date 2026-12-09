# Plugin de monitorización de iptables

*Artículo actualizado por última vez: 2026-12-03.*

## Qué hace

El plugin de monitorización de iptables lee las tablas de seguimiento de conexiones de Netfilter y el flag de reenvío IP de un host Linux y devuelve las entradas activas, nuevas e inválidas de conntrack, las conexiones establecidas, en `TIME_WAIT`, `SYN_WAIT`, `FIN_WAIT` y sin respuesta, y el estado del reenvío como módulos de Pandora FMS.

El plugin es un **plugin de agente**: el agente de Pandora FMS del host Linux ejecuta el script, lee el XML de los módulos y actualiza los módulos de ese agente.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Kernel Linux con `/proc/net/stat/ip_conntrack` y `/proc/net/ip_conntrack` | `Necesario` | El script lee ambos ficheros |
| `bc`, `grep`, `awk`, `cat` y `rm` en el host del agente | `Necesario` | El script usa esos comandos |
| Kernels modernos con `nf_conntrack` en lugar de `ip_conntrack` | `No soportado` | El fichero antiguo `/proc/net/ip_conntrack` no está disponible |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un host Linux con conntrack de Netfilter habilitado**.
2. **Los ficheros legacy `/proc/net/ip_conntrack` y `/proc/net/stat/ip_conntrack`**.
3. **`bc`, `grep`, `awk`, `cat` y `rm`** en el host del agente.
4. **El agente de Pandora FMS para Linux** en el host.

### Instalar el plugin

Copia `iptables_plugin.sh` al directorio de plugins del agente de Pandora FMS y dale permiso de ejecución.

## Configurar

El plugin no recibe argumentos. Añádelo a la configuración del agente con una línea `module_plugin`:

```text
module_plugin iptables_plugin.sh
```

El script se ejecuta una vez por intervalo del agente e imprime el XML de los módulos. Escribe ficheros temporales en `/tmp`.

## Verificar

Ejecuta el plugin a mano en el host Linux:

```bash
./iptables_plugin.sh
```

Una ejecución correcta imprime los bloques de módulos. Si los ficheros de conntrack no existen, los contadores están vacíos o el script falla.

## Entender los resultados

El plugin crea estos módulos:

| Módulo | Significado |
| --- | --- |
| `Conntrack Active Entries` | Entradas activas en la tabla de conntrack. |
| `Conntrack New` | Conexiones nuevas en la tabla de conntrack. |
| `Conntrack Invalid` | Entradas inválidas de conntrack. |
| `fw_con_established` | Conexiones establecidas. |
| `fw_con_timewait` | Conexiones en `TIME_WAIT`. |
| `fw_con_syn_wait` | Conexiones en `SYN_WAIT`. |
| `fw_con_fin_wait` | Conexiones en `FIN_WAIT`. |
| `fw_con_unreplied` | Conexiones sin respuesta. |
| `fw_enabled` | Estado del reenvío IPv4 (`/proc/sys/net/ipv4/ip_forward`). |

Los contadores se leen de `/proc/net/stat/ip_conntrack` y `/proc/net/ip_conntrack`. El plugin no añade umbrales; configúralos en Pandora FMS.

## Uso y resolución de problemas

- **No aparecen módulos** — `/proc/net/ip_conntrack` no existe. Los kernels modernos exponen `nf_conntrack` en su lugar.
- **`bc: command not found`** — instala `bc` en el host del agente.
- **Los contadores están vacíos** — la tabla de conntrack está deshabilitada o el módulo del kernel no está cargado.
- **Permiso denegado** — el usuario del agente no puede leer los ficheros de `/proc/net`.
- **El agente no ejecuta el plugin** — revisa la línea `module_plugin` y los permisos del script.

## Referencia

### Ejecución por línea de comandos

```bash
iptables_plugin.sh
```

Sin argumentos y sin fichero de configuración.

### Ficheros leídos

| Fichero | Propósito |
| --- | --- |
| `/proc/net/stat/ip_conntrack` | Contadores de conntrack |
| `/proc/net/ip_conntrack` | Estados de conexión |
| `/proc/sys/net/ipv4/ip_forward` | Estado del reenvío |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.iptables` |
| Nombre en el Marketplace | Monitorización de iptables |
| Paquete | `iptables_plugin.zip` |
| Tipo | Plugin de agente, XML de módulo |
| Ejecutable | `iptables_plugin.sh` |
| Licencia | Descarga gratuita |
