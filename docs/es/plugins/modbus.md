# Plugin de monitorización ModBus

*Artículo actualizado por última vez: 2026-12-03.*

## Qué hace

El plugin de monitorización ModBus consulta un dispositivo ModBus a través de la herramienta `pollmb` de mblogic y devuelve el valor del registro solicitado como un único número. Es un **plugin de servidor**: se ejecuta en el servidor de Pandora FMS, lanza una consulta ModBus e imprime el valor (o `-1` si hay error).

El plugin no crea un agente ni devuelve XML de módulos. Se registra como plugin de Pandora FMS y se crea un módulo `generic_data` por cada registro que se quiera monitorizar.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Dispositivo ModBus TCP accesible desde el servidor de Pandora FMS | `Necesario` | El plugin llama a `pollmb.py` con el host y el puerto de destino |
| mblogic `pollmb` instalado en `/opt/mblogic_all/mbtools_2011-01-07/pollmb/pollmb.py` | `Necesario` | La ruta está fija en el script |
| Python 2 para `pollmb.py` | `Necesario` | La herramienta mblogic es Python 2 |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un dispositivo ModBus TCP** accesible desde el servidor de Pandora FMS.
2. **La herramienta mblogic `pollmb`** en la ruta esperada, con Python 2 disponible.
3. **Acceso de red** al puerto ModBus (`502` por defecto).
4. **La consulta ModBus** en la sintaxis de mblogic, por ejemplo `-f 3 -a 80 -q 2`.

### Instalar el plugin

Copia `modbus_pandoraplugin.sh` al directorio de plugins del servidor de Pandora FMS y dale permiso de ejecución. Instala mblogic en `/opt/mblogic_all/mbtools_2011-01-07/` o edita la ruta `POLLMB` del script.

## Configurar

El plugin acepta estas opciones:

```bash
modbus_pandoraplugin.sh -t <HOST> -p <PUERTO> -c "<CONSULTA>"
```

| Opción | Obligatoria | Valor por defecto | Descripción |
| --- | --- | --- | --- |
| `-t` | Sí | — | Dirección del dispositivo ModBus. |
| `-p` | No | `502` | Puerto ModBus TCP. |
| `-c` | Sí | — | Consulta de mblogic, por ejemplo `-f 3 -a 80 -q 2`. |
| `-u` | No | — | Valor de usuario opcional que se pasa al script; no lo usa la consulta. |
| `-h` | No | — | Muestra la ayuda. |

Ejemplo:

```bash
modbus_pandoraplugin.sh -t 192.0.2.50 -p 502 -c "-f 3 -a 80 -q 2"
```

Registra el plugin en **Plugins → Gestión → Crear** y crea un módulo `generic_data` que lo use. El plugin devuelve el valor decimal del registro o `-1` cuando falla la consulta.

## Verificar

Ejecuta el plugin a mano:

```bash
./modbus_pandoraplugin.sh -t <HOST> -p 502 -c "-f 3 -a 80 -q 2"
```

Una consulta correcta imprime un número decimal. Una consulta fallida imprime `-1` y termina con el código de error de mblogic.

## Entender los resultados

- **Un valor por ejecución.** El plugin devuelve el valor del registro seleccionado por la consulta de mblogic.
- **`-1` en caso de error.** El módulo recibe `-1` cuando falla la consulta; usa un umbral o un módulo `generic_proc` si necesitas alertar.
- **Sin unidades ni umbrales.** Configúralos en la definición del módulo.
- **El formato de consulta es específico de mblogic.** `-f` es el código de función, `-a` la dirección y `-q` la cantidad.

## Uso y resolución de problemas

- **`-1`** — el dispositivo no es accesible, el puerto es incorrecto o la consulta no es válida.
- **No se encuentra `pollmb.py`** — instala mblogic en la ruta fija o edita `POLLMB` en el script.
- **`python: command not found`** — instala Python 2 o adapta la ruta del intérprete.
- **El módulo siempre devuelve `-1`** — revisa el código de función, la dirección del registro y los permisos del dispositivo.
- **El plugin no está registrado** — crea el plugin de servidor y el módulo en la consola; el script por sí solo no crea módulos.

## Referencia

### Opciones de línea de comandos

| Opción | Descripción |
| --- | --- |
| `-t` | Host ModBus. |
| `-p` | Puerto ModBus, por defecto `502`. |
| `-c` | Consulta de mblogic. |
| `-u` | Valor de usuario opcional. |
| `-h` | Ayuda. |

### Ruta de mblogic

```text
/opt/mblogic_all/mbtools_2011-01-07/pollmb/pollmb.py
```

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.modbus` |
| Nombre en el Marketplace | Monitorización ModBus |
| Paquete | `modbus_pandoraplugin.sh.zip` |
| Tipo | Plugin de servidor, valor único |
| Ejecutable | `modbus_pandoraplugin.sh` |
| Licencia | Descarga gratuita |
