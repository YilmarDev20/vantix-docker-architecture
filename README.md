# Vantix POS & Zarely Storefront - Docker Compose Architecture

Arquitectura contenerizada y endurecida en producción para el ecosistema retail **Vantix POS** y la tienda e-commerce **Zarely Moda & Accesorios** (`zarelymodayaccesorios.com`).

## Servicios Orquestados (Red aislada `vantix_net`)
- **`vantix-api`**: API REST en Spring Boot (`eclipse-temurin:21-jre-alpine`) ejecutándose como usuario sin privilegios (`appuser`) en `127.0.0.1:8080`, con ajuste JVM `-Xms128m -Xmx384m` (`limit: 480M`), `healthcheck` activo, persistencia multimedia (`/var/www/vantix-pos/uploads:/app/uploads`) y conexión a PostgreSQL (`vantix_pos_db`) vía `host.docker.internal`.
- **`vantix-storefront`**: Tienda web SSR en Next.js 16 (`node:20-alpine`) ejecutándose como usuario `node` en `127.0.0.1:3000` (`limit: 220M`), vinculada al Proxy Inverso Nginx del host con Cloudflare SSL.
- **`vantix-pos-web`**: Interfaz administrativa POS en React SPA servida con `nginx:alpine` en `127.0.0.1:8083` (`limit: 48M`), con compresión `gzip`, caché en `/assets/` y bloqueo de archivos ocultos.

## Buenas Prácticas Aplicadas
1. **Aislamiento de Red:** Todos los contenedores operan en `vantix_net` y exponen puertos únicamente hacia `127.0.0.1` (accesibles solo mediante el Reverse Proxy Nginx del host).
2. **Principio de Menor Privilegio:** Ningún servicio corre como `root` (`appuser` en backend, `node` en storefront).
3. **Resiliencia y Arranque Ordenado:** Los frontends esperan a que `vantix-api` reporte estado `healthy`.
4. **Control de Recursos (FinOps):** Límites explícitos de RAM (`deploy.resources.limits`) calibrados para VPS de 1 GB.
5. **Optimización de Build:** Archivos `.dockerignore` en `backend/` y `/var/www/vantix-storefront-web/` para evitar contextos pesados.

## Comandos Operativos Frecuentes
- **Desplegar o actualizar tras cambios:**
  `docker compose up -d --build`
- **Verificar estado de salud y puertos:**
  `docker compose ps`
- **Ver logs en tiempo real de la API:**
  `docker compose logs -f vantix-api`
- **Detener servicios sin borrar datos:**
  `docker compose stop`
