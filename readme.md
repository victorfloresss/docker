# Documentacion docker
- Version instalada docker
``` docker --version ```

- Informacion de docker
```docker info ```

# Imagen
- Descargar una Imagen
``` docker pull [nombre imagen: version] ```

- Ver listado de imagenes
``` docker images ```

- Eliminar una imagen
``` docker rmi [nombre/id] ```

- Construir una imagen desde un Dockerfile
``` docker build -t [nombre] [ubicacion]. ```

## Contenedores 
- Crea y ejecutar contenedor 
``` docker run -d --name [nombre contenedor] -p [host contenedor] mi-imagen```

- Listar contenedores activos
``` docker ps ```

- Listar todos los contenedores
``` docker ps -a ```

- Detener un contenedor
``` docker stop [nombre/id] ```

- Elimanr contenedor detenidi
``` docker rm [nombre/id] ```

- Iniciar un contenedor
``` docker start [nombre/id]```

- Reiniciar contenedor
``` docker restart [nombre/id]```

- Borrar imagenes, contenedores detenidos
``` docker system prune ```
# Docker compose

- Levantar servicios definidos en el docker-compose 
``` docker compose up -d```

- Detener servicios
``` docker compose down -d```
