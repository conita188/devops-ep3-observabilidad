# Microservicio de Productos — Arquitectura DevSecOps, Orquestación Kubernetes, Istio y Observabilidad CloudWatch

Implementación integral de un ciclo de vida **DevSecOps** de extremo a extremo para un microservicio REST desarrollado en **Node.js / Express**, incorporando integración continua con análisis estático y de vulnerabilidades, empaquetado seguro en **Docker Hub**, despliegue continuo sobre **Kubernetes** con autoescalado horizontal (**HPA**), gestión de tráfico y resiliencia mediante **Istio Service Mesh**, y telemetría centralizada hacia **Prometheus** y **AWS CloudWatch Container Insights**.

---

## 1. Arquitectura de la Solución

### Flujo CI/CD DevSecOps y Despliegue Continuo

```mermaid
flowchart LR
    DEV[Developer / Feature Branch] -->|Pull Request| DEV_BR[develop]
    DEP[Dependabot] -->|Actualizaciones semanales| DEV_BR
    DEV_BR -->|Pull Request a main| CI

    subgraph CI [Pipeline CI - GitHub Actions]
        TEST[Docker Build & Jest Unit Tests] --> SEC[Gitleaks + Snyk + SonarCloud Quality Gate]
        SEC -->|Push a main| HUB[(Docker Hub: mantita1888/devops-observabilidad)]
    end

    HUB -->|Trigger post-merge| CD

    subgraph CD [Pipeline CD - Kubernetes & Smoke Tests]
        K8S[Validación YAML + Clúster Kubernetes] --> DEPLOY[Rollout Deployment + Service + HPA + CloudWatch Config]
        DEPLOY --> SMOKE[Pruebas de Aceptación HTTP + Métrica de Tiempo]
    end
```

### Arquitectura en Tiempo de Ejecución (Kubernetes + Istio + Observabilidad)

```mermaid
flowchart TB
    CLIENT[Cliente Externo HTTP] --> GW[Istio IngressGateway :80]
    GW --> VS[VirtualService: Routing, Timeout 5s & 3 Retries]
    VS --> DR[DestinationRule: ConnectionPool & Circuit Breaker]
    DR --> SVC[Kubernetes Service ClusterIP :3000]

    subgraph PODS [Kubernetes Deployment: devops-api]
        P1[Pod v1 - Replicas min: 2]
        P2[Pod v1 - Replicas max: 6]
    end

    SVC --> P1
    SVC --> P2
    HPA[HorizontalPodAutoscaler CPU > 50%] -.->|Escala réplicas| PODS

    PODS -->|/metrics| PROM[Prometheus / CloudWatch EMF Agent]
    PODS -->|Container Logs| FB[Fluent Bit]
    PROM --> CW[(AWS CloudWatch Container Insights)]
    FB --> CW
```

---

## 2. Estructura del Repositorio

```text
devops-ep3-observabilidad/
├── .github/
│   ├── dependabot.yml                 # Gobernanza automatizada de dependencias (npm y GitHub Actions)
│   └── workflows/
│       ├── ci.yml                     # Build Docker, pruebas unitarias, Gitleaks, Snyk, SonarCloud y push a Docker Hub
│       └── deploy.yml                 # Validación declarativa, despliegue en Kubernetes y pruebas de aceptación
├── istio/
│   └── traffic-management.yaml        # Gateway, VirtualService (retries/timeouts) y DestinationRule (circuit breaker)
├── kubernetes/
│   ├── deployment.yaml                # Deployment con probes (/health), límites de recursos y anotaciones Prometheus
│   ├── service.yaml                   # Servicio interno ClusterIP en puerto 3000
│   └── hpa.yaml                       # HorizontalPodAutoscaler (2 a 6 réplicas al 50% de uso de CPU)
├── monitoring/
│   └── prometheus.yml                 # Configuración de scraping local para Prometheus
├── observability/
│   └── cloudwatch-agent.yaml          # Namespace amazon-cloudwatch, Prometheus EMF processor y Fluent Bit
├── src/
│   ├── app.js                         # API REST Express e instrumentación de métricas HTTP
│   ├── metrics.js                     # Registro de contadores e histogramas con prom-client
│   └── server.js                      # Punto de entrada del servidor HTTP
├── tests/
│   └── app.test.js                    # Pruebas unitarias y de integración con Jest y Supertest
├── compose.yaml                       # Entorno local con API + Prometheus
├── Dockerfile                         # Imagen endurecida basada en node:20-alpine ejecutada como usuario no-root
├── .dockerignore                      # Exclusión de archivos innecesarios en el contexto de build
└── sonar-project.properties           # Configuración de análisis estático y cobertura LCOV para SonarCloud
```

---

## 3. Endpoints del Microservicio

