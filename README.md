# RidesJSF · Arquetipo Base Jakarta Faces

Proyecto base y arquetipo Maven para el desarrollo y despliegue de aplicaciones web empresariales con Jakarta Server Faces (JSF).

- **Documentación de arquitectura:** [DeepWiki - RidesJSF](https://deepwiki.com/eneekoruiz/RidesJSF)

## Características

- Estructura estándar de directorios Maven para aplicaciones web WAR (`src/main/webapp`).
- Configuración base del descriptor de despliegue `web.xml` para Jakarta Faces.
- Vista de bienvenida y navegación inicial en Facelets (`Hasierak.xhtml`).

## Stack Técnico

- **Lenguaje:** Java 17+
- **Tecnología Web:** Jakarta Server Faces (JSF)
- **Construcción:** Apache Maven (empaquetado WAR)

## Compilación

```bash
git clone https://github.com/eneekoruiz/RidesJSF.git
cd RidesJSF

mvn clean package
```
