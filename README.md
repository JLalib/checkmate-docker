# Checkmate Docker Setup

Monitorización de infraestructura auto-hospedada con interfaz moderna y notificaciones multi-canal.

[![GitHub](https://img.shields.io/badge/GitHub-Repositorio-blue)](https://github.com/JLalib/checkmate-docker)
[![Docker](https://img.shields.io/badge/Docker-Imagen-blue)](https://ghcr.io/bluewave-labs/checkmate)
[![License](https://img.shields.io/badge/Licencia-AGPLv3-blue)](https://github.com/bluewave-labs/checkmate/blob/main/LICENSE)

## 📋 Descripción general

Checkmate es una plataforma de monitorización de infraestructura de código abierto y auto-hospedada. Diseñada para rastrear uptime de servidores, tiempos de respuesta, métricas de hardware e incidentes en tiempo real, ofrece visualizaciones hermosas y notificaciones multi-canal sin depender de servicios de terceros.

## ✨ Características principales

- **Monitorización de uptime**: HTTP/HTTPS, Ping, SSL, puertos y servidores de juegos con verificaciones cada minuto.
- **PageSpeed**: Monitoriza la velocidad de página con integración de Google PageSpeed Insights.
- **Monitor Docker**: Monitorea contenedores Docker conectando el socket del daemon del host.
- **Infraestructura (Capture)**: CPU, RAM, disco, temperatura e I/O de red mediante el agente opcional Capture.
- **Páginas de estado**: 4 temas visuales para páginas de estado públicas personalizables.
- **Notificaciones multi-canal**: Email, Discord, Slack, PagerDuty, Matrix, Teams, Telegram, SMS, Webhooks.
- **Incidentes automáticos**: Creación y resolución automática de incidentes basada en umbrales configurables.
- **JSON query monitoring**: Monitoriza endpoints de API extrayendo y validando valores específicos de JSON.
- **Multi-lenguaje**: Soporta 16 idiomas, incluyendo español, inglés, chino, árabe, alemán y francés.
- **Programación de mantenimiento**: Horarios de mantenimiento planificados para evitar alertas falsas durante actualizaciones.
- **Self-hosted completo**: Datos propios, código abierto bajo licencia AGPL-3.0. Sin dependencias de SaaS externas.
- **Alta performance**: Probado con más de 1000 monitores activos sin cuellos de botella de rendimiento.

## 📋 Requisitos del sistema

- Docker y Docker Compose instalados
- 512 MB de RAM mínimo (solo Checkmate), 1+ GB recomendado con MongoDB/Redis
- 5+ GB de disco para persistencia de MongoDB
- Puerto 52345 disponible (por defecto)
- Docker Compose Versión v2+ recomendada

> ⚠️ **Nota importante**: Para monitorear contenedores Docker del host, es necesario montar el socket de Docker (`/var/run/docker.sock`) en modo solo lectura.

## 🐳 Instalación

### Docker Compose (Recomendado)

Crea un archivo `docker-compose.yml` con el siguiente contenido:

```yaml
version: '3.8'

services:
  mongo:
    image: mongo:5
    container_name: checkmate-mongo
    restart: unless-stopped
    volumes:
      - mongo_data:/data/db

  redis:
    image: redis:7-alpine
    container_name: checkmate-redis
    restart: unless-stopped
    volumes:
      - redis_data:/data

  checkmate:
    image: ghcr.io/bluewave-labs/checkmate:latest
    container_name: checkmate
    restart: unless-stopped
    ports:
      - "52345:52345"
    environment:
      - DATABASE_URL=mongodb://mongo:27017/checkmate
      - REDIS_URL=redis://redis:6379
      - UPTIME_APP_API_BASE_URL=http://localhost:52345/api/v1
      - UPTIME_APP_CLIENT_HOST=http://localhost:52345
      - CLIENT_HOST=http://localhost:52345
    depends_on:
      - mongo
      - redis
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro

volumes:
  mongo_data:
  redis_data:
```

Luego, inicia los servicios:
```bash
docker compose up -d
```

## ⚙️ Configuración

### Variables de entorno principales

| Variable | Valor por defecto | Descripción |
|----------|-------------------|-------------|
| `DATABASE_URL` | `mongodb://mongo:27017/checkmate` | URL de conexión a MongoDB |
| `REDIS_URL` | `redis://redis:6379` | URL de conexión a Redis |
| `UPTIME_APP_API_BASE_URL` | `http://localhost:52345/api/v1` | URL base de la API |
| `UPTIME_APP_CLIENT_HOST` | `http://localhost:52345` | Host del cliente para enlaces de notificación |
| `CLIENT_HOST` | `http://localhost:52345` | Host del cliente |

### Configuración avanzada

- **Monitoreo de Docker**: El `docker-compose.yml` proporcionado ya incluye el montaje del socket de Docker para monitorear contenedores locales.
- **Dominio personalizado**: Si despliegas en un servidor remoto, cambia `localhost` por la IP o el dominio del servidor en las variables de entorno.
- **HTTPS con Caddy**: Ver la sección de acceso remoto seguro.

## 🚀 Primeros pasos

1. **Acceder a la interfaz web**
   - Abre en tu navegador: `http://localhost:52345`
   - Regístrate y crea tu primera cuenta de administrador.

2. **Crear tu primer monitor HTTP**
   - Ve a **Uptime** en el sidebar.
   - Haz clic en **Create monitor**.
   - Selecciona **HTTP/HTTPS**, introduce la URL y el intervalo de checks (1-5 min recomendado).

3. **Configurar notificaciones**
   - Ve a **Notifications** en el sidebar.
   - Crea una notificación eligiendo el canal deseado (Telegram, Discord, Slack, etc.) y configura las credenciales.

## 💡 Casos de uso

- **Homelab**: Monitoreo de servicios autoalojados (Plex, Nextcloud, Home Assistant).
- **Desarrollo**: Vigilancia de APIs, entornos de prueba y webhooks.
- **Pequeñas empresas**: Alternativa a soluciones SaaS costosas con control total de datos.
- **DevOps**: Integración con PagerDuty o Slack para alertas críticas.

## 🔒 HTTPS con Caddy (acceso remoto seguro)

### Configuración Caddyfile

```caddy
checkmate.tudominio.com {
    reverse_proxy localhost:52345
}
```

> **Importante**: Si accedes vía HTTPS (con Caddy), deja las variables de entorno con `http://`. Checkmate detectará el protocolo de la solicitud y gestionará el login correctamente.

## 🛠️ Gestión y mantenimiento

### Ver registros
```bash
docker compose logs -f
```

### Actualizar a la última versión
```bash
docker compose pull
docker compose up -d
```

### Copia de seguridad de MongoDB
```bash
docker exec checkmate-mongo mongodump --db checkmate --out /backup
```

### Restaurar MongoDB
```bash
docker exec -i checkmate-mongo mongorestore --db checkmate /backup/checkmate
```

## 📝 Licencia

Este proyecto se basa en [Checkmate](https://github.com/bluewave-labs/checkmate) que está licenciado bajo la [GNU AGPLv3](https://github.com/bluewave-labs/checkmate/blob/main/LICENSE).

---

> ✨ **Nota**: Este repositorio contiene la configuración Docker y documentación extraída del tutorial de Genbyte: [cómo instalar Checkmate en Docker](https://genbyte.blogspot.com/2026/05/como-instalar-checkmate-en-docker.html)
