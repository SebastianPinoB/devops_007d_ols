# Justificacion y desarrollo de entrega

## Estructura del proyecto

- `productos_ev1/`: aplicación Spring Boot (controladores, servicios, repositorio, modelo, manejo de excepciones y pruebas unitarias/de aplicación).
- `productos_ev1/k8s/`: manifiestos de Kubernetes (`deploy.yaml` y `service.yaml`).
- `.github/workflows/pipeline-prueba.yml`: pipeline de CI/CD en GitHub Actions.
- `Dockerfile` y `docker-compose.yml`: construcción multi-etapa y levantamiento local con base de datos MySQL.
- `.env`: variables de entorno para ejecución local con Docker Compose *(no subir credenciales reales a repositorios públicos)*.
- `monitoring/`: configuración declarativa de observabilidad (`prometheus.yml` para recolección de métricas y `grafana-dashboard.json` para visualización en paneles).
  
## Resumen

La entrega consta de una api sencilla. Esta fue desarrollada bajo la estrategia de desarollo trunk-based principalmente debido a la simplicidad del proyecto, sin embargo hay otros factores que se consideraron a la hora de la eleccion, por ejemplo la alineacion con la cultura de integracion y entrega continua (CI/CD) que se requeria para esta entrega. De esta manera los avances fueron pequeños, los cuales despues de ser subidos (pusheados) a su branch correspondiente se mergearon a la rama principal. 
Ademas esta metodologia de trabajo disminuye los conflictos de fusion masivos (merges).

**Tecnologías:**
* Springboot 4.1.1
* java 21
* Maven

**dependencias:**
* Sporing web
* Spring data jpa
* H2 database
* Validation

## Estrategia de ramas y flujo de trabajo

El desarrollo se trabajó bajo un enfoque ágil con ramas principales y temporales (`feature/*` y `hotfix/*`) integradas mediante *Pull Requests* y *merges* hacia las ramas base (`develop` y `main`), buscando avances incrementales y menor conflicto de integración.

> Nota: las ramas temporales utilizadas durante el desarrollo fueron eliminadas tras su integración; la trazabilidad de cambios queda respaldada en el historial de commits y *pull requests* del repositorio.

Para ejecutar el proyecto de forma local:

- [Git](https://git-scm.com/)
- [Docker Engine](https://docs.docker.com/get-docker/) y [Docker Compose](https://docs.docker.com/compose/) (v2+)
- [Java 21](https://adoptium.net/) y [Maven](https://maven.apache.org/) (o `./mvnw` / `mvnw.cmd`) para ejecución directa sin contenedores

## Sobre automatizacion (CI/CD)

El rol de la automatizacion dentro de un proceso de CI/CD a la hora de desarrollar software es actuar como el motor y el orquestador invisible que se encarga de ejecutar las tareas repetitivas de forma autonoma, es decir sin intervencion humana directa. En este caso el proceso que se automatizo es super sencillo:

1. Verifica el contenido del repositorio
2. Verificar la version de Node
3. Configura Java JDK
4. Ejecuta comandos de prueba
5. Compila e instala dependencias con Maven

---

## Despliegue y consideraciones técnicas

- **Observabilidad y métricas (`monitoring/`):** se incluye la configuración declarativa base para monitoreo y dashboards mediante **Prometheus** (`prometheus.yml`, configurado para recolectar métricas cada 15s desde `/actuator/prometheus`) y **Grafana** (`grafana-dashboard.json`, con paneles para disponibilidad del servicio, tasa de peticiones HTTP y uso de memoria JVM), lista para integrarse al entorno de ejecución con Spring Boot Actuator habilitado.
- **Seguridad:** el pipeline incorpora escaneo de secretos con **Gitleaks** y análisis de dependencias con **Snyk**. Como mejora para un entorno productivo real, se recomienda migrar las credenciales de `deploy.yaml` hacia *Kubernetes Secrets*.
---

## Configuración de Variables de Entorno

El proyecto utiliza un archivo de variables de entorno `.env` para evitar exponer credenciales en el código fuente.

1. Crea un archivo `.env` en la raíz del proyecto basándote en la siguiente estructura[cite: 3]:

```env
# Variables MySQL
MYSQL_ROOT_PASSWORD=root_password
MYSQL_DATABASE=mydatabase
MYSQL_USER=myuser
MYSQL_PASSWORD=mypassword

# Puerto backend
BACKEND_PORT=8080