| Método | Ruta | Descripción | Código esperado |
| :--- | :--- | :--- | :---: |
| `GET` | `/` | Verifica disponibilidad general del microservicio | `200 OK` |
| `GET` | `/health` | Sonda utilizada por `livenessProbe` y `readinessProbe` en Kubernetes | `200 OK` |
| `GET` | `/products` | Lista el catálogo completo de productos | `200 OK` |
| `POST` | `/products` | Registra un nuevo producto validando `name` y `price` | `201 Created` |
| `GET` | `/metrics` | Expone métricas en formato OpenMetrics/Prometheus (`http_requests_total`, `http_request_duration_seconds`) | `200 OK` |

---

## 4. Pipeline CI/CD y Controles DevSecOps

1. **Construcción y Pruebas en Contenedor (`build-and-test`):** Construye la imagen Docker sobre `node:20-alpine` (ejecutada bajo el usuario sin privilegios `node`) y corre la suite de pruebas unitarias dentro del contenedor aislado.
2. **Seguridad y Calidad de Código (`security-and-quality`):**
   * **Secret Scanning (`Gitleaks`):** Analiza el historial de commits para prevenir exposición de credenciales o tokens.
   * **Análisis de Dependencias (`Snyk`):** Evalúa vulnerabilidades conocidas en paquetes `npm` con umbral de severidad crítica (`--severity-threshold=critical`).
   * **Análisis Estático y Cobertura (`SonarCloud`):** Evalúa deuda técnica, *bugs*, *security hotspots* y cobertura `lcov.info` bajo el proyecto `conita188_devops-ep3-observabilidad`, bloqueando el merge si no aprueba el **Quality Gate**.
3. **Publicación de Artefacto (`publish-dockerhub`):** Tras aprobar las validaciones en `main`, publica la imagen verificada en Docker Hub (`mantita1888/devops-observabilidad:latest` y etiquetada con el SHA del commit).
4. **Despliegue Continuo y Pruebas de Aceptación (`deploy-and-verify`):**
   * Valida la sintaxis YAML de todos los manifiestos declarativos (`kubernetes/`, `istio/`, `observability/`).
   * Levanta un clúster Kubernetes (`kind`), aplica `Deployment`, `Service`, `HPA` y `amazon-cloudwatch`, y verifica el estado saludable del *rollout*.
   * Ejecuta pruebas funcionales automáticas (*Smoke Tests*) contra `/health`, `GET /products`, `POST /products` y `/metrics`.
   * Registra y publica el tiempo total de despliegue como artefacto (`deployment-time`) y resumen de ejecución.

---

## 5. Orquestación, Resiliencia y Observabilidad

* **Autoescalado Horizontal (`kubernetes/hpa.yaml`):** Configurado con `autoscaling/v2` para mantener un mínimo de **2 réplicas** y escalar automáticamente hasta **6 réplicas** cuando la utilización promedio de CPU supere el **50%** (sobre una solicitud base de `100m` CPU por pod).
* **Malla de Servicios Istio (`istio/traffic-management.yaml`):**
  * **Gateway & VirtualService:** Enruta tráfico HTTP hacia `devops-api-service`, aplica un *timeout* máximo de `5s` y hasta `3` reintentos automáticos (`perTryTimeout: 2s`) ante errores `5xx`, fallos de conexión o `refused-stream`.
  * **DestinationRule:** Limita el *pool* de conexiones (`maxConnections: 100`) y activa *Circuit Breaking* (`outlierDetection`) expulsando temporalmente pods que acumulen 3 errores `5xx` consecutivos.
* **Observabilidad Híbrida (`observability/cloudwatch-agent.yaml`):** Configura **CloudWatch Container Insights** con extracción de métricas Prometheus en formato EMF (*Embedded Metric Format*) y recolección de logs de contenedores mediante **Fluent Bit** hacia la región `us-east-1`.

---

## 6. Ejecución Local y Prueba de Estrés del HPA

### Ejecución local con Docker Compose

```bash
docker compose up -d --build
curl http://localhost:3000/health
curl http://localhost:3000/metrics
```

### Validación de Autoescalado (HPA) en Kubernetes

En un clúster Kubernetes con `metrics-server` habilitado:

```bash
# 1. Aplicar manifiestos de Kubernetes y observabilidad
kubectl apply -f kubernetes/
kubectl apply -f observability/cloudwatch-agent.yaml

# 2. Generar carga HTTP sostenida para superar el 50% de CPU
kubectl run load-generator --rm -i --tty --image=busybox:1.28 -- \
  /bin/sh -c "while true; do wget -q -O- http://devops-api-service:3000/products; done"

# 3. En otra terminal, observar el escalado dinámico de 2 a 6 réplicas
kubectl get hpa devops-api-hpa -w
```

---

## 7. Estrategia de Ramas (GitFlow)

* **`main`:** Rama productiva protegida mediante *Ruleset*; requiere Pull Request aprobado, estado verde en los checks de CI/DevSecOps y aprobación del **Quality Gate** de SonarCloud.
* **`develop`:** Rama de integración donde convergen las ramas de funcionalidades (`feature/*`, `docs/*`) y las actualizaciones automatizadas de **Dependabot**.
