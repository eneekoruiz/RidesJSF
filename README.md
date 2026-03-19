# RidesJSF (Introduction to Jakarta Faces)

![Java](https://img.shields.io/badge/Java-11-ED8B00?style=for-the-badge&logo=java&logoColor=white)
![JSF](https://img.shields.io/badge/JSF-Jakarta_Faces_3.0-007396?style=for-the-badge&logo=java&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-Build_Tool-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

An introductory web application developed for the Software Engineering course. The primary goal of this repository is to demonstrate a foundational understanding of the Jakarta EE stack, specifically focusing on the Model-View-Controller (MVC) pattern using Jakarta Faces (JSF) 3.0 and Contexts and Dependency Injection (CDI).

## Core concepts explored

* **MVC Architecture:** Separation of the view layer (`Hasierak.xhtml`) from the business logic handled by backing beans.
* **Jakarta Faces (JSF 3.0):** Understanding the JSF request processing lifecycle, rendering components (`h:form`, `h:commandButton`, `h:outputText`), and using Expression Language (EL) to bind view elements to server-side properties.
* **CDI & Managed Beans:** Utilizing Weld (CDI 3.0) for dependency injection, managing bean scopes, and handling user actions directly from the UI.
* **Build and Deployment:** Configuring Maven (`pom.xml`) to package the application as a Web Archive (`.war`) and deploying it to a servlet container (e.g., Tomcat, WildFly).

## Project Structure and Configuration

This project serves as a baseline for configuring a Java enterprise environment in Eclipse IDE:

1. **View Layer:** Located in `src/main/webapp`, containing Facelets (`.xhtml`) that define the user interface.
2. **Configuration Files:** Includes `.settings`, `.classpath`, and `.project` to ensure a consistent Eclipse WTP (Web Tools Platform) setup across development environments, including facets for Java 11 and web development.
3. **Build System:** The `pom.xml` handles the inclusion of the Jakarta Servlet 5.0 and JSF 3.0 APIs, ensuring a clean compilation and WAR assembly.

## What I learned

This exercise was a crucial stepping stone to understanding component-based web frameworks in Java. It taught me how the server manages state between HTTP requests using managed beans, how to trigger server-side methods from frontend components, and the importance of a properly configured `pom.xml` and IDE deployment descriptor (`org.eclipse.wst.common.component`) for enterprise applications.
