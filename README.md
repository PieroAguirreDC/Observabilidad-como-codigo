# Observabilidad con Grafana, Prometheus y Loki

Stack de monitoreo que recoge **métricas, logs y alertas** de una aplicación en contenedores. Se levanta con un solo comando y Grafana arranca con las fuentes de datos, el dashboard y la alerta ya configurados como código.

![Dashboard de observabilidad durante una prueba de carga](docs/dashboard.png)

## Qué demuestra

- **Métricas:** uso de CPU, peticiones y estado de los servicios con Prometheus.
- **Logs centralizados:** Grafana Alloy recoge los de todos los contenedores y los envía a Loki, separados en aplicación e infraestructura.
- **Alertas de extremo a extremo:** una carga de CPU dispara la alerta y Grafana avisa al backend por webhook.
- **Observabilidad como código:** nada se configura a mano en la interfaz.

## Arquitectura

```mermaid
flowchart LR
  U[Navegador] --> F[Frontend]
  F --> B[Backend]
  P[Prometheus] -->|/metrics| F
  P -->|/metrics| B
  P --> N[node-exporter<br/>host]
  P --> C[cAdvisor<br/>contenedores]
  A[Alloy] -->|logs de los contenedores| L[Loki]
  G[Grafana] --> P
  G --> L
  G -->|alerta por webhook| B
```

| Servicio | Dirección | Función |
|---|---|---|
| Frontend | http://localhost:8080 | Página para saludar y generar carga de CPU |
| Backend | http://localhost:3001 | API en Node.js que expone métricas y recibe las alertas |
| Grafana | http://localhost:3000 | Dashboard y alertas |
| Prometheus | http://localhost:9090 | Almacena las métricas |
| Loki | `localhost:3100` | Almacena los logs |
| Alloy | http://localhost:12345 | Recoge los logs de los contenedores |
| cAdvisor | http://localhost:8081 | Métricas de contenedores |
| node-exporter | `localhost:9100` | Métricas del host |

Los puertos solo son accesibles desde tu equipo.

## Requisitos

- Git
- Docker Desktop en ejecución (incluye Docker Compose)
- Los puertos de la tabla anterior libres

## Clonación

```bash
git clone https://github.com/PieroAguirreDC/Observabilidad-como-codigo.git
cd Observabilidad-como-codigo
```

## Despliegue

```bash
docker compose up -d --build
docker compose ps
```

Todos los servicios deben aparecer como `Up`. Entra a [Grafana](http://localhost:3000) con el usuario `admin` y la contraseña `admin`, y abre **Dashboards → Observabilidad → Observabilidad**.

Para usar otra contraseña, crea un archivo `.env` con `GRAFANA_PASSWORD=tu_contraseña` antes del primer despliegue.

## Probar la alerta

1. Abre el [frontend](http://localhost:8080) y pulsa **Generar carga de CPU (120s)**.
2. En el dashboard, el panel **CPU del backend (%)** supera la línea roja del 50 %.
3. En **Alerting → Alert rules**, la regla `CPU backend > 50%` pasa a *Pending* y, tras 30 segundos por encima del umbral, a *Firing*.
4. El panel **Alertas recibidas por el backend** muestra el aviso con `alert_status: firing` y, al terminar la carga, otro con `resolved`.

![Regla de alerta en estado Firing](docs/alerta.png)

## Detener

```bash
docker compose down
```

Conserva los datos de Prometheus y Grafana. Para borrarlos también, usa `docker compose down -v`.

## Decisiones técnicas

**¿Por qué Loki además de Prometheus?** Las métricas indican que algo falla, como un pico de CPU o más errores. Los logs ayudan a entender la causa.

**¿Por qué aprovisionar Grafana como código?** Cualquiera que levante el proyecto obtiene el mismo resultado, y los cambios quedan registrados en Git.

**¿Por qué alertar con la CPU del backend y no con la del host?** La del host suma todo lo que corre en la máquina: puede subir por otro proceso o diluir el consumo de una aplicación concreta. Para vigilar una aplicación se mide esa aplicación.

**¿Por qué usar la métrica del propio backend?** En Docker Desktop, cAdvisor solo entrega el total de todos los contenedores, sin sus nombres. La métrica `backend_process_cpu_seconds_total`, que publica la propia aplicación, mide solo el backend.

**¿Qué diferencia hay entre *evaluation interval* y *pending period*?** El primero es cada cuánto se revisa la condición (10 s). El segundo es cuánto debe mantenerse antes de avisar (30 s), lo que evita alertas por picos breves.

**¿Por qué recoger métricas cada 15 segundos?** Da detalle suficiente para este laboratorio y consume menos CPU que hacerlo cada 5. La alerta calcula la CPU sobre el último minuto para contar con varias muestras.

## Estructura

| Ruta | Contenido |
|---|---|
| `apps/` | Frontend y backend con métricas y logs en JSON |
| `prometheus/` | Servicios que se monitorean |
| `loki/` y `alloy/` | Almacenamiento y recolección de logs |
| `grafana/provisioning/` | Fuentes de datos, alerta y destino del aviso |
| `grafana/dashboards/` | Dashboard en JSON |

> La aplicación genera logs simulados, como pedidos, pagos y errores, para tener datos que visualizar. No corresponden a un sistema real.

## Autor

Piero Aguirre · [@PieroAguirreDC](https://github.com/PieroAguirreDC)

Proyecto desarrollado a partir de un laboratorio de Infraestructura como Código.
