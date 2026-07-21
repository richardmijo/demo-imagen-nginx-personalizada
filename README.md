# Demo rápida: GitHub Actions + Docker Hub

Este proyecto no usa Node, npm ni dependencias externas durante la construcción. Solo copia una página HTML dentro de `nginx:alpine`.

## 1. Mostrar Nginx oficial

```bash
docker run -d --name nginx-oficial -p 8080:80 nginx:alpine
```

Abrir: http://localhost:8080

## 2. Construir la imagen personalizada

Desde esta carpeta:

```bash
docker build -t mi-web-actions:local .
```

## 3. Ejecutarla sin conflicto de puertos

```bash
docker run -d --name mi-web -p 8081:80 mi-web-actions:local
```

Abrir: http://localhost:8081

Los dos contenedores pueden funcionar al mismo tiempo:

- Nginx oficial: host 8080 → contenedor 80
- Web personalizada: host 8081 → contenedor 80

## 4. Comprobar

```bash
docker ps
curl http://localhost:8081
```

## 5. Limpiar

```bash
docker rm -f nginx-oficial mi-web
```

## 6. GitHub Actions

Crear en GitHub:

Variable:

- `DOCKERHUB_USERNAME`

Secret:

- `DOCKERHUB_TOKEN`

Crear en Docker Hub el repositorio:

- `mi-web-actions`

Al hacer push a `main`, GitHub Actions:

1. Construye la imagen.
2. Ejecuta un contenedor de prueba.
3. Comprueba la página con `curl`.
4. Publica `latest` y una etiqueta numérica.
