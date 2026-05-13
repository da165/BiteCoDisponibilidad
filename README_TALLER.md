# Taller Circuit Breaker – ISIS2503 Arquitectura de Software y Diseño

## Archivos modificados

### 1. `kong.yml`
Se realizaron los siguientes cambios:

**Alarms upstream** – Se habilitaron los health checks (líneas antes comentadas) con los valores indicados en el lab:
- `threshold: 50` → el upstream se considera degradado cuando menos del 50 % de instancias están sanas.
- `active.http_path: /health/` → ruta de validación de salud.
- `active.timeout: 5` → tiempo máximo de espera de 5 s.
- `healthy.successes: 2` / `healthy.interval: 5` → 2 respuestas exitosas con intervalo de 5 s para marcar sana.
- `unhealthy.tcp_failures: 2` / `unhealthy.interval: 5` → 2 fallos TCP con intervalo de 5 s para marcar no sana.

**Monitoring upstream** – Se reemplazó el target único por 3 targets (1 existente + 2 nuevas instancias) y se agregaron health checks según los entregables:
- `threshold: 35` → degradado cuando menos del 35 % de instancias están sanas.
- `active.timeout: 10` → tiempo máximo de espera de 10 s.
- `healthy.successes: 4` / `healthy.interval: 10` → 4 consultas exitosas con intervalos de 10 s.
- `unhealthy.tcp_failures: 1` / `unhealthy.interval: 7` → 1 fallo TCP con intervalo de 7 s.

### 2. `monitoring/urls.py`
Se configuró para las **instancias de alarmas**: se habilitó `alarms.urls` y se comentaron las rutas de monitoring-app (`views.index`, `measurements.urls`, `variables.urls`).  
Las instancias de monitoring-app mantienen todas las rutas activas sin este cambio.

---

## Instrucciones de despliegue

### Desplegar infraestructura con Terraform (AWS CloudShell)

```bash
git clone https://github.com/ISIS2503/ISIS2503-MonitoringApp
cd ISIS2503-MonitoringApp/
git checkout Deployments
sh ./install_terraform.sh

cd ~/ISIS2503-MonitoringApp/circuit-breaker
git stash
git pull
rm -rf ~/.terraform.d
rm -rf ~/.local
terraform init
terraform plan
terraform apply   # ingresar "yes"
```

### Configurar instancias de alarmas (cbd-alarms-{a,b,c})

Por cada instancia:
```bash
cd /labs/ISIS2503-MonitoringApp/
sudo nano monitoring/urls.py
# Descomentar: path('', include('alarms.urls')),
# Comentar las demás rutas (index, measurements, variables)
# Guardar con Ctrl+X
sudo python3 manage.py runserver 0.0.0.0:8080
# O en segundo plano:
sudo nohup python3 manage.py runserver 0.0.0.0:8080 &
```

### Configurar instancias de monitoring-app (cbd-monitoring-{1,2,3})

Por cada instancia:
```bash
cd /labs/ISIS2503-MonitoringApp/
sudo python3 manage.py runserver 0.0.0.0:8080
# O en segundo plano:
sudo nohup python3 manage.py runserver 0.0.0.0:8080 &
```

### Configurar Kong (cbd-kong)

1. Instalar Docker:
```bash
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg lsb-release -y
sudo mkdir -m 0755 -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
sudo usermod -aG docker $USER
newgrp docker
docker --version
```

2. Crear y editar `kong.yml` reemplazando las IPs privadas:
```bash
nano kong.yml
# Reemplazar <ip-privada-alarms-app-a>, <ip-privada-alarms-app-b>, <ip-privada-alarms-app-c>
# Reemplazar <ip-privada-monitoring-app-1>, <ip-privada-monitoring-app-2>, <ip-privada-monitoring-app-3>
```

3. Desplegar Kong:
```bash
sudo docker network create kong-net
sudo docker run -d --name kong --user root --network=kong-net \
  -v "$(pwd):/kong/declarative/" \
  -e "KONG_DATABASE=off" \
  -e "KONG_DECLARATIVE_CONFIG=/kong/declarative/kong.yml" \
  -e "KONG_PROXY_ACCESS_LOG=/dev/stdout" \
  -e "KONG_ADMIN_ACCESS_LOG=/dev/stdout" \
  -e "KONG_PROXY_ERROR_LOG=/dev/stderr" \
  -e "KONG_ADMIN_ERROR_LOG=/dev/stderr" \
  -e "KONG_ADMIN_LISTEN=0.0.0.0:8001" \
  -e "KONG_ADMIN_GUI_URL=http://localhost:8002" \
  -p 8000:8000 -p 8001:8001 -p 8002:8002 \
  kong/kong-gateway:2.7.2.0-alpine

docker ps
```

4. Después de modificar health checks, reiniciar Kong:
```bash
docker restart kong
```

### Replicar monitoring-app con Terraform (opcional, vía IaC)

Editar `deployment.tf` duplicando el bloque `resource "aws_instance" "monitoring"` para crear `monitoring_2` y `monitoring_3`, luego:
```bash
terraform plan
terraform apply
```

---

## Respuestas a los entregables teóricos

### ¿Las tácticas permiten cumplir los ASRs?

**ASR 1:** *"El sistema en recuperación debe permitir que los usuarios sigan accediendo a los servicios sin recibir mensaje de error del servidor, esto debe ocurrir un 99 % de las veces."*

