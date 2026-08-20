# Hola Mundo Flask en Docker

Aplicación mínima "Hola Mundo" con Flask y Docker.

Build local de la imagen:

```bash
docker build -t luismendezz/practica:tagname .
```

Subir la imagen a Docker Hub:

```bash
docker login
docker push luismendezz/practica:tagname
```

Después de subir, pega aquí la URL de la imagen en Docker Hub, por ejemplo:

https://hub.docker.com/r/luismendezz/practica
