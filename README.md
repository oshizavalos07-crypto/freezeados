# Freezeados — Página del equipo

## Integrantes
- Andrew Gonzalo Condori Avalos
- Jomel Dario Siñani Orellana

## Descripción
Página web estática que presenta al equipo **Freezeados**, estudiantes universitarios de Ingeniería, desarrollada como parte de la práctica de **Tecnologías Emergentes I — Contenedores con Docker**. Muestra el nombre del equipo, una breve descripción, y tarjetas interactivas con el perfil y las habilidades de cada integrante.

Este proyecto será posteriormente empaquetado en un contenedor Docker, publicado en un puerto específico del host y sincronizado con el código fuente mediante volúmenes durante el desarrollo (Etapas 3 en adelante de la guía de práctica).

## Tecnologías utilizadas
- **HTML5** — estructura de la página
- **CSS3** — estilos, animaciones y diseño responsivo (sin frameworks)
- **JavaScript (vanilla)** — interacción de las tarjetas y animación de fondo (Canvas API)
- **Docker** — contenerización y despliegue del sitio (etapas siguientes)

## Estructura del repositorio
```
.
├── index.html      # Página principal del equipo
└── README.md        # Este archivo
```

## Cómo ejecutar localmente
Simplemente abrir `index.html` en cualquier navegador moderno. No requiere instalación ni dependencias.
