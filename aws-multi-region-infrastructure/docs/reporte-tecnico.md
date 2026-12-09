# Reporte técnico: arquitectura de infraestructura AWS Multi-Region

## 1. Introducción

Este documento describe una infraestructura implementada en Amazon Web Services (AWS) que distribuye recursos de red, cómputo y base de datos entre dos regiones geográficas: Norte de Virginia (`us-east-1`) y Ohio (`us-east-2`).

La infraestructura evidenciada utiliza dos redes virtuales privadas (VPC), ocho instancias Amazon EC2 y una instancia Amazon RDS con motor MySQL Community. Las instancias EC2 se distribuyen entre dos zonas de disponibilidad dentro de cada región. En Norte de Virginia se observan servidores Windows Server; en Ohio se observan servidores Ubuntu.

La documentación se elaboró a partir de cinco capturas de la consola de AWS. Por ello, las afirmaciones del reporte se limitan a los datos visibles en esas evidencias.

## 2. Objetivo general

Documentar el diseño y la configuración observada de una infraestructura AWS distribuida en dos regiones, identificando sus redes virtuales, instancias de cómputo, distribución por zonas de disponibilidad y servicio de base de datos.

## 3. Objetivos específicos

- Identificar las VPC y sus bloques de direccionamiento IPv4.
- Describir la distribución regional de las instancias EC2.
- Registrar los tipos de instancia y las zonas de disponibilidad observadas.
- Documentar la instancia Amazon RDS MySQL identificada en Norte de Virginia.
- Establecer el alcance y las limitaciones de la evidencia disponible.

## 4. Alcance y metodología

El análisis se realizó mediante la revisión de cinco capturas de la consola de AWS:

| Evidencia | Contenido |
|---|---|
| 01 | Lista de VPC en Norte de Virginia |
| 02 | Instancias EC2 Windows en Norte de Virginia |
| 03 | Instancia RDS en Norte de Virginia |
| 04 | Lista de VPC en Ohio |
| 05 | Instancias EC2 Ubuntu en Ohio |

Las capturas representan el estado de los recursos en el momento en que fueron tomadas. No deben interpretarse como una comprobación del estado actual de la cuenta.

## 5. Descripción general de la arquitectura

La arquitectura está distribuida en dos regiones de AWS. Cada región cuenta con una VPC independiente y recursos de cómputo EC2.

### 5.1 Norte de Virginia (`us-east-1`)

La evidencia 01 identifica una VPC denominada `NorteVirginiaP-vpc`, con estado `Available` y bloque CIDR IPv4 `10.0.0.0/18`.

En esta región se identifican cuatro instancias EC2 de tipo `t3.small`:

| Nombre de instancia | Tipo | Zona de disponibilidad | Estado en la captura |
|---|---|---|---|
| `WindowsServer-1` | `t3.small` | `us-east-1a` | Detenida |
| `WindowsServer-2` | `t3.small` | `us-east-1b` | Detenida |
| `WebServerWindows-1` | `t3.small` | `us-east-1a` | Detenida |
| `WebServerWindows-2` | `t3.small` | `us-east-1b` | Detenida |

Los nombres de las instancias permiten distinguir dos recursos denominados WindowsServer y dos denominados WebServerWindows. Las capturas no muestran el software instalado ni las funciones efectivamente ejecutadas dentro de cada servidor; por tanto, el reporte no afirma que IIS, aplicaciones específicas o balanceadores estén configurados.

### 5.2 Ohio (`us-east-2`)

La evidencia 04 identifica una VPC denominada `OhioP-vpc`, con estado `Available` y bloque CIDR IPv4 `10.11.0.0/18`.

En esta región se identifican cuatro instancias EC2 de tipo `t3.small`:

| Nombre de instancia | Tipo | Zona de disponibilidad | Estado en la captura |
|---|---|---|---|
| `UbuntuServer` | `t3.small` | `us-east-2b` | Detenida |
| `UbuntuServer (Secondary)` | `t3.small` | `us-east-2a` | Detenida |
| `WebServerLinux-1` | `t3.small` | `us-east-2a` | Detenida |
| `WebServerLinux-2` | `t3.small` | `us-east-2b` | Detenida |

