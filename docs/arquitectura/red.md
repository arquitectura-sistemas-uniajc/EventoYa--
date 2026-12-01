# Plan de Red y Seguridad en AWS — EventoYa

> **Regla clave:** Una subred es pública por su ruta hacia el **Internet Gateway (IGW)**, no por su nombre.

## 1. Direccionamiento y Segmentación en VPC
- **Región y VPC real:** Región `us-east-2` (Ohio), VPC `vpc-07f3b17032e736cd0` con bloque CIDR `172.31.0.0/16`, tabla de enrutamiento `rtb-0bf2c6af1a426889e` y puerta de enlace a Internet `igw-063f6b71b5b60ce5c`.
- **Subredes en la VPC:** Cuenta con tres subredes distribuidas en zonas de disponibilidad de `us-east-2` (`us-east-2a`, `us-east-2b` y `us-east-2c`, incluyendo `subnet-080e0dbbd63f5c787`) con ruta `0.0.0.0/0` hacia `igw-063f6b71b5b60ce5c`.
- **Instancia EC2 (`eventoya-server`):** Instancia `i-03f3aca5b7ded23a9` (`t3.micro`) con IPv4 pública probada `18.219.41.3` (dinámica al encender/detener), donde corre el proxy inverso `eventoya_proxy` (`Nginx`, puerto `80`).
- **Aislamiento de API y Base de Datos:** Los servicios internos (`eventoya_api` en `:3000` y `eventoya_db` en `:5432`) corren en Docker Compose sin exponer sus puertos al tráfico público de Internet, comprobado con timeout en `:3000` y `TcpTestSucceeded : False` en `:5432`.

## 2. Diagrama del Plan de Red

```mermaid
flowchart LR
    Internet["Internet / Usuarios"]
    Admin["Administrador"]

    subgraph VPC["VPC vpc-07f3b17032e736cd0 (172.31.0.0/16 - us-east-2)"]
        IGW["IGW igw-063f6b71b5b60ce5c"]
        RTB["Tabla de rutas rtb-0bf2c6af1a426889e"]

        subgraph Subnets["Subredes VPC (us-east-2a / 2b / 2c)"]
            EC2["EC2 i-03f3aca5b7ded23a9 (t3.micro)"]
            Proxy["eventoya_proxy / Nginx (:80)"]
        end

        subgraph DockerNet["Red Interna de Contenedores (Sin exposición pública)"]
            API["eventoya_api (:3000)"]
            DB["eventoya_db (:5432)"]
        end
    end

    Internet -->|"HTTP TCP/80 (SG sg-0eeed61cd7c19354d)"| IGW --> RTB --> Proxy
    Admin -->|"SSH TCP/22 (SG sg-0eeed61cd7c19354d)"| IGW --> RTB --> EC2
    Proxy -->|"HTTP interno TCP/3000"| API
    API -->|"TCP/5432 interno"| DB