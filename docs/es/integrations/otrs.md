# Integración con OTRS

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

La integración con OTRS conecta las alertas de Pandora FMS con OTRS a través del servicio web `GenericTicketConnector`. Crea una incidencia cuando se dispara una alerta y actualiza la misma incidencia cuando la alerta cambia o se recupera, usando el identificador de incidencia guardado para el módulo de Pandora FMS.

La integración es un **comando de alerta**, no un plugin de monitorización. Pandora FMS la invoca desde una acción de alerta, y la acción proporciona el cliente, la cola, el título, el cuerpo, la prioridad, el estado y el resto de campos de la incidencia. El script admite las operaciones `TicketCreate` y `TicketUpdate` del servicio web de OTRS.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| OTRS o Znuny con el servicio web `GenericTicketConnector` habilitado | `Necesario` | El script envía peticiones SOAP al GenericTicketConnector |
| Agente de OTRS con permiso para crear y actualizar incidencias | `Necesario` | El script se autentica con `--UserLogin` y `--Password` |
| Perl `SOAP::Lite`, `DBI`, `Encode` y `Getopt::Long` | `Necesario` | El script importa esos módulos |
| Acceso de red al servicio web de OTRS | `Necesario` | El endpoint SOAP debe ser accesible desde el servidor de Pandora FMS |
| Acceso a la base de datos de Pandora FMS para `--StoreID` | `Necesario` cuando se guarda el número de incidencia | El script lee `pandora_server.conf` y actualiza el módulo |
| OTRS 7/8 y versiones actuales de Znuny | `No validado` | No existe un registro de validación por versión |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Una instancia de OTRS o Znuny** con el servicio web `GenericTicketConnector` habilitado.
2. **Un usuario agente de OTRS** que pueda crear y actualizar incidencias en la cola de destino.
3. **El usuario cliente y el nombre de la cola** que usan las incidencias.
4. **Los módulos Perl** indicados arriba en el servidor de Pandora FMS.
5. **Acceso de red** desde el servidor de Pandora FMS al servicio web de OTRS.
6. **Para `--StoreID`**, la ruta de `pandora_server.conf` y permiso para actualizar la base de datos de Pandora FMS.

### Instalar la integración

Copia `pandora_otrs_ticket` al servidor de Pandora FMS, por ejemplo en `/usr/share/pandora_server/util/plugin/`, y dale permiso de ejecución. Instala las dependencias Perl desde los paquetes de la distribución o desde CPAN.

El paquete incluye también `GenericTicketConnector.yml`, la definición del servicio web que usa OTRS. Impórtala en OTRS si el servicio `GenericTicketConnector` no está ya configurado.

## Configurar

El script tiene dos operaciones. La operación por defecto es `TicketCreate`:

```bash
pandora_otrs_ticket --Server <SERVIDOR_OTRS> --Ssl \
  --UserLogin <AGENTE> --Password <CONTRASEÑA> \
  --CustomerUser <CLIENTE> --Queue <COLA> \
  --Title "<TÍTULO>" --Body "<CUERPO>" \
  --Type "<TIPO>" --Priority "<PRIORIDAD>" \
  [--StoreID <ID_MODULO> --PandoraConf /etc/pandora/pandora_server.conf]
```

Para actualizar una incidencia:

```bash
pandora_otrs_ticket --Operation TicketUpdate \
  --TicketNumber <NUMERO_INCIDENCIA> \
  --Server <SERVIDOR_OTRS> --Ssl \
  --UserLogin <AGENTE> --Password <CONTRASEÑA> \
  --Subject "<ASUNTO>" --Body "<CUERPO>" --State "<ESTADO>"
```

| Opción | Obligatoria | Descripción |
| --- | --- | --- |
| `--Operation` | No | `TicketCreate` (por defecto) o `TicketUpdate`. |
| `--Url` | Una forma de conexión | URL completa del GenericTicketConnector. |
| `--Server` | Una forma de conexión | Dirección del servidor OTRS. El script construye la URL. |
| `--Ssl` | No | Usa HTTPS con `--Server`. |
| `--NameSpace` | No | Espacio de nombres SOAP, por defecto `http://www.otrs.org/TicketConnector/`. |
| `--UserLogin` | Sí | Usuario agente de OTRS. |
| `--Password` | Sí | Contraseña del agente de OTRS. |
| `--CustomerUser` | Sí para crear | Nombre del usuario cliente. |
| `--Queue` | Sí para crear | Nombre de la cola. |
| `--Owner` | No | Propietario de la incidencia; por defecto, el usuario agente. |
| `--Title` | No | Título de la incidencia; por defecto `New ticket`. |
| `--Subject` | No | Asunto del artículo; por defecto el título o `Update`. |
| `--Body` | No | Cuerpo del artículo. |
| `--ContentType` | No | Tipo de contenido del artículo, por defecto `text/plain; charset=utf8`. |
| `--Type` | No | Tipo de incidencia. |
| `--Priority` | No | Prioridad; por defecto `3 normal` al crear. |
| `--State` | No | Estado; por defecto `new` al crear. |
| `--PendingTime` | No | Tiempo pendiente en minutos. |
| `--Service` | No | Nombre del servicio; obligatorio con `--SLA`. |
| `--SLA` | No | Nombre del SLA. |
| `--TimeUnit` | No | Unidad de tiempo, por defecto `0`. |
| `--DynamicField` | No | Par `campo=valor`; se puede repetir. |
| `--StoreID` | No | Identificador del módulo de Pandora FMS donde se guarda el número de incidencia. |
| `--PandoraConf` | Con `--StoreID` | Ruta de `pandora_server.conf`. |
| `--TicketID` | Para actualizar | Identificador de la incidencia. |
| `--TicketNumber` | Para actualizar | Número de la incidencia. |

