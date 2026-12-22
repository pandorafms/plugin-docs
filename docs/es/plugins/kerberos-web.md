# Pandora Kerberos Web

*Última actualización del artículo: 2026-12-22.*

## Qué hace

El plugin Pandora Kerberos Web realiza comprobaciones HTTP y HTTPS sobre URLs
protegidas con autenticación Kerberos (SPNEGO/Negotiate). En cada ejecución
obtiene credenciales Kerberos, solicita la URL de destino y devuelve un valor al
módulo de plugin de Pandora FMS: disponibilidad, tiempo de respuesta, código de
estado HTTP o cuerpo de la respuesta.

Es un **plugin de servidor** estándar. El servidor de Pandora FMS lo ejecuta
para cada módulo de plugin y cada módulo devuelve un único valor que Pandora FMS
almacena como dato del módulo. El mismo plugin puede alimentar varios módulos y
agentes; cada módulo tiene su propia URL y su propia configuración Kerberos.

El plugin no crea agentes ni módulos automáticamente. Al registrarlo se
proporcionan tres componentes de módulo listos para usar: disponibilidad,
tiempo de respuesta y estado HTTP.

## Preparación

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| `curl` compilado con soporte GSS-API, Kerberos y SPNEGO | `Requerido` | El plugin ejecuta `curl --negotiate -u :`; verificado con curl 8.12.1 |
| Comando `kinit` disponible en el host que ejecuta el plugin | `Requerido` cuando se usa un keytab | El plugin ejecuta `kinit -kt <keytab> <principal>` |
| Credenciales Kerberos para el servicio protegido | `Requerido` | Se aportan mediante un keytab y un principal, una caché de credenciales existente o la caché heredada del entorno |
| Una configuración `krb5.conf`, o la configuración Kerberos del sistema, y acceso de red al KDC y a la URL de destino | `Requerido` | La autenticación Kerberos y las peticiones HTTP necesitan tanto el KDC como el endpoint de destino |
| Un servidor de Pandora FMS con PluginServer habilitado | `Requerido` | El addon es un plugin de servidor estándar |
| Pandora FMS 8.0NG.806 en Rocky Linux 10.2 x86-64 con curl 8.12.1, MIT Kerberos y Apache `mod_auth_gssapi` 1.6.5 | `Probado` | Se verificaron el registro del paquete, las comprobaciones manuales, la ejecución por PluginServer y las comprobaciones en paralelo contra un endpoint protegido con Kerberos |
| Otras versiones de Pandora FMS, sistemas operativos, arquitecturas, compilaciones de curl e implementaciones de Kerberos | `Sin validar` | No existe un registro de validación para esas combinaciones |

### Requisitos

1. **`curl`** instalado y disponible en `PATH`, compilado con soporte GSS-API,
   Kerberos y SPNEGO.
2. **`kinit`** instalado y disponible en `PATH` cuando se usa un keytab.
3. **Credenciales Kerberos** para el servicio monitorizado:
   - un archivo keytab y el principal Kerberos asociado, o
   - una caché de credenciales existente, o
   - una caché de credenciales ya presente en el entorno del usuario que
     ejecuta el plugin.
4. **Una configuración Kerberos** que resuelva el realm y el KDC, ya sea la del
   sistema o una ruta indicada con la opción del plugin.
5. **Acceso de red** desde el servidor de Pandora FMS al KDC y a la URL de
   destino, además de un nombre DNS y un principal de servicio que coincidan con
   el host de la URL. Utilice el nombre de host de la URL que coincida con el
   principal de servicio, como `https://<TARGET_HOST>/<PROTECTED_PATH>`.
6. **Permisos en Pandora FMS** para registrar plugins y crear módulos de plugin.
7. Utilice **rutas absolutas** para el keytab, la caché de credenciales y los
   archivos de configuración Kerberos: el servidor de plugins se ejecuta desde
   `/tmp`.

### Instalar el addon

El paquete distribuido es `pandorafms.kerberos_plugin.pspz2`. Contiene el
ejecutable `pandorafms.kerberos` y la definición del plugin con 13 macros y tres
componentes de módulo.

