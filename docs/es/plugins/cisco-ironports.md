# Plugin de monitorización de Cisco IronPorts

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de Cisco IronPorts lee las estadísticas XML de un appliance Cisco Email Security (ESA) y publica cada gauge, feature, contador y tasa como un módulo de Pandora FMS. Cada ejecución se autentica contra la URL de estadísticas del appliance, analiza el documento XML y crea un agente con los valores que encuentra.

El plugin es un **generador de agentes autónomo**. Puede imprimir el XML de los módulos para un agente de Pandora FMS, escribir un documento de agente en una carpeta de datos local o entregar el agente por Tentacle.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Cisco ESA con el endpoint de estadísticas XML habilitado | `Necesario` | El plugin solicita la URL de `--url` y espera un documento XML |
| Usuario con permiso para leer las estadísticas | `Necesario` | El plugin usa autenticación básica HTTP |
| Python 3 y la librería `requests` | `Necesario` si se ejecuta desde el código fuente | El script importa `requests` |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un Cisco ESA** con el endpoint de estadísticas accesible desde el host del plugin.
2. **La URL completa de estadísticas** que devuelve el documento XML, por ejemplo la URL del appliance que expone los elementos `gauge`, `feature`, `counter` y `rate`.
3. **Un usuario y una contraseña** con acceso de lectura a las estadísticas.
4. **Un destino para el resultado**: salida estándar (plugin de agente), una carpeta de datos local o un servidor Tentacle.

### Instalar el plugin

Copia `pandora_ironports.py` (o el ejecutable empaquetado) al host que lo ejecutará. La versión de código fuente necesita Python 3 y `requests`.

## Configurar

Ejecuta el plugin con la URL de estadísticas y las credenciales:

```bash
./pandora_ironports.py --url <URL_ESTADISTICAS> -u <USUARIO> -p <CONTRASEÑA>
```

| Opción | Obligatoria | Valor por defecto | Descripción |
| --- | --- | --- | --- |
| `--url` | Sí | — | URL completa del endpoint de estadísticas XML. |
| `-u`, `--user` | Sí | — | Usuario del appliance. |
| `-p`, `--password` | Sí | — | Contraseña del appliance. |
| `--agent_name` | No | `Cisco_ironport` | Nombre del agente. |
| `-g`, `--group` | No | `Cisco` | Grupo del agente. |
| `--data_dir` | No | `/var/spool/pandora/data_in/` | Carpeta para el documento del agente. |
| `--as_agent_plugin` | No | `0` | `1` imprime el XML de los módulos en lugar de escribir o enviar un agente. |
| `--tentacle_address` | No | — | Dirección del servidor Tentacle. |
| `--tentacle_port` | No | `41121` | Puerto de Tentacle. |

Las credenciales se envían con autenticación básica HTTP. La conexión no verifica el certificado TLS, así que acepta el certificado autofirmado del appliance.

### Modos de entrega

- **Documento de agente en carpeta local (por defecto):** el plugin escribe el fichero `.data` del agente en `--data_dir` e imprime `1`.
- **Tentacle:** cuando se indica `--tentacle_address`, el plugin envía el documento del agente con `tentacle_client`.
- **Plugin de agente:** con `--as_agent_plugin 1`, el plugin imprime el XML de los módulos en la salida estándar.

## Verificar

Imprime los módulos sin escribir fichero:

```bash
./pandora_ironports.py --url <URL_ESTADISTICAS> -u <USUARIO> -p '<CONTRASEÑA>' --agent_name IronPort_Test --as_agent_plugin 1
```

Una ejecución correcta imprime los bloques de módulos. Si falla la petición, el plugin imprime `0` y `Error requesting <url>, please check conectivity`.

Comprueba que la URL devuelve XML:

```bash
curl -k -u <USUARIO>:<CONTRASEÑA> <URL_ESTADISTICAS> | head
```

## Entender los resultados

El plugin convierte cada elemento XML en un módulo con el nombre del elemento y el atributo `name`:

| Elemento XML | Nombre del módulo | Valor |
| --- | --- | --- |
| `gauge` | `gauge_<nombre>` | `current` |
| `feature` | `feature_<nombre>` | `time_remaining` |
| `counter` | `counter_<nombre>_reset` | `reset` |
| `counter` | `counter_<nombre>_uptime` | `uptime` |
| `counter` | `counter_<nombre>_lifetime` | `lifetime` |
| `rate` | `rate_<nombre>_last_1_min` | `last_1_min` |
| `rate` | `rate_<nombre>_last_5_min` | `last_5_min` |
| `rate` | `rate_<nombre>_last_15_min` | `last_15_min` |

Todos los módulos son `generic_data`. La lista exacta depende del modelo del appliance, de la versión de AsyncOS y del endpoint de estadísticas consultado. El plugin no añade descripciones, unidades ni umbrales.

## Uso y resolución de problemas

- **`Error requesting ...`** — la URL, el usuario o la contraseña son incorrectos, o el appliance no es accesible.
- **HTTP 401 o 403** — el usuario no puede leer el endpoint de estadísticas. Usa una cuenta con permisos de informes u operador.
- **El XML no se analiza** — la URL devuelve HTML (una página de login) u otro documento. Confirma con `curl` que la respuesta empieza por una declaración o un elemento raíz XML.
- **Aparecen pocos módulos** — el endpoint consultado expone solo un subconjunto de las estadísticas. Usa la URL completa de estadísticas del appliance.
- **No se crea el agente** — revisa el permiso de `--data_dir` y la dirección y el puerto de Tentacle.
- **Errores de TLS** — el script desactiva la verificación del certificado. Si la conexión falla, revisa el esquema de la URL, el puerto y la ruta de red.

## Referencia

### Opciones de línea de comandos

| Opción | Descripción |
| --- | --- |
| `--url` | URL de estadísticas XML. |
| `-u`, `--user` | Usuario del appliance. |
| `-p`, `--password` | Contraseña del appliance. |
| `--agent_name` | Nombre del agente. |
| `-g`, `--group` | Grupo del agente. |
| `--data_dir` | Carpeta de datos. |
| `--as_agent_plugin` | Imprimir XML de módulos (`1`). |
| `--tentacle_address` | Dirección de Tentacle. |
| `--tentacle_port` | Puerto de Tentacle. |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.ironport` |
| Nombre en el Marketplace | Monitorización de Cisco IronPorts |
| Paquete | `pandora_ironports.zip` |
| Tipo | Plugin autónomo, generador de agentes |
| Ejecutable | `pandora_ironports` |
| Licencia | Descarga gratuita |
