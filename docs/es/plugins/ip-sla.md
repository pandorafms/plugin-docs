# Plugin de monitorización Cisco IP SLA

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización Cisco IP SLA lee una métrica de IP SLA de un router o switch Cisco por SNMP. Las operaciones IP SLA miden el rendimiento de red entre un dispositivo Cisco y un destino: tiempo de ida y vuelta, jitter, pérdida de paquetes, MOS, ICPIF, tiempos de respuesta HTTP y jitter ICMP.

Cada ejecución lee una métrica de una etiqueta IP SLA y muestra su valor en la salida estándar. El plugin es un **plugin de servidor**: se ejecuta en el servidor de Pandora FMS, necesita las herramientas de línea de comandos de Net-SNMP y no crea un agente. Se crea un módulo de Pandora FMS por métrica y etiqueta.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Dispositivos Cisco IOS o IOS-XE con operaciones IP SLA configuradas | `Necesario` | El plugin lee la MIB de IP SLA de Cisco (`1.3.6.1.4.1.9.9.42`) |
| SNMP v1, v2c o v3 | `Soportado` | El plugin acepta comunidad o usuario, autenticación y privacidad de SNMPv3 |
| `snmpwalk` y `snmpget` de Net-SNMP | `Necesario` | El script comprueba `snmpwalk` en `PATH` y llama a ambas herramientas |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un dispositivo Cisco con operaciones IP SLA configuradas** y acceso SNMP de lectura a la MIB de IP SLA.
2. **Las herramientas de Net-SNMP** (`snmpwalk`, `snmpget`) instaladas en el servidor de Pandora FMS.
3. **Acceso de red** desde el servidor de Pandora FMS al dispositivo por UDP `161`.
4. **La etiqueta o índice IP SLA** de la operación que se quiere leer. El plugin puede listar las etiquetas disponibles con `-s`.

### Instalar el plugin

Copia `pandora_ipsla.sh` al directorio de plugins del servidor de Pandora FMS y dale permiso de ejecución:

```bash
cp pandora_ipsla.sh /usr/share/pandora_server/util/plugin/
chmod +x /usr/share/pandora_server/util/plugin/pandora_ipsla.sh
```

Regístralo en la consola desde **Plugins → Gestión → Crear**. Como el plugin usa un conjunto distinto de opciones en cada módulo, el registro más sencillo usa los campos comunes a todas las lecturas (`target`, `community`, `version`, `tag`, `module`) y deja las opciones de SNMPv3 para los módulos que las necesiten.

## Configurar

El plugin se invoca con las opciones de conexión y la métrica que se quiere leer:

```bash
pandora_ipsla.sh -c <COMUNIDAD> -t <DESTINO> -v <VERSION> -g <ETIQUETA> -m <METRICA>
```

