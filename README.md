# Tienda Innovatech — Backend

API REST Backend de Tienda Innovatech Chile, desplegada en AWS EC2 mediante contenedores Docker.

## Tecnologías
- Node.js 18 + Express
- PostgreSQL (pg)
- Docker multi-stage build
- GitHub Actions CI/CD

## Estructura del proyecto
app/
├── Dockerfile          # Multi-stage: builder + runtime usuario no root
├── docker-compose.yml  # Stack de servicios
├── index.js            # API REST principal
├── package.json        # Dependencias
└── .github/
└── workflows/
└── deploy.yml  # Pipeline CI/CD


## Endpoints disponibles
| Método | Ruta | Descripción |
|--------|------|-------------|
| GET | /health | Estado del servicio |
| GET | /productos | Listado de productos |

## Cómo ejecutar localmente
```bash
docker build -t tienda-backend .
docker run -d --name tienda-backend -p 3000:3000 \
  -e DB_HOST=IP_BD \
  -e DB_PORT=5432 \
  -e DB_NAME=tienda \
  -e DB_USER=admin \
  -e DB_PASSWORD=admin123 \
  tienda-backend
```

## Pipeline CI/CD
El pipeline se activa automáticamente al hacer push en la rama `deploy`:
1. Construye la imagen Docker
2. Publica en Docker Hub
3. Despliega en instancia APP EC2

## Variables de entorno
| Variable | Descripción |
|----------|-------------|
| DB_HOST | IP privada de BD EC2 |
| DB_PORT | Puerto PostgreSQL (5432) |
| DB_NAME | Nombre de la base de datos |
| DB_USER | Usuario de la base de datos |
| DB_PASSWORD | Contraseña de la base de datos |
| DOCKERHUB_USERNAME | Usuario de Docker Hub |
| DOCKERHUB_TOKEN | Token de acceso Docker Hub |
| EC2_HOST | IP pública de APP EC2 |
| EC2_SSH_KEY | Clave privada SSH para acceso a EC2 |

## Arquitectura
El Backend se comunica con la Base de Datos mediante IP privada de AWS,
manteniéndose en subred privada sin acceso directo desde Internet.