Los nombres permiten identificar dos instancias UbuntuServer y dos WebServerLinux. Las capturas no permiten verificar los servicios, paquetes, aplicaciones o configuraciones instalados en ellas.

## 6. Servicio de base de datos

La evidencia 03 muestra una instancia de Amazon RDS en Norte de Virginia con los siguientes datos:

| Parámetro | Valor observado |
|---|---|
| Identificador | `databasenortevirginiaprivate` |
| Motor | MySQL Community |
| Clase de instancia | `db.t4g.micro` |
| Región | Norte de Virginia (`us-east-1`) |
| Zona de disponibilidad | `us-east-1a` |
| Estado en la captura | Detenida |

En las cinco evidencias originales no aparece una instancia RDS desplegada en Ohio. Por ello, esta versión del inventario documenta una sola instancia de base de datos, ubicada en Norte de Virginia.

La existencia de una segunda base de datos, una réplica de lectura o un mecanismo de replicación no se considera demostrada por estas cinco capturas.

## 7. Resumen del inventario

| Recurso | Cantidad evidenciada |
|---|---:|
| Regiones AWS | 2 |
| VPC | 2 |
| Instancias EC2 | 8 |
| Instancias EC2 Windows | 4 |
| Instancias EC2 Ubuntu | 4 |
| Instancias RDS | 1 |
| Zonas de disponibilidad con instancias EC2 | 4 |

## 8. Observaciones técnicas

1. **Separación regional:** los recursos están distribuidos entre `us-east-1` y `us-east-2`, con una VPC identificada en cada región.
2. **Direccionamiento independiente:** las VPC utilizan los bloques `10.0.0.0/18` y `10.11.0.0/18`, respectivamente.
3. **Distribución por zonas:** las instancias EC2 aparecen repartidas entre dos zonas de disponibilidad en cada región.
4. **Diversidad de sistemas operativos:** la región de Norte de Virginia contiene instancias identificadas como Windows Server y Ohio contiene instancias identificadas como Ubuntu Server.
5. **Base de datos:** la única instancia RDS visible en las evidencias originales se encuentra en Norte de Virginia.

## 9. Limitaciones de la evidencia

Las cinco capturas no permiten confirmar:

- La configuración de las tablas de rutas y las rutas efectivas de cada subred.
- Las reglas completas de los grupos de seguridad.
- La conectividad entre las dos VPC.
- La existencia de un balanceador de carga.
- La configuración interna de Windows Server o Ubuntu.
- La instalación y funcionamiento de servicios web.
- La conectividad de las aplicaciones con RDS.
- La existencia o funcionamiento de una réplica de base de datos.
- La ejecución de pruebas de disponibilidad, rendimiento o recuperación ante desastres.

Estos elementos deberán documentarse únicamente si se cuenta con evidencia adicional y verificable.

## 10. Conclusión

La infraestructura documentada presenta una distribución de recursos AWS en dos regiones, con redes VPC independientes y ocho instancias EC2 distribuidas entre diferentes zonas de disponibilidad. También incorpora una instancia Amazon RDS con motor MySQL en Norte de Virginia.

La separación regional y la distribución de instancias constituyen una base para estudiar diseños de continuidad operativa y recuperación ante desastres. Sin embargo, la distribución de recursos por sí sola no demuestra alta disponibilidad ni recuperación automática. Para acreditar esas capacidades sería necesario documentar y probar los mecanismos de conectividad, replicación, conmutación y recuperación correspondientes.

Este reporte constituye el inventario técnico inicial de la infraestructura, basado exclusivamente en las cinco evidencias originales.

## 11. Evidencias anexas

- `evidence/01-vpc-norte-virginia.png`
- `evidence/02-ec2-windows-norte-virginia.png`
- `evidence/03-rds-norte-virginia.png`
- `evidence/04-vpc-ohio.png`
- `evidence/05-ec2-ubuntu-ohio.png`
