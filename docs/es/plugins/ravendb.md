# Plugin de monitorización de RavenDB

*Artículo actualizado por última vez: 2026-12-03.*

## Qué hace

El plugin de monitorización de RavenDB comprueba un servidor RavenDB local en Windows y devuelve el estado del proceso, el PID, el uso de memoria y CPU, las sesiones, el número y tamaño de las bases de datos, el uptime, los contadores de peticiones y las métricas de documentos, peticiones y concurrencia por base de datos como módulos de Pandora FMS.

El plugin es un **plugin de agente**: el agente de Pandora FMS para Windows ejecuta el script VBS, lee el XML de los módulos y actualiza los módulos de ese agente. No crea un agente separado.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| RavenDB 2.5 en Windows | `Objetivo documentado` | El plugin usa la ruta de RavenDB 2.5 y comandos de proceso de Windows |
| `tasklist`, `wmic` y `find` de Windows | `Necesario` | El script ejecuta esos comandos |
| RavenDB instalado en `C:\RavenDB-Build-2874` | `Necesario` | El script usa esa ruta fija |
| RavenDB 5/6 y Linux | `No soportado` | El script es específico de Windows y del diseño de RavenDB 2.5 |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **RavenDB 2.5 en Windows** en `C:\RavenDB-Build-2874`.
2. **Los comandos de Windows** que usa el script (`tasklist`, `wmic`, `find`).
3. **El agente de Pandora FMS para Windows** en el host de RavenDB.
4. **Permiso para leer la información del proceso** del servidor RavenDB.

### Instalar el plugin

Copia `RavenDB_Plugin.vbs` al directorio de plugins del agente de Pandora FMS, por ejemplo `C:\Program Files\Pandora_Agent\util\`.

## Configurar

El script no recibe argumentos. Añádelo a la configuración del agente Windows con una línea `module_plugin` que lo ejecute con `cscript`:

```text
module_plugin cscript //nologo "C:\Program Files\Pandora_Agent\util\RavenDB_Plugin.vbs"
```

El script se ejecuta una vez por intervalo del agente e imprime el XML de los módulos. La ruta de RavenDB y los nombres de proceso están fijos en el script.

## Verificar

Ejecuta el script a mano desde una terminal de Windows:

```text
cscript //nologo "C:\Program Files\Pandora_Agent\util\RavenDB_Plugin.vbs"
```

Una ejecución correcta imprime los bloques de módulos. Si RavenDB no está en ejecución, los módulos de proceso informan del estado detenido.

## Entender los resultados

El plugin crea estos módulos:

- **Proceso del servidor:** `RavenDB_Server_Process_Running`, `RavenDB_Server_Process_PID`, `RavenDB_Server_Process_Memory_Usage`, `RavenDB_Server_Process_CPU_Usage_Percentage`.
- **Sesiones:** `RavenDB_Server_Process_Sessions`, `RavenDB_Server_Process_Session_Name`.
- **Bases de datos:** `RavenDB_Database_Number`, `RavenDB_Databases_Size`.
- **Actividad del servidor:** `RavenDB_Uptime`, `RavenDB_Requests`.
- **Por base de datos:** `<base_de_datos>_Documents`, `<base_de_datos>_Requests_Per_Second`, `<base_de_datos>_Concurrent_Requests`.

El plugin no añade umbrales; configúralos en Pandora FMS.

## Uso y resolución de problemas

- **No aparecen módulos** — la ruta del script es incorrecta o el agente no puede ejecutar `cscript`.
- **Los módulos de proceso indican detenido** — RavenDB no está en ejecución o el nombre del proceso no coincide con la versión instalada.
- **No aparecen módulos por base de datos** — la ruta de RavenDB 2.5 o el nombre de la base de datos ha cambiado.
- **No se encuentra `wmic` o `tasklist`** — el entorno de Windows no proporciona los comandos esperados.
- **El agente no ejecuta el plugin** — revisa la línea `module_plugin` y los permisos del script.

## Referencia

### Ejecución por línea de comandos

```text
cscript //nologo RavenDB_Plugin.vbs
```

Sin argumentos y sin fichero de configuración.

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.ravendb` |
| Nombre en el Marketplace | Monitorización de RavenDB |
| Paquete | `RavenDB_Plugin.rar` |
| Tipo | Plugin de agente, XML de módulo |
| Ejecutable | `RavenDB_Plugin.vbs` |
| Licencia | Descarga gratuita |
