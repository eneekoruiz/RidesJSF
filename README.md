# RidesJSF

Ejercicio minimo de introduccion a Jakarta Faces. El repositorio contiene una vista XHTML con un formulario, un boton de accion y un texto enlazados mediante Expression Language.

## Estado

La vista `Hasierak.xhtml` hace referencia al bean `miBean`, pero su implementacion no esta incluida en el repositorio. Por ese motivo, el proyecto sirve como punto de partida para practicar JSF y no como una aplicacion completa.

El `pom.xml` genera un archivo WAR con Jakarta Faces 3, Servlet 5 y CDI 3. Para desplegarlo se necesita Java 11 o posterior, Maven y un servidor compatible con Jakarta EE 9.

```bash
mvn package
```

El WAR resultante se genera en `target`. Para que la vista sea funcional es necesario implementar primero el bean que exponga `accion` y `mensaje`.

## Arquitectura

El repositorio conserva una vista XHTML que envia sus campos a un bean JSF llamado `miBean`. La implementacion Java de ese bean no esta incluida, por lo que el flujo de servidor y la persistencia no pueden ejecutarse ni verificarse desde este repositorio.

## Documentacion

La [documentacion en DeepWiki](https://deepwiki.com/eneekoruiz/RidesJSF) complementa este resumen con una vista de los archivos del proyecto.
