# Plugin de monitorización de clientes Squid

*Artículo actualizado por última vez: 2026-12-03.*

## Qué hace

El plugin de monitorización de clientes Squid lee el log de acceso de Squid y devuelve el número de accesos por IP de cliente y el total de accesos desde la ejecución anterior. Mantiene un fichero de índice para no contar dos veces las mismas líneas del log.

El plugin es un **plugin de agente**: el agente de Pandora FMS del host de Squid ejecuta el script, lee el XML de los módulos y actualiza los módulos de ese agente. No consulta Squid por un socket de gestión; analiza el log de acceso.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Log de acceso de Squid con la IP del cliente en el tercer campo | `Necesario` | El script cuenta los valores de `$data[2]` |
| Perl en el host del agente | `Necesario` | El plugin es un script Perl |
| Permiso de lectura del log y de `/tmp` | `Necesario` | El script lee el log y escribe el índice |
| Squid 3/4/5/6 | `No validado` | El script solo depende del formato del log; no hay registro de pruebas por versión |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un log de acceso de Squid** en el host que ejecuta el agente de Pandora FMS.
2. **Perl** en el host del agente.
3. **Permiso de lectura** del log para el usuario del agente.
4. **Permiso de escritura** en `/tmp` para el fichero de índice.

### Instalar el plugin

Copia `squid_clients.pl` (o el binario empaquetado `squid_clients`) al directorio de plugins del agente de Pandora FMS y dale permiso de ejecución.

## Configurar

El plugin recibe el log de acceso como primer argumento y dos argumentos opcionales:

```bash
./squid_clients.pl <log_acceso> [n] [fichero_indice]
```

| Argumento | Obligatorio | Descripción |
| --- | --- | --- |
| `log_acceso` | Sí | Ruta del log de acceso de Squid. |
| `n` | No | Muestra solo los `n` clientes principales. `0` u omitido muestra todos. |
| `fichero_indice` | No | Ruta del fichero de índice. Por defecto: `/tmp/<nombre_log>.idx`. |

Añade el plugin a la configuración del agente con una línea `module_plugin`:

```text
module_plugin squid_clients.pl /var/log/squid/access.log 10
```

El script lee solo las líneas añadidas desde la última ejecución. El índice guarda la posición, el inodo y el tamaño del fichero; cuando el log rota, el índice se reinicia.

## Verificar

Ejecuta el plugin a mano:

```bash
./squid_clients.pl /var/log/squid/access.log 10
```

Una ejecución correcta imprime un bloque `<module>` por cliente y un bloque final `Total accesses`. La primera ejecución crea el índice y cuenta todo el log; las siguientes cuentan solo las líneas nuevas.

## Entender los resultados

- **`Top 1 access`, `Top 2 access`, …** — módulos `generic_data` con el número de accesos de cada IP de cliente. La descripción contiene la IP.
- **`Total accesses`** — módulo `generic_data` con el total de líneas nuevas procesadas en la ejecución.
- **Nombres de módulo** posicionales (`Top 1`, `Top 2`, …); la IP del cliente está en la descripción, no en el nombre.
- **Sin umbrales** — configúralos en Pandora FMS.

La IP del cliente es el tercer campo separado por espacios de cada línea. Un formato de log que no ponga la IP en esa posición produce recuentos incorrectos.

## Uso y resolución de problemas

- **Mensaje `Usage`** — falta el argumento del log o el fichero no existe.
- **`Cannot create the index file`** — `/tmp` no tiene permiso de escritura para el usuario del agente.
- **Los recuentos son cero** — el log no tiene líneas nuevas o la IP del cliente no está en el tercer campo.
- **Los recuentos se duplican** — se borró el índice o el log rotó sin crear un índice nuevo.
- **El agente no ejecuta el plugin** — revisa la línea `module_plugin` y los permisos del script.
- **Los nombres de módulo cambian entre ejecuciones** — el orden depende de los recuentos. Usa la descripción o un analizador propio si necesitas nombres estables.

## Referencia

### Ejecución por línea de comandos

```bash
squid_clients.pl <log_acceso> [n] [fichero_indice]
```

### Fichero de índice

| Elemento | Valor |
| --- | --- |
| Ruta por defecto | `/tmp/<nombre_log>.idx` |
| Contenido | Posición, inodo y tamaño del log procesado |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.squid` |
| Nombre en el Marketplace | Monitorización de clientes Squid |
| Paquete | `squid_clients_linux.zip` |
| Tipo | Plugin de agente, XML de módulo |
| Ejecutable | `squid_clients` |
| Licencia | Descarga gratuita |
