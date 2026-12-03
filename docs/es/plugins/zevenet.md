# Plugin de monitorización de Zevenet

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de Zevenet lee el estado de un balanceador Zevenet a través de su ZAPI y escribe un documento de agente de Pandora FMS con las métricas de sistema, red y granjas. Cada ejecución consulta los endpoints de la ZAPI para la versión, las conexiones, las interfaces, la CPU, la memoria, el tráfico de las interfaces y las granjas, construye el XML del agente y lo copia en la carpeta de datos de Pandora FMS.

El plugin es un **generador de agentes autónomo**: no imprime XML de módulos para que lo recoja un agente y no usa Tentacle. Escribe el fichero `.data` directamente en el directorio configurado con `--datain`, normalmente `/var/spool/pandora/data_in`.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Zevenet con la ZAPI habilitada | `Necesario` | Cada lectura es una llamada a `/zapi/<version>/zapi.cgi/` |
| Clave de la ZAPI | `Necesario` | El plugin envía la clave en la cabecera `ZAPI_KEY` |
| Acceso HTTPS al puerto `444` del appliance Zevenet | `Necesario` | La URL base es `https://<ip>:444/zapi/` |
| Python 3 y la librería `requests` | `Necesario` si se ejecuta desde el código fuente | El script importa `requests` |
| Permiso de escritura en la carpeta de datos de Pandora FMS | `Necesario` | El plugin copia allí el fichero `.data` generado |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un appliance Zevenet con la ZAPI habilitada** y una clave de API generada en su interfaz web.
2. **Acceso de red** desde el host que ejecuta el plugin al appliance por TCP `444`.
3. **Una carpeta de datos local de Pandora FMS** con permiso de escritura para el usuario que ejecuta el plugin, normalmente `/var/spool/pandora/data_in`.
4. **Python 3 y `requests`** si el plugin se ejecuta desde el código fuente; el binario empaquetado las incluye.

### Instalar el plugin

Copia `zevenet.py` y `plugin_definition.ini` al host que ejecutará el plugin, o instala el paquete `.pspz2` desde la consola de Pandora FMS si usas la versión empaquetada. El plugin es un script autónomo: no necesita registrarse como plugin de servidor, aunque puedes ejecutarlo desde `cron` o desde una tarea programada de Pandora FMS.

## Configurar

Ejecuta el plugin con la dirección del appliance, el nombre del agente y la clave de la ZAPI:

```bash
./zevenet.py -i <IP_ZEVENET> -n <NOMBRE_AGENTE> -k <CLAVE_ZAPI>
```

| Opción | Obligatoria | Valor por defecto | Descripción |
| --- | --- | --- | --- |
| `-i`, `--ip` | Sí | — | Dirección del appliance Zevenet. |
| `-n`, `--agentname` | Sí | — | Nombre del agente que se crea en Pandora FMS. |
| `-k`, `--key` | Sí | — | Clave de la ZAPI. |
| `-a`, `--api` | No | `v4.0` | Versión de la ZAPI en la URL. |
| `-c`, `--cluster` | No | `0` | `1` lee también el rol, el estado y el mensaje del clúster. |
| `-g`, `--group` | No | `Servers` | Grupo del agente en Pandora FMS. |
| `-d`, `--datain` | No | `/var/spool/pandora/data_in` | Carpeta donde se escribe el documento del agente. |
| `-v`, `--verbose` | No | `0` | `1` muestra el nombre del agente, el grupo, la dirección y el fichero de destino. |

Ejemplo:

```bash
./zevenet.py -i 192.0.2.30 -n Zevenet_Prod -k '<CLAVE_ZAPI>' -c 1 -g 'Network' -d /var/spool/pandora/data_in
```

El documento del agente se llama `<NOMBRE_AGENTE>.<marca_de_tiempo>.data` y se escribe directamente en `--datain`. El plugin no guarda fichero de configuración; todos los parámetros se pasan por línea de comandos.

## Verificar

Ejecuta el plugin con `-v 1` y un nombre de agente de prueba:

```bash
./zevenet.py -i 192.0.2.30 -n Zevenet_Test -k '<CLAVE_ZAPI>' -v 1
```

Una ejecución correcta muestra el nombre del agente, el grupo, la dirección del appliance y el fichero de destino, y después imprime `1`. El fichero `.data` aparece en la carpeta de datos y el agente aparece en Pandora FMS cuando el servidor lo procesa.

Si la ZAPI devuelve un error HTTP, el script muestra `API Error Code: <código>` y termina con un estado distinto de cero.

## Entender los resultados

El plugin crea un agente con estos grupos de módulos:

