# Plugin de monitorización de Bacula

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de Bacula lee el catálogo de Bacula y publica el inventario de copias, el tamaño de los datos almacenados y el resultado de los trabajos de backup como módulos de Pandora FMS. Cubre clientes, cintas, dispositivos de almacenamiento, trabajos, ficheros, tamaños del catálogo y los trabajos completados con y sin errores de hoy, ayer, el mes actual y el mes anterior.

El plugin es un **plugin de agente**: el agente de Pandora FMS ejecuta el script, lee el XML de los módulos y actualiza los módulos de ese agente. No crea un agente separado.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Catálogo de Bacula en MySQL o MariaDB | `Necesario` | El script ejecuta una consulta `mysql` contra el catálogo |
| Cliente `mysql` en el host del agente | `Necesario` | El script ejecuta `mysql` |
| Usuario de base de datos con permiso de lectura del catálogo | `Necesario` | El usuario y la contraseña se pasan como argumentos |
| Esquema de catálogo de Bacula 5/7 | `Objetivo documentado` | El script se escribió en 2013 |
| Bacula 9/11/13 y catálogos PostgreSQL | `No validado` | No existe un registro de validación por versión |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un catálogo de Bacula** en MySQL o MariaDB accesible desde el host del agente.
2. **El cliente `mysql`** en el host del agente.
3. **Un usuario de base de datos** con permiso de lectura del catálogo.
4. **El nombre de la base de datos del catálogo**.
5. **El agente de Pandora FMS** en el host que ejecuta el script.

### Instalar el plugin

Copia `baculadir_plugin` al directorio de plugins del agente de Pandora FMS y da permiso de ejecución. El usuario del agente necesita acceso al cliente `mysql` y al catálogo de Bacula.

## Configurar

El plugin recibe tres argumentos posicionales:

```bash
baculadir_plugin <usuario_bd> <contraseña_bd> <nombre_catalogo>
```

Ejemplo:

```bash
baculadir_plugin bacula '<CONTRASEÑA>' bacula
```

El script construye una única consulta SQL con todos los contadores y la ejecuta con `mysql`. No lee fichero de configuración.

Añade el plugin a la configuración del agente con una línea `module_plugin`, o regístralo como módulo de plugin local. El script imprime un bloque `<module>` por valor.

## Verificar

Ejecuta el plugin a mano:

```bash
./baculadir_plugin <USUARIO_BD> '<CONTRASEÑA_BD>' <CATALOGO>
```

Una ejecución correcta imprime los bloques de módulos. Si falla la conexión, revisa el usuario, la contraseña, el nombre del catálogo y el cliente `mysql`.

## Entender los resultados

El plugin crea estos módulos:

| Módulo | Significado |
| --- | --- |
| `Bacula Dir: Clients (#)` | Número de clientes del catálogo. |
| `Bacula Dir: Tapes (#)` | Número de cintas habilitadas. |
| `Bacula Dir: Storage devices (#)` | Número de dispositivos de almacenamiento. |
| `Bacula Dir: Jobs (#)` | Número de trabajos. |
| `Bacula Dir: Files (#)` | Ficheros de trabajos de backup correctos que siguen almacenados. |
| `Bacula Dir: Stored data size (MB)` | Datos almacenados en cintas, en MB. |
| `Bacula Dir: Catalog index size (MB)` | Tamaño del índice del catálogo. |
| `Bacula Dir: Catalog data size (MB)` | Tamaño de los datos del catálogo. |
| `Bacula Dir: Backup jobs wo errors today` | Backups correctos de hoy. |
| `Bacula Dir: Backup jobs w errors today` | Backups fallidos de hoy. |
| `Bacula Dir: Backup jobs wo errors yesterday` | Backups correctos de ayer. |
| `Bacula Dir: Backup jobs w errors yesterday` | Backups fallidos de ayer. |
| `Bacula Dir: Backup jobs wo errors this month` | Backups correctos del mes actual. |
| `Bacula Dir: Backup jobs w errors this month` | Backups fallidos del mes actual. |
| `Bacula Dir: Backup jobs wo errors past month` | Backups correctos del mes anterior. |
| `Bacula Dir: Backup jobs w errors past month` | Backups fallidos del mes anterior. |

Los nombres de módulo conservan la ortografía original, incluidos `wo` y `w` para “without” y “with”.

## Uso y resolución de problemas

- **No aparecen módulos** — el cliente `mysql` no está disponible, falla la conexión o el nombre del catálogo es incorrecto.
- **Los números son cero** — el catálogo no tiene datos para el periodo o el formato de fecha no coincide con el esquema de Bacula.
- **La consulta falla tras actualizar Bacula** — el esquema del catálogo cambió. Compara las columnas con el esquema actual.
- **La contraseña es visible** — el script la pasa en la línea de comandos. Usa un usuario dedicado de solo lectura y restringe el acceso al host del agente.
- **Catálogo PostgreSQL** — el script usa `mysql`; un catálogo PostgreSQL necesita otro cliente y otra consulta.
- **El agente no ejecuta el plugin** — revisa la línea `module_plugin` y los permisos del script.

## Referencia

### Ejecución por línea de comandos

```bash
baculadir_plugin <usuario_bd> <contraseña_bd> <nombre_catalogo>
```

### Consultas al catálogo

El script lee `Client`, `Media`, `Storage`, `Job` e `information_schema.TABLES` del catálogo de Bacula. Los filtros de fecha usan `LEFT(StartTime,10)` para los días y `LEFT(StartTime,7)` para los meses.

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.bacula` |
| Nombre en el Marketplace | Monitorización de Bacula |
| Paquete | `baculadir_plugin` |
| Tipo | Plugin de agente, XML de módulo |
| Ejecutable | `baculadir_plugin` |
| Licencia | Descarga gratuita |
