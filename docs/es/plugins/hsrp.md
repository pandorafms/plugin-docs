# Plugin de monitorización HSRP

*Artículo actualizado por última vez: 2026-12-02.*

## Qué hace

El plugin de monitorización HSRP comprueba los grupos Hot Standby Router Protocol de un router Cisco por SNMP. Recorre los grupos HSRP, lee la IP virtual, las direcciones de los routers activo y standby y el estado del grupo, y devuelve un único código de estado.

El plugin es un **plugin de servidor**. Se ejecuta en el servidor de Pandora FMS, se conecta al router con una comunidad SNMP v2c e imprime un estado numérico. No crea un agente ni un módulo por sí mismo.

## Preparar

### Compatibilidad

| Ámbito | Estado | Evidencia |
| --- | --- | --- |
| Router Cisco con HSRP y la MIB HSRP habilitada | `Necesario` | El plugin lee `1.3.6.1.9.9.106.1.2.1.1` |
| SNMP v2c | `Necesario` | El script usa `snmpwalk` y `snmpget` con `-v 2c` |
| SNMP v3 | `No soportado` | El script no tiene opciones para SNMPv3 |
| Herramientas Net-SNMP (`snmpwalk`, `snmpget`) | `Necesario` | El script llama a ambas herramientas |
| Versiones actuales de IOS/IOS-XE | `No validado` | No existe un registro de validación por versión |
| Pandora FMS NG 784 y posteriores | `No validado` | No existe un registro de validación por versión |

### Requisitos

1. **Un router Cisco con HSRP** y la MIB HSRP habilitada.
2. **La comunidad SNMP v2c** con acceso de lectura.
3. **Las herramientas Net-SNMP** en el servidor de Pandora FMS.
4. **Acceso de red** al router por UDP `161`.

### Instalar el plugin

Copia `cisco_hsrp_plugin.sh` al directorio de plugins del servidor de Pandora FMS y dale permiso de ejecución:

```bash
cp cisco_hsrp_plugin.sh /usr/share/pandora_server/util/plugin/
chmod +x /usr/share/pandora_server/util/plugin/cisco_hsrp_plugin.sh
```

Regístralo en la consola o ejecútalo desde un comando de alerta o una tarea programada.

## Configurar

El script recibe siete argumentos posicionales:

```bash
cisco_hsrp_plugin.sh -H <ROUTER> -C <COMUNIDAD> -m <active|standby|state> <VALOR>
```

| Argumento | Descripción |
| --- | --- |
| `-H <router>` | Dirección o nombre del router. Usa el router físico, no la IP virtual de HSRP. |
| `-C <community>` | Comunidad SNMP v2c de lectura. |
| `-m active` | Comprueba que el router activo tiene la IP de `<VALOR>`. |
| `-m standby` | Comprueba que el router standby tiene la IP de `<VALOR>`. |
| `-m state` | Comprueba que el router está en el estado de `<VALOR>` (`active` o `standby`). |
| `<VALOR>` | IP o estado que se comprueba. |

Ejemplos:

```bash
cisco_hsrp_plugin.sh -H 192.0.2.1 -C public -m active 192.0.2.254
cisco_hsrp_plugin.sh -H 192.0.2.1 -C public -m standby 192.0.2.253
cisco_hsrp_plugin.sh -H 192.0.2.1 -C public -m state active
```

El script recorre todos los grupos HSRP del router y evalúa cada uno. Imprime el código de estado final.

## Verificar

Ejecuta el plugin a mano:

```bash
./cisco_hsrp_plugin.sh -H <ROUTER> -C <COMUNIDAD> -m state active
```

La salida es uno de estos valores:

| Valor | Significado |
| --- | --- |
| `1` | Correcto. |
| `0` | Crítico. |
| `3` | Aviso. |
| `2` | Desconocido. |

Comprueba que el router expone la MIB HSRP:

```bash
snmpwalk -v2c -c <COMUNIDAD> <ROUTER> 1.3.6.1.9.9.106.1.2.1.1
```

## Entender los resultados

El script evalúa cada grupo HSRP que encuentra en el router:

- **IP activa:** el valor de `cHsrpGrpActiveRouter` debe coincidir con la IP pasada en la línea de comandos.
- **IP standby:** el valor de `cHsrpGrpStandbyRouter` debe coincidir con la IP pasada en la línea de comandos.
- **Estado:** el valor `5` de `cHsrpGrpStandbyState` es `standby` y `6` es `active`. Un estado distinto se considera crítico o desconocido.

El valor final es el peor estado encontrado entre los grupos. Crea un módulo `generic_proc` si solo esperas `0`/`1`, o un módulo `generic_data` con umbrales si quieres conservar los valores de aviso y desconocido.

## Uso y resolución de problemas

- **No se encuentra `snmpwalk` o `snmpget`** — instala las herramientas Net-SNMP en el servidor de Pandora FMS.
- **No se encuentran grupos HSRP** — el router no expone la MIB HSRP, la comunidad es incorrecta o los grupos no están configurados.
- **Siempre devuelve desconocido** — el nombre del router coincide con la IP virtual de HSRP. Consulta la dirección física del router.
- **La comprobación de estado falla tras un failover** — el estado esperado ya no es el actual. Actualiza la comprobación o usa la comprobación de IP activa/standby.
- **La comunidad es visible** — el script la pasa en la línea de comandos. Usa una comunidad de solo lectura y restringe el acceso al servidor.
- **Se requiere SNMPv3** — el script no admite SNMPv3; adáptalo o usa otro plugin.

## Referencia

### Opciones de línea de comandos

| Opción | Descripción |
| --- | --- |
| `-H <router>` | Dirección o nombre del router. |
| `-C <community>` | Comunidad SNMP v2c. |
| `-m active\|standby\|state` | Tipo de comprobación. |
| `<VALOR>` | IP o estado esperado. |

### OIDs

| Objeto | OID |
| --- | --- |
| Tabla de grupos HSRP | `1.3.6.1.9.9.106.1.2.1.1` |
| IP virtual | `1.3.6.1.9.9.106.1.2.1.1.11` |
| Router activo | `1.3.6.1.9.9.106.1.2.1.1.13` |
| Router standby | `1.3.6.1.9.9.106.1.2.1.1.14` |
| Estado standby | `1.3.6.1.9.9.106.1.2.1.1.15` |

### Identidad del addon

| Campo | Valor |
| --- | --- |
| Identificador en el Marketplace | `pandorafms.hsrp` |
| Nombre en el Marketplace | Monitorización HSRP |
| Paquete | `cisco_hsrp_plugin.sh` |
| Tipo | Plugin de servidor, SNMP |
| Ejecutable | `cisco_hsrp_plugin.sh` |
| Licencia | Descarga gratuita |
