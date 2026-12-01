# C4 Nivel 1 – Diagrama de Contexto del Sistema (EventoYa)

Muestra los actores que usan **EventoYa** y los sistemas externos con los que se integra.

```mermaid
flowchart TB
    Comprador["<b>Comprador / Asistente</b><br/>[Persona]<br/>Consulta eventos y compra boletas"]
    Organizador["<b>Organizador de Eventos</b><br/>[Persona]<br/>Crea eventos, aforos y consulta ventas"]
    Admin["<b>Administrador</b><br/>[Persona]<br/>Supervisa operación y auditoría"]

    EventoYa["<b>EventoYa</b><br/>[Sistema de Software]<br/>Venta concurrente de boletas con control de idempotencia"]

    Pasarela["<b>Pasarela de Pagos</b><br/>[Sistema Externo]<br/>Procesa cobros y confirma pagos"]
    Correo["<b>Servicio de Correo / Notificaciones</b><br/>[Sistema Externo]<br/>Envía confirmaciones y boletas"]

    Comprador -->|"Consulta eventos y compra boletas<br/>[HTTPS / JSON]"| EventoYa
    Organizador -->|"Crea y gestiona eventos<br/>[HTTPS / JSON]"| EventoYa
    Admin -->|"Administra y audita<br/>[HTTPS / JSON]"| EventoYa

    EventoYa -->|"Solicita cobro<br/>[HTTPS / REST]"| Pasarela
    Pasarela -->|"Notifica resultado (Webhook)<br/>[HTTPS / JSON]"| EventoYa
    EventoYa -->|"Envía confirmación<br/>[SMTP / HTTPS]"| Correo