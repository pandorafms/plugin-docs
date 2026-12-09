# Plugin de monitorización de Cloud Foundry

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de Cloud Foundry lee una organización, sus espacios y sus aplicaciones a través de la CLI de Cloud Foundry y crea un agente de Pandora FMS para la organización, uno por espacio y uno por aplicación. Los agentes de organización y espacio llevan los valores agregados; los agentes de aplicación llevan la memoria, la CPU, el disco y el estado de cada aplicación.

El plugin es un **generador de agentes del lado del servidor**. Se ejecuta en un host con la CLI `cf` instalada y entrega los agentes por Tentacle o en una carpeta de datos local. No se instala nada en la plataforma Cloud Foundry.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Cloud Foundry con la CLI `cf` disponible en el host del plugin | `Necesario` | El plugin ejecuta `cf login`, `cf curl` y `cf logout` |
| Usuario con acceso a la organización y al espacio | `Necesario` | La CLI debe listar la organización, los espacios y las aplicaciones |
| API v2 de Cloud Foundry | `Objetivo documentado` | El plugin llama a `/v2/organizations` y `/v2/spaces` |
| CLI v7/v8 de Cloud Foundry y API v3 | `No validado` | No existe un registro de validación por versión |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **La CLI de Cloud Foundry** en el host del plugin.
2. **Un usuario de Cloud Foundry** con acceso a la organización y al espacio de destino.
3. **El endpoint de la API, la organización y el espacio**.
4. **Perl con `JSON`, `LWP::UserAgent` y `PandoraFMS::PluginTools`**.
5. **Un destino para los agentes**: Tentacle o una carpeta de datos local.

### Instalar el plugin

Copia `Cloud_Foundry_v1.0.pl` y `cloud_foundry.conf` al host del plugin. Instala las dependencias Perl y comprueba que `cf` está en `PATH`.

## Configurar

El plugin recibe el fichero de configuración como único argumento:

```bash
./Cloud_Foundry_v1.0.pl cloud_foundry.conf
```

| Clave | Descripción |
| --- | --- |
| `api_url` | Endpoint de la API de Cloud Foundry. |
| `username` | Usuario de Cloud Foundry. |
| `password` | Contraseña de Cloud Foundry. |
| `organization` | Organización que se monitoriza. |
| `space` | Espacio que se monitoriza. |
| `mode` | `tentacle` o entrega local. |
| `tentacle_ip`, `tentacle_port` | Destino de Tentacle. |
| `tentacle_client` | Cliente de Tentacle. |
| `local_folder` | Carpeta de entrega local. |
| `temp` | Carpeta temporal. |

Ejemplo:

```ini
api_url https://api.example.com
username <USUARIO>
password <CONTRASEÑA>
organization Company
space development
mode tentacle
tentacle_ip 127.0.0.1
tentacle_port 41121
tentacle_client tentacle_client
local_folder /var/spool/pandora/data_in
temp /tmp/
```

## Verificar

Ejecuta el plugin a mano y revisa los agentes generados:

```bash
./Cloud_Foundry_v1.0.pl cloud_foundry.conf
```

Un inicio de sesión y una lectura correctos crean los agentes de organización, espacio y aplicación. Si falla el inicio de sesión, revisa la URL de la API, las credenciales, la organización y el espacio.

## Entender los resultados

- **Agente de organización:** `CF_ORG_<organizacion>`, con estado y memoria usada.
- **Agentes de espacio:** `CF_SPACE_<espacio>`, con número de aplicaciones, número de servicios y porcentaje de memoria usada.
- **Agentes de aplicación:** `CF_APP_<aplicacion>_<espacio>_<organizacion>`, con uso de memoria, uso de CPU, uso de disco y estado.
- **Jerarquía:** el agente de espacio es hijo del agente de organización, y el de aplicación es hijo del de espacio.
- **Sin umbrales:** configúralos en Pandora FMS.

El conjunto exacto de módulos depende de la respuesta de la API v2 de Cloud Foundry y de las aplicaciones desplegadas.

## Uso y resolución de problemas

- **Falla el inicio de sesión** — la URL de la API, el usuario, la contraseña, la organización o el espacio son incorrectos, o la API no es accesible.
- **No aparecen aplicaciones** — el espacio está vacío o el usuario no puede listar sus aplicaciones.
- **Solo aparece el agente de organización** — falló la consulta del espacio o el nombre del espacio es incorrecto.
- **No se encuentra el comando `cf`** — instala la CLI de Cloud Foundry en el host del plugin.
- **Falla la entrega por Tentacle** — revisa `tentacle_ip`, `tentacle_port` y `tentacle_client`.
- **La API v3 es obligatoria** — el plugin usa endpoints v2; revisa y actualiza las llamadas.

## Referencia

### Claves de configuración

| Clave | Descripción |
| --- | --- |
| `api_url` | Endpoint de la API. |
| `username` | Usuario. |
| `password` | Contraseña. |
| `organization` | Organización. |
| `space` | Espacio. |
| `mode` | Modo de entrega. |
| `tentacle_ip`, `tentacle_port` | Destino de Tentacle. |
| `tentacle_client` | Cliente de Tentacle. |
| `local_folder` | Carpeta de entrega local. |
| `temp` | Carpeta temporal. |

### Comandos ejecutados

| Comando | Propósito |
| --- | --- |
| `cf login` | Autenticarse contra la API, la organización y el espacio |
| `cf curl /v2/organizations` | Listar organizaciones |
| `cf curl /v2/spaces/<guid>/apps` | Listar las aplicaciones de un espacio |
| `cf logout` | Cerrar la sesión |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.cloudfoundry` |
| Nombre en el Marketplace | Monitorización de Cloud Foundry |
| Paquete | `Cloud_foundry_v1.0.zip` |
| Tipo | Plugin del lado del servidor, generador de agentes |
| Ejecutable | `Cloud_Foundry_v1.0.64` |
| Licencia | Descarga gratuita |
