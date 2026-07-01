# Innovatech Frontend

Frontend estático (HTML + JS) servido con nginx, para la EP3 (ISY1101 — Introducción a Herramientas DevOps).

## Qué hace

Muestra una página simple que consulta al backend en `/api/status` y despliega la respuesta en pantalla. Sirve como evidencia visual de la comunicación Frontend → Backend a través del ALB.

## Cómo correrlo localmente

```bash
docker build -t frontend-local .
docker run -p 8080:80 frontend-local
# abrir http://localhost:8080
```

Nota: en local, si el backend corre en otro contenedor/puerto, usa `docker-compose.yml` (en la raíz del proyecto) para levantar ambos servicios conectados.

## Variables de entorno

Este servicio no requiere variables de entorno ni secretos: es contenido estático servido por nginx.

## Arquitectura de despliegue

```
Internet → ALB (puerto 80, ruta por defecto) → ECS Fargate Service (frontend-service)
                                                  → Task Definition (imagen desde ECR)
                                                  → CloudWatch Logs (/ecs/innovatech-frontend)
```

Las peticiones a `/api/*` desde este frontend son enrutadas por el mismo ALB, mediante una regla de listener, hacia el `backend-service` (comunicación vía ALB, no DNS interno directo).

## Pipeline CI/CD

Definido en `.github/workflows/deploy.yml`. Se dispara con cada `push` a `main`:
1. Build de la imagen Docker (nginx + contenido estático).
2. Push a Amazon ECR.
3. Actualización de la Task Definition de ECS con la nueva imagen.
4. Deploy al servicio ECS y espera a que quede estable.

## Problemas encontrados

_(Completar durante el desarrollo.)_