### Crear el comando y la acción de alerta

Crea un comando de alerta en **Alertas → Comandos** con los datos de conexión y los campos que proporciona la alerta. Para crear, incluye el cliente y la cola y mapea el título, el cuerpo, el tipo, la prioridad y el estado a las macros de la alerta. Para la recuperación, usa `--Operation TicketUpdate`, `--TicketNumber` con el valor guardado y el estado de cierre.

## Verificar

Crea una incidencia de prueba:

```bash
pandora_otrs_ticket --Server <SERVIDOR_OTRS> --Ssl \
  --UserLogin <AGENTE> --Password '<CONTRASEÑA>' \
  --CustomerUser <CLIENTE> --Queue <COLA> \
  --Title "Prueba de Pandora FMS" --Body "Prueba manual desde Pandora FMS"
```

Una ejecución correcta imprime el número de incidencia devuelto por OTRS. Comprueba la incidencia en la interfaz de agente de OTRS.

Actualiza la incidencia:

```bash
pandora_otrs_ticket --Operation TicketUpdate \
  --TicketNumber <NUMERO_INCIDENCIA> \
  --Server <SERVIDOR_OTRS> --Ssl \
  --UserLogin <AGENTE> --Password '<CONTRASEÑA>' \
  --Subject "Recuperación de Pandora FMS" --Body "La alerta se ha recuperado" --State "closed successful"
```

## Entender la integración

- **Crear frente a actualizar.** Sin `--Operation`, el script crea una incidencia. `--Operation TicketUpdate` requiere `--TicketID` o `--TicketNumber`.
- **Correlación de incidencias.** `--StoreID` escribe el número de incidencia devuelto en el campo `Custom ID` del módulo de Pandora FMS. La acción de recuperación puede leer ese valor y pasarlo como `--TicketNumber`.
- **Campos dinámicos.** Repite `--DynamicField <campo>=<valor>` por cada campo; el campo debe existir en OTRS.
- **Espacio de nombres SOAP.** Si el servicio web de OTRS usa otro espacio de nombres, indica `--NameSpace`.
- **Sin reintentos.** Una llamada SOAP fallida devuelve un error; la acción de alerta decide si reintentar.

## Resolución de problemas

- **`Can't locate SOAP/Lite.pm`** — instala el módulo Perl SOAP::Lite.
- **HTTP 401 o error SOAP de autenticación** — el usuario agente o la contraseña son incorrectos, o el usuario no puede acceder a la cola.
- **Error SOAP sobre el cliente o la cola** — el usuario cliente o la cola no existen o no son válidos para el tipo de incidencia.
- **`--StoreID` no actualiza el módulo** — revisa la ruta de `pandora_server.conf`, las credenciales de la base de datos y el identificador del módulo.
- **La incidencia se crea pero la actualización falla** — el número de incidencia es incorrecto o el estado de destino no es alcanzable desde el estado actual.
- **El servicio web devuelve 404** — la URL construida con `--Server` no coincide con la ruta de instalación de OTRS. Usa `--Url` con la URL completa del GenericTicketConnector.
- **Campo dinámico desconocido** — el nombre del campo no existe en OTRS o no está disponible para el tipo de incidencia.

## Referencia

### Operaciones

| Operación | Identificadores obligatorios | Campos principales |
| --- | --- | --- |
| `TicketCreate` | Usuario cliente, cola | Título, asunto, cuerpo, tipo, prioridad, estado, servicio, SLA, campos dinámicos |
| `TicketUpdate` | `--TicketID` o `--TicketNumber` | Asunto, cuerpo, estado, prioridad, cola, propietario, campos dinámicos |

### Servicio web

| Elemento | Valor |
| --- | --- |
| Conector | `GenericTicketConnector` de OTRS |
| Espacio de nombres por defecto | `http://www.otrs.org/TicketConnector/` |
| URL por defecto con `--Server` | `http://<servidor>/otrs/nph-genericinterface.pl/Webservice/GenericTicketConnector` |
| URL con `--Server --Ssl` | `https://<servidor>/otrs/nph-genericinterface.pl/Webservice/GenericTicketConnector` |
| Definición incluida en el paquete | `GenericTicketConnector.yml` |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.otrs` |
| Nombre en el Marketplace | Integración con OTRS |
| Paquete | `Pandora_OTRS.zip` |
| Tipo | Integración, comando de alerta |
| Ejecutable | `pandora_otrs_ticket` |
| Licencia | Descarga gratuita |
