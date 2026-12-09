# Plugin de monitorización de JBoss

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de JBoss lee una instancia de JBoss EAP o WildFly a través de su API de gestión y crea un agente principal de Pandora FMS más un agente hijo por cada despliegue, fuente de datos y pool de hilos EJB. El agente principal lleva la memoria de la JVM y los recuentos de recursos; los agentes hijos llevan las métricas detalladas de cada recurso.

El plugin es un **generador de agentes autónomo**. Se ejecuta en un host que pueda alcanzar la interfaz de gestión de JBoss y entrega los agentes por Tentacle o en una carpeta de datos local. No se instala nada en el servidor JBoss.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| JBoss EAP o WildFly con la interfaz de gestión accesible | `Necesario` | El plugin se conecta a la API de gestión |
| Usuario de gestión con permiso de lectura sobre los recursos de ejecución | `Necesario` | El plugin lee memoria, despliegues, fuentes de datos y pools de hilos |
| Python 3 y la librería `pyjboss` incluida | `Necesario` si se ejecuta desde el código fuente | El plugin importa `pyjboss` y `pandoraPlugintools` |
| Acceso de red al puerto de gestión (`9990` por defecto) | `Necesario` | El plugin se conecta desde el host donde se ejecuta |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Una instancia de JBoss EAP o WildFly** con la interfaz de gestión habilitada.
2. **Un usuario de gestión** que pueda leer los recursos de ejecución.
3. **Python 3**, `pyjboss` y `pandoraPlugintools` en el host del plugin.
4. **Un destino para los agentes**: Tentacle o una carpeta de datos local.
5. **Acceso de red** al puerto de gestión.

### Instalar el plugin

Copia el ejecutable `pandora_jboss` (o `pandora_jboss.py` y su carpeta `lib/`) al host que lo ejecutará. La versión empaquetada incluye Python y la librería `pyjboss`; la versión de código fuente necesita las dependencias instaladas.

## Configurar

Ejecuta el plugin con la dirección de gestión y las credenciales:

```bash
./pandora_jboss --host <HOST_JBOSS> --user <USUARIO> --password <CONTRASEÑA>
```

| Opción | Obligatoria | Valor por defecto | Descripción |
| --- | --- | --- | --- |
| `-i`, `--host` | Sí | — | Dirección del host controller de JBoss. |
| `-u`, `--user` | Sí | — | Usuario de gestión. |
| `-p`, `--password` | Sí | — | Contraseña de gestión. |
| `--scan_deployments` | No | `1` | `1` escanea los despliegues. |
| `--scan_datasources` | No | `1` | `1` escanea las fuentes de datos. |
| `--scan_threadpools` | No | `1` | `1` escanea los pools de hilos EJB. |
| `--agent_name` | No | `WildFly` | Nombre base del agente. |
| `--module_prefix` | No | `WildFly` | Prefijo de los nombres de módulo. |
| `--interval` | No | `300` | Intervalo del agente en segundos. |
| `--temporal` | No | `/tmp` | Carpeta temporal. |
| `--data_dir` | No | `/var/spool/pandora/data_in/` | Carpeta de datos. |
| `--group` | No | Vacío | Grupo del agente. |
| `--transfer_mode` | No | `tentacle` | `tentacle` o `local`. |
| `--tentacle_client` | No | `tentacle_client` | Ruta del cliente Tentacle. |
| `--tentacle_opts` | No | Vacío | Opciones adicionales de Tentacle. |
| `--tentacle_port` | No | `41121` | Puerto de Tentacle. |
| `--tentacle_address` | No | `127.0.0.1` | Dirección de Tentacle. |
| `--log` | No | `0` | `1` activa el log del plugin. |

### Agentes creados

