# Plugin de monitorización de GenieACS

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de GenieACS lee los objetos de configuración de un servidor GenieACS a través de su API y los publica como módulos de Pandora FMS. Cada ejecución consulta las colecciones de ficheros, parámetros virtuales, provisiones y presets, y crea un módulo por objeto y atributo.

El plugin es un **generador de agentes autónomo**. Puede imprimir el XML de los módulos para un agente de Pandora FMS o escribir un documento de agente en una carpeta de datos local. No crea el agente en GenieACS ni monitoriza los CPE gestionados por GenieACS.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| GenieACS con su API accesible por HTTP | `Necesario` | El plugin solicita `/files/`, `/virtualParameters/`, `/provisions/` y `/presets/` |
| Acceso de red desde el host del plugin al puerto de la API de GenieACS | `Necesario` | El puerto por defecto de la API de GenieACS es `7557` |
| Python 3 y la librería `requests` | `Necesario` si se ejecuta desde el código fuente | El script importa `requests` |
| Autenticación | `No soportada` | El script no envía credenciales ni token |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un servidor GenieACS** con la API habilitada y accesible desde el host del plugin.
2. **La URL base de la API como `host:puerto`**, sin el esquema `http://`. El script añade el esquema.
3. **Acceso de red** al puerto de la API desde el host que ejecuta el plugin.
4. **Un destino para el resultado**: salida estándar (plugin de agente) o una carpeta de datos local.

### Instalar el plugin

Copia `pandora_genieacs.py` (o el ejecutable empaquetado) al host que lo ejecutará. La versión de código fuente necesita Python 3 y `requests`.

## Configurar

Ejecuta el plugin con la dirección de la API de GenieACS:

```bash
./pandora_genieacs.py -u <HOST_GENIEACS>:<PUERTO>
```

| Opción | Obligatoria | Valor por defecto | Descripción |
| --- | --- | --- | --- |
| `-u`, `--url` | Sí | — | Dirección de la API de GenieACS como `host:puerto`, sin `http://`. |
| `--as_agent_plugin` | No | `0` | `1` imprime el XML de los módulos en lugar de escribir un documento de agente. |
| `-g`, `--group` | No | `genieacs` | Grupo del agente. |
| `--data_dir` | No | `/var/spool/pandora/data_in/` | Carpeta para el documento del agente. |

El nombre del agente es fijo, `Genieacs`, y el alias, `genieacs data`. Dos ejecuciones que escriban en la misma carpeta de datos actualizan el mismo agente.

Ejemplo:

```bash
./pandora_genieacs.py -u 192.0.2.40:7557 -g genieacs --data_dir /var/spool/pandora/data_in/
```

### Modos de entrega

- **Documento de agente en carpeta local (por defecto):** el plugin escribe `Genieacs.<marca_de_tiempo>.data` en `--data_dir` e imprime `1`.
- **Plugin de agente:** con `--as_agent_plugin 1`, el plugin imprime un bloque `<module>` por objeto en la salida estándar y no escribe documento de agente.

## Verificar

Lista los módulos sin escribir fichero:

```bash
./pandora_genieacs.py -u 192.0.2.40:7557 --as_agent_plugin 1
```

Una ejecución correcta imprime los bloques de módulos de cada objeto devuelto por los cuatro endpoints. Si un endpoint no se puede leer, el plugin imprime `0` y un mensaje de error con la URL que intentó.

Para comprobar la API directamente:

```bash
curl -s http://192.0.2.40:7557/files/ | head
curl -s http://192.0.2.40:7557/presets/ | head
```

## Entender los resultados

El plugin crea estos módulos:

| Origen | Nombres de módulo |
| --- | --- |
| Ficheros | `<id_fichero>.File`, `<id_fichero>.File length`, `<id_fichero>.File chunkSize`, `<id_fichero>.File uploadDate` |
| Parámetros virtuales | `<id_parametro>.virtualParameters` |
| Provisiones | `<id_provision>.provisions` |
| Presets | `<id_preset>.presets`, `<id_preset>.presets weight`, `<id_preset>.presets channel`, `<id_preset>.presets precondition` |

Todos los módulos son `generic_data_string`. El valor de los módulos de identificador es el propio identificador, mientras que los atributos numéricos (`length`, `chunkSize`, `weight`, `channel`) llevan el valor devuelto por la API. `uploadDate` y `precondition` se envían como texto.

El plugin no lee los dispositivos, los fallos ni los parámetros de los CPE. Solo inventaría los objetos de configuración indicados. Usa otra integración si necesitas monitorización a nivel de dispositivo.

## Uso y resolución de problemas

- **`Error requesting http://...`** — la API no es accesible, la dirección es incorrecta o el puerto no es el de la API.
- **`0` y ningún módulo** — uno de los cuatro endpoints devolvió un error o un JSON inválido. El mensaje identifica la URL.
- **El agente aparece pero no tiene módulos** — la instancia de GenieACS no tiene ficheros, parámetros virtuales, provisiones ni presets.
- **Se requiere autenticación** — el script no admite autenticación. Pon la API detrás de una restricción de red o adapta el script para enviar las cabeceras necesarias.
- **El nombre del agente siempre es `Genieacs`** — dos servidores GenieACS monitorizados desde la misma carpeta de datos se sobrescriben. Ejecuta una instancia por carpeta de datos o modifica el nombre del agente en una copia del script.

## Referencia

### Opciones de línea de comandos

| Opción | Descripción |
| --- | --- |
| `-u`, `--url` | Dirección de la API de GenieACS como `host:puerto`. |
| `--as_agent_plugin` | Imprimir XML de módulos (`1`). |
| `-g`, `--group` | Grupo del agente. |
| `--data_dir` | Carpeta de datos. |

### Endpoints de la API

| Endpoint | Objetos |
| --- | --- |
| `/files/` | Ficheros |
| `/virtualParameters/` | Parámetros virtuales |
| `/provisions/` | Provisiones |
| `/presets/` | Presets |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.genieacs` |
| Nombre en el Marketplace | Monitorización de GenieACS |
| Paquete | `pandora_genieacs.zip` |
| Tipo | Plugin autónomo, generador de agentes |
| Ejecutable | `pandora_genieacs` |
| Licencia | Descarga gratuita |