Suba el paquete en la consola de Pandora FMS:

1. Abra **Servers → Plugins → Register Plugin**.
2. Seleccione el paquete `.pspz2` y pulse **Upload file**.

![Formulario de carga para registrar el plugin](../assets/images/plugins/kerberos/plugin-registration.png)

La consola extrae y registra automáticamente el ejecutable, el plugin, sus
macros y sus componentes de módulo.

## Configuración

### Registrar el plugin

Tras subir el paquete, compruebe la definición registrada:

1. Abra **Servers → Plugins**. La lista muestra **Pandora Kerberos Web** como
   plugin **Standard**, con el comando `pandorafms.kerberos` instalado.

   ![Plugin registrado en la lista de plugins](../assets/images/plugins/kerberos/plugin-list.png)

2. Abra la definición del plugin. Muestra el nombre **Pandora Kerberos Web**, la
   versión del paquete y un **Max. timeout** de 20 segundos. La cadena de
   parámetros pasa cada macro al ejecutable:

   ```text
   --url _field1_ --principal _field2_ --keytab _field3_ --ccache _field4_ --output _field5_ --expected-status _field6_ --check-string _field7_ --timeout _field8_ --verify-ssl _field9_ --proxy _field10_ --method _field11_ --krb5-config _field12_ --service-name _field13_
   ```

   ![Definición del plugin con comando, cadena de parámetros y macros](../assets/images/plugins/kerberos/plugin-definition.png)

