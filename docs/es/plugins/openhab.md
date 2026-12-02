# Plugin de monitorización de openHAB

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de openHAB lee el estado de un item de openHAB a través de la API REST y lo devuelve como un módulo de Pandora FMS. Cada ejecución lanza una petición `curl` contra `http://localhost:8080/rest/items/<item>/state` e imprime un bloque `<module>` en la salida estándar.

El plugin es un plugin de agente: el agente de Pandora FMS lo ejecuta, lee el XML del módulo y actualiza el módulo del agente que lo ejecuta. No crea un agente separado y no guarda estado entre ejecuciones.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| openHAB 2.x o posterior con la API REST activa | `Necesario` | El plugin lee `/rest/items/<item>/state` |
| `curl` en el host que ejecuta el plugin | `Necesario` | El script usa `curl` para llamar a la API REST |
| Un agente de Pandora FMS en el host de openHAB | `Necesario` | El agente ejecuta el plugin e ingiere su XML de módulo |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |
| Versiones de openHAB y autenticación de la API REST | `No validado` | El script no admite autenticación y se escribió para una API local sin autenticación |

### Requisitos

1. **openHAB en ejecución con la API REST accesible.** El script usa `http://localhost:8080`; si openHAB escucha en otro host o puerto, edita la URL del script.
2. **Un item con estado numérico.** El script emite siempre un módulo `generic_data`, así que un item cuyo estado sea una cadena (`ON`, `OFF`, `OPEN`, `CLOSED`) produce un módulo que Pandora FMS no puede almacenar como dato numérico.
3. **`curl` instalado** en el host que ejecuta el agente.
4. **Un agente de Pandora FMS** instalado en el mismo host, con permiso para ejecutar el script.

### Instalar el plugin

Copia `get_oh_item.sh` al directorio de plugins del agente de Pandora FMS (por ejemplo `/usr/share/pandora_agent/plugins/`) y dale permiso de ejecución:

```bash
chmod +x /usr/share/pandora_agent/plugins/get_oh_item.sh
```

## Configurar

Añade una línea `module_plugin` a la configuración del agente por cada item de openHAB que quieras monitorizar:

```text
module_plugin get_oh_item.sh <NOMBRE_ITEM_PANDORA> <NOMBRE_ITEM_OPENHAB> "<DESCRIPCION>"
```

| Argumento | Significado | Ejemplo |
| --- | --- | --- |
| `NOMBRE_ITEM_PANDORA` | Nombre del módulo que se crea en Pandora FMS | `OpenHAB_Salon_Temperatura` |
| `NOMBRE_ITEM_OPENHAB` | Nombre del item en openHAB | `Salon_Temperatura` |
| `DESCRIPCION` | Descripción del módulo | `Temperatura del salón` |

Por ejemplo:

```text
module_plugin get_oh_item.sh OpenHAB_Salon_Temperatura Salon_Temperatura "Temperatura del salón"
module_plugin get_oh_item.sh OpenHAB_Caldera_Potencia Caldera_Potencia "Potencia instantánea de la caldera"
```

El agente ejecuta cada línea con su intervalo de plugins. El nombre del módulo es el primer argumento, así que dos líneas con el mismo nombre se sobrescriben entre sí.

### Autenticación y openHAB remoto

El script no tiene opciones de autenticación ni URL configurable. Si la API REST de openHAB requiere un token, o si openHAB no se ejecuta en `localhost:8080`, edita la línea de `curl` del script o envuélvelo en un script pequeño que añada las cabeceras y la URL necesarias.

## Verificar

Ejecuta el plugin a mano con los mismos argumentos de la configuración del agente:

```bash
/usr/share/pandora_agent/plugins/get_oh_item.sh OpenHAB_Salon_Temperatura Salon_Temperatura "Temperatura del salón"
```

Una ejecución correcta imprime un bloque de módulo:

```xml
<module>
<name><![CDATA[OpenHAB_Salon_Temperatura]]></name>
<type><![CDATA[generic_data]]></type>
<data><![CDATA[21.5]]></data>
<description>Temperatura del salón</description>
</module>
```

Si el item no existe, `curl` devuelve un valor vacío y el módulo se imprime con datos vacíos. Comprueba el nombre del item en la API REST de openHAB:

```bash
curl -s http://localhost:8080/rest/items/Salon_Temperatura/state
```

## Entender los resultados

- **Un módulo por ejecución.** El nombre del módulo es el primer argumento, el tipo es siempre `generic_data` y el valor es la respuesta directa del endpoint de estado del item.
- **No se añaden unidad ni umbrales.** Configura la unidad, los rangos y los umbrales de alerta en la definición del módulo en Pandora FMS.
- **Solo items numéricos.** Como el tipo es `generic_data`, los estados de cadena se rechazan o se almacenan como datos inválidos. Para interruptores, contactos u otros items de cadena, crea un envoltorio que convierta el estado en un número, o cambia el tipo de módulo a `generic_data_string` en una copia del script.
- **El módulo pertenece al agente que ejecuta el plugin.** No se crea un agente separado para openHAB.

## Uso y resolución de problemas

- **Datos vacíos** — el nombre del item es incorrecto, el item no tiene estado o la API REST no es accesible en `localhost:8080`.
- **`curl: command not found`** — instala `curl` en el host que ejecuta el agente.
- **`generic_data` rechaza el valor** — el item devuelve una cadena. Usa un item numérico o adapta el tipo de módulo.
- **El módulo no aparece en Pandora FMS** — comprueba que la línea `module_plugin` está en la configuración del agente, que el script es ejecutable y que el agente puede ejecutarlo.
- **El agente registra un error de análisis XML** — el script imprime un aviso de `curl` o del shell antes del bloque del módulo. Ejecútalo a mano y elimina el origen de la salida extra.

## Referencia

### Ejecución por línea de comandos

```bash
get_oh_item.sh <nombre_item_pandora> <nombre_item_openhab> "<descripcion>"
```

Los tres argumentos son obligatorios. El script imprime el XML del módulo en la salida estándar y termina con `1` cuando no recibe argumentos.

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.openhab` |
| Nombre en el Marketplace | Monitorización de openHAB |
| Paquete | `openhab_V1.zip` |
| Tipo | Plugin de agente, XML de módulo |
| Ejecutable | `get_oh_item.sh` |
| Licencia | Descarga gratuita |
