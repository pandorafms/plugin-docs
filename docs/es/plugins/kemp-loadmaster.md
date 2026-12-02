# Plugin de monitorización de Kemp LoadMaster

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de Kemp LoadMaster lee las estadísticas de un appliance Kemp LoadMaster a través de su API de estadísticas y las convierte en módulos de Pandora FMS: CPU, memoria, conexiones, contadores de peticiones, recuento por países, totales de servicios virtuales, transacciones por segundo y la marca de tiempo del appliance.

El plugin es un **generador de agentes autónomo**. Puede imprimir el XML de los módulos para que lo recoja un agente de Pandora FMS, entregar un documento de agente completo por Tentacle o escribir el documento de agente en una carpeta de datos local.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Kemp LoadMaster con la API de estadísticas accesible en `/access/stats` | `Necesario` | El plugin solicita `https://<host>/access/stats` |
| Usuario de LoadMaster con permiso para leer las estadísticas | `Necesario` | Las credenciales se envían con autenticación básica HTTP |
| Acceso HTTPS a la interfaz de gestión del LoadMaster | `Necesario` | La petición usa HTTPS |
| Python 3 con `requests`, `pandas` y `xmltodict` | `Necesario` si se ejecuta desde el código fuente | El script importa esas librerías |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un appliance Kemp LoadMaster** con la API habilitada y accesible desde el host del plugin.
2. **Una cuenta de usuario** que pueda leer el endpoint de estadísticas.
3. **Acceso de red** a la dirección y el puerto de gestión del LoadMaster.
4. **Un destino para el resultado**: salida estándar (plugin de agente), una carpeta de datos local o un servidor Tentacle.

### Instalar el plugin

Copia `pandora_kemploadmaster.py` (o el binario empaquetado `pandora_kemploadmaster`) al host que lo ejecutará. El binario empaquetado incluye Python y las librerías necesarias; la versión de código fuente necesita `requests`, `pandas` y `xmltodict`.

## Configurar

Ejecuta el plugin con la dirección del LoadMaster, un usuario y una contraseña:

```bash
./pandora_kemploadmaster.py -u <HOST_LOADMASTER> -us <USUARIO> -p <CONTRASEÑA>
```

| Opción | Obligatoria | Valor por defecto | Descripción |
| --- | --- | --- | --- |
| `-u`, `--url` | Sí | — | Nombre o dirección del LoadMaster, sin el esquema `https://`. |
| `-us`, `--user` | Sí | — | Usuario del LoadMaster. |
| `-p`, `--password` | Sí | — | Contraseña del LoadMaster. |
| `--agent_name` | No | `Kemp_loadmaster` | Nombre del agente que se crea en Pandora FMS. |
| `-g`, `--group` | No | `Kemploadmaster` | Grupo del agente. |
| `--data_dir` | No | `/var/spool/pandora/data_in/` | Carpeta para el documento del agente. |
| `--as_agent_plugin` | No | `0` | `1` imprime el XML de los módulos en lugar de escribir o enviar un agente. |
| `--tentacle_address` | No | — | Dirección del servidor Tentacle. Cuando se indica, el agente completo se envía con Tentacle. |
| `--tentacle_port` | No | `41121` | Puerto de Tentacle. |

La URL que usa el plugin es `https://<usuario>:<contraseña>@<url>/access/stats`. Las credenciales van incrustadas en la URL y son visibles en la lista de procesos mientras se ejecuta el plugin. Usa una cuenta dedicada de solo lectura y restringe el acceso al host.

### Modos de entrega

- **Documento de agente en carpeta local (por defecto):** el plugin escribe `<agent_name>.<marca_de_tiempo>.data` en `--data_dir`.
- **Tentacle:** cuando se indica `--tentacle_address`, el plugin escribe el documento del agente y lo envía con `tentacle_client`.
- **Plugin de agente:** con `--as_agent_plugin 1`, el plugin imprime un bloque `<module>` por métrica en la salida estándar y no escribe documento de agente.

## Verificar

