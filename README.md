# Proyecto: Currículum Web

## Descripción

Este proyecto consiste en el desarrollo de una página web de currículum utilizando HTML, CSS y JavaScript, desplegada dentro de un contenedor Docker utilizando Nginx.  
La imagen fue publicada en Docker Hub para facilitar su descarga y ejecución.

---

## Estructura del proyecto

```bash
proyecto_cv
│── index.html
│── style.css
│── script.js
│── Dockerfile
│── .dockerignore
│── README.md
│
└── imagenes
    │── logoCV.png
```

---

## Construir la imagen Docker

```bash
docker build -t proyecto_cv:2.0 .
```

---

## Ejecutar el contenedor

```bash
docker run -d -p 8080:80 --name mi_cv proyecto_cv:2.0
```

---

## Acceder al sitio

En el navegador:

```bash
http://localhost:8080
```

---

## Imagen en Docker Hub

Repositorio:

https://hub.docker.com/r/estefanypincha/proyecto_cv

---

## Descargar la imagen

```bash
docker pull estefanypincha/proyecto_cv:2.0
```

---

## Ejecutar la imagen descargada

```bash
docker run -d -p 8080:80 estefanypincha/proyecto_cv:2.0
```