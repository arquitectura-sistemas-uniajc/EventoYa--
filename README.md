# EventoYa — Arquitectura y Despliegue

Plataforma web para la gestión de eventos y venta/reserva de boletas de **EventoYa**, diseñada como un monolito modular contenerizado con orquestación mediante **Docker Compose** y desplegada en **AWS** (`t3.micro` en `us-east-2`, VPC `vpc-07f3b17032e736cd0`).

## Integrante

- Daniel Ramiro Imbachi Girón (`@DANIEL98dr`)

## Arquitectura del Sistema

- **Proxy inverso:** Nginx (`eventoya_proxy`) exponiendo el puerto `80` (`HTTP`).
- **Aplicación backend:** API REST en Node.js y Express (`eventoya_api`) en el puerto interno `3000`.
- **Persistencia transaccional:** PostgreSQL 15 (`eventoya_db`) en el puerto interno `5432` con restricciones de integridad y volumen persistente.
- **Aislamiento de red:** Red interna de contenedores sin exposición pública de la API (`:3000`) ni de la base de datos (`:5432`), controlada mediante el Security Group `sg-0eeed61cd7c19354d`.

![Diagrama de Red de EventoYa](docs/arquitectura/red.png)

## Documentación del Repositorio

- **Requerimientos No Funcionales:** [docs/rnf.md](docs/rnf.md) (8 RNF medibles, incluyendo latencia, concurrencia, costo `<= 25 USD/mes` y RTO/RPO).
- **Decisiones de Arquitectura (ADR):**
  - [ADR-001: Monolito modular y despliegue único](docs/adr/ADR-001-monolito-modular-despliegue-unico.md)
  - [ADR-002: Idempotencia y control de concurrencia en boletas](docs/adr/ADR-002-idempotencia-y-control-concurrencia-boletas.md)
  - [ADR-003: Caché en memoria con Redis para disponibilidad de eventos](docs/adr/ADR-003-cache-redis-disponibilidad-eventos.md)
- **Arquitectura C4 y Red (Draw.io + PNG + Documentación):**
  - **C1 — Contexto:** [c1-contexto.drawio](docs/arquitectura/c1-contexto.drawio) | [c1-contexto.png](docs/arquitectura/c1-contexto.png) | [c4-nivel-1.md](docs/arquitectura/c4-nivel-1.md)
  - **C2 — Contenedores:** [c2-contenedores.drawio](docs/arquitectura/c2-contenedores.drawio) | [c2-contenedores.png](docs/arquitectura/c2-contenedores.png) | [c4-nivel-2.md](docs/arquitectura/c4-nivel-2.md)
  - **C3 — Componentes:** [c3-componentes.drawio](docs/arquitectura/c3-componentes.drawio) | [c3-componentes.png](docs/arquitectura/c3-componentes.png) | [c4-nivel-3.md](docs/arquitectura/c4-nivel-3.md)
  - **Plan de Red en AWS:** [red.drawio](docs/arquitectura/red.drawio) | [red.png](docs/arquitectura/red.png) | [red.md](docs/arquitectura/red.md)
  - [Arquitectura de Red, Puertos y Seguridad](docs/arquitectura/red-y-seguridad-aws.md)
  - [Infraestructura](docs/arquitectura/infraestructura.md)
  - [Hoja de Estimación](docs/arquitectura/hoja-de-estimacion.md)
- **Despliegue y Evidencias:**
  - [Registro de Despliegue y Recursos](docs/despliegue.md)
  - [Taller de Despliegue en AWS](docs/despliegue/taller-despliegue.md)
  - **Diagrama de Despliegue:** [despliegue.drawio](docs/despliegue/despliegue.drawio) | [despliegue.png](docs/despliegue/despliegue.png)
  - [Carpeta de Evidencias](evidencias/)

## Ejecución Local con Docker Compose

```bash
cp .env.example .env
docker compose up -d --build
docker compose ps