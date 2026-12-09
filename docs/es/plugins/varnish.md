# Plugin de monitorización de Varnish

*Artículo actualizado por última vez: 2026-12-03.*

## Qué hace

El plugin de monitorización de Varnish lee las estadísticas de una caché Varnish local con `varnishstat -1` y devuelve los contadores seleccionados y las ratios calculadas como módulos de Pandora FMS. Las métricas se eligen en un fichero de configuración de texto.

El plugin es un **plugin de agente**: el agente de Pandora FMS del host de Varnish ejecuta el script, lee el XML de los módulos y actualiza los módulos de ese agente.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Varnish 3 con `varnishstat` | `Objetivo documentado` | El plugin analiza la salida de `varnishstat -1` |
| `varnishstat` en el host del agente | `Necesario` | El script ejecuta ese comando |
| Perl en el host del agente | `Necesario` | El plugin es un script Perl |
| Varnish 4 y posteriores | `No validado` | La salida de `varnishstat` cambió después de Varnish 3 |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Varnish instalado** en el host que ejecuta el agente de Pandora FMS.
2. **`varnishstat` en `PATH`**.
3. **Perl** en el host del agente.
4. **El agente de Pandora FMS** en el host de Varnish.

### Instalar el plugin

Copia `varnish-plugin.pl` y `varnish-plugin.conf` al directorio de plugins del agente de Pandora FMS y da permiso de ejecución al script.

## Configurar

El plugin recibe el fichero de configuración como único argumento:

```bash
./varnish-plugin.pl varnish-plugin.conf
```

El fichero de configuración tiene dos secciones:

```ini
METRIC
hit_ratio
connect_accept_ratio
backend_success_ratio
work_thread_ratio
STATS
client_conn
client_req
backend_fail
cache_miss
n_object
n_wrk
n_wrk_create
n_wrk_failed
n_wrk_max
n_wrk_drop
n_lru_nuked
esi_errors
n_expired
```

| Sección | Significado |
| --- | --- |
| `METRIC` | Ratios calculadas: acierto de caché, conexiones aceptadas, éxito del backend y hilos de trabajo. |
| `STATS` | Cualquier contador de la columna izquierda de `varnishstat -1`. |

Añade el plugin a la configuración del agente con una línea `module_plugin`:

```text
module_plugin varnish-plugin.pl varnish-plugin.conf
```

## Verificar

Ejecuta el plugin a mano:

```bash
./varnish-plugin.pl varnish-plugin.conf
```

Una ejecución correcta imprime los bloques de módulos. Si `varnishstat` no está disponible o Varnish no está en ejecución, el script no devuelve datos o devuelve un error.

## Entender los resultados

- **Módulos de ratio:** `hit_ratio`, `connect_accept_ratio`, `backend_success_ratio`, `work_thread_ratio`.
- **Módulos de estadística:** un módulo por cada nombre de `STATS`, con el valor que devuelve `varnishstat -1`.
- **Nombres de módulo:** el nombre del fichero de configuración; la descripción sale del script o de la tabla de estadísticas de Varnish.
- **Sin umbrales:** configúralos en Pandora FMS.

Los nombres exactos de `STATS` dependen de la versión de Varnish y de los contadores habilitados en la instancia. Usa la columna izquierda de `varnishstat -1` como fuente de nombres válidos.

## Uso y resolución de problemas

- **No aparecen módulos** — `varnishstat` no está en `PATH` o Varnish no está en ejecución.
- **Un módulo de estadística está vacío** — el contador no existe en la versión instalada de Varnish.
- **La ratio es incorrecta o cero** — los contadores base que usa el cálculo no están presentes.
- **El agente no ejecuta el plugin** — revisa la línea `module_plugin` y los permisos del script.
- **La salida de Varnish 4+ es distinta** — el plugin analiza el formato de tabla de Varnish 3; los nombres o valores pueden no coincidir.

## Referencia

### Ejecución por línea de comandos

```bash
varnish-plugin.pl <fichero_configuracion>
```

### Secciones de configuración

| Sección | Valores |
| --- | --- |
| `METRIC` | `hit_ratio`, `connect_accept_ratio`, `backend_success_ratio`, `work_thread_ratio` |
| `STATS` | Cualquier contador de `varnishstat -1` |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.varnish` |
| Nombre en el Marketplace | Monitorización de Varnish |
| Paquete | `pandora_varnish_v1r1.zip` |
| Tipo | Plugin de agente, XML de módulo |
| Ejecutable | `varnish-plugin.pl` |
| Licencia | Descarga gratuita |
