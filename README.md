# AWS Multi-Region Infrastructure

Documentación técnica de una infraestructura desplegada en Amazon Web Services (AWS) en dos regiones: **Norte de Virginia (`us-east-1`)** y **Ohio (`us-east-2`)**.

> **Alcance de esta documentación:** esta versión se elaboró exclusivamente con las cinco capturas originales incluidas en `evidence/`. Describe lo que esas evidencias permiten confirmar; no presupone configuraciones de red, conectividad, balanceo o pruebas que no aparecen en ellas.

## Resumen de la infraestructura evidenciada

| Elemento | Norte de Virginia (`us-east-1`) | Ohio (`us-east-2`) |
|---|---|---|
| VPC | `NorteVirginiaP-vpc` | `OhioP-vpc` |
| CIDR IPv4 | `10.0.0.0/18` | `10.11.0.0/18` |
| Instancias EC2 | 4 Windows Server | 4 Ubuntu Server |
| Tipo de instancia EC2 | `t3.small` | `t3.small` |
| Zonas observadas | `us-east-1a`, `us-east-1b` | `us-east-2a`, `us-east-2b` |
| RDS | 1 instancia MySQL Community | No aparece una instancia RDS en las evidencias originales |

La captura de RDS muestra la instancia `databasenortevirginiaprivate`, clase `db.t4g.micro`, en `us-east-1a`. El estado de las instancias EC2 y RDS en las capturas originales es **Detenida**.

## Estructura del repositorio

```text
aws-multi-region-infrastructure/
├── README.md
├── docs/
│   └── reporte-tecnico.md
└── evidence/
    ├── 01-vpc-norte-virginia.png
    ├── 02-ec2-windows-norte-virginia.png
    ├── 03-rds-norte-virginia.png
    ├── 04-vpc-ohio.png
    └── 05-ec2-ubuntu-ohio.png
```

## Evidencias

1. [VPC de Norte de Virginia](evidence/01-vpc-norte-virginia.png)
2. [Instancias EC2 Windows en Norte de Virginia](evidence/02-ec2-windows-norte-virginia.png)
3. [Instancia RDS MySQL en Norte de Virginia](evidence/03-rds-norte-virginia.png)
4. [VPC de Ohio](evidence/04-vpc-ohio.png)
5. [Instancias EC2 Ubuntu en Ohio](evidence/05-ec2-ubuntu-ohio.png)

## Cómo leer el reporte

Consulta [`docs/reporte-tecnico.md`](docs/reporte-tecnico.md) para conocer el objetivo, alcance, inventario, descripción de componentes, observaciones y limitaciones de la documentación.

## Consideraciones antes de publicar

Revisa las capturas para asegurarte de que no expongan información que prefieras mantener privada, como identificadores de cuenta, ARN, IDs de recursos o nombres internos. Las capturas se incluyen como evidencia técnica y no contienen contraseñas intencionalmente.

## Estado del proyecto

Esta documentación describe la infraestructura reflejada en las cinco evidencias originales. Cualquier componente añadido o cambio posterior —por ejemplo, una réplica RDS en Ohio— debe documentarse en una actualización separada con sus propias evidencias y pruebas.
