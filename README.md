# Vantix POS & Zarely Storefront - Docker Compose Architecture

Arquitectura contenerizada en produccion para el ecosistema retail **Vantix POS** y la tienda e-commerce **Zarely Moda & Accesorios** (`zarelymodayaccesorios.com`).

## Servicios Orquestados
- **`vantix-api`**: API REST en Spring Boot (Java 21 JRE Alpine) en puerto `8080`, con limites de memoria JVM (`-Xms192m -Xmx448m`), persistencia de archivos multimedia (`/app/uploads`) y conexion a PostgreSQL (`vantix_pos_db`) via `host.docker.internal`.
- **`vantix-storefront`**: Tienda web SSR en Next.js (`node:20-alpine`) en puerto `3000`, enlazada mediante proxy inverso HTTPS con Cloudflare SSL.
- **`vantix-pos-web`**: Interfaz administrativa POS en React SPA servida con `nginx:alpine` en puerto `8083`.

## Despliegue
1. Colocar `app.jar` en `backend/` y configurar `.env` a partir de `.env.example`.
2. Ejecutar `docker compose up -d --build`.
3. Verificar estado con `docker compose ps`.
