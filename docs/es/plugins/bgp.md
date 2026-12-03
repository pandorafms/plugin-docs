# Plugin de monitorización BGP

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización BGP comprueba los vecinos BGP de un router por SNMP y devuelve un único valor: `1` cuando todos los vecinos están establecidos y enviando prefijos, y `0` cuando algún vecino está caído, administrativamente deshabilitado, no envía prefijos o el router no se puede consultar.

El plugin es un **plugin de servidor** de Pandora FMS. Se ejecuta en el servidor de Pandora FMS, se conecta al router con una comunidad SNMP, lee la MIB BGP4 e imprime el resultado en la salida estándar. No crea un agente ni un módulo por sí mismo: el módulo se crea en Pandora FMS con el plugin y recibe el valor `1` o `0` en cada ejecución.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Routers que exponen la MIB BGP4 (`1.3.6.1.2.1.15`) | `Necesario` | El plugin lee `bgpPeerState`, `bgpPeerAdminStatus` y `bgpPeerInUpdates` |
| SNMP v1 o v2c | `Necesario` | El plugin abre la sesión con `-version => 2` y una comunidad |
| SNMP v3 | `No soportado` | El plugin no tiene opciones para SNMPv3 |
| Módulo Perl `Net::SNMP` | `Necesario` | El script importa `Net::SNMP` |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un router con BGP configurado** y la MIB BGP4 habilitada en su agente SNMP.
2. **La comunidad SNMP** que permite lectura de la MIB BGP4.
3. **Acceso de red** desde el servidor de Pandora FMS al router por UDP `161`.
4. **El módulo Perl `Net::SNMP`** instalado en el servidor de Pandora FMS. En Debian y Ubuntu está en `libnet-snmp-perl`; en Rocky Linux y RHEL, en `perl-Net-SNMP`.

### Instalar el plugin

Copia `bgp_plugin.pl` al directorio de plugins del servidor de Pandora FMS y dale permiso de ejecución:

```bash
cp bgp_plugin.pl /usr/share/pandora_server/util/plugin/
chmod +x /usr/share/pandora_server/util/plugin/bgp_plugin.pl
```

Regístralo en la consola desde **Plugins → Gestión → Crear**:

| Campo | Valor |
| --- | --- |
| Nombre | `BGP Plugin` |
| Fichero | `bgp_plugin.pl` |
| Timeout | `20` |
| Parámetros | `-r _field1_ -c _field2_` |
| Macros | `router`, `community` |

La definición incluida en el paquete ya contiene estos valores. Instala el paquete desde la consola si prefieres no crear la definición a mano.

## Configurar

El plugin acepta dos parámetros:

```bash
bgp_plugin.pl -r <ROUTER> -c <COMUNIDAD>
```

| Opción | Obligatoria | Descripción |
| --- | --- | --- |
| `-r`, `--router` | Sí | Dirección o nombre del router. |
| `-c`, `--community` | Sí | Comunidad SNMP de lectura. |
| `-v` | No | Imprime la versión y el texto de uso. |
| `-h`, `--help` | No | Imprime el texto de uso. |

Crea un módulo en Pandora FMS que use el plugin:

| Campo del módulo | Valor |
| --- | --- |
| Tipo de módulo | `generic_proc` |
| Plugin | `BGP Plugin` |
| Router | Dirección del router |
| Community | Comunidad SNMP |
| Intervalo del módulo | El intervalo de sondeo deseado |

`generic_proc` interpreta `1` como normal y `0` como crítico, que es justo lo que devuelve el plugin. Si prefieres un módulo de datos genérico, crea un módulo `generic_data` y configura `min_critical` a `1` para que un valor `0` genere una alerta crítica.

## Verificar

Ejecuta el plugin a mano desde el servidor de Pandora FMS:

```bash
/usr/share/pandora_server/util/plugin/bgp_plugin.pl -r <ROUTER> -c <COMUNIDAD>
```

La salida es una línea:

```text
1
```

o

```text
0
```

`1` significa que todos los vecinos BGP están establecidos y envían al menos un prefijo. `0` significa que al menos un vecino no está establecido, un vecino está administrativamente caído, un vecino no envía prefijos, el router no expone información BGP o la consulta SNMP ha fallado.

## Entender los resultados

El plugin evalúa cada fila de la tabla `bgpPeerTable`:

- **Estado del vecino:** el vecino debe estar en `established` (estado `6`). Cualquier otro estado produce `0`.
- **Estado administrativo:** cuando un vecino no está establecido y su estado administrativo es `2` (down), el plugin lo ignora y no hace fallar la comprobación. Así se evitan alertas de vecinos deshabilitados a propósito.
- **Prefijos recibidos:** un vecino establecido que informa de cero prefijos en `bgpPeerInUpdates` produce `0`.
- **Sin datos BGP:** si la consulta SNMP no devuelve filas de vecinos, el plugin produce `0`.
- **Fallo de SNMP:** si no se puede abrir la sesión o leer un OID necesario, el plugin produce `0`.

El plugin no indica qué vecino ha provocado el fallo. Usa `snmpwalk` contra el router para identificar al vecino cuando el módulo esté crítico.

## Uso y resolución de problemas

- **`Can't locate Net/SNMP.pm`** — instala el módulo Perl `Net::SNMP` en el servidor de Pandora FMS.
- **Siempre `0` con el router sano** — revisa la comunidad, la ACL de SNMP, UDP `161` y que el router exponga la MIB BGP4. Ejecuta `snmpwalk -v2c -c <COMUNIDAD> <ROUTER> 1.3.6.1.2.1.15` para confirmarlo.
- **`Message size exceeded buffer maxMsgSize`** — la respuesta SNMP supera el búfer de la sesión. El plugin usa `get_bulk_request` con 20 repeticiones; reduce el número de vecinos BGP o consulta el router desde un host con un búfer SNMP mayor.
- **Un vecino deshabilitado a propósito hace que el módulo sea crítico** — el plugin ignora los vecinos administrativamente caídos, pero un vecino habilitado y no establecido sigue produciendo `0`. Deshabilita el vecino en el router o ajusta la comprobación.
- **El módulo no se actualiza** — confirma que el plugin está registrado con los parámetros `-r _field1_ -c _field2_` y que el módulo tiene router y comunidad.

## Referencia

### Opciones de línea de comandos

| Opción | Descripción |
| --- | --- |
| `-r <router>` | Dirección o nombre del router. |
| `-c <community>` | Comunidad SNMP de lectura. |
| `-v` | Imprime la versión y el uso. |
| `-h` | Imprime el uso. |

### Objetos SNMP consultados

| Objeto | OID |
| --- | --- |
| `bgpPeerRemoteAddr` | `1.3.6.1.2.1.15.3.1.7` |
| `bgpPeerState` | `1.3.6.1.2.1.15.3.1.2` |
| `bgpPeerAdminStatus` | `1.3.6.1.2.1.15.3.1.3` |
| `bgpPeerInUpdates` | `1.3.6.1.2.1.15.3.1.10` |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.bgp` |
| Nombre en el Marketplace | Monitorización BGP |
| Paquete | `bgp_plugin.pspz2` |
| Tipo | Plugin de servidor, SNMP |
| Ejecutable | `bgp_plugin.pl` |
| Licencia | Descarga gratuita |
