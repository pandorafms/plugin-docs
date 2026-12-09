# Integración con Jira

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

La integración con Jira conecta las alertas de Pandora FMS con Jira. Cuando se dispara una alerta, la integración crea una incidencia en el proyecto configurado con el resumen, la descripción, el asignado, el tipo de incidencia, la prioridad y el nivel de seguridad que proporciona la acción de alerta. Cuando la alerta se recupera, una segunda ejecución mueve la incidencia al estado de cierre configurado.

La integración es un **comando de alerta**, no un plugin de monitorización. Pandora FMS la invoca desde una acción de alerta; no lee agentes ni módulos por sí misma. Guarda el identificador de la incidencia de Jira en un fichero local asociado al módulo de Pandora FMS, de modo que la ejecución de recuperación encuentra la incidencia creada por el disparo.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Jira Server o Jira Cloud con la API REST v2 accesible | `Necesario` | El script llama a `/rest/api/2/issue/` y `/rest/api/2/issue/<id>/transitions` |
| Usuario de Jira con permiso para crear incidencias y aplicar transiciones | `Necesario` | El script se autentica con HTTP Basic |
| `curl` en el servidor de Pandora FMS | `Necesario` | Todas las peticiones a Jira usan `curl` |
| Permiso de escritura en `/usr/share/pandora_server/jira_ticket/` | `Necesario` | El identificador de la incidencia se guarda allí |
| Jira Cloud API v3 y tokens de API con alcance | `No soportado` | El script usa los nombres de campo de la v2 y autenticación básica |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un proyecto de Jira** y la clave del proyecto, el nombre del tipo de incidencia, el nombre de la prioridad y, opcionalmente, el nombre del nivel de seguridad.
2. **Un usuario de Jira** que pueda crear incidencias y aplicar la transición de recuperación en ese proyecto.
3. **El usuario y la contraseña o el token de API de Jira**.
4. **Acceso de red** desde el servidor de Pandora FMS a la instancia de Jira.
5. **Un comando y una acción de alerta de Pandora FMS** que invoquen el script.

### Instalar la integración

Copia `jira_ticket.sh` al servidor de Pandora FMS, por ejemplo en `/usr/share/pandora_server/util/plugin/`, y dale permiso de ejecución:

```bash
chmod +x /usr/share/pandora_server/util/plugin/jira_ticket.sh
```

Crea el directorio donde se guardan los identificadores de incidencia y da permiso de escritura al usuario de Pandora FMS:

```bash
mkdir -p /usr/share/pandora_server/jira_ticket
chmod 755 /usr/share/pandora_server/jira_ticket
```

## Configurar

El script recibe la conexión de Jira y los campos de la incidencia:

```bash
jira_ticket.sh -c <SERVIDOR_JIRA> -u <USUARIO> -k <CONTRASEÑA_O_TOKEN> -t <PROYECTO> \
  -d "<RESUMEN>" -p "<DESCRIPCIÓN>" -a "<ASIGNADO>" -g "<TIPO_INCIDENCIA>" \
  -i "<PRIORIDAD>" -s "<SEGURIDAD>" -m <ID_MODULO>
```

| Opción | Obligatoria | Descripción |
| --- | --- | --- |
| `-c` | Sí | URL del servidor de Jira, por ejemplo `https://jira.example.com`. |
| `-u` | Sí | Usuario de Jira. |
| `-k` | Sí | Contraseña o token de API de Jira. |
| `-t` | Sí | Clave del proyecto. |
| `-d` | Sí | Resumen de la incidencia. |
| `-p` | Sí | Descripción de la incidencia. |
| `-a` | Sí | Usuario asignado. |
| `-g` | Sí | Nombre del tipo de incidencia, por ejemplo `Incident`. |
| `-i` | Sí | Nombre de la prioridad, por ejemplo `High`. |
| `-s` | Sí | Nombre del nivel de seguridad. |
| `-m` | Sí | Identificador del módulo de Pandora FMS. El script muestra la ayuda si está vacío. |
| `-o` | No | Valor para el campo personalizado fijo `customfield_13401`. |
| `-M` | No | `validate` ejecuta la ruta de recuperación; cualquier otro valor crea una incidencia. |

### Crear el comando y la acción de alerta

Crea un comando de alerta en **Alertas → Comandos** con los datos fijos de conexión y los campos que vienen de la alerta:

```text
/usr/share/pandora_server/util/plugin/jira_ticket.sh -c https://jira.example.com -u <USUARIO> -k <TOKEN> -t <PROYECTO> -d "_field1_" -p "_field2_" -a <ASIGNADO> -g <TIPO_INCIDENCIA> -i <PRIORIDAD> -s <SEGURIDAD> -m _field3_
```