- **Agente principal:** `<agent_name>`, con memoria heap y no heap, recuento y lista de fuentes de datos, recuento y lista de despliegues y recuento y lista de pools de hilos.
- **Agentes de despliegue:** `<agent_name>.<despliegue>`, con las métricas de Undertow del despliegue.
- **Agentes de fuente de datos:** `<agent_name>.<fuente>`, con las métricas del pool de la fuente.
- **Agentes de pool de hilos:** `<agent_name>.<pool>`, con las métricas del pool EJB.

Los agentes hijos usan el MD5 del alias como nombre de agente y el alias como nombre visible, siguiendo el mismo patrón que los demás generadores de agentes de Pandora FMS.

## Verificar

Ejecuta el plugin con un nombre de agente de prueba y una carpeta local:

```bash
./pandora_jboss --host <HOST_JBOSS> --user <USUARIO> --password '<CONTRASEÑA>' \
  --agent_name JBoss_Test --transfer_mode local --data_dir /tmp/jboss_test
ls -l /tmp/jboss_test
```

Una ejecución correcta escribe los documentos de agente e imprime el resultado. Comprueba que el agente principal y los agentes hijos aparecen en Pandora FMS después de procesar la carpeta de datos.

## Entender los resultados

- **Agente principal:** memoria heap y no heap de la JVM en MB, más los recuentos y listas de fuentes de datos, despliegues y pools de hilos.
- **Agentes de despliegue:** las métricas que devuelve la información de Undertow del despliegue.
- **Agentes de fuente de datos:** las métricas que devuelve la información del pool de la fuente.
- **Agentes de pool de hilos:** las métricas que devuelve la información del pool EJB.
- **Nombres de módulo:** `<prefijo_modulo>.<metrica>`; el prefijo se configura con `--module_prefix`.
- **Sin umbrales ni unidades más allá de los módulos de memoria:** configúralos en Pandora FMS.

Las métricas hijas exactas dependen de la versión de JBoss o WildFly y de los recursos desplegados.

## Uso y resolución de problemas

- **Conexión rechazada o 401** — la interfaz de gestión no es accesible, el puerto es incorrecto o el usuario no puede autenticarse.
- **No aparecen despliegues ni fuentes de datos** — el escaneo está desactivado, el recurso no existe o el usuario no puede leerlo.
- **El agente principal aparece pero los hijos no** — el escaneo está desactivado o la lista de recursos está vacía.
- **`No module named pyjboss`** — usa el binario empaquetado o instala la librería incluida.
- **Falla la entrega por Tentacle** — revisa `--tentacle_address`, `--tentacle_port` y `--tentacle_client`.
- **El nombre del agente principal no es el esperado** — el nombre se configura con `--agent_name`; el alias es el mismo valor.

## Referencia

### Opciones de línea de comandos

| Opción | Descripción |
| --- | --- |
| `-i`, `--host` | Host controller de JBoss. |
| `-u`, `--user` | Usuario de gestión. |
| `-p`, `--password` | Contraseña de gestión. |
| `--scan_deployments` | Escanear despliegues. |
| `--scan_datasources` | Escanear fuentes de datos. |
| `--scan_threadpools` | Escanear pools de hilos EJB. |
| `--agent_name` | Nombre base del agente. |
| `--module_prefix` | Prefijo de los módulos. |
| `--interval` | Intervalo del agente. |
| `--temporal` | Carpeta temporal. |
| `--data_dir` | Carpeta de datos. |
| `--group` | Grupo del agente. |
| `--transfer_mode` | `tentacle` o `local`. |
| `--tentacle_client` | Cliente Tentacle. |
| `--tentacle_opts` | Opciones de Tentacle. |
| `--tentacle_port` | Puerto de Tentacle. |
| `--tentacle_address` | Dirección de Tentacle. |
| `--log` | Activar el log. |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.jboss` |
| Nombre en el Marketplace | Monitorización de JBoss |
| Paquete | `pandora_jboss` |
| Tipo | Plugin autónomo, generador de agentes |
| Ejecutable | `pandora_jboss` |
| Licencia | Descarga gratuita |
