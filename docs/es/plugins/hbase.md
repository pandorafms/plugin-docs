# Plugin de monitorización de HBase

*Artículo actualizado por última vez: 2026-12-03.*

## Qué hace

El plugin de monitorización de HBase comprueba una instalación local de HBase y devuelve el estado del proceso, el uso de CPU y memoria, las conexiones de red, la versión, el estado de los region servers, las tablas, la tasa de acierto de caché, las colas de compactación y flush, el tamaño de memstore y los contadores de lectura y escritura como módulos de Pandora FMS.

El plugin es un **plugin de agente**: el agente de Pandora FMS del host de HBase ejecuta el script, lee el XML de los módulos y actualiza los módulos de ese agente.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| HBase 0.98 con la shell local de HBase y `jps` | `Objetivo documentado` | El plugin lee el proceso local y la salida de la shell de HBase |
| `ps`, `netstat`, `grep`, `awk` y los scripts de HBase en el host del agente | `Necesario` | El plugin ejecuta esos comandos |
| HBase instalado en el entorno del usuario del agente | `Necesario` | Los comandos deben resolver la instalación local |
| HBase 2.x/3.x | `No validado` | El plugin se escribió para HBase 0.98 |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **HBase instalado** en el host que ejecuta el agente de Pandora FMS.
2. **`ps`, `netstat`, `grep`, `awk` y la shell de HBase** en el entorno del agente.
3. **El agente de Pandora FMS** en el host de HBase.

### Instalar el plugin

Copia `hbase_plugin.pl` al directorio de plugins del agente de Pandora FMS y dale permiso de ejecución:

```bash
chmod +x /usr/share/pandora_agent/plugins/hbase_plugin.pl
```

## Configurar

El plugin no recibe argumentos. Añádelo a la configuración del agente con una línea `module_plugin`:

```text
module_plugin hbase_plugin.pl
```

El plugin se ejecuta una vez por intervalo del agente e imprime el XML de los módulos.

## Verificar

Ejecuta el plugin a mano en el host de HBase:

```bash
./hbase_plugin.pl
```

Una ejecución correcta imprime los bloques de módulos. Si HBase no está en ejecución, el plugin devuelve el módulo `HBase Alive` en estado crítico y termina.

## Entender los resultados

El plugin crea estos módulos:

- **Disponibilidad:** `HBase Alive`.
- **Recursos:** `HBase CPU Usage`, `HBase Memory Usage`, `HBase Heap Memory Used`, `HBase Time in CPU`.
- **Proceso y conexiones:** `HBase Process State`, `HBase Connections`.
- **Versión y tablas:** `HBase Version`, `HBase Tables`.
- **Logs:** `HBase Log Warning Messages`.
- **Region servers:** `HBase/Region Servers Online`, `HBase/Region Server Number of Online Regions`, `HBase/Region Server Cache Hit Ratio`, `HBase/Region Server Compaction Queue Time`, `HBase/Region Server Flush Queue Size`, `HBase/Region Server Memstore Size`, `HBase/Region Server Read Request Count`, `HBase/Region Server Write Request Count`, `HBase/RegionServer Request per Second`.

El plugin no añade umbrales; configúralos en Pandora FMS.

## Uso y resolución de problemas

- **`HBase Alive` está crítico** — HBase no está en ejecución. Inícialo y vuelve a ejecutar el plugin.
- **No aparecen módulos después de la comprobación de disponibilidad** — la shell de HBase o `jps` no están en `PATH` para el usuario del agente.
- **Los módulos de versión o de region servers están vacíos** — la salida de la shell de HBase 0.98 ha cambiado en la versión instalada.
- **El contador de conexiones es cero** — `netstat` no está instalado o el puerto `2181` no lo usa la instalación local.
- **El agente no ejecuta el plugin** — revisa la línea `module_plugin` y los permisos del script.

## Referencia

### Ejecución por línea de comandos

```bash
hbase_plugin.pl
```

Sin argumentos y sin fichero de configuración.

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.hbase` |
| Nombre en el Marketplace | Monitorización de HBase |
| Paquete | `hbase_plugin.tar.gz` |
| Tipo | Plugin de agente, XML de módulo |
| Ejecutable | `hbase_plugin.pl` |
| Licencia | Descarga gratuita |