Imprime el XML de los módulos sin escribir fichero:

```bash
./pandora_kemploadmaster.py -u <HOST_LOADMASTER> -us <USUARIO> -p '<CONTRASEÑA>' --agent_name Kemp_Test --as_agent_plugin 1
```

Una ejecución correcta imprime los bloques de módulos, empezando por las métricas de CPU. Si la petición falla, el plugin imprime `0` y un mensaje de error de conectividad.

Ejecútalo sin `--as_agent_plugin` para generar el documento del agente y comprueba que el fichero aparece en `--data_dir`.

## Entender los resultados

El plugin publica estos grupos de módulos:

| Grupo | Módulos |
| --- | --- |
| CPU | `CPU_USER`, `CPU_SYSTEM`, `CPU_IDLE`, `CPU_IOWaiting` |
| Memoria | `Mbtotal`, `memused`, `Mbused`, `percentmemused`, `memfree`, `Mbfree`, `percentmemfree` |
| Conexiones | `CurrentConnections`, `CurrentConnectionsBloqued`, `SuccesfulConnectionAttempts`, `SuccessfulRequestAttempts`, `SuccessfulMatchedRuleAttemps`, `ConnectionAttemptsBloqued`, `RequestAttemptsBlocked`, `MatchedRulesBlocked` |
| Países | `DifferentCountries`, `Total`, `LastHour`, `LastDay` |
| Totales de servicios virtuales | `ConnsPerSec`, `TotalConns`, `BitsPerSec`, `TotalBits`, `BytesPerSec`, `TotalBytes`, `PktsPerSec`, `TotalPackets` |
| Transacciones | `tps_total`, `tps_ssl` |
| Marca de tiempo | `Timestamp_sec`, `Timestamp_Usec`, `Timestamp_Period` |

Todos los módulos son `generic_data`. El plugin no añade unidades ni umbrales; configúralos en Pandora FMS. Los nombres de módulo conservan la ortografía del script, incluidos `Bloqued` y `Succesful`.

## Uso y resolución de problemas

- **`Error requesting ... please check conectivity`** — el LoadMaster no es accesible, las credenciales son incorrectas o la API de estadísticas está deshabilitada.
- **HTTP 401 o 403** — el usuario no puede leer `/access/stats`. Usa una cuenta con permiso de estadísticas.
- **`No module named pandas` o `No module named xmltodict`** — instala las dependencias o usa el binario empaquetado.
- **No se crea el agente** — revisa el permiso de escritura en `--data_dir` y la dirección y el puerto de Tentacle cuando se usa Tentacle.
- **Los nombres de módulo no coinciden con la interfaz del appliance** — el plugin usa los nombres de los elementos XML de la API de estadísticas, no las etiquetas de la interfaz. Usa la lista de módulos anterior como referencia.

## Referencia

### Opciones de línea de comandos

| Opción | Descripción |
| --- | --- |
| `-u`, `--url` | Host o dirección del LoadMaster. |
| `-us`, `--user` | Usuario del LoadMaster. |
| `-p`, `--password` | Contraseña del LoadMaster. |
| `--agent_name` | Nombre del agente. |
| `-g`, `--group` | Grupo del agente. |
| `--data_dir` | Carpeta de datos. |
| `--as_agent_plugin` | Imprimir XML de módulos (`1`). |
| `--tentacle_address` | Dirección de Tentacle. |
| `--tentacle_port` | Puerto de Tentacle. |

### Endpoint de la API

| Elemento | Valor |
| --- | --- |
| URL | `https://<usuario>:<contraseña>@<host>/access/stats` |
| Método | `GET` |
| Accept | `application/xml` |
| Respuesta | Documento XML de estadísticas |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.kemp` |
| Nombre en el Marketplace | Monitorización Kemp LoadMaster |
| Paquete | `pandora_kemploadmaster.zip` |
| Tipo | Plugin autónomo, generador de agentes |
| Ejecutable | `pandora_kemploadmaster` |
| Licencia | Descarga gratuita |
