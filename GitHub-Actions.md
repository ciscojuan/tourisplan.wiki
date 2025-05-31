## GitHub Actions
**GitHub Actions** es una herramienta de GitHub que nos ayuda a automatixzar tareas relacionadas a nuestro repositorio.
- **CI** Continuos Integration
- **CD** Continuos Delivery
**GitHub Actions** nos permite crear Workflows que serán ejecutados en eventos especificos. Para este proyecto utilizamos dos workflows cada uno para una funcion espesifica, estos se lanzaran cada que se haga un **PUSH** o un **Pull Request**

### 1. CI.yml
Este workflow se ejecuta automáticamente cuando:

- Se hace push a la rama main o ramas que comienzan con feature/

- Se crea un pull request hacia las ramas main, develop u otras ramas que comiencen con feature/

- Se activa manualmente (workflow_dispatch)

Consta de tres jobs independientes:

- **Lint:** Verifica la calidad del código usando las reglas de linting configuradas en el proyecto

- **Build:** Compila el proyecto para asegurar que no hay errores de construcción

- **Type-Check:** Verifica que el código TypeScript no tenga errores de tipado

Cada job utiliza Node.js 20 y ejecuta los comandos correspondientes después de instalar las dependencias.

### 2. SAST Snyk Analysis
Este workflow está enfocado en el análisis de seguridad del código:

- Solo se ejecuta manualmente (workflow_dispatch)

- Utiliza Snyk para detectar vulnerabilidades de seguridad en el código y dependencias

- Configura un umbral de severidad alto para los reportes

- Genera un reporte HTML con los resultados

- Sube el reporte como un artefacto para su posterior revisión

Este workflow es especialmente útil para auditorías de seguridad antes de despliegues importantes o revisiones periódicas de seguridad.

## Reglas en las ramas:
**S**e establecieron un conjunto de reglas que se aplicaron a las ramas para garantizar calidad y seguridad en el codigo. por ejemplo:

**main**
- No se puede realizar Push
- Un usuario *no** puede Pull Request a esta. Se necesitan minimos dos Colaboadores que acepten el Pull Request para hacer Merge
- No se puede realizar bypass para realizar un PR.

**develop**
- No se puede realizar Push
- Para hacer merge en esta rama hay que crear un pull request desde otra rama
- No se puede realizar bypass para realizar un PR.