| Opción | Obligatoria | Descripción |
| --- | --- | --- |
| `-c <community>` | No | Comunidad SNMP de lectura, por defecto `public`. |
| `-t <target>` | Sí | Dirección o nombre del dispositivo Cisco. |
| `-v <version>` | Sí | Versión SNMP: `1`, `2c` o `3`. |
| `-g <tag>` | Sí | Etiqueta o índice IP SLA de la operación. |
| `-m <metric>` | Sí | Métrica que se quiere leer. Consulta [Métricas](#metricas). |
| `-s` | No | Lista las etiquetas IP SLA disponibles en el dispositivo y termina. |
| `-l <nivel>` | SNMPv3 | Nivel de seguridad: `noAuthNoPriv`, `authNoPriv` o `authPriv`. |
| `-u <usuario>` | SNMPv3 | Usuario de SNMPv3. |
| `-a <protocolo>` | SNMPv3 | Protocolo de autenticación. |
| `-A <contraseña>` | SNMPv3 | Contraseña de autenticación. |
| `-x <protocolo>` | SNMPv3 | Protocolo de privacidad. |
| `-X <contraseña>` | SNMPv3 | Contraseña de privacidad. |

### Listar las etiquetas disponibles

Antes de crear un módulo, lista las etiquetas IP SLA del dispositivo:

```bash
pandora_ipsla.sh -c <COMUNIDAD> -t <DESTINO> -v 2c -s
```

El comando muestra las etiquetas encontradas en `1.3.6.1.4.1.9.9.42.1.2.1.1.3`. Usa una de ellas como valor de `-g`. La etiqueta es el índice que el plugin usa para construir el OID de la métrica.

### Crear el módulo

Crea un módulo `generic_data` que use el plugin con el destino, la comunidad, la versión, la etiqueta y la métrica. Usa un módulo por métrica y etiqueta. `RttOperAddress` devuelve texto, así que usa `generic_data_string` para esa métrica.

## Verificar

Lee una métrica a mano:

```bash
pandora_ipsla.sh -c public -t 192.0.2.10 -v 2c -g 1 -m MOS
```

La salida es el valor de la métrica, por ejemplo:

```text
4
```

Para una métrica que no existe en el dispositivo, el comando muestra un valor vacío. Revisa la etiqueta y la configuración de la operación IP SLA en el dispositivo.

## Entender los resultados

El plugin lee un OID y muestra el último campo de la respuesta SNMP. No agrega, compara ni aplica umbrales: eso lo hace el módulo de Pandora FMS.

- **Métricas numéricas** como MOS, ICPIF, jitter, pérdida de paquetes y RTT son `generic_data`.
- **`RttOperAddress`** es texto y necesita `generic_data_string`.
- **`RttOperSense`** es un código numérico. El script documenta los valores al final del fichero; por ejemplo, `1` significa `ok`, `4` significa `timeout` y `8` significa `sequenceError`.
- **Operación inexistente** — si la etiqueta no existe, el OID no tiene valor y el comando no imprime nada. El módulo no recibe datos.

### Métricas

| Métrica | Qué lee |
| --- | --- |
| `ICPIF` | Calculated Planning Impairment Factor de la etiqueta. |
| `MOS` | Mean Opinion Score. |
| `Packet_Out_of_Sequence` | Paquetes que llegan fuera de secuencia. |
| `Packet_Late_Arrival` | Paquetes que llegan tarde. |
| `Average_Jitter` | Jitter medio observado en los últimos paquetes RTP. |
| `PacketLossSD` | Pérdida de paquetes de origen a destino. |
| `PacketLossDS` | Pérdida de paquetes de destino a origen. |
| `PacketLost` | Paquetes perdidos cuando no se puede determinar la dirección. |
| `NegativesSD` | Valores de jitter negativos de origen a destino. |
| `NegativesDS` | Valores de jitter negativos de destino a origen. |
| `PositivesSD` | Valores de jitter positivos de origen a destino. |
| `PositivesDS` | Valores de jitter positivos de destino a origen. |
| `RTTMax` | Tiempo de ida y vuelta máximo. |
| `RTTMin` | Tiempo de ida y vuelta mínimo. |
| `OperNumOfRTT` | Número de idas y vueltas correctas. |
| `OperPacketLossSD` | Pérdida de paquetes de origen a destino en pruebas de jitter. |
| `OperPacketLossDS` | Pérdida de paquetes de destino a origen en pruebas de jitter. |
| `RttOperSense` | Código de sentido de la última operación RTT. |
| `RttOperCompletionTime` | Tiempo de finalización de la última operación RTT correcta. |
| `RttOperTime` | Hora de la última operación RTT. |
| `RttOperAddress` | Dirección de la última operación RTT. |
| `HTTPOperRTT` | Tiempo de ida y vuelta de la operación HTTP. |
| `HTTPOperDNSRTT` | Tiempo de ida y vuelta de DNS de la operación HTTP. |
| `HTTPOperTCPConnectRTT` | Tiempo de conexión TCP de la operación HTTP. |
| `IcmpJitterAvgJitter` | Jitter medio ICMP. |
| `HTTPOperTransactionRTT` | Tiempo de ida y vuelta de la transacción HTTP. |

## Uso y resolución de problemas

- **`snmpwalk is not in the path`** — instala las herramientas de Net-SNMP en el servidor de Pandora FMS.
- **No se listan etiquetas** — el dispositivo no tiene operaciones IP SLA, la comunidad es incorrecta o la MIB de IP SLA no está habilitada.
- **Valor vacío para una etiqueta válida** — la operación no está en ejecución o todavía no ha generado estadísticas. Comprueba `show ip sla statistics` en el dispositivo.
- **Errores de autenticación SNMPv3** — revisa el usuario, el nivel de seguridad, los protocolos de autenticación y privacidad y sus contraseñas. El script necesita `-l`, `-u`, `-a`, `-A`, `-x` y `-X` para `authPriv`.
- **El módulo siempre está vacío** — confirma que el módulo usa la misma etiqueta y métrica que funcionan en la línea de comandos y que el dispositivo es accesible desde el servidor de Pandora FMS.

## Referencia

### Opciones de línea de comandos

| Opción | Descripción |
| --- | --- |
| `-c <community>` | Comunidad SNMP de lectura. |
| `-t <target>` | Dirección o nombre del dispositivo. |
| `-v <version>` | Versión SNMP (`1`, `2c`, `3`). |
| `-g <tag>` | Etiqueta o índice IP SLA. |
| `-m <metric>` | Nombre de la métrica. |
| `-s` | Lista las etiquetas disponibles. |
| `-l`, `-u`, `-a`, `-A`, `-x`, `-X` | Nivel de seguridad, usuario, autenticación y privacidad de SNMPv3. |
| `-h` | Muestra la ayuda. |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.ipsla` |
| Nombre en el Marketplace | Monitorización Cisco IP SLA |
| Paquete | `pandora_ipsla.zip` |
| Tipo | Plugin de servidor, SNMP |
| Ejecutable | `pandora_ipsla.sh` |
| Licencia | Descarga gratuita |