El circuit breaker **contribuye parcialmente** al cumplimiento de este ASR, pero no lo garantiza por sí solo al 99 %. Con el threshold del 50 % para alarms y 35 % para monitoring, Kong deja de enviar peticiones a las instancias no saludables y responde con un error controlado ("failure to get a peer from the ring-balancer") en lugar de un 500 del servidor. Esto es "fallar con gracia". Sin embargo, cuando el circuito está abierto los usuarios **sí reciben un mensaje de error** (aunque controlado), por lo que el ASR 1 solo se cumpliría completamente si se agrega una respuesta de fallback (por ejemplo, devolver datos cacheados o una página de mantenimiento amigable). Para cumplir el 99 %, se recomienda combinar el circuit breaker con una **táctica de respuesta por defecto (fallback)** en la capa de cliente o en Kong mismo (plugin de response-transformer o una respuesta estática de fallback).

**ASR 2:** *"El usuario debe ser informado de la falla en la página principal máximo una hora después del inicio de la falla."*

Con los health checks activos, Kong detecta el estado de degradación en cuestión de segundos (según los intervalos configurados: 5 s para alarms, 10 s para monitoring). La notificación al usuario final, sin embargo, depende de que la interfaz de la Monitoring App muestre un banner o mensaje de estado cuando el circuit breaker esté abierto. En la implementación actual esto **no ocurre automáticamente**: el usuario recibe el JSON de error de Kong pero la UI no lo traduce en un mensaje legible en la página principal. Para cumplir el ASR 2 sería necesario:
- Agregar lógica en la Monitoring App que detecte la respuesta de error de Kong e informe visualmente en la UI.
- Implementar un mecanismo de alertas (email, Slack, etc.) que notifique al equipo dentro de la primera hora.

### Comparación IaC vs despliegue manual

| Aspecto | Sin IaC (manual) | Con IaC (Terraform) |
|---|---|---|
| **Velocidad** | Lenta: crear cada VM, SG y BD a mano toma horas | Rápida: `terraform apply` despliega todo en minutos |
| **Reproducibilidad** | Propensa a errores: IPs mal escritas, pasos olvidados | Determinista: el mismo archivo produce la misma infraestructura |
| **Versionamiento** | Difícil: la configuración vive en la consola de AWS | Fácil: los `.tf` se versionan en Git como cualquier código |
| **Rollback** | Manual y riesgoso | `terraform destroy` + `terraform apply` de una versión anterior |
| **Documentación** | Implícita (pasos sueltos en un tutorial) | Explícita: el archivo `.tf` **es** la documentación de la infraestructura |
| **Escalado** | Tedioso: repetir los mismos pasos N veces | Trivial: modificar un parámetro de conteo y aplicar |
| **Curva de aprendizaje** | Baja para infraestructura simple | Media: requiere aprender HCL y conceptos de Terraform |

### Ventajas y desventajas de IaC para el proyecto del cliente

**Ventajas:**
- **Automatización completa:** el equipo puede reproducir el ambiente de producción en cualquier cuenta de AWS con un solo comando.
- **Control de cambios:** los cambios de infraestructura pasan por revisión de código (pull request), mejorando la gobernanza.
- **Menor riesgo de error humano:** elimina los pasos manuales repetitivos que son fuente frecuente de inconsistencias entre ambientes.
- **Escalado sencillo:** agregar réplicas de monitoring-app o alarms solo requiere modificar el conteo en el `.tf`.
- **Destrucción limpia:** `terraform destroy` elimina todos los recursos sin dejar huérfanos que generen costos.

**Desventajas:**
- **Curva de aprendizaje:** el equipo debe conocer HCL, el CLI de Terraform y los providers de AWS.
- **Estado sensible:** el archivo `.tfstate` contiene información sensible y debe almacenarse en un backend remoto seguro (S3 + DynamoDB para locking); si se pierde o corrompe, Terraform pierde el rastro de la infraestructura real.
- **Complejidad inicial:** para proyectos pequeños o pilotos de corta duración, la inversión en IaC puede no justificarse frente al costo de configurarla correctamente.
- **Drift:** si alguien modifica recursos manualmente en la consola de AWS, el estado de Terraform queda desincronizado, lo que puede causar errores en el próximo `apply`.

---

## Prueba del circuit breaker (escenarios)

### Escenario 1 – Sistema normal (3/3 instancias sanas)
- Todas las instancias de alarms ejecutándose.
- Las peticiones a `/alarms` responden correctamente y Kong las distribuye en round-robin entre las 3 instancias.
- Los health checks en `/health/` retornan 200 en las tres terminales.

### Escenario 2 – 1 instancia caída (2/3 = 66 % sanas, por encima del threshold 50 %)
- Se detiene Django en una instancia (Ctrl+C).
- Kong detecta la instancia no sana después de 2 fallos TCP con intervalo de 5 s.
- El servicio **sigue respondiendo** con normalidad; Kong solo enruta a las 2 instancias sanas.
- El circuit breaker **NO se abre** porque 66 % > 50 %.

### Escenario 3 – 2 instancias caídas (1/3 = 33 % sanas, por debajo del threshold 50 %)
- Se detiene Django en una segunda instancia.
- Kong detecta que solo el 33 % de instancias está sano (< threshold 50 %).
- El circuit breaker **se abre**: Kong devuelve `{"message": "failure to get a peer from the ring-balancer"}` a todos los clientes.
- La instancia sana restante **no recibe peticiones** (el circuito está abierto).

### Recuperación
- Se reinicia Django en una instancia previamente detenida.
- Kong necesita que la instancia acumule 2 respuestas exitosas en `/health/` (con intervalos de 5 s) para considerarla sana.
- Una vez el porcentaje de instancias sanas supera el 50 %, el circuit breaker se cierra y las peticiones vuelven a fluir.

---

## Destruir infraestructura (evitar costos)

```bash
cd ~/ISIS2503-MonitoringApp/circuit-breaker
terraform destroy   # ingresar "yes"
```
