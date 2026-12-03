# Plugin de monitorización de IBM i

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de IBM i ejecuta una lista de comprobaciones de Control4i contra una partición IBM i y convierte su salida en módulos de Pandora FMS. Lee un fichero de configuración con un comando de Control4i por línea, ejecuta cada comando a través del cliente `check_Control4i` y publica los resultados analizados como módulos de un agente.

El plugin es un **generador de agentes autónomo**. Puede imprimir el XML de los módulos para un agente de Pandora FMS, escribir un documento de agente en una carpeta de datos local o entregar el agente por Tentacle.

El plugin no se conecta a IBM i por sí mismo: necesita el agente **Control4i** en ejecución en la partición IBM i y el cliente `check_Control4i` en el host que ejecuta el plugin.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Partición IBM i con el agente Control4i instalado y en ejecución | `Necesario` | El plugin llama a `check_Control4i` contra el puerto de Control4i |
| Cliente `check_Control4i` en el host del plugin | `Necesario` | El plugin lo ejecuta para cada comando configurado |
| Acceso de red al puerto de Control4i (por defecto `7357`) | `Necesario` | El cliente de comprobación se conecta al agente Control4i |
| Python 3 | `Necesario` si se ejecuta desde el código fuente | El plugin es Python 3 |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Control4i instalado y en ejecución en la partición IBM i.** Control4i es software de terceros; no se incluye en el paquete del plugin.
2. **El binario `check_Control4i`** incluido en el paquete, en el host que ejecuta el plugin.
3. **Acceso de red** desde el host del plugin al agente Control4i de la partición IBM i.
4. **Un fichero de configuración** con los comandos de Control4i que se van a ejecutar. El paquete incluye un ejemplo con las comprobaciones estándar.

### Instalar el plugin

Copia `pandora_ibmi`, `check_Control4i`, `check_Control4i_config` y `pandora_ibmi.conf` al host que ejecutará el plugin. Da permiso de ejecución a los dos binarios y edita el fichero de configuración con las comprobaciones que necesites.

Si usas el paquete `.pspz2`, instálalo desde la consola de Pandora FMS y mantén el cliente `check_Control4i` junto al plugin o indica su ruta con `--chckpath`.

## Configurar

Ejecuta el plugin con el host de IBM i y el fichero de configuración:

```bash
./pandora_ibmi -H <HOST_IBM_I> -C pandora_ibmi.conf
```

| Opción | Obligatoria | Valor por defecto | Descripción |
| --- | --- | --- | --- |
| `-H`, `--host` | Sí | — | Dirección del host que ejecuta el agente Control4i. |
| `-C`, `--conf` | Sí | — | Ruta del fichero de configuración con los comandos. |
| `-c`, `--chckpath` | No | `./check_Control4i` | Ruta del cliente `check_Control4i`. |
| `-p`, `--port` | No | `7357` | Puerto de Control4i. |
| `-t`, `--timeout` | No | `10` | Tiempo de espera por comando, en segundos. |
| `-v`, `--version` | No | `V01` | Versión de los comandos de Control4i. |
| `-a`, `--agent_alias` | No | `Pandora_IBM-I` | Alias del agente. |
| `-g`, `--group` | No | `IBM` | Grupo del agente. |
| `-m`, `--module_prefix` | No | `IBM-I_` | Prefijo de todos los nombres de módulo. |
| `-A`, `--use_alias_as_name` | No | Desactivado | Usa el alias como nombre del agente en lugar de su hash MD5. |
| `--data_dir` | No | `/var/spool/pandora/data_in/` | Carpeta para el documento del agente. |
| `--tentacle_address` | No | — | Dirección del servidor Tentacle. |
| `--tentacle_port` | No | `41121` | Puerto de Tentacle. |
| `--as_agent_plugin` | No | `0` | `1` imprime el XML de los módulos en lugar de escribir o enviar un agente. |

El nombre del agente es el hash MD5 de `--agent_alias` salvo que se use `-A`. El alias se guarda como alias del agente.

### Fichero de configuración

El fichero de configuración tiene un comando de Control4i por línea. Las líneas vacías y las que empiezan por `#` se ignoran. El ejemplo incluye:

```text
ctchksbs control4i
CTCHKCFGST *ALL *LIN *ACTIVE
CTCHKCPU
CTCHKDSK ASP(*SYSBAS) EVOL_W(5) EVOL_C(8) EVOL_TIME(24)
CTCHKJOB CTAUTO *ANY
CTCHKLOG 12
CTCHKPING '127.0.0.1'
CTCHKPRB
CTCHKSAV
```

El plugin divide cada línea por `:`, así que evita los `:` dentro de un comando. Usa la sintaxis de comandos documentada por Control4i.

### Modos de entrega

- **Documento de agente en carpeta local (por defecto):** el plugin escribe el fichero `.data` del agente en `--data_dir` e imprime `1`.
- **Tentacle:** cuando se indica `--tentacle_address`, el plugin envía el documento del agente con `tentacle_client`.
- **Plugin de agente:** con `--as_agent_plugin 1`, el plugin imprime el XML de los módulos en la salida estándar.

## Verificar

Ejecuta una comprobación a mano para confirmar que Control4i responde:

```bash
./check_Control4i -H <HOST_IBM_I> -c CTCHKCPU -p 7357 -t 10 -v V01
```

Después ejecuta el plugin con el mismo host y el fichero de configuración:

```bash
./pandora_ibmi -H <HOST_IBM_I> -C pandora_ibmi.conf --as_agent_plugin 1
```

Una ejecución correcta imprime un bloque de módulo por cada resultado de comprobación. Si un comando falla, el plugin muestra el error de ese comando y continúa con el siguiente.

## Entender los resultados

El plugin crea un módulo por cada valor devuelto por cada comando:

- **Nombre del módulo:** `<prefijo_modulo><comando>_<etiqueta>` cuando el comando devuelve un valor etiquetado, o `<prefijo_modulo><comando>` cuando devuelve un único valor.
- **Tipo de módulo:** `generic_data_string` por defecto; el plugin no convierte valores ni añade umbrales.
- **Agente:** un agente por partición IBM i, con el nombre basado en el MD5 del alias o en el alias cuando se usa `-A`.

El número de módulos depende de los comandos del fichero de configuración y de la salida de Control4i. Un comando que devuelve varios contadores crea varios módulos.

## Uso y resolución de problemas

- **`Error Opening configuration file`** — la ruta de `-C` es incorrecta o el fichero no se puede leer.
- **`It is mandatory to specify command!`** — una línea del fichero de configuración queda vacía tras el corte o solo contiene el marcador de comentario.
- **`error with the command`** — `check_Control4i` devolvió un error. Ejecuta el comando a mano para ver el mensaje de Control4i.
- **Conexión rechazada o timeout** — el agente Control4i no está en ejecución, el puerto es incorrecto o la ruta de red está bloqueada.
- **No se crea el agente** — revisa el permiso de `--data_dir` y la dirección y el puerto de Tentacle.
- **Faltan módulos** — el comando no devolvió un valor o su formato de salida no es uno de los que reconoce el plugin. Empieza con los comandos de ejemplo y añade uno cada vez.

## Referencia

### Opciones de línea de comandos

| Opción | Descripción |
| --- | --- |
| `-H`, `--host` | Host de IBM i con Control4i. |
| `-C`, `--conf` | Fichero de configuración. |
| `-c`, `--chckpath` | Ruta de `check_Control4i`. |
| `-p`, `--port` | Puerto de Control4i. |
| `-t`, `--timeout` | Tiempo de espera por comando. |
| `-v`, `--version` | Versión de los comandos de Control4i. |
| `-a`, `--agent_alias` | Alias del agente. |
| `-g`, `--group` | Grupo del agente. |
| `-m`, `--module_prefix` | Prefijo de los módulos. |
| `-A`, `--use_alias_as_name` | Usar el alias como nombre del agente. |
| `--data_dir` | Carpeta de datos. |
| `--tentacle_address` | Dirección de Tentacle. |
| `--tentacle_port` | Puerto de Tentacle. |
| `--as_agent_plugin` | Imprimir XML de módulos (`1`). |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.ibmi` |
| Nombre en el Marketplace | Monitorización de IBM i |
| Paquete | `pandora_ibmi.pspz2` |
| Tipo | Plugin autónomo, generador de agentes |
| Ejecutable | `pandora_ibmi` |
| Licencia | Descarga gratuita |
