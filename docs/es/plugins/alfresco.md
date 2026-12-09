# Plugin de monitorización de Alfresco

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización de Alfresco lee un repositorio Alfresco a través de JMX y devuelve un módulo de Pandora FMS por cada atributo configurado. Cubre memoria de la JVM, carga del sistema, número de hilos, usuarios y grupos de autoridad, pool de conexiones, sesiones del repositorio, memoria de ejecución y tamaño de los almacenes de contenido.

El plugin es un **plugin de agente**: el agente de Pandora FMS del host de Alfresco ejecuta la comprobación Java, lee el XML de los módulos y actualiza los módulos de ese agente. El endpoint JMX puede ser local o remoto.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Alfresco con la interfaz JMX RMI habilitada | `Necesario` | La comprobación se conecta a la URL `service:jmx:rmi:///jndi/rmi://...` |
| Java en el host que ejecuta el agente | `Necesario` | El plugin es un JAR que se ejecuta con `java -jar` |
| Usuario y contraseña JMX con acceso de lectura | `Necesario` | Las líneas de configuración incluyen credenciales |
| `check_alfresco.jar` | `Empaquetado tal cual` | El JAR se compiló en 2016 y se migra sin cambios |
| Versiones actuales de Alfresco | `No validado` | No existe un registro de validación por versión |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Java** en el host que ejecuta el agente de Pandora FMS.
2. **Alfresco con JMX RMI habilitado** y accesible desde el host del agente.
3. **Un usuario y una contraseña JMX** con acceso de lectura.
4. **`check_alfresco.jar` y `pandora_alfresco.conf`** en el host del agente.
5. **El agente de Pandora FMS** instalado en el host de Alfresco.

### Instalar el plugin

Copia `check_alfresco.jar` y `pandora_alfresco.conf` al directorio de plugins del agente y da permiso de lectura al usuario del agente. El agente ejecuta el JAR; no se instala nada dentro de Alfresco.

## Configurar

El plugin se ejecuta con el fichero de configuración:

```bash
java -jar check_alfresco.jar -P pandora_alfresco.conf
```

Cada línea que no sea un comentario define un módulo:

```text
nombre;tipo;descripcion;url;usuario;contraseña;object_name;attribute_name;attribute_key;min_warning;max_warning;min_critical;max_critical;grupo;intervalo
```

Ejemplo:

```text
check_alfresco_HeapMemoryUsage_Used;generic_data;Heap usado;service:jmx:rmi:///jndi/rmi://'$HOSTADDRESS$':'$ARG1$'/alfresco/jmxrmi;usuario;contraseña;java.lang:type=Memory;HeapMemoryUsage;used;0;0;0;0;alfresco;1
check_alfresco_SystemLoadAverage;generic_data;Carga del sistema;service:jmx:rmi:///jndi/rmi://'$HOSTADDRESS$':'$ARG1$'/alfresco/jmxrmi;usuario;contraseña;java.lang:type=OperatingSystem;SystemLoadAverage;null;0;0;0;0;alfresco;1
check_alfresco_ThreadCount;generic_data;Hilos;service:jmx:rmi:///jndi/rmi://'$HOSTADDRESS$':'$ARG1$'/alfresco/jmxrmi;usuario;contraseña;java.lang:type=Threading;ThreadCount;null;0;0;0;0;alfresco;1
```

| Campo | Descripción |
| --- | --- |
| `nombre` | Nombre del módulo. |
| `tipo` | Tipo de módulo, normalmente `generic_data`. |
| `descripcion` | Descripción del módulo. |
| `url` | URL del servicio JMX. |
| `usuario` | Usuario JMX. |
| `contraseña` | Contraseña JMX. |
| `object_name` | Nombre del objeto JMX. |
| `attribute_name` | Atributo JMX. |
| `attribute_key` | Clave dentro de un atributo compuesto, o `null`. |
| `min_warning` / `max_warning` | Umbrales de aviso. |
| `min_critical` / `max_critical` | Umbrales críticos. |
| `grupo` | Grupo del módulo. |
| `intervalo` | Intervalo del módulo. |

El fichero por defecto incluye las métricas de JVM, autoridad, pool de conexiones, repositorio, runtime y almacenes de contenido. Sustituye `$HOSTADDRESS$` y `$ARG1$` por los valores que proporciona el agente o por valores fijos.

## Verificar

Ejecuta la comprobación a mano:

```bash
java -jar check_alfresco.jar -P pandora_alfresco.conf
```

Una ejecución correcta imprime un bloque `<module>` por línea. Si una línea falla, el módulo se omite o se devuelve con error; revisa la URL JMX, las credenciales y el nombre del objeto.

## Entender los resultados

- **Nombre del módulo:** el primer campo de la línea de configuración.
- **Valor:** el valor del atributo JMX, o el de la clave compuesta cuando se indica `attribute_key`.
- **Tipo:** el segundo campo, normalmente `generic_data`.
- **Umbrales y grupo:** los últimos campos de la línea.
- **Sin descubrimiento automático:** cada módulo procede de una línea de configuración.

El fichero por defecto cubre el uso de heap, la carga del sistema, el número de hilos, los usuarios y grupos de autoridad, las conexiones activas del pool, el contador de conexiones de Hibernate, las sesiones y usuarios del repositorio, la memoria de runtime y los tamaños de los almacenes de contenido y auditoría.

## Uso y resolución de problemas

- **No aparecen módulos** — Java no está disponible, el JAR no se puede leer o la ruta del fichero de configuración es incorrecta.
- **Conexión rechazada** — JMX RMI no está habilitado o la URL es incorrecta.
- **Fallo de autenticación** — el usuario o la contraseña JMX son incorrectos.
- **Una línea no devuelve módulo** — el nombre del objeto, el atributo o la clave no existen en la versión de Alfresco.
- **`Unsupported major.minor version`** — el JAR se compiló para un Java anterior. Es una limitación conocida de la versión empaquetada.
- **El agente no ejecuta el plugin** — revisa la línea `module_plugin` y los permisos del usuario del agente.

## Referencia

### Línea de configuración

```text
nombre;tipo;descripcion;url;usuario;contraseña;object_name;attribute_name;attribute_key;min_warning;max_warning;min_critical;max_critical;grupo;intervalo
```

### Objetos JMX por defecto

| Objeto | Atributo | Clave |
| --- | --- | --- |
| `java.lang:type=Memory` | `HeapMemoryUsage` | `used` |
| `java.lang:type=OperatingSystem` | `SystemLoadAverage` | `null` |
| `java.lang:type=Threading` | `ThreadCount` | `null` |
| `Alfresco:Name=Authority` | `NumberOfUsers` | `null` |
| `Alfresco:Name=Authority` | `NumberOfGroups` | `null` |
| `Alfresco:Name=ConnectionPool` | `NumActive` | `null` |
| `Alfresco:Name=Hibernate` | `ConnectCount` | `null` |
| `Alfresco:Name=RepoServerMgmt` | `TicketCountAll`, `UserCountAll` | `null` |
| `Alfresco:Name=Runtime` | `TotalMemory`, `FreeMemory`, `MaxMemory` | `null` |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.alfresco` |
| Nombre en el Marketplace | Monitorización de Alfresco |
| Paquete | `Pandora_alfresco.zip` |
| Tipo | Plugin de agente, XML de módulo |
| Ejecutable | `check_alfresco.jar` |
| Licencia | Descarga gratuita |
