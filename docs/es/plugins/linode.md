# Plugin de monitorización de Linode

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de Linode lee el saldo de la cuenta y las instancias de Linode de una cuenta a través de la API v4 de Linode, y crea un agente de Pandora FMS para la cuenta y otro por instancia. Cada ejecución escribe el agente de la cuenta con los módulos de saldo y un agente por instancia con el estado, la ubicación, el tipo, la CPU y las estadísticas de red.

El plugin es un **generador de agentes autónomo**. Escribe los ficheros `.data` directamente en `--data_dir`; no usa Tentacle y no imprime XML de módulos para que lo recoja un agente.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| API v4 de Linode accesible desde el host del plugin | `Necesario` | El plugin solicita `api.linode.com/v4/account` y `/v4/linode/instances` |
| Token de acceso personal de Linode con permiso de lectura | `Necesario` | El token se envía en la cabecera `Authorization` |
| Python 3 y la librería `requests` | `Necesario` si se ejecuta desde el código fuente | El script importa `requests` |
| Permiso de escritura en la carpeta de datos de Pandora FMS | `Necesario` | El plugin escribe allí los documentos de agente |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Una cuenta de Linode** con al menos una instancia.
2. **Un token de API de Linode** con acceso de lectura a la cuenta y a las instancias.
3. **Acceso de red** desde el host del plugin a `api.linode.com` por HTTPS.
4. **Una carpeta de datos con permiso de escritura**, normalmente `/var/spool/pandora/data_in`.

### Instalar el plugin

Copia `pandora_linode` (o `pandora_linode.py` si se ejecuta desde el código fuente) al host que lo ejecutará. El binario empaquetado incluye Python y `requests`.

## Configurar

Ejecuta el plugin con el token de la API:

```bash
./pandora_linode -t <TOKEN_API>
```

| Opción | Obligatoria | Valor por defecto | Descripción |
| --- | --- | --- | --- |
| `-t`, `--token` | Sí | — | Token de la API de Linode. |
| `-g`, `--group` | No | `Linode` | Grupo del agente. |
| `--data_dir` | No | `/var/spool/pandora/data_in/` | Carpeta para los documentos de agente. |

Ejemplo:

```bash
./pandora_linode -t '<TOKEN_API>' -g Linode --data_dir /var/spool/pandora/data_in/
```

El plugin crea:

- `Linode_Account_<euuid>` con el saldo de la cuenta.
- `Linode_<region>_<id>` por cada instancia, con la dirección, el estado, la ubicación, el tipo, la CPU y las estadísticas de red.

El token es una credencial. Evita dejarlo en el historial del shell cuando sea posible y restringe el acceso al host.

## Verificar

Ejecuta el plugin y revisa la carpeta de datos:

```bash
./pandora_linode -t '<TOKEN_API>' --data_dir /tmp/linode_test
ls -l /tmp/linode_test
```

Una ejecución correcta escribe un fichero `.data` para la cuenta y uno por instancia, y después imprime `1`. Si falla la petición de la cuenta, el plugin imprime `0` y un mensaje de error.

Comprueba la API directamente con el mismo token:

```bash
curl -s -H "Authorization: Bearer <TOKEN_API>" https://api.linode.com/v4/account
```

## Entender los resultados

### Agente de la cuenta

`Linode_Account_<euuid>` contiene:

| Módulo | Significado |
| --- | --- |
| `Account Balance` | Saldo de la cuenta en dólares estadounidenses. |
| `Account Balance Uninvoiced:` | Factura estimada en dólares estadounidenses. Los dos puntos forman parte del nombre del módulo. |

### Agentes de instancia

`Linode_<region>_<id>` contiene:

| Módulo | Tipo | Significado |
| --- | --- | --- |
| `Linode_Status:` | `generic_data_string` | Estado de la instancia devuelto por la API. |
| `Running_Status:` | `generic_proc` | `1` cuando la instancia está `running`, `0` en caso contrario. |
| `Last Update` | `generic_data_string` | Marca de tiempo de la última actualización. |
| `Region` | `generic_data_string` | Región de la instancia. |
| `Linode Type` | `generic_data_string` | Tipo de instancia. |
| `CPU_Load` | `generic_data` | Porcentaje de CPU usado. |
| `Trafic netv4 out` | `generic_data` | Salida IPv4 en bits/s. |
| `Trafic netv4 in` | `generic_data` | Entrada IPv4 en bits/s. |
| `Trafic netv4 private_in` | `generic_data` | Entrada IPv4 privada en bits/s. |
| `Trafic netv4 private_out` | `generic_data` | Salida IPv4 privada en bits/s. |
| `Input/Output statistics IO.` | `generic_data` | Bloques escritos por segundo. |

Los nombres de módulo conservan la ortografía del script, incluidos `Trafic` y los dos puntos finales.

## Uso y resolución de problemas

- **`Error token, please check token`** — el token no es válido o no tiene permiso para leer la cuenta.
- **`Error requesting ... please check conectivity`** — la API no es accesible o devolvió una respuesta inesperada.
- **Solo se crea el agente de la cuenta** — la cuenta no tiene instancias o el token no puede listarlas.
- **No hay ficheros en la carpeta de datos** — la carpeta no existe o no tiene permiso de escritura.
- **Faltan módulos** — la instancia todavía no tiene estadísticas o la respuesta de la API no contiene los campos esperados. Revisa la instancia en el panel de Linode.
- **El plugin imprime `1` pero no aparecen agentes** — comprueba que el servidor de Pandora FMS lee la carpeta de datos configurada.

## Referencia

### Opciones de línea de comandos

| Opción | Descripción |
| --- | --- |
| `-t`, `--token` | Token de la API de Linode. |
| `-g`, `--group` | Grupo del agente. |
| `--data_dir` | Carpeta de datos. |

### Endpoints de la API

| Endpoint | Datos |
| --- | --- |
| `/v4/account` | Identidad y saldo de la cuenta |
| `/v4/linode/instances` | Lista de instancias |
| `/v4/linode/instances/<id>/stats` | Estadísticas de CPU, red y IO |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.linode` |
| Nombre en el Marketplace | Monitorización de Linode |
| Paquete | `pandora_linode.zip` |
| Tipo | Plugin autónomo, generador de agentes |
| Ejecutable | `pandora_linode` |
| Licencia | Descarga gratuita |