Usa las macros de alerta que ofrezca el editor del comando para `_field1_`, `_field2_` y `_field3_` (resumen, descripción e identificador del módulo). La acción de recuperación usa el mismo comando con `-M validate`.

El script lee el último identificador de incidencia de `/usr/share/pandora_server/jira_ticket/<id_modulo>.txt` y envía la transición fija `111`. Cambia el identificador de la transición en el script si el flujo de trabajo de Jira usa otra.

## Verificar

Crea una incidencia de prueba a mano:

```bash
/usr/share/pandora_server/util/plugin/jira_ticket.sh -c https://jira.example.com -u <USUARIO> -k <TOKEN> \
  -t <PROYECTO> -d "Prueba de Pandora FMS" -p "Prueba manual" -a <ASIGNADO> \
  -g Incident -i High -s <SEGURIDAD> -m 12345
```

Una creación correcta escribe el identificador de la incidencia en `/usr/share/pandora_server/jira_ticket/12345.txt`. Comprueba que la incidencia aparece en Jira y que el fichero contiene el identificador devuelto por la API.

Para la ruta de recuperación, ejecuta el mismo comando con `-M validate` y comprueba que la incidencia pasa al estado esperado.

## Entender la integración

- **Una incidencia por disparo.** El script no busca una incidencia existente; crea una nueva cada vez que se ejecuta sin `-M validate`.
- **El identificador del módulo es la clave de correlación.** El fichero se llama `<id_modulo>.txt`, así que la acción de recuperación debe usar el mismo identificador de módulo que el disparo.
- **La transición de recuperación es fija.** El script envía `{"transition":{"id":"111"}}`. Un flujo de trabajo que no exponga la transición `111` devuelve un error.
- **El fichero local se elimina después de la transición.** La comprobación actual asigna `Completed` en lugar de compararlo, así que el fichero se elimina aunque la incidencia no esté en ese estado.
- **El campo opcional es fijo.** `-o` escribe en `customfield_13401`; cambia el identificador del campo para tu instancia de Jira.

## Resolución de problemas

- **El script muestra la ayuda** — `-m` está vacío. El identificador del módulo es obligatorio incluso para una prueba manual.
- **HTTP 401 o 403** — el usuario, la contraseña o el token son incorrectos, o el usuario no puede crear incidencias en el proyecto.
- **HTTP 400 con errores de campo** — la clave del proyecto, el tipo de incidencia, la prioridad, el nivel de seguridad o el asignado no coinciden con la configuración de Jira. Revisa los nombres exactos en Jira.
- **La incidencia se crea pero no aparece el fichero** — `/usr/share/pandora_server/jira_ticket/` no existe o el usuario de Pandora FMS no tiene permiso de escritura.
- **La recuperación no mueve la incidencia** — la transición `111` no existe o no está disponible desde el estado actual. Cámbiala en el script.
- **Jira Cloud rechaza la autenticación** — el script usa autenticación básica y el campo `assignee.name` de la v2. Jira Cloud puede requerir un token de API y el campo `accountId`; adapta la petición.
- **El identificador de la incidencia está vacío** — el script analiza la respuesta JSON con `cut`; una forma de respuesta distinta rompe la extracción.

## Referencia

### Opciones de línea de comandos

| Opción | Descripción |
| --- | --- |
| `-c` | URL del servidor de Jira. |
| `-u` | Usuario de Jira. |
| `-k` | Contraseña o token de API. |
| `-t` | Clave del proyecto. |
| `-d` | Resumen. |
| `-p` | Descripción. |
| `-a` | Asignado. |
| `-g` | Tipo de incidencia. |
| `-i` | Prioridad. |
| `-s` | Nivel de seguridad. |
| `-o` | Valor del campo personalizado. |
| `-m` | Identificador del módulo de Pandora FMS. |
| `-M` | `validate` para la ruta de recuperación. |

### Ficheros y endpoints

| Elemento | Valor |
| --- | --- |
| Fichero del identificador | `/usr/share/pandora_server/jira_ticket/<id_modulo>.txt` |
| Crear incidencia | `POST /rest/api/2/issue/` |
| Transicionar incidencia | `POST /rest/api/2/issue/<id_incidencia>/transitions` |
| Leer estado | `GET /rest/api/2/issue/<id_incidencia>?fields=status` |
| Transición de recuperación | `111` (fija) |
| Campo personalizado opcional | `customfield_13401` (fijo) |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.jira` |
| Nombre en el Marketplace | Integración con Jira |
| Paquete | `jira_ticket.sh` |
| Tipo | Integración, comando de alerta |
| Ejecutable | `jira_ticket.sh` |
| Licencia | Descarga gratuita |