La definición incluye las 13 macros descritas en
[Macros de consola](#macros-de-consola) y los tres componentes de módulo
descritos en [Componentes de módulo](#componentes-de-modulo).

### Crear los módulos de plugin

Cree un módulo por cada URL y modo de comprobación:

1. Abra la pestaña **Modules** del agente de destino y pulse **Create module**.
2. Seleccione **Plugin module** como tipo de módulo y pulse **Create**.

   ![Diálogo Create module con Plugin module seleccionado](../assets/images/plugins/kerberos/create-module.png)

3. En la pestaña **Basic** del módulo, seleccione el plugin **Pandora Kerberos
   Web** y elija el tipo de módulo:
   - **Generic boolean (`generic_proc`)** para disponibilidad (salida `status`).
   - **Generic numeric** para tiempo de respuesta (`time`) o código de estado
     HTTP (`http_code`).

   También puede crear los módulos a partir de los componentes predefinidos
   **Web check Kerberos status**, **Web check Kerberos response time** y
   **Web check Kerberos HTTP status**, que rellenan previamente el modo de
   salida correspondiente.

   ![Configuración básica del módulo de plugin con Pandora Kerberos Web](../assets/images/plugins/kerberos/module-basic.png)

4. Rellene las macros del plugin. La configuración mínima necesita `_field1_`
   (URL) y bien `_field2_` con `_field3_` (principal y keytab), o bien `_field4_`
   (caché de credenciales).

   ![Macros del módulo: URL, principal, keytab, caché, salida y estado](../assets/images/plugins/kerberos/module-macros-1.png)

   ![Macros del módulo: timeout, verificación TLS, proxy, método, krb5.conf y nombre de servicio](../assets/images/plugins/kerberos/module-macros-2.png)

Cada módulo guarda sus propios valores de macro, de modo que un agente puede
monitorizar varias URLs protegidas o la misma URL con distintos modos de salida.
Deje vacías las macros opcionales que no se apliquen; el plugin usa sus valores
por defecto.

### Credenciales y transporte

- **Keytab y principal.** Cuando `_field3_` (keytab) tiene valor, `_field2_`
  (principal) es obligatoria. En cada ejecución se obtiene un ticket con `kinit`
  en una caché de credenciales temporal aislada, de modo que las ejecuciones
  concurrentes de módulos no comparten ni sobrescriben tickets. La caché
  temporal se elimina al terminar la comprobación.
- **Caché de credenciales existente.** Indique `_field4_` en lugar de un keytab.
  El plugin no renueva la caché; renuévela externamente antes de que caduque.
  Se respeta el prefijo de tipo de caché como `FILE:`, `DIR:` o `KEYRING:`; si
  no se indica prefijo, se asume `FILE:`.
- **Credenciales del entorno.** Si no se configura keytab ni caché, el plugin
  usa la caché de credenciales Kerberos heredada del entorno del servidor de
  Pandora FMS.
- **Exclusión mutua.** No configure keytab y caché de credenciales en el mismo
  módulo; la ejecución falla con un error de configuración.
- **Permisos de archivo.** Restrinja el archivo keytab al usuario que ejecuta el
  servidor de plugins de Pandora FMS (por ejemplo `chmod 600`). Trate el acceso
  al keytab y a la configuración de macros del plugin como acceso a la identidad
  Kerberos.
- **Verificación TLS.** `_field9_` está activada por defecto (`1`) y valida el
  certificado y el nombre de host del servidor. Desactívela (`0`) solo en
  entornos de prueba controlados.
- **Validación de URL.** La URL debe ser `http://` o `https://`, incluir un host
  y no contener credenciales incrustadas, espacios ni caracteres de control.
- **Redirecciones.** Solo se aceptan URLs HTTP y HTTPS. Una URL HTTPS inicial no
  se redirige a HTTP; una URL HTTP inicial puede redirigirse a HTTP o HTTPS.

## Verificación

### Ejecución manual

Ejecute el binario en el servidor de Pandora FMS para comprobar el acceso
Kerberos antes de crear o depurar módulos. Use marcadores para el destino y las
rutas de credenciales:

```bash
./pandorafms.kerberos --version

./pandorafms.kerberos \
  --url 'https://<TARGET_HOST>/<PROTECTED_PATH>' \
  --principal '<PRINCIPAL>@<REALM>' \
  --keytab '<PATH_TO_KEYTAB>' \
  --krb5-config '<PATH_TO_KRB5_CONF>' \
  --output status
```

- `--version` imprime `pandorafms.kerberos 1.0`.
- `--output status` imprime `1` si la petición tiene éxito y `0` si falla.
- `--output time` imprime el tiempo total de la petición en segundos con tres
  decimales, o `-1` en caso de fallo.
- `--output http_code` imprime el código de estado HTTP, o `0` si no se obtiene
  respuesta HTTP.
- `--output body` imprime el cuerpo de la respuesta, o `ERROR` en caso de fallo,
  incluido un cuerpo vacío.

También puede probar otras opciones desde la línea de comandos:

```bash
./pandorafms.kerberos \
  --url 'https://<TARGET_HOST>/<PROTECTED_PATH>' \
  --ccache 'FILE:<PATH_TO_CCACHE>' \
  --output status \
  --check-string 'OK' \
  --expected-status 200-299 \
  --timeout 10 \
  --verify-ssl 1
```

Los diagnósticos se escriben en la salida de error estándar. Los fallos de
ejecución terminan con estado `0` e imprimen el valor de fallo del modo de
salida seleccionado, de forma que el módulo registra ese valor. Los errores de
configuración terminan con estado `2` y no imprimen ningún valor de módulo.

### Verificar en Pandora FMS

Una vez creados y ejecutados los módulos de plugin, abra la vista principal del
agente. El resumen muestra el estado del agente y el resumen de módulos:

![Vista principal del agente con los módulos Kerberos](../assets/images/plugins/kerberos/agent-summary.png)

Desplácese hasta la tabla de módulos para confirmar los valores de los tres
componentes:

![Tabla de módulos del agente con datos de la URL protegida con Kerberos](../assets/images/plugins/kerberos/agent-modules.png)

El resultado esperado es:

- **Availability** (`Web check Kerberos status`): `1`, estado normal.
- **HTTP status** (`Web check Kerberos HTTP status`): código HTTP esperado, por
  ejemplo `200`.
- **Response time** (`Web check Kerberos response time`): tiempo de respuesta
  en segundos, por ejemplo `0.4 s`.

Use **Force checks** en la vista principal del agente para ejecutar los módulos
de inmediato, o espere al intervalo del módulo.

## Entender los resultados

### Modos de salida

La opción `--output`, o la macro `_field5_`, selecciona el valor que devuelve el
plugin:

| Modo de salida | Éxito | Fallo |
| --- | --- | --- |
| `status` | `1` | `0` |
| `time` | Tiempo de respuesta en segundos con tres decimales | `-1` |
| `http_code` | Código de estado HTTP | `0` |
| `body` | Cuerpo de la respuesta | `ERROR` |

Una comprobación tiene éxito cuando se cumplen todas estas condiciones:

1. `kinit` y `curl` terminan sin errores.
2. Se recibe una respuesta HTTP y su código de estado está dentro de
   `--expected-status`.
3. Si `--check-string` está configurado, la expresión regular sin distinción de
   mayúsculas coincide con el cuerpo de la respuesta.

Detalles por modo:

- **`status`** está pensado para módulos booleanos (`generic_proc`): `1` es
  normal y `0` es crítico.
- **`time`** es un módulo numérico en segundos. Configure umbrales en Pandora FMS
  si un valor de fallo (`-1`) o una respuesta lenta deben cambiar el estado del
  módulo.
- **`http_code`** devuelve el código HTTP real siempre que `curl` obtiene una
  respuesta, aunque el código esté fuera de `--expected-status`; la discrepancia
  se informa en la salida de error estándar. Si `--check-string` está configurado
  y no coincide, el valor es `0`.
- **`body`** devuelve el cuerpo de la respuesta solo cuando la comprobación tiene
  éxito. Se leen como máximo 2 MiB del cuerpo; la decodificación sustituye las
  secuencias UTF-8 no válidas. Un cuerpo vacío devuelve `ERROR`.
- **`check-string`** no distingue mayúsculas y se aplica a todos los modos de
  salida. No puede combinarse con `--method HEAD`.

### Comportamiento de Kerberos y timeout

- Con un keytab, el plugin ejecuta `kinit` y usa una caché de credenciales
  temporal aislada solo para la ejecución actual.
- Con una caché de credenciales, el plugin establece `KRB5CCNAME` para
  autenticarse sin `kinit` y deja la renovación del ticket al operador.
- `--timeout` (10 segundos por defecto) es un único presupuesto compartido por
  `kinit` y `curl`. El tiempo de conexión se limita a 10 segundos y al
  presupuesto restante. Los valores deben ser finitos y de al menos `0.1`.
- La definición del plugin establece un tiempo de espera máximo de 20 segundos.
  PluginServer de Pandora FMS también limita la ejecución con su ajuste
  `plugin_timeout`; mantenga `--timeout` por debajo del límite del servidor.
- Cada ejecución es independiente y elimina sus archivos temporales.

## Operación y resolución de problemas

### Operación

- Para obtener diagnósticos, ejecute el binario manualmente con `--verbose` para
  escribir en la salida de error estándar los comandos ejecutados y los
  diagnósticos. Esa salida incluye la URL y el proxy; evite compartir la salida
  detallada innecesariamente.
- Use `--curl-bin` y `--kinit-bin` cuando los binarios necesarios no estén en la
  ruta de búsqueda por defecto.
- Use `--service-name` cuando el principal de servicio Kerberos no utilice el
  nombre de servicio `HTTP` por defecto. El host de la URL debe seguir
  coincidiendo con el nombre de host del principal de servicio.
- Para un proxy HTTP, configure `--proxy` (macro `_field10_`).
- Mantenga **Verify SSL certificate** activado (`1`) salvo que el destino use un
  certificado autofirmado en un entorno controlado.
- Los módulos devuelven un único valor. Use varios módulos para varias URLs o
  modos de salida; no intente combinar varias comprobaciones en un solo módulo.

### Limitaciones conocidas

- La definición estándar del plugin pasa los valores de las macros en la línea
  de comandos. Evite espacios y metacaracteres de shell en los valores de las
  macros. En particular, use expresiones `check-string` que no necesiten
  espacios.
- Las URLs no pueden contener espacios, caracteres de control ni credenciales
  incrustadas.
- `--method HEAD` no puede combinarse con `--output body` ni con
  `--check-string`.
- La salida `body` y `check-string` inspeccionan como máximo los primeros 2 MiB
  del cuerpo de la respuesta.
- Se selecciona un único método HTTP por módulo. No se envían cuerpos de
  petición.
- El plugin no gestiona la renovación de tickets de una caché de credenciales
  existente.

### Resolución de problemas

| Síntoma | Comprobación |
| --- | --- |
| Valor `0`, `-1`, `0` o `ERROR` con `kinit failed with exit code ...` en la salida de error estándar | Revise el principal, la ruta y los permisos del keytab, `krb5.conf`, la accesibilidad del KDC y la desviación horaria del sistema. |
| `kinit executable not found` | Instale las utilidades cliente de Kerberos y haga que `kinit` esté disponible en `PATH`, o configure `--kinit-bin`. |
| `curl executable not found` | Instale `curl` o configure `--curl-bin`. Verifique que `curl -V` muestra soporte GSS-API, Kerberos y SPNEGO. |
| HTTP `401` o `403`, o un estado HTTP fuera del rango esperado | Falló la negociación Kerberos o el principal de servicio no coincide con el host de la URL. Confirme el keytab/principal o la caché de credenciales, el nombre de host de la URL y `--service-name`. |
| El error contiene `curl timed out (exit code 28)` | Aumente `--timeout` y asegúrese de que el ajuste `plugin_timeout` de Pandora FMS sea mayor que el timeout del módulo. Compruebe la conectividad de red y del proxy. |
| El error contiene `response body did not match check-string` | Verifique la expresión regular (sin distinción de mayúsculas), el cuerpo de la respuesta y el límite de 2 MiB. Recuerde que `check-string` no puede usarse con `HEAD`. |
| El error contiene `response body is empty` con `--output body` | El endpoint devolvió un cuerpo vacío. Use `status` o `http_code`, o elija una URL con contenido. |
| El error contiene `configuration error:` y la ejecución termina con estado 2 | Corrija la configuración del plugin: un keytab requiere principal, keytab y caché son excluyentes, la expresión regular debe compilar, los valores de timeout/estado esperado/método/TLS deben ser válidos, o `HEAD` entra en conflicto con body/check-string. |
| Error de certificado TLS | Valide la cadena de certificados y el nombre de host, o use un certificado de confianza. Use `--verify-ssl 0` solo en pruebas controladas. Se rechaza una redirección de HTTPS a HTTP. |
| El módulo muestra un error o ningún valor | El plugin no produjo ningún valor, normalmente por un error de configuración o porque el servidor lo detuvo al agotar el timeout. Revise la definición del plugin, las macros y el log del servidor de Pandora FMS. |

## Referencia

### Macros de consola

Estas macros están definidas por la definición distribuida del plugin y se
muestran al crear un módulo de plugin. Todas las macros tienen `hide = 0`.

| Campo | Opción | Obligatoria | Valor por defecto | Descripción |
| --- | --- | --- | --- | --- |
| `_field1_` | `--url` | Sí | — | URL HTTP o HTTPS que se va a comprobar, incluidos esquema y host. |
| `_field2_` | `--principal` | Obligatoria con `_field3_` | — | Principal Kerberos usado por `kinit`, por ejemplo `<PRINCIPAL>@<REALM>`. |
| `_field3_` | `--keytab` | No | — | Ruta absoluta al archivo keytab de Kerberos. Requiere `_field2_`; excluyente con `_field4_`. |
| `_field4_` | `--ccache` | No | — | Caché de credenciales Kerberos existente, por ejemplo `FILE:/tmp/krb5cc_pandora`. Excluyente con `_field3_`. |
| `_field5_` | `--output` | No | `status` | Modo de salida: `status`, `time`, `http_code` o `body`. |
| `_field6_` | `--expected-status` | No | `200-299` | Códigos y rangos de estado HTTP separados por comas que se consideran correctos, por ejemplo `200-299,204`. |
| `_field7_` | `--check-string` | No | — | Expresión regular sin distinción de mayúsculas que debe coincidir con el cuerpo de la respuesta. |
| `_field8_` | `--timeout` | No | `10` | Presupuesto total de timeout en segundos para `kinit` y `curl`; valor finito de al menos `0.1`. |
| `_field9_` | `--verify-ssl` | No | `1` | Verificar certificado y nombre de host TLS: `1`/`0`, `true`/`false`, `yes`/`no`. |
| `_field10_` | `--proxy` | No | — | URL del proxy HTTP pasada a `curl`. |
| `_field11_` | `--method` | No | `GET` | Método HTTP: `GET`, `HEAD`, `POST`, `PUT`, `DELETE`, `PATCH` u `OPTIONS`. |
| `_field12_` | `--krb5-config` | No | — | Ruta absoluta a un `krb5.conf` personalizado; establece `KRB5_CONFIG`. |
| `_field13_` | `--service-name` | No | — | Nombre de servicio Kerberos para el SPN cuando no es el `HTTP` por defecto. |

### Opciones de línea de comandos

| Opción | Valor por defecto | Descripción |
| --- | --- | --- |
| `--url` | — (obligatoria) | URL HTTP o HTTPS. Rechaza espacios, caracteres de control y credenciales incrustadas. |
| `--principal` | vacío | Principal Kerberos. Obligatorio cuando se configura `--keytab`. |
| `--keytab` | vacío | Ruta a un keytab de Kerberos. Requiere `--principal`; entra en conflicto con `--ccache`. |
| `--ccache` | vacío | Caché de credenciales existente. Se respeta el prefijo de tipo de caché; si falta, se añade `FILE:`. Entra en conflicto con `--keytab`. |
| `--krb5-config` | vacío | Ruta a `krb5.conf`; se exporta como `KRB5_CONFIG`. |
| `--output` | `status` | Modo de salida: `status`, `time`, `http_code` o `body`. |
| `--expected-status` | `200-299` | Códigos y rangos de estado separados por comas considerados correctos. Cada rango debe ser positivo y el inicio no puede superar el fin. |
| `--check-string` | vacío | Expresión regular sin distinción de mayúsculas que debe coincidir en el cuerpo de la respuesta. |
| `--timeout` | `10` | Timeout finito en segundos, de al menos `0.1`, compartido por `kinit` y `curl`. |
| `--verify-ssl` | `1` | Verificación TLS booleana: `1`/`0`, `true`/`false`, `yes`/`no`. |
| `--proxy` | vacío | URL de proxy pasada a `curl` con `-x`. |
| `--method` | `GET` | Método HTTP: `GET`, `HEAD`, `POST`, `PUT`, `DELETE`, `PATCH` u `OPTIONS`. |
| `--service-name` | vacío | Nombre de servicio Kerberos pasado a `curl`; curl usa `HTTP` por defecto. |
| `--curl-bin` | `curl` | Ruta o nombre del ejecutable curl. |
| `--kinit-bin` | `kinit` | Ruta o nombre del ejecutable kinit. |
| `--verbose` | desactivado | Escribe en la salida de error estándar los comandos ejecutados y los diagnósticos. |
| `--version` | — | Imprime `pandorafms.kerberos 1.0`. |

### Componentes de módulo

El registro crea estos componentes para módulos de plugin. Cada componente usa
tipo de módulo **Plugin module**, intervalo de 300 segundos y timeout máximo de
20 segundos.

| Componente | Tipo de módulo | Modo de salida | Valor de éxito | Valor de fallo |
| --- | --- | --- | --- | --- |
| `Web check Kerberos status` | `generic_proc` | `status` | `1` | `0` |
| `Web check Kerberos response time` | `generic_data` | `time` | Segundos con tres decimales | `-1` |
| `Web check Kerberos HTTP status` | `generic_data` | `http_code` | Código de estado HTTP | `0` |

### Identidad del paquete

| Campo | Valor |
| --- | --- |
| Nombre del plugin | Pandora Kerberos Web |
| Versión de la definición del plugin | `1.0` |
| Paquete distribuido | `pandorafms.kerberos_plugin.pspz2` |
| Ejecutable | `pandorafms.kerberos` |
| Tipo de plugin | Standard (plugin de servidor) |
| Timeout máximo | 20 segundos |
| Macros de consola | 13 |
| Componentes de módulo | 3 |
