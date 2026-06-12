# Observabilidad
# Preguntas a responder

# ¿Por qué necesitamos Loki además de Prometheus si ya tenemos /metrics?
# Porque miden cosas distintas, /metrics te da números como CPU, memoria, cuantas peticiones se realizaron, pero cuando algo falla estos números no explican la causa. Con ayuda de los logs, Loki muestra de forma visual los logs para entender la causa.

# ¿Qué ventaja aporta que las fuentes de datos de Grafana estén aprovisionadas como código y no creadas a mano?
# La ventaja es que no depende de una configuración manual. Al estar en un archivo, cualquiera que levante el stack, obtiene lo mismo desde el primer momento. Por lo que se hace más fácil y confiable de mantener.

# El panel "CPU contenedor" y el panel "CPU host" pueden mostrar valores muy distintos. ¿Por qué? ¿Cuál usarías para alertar sobre una aplicación concreta?
# El panel “CPU host” ya que suma todo lo que corre en la máquina, mientras que el contenedor solo refleja lo que esa aplicación esta usando, por lo que con CPU host se obtiene una perspectiva más general del registro.

# ¿Qué diferencia hay entre el evaluation interval y el pending period de una alarma?
# Evaluation Interval: Es cuando Grafana confirma si se cumple la condición
# Pending Period: Es cuánto tiempo tiene que seguir cumpliéndose esa condición antes de que la alerta se dispare
# -	Uno controla la frecuencia de revisión y el otro evita que te llene de alertas falsas.



# INSTRUCCIONES
# Verificación rápida del laboratorio
# 1. Levantar el Stack levantado
# docker compose up -d --build
# Verificar el Stack
# docker compose ps
# Todos los servicios deben estar "Up".
# 2. CPU del host — Grafana → tu dashboard → panel "CPU del host (%)" muestra datos en tiempo real.
# 3. CPU del contenedor backend — mismo dashboard, panel "CPU contenedor backend (%)" con umbral en 50% visible.
# 4. Logs de infraestructura — panel correspondiente muestra líneas con {tier="infrastructure"}.
# 5. Logs de aplicación — panel muestra líneas con {tier="application"}, filtrables por level.
# 6. Alerta configurada — Alerting → Alert rules → "CPU backend > 50%" existe con threshold "Is above 50".
# 7. Alerta en Firing
# Abre localhost:8080, pulsa el botón de carga de CPU
# Espera el pending period
# Refresca Alert rules → estado debe pasar a Firing

# 8. Ciclo cerrado (webhook)
# En "Logs de infraestructura", busca ngalert.sender.router → confirma envío
# En "Logs de aplicación", busca que el backend recibió el /webhook (loggeado)
