# Plugin de monitorización de Collectd

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de Collectd lee los valores que una instancia local de collectd expone a través de `collectdctl` y los envía a Pandora FMS como módulos de un agente. Cada ejecución lista las métricas disponibles con `collectdctl listval`, lee cada valor con `collectdctl getval`, aplica las expresiones regulares opcionales de inclusión y exclusión y entrega el agente por Tentacle.

El plugin es un **generador de agentes autónomo**. Se ejecuta en el host que ejecuta collectd, usa el binario local `collectdctl` y envía el agente generado con Tentacle. No escribe en una carpeta de datos local y no imprime XML de módulos.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| collectd con el binario `collectdctl` disponible | `Necesario` | El plugin ejecuta `collectdctl listval` y `collectdctl getval` |
| Instancia local de collectd accesible por `collectdctl` | `Necesario` | El binario lee el socket local de collectd |
| Python 3 con `pandoraPlugintools` y `pycryptodome` | `Necesario` si se ejecuta desde el código fuente | El script importa `pandoraPlugintools`; los requisitos listan ambos paquetes |
| Servidor Tentacle accesible desde el host del plugin | `Necesario` | El agente se entrega siempre con Tentacle |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **collectd instalado y en ejecución** en el host que ejecuta el plugin.
2. **El binario `collectdctl`**, por defecto `/usr/bin/collectdctl`.
3. **El paquete Python `pandoraPlugintools` y `pycryptodome`** si se ejecuta desde el código fuente; el binario empaquetado los incluye.
4. **Un servidor Tentacle** accesible desde el host del plugin en el puerto `41121`.

### Instalar el plugin

Copia `pandora_collectd` (o `pandora_collectd.py` y sus dependencias) al host que ejecuta collectd. El binario empaquetado incluye Python y las librerías. El plugin debe ejecutarse en el mismo host que collectd porque usa el socket local de `collectdctl`.

## Configurar

Ejecuta el plugin con los filtros opcionales y el destino de Tentacle:

```bash
./pandora_collectd -a <ALIAS_AGENTE> -i <IP_TENTACLE>
```

| Opción | Obligatoria | Valor por defecto | Descripción |
| --- | --- | --- | --- |
| `-c`, `--collectdctl` | No | `/usr/bin/collectdctl` | Ruta del binario `collectdctl`. |
| `-r`, `--add_regexp` | No | `.*` | Expresión regular que una métrica debe cumplir para incluirse. |
| `-R`, `--ignore_regexp` | No | Ninguna | Expresión regular que excluye una métrica. |
| `-d`, `--agent_description` | No | `pandroa_collectd` | Descripción del agente. |
| `-a`, `--agent_alias` | No | `pandora_collectd` | Alias del agente. |
| `-i`, `--tentacle_ip` | No | `127.0.0.1` | Dirección del servidor Tentacle. |
| `-p`, `--tentacle_port` | No | `41121` | Puerto de Tentacle. |
| `-O`, `--tentacle_extra_opts` | No | Vacío | Opciones adicionales para el cliente Tentacle. |
| `-v`, `--verbose` | No | Desactivado | Imprime cada métrica y su valor en la salida estándar. |

Ejemplo:

```bash
./pandora_collectd -c /usr/bin/collectdctl -a collectd_prod -r '^cpu-.*' -i 192.0.2.10
```

El nombre del agente es el hash MD5 de `--agent_alias`. El alias se guarda como alias del agente.

### Filtros

- `--add_regexp` se aplica con `re.match`, así que coincide desde el principio del nombre de la métrica.
- `--ignore_regexp` se aplica después del filtro de inclusión; una métrica que coincida se omite.
- Con los valores por defecto se incluyen todas las métricas que devuelve `collectdctl listval`.

## Verificar

Lista las métricas que expone collectd:

```bash
/usr/bin/collectdctl listval
```

Ejecuta el plugin con `--verbose` y un alias de prueba:

```bash
./pandora_collectd -a collectd_test -i 127.0.0.1 -v
```

Una ejecución correcta imprime `metrica:valor` por cada métrica incluida y después imprime `1`. El agente aparece en Pandora FMS después de la transferencia por Tentacle.

## Entender los resultados

El plugin crea un agente con un módulo `generic_data` por métrica. El nombre del módulo es `<metrica>_<tipo>`, donde `<metrica>` es el identificador que devuelve `collectdctl listval` y `<tipo>` es el tipo de valor que devuelve `collectdctl getval` (por ejemplo `value` o `gauge`). El valor se convierte a flotante.

El plugin no añade unidades, descripciones más allá del nombre de la métrica ni umbrales. El catálogo de módulos depende de los plugins de collectd cargados en el host.

## Uso y resolución de problemas

- **`Error banary for colletdctl`** — la ruta de `-c` no existe o no es ejecutable. El mensaje conserva la ortografía del script.
- **`collectdctl listval` no devuelve nada** — collectd no está en ejecución, el socket no es accesible o el usuario no puede leerlo.
- **`collectdctl getval` falla para una métrica** — la métrica desapareció entre `listval` y `getval`, o su tipo no es numérico. El plugin termina con el error del comando.
- **El agente no llega** — revisa la dirección y el puerto de Tentacle y la ruta de red. El plugin usa siempre Tentacle; no tiene modo de carpeta local.
- **No aparecen módulos** — la expresión de inclusión es demasiado restrictiva o la de exclusión lo elimina todo. Ejecuta con `-v` para ver los candidatos.
- **`No module named pandoraPlugintools`** — instala el paquete o usa el binario empaquetado.

## Referencia

### Opciones de línea de comandos

| Opción | Descripción |
| --- | --- |
| `-c`, `--collectdctl` | Ruta de `collectdctl`. |
| `-r`, `--add_regexp` | Expresión regular de inclusión. |
| `-R`, `--ignore_regexp` | Expresión regular de exclusión. |
| `-d`, `--agent_description` | Descripción del agente. |
| `-a`, `--agent_alias` | Alias del agente. |
| `-i`, `--tentacle_ip` | Dirección de Tentacle. |
| `-p`, `--tentacle_port` | Puerto de Tentacle. |
| `-O`, `--tentacle_extra_opts` | Opciones adicionales de Tentacle. |
| `-v`, `--verbose` | Imprimir métricas y valores. |

### Comandos ejecutados

| Comando | Propósito |
| --- | --- |
| `collectdctl listval` | Lista las métricas disponibles. |
| `collectdctl getval <metrica>` | Lee el valor de una métrica. |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.collectd` |
| Nombre en el Marketplace | Monitorización de Collectd |
| Paquete | `pandora_collectd.zip` |
| Tipo | Plugin autónomo, generador de agentes |
| Ejecutable | `pandora_collectd` |
| Licencia | Descarga gratuita |