| Grupo | Módulos |
| --- | --- |
| Versión | `ZEVENET_Zevenet_Version`, `ZEVENET_Appliance_Version`, `ZEVENET_Kernel_Version`, `ZEVENET_HOSTNAME` |
| Clúster (`-c 1`) | `ZEVENET_Cluster_Role`, `ZEVENET_Cluster_Status`, `ZEVENET_Cluster_Message` |
| Conexiones | `ZEVENET_Connections` |
| Interfaces | `ZEVENET_<interfaz>_IP`, `ZEVENET_<interfaz>_status` |
| CPU | `ZEVENET_CPU_Cores`, `ZEVENET_CPU_idle`, `ZEVENET_CPU_usage`, `ZEVENET_CPU_iowait`, `ZEVENET_CPU_sys`, `ZEVENET_CPU_user` |
| Memoria | `ZEVENET_MEMORY_MemTotal`, `ZEVENET_MEMORY_MemUsed`, `ZEVENET_MEMORY_MemFree`, `ZEVENET_MEMORY_SwapTotal`, `ZEVENET_MEMORY_SwapUsed`, `ZEVENET_MEMORY_SwapFree` |
| Tráfico de interfaces | `ZEVENET_<interfaz>_OUT_TRAFFIC`, `ZEVENET_<interfaz>_IN_TRAFFIC` |
| Granjas | `ZEVENET_<granja>_PROFILE`, `ZEVENET_<granja>_STATUS`, `ZEVENET_<granja>_VIP`, `ZEVENET_<granja>_VPORT`, `ZEVENET_<granja>_ESTABLISHED`, `ZEVENET_<granja>_PENDING` |

El plugin añade umbrales fijos a algunos módulos:

- `ZEVENET_CPU_usage`: aviso `70`, crítico `90`.
- `ZEVENET_<granja>_PENDING`: aviso `15`, crítico `21`.
- `ZEVENET_<granja>_STATUS`: crítico cuando el valor es `critical`.

Los nombres de módulo incluyen los nombres de interfaz y de granja que devuelve la ZAPI. Si se renombra una interfaz o una granja, el módulo antiguo deja de actualizarse y aparece uno nuevo.

## Uso y resolución de problemas

- **`API Error Code: 401` o `403`** — la clave de la ZAPI es incorrecta o no tiene permiso para el endpoint.
- **`API Error Code: 404`** — la versión de la ZAPI o la ruta del endpoint no existe. Revisa `--api` y la versión de Zevenet.
- **Error de conexión o timeout** — el appliance no es accesible por TCP `444`, o su certificado no se acepta. El script desactiva la verificación de certificados.
- **No se genera el fichero `.data`** — la carpeta `--datain` no existe o el usuario que ejecuta el plugin no tiene permiso de escritura.
- **El agente aparece pero no tiene módulos** — la ZAPI devolvió una lista de granjas vacía o cambiaron los nombres de las interfaces. Ejecuta con `-v 1` e inspecciona el fichero `.data`.
- **El plugin imprime `0`** — se produjo una excepción al construir o mover el fichero. Revisa la carpeta de destino y la respuesta de la ZAPI.

## Referencia

### Opciones de línea de comandos

| Opción | Descripción |
| --- | --- |
| `-i`, `--ip` | Dirección del appliance Zevenet. |
| `-n`, `--agentname` | Nombre del agente. |
| `-k`, `--key` | Clave de la ZAPI. |
| `-a`, `--api` | Versión de la ZAPI, por defecto `v4.0`. |
| `-c`, `--cluster` | Leer información del clúster (`1`). |
| `-g`, `--group` | Grupo del agente, por defecto `Servers`. |
| `-d`, `--datain` | Carpeta de datos, por defecto `/var/spool/pandora/data_in`. |
| `-v`, `--verbose` | Salida detallada (`1`). |

### Endpoints de la ZAPI

| Endpoint | Datos |
| --- | --- |
| `/zapi.cgi/system/version` | Versiones de Zevenet, appliance y kernel, nombre del host |
| `/zapi.cgi/system/cluster/nodes/localhost` | Rol, estado y mensaje del clúster |
| `/zapi.cgi/stats/system/connections` | Conexiones actuales |
| `/zapi.cgi/interfaces` | Nombres, direcciones IP y estado de las interfaces |
| `/zapi.cgi/stats/system/cpu` | Núcleos, idle, uso, iowait, sys y user de CPU |
| `/zapi.cgi/stats/system/memory` | Totales, usados y libres de memoria y swap |
| `/zapi.cgi/stats/system/network` | Tráfico de entrada y salida por interfaz |
| `/zapi.cgi/stats/farms` | Perfil, estado, VIP, puerto, conexiones establecidas y pendientes de las granjas |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.zevenet` |
| Nombre en el Marketplace | Monitorización de Zevenet |
| Paquete | `zevenet_plugin.pspz2` |
| Tipo | Plugin autónomo, generador de agentes |
| Ejecutable | `zevenet.py` |
| Licencia | Descarga gratuita |
