# Plugin de monitorización de OpenStack

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de OpenStack lee los hipervisores y las instancias en ejecución de un servicio de cómputo OpenStack y crea un agente de Pandora FMS por hipervisor y otro por instancia. Cada ejecución consulta la API de cómputo, construye los documentos de agente con los recursos del hipervisor y los diagnósticos de las instancias, y los copia en una carpeta de datos local.

El plugin es un **generador de agentes autónomo**. No usa Tentacle y no imprime XML de módulos para que lo recoja un agente: escribe los ficheros `.data` directamente en `--data_dir`.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| API de cómputo de OpenStack accesible desde el host del plugin | `Necesario` | El plugin solicita `/os-hypervisors/detail`, `/servers` y `/servers/<id>/diagnostics` |
| Token de OpenStack válido | `Necesario` | El token se envía en la cabecera `X-Auth-Token` |
| Python 3 y la librería `requests` | `Necesario` si se ejecuta desde el código fuente | El script importa `requests` |
| Permiso de escritura en la carpeta de datos de Pandora FMS | `Necesario` | El plugin escribe allí los documentos de agente |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **La URL base de la API de cómputo de OpenStack**, el endpoint que expone `/os-hypervisors/detail`, `/servers` y `/servers/<id>/diagnostics`. El script la llama `--url`; el texto de ayuda la llama URL de Keystone, pero las peticiones se hacen contra la API de cómputo.
2. **Un token de OpenStack válido** con permiso para listar servidores y leer diagnósticos.
3. **Acceso de red** desde el host del plugin a la API de cómputo.
4. **Una carpeta de datos con permiso de escritura**, normalmente `/var/spool/pandora/data_in`.

### Instalar el plugin

Copia `pandora_openstack.py` (o el ejecutable empaquetado) al host que lo ejecutará. La versión de código fuente necesita Python 3 y `requests`.

## Configurar

Ejecuta el plugin con la URL de la API de cómputo y un token:

```bash
./pandora_openstack.py -u <URL_API_COMPUTO> -t <TOKEN>
```

| Opción | Obligatoria | Valor por defecto | Descripción |
| --- | --- | --- | --- |
| `-u`, `--url` | Sí | — | URL base de la API de cómputo de OpenStack, sin barra final. |
| `-t`, `--token` | Sí | — | Token de autenticación de OpenStack. |
| `-g`, `--group` | No | `openstack` | Grupo del agente. |
| `--data_dir` | No | `/var/spool/pandora/data_in/` | Carpeta para los documentos de agente. |

Ejemplo:

```bash
./pandora_openstack.py -u http://controller:8774/v2.1 -t '<TOKEN>' -g OpenStack --data_dir /var/spool/pandora/data_in/
```

El plugin crea:

- Un agente por hipervisor, llamado `Openstack Hypervisor_<id>`.
- Un agente por servidor devuelto por `/servers`, llamado `Openstack instance id: <id>`.

El token se envía como `X-Auth-Token`. Es una credencial: evita dejarlo en el historial del shell cuando sea posible y restringe el acceso al host.

## Verificar

Ejecuta el plugin y revisa la carpeta de datos:

```bash
./pandora_openstack.py -u <URL_API_COMPUTO> -t '<TOKEN>' --data_dir /tmp/openstack_test
ls -l /tmp/openstack_test
```

Una ejecución correcta escribe un fichero `.data` por hipervisor y por instancia. Si la API no se puede leer, el script muestra `Error requesting ... please check conectivity` y termina.

Puedes comprobar la API directamente con el mismo token:

```bash
curl -s -H "X-Auth-Token: <TOKEN>" <URL_API_COMPUTO>/os-hypervisors/detail | head
curl -s -H "X-Auth-Token: <TOKEN>" <URL_API_COMPUTO>/servers | head
```

## Entender los resultados

### Agentes de hipervisor

`Openstack Hypervisor_<id>` contiene:

| Módulo | Significado |
| --- | --- |
| `free_disk_gb` | Disco libre en GB. |
| `free_ram_mb` | RAM libre en MB. |
| `disk_available_least` | Menor disco disponible entre los del hipervisor. |
| `local_gb` | Disco local en GB. |
| `local_gb_used` | Disco local usado en GB. |
| `memory_mb` | Memoria total en MB. |
| `memory_mb_used` | Memoria usada en MB. |
| `vcpus` | CPU virtuales. |
| `vcpus_used` | CPU virtuales usadas. |
| `current_workload` | Carga actual. |
| `host_ip` | IP del hipervisor. |
| `hypervisor_type` | Tipo de hipervisor. |
| `hypervisor_version` | Versión del hipervisor. |
| `running_vms` | Máquinas virtuales en ejecución. |

### Agentes de instancia

`Openstack instance id: <id>` contiene los diagnósticos devueltos por `/servers/<id>/diagnostics`:

| Módulo | Significado |
| --- | --- |
| `memory` | Memoria asignada a la instancia. |
| `memory-actual` | Memoria realmente usada. |
| `memory-rss` | Memoria residente. |
| `vda_errors` | Errores del disco virtual. |
| `vda_read` | Bytes leídos del disco virtual. |
| `vda_read_req` | Peticiones de lectura del disco virtual. |
| `vda_write` | Bytes escritos en el disco virtual. |
| `vda_write_req` | Peticiones de escritura del disco virtual. |

El conjunto exacto depende de la versión de OpenStack y de los diagnósticos que devuelva cada instancia. El plugin no añade unidades ni umbrales.

## Uso y resolución de problemas

- **`Error requesting ... please check conectivity`** — la URL o el token son incorrectos, o la API de cómputo no es accesible.
- **Solo se crean agentes de hipervisor** — la respuesta de `/servers` está vacía o el token no puede listar servidores.
- **Solo se crean agentes de instancia** — la respuesta de `/servers` no trae datos de hipervisor o el endpoint de hipervisores no está disponible.
- **La API devuelve 401** — el token ha caducado. Genera uno nuevo.
- **No hay ficheros en la carpeta de datos** — la carpeta no existe o no tiene permiso de escritura.
- **El texto de ayuda de la URL menciona Keystone** — el script espera el endpoint de cómputo. Usa el endpoint que responde a `/servers`.

## Referencia

### Opciones de línea de comandos

| Opción | Descripción |
| --- | --- |
| `-u`, `--url` | URL base de la API de cómputo de OpenStack. |
| `-t`, `--token` | Token de OpenStack. |
| `-g`, `--group` | Grupo del agente. |
| `--data_dir` | Carpeta de datos. |

### Endpoints de la API

| Endpoint | Datos |
| --- | --- |
| `/os-hypervisors/detail` | Lista de hipervisores con detalles de recursos |
| `/servers` | Lista de servidores |
| `/servers/<id>/diagnostics` | Diagnósticos de la instancia |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.openstack` |
| Nombre en el Marketplace | Monitorización de OpenStack |
| Paquete | `pandora_openstack.zip` |
| Tipo | Plugin autónomo, generador de agentes |
| Ejecutable | `pandora_openstack` |
| Licencia | Descarga gratuita |
