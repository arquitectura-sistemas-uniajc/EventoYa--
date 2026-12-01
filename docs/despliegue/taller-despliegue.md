# Despliegue en AWS

**Región:** us-east-2 (Ohio)
**Fecha del despliegue:** 2026-12-01
**Recursos:** `vpc-07f3b17032e736cd0`, `sg-0eeed61cd7c19354d`, `i-03f3aca5b7ded23a9` (`eventoya-server`, `t3.micro`)
**Estado actual:** detenida — IPv4 pública probada: `18.219.41.3` (cambia si se vuelve a encender)

## Arquitectura de despliegue

![Diagrama de despliegue en AWS](diagrama-despliegue.png)

## Grupo de seguridad

| Tipo | Puerto | Origen | Justificación |
| :--- | :--- | :--- | :--- |
| HTTP | 80 | 0.0.0.0/0 | Acceso público de usuarios al proxy inverso Nginx |
| SSH | 22 | 0.0.0.0/0 / IP del administrador | Administración remota y despliegue en la instancia EC2 |

## Prueba de aislamiento

| Prueba | Resultado esperado | Resultado obtenido | Captura |
| :--- | :--- | :--- | :--- |
| `curl http://18.219.41.3` | 200 OK | `HTTP/1.1 200 OK` | `curl-health.png` |
| `curl 18.219.41.3:3000` | timeout | `Connection timed out` | `curl-3000-timeout.png` |
| `Test-NetConnection 18.219.41.3 -Port 5432` | False | `TcpTestSucceeded : False` | `test-5432-false.png` |

## Evidencia

Resource map de la VPC: ![Resource map](resource-map.png)

`docker compose ps`:
![docker compose ps](compose-ps.png)

Facturación en AWS:
![Facturación en AWS](billing.png)

Instancia detenida: ![Instancia detenida](stopped.png)

## Costo

- **Costo mensual estimado encendida:** Se ajusta al objetivo de costo ($\le 25\text{ USD/mes}$) utilizando una instancia `t3.micro` en `us-east-2` y arquitectura monolítica modular en un único nodo.
- **Costo mensual estimado detenida:** Menor al escenario encendida (se mantienen únicamente los costos asociados al almacenamiento EBS y recursos base), conservando la VPC sin borrar y cumpliendo el RNF de costo.
- **Consumo actual en Billing:** `$0.00` importe a pagar (`$120.00` en créditos restantes hasta Apr 22, 2027; `144` días restantes en `Console Dot Dream`).