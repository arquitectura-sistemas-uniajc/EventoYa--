# C4 Nivel 3 – Diagrama de Componentes (API Backend EventoYa)

Muestra los componentes internos del backend en **Node.js / Express** y cómo se comunican con Redis y PostgreSQL.

```mermaid
flowchart TB
    Proxy["<b>Reverse Proxy</b><br/>[Nginx]<br/>Enruta tráfico entrante hacia la API"]

    subgraph API["API Backend EventoYa [Node.js / Express]"]
        Router["<b>Rutas y Middlewares</b><br/>[Express / JWT]<br/>Autenticación, validación y enrutamiento"]
        Eventos["<b>Módulo de Eventos</b><br/>[Servicio Node.js]<br/>Consulta disponibilidad y caché"]
        Reservas["<b>Módulo de Reservas</b><br/>[Servicio Node.js]<br/>Idempotencia y control de cupos"]
        Repo["<b>Capa de Datos</b><br/>[Acceso a Datos / SQL]<br/>Transacciones y consultas"]
    end

    Redis[("<b>Caché e Idempotencia</b><br/>[Redis 7]<br/>Claves de idempotencia y eventos")]
    DB[("<b>Base de Datos</b><br/>[PostgreSQL 15]<br/>Eventos, reservas y boletas")]

    Proxy -->|"Reenvía peticiones<br/>[HTTP / JSON :3000]"| Router
    Router -->|"Consulta eventos<br/>[Llamada interna]"| Eventos
    Router -->|"Compra de boleta<br/>[Llamada interna]"| Reservas

    Eventos -->|"Lee / escribe caché<br/>[TCP / RESP :6379]"| Redis
    Eventos -->|"Consulta si no hay caché<br/>[Llamada interna]"| Repo
    Reservas -->|"Valida Idempotency-Key<br/>[TCP / RESP :6379]"| Redis
    Reservas -->|"Registra reserva<br/>[Llamada interna]"| Repo

    Repo -->|"Lecturas y escrituras<br/>[TCP / PostgreSQL :5432]"| DB